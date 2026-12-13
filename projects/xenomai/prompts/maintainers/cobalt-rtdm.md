+++
title = "Xenomai 3: RTDM Core and Drivers"
paths = [
    "kernel/drivers/",
    "kernel/cobalt/rtdm/",
    "include/cobalt/kernel/rtdm/",
    "include/rtdm/",
]
symbols = [
    "rtdm_*",
    "RTDM_*",
    "rtdm_fd_ops",
    "ioctl_rt",
    "ioctl_nrt",
    "read_rt",
    "read_nrt",
    "write_rt",
    "write_nrt",
    "recvmsg_rt",
    "recvmsg_nrt",
    "sendmsg_rt",
    "sendmsg_nrt",
]
+++

# Xenomai 3: RTDM Core and Drivers

RTDM is the driver model of Xenomai 3. Its drivers live under
`kernel/drivers/` (serial, CAN, SPI, GPIO, the RTnet stack, Analogy, ...) and
are separate implementations, not Linux drivers with an added mode. Each
operation of a driver exists in up to two variants, one per execution mode.

## Handler variants

Source: `include/cobalt/kernel/rtdm/fd.h`; `kernel/cobalt/rtdm/fd.c`;
`doc/asciidoc/MIGRATION.adoc`.

- `struct rtdm_fd_ops` has `ioctl_rt`/`ioctl_nrt`, `read_rt`/`read_nrt`,
  `write_rt`/`write_nrt`, `recvmsg_rt`/`recvmsg_nrt` and
  `sendmsg_rt`/`sendmsg_nrt`. The `_rt` variant runs in primary mode, the
  `_nrt` variant in secondary mode. `open`, `socket`, `close`, `mmap` and
  `get_unmapped_area` always run in secondary mode.
- A Cobalt thread enters the `_rt` handler first. A handler returns `-ENOSYS`
  to ask the core to call the other variant after switching the caller's mode.
  The convention is that `ioctl_rt` serves the requests that are time-critical
  and returns `-ENOSYS` for all others, and `ioctl_nrt` serves everything that
  needs Linux services.
- If only one variant of a pair is set, the core supplies the other one as a
  stub returning `-ENOSYS`. A request that both variants answer with `-ENOSYS`
  makes the caller switch modes for nothing and fail; check that every request
  code is finally served or rejected with a real error.
- `-ENOSYS` and `-EADV` are reserved. `-EADV` tells libcobalt that the
  descriptor is not an RTDM one, and the call is then passed to the C library.
  A driver that returns either for an unrelated failure misroutes the call
  (`High`).
- An `_rt` handler obeys section 3 of the core guide. An `_nrt` handler, or
  `open`/`close`, must not call a primary-only service. Typical defects:
  `kmalloc()` or `request_irq()`-style setup in `ioctl_rt`;
  `rtdm_event_wait()` or `rtdm_mutex_lock()` in `ioctl_nrt` or `close`.
- When the last reference to a descriptor is dropped in primary mode, `close`
  is deferred to the in-band stage. It can therefore run after the closing
  call has returned, and concurrently with nothing else holding the
  descriptor. Do not assume `close` runs in the caller's context.

## Context of RTDM services

Source: `kernel/cobalt/rtdm/drvlib.c`; `kernel/cobalt/rtdm/core.c`;
`include/cobalt/kernel/rtdm/driver.h`.

Each service documents its context with `@coretags{}`. The ones that matter
most in review:

- Secondary mode only: `rtdm_task_init()`, `rtdm_task_destroy()`,
  `rtdm_irq_request()`, `rtdm_irq_free()`, `rtdm_irq_enable()`,
  `rtdm_irq_disable()`, `rtdm_mmap_to_user()`, `rtdm_iomap_to_user()`,
  `rtdm_munmap()`, `rtdm_open()`, `rtdm_socket()`, `rtdm_close()`.
- Primary mode only, may switch: `rtdm_event_wait()`, `rtdm_sem_down()`,
  `rtdm_mutex_lock()`, `rtdm_mutex_timedlock()`, `rtdm_mutex_unlock()`,
  `rtdm_task_sleep()` and its variants, `rtdm_task_wait_period()`, and the
  `rtdm_wait*()` wait queue macros.
- Primary mode only when a timeout is given: `rtdm_event_timedwait()`,
  `rtdm_sem_timeddown()`.
- Any context: `rtdm_event_signal()`, `rtdm_event_pulse()`, `rtdm_sem_up()`,
  `rtdm_waitqueue_signal()`, `rtdm_waitqueue_broadcast()`,
  `rtdm_timer_start()`, `rtdm_timer_stop()`, `rtdm_nrtsig_pend()`,
  `rtdm_schedule_nrt_work()`, `rtdm_malloc()`, `rtdm_free()`,
  `rtdm_clock_read()`.
- Timer handlers only: `rtdm_timer_start_in_handler()`,
  `rtdm_timer_stop_in_handler()`.

Read the tag of any service not listed here before judging a call.

## Locks

Source: `include/cobalt/kernel/rtdm/driver.h`.

- `rtdm_lock_t` is a hard spinlock. `rtdm_lock_get_irqsave()` masks hard
  interrupts and locks the scheduler; `rtdm_lock_put_irqrestore()` may
  reschedule. `rtdm_lock_get()` requires hard interrupts to be off already.
- Nothing that can suspend the caller is called under an `rtdm_lock`:
  `rtdm_event_wait()`, `rtdm_sem_down()`, `rtdm_mutex_lock()`,
  `rtdm_task_sleep()`. Neither is anything from section 3 of the core guide.
- A Linux `spinlock_t`, `mutex` or `wait_queue_head_t` in a structure that
  `_rt` handlers or the interrupt handler use is `Critical`. In `_nrt`-only
  paths they are fine.
- `cobalt_atomic_enter()` and `cobalt_atomic_leave()` take `nklock`. Blocking
  on a Cobalt service inside is allowed; a Linux service is not.
  `RTDM_EXECUTE_ATOMICALLY()` is deprecated, and leaving its block with
  `return`, `break` or `goto` leaks the lock; new code uses an
  `rtdm_waitqueue`.

## Interrupt handlers

Source: `include/cobalt/kernel/rtdm/driver.h`; `kernel/cobalt/rtdm/drvlib.c`.

- An RTDM interrupt handler runs in primary mode with hard interrupts off and
  returns `RTDM_IRQ_NONE` or `RTDM_IRQ_HANDLED`. Returning `RTDM_IRQ_HANDLED`
  for an interrupt the device did not raise breaks shared lines; returning
  `RTDM_IRQ_NONE` for one it did raise leaves a level interrupt asserted.
- Shared lines are requested with `RTDM_IRQTYPE_SHARED`, and edge-triggered
  shared lines with `RTDM_IRQTYPE_EDGE` in addition.
- `rtdm_irq_request()` and `rtdm_irq_free()` belong in `open`/`close` or in
  module init and exit, never in an `_rt` handler.

## User memory and arguments

Source: `include/cobalt/kernel/rtdm/driver.h`; `kernel/cobalt/rtdm/drvlib.c`;
`include/cobalt/kernel/rtdm/fd.h`.

- `rtdm_copy_from_user()` and `rtdm_copy_to_user()` do not check the range.
  They are preceded by `rtdm_read_user_ok()` or `rtdm_rw_user_ok()`.
  `rtdm_safe_copy_from_user()`, `rtdm_safe_copy_to_user()` and
  `rtdm_strncpy_from_user()` check by themselves. An unchecked copy of a
  user-supplied pointer is `Critical`.
- A descriptor can be opened from kernel space. `rtdm_fd_is_user(fd)` tells
  whether `arg` is a user pointer; a handler that supports kernel callers must
  not run a user copy on a kernel pointer, and one that does not must reject
  them.
- No user copy while holding an `rtdm_lock` or with hard interrupts off.
- For a 32-bit caller on a 64-bit kernel, `rtdm_fd_is_compat(fd)` is true and
  structures that contain pointers, `long` or `struct timeval` have a
  different layout. Use `rtdm_get_iovec()`, `rtdm_put_iovec()`, the
  `rtdm_fd_get_setsockopt_args()` family and `COMPAT_CASE()` from
  `include/cobalt/kernel/rtdm/compat.h`. A new ioctl with such a structure and
  no compat handling is `Medium`.
- Lengths and counts from userspace bound loops and allocations; check them
  before use, and check multiplications for overflow.

## Driver lifetime

Source: `kernel/cobalt/rtdm/device.c`; `include/cobalt/kernel/rtdm/driver.h`.

- `rtdm_dev_unregister()` is a secondary-mode service. It closes the
  descriptors still open on the device and blocks until ongoing operations
  have finished. Whatever the handlers use (interrupt, timers, buffers) stays
  valid until it returns; module exit releases those afterwards.
- The per-descriptor context returned by `rtdm_fd_to_private()` is freed by
  the core after `close`. State that `close` tears down (events, mutexes,
  timers, interrupts) must be destroyed there, and waiters woken with
  `rtdm_event_destroy()` or `rtdm_waitqueue_destroy()` before the memory goes
  away.
- A waiter woken by object destruction gets `-EIDRM` and must not touch the
  object afterwards.
