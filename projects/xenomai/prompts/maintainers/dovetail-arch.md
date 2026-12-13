+++
title = "Dovetail: Architecture Ports"
paths = [
    "arch/*/include/asm/irq_pipeline.h",
    "arch/*/include/asm/dovetail.h",
    "arch/*/include/asm/irqflags.h",
    "arch/*/kernel/irq_pipeline.c",
    "arch/*/kernel/entry*",
    "arch/*/kernel/traps.c",
    "arch/*/kernel/smp.c",
    "arch/*/kernel/process*",
    "arch/*/kernel/fpsimd.c",
    "arch/*/kernel/fpu/",
    "arch/*/mm/fault.c",
    "kernel/entry/",
    "include/linux/entry-common.h",
    "include/linux/irq-entry-common.h",
]
symbols = [
    "native_irq_*",
    "native_irqs_disabled*",
    "native_save_flags",
    "inband_irq_*",
    "arch_irqs_virtual_to_native_flags",
    "arch_irqs_native_to_virtual_flags",
    "arch_do_IRQ_pipelined",
    "arch_irq_pipeline_init",
    "handle_arch_irq_pipelined",
    "arch_dovetail_switch_prepare",
    "arch_dovetail_switch_finish",
    "arch_dovetail_is_syscall",
    "pipeline_syscall",
    "oob_trap_notify",
    "oob_trap_unwind",
    "irq_enter_pipeline",
    "irq_exit_pipeline",
    "EXIT_SYSCALL_OOB",
    "EXIT_SYSCALL_TAIL",
]
+++

# Dovetail: Architecture Ports

An architecture port virtualizes the interrupt flag for in-band code and
teaches the entry code that two stages exist. Mistakes here corrupt the
interrupt state of the whole kernel and usually show up far from their cause.
Dovetail supports x86, arm, arm64 and riscv; a change to one port often has a
sibling in the others.

## Interrupt flag virtualization

Source: https://v4.xenomai.org/dovetail/porting/arch/;
https://v4.xenomai.org/dovetail/porting/devnotes/;
`arch/*/include/asm/irq_pipeline.h`.

- The original `arch_local_irq_*()` accessors are renamed to `native_irq_*()`
  (`native_irq_save()`, `native_irq_restore()`, `native_irq_enable()`,
  `native_irq_disable()`, `native_save_flags()`, `native_irqs_disabled()`).
  The new `arch_local_irq_*()` are built on `inband_irq_*()` and operate on the
  stall bit.
- `arch_local_irq_restore()` makes no assumption about the state it is
  entered in. It restores unconditionally, in the form
  `inband_irq_restore(arch_irqs_disabled_flags(flags))`. A version that only
  enables when the saved state was enabled is wrong.
- `arch_irqs_virtual_to_native_flags()` and
  `arch_irqs_native_to_virtual_flags()` convert between the stall bit and the
  processor's flag layout. Check both directions when one changes.
- `<asm/irq_pipeline.h>` includes `<asm-generic/irq_pipeline.h>`
  unconditionally, so that the stubs exist when pipelining is off.
- Architecture code that needs the CPU interrupt state (low-level entry,
  context switch, idle, NMI-like paths, atomic helpers that rely on masking)
  uses the `native_*` or `hard_local_irq_*` forms. A `local_irq_save()` in
  such a place is a `Critical` finding.

## Interrupt entry and exit

Source: https://v4.xenomai.org/dovetail/porting/arch/;
https://v4.xenomai.org/dovetail/porting/irqflow/.

- Interrupts enter through the pipeline with hard interrupts off. An
  interrupt delivered out-of-band is handled immediately; one for the in-band
  stage is logged and replayed when the stage is unstalled. A flow handler can
  therefore run twice for one interrupt.
- On return from an interrupt, the usual exit work (preemption, signals,
  rescheduling) runs only when the CPU was running in-band with the in-band
  stage unstalled. In every other case the exit path returns directly. An exit
  path that reschedules or delivers signals after preempting out-of-band code,
  or in-band code with the stage stalled, is `Critical`.
- Exit work reconciles the virtual and the hard state: it calls `schedule()`
  with hard interrupts on, and it restores the hard state it was entered with
  before returning. Warnings about inconsistent interrupt state usually come
  from a path that failed to do this.
- Deferred interrupts are replayed without the register frame of the original
  entry. `arch_do_IRQ_pipelined()` must not assume a full `pt_regs` for them.

## System calls and traps

Source: https://v4.xenomai.org/dovetail/porting/syscall/;
`kernel/dovetail.c`; `kernel/entry/`.

- `pipeline_syscall()` is called before any in-band entry work (tracing,
  seccomp, audit) and with hard interrupts on. See the alternate-scheduling
  section of the pipeline note for its return contract; generic entry expresses
  it as `EXIT_SYSCALL_OOB` and `EXIT_SYSCALL_TAIL`, and the architecture must
  honor both before dispatching.
- A system call the core handled out-of-band gets no exit tracing, audit or
  signal delivery. A patch that adds in-band work to that path is `Critical`.
- A trap taken while a task runs out-of-band is announced with
  `oob_trap_notify()` before the in-band handler runs, and `oob_trap_unwind()`
  afterwards. A new or changed exception path that reaches in-band fault
  handling without the notification lets the in-band kernel run on the
  out-of-band stage (`Critical`). Check `arch/*/mm/fault.c`,
  `arch/*/kernel/traps.c` and every handler that can sleep or send a signal.

## Context switch and FPU

Source: https://v4.xenomai.org/dovetail/kernel-api/altsched/;
`arch/*/include/asm/dovetail.h`.

- `arch_dovetail_switch_prepare()` and `arch_dovetail_switch_finish()`
  bracket an out-of-band context switch and save and restore the in-band FPU
  state that the switch would otherwise clobber. A change to the in-band FPU
  code (lazy restore, kernel-mode FPU sections, new per-task FPU state) has to
  be checked against them.
- Kernel-mode FPU sections (`kernel_fpu_begin()`, `kernel_neon_begin()`) can
  be preempted by out-of-band code that uses the FPU. Code that assumed
  `preempt_disable()` or `local_irq_save()` protects FPU registers needs hard
  masking.
- IPIs: the out-of-band IPIs are separate vectors from the in-band ones. On
  arm and arm64, in-band IPIs are multiplexed over one SGI to free the others
  for out-of-band use. A patch that adds an in-band IPI must not take one of the
  out-of-band slots.

## Tracing and instrumentation

Source: https://v4.xenomai.org/dovetail/porting/devnotes/.

- Code that runs before the pipeline has established the stage (low-level
  entry, the virtualized `arch_local_irq_*()` themselves) must not be traced or
  instrumented in a way that calls back into code using those accessors. Check
  new `notrace` or `noinstr` annotations for recursion through the
  virtualized interrupt flag.
