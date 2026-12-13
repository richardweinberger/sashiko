+++
title = "Xenomai 3: libcobalt"
paths = [
    "lib/cobalt/",
    "include/cobalt/*.h",
    "include/cobalt/sys/",
    "include/cobalt/boilerplate/",
    "scripts/xeno-config-cobalt.in",
    "scripts/wrap-link.sh",
]
symbols = [
    "COBALT_IMPL_TIME64",
    "COBALT_DECL_TIME64",
    "__STD",
    "__WRAP",
    "__real_*",
    "XENOMAI_SYSCALL*",
    "cobalt_get_current*",
    "cobalt_assert_nrt",
]
+++

# Xenomai 3: libcobalt

libcobalt is Xenomai's own implementation of the POSIX real-time interfaces on
top of the Cobalt core. It is not glibc's NPTL, does not use NPTL's internals
and does not behave like it in the details. An application gets it by linking
with the flags `xeno-config` prints, which redirect about 120 POSIX symbols to
libcobalt at link time.

## Three names for every service

Source: `include/cobalt/wrappers.h`; `lib/cobalt/cobalt.wrappers`;
`lib/cobalt/wrappers.c`; `scripts/xeno-config-cobalt.in`.

For a wrapped service `f()`:

| Name | Macro | What it is |
|---|---|---|
| `__cobalt_f` | `__COBALT(f)`, `__RT(f)` | The Cobalt implementation |
| `__wrap_f` | `__WRAP(f)` | A weak alias of `__cobalt_f`; what the application's `f()` resolves to through `--wrap` |
| `__real_f` | `__STD(f)` | The C library's `f()` |

- Inside the Xenomai libraries, a call must say which one it means. A bare
  `pthread_mutex_lock()`, `sem_wait()`, `read()` or `printf()` in `lib/` is
  the C library's function, because the libraries themselves are not linked
  with `--wrap`. A real-time path that calls the bare name takes an NPTL lock
  or issues a Linux system call and leaves primary mode (`High`). Initialization
  and teardown code may want exactly that and says so with `__STD()`.
- Adding a wrapped service takes four coordinated changes: `COBALT_IMPL()` in
  `lib/cobalt/`, `COBALT_DECL()` in the matching `include/cobalt/` header, a
  `--wrap` line in `lib/cobalt/cobalt.wrappers`, and a weak `__real_` fallback
  in `lib/cobalt/wrappers.c`. A service with a time argument also needs the
  `_TIME64` macro variants and a line in `cobalt-glibc-time64.wrappers`. A
  missing piece shows up only at link time in some configurations (`Medium`).
- `__wrap_f` is weak on purpose, so that another library can interpose. Do not
  make it strong or call `__wrap_f` directly from inside libcobalt.
- `include/cobalt/*.h` shadow the system headers with `#include_next`. A
  declaration added there must match the C library's prototype exactly,
  attributes and `restrict` qualifiers included.

## Mode switches

Source: `lib/cobalt/internal.c`; `lib/cobalt/internal.h`;
`include/cobalt/uapi/signal.h`; `doc/asciidoc/MIGRATION.adoc`.

- A Cobalt thread that issues a Linux system call, faults or receives a Linux
  signal is relaxed to secondary mode. With `PTHREAD_WARNSW` set, the core
  sends `SIGDEBUG` (`SIGXCPU`) with a reason code. Code in `lib/` that runs in
  the real-time path of a service must not introduce a relax: no `malloc()`,
  `free()`, stdio, `syslog()`, or `__STD()` call there.
- `cobalt_assert_nrt()` marks a place that must not be reached in primary
  mode. A patch that adds an in-band-only operation to a library function that
  real-time threads may call should add it or move the operation.
- Services that fall back to the C library do so deliberately and by a fixed
  protocol: the RTDM I/O calls (`open`, `ioctl`, `read`, `write`, `recvmsg`,
  `sendmsg`, ...) try the core first and call `__STD()` when the core answers
  `-EADV` or `-ENOSYS`. A change must not turn another error into a fallback or
  swallow one of these two.
- Blocking services bracket the system call with
  `pthread_setcanceltype(PTHREAD_CANCEL_ASYNCHRONOUS, &oldtype)` and its
  restore, so that a blocked thread can be cancelled. A new blocking wrapper
  without the bracket cannot be cancelled; one that returns early without the
  restore leaves the thread asynchronously cancellable (`High`).
- `pthread_setschedparam()` and its relatives also update the C library's
  view of the thread and may switch to secondary mode. This is documented
  behavior, not a defect.

## Objects shared with the kernel

Source: `lib/cobalt/mutex.c`; `lib/cobalt/umm.c`; `lib/cobalt/init.c`;
`include/cobalt/uapi/mutex.h`; `include/cobalt/uapi/kernel/synch.h`.

- A Cobalt mutex, condition variable or semaphore is a shadow structure
  stored inside the C library's type (`pthread_mutex_t`, `pthread_cond_t`,
  `sem_t`). libcobalt checks at startup that each shadow fits. A shadow that
  outgrows the type on any supported C library and architecture corrupts the
  application (`Critical`).
- The uncontended mutex path runs in userspace: it changes the owner word in
  the shared umm heap with a compare-and-swap (`xnsynch_fast_acquire()`,
  `xnsynch_fast_release()`) and enters the kernel only on contention or when a
  flag bit says so. The kernel changes the same word. A change to either side
  is reviewed against the other, including the claim and ceiling bits, and the
  cases where the fast path is not allowed (thread in secondary mode, weak
  scheduling, debugging).
- Shared objects are referenced by an offset into the umm heap, never by a
  pointer, because process-shared objects are mapped at different addresses.
- After `fork()`, the child's handler unmaps the heaps, resets per-thread
  state and binds again. State cached in a static variable or in thread-local
  storage across `fork()` is stale in the child.
- `cobalt_get_current()` and the mode window are thread-local. On builds
  without TLS support they are slower and not valid in a thread-specific-data
  destructor.

## Signals

Source: `lib/cobalt/sigshadow.c`; `lib/cobalt/signal.c`;
`doc/asciidoc/MIGRATION.adoc`.

- libcobalt owns `SIGSHADOW` (`SIGWINCH`) and installs a handler for
  `SIGDEBUG` (`SIGXCPU`). Code that installs its own handler for either chains
  to `cobalt_sigshadow_handler()` or `cobalt_sigdebug_handler()`.
- Calling a Cobalt service from an asynchronous handler of a regular Linux
  signal is unsafe: the handler may have interrupted the same service.

## Initialization and build

Source: `lib/cobalt/init.c`; `scripts/xeno-config-cobalt.in`; `configure.ac`.

- Binding sends the ABI revision and feature set to the core and then locks
  the process memory with `mlockall(MCL_CURRENT | MCL_FUTURE)`. A change to
  the bind sequence keeps the order: nothing that needs the heaps or a Cobalt
  system call runs before the bind.
- The same source builds for x86, arm and arm64, for 32-bit and 64-bit, and
  with and without `--enable-smp`, TLS and 64-bit `time_t`. Architecture code
  goes under `lib/cobalt/arch/`.
- A file added to the build is listed in `Makefile.am`, and a file that must
  ship in the tarball in `EXTRA_DIST`.
