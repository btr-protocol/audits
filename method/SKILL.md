<!-- Generated file. Do not edit here. -->

---
name: amm-audit
description: BTR AIMM audit orchestrator — lean multi-lens rounds to convergence on an oracle-priced multi-asset AMM. Economic risk first (undercoverage, contagion), then oracle, governance, code. Use for every BTR audit round.
---

> 2026-11-11: `METHODOLOGY.md` §0 (amendments in force) overrides this file where they differ — launch stop rule = zero verified Medium+, production-build measurements.


# amm-audit

Distilled from the public-source sweep (per-source duplication and verdicts:
[`landscape.md`](landscape.md)), plus a generic Solidity checklist set and the scope brief.
Generic material is kept ONCE, here. Rule: **high reward, low effort** — agents are the expensive
resource; grep, forge and cast are cheap.

## 0. Token discipline (binding)

- **Allocate reviewers by shared mutable state, not by file.** One lens owns one coupled-state
  group. Never one agent per file, per page, per module.
- **A bounded number of finders and refuters per finding per round.** A second refuter at CRITICAL/HIGH. The validation floor is `METHODOLOGY.md` M6.
- Agents load exactly: the scope brief + their lens section + the one checklist they own. No transcript
  history, no "for context" dumps. Output = structured JSON; the orchestrator writes the ledger.
  Every lens **enumerates its target set before analysing it** and marks each entry done or
  `N/A <reason>`; an unmarked entry is an unfinished pass, never a clean one.
- Deterministic work is a script, not an agent: entry-point census, live-state snapshot
  ledger merge, static-tool filtering, test baselines.
- Re-passes are **delta-only**: round N+1 re-reads only (a) sites with findings in round N,
  (b) files no lens logged in the coverage record, (c) every fix diff. A clean file is not re-read.
- **Carry the path, withhold the verdict.** A re-pass agent gets what round N *explored* ("traced
  the toll through `_covToll`; never opened the σ path"), never what it *concluded*: a verdict in the
  prompt is re-confirmed, not re-tested. Brief adversarially — on an upheld finding, what adjacent
  bug does that analysis hide; on a refuted one, what enabler makes it live. "Safe, because X" on a
  new path is a complete pass. Inventing a finding to fill a round is not, and it breaks the stop.
- A workflow too large to read between phases is wrong; split by phase and read results between.

## 1. Loop

```
P0 understand  → scope brief, concepts, invariants, assumptions, live state (once; refresh on change)
P1 align       → docs ↔ code, claims as INTENT-n → BEHAVIOR-n @ path:line (once; delta after fixes)
P2 hypothesise → one falsifiable line each, settle-by named
P3 round N     → find (lenses) → dedup (key) → refute → verdict + ledger + coverage record (then re-derive the front-door ledger and run the consistency check)
P4 fix         → owner ships; every fix diff gets a delta re-review (differential lens)
P5 converge    → stop = every cell at its pass budget AND the latest full round over all cells with zero
                 verified Medium+ (`METHODOLOGY.md §0` A4); clean in the `§10` item 0 sense (zero open
                 leads, errors or unexecuted proofs, every finder target set enumerated and marked). Its
                 qualifiers and the coverage-floor block: `§10` and `§3`
```

Concept (economic/oracle/governance) rounds and code rounds run as two tracks inside one round;
the concept track leads because the owner's stated core risk is financial, not exploit.

## 2. Eyes budget

Score each entry point once in the scope's entry-point table: +1 value moves, +1 external call or
callback, +1 custom math or oracle read, +1 privileged/upgrade, +1 replaces a classical invariant
(swap, withdraw, flash, liability swap, haircut, toll). Eyes = independent lens passes that log
file:line in the coverage record:

| score | required lenses |
|---|---|
| 1–2 | **base set**: accountant (LN-20), attacker (LN-21), verifier-hunter (LN-22), refuter (LN-30) |
| 3 | + oracle-skeptic (LN-11) *or* governor (LN-12), whichever owns the state · + gap-hunter (LN-23) |
| 4–5 | the above + economist (LN-10) + a 2nd refuter |

Floor: **the base set on every line in scope, the full set on every hot path.** Hot paths, fixed so the tier is not re-argued:
`swap`/`batchSwap`, deposit/mint, withdraw/cross-withdraw/liability-swap, haircut, coverage toll,
spread+skew, spline traversal, oracle push/rebias/widen, `PoolIOLib.exec`, flash, every `Admin`
risk-param write. Score 1–2 carries the full base set because "trivial" is one reader's classification.
first-principles (LN-13) is once per campaign and counts toward no tier; LN-31/LN-32 are triggered
by a fix or an upheld finding, not by score.

**Static analysis is not an eye.** Slither/aderyn/semgrep/wake are a precondition to the base set; the
lens that triages their output is what counts.

Same model + prompt + session is one eye, not two (`METHODOLOGY.md §1`). Vary lens **and** model
family: a same-family multi-lens round is one methodology with many remits. Every coverage-record row
carries the provenance fields of `METHODOLOGY.md §5.2` Rule M1, or it counts toward no stop rule.
Why these axes and in what order to spend them: `METHODOLOGY.md §2`.

## 3. Lens roster — names and ids only

The questions each lens asks: `METHODOLOGY.md §6.4`.

Concept: **economist** LN-10 · **oracle-skeptic** LN-11 · **governor** LN-12 · **first-principles**
LN-13 (once per campaign, counts toward no eye tier).
Code: **accountant** LN-20 · **attacker** LN-21 (also owns the LN-07 call-frame axis) ·
**verifier-hunter** LN-22 · **gap-hunter** LN-23.
Triggered, not scored: **refuter** LN-30 (every finding, two refutation lenses) · **differential**
LN-31 (every fix diff) · **variant** LN-32 (every upheld finding, before its fix ships).

## 4. Gates

- **Quick veto** before any narrative: "what single check makes this impossible?" — grep it.
- **Prerequisite tier caps severity** by the hardest precondition: none → CRIT ok · victim
  signs/approves or specific market state → ≤ HIGH · one privileged actor's mistake → ≤ MEDIUM ·
  compromised trusted key → ≤ LOW unless authority propagates through an honest component or a
  fence fails (then re-tier).
- **Three axes, never collapsed**: `severity` (capped as above), `difficulty`, `blast_radius` ∈
  {leg, pool, fleet, treasury, LP principal}. The cap is right (without it a key leak makes
  everything CRITICAL) but alone it buries the biggest real loss class — key compromise is 41.4 % of
  every dollar lost (DeFiLlama, `landscape.md` Registry → *Empirical datasets*). A LOW with fleet radius must not sort to the bottom.
- **Severity order**: harm gate → composition floor → difficulty/blast → prerequisite cap LAST (the
  only step that lowers). Invariant break alone = HIGH only for invariants in
  `02-spec/INVARIANTS.md`; an *inferred* break is a LEAD.
- **Severity at the shipping configuration, never today's deployment.** A defect dormant only
  because a component has not shipped keeps its armed-state severity, with `live_today=false`.
  Dormant-today downgrades are banned.
- **Promotion**: LEAD → FINDING only with (a) a reproduced number/trace/test, or (b) two lenses
  converging on the same `(contract, function, mechanism)`. Halmos/fuzz counterexample = LEAD
  until replayed in forge.
- **Material harm, named.** Who loses what, one line (an LP cohort, hub reserves, an
  operator's exit). Harm stated as a mechanism only ("guard missing", "state diverges",
  "callable") is capped at INFO until a consequence is written, or re-filed as a design advisory.
- **Refute-first**: refuter defaults to `refuted`; verdict ∈ {TRUE, FALSE, DOWNGRADE, UPGRADE};
  the disagreeing party bears the burden with evidence; FALSE must name the compensating control.
- **Design advisory** is a first-class class: behaviour is intentional but its consequence is
  non-obvious or unbounded. Never dropped; reported to the owner as a design question.
- **Dedup key** = `(contract, function, state vars, invariant, fix shape)` — not similar prose. Two
  findings sharing a fix shape at one site are one row; a finding that *extends* an existing row is
  filed as an extension carrying its new information, never as a new row.
- **Variant sweep on every upheld finding** (LN-32): one bug is a sample, not the
  population. Grep the family before the fix ships.
- **Compose before closing.** Refuted + INFO items go back once, pairwise: two individually
  unreachable preconditions are often reachable together. A read, not a round.
- **Fix batches are new attack surface.** LN-31 mandatory on every fix. A `require`
  added on a producer-controlled field must first read the producer's contract and
  measure the field on chain (`cast logs`): an ordering the producer never promised is a
  self-inflicted liveness bug.
- **Format and loop.** Findings and reports use [`finding-template.md`](finding-template.md) (numbers with provenance, two-sided proof). A campaign runs the loop as understanding, concept rounds, code rounds, end-to-end scenarios, then fixes.
- **Fix sizing**: an incorrect fix is worse than none; every `fix:` names its shape (add-require /
  reorder / clamp / new state / control-flow / redesign) and what it could break.

## 5. Agent hygiene (from the scope brief)

Read-only on every tracked file. PoCs only in a gitignored scratch directory;
compile or delete before finishing. No git. Never print secrets. Cite `path:line` from `grep -n`.
A failed read is not an empty read: RPC 429 ⇒ FAILED, never a value.

## 6. Files

[`landscape.md`](landscape.md) — input registry: every external source with its SHA or fetch date, the
duplication measurement, and the rejected/unreachable lists. **Reference only: never loaded by a
cohort.**
The routing table, the full lens orders, the protocol and generic checklists and the property templates are not published.
`METHODOLOGY.md` — campaign doctrine: threat model, independence axes, coverage floor, model
rotation, severity matrix, disposition vocabulary, stop rule, disclosure, publication obligations.
This file runs a round; that one says why rounds are shaped so.
