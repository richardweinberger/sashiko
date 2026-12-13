# Xenomai Review Core

The patch belongs to the Xenomai real-time ecosystem. The Linux review
guidelines above stay in force. This guide adds what they do not know: which
tree a patch is for, the dual-kernel execution model, and the rules that follow
from it.

## 1. Identify the target first

"Xenomai" is several trees with different rules. Decide which one the patch
targets from the paths it touches before judging anything else, and name the
target in your analysis.

| Target | Recognized by | What it is |
|---|---|---|
| Dovetail | `kernel/irq/pipeline.c`, `kernel/dovetail.c`, `include/linux/dovetail.h`, `include/linux/irq_pipeline.h`, `include/linux/irqstage.h`, `include/dovetail/`, `arch/*/include/asm/irq_pipeline.h`, `arch/*/include/asm/dovetail.h`, or any kernel file changed to cooperate with them | A Linux kernel tree carrying the interrupt pipeline and the alternate scheduling interface a real-time core plugs into |
| EVL core | `kernel/evl/`, `include/evl/`, `include/uapi/evl/`, `drivers/evl/`, `include/asm-generic/evl/`, `arch/*/include/asm/evl/` | The Xenomai 4 real-time core, a kernel component on top of Dovetail |
| Xenomai 3 kernel | `kernel/cobalt/`, `kernel/drivers/`, `include/cobalt/kernel/`, `include/cobalt/uapi/`, `include/rtdm/uapi/` | The Cobalt core and the RTDM drivers. `scripts/prepare-kernel.sh` links them into a Dovetail tree as `kernel/xenomai/`, `drivers/xenomai/` and `include/xenomai/` |
| Xenomai 3 userspace | `lib/`, `include/` outside `include/cobalt/kernel/`, `utils/`, `testsuite/`, `demo/`, next to `configure.ac` | `libcobalt`, copperplate, the API skins (alchemy, psos, vxworks), tools and tests |
| libevl | `evl/lib/`, `evl/include/`, `evl/tests/`, `cobalt/lib/`, `cobalt/include/`, `latmus/`, `utils/`, `tidbits/`, next to `meson.build` | The userspace library of the EVL core, its POSIX layer, tools and tests |
| Unknown or mixed | none of the above, or several | Say so, and review with the rules every target shares |

A patch to a regular kernel driver or subsystem in a Dovetail or EVL tree
(`drivers/`, `net/`, `arch/`) is still a Dovetail or EVL patch when it adds
out-of-band support: look for `IRQF_OOB`, `hard_spinlock_t`,
`IRQCHIP_PIPELINE_SAFE`, `oob_ioctl`, or a `CONFIG_*_OOB` symbol.

A patch can also touch nothing but ordinary kernel files and still be for one
of these trees, for example a fix to a hunk an earlier Dovetail patch added.
The paths do not show it. Check the tree under review: if `kernel/dovetail.c`
exists, it is a Dovetail tree, and if `kernel/evl/` exists as well, an EVL one.
The subject prefix often says so too (`net: dovetail:`, `evl/thread:`). In such
a tree the execution model of section 2 applies to every file.

For the two userspace targets, the kernel-only rules of the Linux guidelines
(GFP flags, RCU, kernel locking primitives, kernel memory accessors) have no
subject. Do not force them onto userspace code and do not report their absence.
The execution-context rules below apply to userspace in their own form
(section 6).

## 2. Execution model

Dovetail splits the kernel into two stages. The **out-of-band** (oob) stage
runs the real-time core and always has priority. The **in-band** stage is
everything Linux normally does. Xenomai 3 calls the same two contexts
**primary mode** and **secondary mode**; `is_primary_domain()` is
`running_oob()`, and `is_secondary_domain()` is `running_inband()`.

Everything else follows from four facts:

- **Linux only masks interrupts virtually.** `local_irq_disable()`,
  `local_irq_save()` and the `_irq`/`_irqsave` variants of `spin_lock()` and
  `raw_spin_lock()` set a per-CPU stall bit for the in-band stage. The CPU keeps
  taking interrupts. `irqs_disabled()` reports the stall bit;
  `hard_irqs_disabled()` reports the CPU state.
- **Out-of-band code preempts in-band code anywhere**, including inside
  sections that Linux considers interrupt-free or spinlock-protected. To in-band
  code, every out-of-band interrupt behaves like an NMI.
- **Only hard masking excludes the out-of-band stage.** That is
  `hard_local_irq_save()` and its siblings, and locks of type
  `hard_spinlock_t`. Xenomai 3's `splhigh()`, `xnlock_get_irqsave()` and
  `rtdm_lock_get_irqsave()` mask hard as well.
- **Out-of-band code may not re-enter in-band code.** An out-of-band context
  can have interrupted the in-band kernel at any instruction, so any in-band
  lock may already be held and any in-band data structure may be half updated.

Data written from both stages therefore needs hard interrupt masking on one CPU
and a hard spinlock across CPUs. A regular lock gives no protection against the
out-of-band stage, however correct it looks to a Linux reviewer.

## 3. What out-of-band code must not do

These apply to every code path that can run out-of-band: out-of-band interrupt
handlers (`IRQF_OOB`, `rtdm_irq_request()`), real-time threads in primary mode,
`oob_*` file operations, `*_rt` RTDM handlers, core timer handlers, and
everything they call.

- Call anything that can reach `schedule()` or `might_sleep()`: mutexes,
  semaphores, completions, `wait_event*()`, `msleep()`, `synchronize_rcu()`.
- Take a regular `spinlock_t` or `raw_spinlock_t` that was not converted to a
  hard lock. It touches the in-band stall bit, and the in-band holder may be the
  context that was preempted.
- Allocate or free with `kmalloc()`, `kfree()`, `vmalloc()`, the page allocator
  or a slab cache. Use the core's allocator (`xnmalloc()`, `rtdm_malloc()`,
  `evl_alloc()`) or memory set up in advance.
- Wake up or queue in-band work directly: `wake_up*()`, `schedule_work()`,
  `queue_work()`, `tasklet_schedule()`, `mod_timer()`, `complete()`.
- Fault on user memory. Use the non-faulting accessors of the core, and never
  while holding a hard lock or with hard interrupts off.
- Rely on RCU for protection outside of the pipeline entry code.
- Call `printk()` at a high rate. It is safe but deferred; `raw_printk()` is
  the debugging tool.

Work that needs the in-band stage is deferred: `irq_work_queue()` in Dovetail
code, `evl_call_inband()` in the EVL core, `rtdm_schedule_nrt_work()`,
`rtdm_nrtsig_pend()` or `pipeline_post_sirq()` in Xenomai 3. The descriptor
handed to a deferral call is not copied and must stay valid until the handler
has run. A descriptor on the stack of a function that returns without waiting
for the handler is a use-after-return; only the synchronous forms that block
until completion, such as `evl_call_inband_sync()`, may use one.

Do not give the code the benefit of the doubt here. To dismiss a concern about
an in-band service on a path that looks out-of-band, cite the code that proves
the path runs in-band: the handler is `open`, `release`, `mmap`, an `*_nrt`
handler or an `__xn_exec_lostage` system call, or the function asserts
`secondary_mode_only()` or `inband_context_only()`. "The caller probably runs
in-band" is not evidence.

## 4. Context annotations are contracts

Each tree states the context a function may run in. Treat these statements as
part of the function's interface. For every function the patch adds or changes,
find the contexts its callers run in and the contexts its callees require, and
report any mismatch.

- **Xenomai 3 kernel**: `@coretags{...}` in the doxygen comment, with
  `primary-only`, `primary-timed`, `secondary-only`, `coreirq-only`,
  `rtdm-task`, `mode-unrestricted`, `task-unrestricted`, `unrestricted`,
  `atomic-entry` (caller holds `nklock`) and the side effect `might-switch`.
  They are defined in `kernel/cobalt/init.c`.
- **Xenomai 3 userspace**: `@apitags{...}`, with `xthread-only`,
  `xhandler-only`, `xcontext`, `pthread-only`, `thread-unrestricted`,
  `xthread-nowait`, `unrestricted` and the side effects `switch-primary` and
  `switch-secondary`. They are defined in `lib/copperplate/init.c`.
- **Runtime assertions**, which say the same thing in code:
  `primary_mode_only()`, `secondary_mode_only()`, `interrupt_only()`,
  `thread_only()`, `irqoff_only()`, `atomic_only()`, `preemptible_only()`
  (Xenomai 3); `oob_context_only()`, `inband_context_only()`,
  `assert_hard_lock()` (EVL core); `check_inband_stage()` and tests of
  `running_oob()`, `running_inband()` or `hard_irqs_disabled()` (Dovetail).
- **EVL core and libevl**: the function indexes of the documentation mark each
  service as out-of-band only, in-band only or usable from both, and whether a
  libevl call switches the caller's stage.

A patch that changes what a function does must keep its annotation true. A new
function with external linkage in a file whose neighbors are all annotated
should carry one too; its absence is a `Low` finding. A call that violates an
annotation is a functional defect, rated by what the violation leads to.

## 5. Latency is a correctness property

A real-time core exists to bound response time. Rate these as defects, not as
performance remarks:

- A section with hard interrupts off, or under a hard lock, `nklock` or an
  `rtdm_lock`, that does unbounded or data-dependent work: a loop over a list of
  arbitrary length, a copy sized by userspace, a search without a limit.
- A `spinlock_t` or `raw_spinlock_t` converted to a hard lock without showing
  that every section it covers is short and free of in-band services.
- A real-time path that newly drops to the in-band stage, see section 6.
- An out-of-band wakeup that is not followed by a reschedule (`xnsched_run()`,
  `evl_schedule()`) on a path where nothing else triggers one.

## 6. Real-time userspace

A real-time thread that issues a regular Linux system call, takes a page fault
or receives a Linux signal is switched to the in-band stage and loses its
real-time guarantees until it switches back. The library call that caused it
returns normally, so nothing fails visibly.

- In code that runs in a time-critical path, flag regular system calls and
  library calls that may issue one or take a lock of the C library:
  `malloc()`, `free()`, stdio, `syslog()`, file and socket I/O on regular
  descriptors.
- **`libcobalt` is its own POSIX implementation.** In a Xenomai 3 application,
  `pthread_mutex_lock()`, `sem_wait()`, `clock_nanosleep()`, `read()` and about
  a hundred other calls are redirected to Cobalt services at link time. They are
  not the glibc (NPTL) functions and do not share their internals, their
  cancellation behavior or their data layouts. Inside the Xenomai libraries a
  call says which one it means: `__RT(f)` or `__COBALT(f)` for the Cobalt
  service, `__STD(f)` for the C library.
- libevl's native API is `evl_*`. Its tree also carries a POSIX layer under
  `cobalt/`, again a library named libcobalt, in which the real-time form of
  `f()` is `cobalt_f()`, reached through shadowing headers. It shares names
  and macros with Xenomai 3's `lib/cobalt/` but is a different implementation
  on a different core. Keep the three apart: Xenomai 3 libcobalt, libevl's
  libcobalt, and the C library's NPTL.

## 7. Severity

Use the levels of the Linux severity guide. For failures specific to this
ecosystem:

- `Critical`: an in-band service that can sleep, deadlock or corrupt in-band
  state when reached from the out-of-band stage; data shared between stages
  without hard protection; a use-after-free or use-after-return through a
  deferred descriptor; an unchecked user pointer or length in a system call or
  driver handler; a user/kernel ABI layout change without the matching ABI
  revision change.
- `High`: a real-time path that silently switches to the in-band stage; an
  unbounded section with hard interrupts off; a missing reschedule after an
  out-of-band wakeup; a call that violates a context annotation without an
  immediate crash; a priority inversion.
- `Medium`: a wrong error code or a leak on an error path of a real-time
  service; a compat (32-bit) or y2038 variant that was not updated with its
  sibling; a change that works on one supported kernel version or architecture
  and breaks another.
- `Low`: a missing or stale context annotation, documentation and comment
  errors, style.

Not defects: in-band services called from code that is proven to run in-band;
`printk()` on an error or setup path; a missing `Fixes:` trailer on a commit to
a `-rebase` branch of a kernel tree, whose history is rewritten.
