+++
title = "EVL Core"
paths = [
    "kernel/evl/",
    "include/evl/",
    "include/uapi/evl/",
    "include/asm-generic/evl/",
    "arch/*/include/asm/evl/",
    "arch/*/include/uapi/asm/evl/",
    "drivers/evl/",
]
symbols = [
    "evl_schedule",
    "evl_wake_up*",
    "evl_wait_schedule",
    "evl_wait_flag",
    "evl_wait_event_timeout",
    "evl_add_wait_queue",
    "evl_raise_flag*",
    "evl_pulse_flag*",
    "evl_flush_flag*",
    "evl_lock_kmutex",
    "evl_unlock_kmutex",
    "evl_trylock_kmutex",
    "evl_spin_lock*",
    "evl_spinlock_t",
    "evl_lock_stax",
    "evl_unlock_stax",
    "evl_call_inband*",
    "evl_init_work*",
    "evl_run_kthread*",
    "evl_stop_kthread",
    "evl_init_timer*",
    "evl_destroy_timer",
    "EVL_WARN_ON*",
    "oob_context_only",
    "inband_context_only",
    "assert_hard_lock",
]
+++

# EVL Core

The EVL core is the Xenomai 4 real-time core: a kernel component under
`kernel/evl/` that uses the Dovetail interface. Its services say on which stage
they may be called, and the core does not switch stage on behalf of kernel
callers: the caller must already be on the right one.

## Stage of each service

Source: https://v4.xenomai.org/core/kernel-api/function_index/;
`include/evl/assert.h`.

- Out-of-band only, because they can block: `evl_sleep()`,
  `evl_sleep_until()`, `evl_wait_period()`, `evl_wait_event()`,
  `evl_wait_event_timeout()`, `evl_wait_schedule()`, `evl_wait_flag()`,
  `evl_down()`, `evl_lock_kmutex()`, `evl_trylock_kmutex()`,
  `evl_unlock_kmutex()`, `evl_read_xbuf()`, `evl_write_xbuf()`. A call from an
  in-band path (a regular `ioctl`, `open`, `release`, a workqueue handler, an
  in-band interrupt handler) is `Critical`.
- In-band only: `evl_open_file()`, `evl_release_file()`,
  `evl_run_kthread()`, `evl_init_clock()`, `evl_register_clock()`,
  `evl_unregister_clock()`, and `request_irq()` and `free_irq()` also for an
  `IRQF_OOB` action. A call from an `oob_*` handler, a kthread body or a timer
  handler is `Critical`.
- Either stage: initializing and destroying objects, the wake-up side of every
  synchronization object (`evl_wake_up*()`, `evl_up()`, `evl_raise_flag*()`,
  `evl_pulse_flag*()`, `evl_flush_wait*()`), `evl_spin_lock*()`, timers,
  `evl_schedule()`, `evl_read_clock()`, the stax calls.
- `oob_context_only()` and `inband_context_only()` state the requirement in
  code and warn under `CONFIG_EVL_DEBUG_CORE`. `assert_hard_lock()` states that
  a hard lock is held with hard interrupts off. A patch that calls a function
  carrying one of these from a context that violates it is a defect even though
  production kernels do not warn.

## Rescheduling

Source: https://v4.xenomai.org/core/kernel-api/scheduling/;
`include/evl/sched.h`.

- A wake-up does not reschedule. After `evl_wake_up()`, `evl_wake_up_head()`
  and any `*_nosched` service (`evl_raise_flag_nosched()`,
  `evl_pulse_flag_nosched()`, `evl_flush_flag_nosched()`), the caller calls
  `evl_schedule()` once it has dropped its locks. A missing call delays the
  woken thread until something else reschedules (`High`).
- `evl_schedule()` must not be called while holding a hard spinlock. Under an
  EVL spinlock the reschedule is postponed until the lock is released.
- The services that block reschedule by themselves; no call is needed after
  them.

## Waiting

Source: https://v4.xenomai.org/core/kernel-api/wait/.

- `evl_add_wait_queue()` is called with the wait queue lock held. The caller
  then drops the lock and calls `evl_wait_schedule()`, in a loop that tests the
  condition again, because wake-ups can be spurious.
- A wait can return `-EIDRM` when the object was destroyed while waiting.
  After that the caller must not touch the object, not even to unlock it.
  `-EINTR` means the wait was broken and has to be propagated or retried
  according to the caller's contract.
- `evl_wait_active()` and `evl_wait_head()` are only meaningful under the wait
  queue lock.

## Locks

Source: https://v4.xenomai.org/core/kernel-api/spinlock/;
https://v4.xenomai.org/core/kernel-api/mutex/;
https://v4.xenomai.org/core/kernel-api/stax/.

- Data shared with an out-of-band interrupt handler or with in-band code is
  guarded by a `hard_spinlock_t`, taken with `raw_spin_lock_irqsave()`.
- `evl_spinlock_t` (`evl_spin_lock()`, `evl_spin_lock_irqsave()`) also
  disables EVL preemption. It is valid only between out-of-band threads; taking
  one from in-band code without hard masking is a bug.
- `struct evl_kmutex` has priority inheritance and an owner. It is taken
  out-of-band only, and only the owner unlocks. Nothing stops kernel code from
  switching in-band while holding one, so the reviewer has to check: a path
  that reaches an in-band service or returns to in-band context with a kmutex
  held is a priority inversion (`High`).
- A regular kernel mutex cannot serialize out-of-band threads, and a kmutex
  cannot serialize in-band ones. `struct evl_stax` exists for excluding the two
  stages from each other: `evl_lock_stax()` can fail (`-ERESTARTSYS`,
  `-EINTR`, `-EIDRM`), so its result is checked, and the holder never switches
  stage before `evl_unlock_stax()`.

## Deferring to the in-band stage

Source: `include/evl/work.h`; `kernel/evl/work.c`.

- `evl_call_inband()` queues a `struct evl_work` for the in-band stage from
  any context. The descriptor must stay valid until the handler has run: embed
  it in a long-lived object, not on the stack. `evl_call_inband_sync()` blocks
  the out-of-band caller until the handler returns and is the only form whose
  descriptor may live on the stack.
- A work descriptor embedded in an element takes a reference on it
  (`evl_init_work_safe()`), so that the element cannot go away before the
  handler runs. Check that a new deferred path holds whatever its handler
  dereferences.

## User memory

Source: `include/evl/uaccess.h`; usage in `kernel/evl/`.

- Out-of-band paths copy with `raw_copy_from_user()` and
  `raw_copy_to_user()` and check the result. A fault there switches the thread
  in-band. Do not copy while holding a hard lock or an EVL spinlock.
- In-band-only handlers (regular `ioctl`, `read`, `write`) use
  `copy_from_user()` and `copy_to_user()` as usual.
- Timeouts and dates cross the boundary as `struct __evl_timespec`, fetched
  with `evl_fetch_utimespec()`. The layout is the same for 32-bit and 64-bit
  userspace. Do not introduce `struct timespec` or `struct __kernel_timespec`
  in an EVL interface.
- 32-bit userspace on a 64-bit kernel reaches drivers through
  `compat_oob_ioctl`. A new out-of-band ioctl whose argument contains a
  pointer or a `long` needs a compat path.

## Kernel threads and timers

Source: https://v4.xenomai.org/core/kernel-api/kthread/;
https://v4.xenomai.org/core/kernel-api/timer/.

- An EVL kthread runs out-of-band. Its body is bound by section 3 of the core
  guide, polls `evl_kthread_should_stop()` and leaves its loop on `-EINTR`. The
  `struct evl_kthread` outlives the thread.
- `evl_stop_kthread()` is not called from the thread itself.
- A timer handler runs out-of-band in tick interrupt context with hard
  interrupts off. It neither sleeps nor waits. `evl_destroy_timer()` and
  `evl_stop_timer_sync()` are not called from the timer's own handler.

## ABI

Source: https://v4.xenomai.org/core/under-the-hood/abi/;
`include/uapi/evl/control-abi.h`.

- `EVL_ABI_LEVEL` is the current user/kernel ABI revision and `EVL_ABI_BASE`
  the oldest one the core still serves. libevl checks its own requirement
  against the range at startup.
- A commit that changes the layout or the meaning of anything under
  `include/uapi/evl/`, a system call or an ioctl bumps `EVL_ABI_LEVEL` in that
  same commit. An ABI change without the bump is `Critical`: old binaries run
  against the new kernel without any error. Unrelated ABI changes go in
  separate commits, each with its own revision.
- `EVL_ABI_LEVEL` must stay a literal number; scripts parse it.
- A structure shared with userspace uses fixed-size types and has the same
  layout for 32-bit and 64-bit userspace.
