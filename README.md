# BTR audits

Internal audits of the BTR AIMM: an oracle-priced, multi-asset AMM with coverage-based LP
protection. Internal reviews and third-party reports both land here.

Read [`DISCLOSURE.md`](DISCLOSURE.md) first. It says what is published and what is held, and why.
The short version: the method is public, open findings are not.

## What is here

- [`METHODOLOGY.md`](METHODOLOGY.md) — how a review round is actually run. Lens assignment, the
  refute-first protocol, what counts as evidence, and the stop rule that decides when a campaign is
  finished rather than merely quiet.
- [`method/SKILL.md`](method/SKILL.md) — the orchestration a round follows.
- [`method/finding-template.md`](method/finding-template.md) — the required finding and report format: numbers with their provenance, and a proof that fails on the fix.
- [`method/landscape.md`](method/landscape.md) — every source the toolkit was built from, each
  cloned repository read at a pinned commit. It records what was rejected and
  why, not only what was taken.
- `reports/third-party/` — vendor reports, published under the disclosure rule.
- `reports/internal/` — one internal security review per pool version (v1, v2.0, v2.1, v2.2, and v2.3, which
  is deployed, under review and not active): scope with commits, compiler settings, deployed addresses and library
  links, then the on-chain findings that can be published. Findings that affect deployed code are
  published after remediation. Internal reviews are not independent third-party audits.

## Scope boundary

Only the on-chain Solidity contracts and their on-chain observable behaviour are in scope. Off-chain
software is not covered by any report here.

## The finding that motivated publishing this

Measured duplication between this toolkit and the public corpus is **88 to 90 percent**. Nearly
everything in a private audit checklist is already written down somewhere public, and the residual
is small enough to count.

That has an uncomfortable implication and a useful one. The uncomfortable one: a checklist is not an
edge, and treating one as proprietary mostly protects the illusion. The useful one: if the checklist
is common property, the thing that separates a review that finds the bug from one that does not is
the *process* — how the work is split, how a claim is refuted, what makes a reviewer stop.

So the process is the part worth publishing, and it is what is here.

## Stop rule

A review stops when successive independent passes over the candidate code, each through a different
lens and each run after the last fix, file no new verified finding of Medium severity or higher, with every
reviewer's target set enumerated and marked. Any new or materially changed surface reopens review for
every path it touches. A pass that cannot show its coverage does not count as clean.

`METHODOLOGY.md` carries the reasoning.

## Source of truth

This repository is a one-way, read-only mirror; pull requests here are not merged.
