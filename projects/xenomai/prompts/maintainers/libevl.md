+++
title = "libevl"
paths = [
    "evl/lib/",
    "evl/include/",
    "evl/tests/",
    "cobalt/",
    "latmus/",
    "tidbits/",
    "meson.build",
    "meson_options.txt",
]
symbols = [
    "evl_attach_self",
    "evl_attach_thread",
    "evl_signal_event",
    "evl_get_sem",
    "evl_put_sem",
    "evl_wait_flags",
    "evl_post_flags",
    "evl_alloc_block*",
    "evl_free_block*",
    "evl_printf",
    "evl_set_thread_mode",
    "EVL_ABI_PREREQ",
]
+++

# libevl

libevl is the userspace side of the EVL core. `evl/lib/` is the native API
(`evl_*`), `cobalt/` a POSIX layer built on it, and `latmus/`, `utils/`,
`tidbits/` and `evl/tests/` are tools, examples and tests. The build system is
meson. All of it is MIT licensed and follows the kernel coding style.

## Stage of each call

Source: https://v4.xenomai.org/api/evl/function_index/;
https://v4.xenomai.org/api/evl/thread/.

Every libevl call is documented as one of four kinds. Reviewing a change to a
call, or code that uses one, starts with knowing which:

- **Switches the caller out-of-band** if it is not already: the blocking
  services such as `evl_lock_mutex()`, `evl_timedlock_mutex()`,
  `evl_get_sem()`, `evl_wait_flags()`, `evl_poll()`, `evl_sleep_until()`,
  `evl_usleep()`, `evl_alloc_block()`, `evl_free_block()`, `oob_read()`,
  `oob_write()`, `oob_ioctl()`.
- **Switches the caller in-band**: everything that creates, opens, closes or
  configures an object, for example `evl_create_mutex()`, `evl_new_mutex()`,
  `evl_new_event()`, `evl_init_heap()`, `evl_detach_self()`,
  `evl_set_mutex_ceiling()`. These never belong in a time-critical loop; a
  patch to a test, a tool or an example that calls one there has a `High`
  defect, because it makes the loop measure the stage switch.
- **Never switches**: `evl_unlock_mutex()`, `evl_wait_event()`,
  `evl_signal_event()`, `evl_put_sem()`, `evl_post_flags()`,
  `evl_read_clock()`, `evl_printf()`, `evl_get_state()`,
  `evl_set_schedattr()`.
- A change inside the library that adds a regular system call, an allocation
  or a C library lock to a call of the first or third kind turns it into an
  in-band switch for every user (`Critical`). Check the whole call path, the
  error paths included.

## Threads

Source: https://v4.xenomai.org/api/evl/thread/;
https://v4.xenomai.org/api/evl/init/.

- A thread calls `evl_attach_self()` or `evl_attach_thread()` before any
  other EVL service. `evl_init()` runs first, explicitly or implicitly; it
  locks the process memory with `mlockall()` and checks the ABI.
- `evl_switch_oob()` and `evl_switch_inband()` are heavyweight and exist for
  special cases. Application-style code that calls them to "enter real-time
  mode" is usually wrong: the blocking services switch by themselves.
- `pthread_setschedparam()` does not change a thread's EVL scheduling
  attributes; `evl_set_schedattr()` does.
- The health monitor flags `EVL_T_WOSS` (stage switch), `EVL_T_WOLI` (locking
  inconsistency), `EVL_T_WOSX` (stage exclusion) and `EVL_T_WOSO` (schedule
  overrun) make the core notify the thread, by default with `SIGDEBUG`
  (`SIGXCPU`). A test that enables one installs a handler, or the notification
  kills the process.

## Synchronization and memory

Source: https://v4.xenomai.org/api/evl/mutex/;
https://v4.xenomai.org/api/evl/event/;
https://v4.xenomai.org/api/evl/heap/;
https://v4.xenomai.org/api/evl/proxy/.

- Only the owner unlocks an `evl_mutex`, and a thread does not switch in-band
  while holding one. A path that holds an EVL mutex across a regular system
  call, `printf()`, `malloc()` or a call of the in-band kind is a priority
  inversion (`High`).
- An `evl_event` is always used with the same `evl_mutex`, and
  `evl_signal_event()` is called with that mutex held. The wait is in a loop
  that tests the condition again.
- Output from a real-time thread goes through `evl_printf()`,
  `evl_eprintf()` or `evl_print_proxy()`, not stdio.
- Dynamic memory in a time-critical path comes from an `evl_heap`
  (`evl_alloc_block()`, `evl_free_block()`), not `malloc()`. The `_unlocked`
  heap variants are for a heap used by one thread; mixing them with the locked
  ones on the same heap is a race (`High`).
- Timeouts are absolute dates on the object's clock. A relative timeout
  computed without reading the clock first, or with `CLOCK_REALTIME` semantics
  on a monotonic clock, is wrong.

## Elements and file descriptors

Source: https://v4.xenomai.org/api/evl/.

- Every EVL object is a file descriptor backed by an element under
  `/dev/evl/`. A descriptor is closed on every error path; a leak keeps the
  element and its name alive.
- Names are unique per element class. `EVL_CLONE_PUBLIC` makes the element
  visible in `/dev/evl/`, `EVL_CLONE_PRIVATE` does not; a name starting with
  `/` forces public. Tests and tools include the pid in names so that parallel
  runs do not collide.
- Out-of-band I/O uses `oob_read()`, `oob_write()` and `oob_ioctl()` on a
  descriptor of a driver that implements the out-of-band operations. Regular
  `read()`, `write()` and `ioctl()` on the same descriptor switch in-band.

## The POSIX layer in `cobalt/`

Source: `cobalt/include/cobalt/wrappers.h`; `cobalt/lib/`.

- `cobalt/lib/` implements POSIX services (threads, mutexes, condition
  variables, semaphores, message queues, clocks, timers) on the EVL core, as a
  library named `libcobalt`. Each service `f()` is implemented as
  `cobalt_f()` and declared with `COBALT_IMPL()` and `COBALT_DECL()`;
  `__RT(f)` and `__COBALT(f)` name it. Applications reach it through headers
  that shadow the standard ones, not through linker wrapping.
- This is not Xenomai 3's `lib/cobalt`, although names and macros overlap.
  There is no Cobalt kernel core, no `--wrap`, no `__STD()` and no
  `__real_` symbol here. Do not apply the rules of the Xenomai 3 libcobalt
  note to this code, and do not treat either library as glibc's NPTL.
- Inside `cobalt/lib/`, a plain `pthread_mutex_lock()` is the C library's
  function and `__RT(pthread_mutex_lock)`, which expands to
  `cobalt_pthread_mutex_lock`, the real-time one. A real-time path that
  calls the plain form has an in-band switch (`High`).
- The POSIX objects are overlaid on the C library's types
  (`pthread_mutex_t`, `pthread_cond_t`, `sem_t`). `cobalt/lib/internal.h`
  asserts at build time that each descriptor fits. A new overlaid type needs
  the same assertion, and a patch must not weaken an existing one: a
  descriptor larger than the standard type corrupts application memory
  (`Critical`).
- `cobalt/lib/compat/` holds the Xenomai 3 compatibility services and is
  built only with the `compat` meson option. A change must build with the
  option on and off.

## ABI and versions

Source: `evl/include/evl/version.h`; `evl/lib/intrinsics/sys.c`;
https://v4.xenomai.org/core/under-the-hood/abi/.

- `EVL_ABI_PREREQ` is the kernel ABI revision this libevl needs. The build
  fails if the installed UAPI headers do not cover it, and `evl_init()` fails
  with `-ENOEXEC` if the running kernel does not.
- A change that uses a new kernel interface raises `EVL_ABI_PREREQ` in the
  same commit. A change that raises it drops support for older kernels and
  says so in the commit message.
- `__EVL__` is the API revision of the library. A change to the signature or
  the documented behavior of a public `evl_*` call bumps it.
- UAPI structures come from the kernel headers (`uapi/evl/`). libevl does not
  carry private copies of them.
