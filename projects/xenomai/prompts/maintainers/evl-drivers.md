+++
title = "EVL: Drivers with Out-of-Band File Operations"
paths = []
symbols = [
    "oob_poll",
    "compat_oob_ioctl",
    "compat_ptr_oob_ioctl",
    "oob_poll_wait",
    "evl_file",
    "evl_open_file",
    "evl_release_file",
    "evl_get_file",
    "evl_put_file",
    "evl_get_fileref",
    "evl_poll_watch",
    "evl_signal_poll_events",
    "DMA_OOB_INTERRUPT",
    "DMA_OOB_PULSE",
]
+++

# EVL: Drivers with Out-of-Band File Operations

EVL has no separate driver model. A real-time driver is a regular Linux
character driver, anywhere in the tree, that additionally fills
`oob_ioctl`, `oob_read`, `oob_write`, `oob_poll` and `compat_oob_ioctl` in its
`struct file_operations`. The same driver therefore has in-band and out-of-band
entry points operating on the same device state.

This note is selected by `evl_open_file()`, `evl_release_file()` and the other
identifiers a driver needs once it has out-of-band operations, not by the
`oob_ioctl`, `oob_read` and `oob_write` names: libevl has userspace calls of
the same names.

## Two sets of entry points

Source: https://v4.xenomai.org/core/drivers/;
https://v4.xenomai.org/core/kernel-api/function_index/.

- The `oob_*` handlers run on the out-of-band stage, called by real-time
  threads. They use the EVL kernel API and the few kernel services that are
  safe out-of-band, and nothing else. Section 3 of the core guide lists what
  they must not call.
- `open`, `release`, `mmap` and the regular `ioctl`, `read`, `write` and
  `poll` run in-band and must not call the out-of-band-only EVL services
  (`evl_wait_flag()`, `evl_lock_kmutex()`, `evl_down()` and the like).
- State that both sets touch is protected by a `hard_spinlock_t`, or by a
  `struct evl_stax` when the sections are long. A regular mutex or spinlock
  taken in the in-band handlers does not exclude the `oob_*` handlers; a patch
  that relies on one for data both sides use has a `Critical` race.
- For each field of the driver's private data that a patch touches, check
  which entry points read and write it, on which stage, and under which lock.

## File lifetime

Source: https://v4.xenomai.org/core/kernel-api/file/; `include/evl/file.h`.

- `open()` calls `evl_open_file()` on a `struct evl_file` that lives as long
  as the `struct file`, normally embedded in the driver's per-file data.
- `release()` calls `evl_release_file()`. It blocks until every out-of-band
  operation that still holds a reference to the file has finished. The order
  in `release()` is: wake up or flush out-of-band waiters (for example
  `evl_destroy_flag()` or `evl_flush_wait()`), then `evl_release_file()`, then
  free the per-file data. Freeing before `evl_release_file()` is a
  use-after-free (`Critical`); releasing without unblocking waiters first hangs
  `close()` (`High`).
- A file descriptor received as an argument of an out-of-band request is
  resolved with `evl_get_file()` and released with `evl_put_file()` on every
  path, including the error paths. The regular `fdget()` family is not used
  from `oob_*` handlers.

## Interrupts and wake-ups

Source: https://v4.xenomai.org/core/kernel-api/interrupts/;
https://v4.xenomai.org/core/kernel-api/flag/.

- A driver that serves real-time threads requests its interrupt with
  `IRQF_OOB`. The handler runs out-of-band with hard interrupts off; it signals
  waiters with the `_nosched` or regular wake-up services and the core
  reschedules on interrupt exit.
- From thread context, a wake-up is followed by `evl_schedule()` after all
  locks are dropped.
- An in-band interrupt handler or workqueue may wake out-of-band waiters
  (the wake-up side works from either stage). The reverse is not possible
  directly: out-of-band code reaches in-band waiters through
  `evl_call_inband()` or `irq_work_queue()`.

## Bus and helper subsystems

Source: https://v4.xenomai.org/core/drivers/gpio/;
https://v4.xenomai.org/core/drivers/spi/.

- GPIO lines are usable out-of-band only on controllers whose `get()` and
  `set()` neither sleep nor take regular spinlocks. Out-of-band support for a
  `gpio_chip` that can sleep (`can_sleep`) is wrong.
- SPI, DMA and network drivers gain out-of-band support behind their own
  `CONFIG_*_OOB` option. The out-of-band path of such a driver is reviewed
  against the same rules as an `oob_*` handler, and the in-band path must keep
  working when the option is off.
