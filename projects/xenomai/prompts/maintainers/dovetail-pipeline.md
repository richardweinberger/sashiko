+++
title = "Dovetail: Interrupt Pipeline and Alternate Scheduling"
paths = [
    "kernel/irq/",
    "kernel/dovetail.c",
    "kernel/Kconfig.dovetail",
    "include/linux/dovetail.h",
    "include/linux/irq_pipeline.h",
    "include/linux/irqstage.h",
    "include/linux/spinlock_pipeline.h",
    "include/dovetail/",
    "include/asm-generic/irq_pipeline.h",
]
symbols = [
    "hard_local_irq_*",
    "hard_irqs_disabled*",
    "hard_cond_local_irq_*",
    "hard_spinlock_t",
    "hybrid_spinlock_t",
    "DEFINE_HARD_SPINLOCK",
    "hard_spin_lock_irqsave",
    "running_oob",
    "running_inband",
    "oob_irq_*",
    "irq_post_inband",
    "irq_post_oob",
    "irq_inject_pipeline",
    "irq_send_oob_ipi",
    "irq_switch_oob",
    "smp_call_function_oob",
    "run_oob_call",
    "enable_oob_stage",
    "disable_oob_stage",
    "IRQF_OOB",
    "synthetic_irq_domain",
    "dovetail_*",
    "handle_oob_syscall",
    "handle_pipelined_syscall",
    "handle_oob_trap_entry",
    "handle_oob_trap_exit",
    "handle_inband_event",
    "resume_oob_task",
    "inband_event_notify",
]
+++

# Dovetail: Interrupt Pipeline and Alternate Scheduling

Dovetail is developed as ordinary Linux kernel work: it extends existing
subsystems instead of adding parallel ones, and a change should read like one
upstream could take. Judge a patch by how little of the surrounding kernel it
has to bend.

## Interrupt state

Source: https://v4.xenomai.org/dovetail/kernel-api/irq/;
`include/linux/irqstage.h`; `include/linux/irq_pipeline.h`.

- With `CONFIG_IRQ_PIPELINE`, `local_irq_save()`, `local_irq_disable()` and
  the `_irq`/`_irqsave` spinlock variants only stall the in-band stage.
  `hard_local_irq_save()`, `hard_local_irq_disable()`,
  `hard_local_irq_restore()` and `hard_local_irq_enable()` act on the CPU.
  Without `CONFIG_IRQ_PIPELINE` the two families are the same. A patch that
  uses the virtual form where it needs real atomicity against the out-of-band
  stage is a `Critical` race; one that uses the hard form where virtual masking
  suffices adds latency (`Medium`).
- `hard_local_irq_save()` returns the flags; it is not a two-argument macro
  like `local_irq_save(flags)`. `hard_cond_local_irq_save()` only masks when
  pipelining is enabled.
- `irqs_disabled()` tests the in-band stall bit. Code that needs to know
  whether the CPU can take an interrupt must test `hard_irqs_disabled()`.
  Review every `irqs_disabled()`, `lockdep_assert_irqs_disabled()` and
  `WARN_ON(!irqs_disabled())` a patch adds on a path that can run out-of-band.
- The in-band stall helpers (`stall_inband()`, `unstall_inband()`,
  `test_and_stall_inband()`) warn when called from the out-of-band stage under
  `CONFIG_DEBUG_IRQ_PIPELINE`. Out-of-band code uses the `oob_irq_*` helpers
  (`oob_irq_save()`, `oob_irq_restore()`, `oob_irqs_disabled()`), which mask
  hard.
- Keep hard-masked sections in in-band code short and free of anything that
  can reschedule. A reschedule with hard interrupts off locks up the CPU.

## Locks

Source: https://v4.xenomai.org/dovetail/kernel-api/locking/;
`include/linux/spinlock_pipeline.h`.

- `hard_spinlock_t` (`DEFINE_HARD_SPINLOCK()`) is the only lock that
  serializes in-band against out-of-band code. It is taken with the
  `raw_spin_lock*()` API, masks interrupts in the CPU, and leaves the
  preemption count alone.
- `hybrid_spinlock_t` exists for `irq_desc::lock` only. A new user is a
  `High` finding unless the commit message justifies it.
- Converting a `spinlock_t` or `raw_spinlock_t` to a hard lock changes every
  section the lock covers. The patch must show that each section is short and
  calls no in-band service that sleeps, takes a regular lock or reschedules.
  Inspect all users of the lock with `git_grep`, not only the hunk. An
  unaudited conversion is a `High` finding; a covered section that calls such a
  service is `Critical`.
- A regular `spinlock_t` or `raw_spinlock_t` taken on a path reachable from
  the out-of-band stage is a `Critical` finding. `check_inband_stage()` catches
  it at run time only when `CONFIG_DEBUG_IRQ_PIPELINE` is set.
- Per-CPU data accessed from both stages needs hard masking around the access,
  not `preempt_disable()` or `local_irq_save()`.

## Out-of-band interrupts

Source: https://v4.xenomai.org/dovetail/kernel-api/irq/; `kernel/irq/manage.c`;
`kernel/irq/pipeline.c`.

- `IRQF_OOB` requests out-of-band delivery. The request is refused when a
  thread function is given, `IRQF_NO_THREAD` is implied and `IRQF_ONESHOT` is
  dropped. On a shared line every action must agree on `IRQF_OOB`, or
  `request_irq()` fails with a flag mismatch.
- `request_irq()`, `free_irq()`, `__request_percpu_irq()`, `free_percpu_irq()`
  and `irq_switch_oob()` are in-band only, also for an `IRQF_OOB` action.
- `irq_switch_oob()` changes delivery for all actions of the line without
  touching their flags, and fails with `-EBUSY` when one of them is threaded.
  Code must therefore not test `action->flags & IRQF_OOB` to learn whether an
  interrupt is delivered out-of-band; the descriptor setting is authoritative.
- An out-of-band handler runs with hard interrupts off and must not enable
  them. Section 3 of the core guide applies to it in full.
- `irq_post_inband()` and `irq_post_oob()` require hard interrupts off;
  `irq_post_stage()` warns otherwise under `CONFIG_DEBUG_IRQ_PIPELINE`.
  `irq_inject_pipeline()` may be called from either stage and runs the full
  delivery logic.
- A synthetic interrupt is allocated with
  `irq_create_direct_mapping(synthetic_irq_domain)` and released with
  `irq_dispose_mapping()`. Check the error path for the release.
- `irq_send_oob_ipi()` accepts `RESCHEDULE_OOB_IPI`, `TIMER_OOB_IPI` and
  `CALL_FUNCTION_OOB_IPI` only, and does not validate its argument.
  `smp_call_function_oob()` runs its callback out-of-band with hard interrupts
  off.

## Deferring to the in-band stage

Source: https://v4.xenomai.org/dovetail/porting/devnotes/.

- `irq_work_queue()` is the way from out-of-band code to in-band work. The
  handler runs in in-band interrupt context once the in-band stage accepts
  interrupts again, not immediately.
- `printk()` may be called from any context and is deferred when issued
  out-of-band. `raw_printk()` writes synchronously through the console's
  `write_raw()` handler and is meant for debugging; a `raw_printk()` left in a
  patch that is not a debugging aid is a `Low` finding.

## Alternate scheduling

Source: https://v4.xenomai.org/dovetail/kernel-api/altsched/;
`include/linux/dovetail.h`; `kernel/dovetail.c`.

- `dovetail_context_switch()` is called from the out-of-band stage with hard
  interrupts off. Its return value says whether the incoming task just
  completed a transition to the in-band stage, and the caller must act on it.
- `dovetail_leave_inband()` is called in-band and can fail with
  `-ERESTARTSYS` when a signal is pending; the return value must be checked.
  `dovetail_resume_inband()` completes the opposite transition and is
  mandatory.
- `dovetail_init_altsched()` is called once per task before
  `dovetail_start_altsched()`, and `dovetail_stop_altsched()` before the task's
  core state is torn down.
- `pipeline_syscall()` must not be entered with hard interrupts off. It
  returns `0` to pass the system call to the in-band dispatcher, a positive
  value when the core handled it and the task is still out-of-band (return to
  user with no in-band exit work), and a negative value when the core handled
  it and the task is now in-band (skip the handler, do the exit work). An
  architecture or generic-entry change that conflates the two non-zero cases
  is `Critical`.
- The hooks `handle_oob_syscall()`, `handle_pipelined_syscall()`,
  `handle_oob_trap_entry()`, `handle_oob_trap_exit()`, `handle_inband_event()`
  and `resume_oob_task()` are weak symbols the companion core overrides.
  Changing a prototype or the context a hook is called in breaks both the EVL
  core and Xenomai 3's Cobalt; flag such a change as `High` unless the series
  adapts the in-tree core and the commit message names the incompatibility.
- `struct oob_thread_state` lives in `thread_info` and `struct oob_mm_state`
  in the mm. `dovetail_mm_state()` returns NULL for a kernel thread. Growing
  either structure costs every task in the system.

## Debug options

Source: `lib/Kconfig.debug`.

- `CONFIG_DEBUG_IRQ_PIPELINE` checks interrupt-state consistency and stage
  isolation; `CONFIG_DEBUG_DOVETAIL` selects it and adds alternate-scheduling
  checks. New invariants belong under `irq_pipeline_debug()` or
  `dovetail_debug()` so that they cost nothing in production. An unconditional
  `WARN_ON()` on an out-of-band hot path is a `Low` finding.
