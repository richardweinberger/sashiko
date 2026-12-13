+++
title = "Xenomai 3: User/Kernel ABI"
paths = [
    "include/cobalt/uapi/",
    "include/rtdm/uapi/",
    "kernel/cobalt/arch/*/include/asm/xenomai/uapi/",
    "kernel/cobalt/posix/syscall32.c",
    "kernel/cobalt/posix/syscall32.h",
    "kernel/cobalt/include/asm-generic/xenomai/syscall32-table.h",
    "kernel/cobalt/posix/compat.c",
    "kernel/cobalt/time.c",
]
symbols = [
    "XENOMAI_ABI_REV",
    "sc_cobalt_*",
    "__NR_COBALT_SYSCALLS",
    "__COBALT_CALL32emu_THUNK",
    "XN_USE_TIME64_SYSCALL",
    "cobalt_get_timespec64",
    "cobalt_put_timespec64",
    "__xn_feat_*",
    "XENOMAI_FEAT_DEP",
]
+++

# Xenomai 3: User/Kernel ABI

The headers under `include/cobalt/uapi/`, `include/rtdm/uapi/` and
`kernel/cobalt/arch/*/include/asm/xenomai/uapi/` are compiled into both the
kernel and the libraries. There is one copy; `scripts/prepare-kernel.sh` links
it into the kernel tree. Kernel and userspace are built and installed
separately, so a mismatch between them is a normal situation the ABI revision
has to catch.

## ABI revision

Source: `kernel/cobalt/arch/*/include/asm/xenomai/uapi/features.h`;
`include/cobalt/uapi/asm-generic/features.h`;
`doc/asciidoc/TROUBLESHOOTING.COBALT.adoc`.

- `XENOMAI_ABI_REV` is defined per architecture. libcobalt sends it when it
  binds to the core, and the core refuses a different value. This check is the
  only thing standing between an old library and a changed structure.
- A change to the layout or the meaning of an existing shared structure, or
  to the arguments or semantics of an existing system call, bumps
  `XENOMAI_ABI_REV` on every architecture it affects, in the same commit.
  Without the bump the mismatch goes undetected and corrupts memory
  (`Critical`).
- The arm and arm64 revisions are kept equal, because arm64 kernels run arm
  userspace.
- Adding a system call does not require a bump: an old library never issues
  the new number, and a new library on an old kernel gets `-ENOSYS`.
- The ABI is meant to change only between major releases and their release
  candidates. A bump in a patch aimed at a stable branch needs a strong
  reason in the commit message.
- Feature bits (`__xn_feat_*`) describe build-time properties both sides must
  agree on, such as SMP support. A new one is added to the mandatory or
  optional set deliberately; check which.

## Shared structures

Source: `include/cobalt/uapi/sched.h`; `include/rtdm/uapi/serial.h`;
`include/cobalt/uapi/kernel/`.

- Fields use fixed-size types (`__u32`, `__s32`, `__u64`). `long`, `size_t`,
  pointers, `time_t` and `enum` in a shared structure give 32-bit and 64-bit
  userspace different layouts.
- Layouts are made identical for 32-bit and 64-bit by explicit padding, also
  where a 64-bit field would otherwise be aligned differently on x86-32.
  Check new fields for implicit holes.
- A field that is retired stays in place as a reserved field. Removing or
  reordering fields moves the ones behind them.
- User-visible headers do not include kernel-internal headers and build in a
  plain userspace compile.
- Structures mapped into userspace (the umm heaps: thread mode window, mutex
  and semaphore state, the vDSO data) are read by userspace without a system
  call. A change to how the kernel updates them needs the matching change in
  `lib/cobalt/`, and usually an ABI bump.

## System call numbers

Source: `include/cobalt/uapi/syscall.h`;
`kernel/cobalt/arch/*/include/asm/xenomai/syscall32.h`.

- `sc_cobalt_*` numbers are dense and append-only. A new call takes the next
  free number. Retired numbers stay marked in a comment and are never reused.
- The highest number stays below `__NR_COBALT_SYSCALLS`, which is a power of
  two; raising that limit changes the compat numbering as well.

## Time and y2038

Source: `kernel/cobalt/time.c`; `kernel/cobalt/posix/`;
`lib/cobalt/wrappers_time64.c`; `testsuite/smokey/y2038/`.

A service that takes or returns a time value exists in two forms, and a change
to one almost always applies to the other:

- the original call, using `struct __kernel_old_timespec` through
  `cobalt_get_old_timespec()` and `cobalt_put_old_timespec()`;
- a `*64` call with its own `sc_cobalt_*64` number, using
  `struct __kernel_timespec` through `cobalt_get_timespec64()` and
  `cobalt_put_timespec64()`.

A new time-related service needs all of: the `*64` system call, a compat thunk
where the layout differs for 32-bit callers, the userspace dispatch in
`lib/cobalt/` (`XN_USE_TIME64_SYSCALL`), the `COBALT_DECL_TIME64()` and
`COBALT_IMPL_TIME64()` wrappers with their entry in
`lib/cobalt/cobalt-glibc-time64.wrappers`, and a case in the `y2038` smokey
test. A missing piece is `Medium`; a 64-bit time value truncated through the
old structure is `High`.

## Compat system calls

Source: `kernel/cobalt/posix/syscall32.c`; `kernel/cobalt/posix/compat.c`;
`include/cobalt/kernel/compat.h`.

- A system call needs a `COBALT_SYSCALL32emu()` variant whenever one of its
  arguments is, or points to, something laid out differently for a 32-bit
  caller: pointers inside structures, `long`, `struct timeval`, `sigset_t`,
  `struct sigevent`, `struct mq_attr`, `struct msghdr`, `struct iovec`.
- The variant converts with the `sys32_get_*()` and `sys32_put_*()` helpers
  and then calls the same `__cobalt_*` function as the native handler. Logic
  duplicated in the compat variant drifts; flag it.
- A native handler changed without its compat sibling (new argument, new
  error path, new validation) is `Medium`, or `Critical` when the missing part
  is a bounds or permission check.
