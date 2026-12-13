# Xenomai Review Prompts

First-party review prompts for the Xenomai real-time ecosystem, used by the
`xenomai` project profile (`--project xenomai`). The review runs locally
against a checkout of any of its trees: `linux-dovetail`, `linux-evl`,
`xenomai` (Xenomai 3) or `libevl`.

## A layer on the Linux prompts

Xenomai does not have a workflow of its own. It runs the Linux review, with the
Linux stages and guides from `projects/linux/prompts/`, and adds this directory
on top:

| Path | Loaded by |
|---|---|
| `review-core.md` | The system prompt of every stage, as a `<project_review_guidelines>` block after the Linux guidelines |
| `maintainers/*.md` | Maintainer notes, selected per patch by their `paths` and `symbols` (see `src/notes/maintainer_notes.rs`), together with the Linux maintainer notes |

There is no `severity.md`, `false-positive-guide.md` or report template here.
The Linux ones apply, and `review-core.md` says how the severity levels map
onto real-time failures.

## What goes where

`review-core.md` holds what is true for every target: how to tell the targets
apart, the in-band and out-of-band execution model, what out-of-band code must
not do, and the rule that calling-context annotations are contracts. Keep it
short, since every stage of every review reads it.

Each maintainer note covers one target or one component of it:

| Note | Target |
|---|---|
| `general.md` | Every patch: submission, style, prefixes, branches |
| `dovetail-pipeline.md`, `dovetail-arch.md`, `dovetail-drivers.md` | Dovetail |
| `evl-core.md`, `evl-drivers.md` | EVL core |
| `cobalt-core.md`, `cobalt-rtdm.md`, `cobalt-abi.md`, `prepare-kernel.md` | Xenomai 3 kernel |
| `libcobalt.md`, `copperplate.md` | Xenomai 3 userspace |
| `libevl.md` | libevl |

Only `general.md` may use `paths = ["*"]`. Notes for the kernel trees select by
`symbols` as well as `paths`, because out-of-band support is added to drivers
anywhere in the tree.

A symbol trigger must name something only one side has. The trees share
identifiers across the user/kernel boundary and between each other: the EVL
core and libevl both have `evl_wait_event()`, libevl has `oob_ioctl()` calls,
both libcobalt implementations use `COBALT_IMPL()` and `__RT()`, and
`pipeline_syscall()` is Dovetail's while `pipeline_*` names fill Cobalt. A
shared trigger loads a note that tells the reviewer the rules of the wrong
side. Check a new trigger with `git grep` in the other trees, and add the case
to `xenomai_notes_follow_the_target_of_the_patch` in `src/worker/prompts.rs`.

## Sources

Every section names the file or the page of https://v4.xenomai.org/ it comes
from, and every identifier a rule names exists in the tree it is about. Paths
are relative to the root of that tree. The tree under review is always
authoritative over these notes: when it changes, update the rule.

## Editing

Prompt content is embedded in the binary at build time and installed to
`$XDG_DATA_HOME/sashiko/prompts/<revision>/xenomai/`. For prompt iteration
without rebuilding, pass `--prompts` with the absolute path to this directory.
The Linux prompts underneath always come from the installed bundle.

## Writing a new maintainer note

Add the file under `maintainers/` with `+++` TOML front matter (`title`, plus
`paths` and/or `symbols` triggers), one rule per bullet. A rule belongs here if
it is verifiably true of the tree, names real symbols or files, cites where it
comes from, and helps decide whether a specific change is wrong. Use the
severity levels of the Linux severity guide (`Critical`, `High`, `Medium`,
`Low`) and no other vocabulary.
