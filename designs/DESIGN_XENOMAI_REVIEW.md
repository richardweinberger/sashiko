# Design: Xenomai Review

## 1. Overview

Add Xenomai as a Sashiko project, so that a contributor can run
`sashiko review --project xenomai <commit-or-range>` in a checkout of any tree
of the Xenomai ecosystem. This is initial support for local review. It follows
the per-project structure in `DESIGN_MULTI_PROJECT_REVIEW.md`, with one
deliberate difference: the project does not fork a workflow, it layers on top
of the Linux one.

### 1.1 Targets

"Xenomai" names several trees. A patch targets exactly one of them, and the
rules that apply depend on which:

| Target | Tree | Kind |
|---|---|---|
| Dovetail | `gitlab.com/Xenomai/linux-dovetail` | Linux kernel tree carrying the interrupt pipeline and alternate scheduling |
| EVL core | `gitlab.com/Xenomai/xenomai4/linux-evl` | Linux kernel tree on top of Dovetail; the Xenomai 4 real-time core |
| Xenomai 3 kernel | `gitlab.com/Xenomai/xenomai3/xenomai` | The Cobalt core and RTDM drivers, linked into a Dovetail tree by `scripts/prepare-kernel.sh` |
| Xenomai 3 userspace | same tree | `libcobalt` (its own POSIX implementation), copperplate, the API skins, utilities and tests |
| libevl | `gitlab.com/Xenomai/xenomai4/libevl` | Userspace library for the EVL core |

### 1.2 Goals

1. `ProjectId::Xenomai`, selected like any other project.
2. The Linux review pipeline, guides and maintainer notes apply unchanged.
   Three of the five targets are Linux kernel code, and the general Linux
   review is the baseline the Xenomai rules refine.
3. A `projects/xenomai/prompts/` layer that teaches the reviewer what Linux
   review does not know: which target a patch is for, the two-stage execution
   model, the services that are forbidden out-of-band, the calling-context
   annotations each tree carries, and the conventions of each target.
4. Each rule in that layer cites the source file or the page of
   `v4.xenomai.org` it comes from, and every identifier a rule names exists in
   the tree it is about.

### 1.3 Non-goals

- Mailing list tracking. `projects/xenomai/mailing_lists.toml` names
  `xenomai@lists.linux.dev` and tracks nothing. A daemon would need all four
  trees as remotes of one repository and baseline rules that pick the tree
  for each series; that is follow-up work.
- Generated code notes and a benchmark suite.
- The I-pipe. Only `stable/v3.2.x` of Xenomai 3 still carries it.

## 2. Prompt overlay

A project reads its prompts from one directory, `ProjectId::prompt_dir()`, and
every `@include` resolves against it. Xenomai needs two: the Linux directory
for the stage guides, and its own.

`ProjectId::base_prompt_dir()` names the directory of the project whose
pipeline a project runs on. It is `Some("kernel")` for Xenomai and `None` for
every other project. When it is set:

- The workflow's include root is the base directory, so `callstack.md`,
  `locking.md`, `performance.md`, `false-positive-guide.md`, `severity.md` and
  the report template resolve exactly as they do for Linux.
- Maintainer notes are selected from both directories. A Dovetail patch to an
  irqchip driver gets the Linux irqchip note and the Dovetail one.
- `review-core.md` of the project's own directory is rendered into the system
  prompt as a `<project_review_guidelines>` block, after the global guidelines
  and before the maintainer notes.

The overlay is a field of the review state that is empty for Linux. The Linux
system prompt therefore stays byte-identical, which keeps its cross-stage
prefix caching and its tests intact.

`--prompts <dir>` overrides the overlay directory. The base directory always
comes from the installed prompt bundle.

### 2.1 Why not a forked workflow

Every other project owns a copy of the workflow file, about 1500 lines each.
For Xenomai a copy would start as the Linux workflow minus its newest
features and drift from there, while the Xenomai-specific part is knowledge,
not pipeline structure. The Linux stages (execution flow, resources, locking,
security, performance, hardware) are the right questions for a real-time
co-kernel; what changes is what counts as a wrong answer.

### 2.2 Userspace targets on a kernel pipeline

libevl and the Xenomai 3 libraries are userspace code reviewed by stages
written for the kernel. The core guide tells the reviewer to name the target
first and, for a userspace target, to set aside the kernel-only rules of the
Linux guides rather than force them. The locking and execution-flow stages
remain meaningful: real-time userspace has its own context rules.

## 3. Prompts

```
projects/xenomai/prompts/
  README.md
  review-core.md            always loaded
  maintainers/
    general.md              every patch
    dovetail-pipeline.md    interrupt pipeline and alternate scheduling
    dovetail-arch.md        architecture ports
    dovetail-drivers.md     irqchip, clock event, clocksource, console, net
    evl-core.md             kernel/evl
    evl-drivers.md          drivers with out-of-band file operations
    cobalt-core.md          kernel/cobalt
    cobalt-rtdm.md          RTDM core and drivers
    cobalt-abi.md           user/kernel ABI of Xenomai 3
    prepare-kernel.md       kernel integration script and build glue
    libcobalt.md            Xenomai 3 POSIX library
    copperplate.md          copperplate and the API skins
    libevl.md               libevl
```

`review-core.md` holds what applies to every target: target detection, the
execution model, the out-of-band restrictions, the rule that context
annotations are contracts, latency as a correctness property, and how the
Linux severity levels map onto real-time failures.

Maintainer notes are selected by the paths and identifiers of the diff
(`src/notes/maintainer_notes.rs`). Notes for kernel trees use identifiers as
well as paths, because a driver anywhere in a Dovetail tree can gain
out-of-band support.

## 4. Other project behavior

| Aspect | Xenomai |
|---|---|
| Workflow, stages, swarm board | Linux |
| Kernel threat model | Loaded when the tree has one |
| `MAINTAINERS` index | Off; the Xenomai 3 and libevl trees have none |
| `Fixes:` and `Signed-off-by:` analysis | Full |
| Baseline | Non-Linux: no stable or linux-next candidates |
| Release tags | `v3.3` opens a series, `v3.3.1` does not |
| Bug pipeline | Own tool names (`sashiko:xenomai_bug`) and bug id prefix (`xenomai-`); the stage prompts are the Linux ones until a daemon is set up, which is when their wording about the mainline tree gets its own Xenomai form |

## 5. Verification

- The Linux system prompt renders byte-identically with an empty overlay.
- Note selection picks the Xenomai note and the Linux note for a diff that
  matches both.
- Local reviews of known Xenomai 3 fixes, a libcobalt change, an EVL core
  change and a libevl change name the right target and load the expected
  notes.
