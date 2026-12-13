+++
title = "Xenomai 3: Kernel Integration and Build Glue"
paths = [
    "scripts/prepare-kernel.sh",
    "scripts/Kconfig.frag",
    "kernel/cobalt/Kconfig",
    "kernel/cobalt/Makefile",
    "kernel/cobalt/*/Makefile",
    "kernel/cobalt/*/Kconfig",
    "kernel/cobalt/arch/*/Kconfig",
    "kernel/cobalt/arch/*/Makefile",
    "kernel/drivers/Kconfig",
    "kernel/drivers/Makefile",
    "kernel/drivers/*/Kconfig",
    "kernel/drivers/*/Makefile",
    "kernel/cobalt/posix/gen-syscall-entries.sh",
    "kernel/cobalt/include/asm-generic/xenomai/wrappers.h",
    ".gitlab-ci.yml",
]
symbols = []
+++

# Xenomai 3: Kernel Integration and Build Glue

The kernel half of Xenomai 3 is not built in its own tree.
`scripts/prepare-kernel.sh` links it into a Dovetail-enabled Linux tree, and
the kernel build takes over from there. A file therefore has two paths: the one
in the Xenomai tree, which patches use, and the one the kernel build sees.

## Path mapping

Source: `scripts/prepare-kernel.sh`.

| In the Xenomai tree | In the kernel tree |
|---|---|
| `kernel/cobalt/` | `kernel/xenomai/` |
| `kernel/cobalt/posix/`, `rtdm/`, `dovetail/` | `kernel/xenomai/posix/`, `rtdm/`, `pipeline/` |
| `kernel/cobalt/arch/<arch>/` | `arch/<arch>/xenomai/` |
| `kernel/drivers/` | `drivers/xenomai/` |
| `include/cobalt/kernel/` | `include/xenomai/cobalt/kernel/` |
| `include/cobalt/kernel/rtdm/` | `include/xenomai/rtdm/` |
| `include/cobalt/uapi/`, `include/rtdm/uapi/` | `include/xenomai/cobalt/uapi/`, `include/xenomai/rtdm/uapi/` |
| `kernel/cobalt/trace/` | `include/trace/events/` |

- An `#include`, a `source` line in a Kconfig file or an `obj-` path in a
  Makefile is written for the kernel-tree layout. `kernel/cobalt/dovetail/` is
  `pipeline/` there. A path that only exists in the Xenomai-tree layout does
  not build.
- Only files named `Makefile`, `Kconfig`, `*.c`, `*.h`, `*.S` or `*.sh` are
  linked. A new file of another kind (a `.dts`, a firmware blob, a `.lds`
  script, a generated table) never reaches the kernel tree; flag a patch that
  adds one and references it from the build (`Medium`).
- A new directory needs its `Makefile`, its `Kconfig` if it has options, and
  the `obj-` and `source` lines in the parent directory.

## Kconfig and architectures

Source: `scripts/Kconfig.frag`; `kernel/cobalt/Kconfig`;
`kernel/cobalt/arch/`.

- `CONFIG_XENOMAI` selects `DOVETAIL`. Cobalt options are named
  `XENO_OPT_*`, driver options `XENO_DRIVERS_*`, architecture options
  `XENO_ARCH_*`. Debug options are `XENO_OPT_DEBUG_*` and are tested in code
  with `XENO_DEBUG(<name>)`.
- A driver option depends on what the driver needs from Linux (the bus, the
  regular driver it conflicts with) and compiles on x86, arm and arm64 unless
  the dependency says otherwise. A driver that includes an architecture header
  without a matching `depends on` breaks the other architectures.
- 32-bit userspace on a 64-bit kernel is `CONFIG_XENO_ARCH_SYS3264`. Code
  under `#ifdef CONFIG_XENO_ARCH_SYS3264` has to build with the option off as
  well.

## System call table generation

Source: `kernel/cobalt/posix/gen-syscall-entries.sh`;
`kernel/cobalt/posix/Makefile`.

- The system call table is generated from the `COBALT_SYSCALL(` lines found in
  the `.c` files of `kernel/cobalt/posix/`. The script requires the name and
  the mode on that line and stops the build otherwise. A reformatting patch
  that wraps such a line breaks the build.

## Supported kernels

Source: `doc/asciidoc/README.INSTALL.adoc`; `.gitlab-ci.yml`;
`kernel/cobalt/include/asm-generic/xenomai/wrappers.h`.

- The oldest supported kernel is stated in `README.INSTALL.adoc`, and CI
  builds every architecture against several Dovetail branches, from that
  release up to the current one. Check with `git_read_files` which releases
  the tree under review lists before judging a version test.
- A wrapper in `wrappers.h` for a release older than the oldest supported one
  is dead code; a patch that drops support for a release removes its wrappers
  in the same series.
- A change that adapts to a new kernel release keeps the older ones building:
  the new interface goes behind a `LINUX_VERSION_CODE` test in `wrappers.h`,
  not into the callers.
