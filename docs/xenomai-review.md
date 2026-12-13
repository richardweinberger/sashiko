# Reviewing Xenomai

Sashiko can review commits in a local checkout of any tree of the
[Xenomai](https://xenomai.org/) real-time ecosystem. Support is a pilot covering
local review only: the Xenomai mailing list is not tracked.

## Targets

"Xenomai" is several trees, and the rules a patch has to meet depend on which
one it is for:

| Target | Tree |
|---|---|
| Dovetail: the interrupt pipeline and alternate scheduling interface in the Linux kernel | <https://gitlab.com/Xenomai/linux-dovetail> |
| EVL core: the Xenomai 4 real-time core, a kernel component on Dovetail | <https://gitlab.com/Xenomai/xenomai4/linux-evl> |
| Xenomai 3: the Cobalt core, the RTDM drivers and the userspace libraries | <https://gitlab.com/Xenomai/xenomai3/xenomai> |
| libevl: the userspace library of the EVL core | <https://gitlab.com/Xenomai/xenomai4/libevl> |

The review works out the target from the paths a commit touches. You do not
select it.

## Setup

Install Sashiko from a checkout. Local review needs none of the daemon features,
and the `cache` feature is what makes `--resume` work:

```bash
cargo install --path . --locked --no-default-features --features cache --bin sashiko
```

Configure a provider as described in
[LLM Provider Configuration](llm-providers.md). Setting `kind = "xenomai"` under
`[project]` in the settings file makes `--project xenomai` the default for that
file. Without it, pass `--project xenomai` each time or set
`SASHIKO_PROJECT=xenomai`.

## Reviewing commits

Run the review from inside the checkout the commit belongs to:

```bash
# Review the latest commit
sashiko review --project xenomai

# Review one commit
sashiko review --project xenomai e8259ceec

# Review a range; each commit is checked separately
sashiko review --project xenomai HEAD~3..HEAD

# Machine-readable output for an agent
sashiko review --project xenomai --agent HEAD
```

One Sashiko process reviews one repository. To review a series that spans two
trees, for example a kernel change in `linux-evl` and its user in `libevl`, run
one review in each checkout.

## What the review covers

Xenomai runs the Linux review: the same stages, guides and maintainer notes that
`--project linux` uses. Three of the targets are Linux kernel code, and the
general kernel review is the baseline. On top of it the review loads the Xenomai
prompts in [`projects/xenomai/prompts/`](../projects/xenomai/prompts/):

- **Target detection.** Which tree the commit is for, and, for the two
  userspace targets, which kernel-only rules do not apply.
- **The execution model.** Linux masks interrupts only virtually under
  Dovetail, and out-of-band (Xenomai 3: primary mode) code can preempt in-band
  code anywhere. Data shared between the two needs hard interrupt masking and
  hard spinlocks.
- **Out-of-band restrictions.** Code that can run out-of-band may not sleep,
  take regular kernel locks, allocate, or wake in-band waiters directly.
- **Calling-context annotations.** `@coretags{}` and `@apitags{}` in
  Xenomai 3, the assertions (`primary_mode_only()`, `oob_context_only()`, ...),
  and the stage each EVL and libevl service is documented for are treated as
  contracts.
- **Per-target rules**, selected by the files and identifiers in the diff: the
  Dovetail pipeline, architecture ports and interrupt-path drivers; the EVL
  core and drivers with out-of-band file operations; the Cobalt core, RTDM
  drivers, the Xenomai 3 user/kernel ABI and the `prepare-kernel.sh`
  integration; libcobalt, copperplate and the API skins; libevl.
- **libcobalt is not glibc.** Xenomai 3's libcobalt is its own POSIX
  implementation, reached through link-time wrapping. libevl ships another
  POSIX layer of the same name. The review keeps both apart from each other
  and from NPTL.

## Limits

- No mailing list tracking and no daemon setup yet.
  `projects/xenomai/mailing_lists.toml` names `xenomai@lists.linux.dev` with
  tracking off.
- No generated code notes for the Xenomai trees. In a Dovetail or EVL kernel
  tree, the Linux code notes still apply when a notes set matches the kernel
  release.
- The `MAINTAINERS` index is not used.
- The I-pipe, which only `stable/v3.2.x` of Xenomai 3 still carries, is not
  covered.
- The prompts were written against Xenomai 3.3, Dovetail and the EVL core for
  Linux 7.3, and libevl r63. The tree under review is always authoritative;
  if a rule no longer matches it, the rule is what needs fixing.
