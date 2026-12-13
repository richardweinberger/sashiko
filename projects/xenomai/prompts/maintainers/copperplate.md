+++
title = "Xenomai 3: Copperplate and the API Skins"
paths = [
    "lib/copperplate/",
    "lib/boilerplate/",
    "lib/alchemy/",
    "lib/psos/",
    "lib/vxworks/",
    "lib/trank/",
    "lib/smokey/",
    "include/copperplate/",
    "include/boilerplate/",
    "include/alchemy/",
    "include/psos/",
    "include/vxworks/",
    "include/trank/",
    "include/smokey/",
    "include/mercury/",
]
symbols = [
    "CANCEL_DEFER",
    "CANCEL_RESTORE",
    "threadobj_*",
    "syncobj_*",
    "heapobj_*",
    "__moff*",
    "__mptr_nullable",
    "dref_type",
    "mainheap_ref",
    "mainheap_deref",
    "fnref_*",
    "push_cleanup_lock",
    "pop_cleanup_lock",
]
+++

# Xenomai 3: Copperplate and the API Skins

Copperplate is the layer the API skins (alchemy, psos, vxworks) are built on.
It runs on two cores: Cobalt, and Mercury, where the same code runs on plain
Linux threads. boilerplate holds the helpers both share. Everything here is
userspace.

## Two cores, several configurations

Source: `configure.ac`; `include/boilerplate/wrappers.h`;
`include/mercury/boilerplate/wrappers.h`.

- Code is written once for both cores. On Mercury, `__RT(f)` and `__STD(f)`
  both expand to plain `f`. A construct that only makes sense on Cobalt (a
  Cobalt system call, a `cobalt_*` function, a mode switch) goes under
  `#ifdef CONFIG_XENO_COBALT` or into the per-core file
  (`threadobj.c` has both variants side by side). A Cobalt-only call in common
  code breaks the Mercury build (`Medium`).
- Inside these libraries a POSIX call names its target: `__RT(f)` is the
  real-time service of the core, `__STD(f)` the C library's function. The
  libraries are not linked with `--wrap`, so on Cobalt a bare
  `pthread_mutex_lock()`, `sem_wait()` or `write()` is the C library's and
  makes a real-time caller leave primary mode (`High`).
- Features are configured at build time: `--enable-pshared`
  (`CONFIG_XENO_PSHARED`), `--enable-registry`, `--enable-async-cancel`
  (`CONFIG_XENO_ASYNC_CANCEL`), `--enable-debug`. A change has to build and
  work with each of them on and off.

## Cancellation

Source: `include/boilerplate/lock.h`.

- A skin service wraps its body in `CANCEL_DEFER(svc)` and
  `CANCEL_RESTORE(svc)`. Between them, cancellation is deferred, and inner
  copperplate and boilerplate routines rely on that. Every return path between
  the two, error paths included, passes through `CANCEL_RESTORE()`; an early
  `return` that skips it leaves the thread's cancel type changed (`High`).
- The lock macros state their assumption in their name. `*_nocancel` means the
  protected code reaches no cancellation point. Plain `read_lock()` and
  `write_lock()` are for code that may reach one, and are enclosed in
  `push_cleanup_lock()` / `pop_cleanup_lock()` so that cancellation releases
  the lock. `*_safe` disables cancellation for the section.
- A patch that adds a blocking call or another cancellation point inside a
  `_nocancel` section, or takes a plain lock without the cleanup handler, can
  leave the lock held forever when the thread is cancelled (`High`).

## Thread and synchronization objects

Source: `include/copperplate/threadobj.h`; `lib/copperplate/threadobj.c`;
`include/copperplate/syncobj.h`; `lib/copperplate/syncobj.c`.

- `threadobj_lock()` and `threadobj_unlock()` protect a thread's control
  block. Services that take a thread as argument look it up, lock it, and must
  cope with it being deleted concurrently.
- `syncobj_lock()` protects a synchronization object and fails when the
  object was deleted, which is how a service learns that its handle is stale.
  Its result is checked. After `syncobj_destroy()`, or after a wait returns an
  error saying the object is gone, the object is not touched again, not even to
  unlock it.
- `syncobj_wait_grant()` and `syncobj_wait_drain()` release the object lock
  while waiting and hold it again on return. State read before the wait is
  re-read after it.
- Where a service holds a `syncobj` lock and a `threadobj` lock together,
  check the order of the new nesting against the existing ones in the same
  file with `git_grep`; the tree does not document one order to rely on.
- Services return `-EPERM` when called from a context that may not block, as
  told by `threadobj_irq_p()` and `threadobj_current()`. A new blocking service
  keeps that check, and its `@apitags{}` line says which contexts are allowed.

## Shared memory (`--enable-pshared`)

Source: `include/boilerplate/scope.h`; `include/copperplate/heapobj.h`;
`include/copperplate/reference.h`; `lib/copperplate/heapobj-pshared.c`.

With `--enable-pshared`, objects live in a heap that several processes map,
each at a different address.

- An object in the main heap does not store pointers to other heap objects.
  It stores offsets: a field is declared with `dref_type()`, written with
  `__moff()` and read with `__mptr()` (`__moff_nullable()` and
  `__mptr_nullable()` when it can be NULL). A raw pointer stored in a shared
  object is valid only in the process that stored it (`Critical`).
- A handle given to the application for a shared object goes through
  `mainheap_ref()` and comes back through `mainheap_deref()`.
- Function pointers are never stored. They are registered with
  `fnref_register()` and stored and called through `fnref_put()` and
  `fnref_get()`, because code addresses differ between processes too.
- Shared objects are allocated from the main heap (`xnmalloc()`, `xnfree()`)
  and private ones from the private pool (`pvmalloc()`, `pvfree()`). Process
  private data referenced from a shared object, such as a file descriptor, a
  `pthread_t` or a pointer returned by `malloc()`, is the same defect as a raw
  pointer.
- These macros are the identity without `--enable-pshared`, so a mistake
  compiles and works in the default build. Judge the code as if pshared were
  on.
- A lock inside a shared object must itself be process-shared. Its attribute
  is set with `pthread_mutexattr_setpshared(&attr, mutex_scope_attribute)`,
  which follows the build configuration; a lock initialized with default
  attributes works only in the process that created it.

## Skins

Source: `lib/alchemy/`; `lib/psos/`; `lib/vxworks/`;
`lib/copperplate/init.c`.

- Each public service documents its calling context with `@apitags{}`. A
  change that makes a service block, or switch mode, where it did not before
  updates the tag.
- The psos and vxworks skins emulate the error codes and corner cases of the
  original systems. A "cleanup" that replaces an emulated status with a POSIX
  errno changes behavior for ported applications.
- Each API has its own tick unit and its own special values for "no wait"
  and "wait forever". Timeouts are converted through the `clockobj_*` helpers;
  check a new conversion for overflow and for both special values.
