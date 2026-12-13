+++
title = "Xenomai Ecosystem Conventions"
paths = [
    "*",
]
+++

# Xenomai Ecosystem Conventions

Rules that hold for every tree of the ecosystem: Dovetail, the EVL core,
Xenomai 3 and libevl.

## Submission

Source: `CONTRIBUTING.md` of the Xenomai 3 tree; https://v4.xenomai.org/contributing/.

- Patches for all trees are posted to `xenomai@lists.linux.dev`. The subject
  alone does not always say which tree a patch is for; the paths do.
- Every commit carries a `Signed-off-by:` with a real name (DCO).
- One fix, one refactoring or one feature per patch. Flag a patch that mixes a
  functional change with unrelated cleanup, and a series in which the tree does
  not build or work after an intermediate patch (`Medium`).
- A patch that fixes a bug present in a stable branch should say so in the
  cover letter or below the `---` line. A missing note is not a defect of the
  commit itself.

## Coding style

Source: `CONTRIBUTING.md`; https://v4.xenomai.org/contributing/.

- The Linux kernel coding style applies to all code, userspace included:
  libcobalt, copperplate, the skins, libevl, the tools and the tests. Do not
  expect or suggest a userspace convention such as GNU style or 4-space
  indentation.
- Every new file needs a license statement and a copyright notice. The EVL core
  and Dovetail are `GPL-2.0`, EVL UAPI headers are
  `GPL-2.0 WITH Linux-syscall-note`, and all of libevl is `MIT`. A new libevl
  file under another license, or a new kernel file without an SPDX tag, is a
  `Medium` finding.

## Subject prefixes

Source: commit history of each tree.

- Subjects start with a path-like prefix naming the changed component. Check
  the convention with `git_log` on the changed files instead of assuming the
  Linux one.
- Xenomai 3: `cobalt:`, `cobalt/rtdm:`, `lib/cobalt:`, `lib/copperplate:`,
  `drivers/net:`, `testsuite/smokey/<test>:`, `prepare-kernel.sh:`, `ci:`.
- EVL core: `evl/thread:`, `evl/net: dev:`, `evl/sched: quota:`, `uapi/evl:`,
  `drivers/evl: latmus:`. Dovetail changes to a kernel component name it and add
  `dovetail`: `x86: dovetail:`, `net: dovetail:`, `lockdep: dovetail:`.
- libevl: `lib:`, `lib/proxy:`, `utils: net:`, `tests: <test>:`, `latmus:`,
  `build:`.
- A prefix that names a component the patch does not touch is a `Low` finding.

## Branches and history

Source: https://v4.xenomai.org/devprocess/; `CONTRIBUTING.md`.

- In the Dovetail and EVL kernel trees, branches named `*-rebase` are rebased
  onto new kernel releases without notice. A commit hash on such a branch is not
  stable. Do not ask for a `Fixes:` trailer that would name one, and do not
  treat a `Fixes:` trailer whose hash cannot be found there as wrong for that
  reason alone.
- Xenomai 3 `master` and `stable/v3.x.x` are not rebased; `next` is. `Fixes:`
  trailers are expected for bug fixes on `master`, and a backport to a stable
  branch refers to the `master` commit it comes from.
- libevl `master` is linear and tagged `r<serial>`; `next` is rebased.

## Portability

Source: `scripts/prepare-kernel.sh`, `.gitlab-ci.yml` and `configure.ac` of the
Xenomai 3 tree; https://v4.xenomai.org/dovetail/porting/.

- Xenomai 3 builds for x86, arm and arm64, and supports several kernel
  releases at once through `kernel/cobalt/include/asm-generic/xenomai/wrappers.h`.
  Report a kernel interface as unavailable on a supported release only with
  evidence from the tree under review: an existing version test or wrapper
  for that interface, or the history of `wrappers.h`. The tree does not
  contain the kernels, so do not guess when an interface appeared.
- 32-bit userspace on a 64-bit kernel is supported by Xenomai 3 (x86, arm64)
  and by the EVL core. A change to a system call, an ioctl or a shared
  structure has to keep the compat path working.
- Dovetail and the EVL core additionally cover riscv. Code under `arch/` for
  one architecture often has siblings in the others that need the same change.
