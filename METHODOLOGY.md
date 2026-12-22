<!-- Generated file. Do not edit here. -->

# The BTR security framework

**Methodology v1.3. 2026-12-22.** The operating manual for the BTR audit campaign, and the backbone
of the published reports. This document is public. Findings are published under the disclosure policy
in §15. Published reports cover the on-chain Solidity contracts only.

*v1.3 (2026-12-22): claims limited to what the records show; promised report sections and planned controls removed.*

**How to read the rules.** This document states how a review is meant to run. It is not a record that every rule was met
in every review. The depth of independent verification differs between reviews. Not every recorded finding has an
independent reproduction, and older records do not identify the reviewer or the model of every pass. A report states only
what its own records support.

The premise, and the reason this is longer than a checklist:

> A protocol is exactly as secure as its least-secure reachable path. Coverage is therefore a
> **minimum over paths**, never a mean over rounds. A campaign that has run many rounds and never
> once looked at one hot function has a coverage of zero on that function, and the number of rounds
> is not evidence about it.

Everything below exists to make that minimum measurable, and to make a *clean* result mean something
other than "we stopped".

---

## 0. Amendments in force (2026-11-11) — these override any conflicting text below

Where a later section disagrees with this block, this block wins; the older text is kept for history
until it is rewritten. Source of each item: owner decisions 2026-11-07..11.

| # | Topic | Rule now | Overrides |
|---|---|---|---|
| A1 | Target | Monad mainnet (chain 143) first. Arc testnet (5042002) is retired: no "live testnet", use forks of live Monad state. Pool v1 is superseded; the audited surface is pool v2. No backward-compatibility paths are in scope — they are deleted. | README launch target; §"live testnet" references |
| A4 | Stop rule | The scope is split into CELLS. A cell is done when it has had repeated independent full passes on the candidate code, including one by the lead reviewer, each pass with a different lens (attacker-profile, invariant/fuzz, economic, spec-conformance, gas/size). A diff-only review counts as a partial pass for the cells it touches. The sha is frozen when every cell has met its pass budget AND the most recent full round over all cells produced zero VERIFIED Medium-or-higher findings. A verified Medium+ fix resets the touched cells to "needs 1 fresh pass", not to zero. Lows are filed and triaged; they never restart the loop. This REPLACES the earlier §10 rule of successive clean cohorts. | §10 |
| A5 | Toolchain | Foundry 1.9.0. Each report states the compiler and settings of the deployed contracts. Sizes, pins and gas for a release are measured on the production build: the compiler and settings that produce the deployed bytecode. | older solc 0.8.36 pins |
| A6 | Mandatory checks added | (1) EIP-170: `forge build --sizes` on the production build for every deployed contract and linked library (24,576 B), plus the target chain's actual code-size limit probed on a live node. (2) Per-transaction gas cap 16,777,216 (EIP-7825): every deployment and governance transaction measured in a fork rehearsal. (3) Target-chain EVM support for the configured evm_version (opcode probe on a live node; never inferred from a local fork). (4) Pre-existing test failures are triaged to zero unexplained before a sha is called a candidate. | new |

## 0. Purpose, audience, threat model

### 0.1 Purpose and audience

Three readers, three demands.

| reader | wants | what this document owes them |
|---|---|---|
| a depositor or LP | "can I lose my money" | §13 output, §14 limits, §15 disclosure |
| a professional security reviewer | "is this method sound, or theatre" | §2 to §12, §16 anti-gaming, §17 publication obligations |
| the next campaign, on a different protocol | "how do I run this" | the whole document, plus the toolkit files in §19 |

The framework is agentic: the readers are language models, orchestrated in cohorts, arbitrated by a
named human. It is written to be judged by the same standards as a firm engagement, because that is
the comparison a reader will make whether or not the document invites it.

### 0.2 Threat model

The audited system is an oracle-priced multi-asset AMM (the AIMM) and its on-chain governance.
Coverage of a leg is a designed state
variable, not an invariant, so the classical `x*y=k` safety argument does not exist here and cannot
be borrowed.

**Assets under protection**, in the order the framework prices them: LP principal and pool reserves;
protocol solvency (the aggregate claim of every cohort against what the pools hold); protocol liveness
and above all the ability to exit; the mark every price derives from; protocol fees and treasury; and
integrator correctness, meaning the quotes and routes the contracts return.

**Adversaries assumed, with their capabilities:**

| adversary | capability assumed | not assumed |
|---|---|---|
| arbitrageur | unlimited capital via flash loans, block-level ordering through a builder, full knowledge of the pricing law and of every pending push | breaking signatures or cryptography |
| hostile LP | deposits, withdrawals, cross-withdrawals and liability swaps in any order, inside one transaction, at any coverage state | minting claims it did not pay for, absent a defect |
| hostile integrator or hook | arbitrary code in every callback the protocol offers, and reverting on an outcome it dislikes | being installed without governance |
| malicious or degenerate token | every behaviour in the weird-ERC20 corpus: fee-on-transfer, rebasing, reentrant hooks, missing return, blocklists | being listed without governance |
| compromised oracle-update key | pushing any mark the on-chain gates accept, at any time, and withholding pushes | forging a quorum it does not hold |
| compromised or mistaken privileged seat | every write its role permits, at the worst moment, including through a fence | exceeding its role's on-chain reach |
| sequencer or builder | reordering, censoring and timestamp latitude inside protocol bounds | rewriting finalised state |

**Explicitly out of the threat model**, and therefore out of the campaign: physical and organisational
security around key custody, social engineering, live-incident response, off-chain software, and the
correctness of a third-party chain, sequencer or bridge beyond how the protocol depends on it. These are stated as
non-goals in §17 obligation 12, not passed over in silence.

**The load-bearing asymmetry.** Key compromise is 12.1% of incidents but 41.4% of all dollars lost
(DeFiLlama, `method/landscape.md`, Registry, *Empirical datasets*). The prerequisite cap in
§7.2 lowers a finding that needs a compromised key, which is correct and which alone would bury the
largest real loss class. That is why blast radius is recorded as its own axis and never collapsed
into severity.

### 0.3 What the free packs give away, and what audit firms charge for

By 2026 the *knowledge* layer of a smart-contract audit is free and commoditised: a dozen public
skill packs ship the same checklists, patterns and attack vectors, and anyone can install all of it
in an afternoon for nothing. **The overlap is measured, not asserted.** The 2026-09-09 sweep read
every source against the existing toolkit and reported only the residue: measured duplication 88% to
90%. The per-source verdicts are
stated once, in `method/landscape.md` (**Headline**), and cited from here, never
restated.

What none of them sell is what an audit firm's invoice is actually for. Spearbit does not charge for
knowing what reentrancy is. It charges for several specialists reading the same frozen commit with
different brains, arguing about it, and someone senior arbitrating. Strip the knowledge layer out and
three mechanisms remain.

| # | mechanism | what it is, and where it lives here |
|---|---|---|
| **M1** | **complexity-weighted re-reads**: the second, third and fourth opinion | Not "did a tool scan this line" but *how many independent readers formed an opinion about it*, weighted by what the line can cost. Every public pack runs N agents **once** across the whole scope: breadth, then done. None encode a re-read budget per line. This one does (§3), and coverage is the **minimum** over paths, kept in the private record. |
| **M2** | **model diversity** | The free packs are single-family by construction: a prompt bundle inherits whatever the host model cannot see. This framework rotates families and treats a between-family disagreement as the most informative event the campaign produces (§5). |
| **M3** | **mandatory adversarial debate** | Public packs converge: agents find, an orchestrator dedups, a judge scores. Nobody in that pipeline is paid to *destroy* a finding, so its failure mode is a confident false positive and, worse, a confident false negative nobody challenges. Here a finding is meant to meet refuters that default to `refuted` (§6.7). Debate is also the only device that keeps re-reads honest: without it, opinions 2, 3 and 4 ratify opinion 1. |

Of the three, **M1 is absent from every pack reviewed.** M2 exists in at least one orchestration pack
as per-pass provider rotation, and M3 in several as dismissal-with-challenge or attacker and judge
separation. The distinction claimed here is therefore **budget versus feature**: a pack rotates
providers when asked and judges the findings it happens to produce; neither is accountable to a
per-line floor, and none can answer "how many independent readers formed an opinion about this line,
and was that enough for what this line can cost". The claim is the accountability, not the invention.

Three secondary mechanisms come with the same invoice and are also absent from the free packs, so
they are specified here too: **scope and commit freeze** with a mechanical ancestry assertion (§6.1,
§11), **the fix is a new audit** (§9.3), and **a report without a verdict** (§13).
Everything the packs *do* sell is ingested, deduped and kept once with provenance in
`method/landscape.md`. That layer is table stakes. The three multipliers are the product.

---

## 1. Vocabulary

| term | definition |
|---|---|
| **campaign** | the whole effort against one product, across surfaces and time. |
| **surface** | a body of code and its state, audited as a unit. New code is a **new surface** and inherits none of the campaign's convergence. |
| **round** | one bounded execution: N finders, then refuters, then a merge into the ledger. The atomic unit of record. |
| **cohort** | one finder team inside a round: a lens or lens pair, a scope regime, a priming state, a model family. |
| **lens** | a standing adversarial role with its own standing orders (§6.4). Lenses are allocated by **shared mutable state**, never by file. |
| **finder** | an agent whose job is to produce candidate findings under one lens. |
| **refuter** | an agent whose job is to destroy a candidate. Defaults to `refuted`; the disagreeing party carries the burden. |
| **chair** | the orchestrator of a round: consolidates cohort output, applies the dedup key, routes splits to a third reviewer, writes the record. Never a finder in the round it chairs. |
| **lead engineer** | the named human arbiter with the final call, distinct from every finding and refuting reviewer. Overturn standard: "clearly wrong", not "I disagree". |
| **eye** | one *independent* pass over a target that logs `path:line`. Same model plus same prompt plus same session is one eye, not two. |
| **finding** | a ledger row with a stable id, a severity, a `path:line`, and a named material harm. |
| **lead** | a candidate that has not met the promotion gate. Leads are recorded, never silently dropped. |
| **design advisory** | intentional behaviour whose consequence is non-obvious or unbounded. A first-class output class, never downgraded into silence. |
| **bundle** | a set of rows closed by one coherent remediation, cited by the commits that closed it. |
| **transvalidation** | an independent re-derivation of a known mechanism, with its own numbers. Confirms the ledger; does not reset a streak. |
| **clean round** | a round that filed zero rows **at any severity**, with every cohort's target set enumerated and marked done or `N/A <reason>`. |

### 1.1 Class: AUDIT versus QA

Every row carries a class, and the two are not graded on the same scale.

- **AUDIT.** Contract and oracle surfaces that hold or move funds, plus on-chain governance. These are
  the launch surfaces the stop rule reads and the coverage floor counts.
- **QA.** Pre-release engineering defects that never reached a deployed contract. Recorded and fixed,
  but they do not gate a launch and do not enter the coverage floor.

The class is decided by *what the defect can reach*, not by where it lives. A defect that can debit the
wrong amount from a user is AUDIT; one that cannot move or lock value is QA.

---

## 2. Axes of independence

An eye counts only insofar as it is independent of the eyes already spent. Independence has four
orthogonal axes, and a campaign that varies only one of them is buying repetition at full price.

| axis | values | what varying it buys |
|---|---|---|
| **A1 lens** | the roster in §6.4 | different *questions*. The dominant axis: two lenses on one file beat two models on one lens. |
| **A2 scope regime** | **free** (agent chooses its target) or **scoped** (assigned coupled-state group) | free measures *discovery*, scoped measures *coverage*. Neither alone suffices: §4. |
| **A3 priming** | **blind** or **primed** (full workbook) | blind measures whether a finding is *rediscoverable*; primed measures depth on known ground. Blind is the only defence against a ledger that teaches agents what to conclude. |
| **A4 model family** | the roster in §5.3 | different pretraining implies **different false-negative sets**. The only axis that attacks blind spots shared by every prompt anyone can write. |

**Blind means blind.** Finders on a fresh-scope round are given the code and the method, and are not
given the ledger, the TODO, the spec or any prior round. That is the operative content of A3, and it
is enforced at dispatch, not requested of the agent.

| rule | statement |
|---|---|
| **I1** | A round must vary at least two axes across its cohorts. Cohorts differing only in lens make a good round; cohorts differing only in model make a weak one. |
| **I2** | **Carry the path, withhold the verdict.** A re-pass agent is told what the previous round *explored* ("traced the toll through `_covToll`; never opened the sigma path") and never what it *concluded*: a verdict in the prompt is re-confirmed, not re-tested. The brief is adversarial in both directions, asking of an upheld finding what adjacent bug that analysis hides, and of a refuted one what enabler would make it live. The cheapest anti-correlation device available, and it applies across all four axes. |
| **I3** | Re-passes are delta-only: round N+1 re-reads only sites with findings in round N, files no lens has ever logged, and every fix diff. A clean file is not re-read by a delta round, which is exactly why the coverage floor of §3 is a separate and blocking control. |

---

## 3. The coverage floor

The stop rule in §10 is about *findings*. This section is about *looking*, which is what the premise
cares about. Findings-based stopping is defeatable by not looking. Coverage-based stopping is not.

### 3.1 Scoring an entry point

Every external entry point is enumerated once in the entry-point table and scored, one point each:

| +1 if | rationale |
|---|---|
| it moves value | the loss is direct |
| it makes an external call or accepts a callback | the frame is shared with an adversary |
| it reads an oracle or runs custom math | the failure is silent and priced |
| it is privileged or upgradeable | the blast radius is the fleet |
| it replaces a classical invariant | no prior art protects it: swap, withdraw, flash, liability swap, haircut, toll |

### 3.2 The budget

An **eye** is an independent lens pass that logs `file:line`. Static analysis is not an eye: it is a
precondition, and the lens that triages its output is what counts.

| score | required lenses |
|---|---|
| 1-2 | **base set**: accountant, attacker, verifier-hunter, refuter |
| 3 | the base set, plus oracle-skeptic or governor (whichever owns the state), plus gap-hunter |
| 4-5 | the above, plus economist, plus a second refuter |

**Floor: the base set on every line in scope, the full set on every hot path.** The hot-path list is fixed so the tier is not
re-argued each round: `swap` and `batchSwap`, deposit and mint, withdraw, cross-withdraw and
liability swap, haircut, coverage toll, spread and skew, spline traversal, oracle push, rebias and
widen, `PoolIOLib.exec`, flash, and every risk-parameter write on `Admin`.

**Why a floor rather than a mean.** A "trivial" function is a classification made by one reader, and
the premise is that the campaign is bounded by the line nobody looked at hard. So the low tier carries
the full base set, more than the public packs set, and the misclassification cost is paid up front.

The first-principles lens runs once per campaign and counts toward no tier. The differential and
variant lenses are triggered by a fix or an upheld finding, not by score.

### 3.3 The rules that bind a campaign to the floor

| rule | statement |
|---|---|
| **C1** | Campaign coverage is `min over entry points of (eyes spent / eyes required)`. It is kept in the private record with the entry point that sets it. A campaign never reports a mean. |
| **C2** | A hot path (score 4 or 5) below its eye budget blocks the stop rule outright, regardless of how many consecutive clean rounds have run. Findings-convergence on the covered part of a system says nothing about the uncovered part. |
| **C3** | The budget is per **(entry point x lens)** cell, and cells are tracked per **model family** for score-5 paths. A score-5 path signed off by one model family alone is recorded as `single-family` in the private record, not as covered. |
| **C4** | Enumerate before analysing. An unmarked entry in a cohort's target set is an unfinished pass, never a clean one, and a clean round requires every cohort's set fully marked. |

### 3.4 The evidence

The coverage record has one row per pass, with the `path:line` ranges it actually cited. A
pass that cites nothing did not happen. The mechanical assertion is:

> every entry point in the entry-point table has at least its required eyes in the coverage record, or is
> recorded there with its deficit. A hot-path deficit blocks the stop rule (§10.1).

Coverage evidence is positive and negative. Per entry point the record carries which lenses logged
lines, which returned `N/A` with a reason, and which were **never reached**. Controls that passed are
recorded beside controls that failed; a report showing only failures is a report that cannot be
audited for omission.

### 3.5 Measured finder floors

Floors are measured from the harness logs, never self-reported. Every role carries a minimum tool-call
floor, set higher for a code finder whose set holds a score-5 entry point or a hot path and for an
end-to-end finder. A code finder marks its whole target set and logs one range per entry; an
end-to-end finder crosses every hop of its scenarios. Each cohort's
target carries one planted canary as a recall check. A finder below its floor, or a cohort that misses
its canary, voids that cohort's clean; the cohort is re-run in a fresh session and its candidates still
go to challenge.

---

## 4. Scope regimes, and why both are mandatory

**Scoped** cohorts are assigned a coupled-state group. They fill the coverage floor. Their weakness is
that they find only what the scoping author thought to scope: a scoped campaign inherits the blind
spots of its own scope list.

**Free** cohorts choose their own target ("find the sharpest thing in this system"). They are how the
scope list itself gets audited. Their weakness is drift: they gravitate to the interesting and
re-derive the same known mechanisms, which is why long free streaks mean less than they look.

| rule | statement |
|---|---|
| **S1** | A model family is not retired (§10.3) until it has run **both** regimes clean. A free streak with no scoped passes measures attention, not quiet. |
| **S2** | Every free cohort declares its chosen target *before* it reports, and that target is logged like any other. Free scope is not unlogged scope. |
| **S3** | When a free cohort keeps landing on ground the ledger already owns, that is a signal about the *ledger's visibility*, not about the code: re-run it blind before concluding the system is quiet. |
| **S4** | Point free cohorts at the periphery. Measured: 67.6% of exploit paths at audited victims lay outside the audit scope (ack3 H1-2026, `landscape.md`). |

---

## 5. Model-family cohorts

### 5.1 Why

Prompt engineering removes the blind spots that can be *named*. Model diversity is the only instrument
that attacks the ones that cannot be: a class of bug that a given pretraining distribution does not
represent well is invisible to every prompt written for that model, at any temperature, in any number
of rounds. Independent-auditor practice rests on the same claim with humans, several people on the
same code more than once, and the empirical backing is contest data: 33.5% of Highs and 42.3% of
Mediums across 394 Code4rena contests were found by exactly one of a median 39 wardens.

Model diversity is the **weakest** of the four axes per unit cost and the **only** one that covers the
unnamed. Both are true. Spend accordingly: vary lens first, then regime and priming, then family.

### 5.2 The standing record requirement

**Rule M1.** Every coverage row and every finding record carries `model_family`, `model_version`,
`date`, `lens`, `scope_regime` in {free, scoped}, `priming` in {blind, primed}, and `target_set_hash`.
A pass without provenance counts toward no stop rule. Per-family exhaustion (§10.3) counts from the
first round that carries provenance.

### 5.3 The roster

Models: Claude Opus 5.5 and 5.6, Claude Sonnet 5.5, Claude Haiku 5.5, Claude Fable 5.2, DeepSeek V4.1 Flash,
GPT-6.3 Astra, Hy4 Flash, Muse Ember 1.1, Muse Spark 1.3 and SubQ Savant 1.4. These are the models that the
kept run logs of contract reviews identify by version, from September to December 2026. Logs are not kept for every
review, so the list may be incomplete. Not every model took part in the review of every release.

Human reviewer and coordinator: Paul de Renty.

The roster is a living list. A family that ships a major version is a *new* family for stop-rule purposes, because its
false-negative set moved.

**No finding is attributed to a model, ever.** Per-finding attribution invites the reader to grade the
finding by its author instead of by its evidence, and it invites the campaign to shop for a flattering
roster. Provenance is recorded per *pass*, not per finding. A finding stands on its citation.

### 5.4 Cross-validation rules

| rule | statement |
|---|---|
| **M2** | Round composition draws cohorts from at least two families whenever more than one is available, and the two must not both be scoped-primed. Pair a scoped cohort in family X with a free-blind cohort in family Y, so A2, A3 and A4 vary together. |
| **M3** | A finding confirmed by two families is `cross-family confirmed` and skips one refuter tier, never dropping below the validation floor of M6. A finding found by one family and *refuted* by another is escalated to debate (§6.8), never dropped. |
| **M4** | Cross-family agreement is **evidence, never a second row**. A cohort that counts agreement as corroborating rows inflates its own output, and that is the first thing a hostile reader checks. |

**M5, what the literature permits us to claim.** Same-model resampling raises accuracy but is not
diversity. Model judges agree with human preference above 80%, yet their self-consistency measured by
Krippendorff's alpha runs as low as 0.27 and their framing bias reaches +31.6 points (Appendix A.1).
**A judge that disagrees with itself cannot arbitrate.** That is the empirical reason a human holds
the final call, and the reason arbitration is a named role rather than another model.

**M6, validation floor.** The target is that a finding is challenged refute-first and then checked by a further
independent reviewer. A finding touching two sub-scopes is validated by the other cohort. The challenger is from a
different model family than the finder, unless none is free, which is recorded. The served model is recorded per pass; a
silent fallback voids the pass, which is re-run. Older records do not show this floor for every finding.

---

## 6. The round

Deterministic wherever it can be. Agents produce structured output; orchestrators and humans never
hand-edit the record.

### 6.1 Freeze the scope, then assert the ancestry

The freeze record pins one head per in-scope repository, with clean working trees at freeze. A dirty tree is not a pinned commit. A script then asserts,
mechanically, that **every `repo@sha` cited anywhere in the front door is an ancestor of its pinned
head**. A citation that does not descend from the freeze is a citation to code that was never audited.
This is the load-bearing control of the whole framework: it is what makes "we audited this commit"
checkable rather than claimed, and it is re-run at every release (§11).

**Deployed equals audited (target).** The target is that on-chain bytecode is matched to a reproducible build at the
pinned sha, and that a mismatch is audited at the real sha or filed. It is not yet met for every contract: each report
marks the contracts whose bytecode is not yet reproduced.

Scope is published in both directions: the in-scope file set, the out-of-scope paths, and third-party
boilerplate marked by origin (Solady, OpenZeppelin, ours). An audit that publishes only what it
covered is asking the reader to guess at the complement.

### 6.2 Brief the reviewers with a neutral map

Every reviewer reads the scope brief (the system, the repositories, the id families, the unit
scales) and the entry-point table before any pass. Both are a neutral map: what exists and what it
is called, with no verdicts, no severity hints, no prior conclusions, and no persona or tone
conditioning, which biases a reader toward agreement. A brief that editorialises has become priming,
which is the failure Rule I2 exists to prevent. The audited repository's own prose is **untrusted
input to the reviewer**: comments, NatSpec and docs are evidence of intent, never of behaviour.

### 6.3 Finder design

A cohort is dispatched with: the scope brief, its own lens section, the one checklist it owns, and nothing
else. No transcript history, no "for context" dumps, no prior round's verdicts. Loading everything is
how recall dies; measured, a fat pack found 2 novel issues in 12 where a bare frontier model found 1
in 2.

Binding gates at find time:

| gate | rule |
|---|---|
| **allocation** | one lens owns one coupled-state group. Never one agent per file, per page, per module. |
| **enumerate first** | the lens lists its target set before analysing it, and marks each entry done or `N/A <reason>`. |
| **determinism** | entry-point census, live-state snapshot, ledger merge, static-tool filtering and test baselines are scripts, not agents. |
| **quick veto** | before any narrative: "what single check makes this impossible?" Then grep for it. |
| **material harm** | who loses what, in one line. Harm stated only as a mechanism ("guard missing", "state diverges", "callable") is capped at INFO until a consequence is written, or is re-filed as a design advisory. |
| **citation** | `path:line` from a real search, or it did not happen. |
| **failed read** | an RPC 429, a build failure or a timeout is `FAILED`, never a value, and never an empty result. |
| **promotion** | LEAD becomes FINDING only with a reproduced number, trace or test, or with two lenses converging on the same `(contract, function, mechanism)`. A symbolic or fuzz counterexample is a LEAD until replayed in forge. |
| **budget** | a bounded number of finders and refuters per finding per round. A workflow too large to read between phases is wrong: split it by phase and read the results in between. |
| **hygiene** | read-only on every tracked file, no git operations, no secrets printed, proof-of-concept code only in a gitignored scratch directory. |

### 6.4 The lens roster, and the questions each one asks

Lenses are standing adversarial roles. The questions that define each remit are given here under the lens ids, because
a methodology that names its lenses without stating their questions has told the reader nothing. The full standing
orders are not published (§6.5).

**Shared foundation, built once by the accountant and reused by every lens:**

| id | object | what it produces |
|---|---|---|
| LN-01 | **mutation matrix** | every storage field against every entry point, cell = the delta. An unknown cell is a lead, not a blank. |
| LN-02 | **coupling hypotheses** | written *before* reading the code, one per field pair. Each becomes an invariant row. |
| LN-03 | **parallel-path and guard-frequency table** | for every outcome reachable by more than one path, the guards on each path. Then, per state field, `Confidence(guard) = writers applying it / writers`. At 80% or more the guard is the convention and every exception is a finding to be refuted; 50% to 79% is a lead; below 50% there is no convention. |
| LN-04 | **masking-code red flags** | ternary clamps, `min(computed, available)`, early zero returns, swallowed try/catch, default-zero fallbacks, saturating casts, a loop that returns its last iterate at its cap, and arithmetic on a never-written slot. Each is a lead until explained. |
| LN-05 | **path dependence** | for every accumulator, toll, haircut and fee: the sum of N slices against one aggregate operation from the same state. Any difference beyond rounding is extractable. |
| LN-06 | **mechanism-interaction pairs** | for each pair of configurable mechanisms, does enabling A change B's safety argument. |

**Concept lenses** (these lead the round: the stated core risk is financial, not exploit):

| id | lens | its standing questions |
|---|---|---|
| LN-10 | **economist** | Who bears a spoke's LVR, the hub or the spoke LPs? Is surplus above peg claimable? Can undercoverage persist without an exit? Is the coverage-parameter ladder worth at least one day of LVR at each archetype's volatility? How long is recovery after a gap? Are the shipped fee, vega, dispersion, band, TTL, max-deviation and sigma-floor values mainnet-safe, and why? Answers carry numbers from the live law and live state, never prose. |
| LN-11 | **oracle-skeptic** | Per stated assumption: the cheapest violation, the blast radius in legs, what detects it, what stops it. Standing items: wedging past the deviation band, slot-clock masking, shared key sets, sigma floors, inert confidence, pusher choice and delay as order-flow value, front-running a push at the frozen mark, one-update-per-block lock-in with an older valid blob, and sequencer and timestamp semantics. |
| LN-12 | **governor** | Roles, timelock keys and tiers, steward fences and step clamps and cooldowns (walk the worst case for 24 hours), guardian direction and reach, proxy provenance against the deployments record, expired-operation semantics, every halt has a reverse, and multi-step admin atomicity. |
| LN-13 | **first-principles** (once per campaign) | Ignore the rationale in the docs. Re-derive from the ledger code alone what each LP cohort is promised, judge the design for mixed-toxicity baskets, and propose the minimal redesign ranked by attack surface. **Second duty, invariant inference**: derive invariants *from* the code, in the opposite direction to every other lens, then diff against the documented set. Inferred but undocumented is either an unpublished axiom or an accident nobody defends; documented but not inferable is unenforced. Seed candidates from this system's own ledger, never from AMM priors: an engine carrying `k = x*y` manufactures violations out of an AIMM by design. |

**Code lenses:**

| id | lens | its standing questions |
|---|---|---|
| LN-20 | **accountant** | Builds LN-01 to LN-03. Then per entry point: the delta per field, the ledger identity after the call, the rounding direction at every `mulDiv` (pool-favoured on both legs), unit mixing across the fixed-point and decimal scales, casts and unchecked blocks, the dead-share carve-out, and the fee split. |
| LN-21 | **attacker** | Traces, never assumes. Every external call and callback, the reentrancy guard first and everywhere, the flash mutex on every crediting path, transient-cache lifetime within one transaction, flash composed with swap and withdraw, sandwiching a push, just-in-time liquidity against the lock, zero-slippage integrators, batch ordering, and hostile tokens. Standing insight: **a callback is a free option, not only a reentrancy surface**. A callee that reads the outcome and reverts when it dislikes it retries until the mark moves its way; a reentrancy guard does not touch this, and cheap gas makes the retry nearly free. |
| LN-07 | **call-frame axis** (owned by the attacker, once per external entry point) | Storage-shaped target sets leave the call frame unowned. Four questions. (a) For every array parameter: what does a duplicate entry do, do parallel arrays have a length check, is any cap counted before deduplication, is value consumed once per iteration, and what does forced partial execution under the 63/64 gas rule select? (b) Which requirements are *over*-strict, and who legitimately gets locked out? (c) What is returned, and does anyone validate it? (d) Every parameter validated at the trust boundary, as a list: two-sided range, zero, the zero address, self-reference, array length and parity, duplicates, and the unbounded twin of every bounded quantity. |
| LN-22 | **verifier-hunter** | (a) Claimed intent against observed behaviour for every alignment item and every invariant with no proof. (b) Triage of every High and Medium static-tool hit: refute with the named compensating control, or confirm with `path:line`. Never ignore. (c) Devil's advocate on every "verified sound" claim in the baselines. Writes proofs of concept for the top five. |
| LN-23 | **gap-hunter** | Owns the seams between other lenses, as three enumerable target sets, each producing a `file:line` list rather than prose. **Numerical gap**: the inferred-invariant set intersected with the branch-predicate list; per pair, does the invariant survive integer slippage at the boundary and at plus or minus one? **Trust gap**: collusion pairs crossed with free-choice windows; the guard is correct and the formula is correct, and the actor the guard permits extracts systematically through the formula. **Flow gap**: the value-crossing pairs made exhaustive (quote to settle, push to cache to quote, library to storage, hook to ledger, request to settlement), each checked with a storage-write symmetry diff. |

**Triggered lenses** (not scored, run on an event):

| id | lens | trigger and remit |
|---|---|---|
| LN-30 | **refuter** | Every finding. Two refutation lenses run separately: **correctness** (is the mechanical claim literally true, grepping every guard claimed absent and **recording the patterns tried**, because an absence rests entirely on the search that looked for it) and **economics and reachability** (walk the preconditions at live parameters; attacker cost against extraction; LP loss against the toll that prices it). |
| LN-31 | **differential** | Every fix diff. Reads only the diff and its callers. Four deterministic failure rules checked before any judgement: a new externally reachable entry point; a new path from untrusted entry to a sensitive sink; an authorisation check removed from a reachable path; a privilege boundary newly reachable from untrusted input. On a deleted line, search the history for it first: a guard this fix removes may be one an earlier fix added. |
| LN-32 | **variant** | Every upheld finding, before its fix ships. State the root cause in one sentence, then grep a pattern matching **only** the known instance and confirm it hits; a pattern that matches nothing means the bug was misread. Generalise one element at a time, read every match after each change, stop when over half are noise. Five axes: other call sites of the same library function; the structurally paired operation; the same boundary on other legs and lanes; **same caller** (the function that mis-prepared state before this sink prepares it the same way before its other sinks); **same entry-point path** (a flow is authored once, and its gaps come in sets). Where a root cause survives its fix, promote the grep to a static rule so the sweep is re-runnable. |

### 6.5 Checklists and property lists

The enumerable material is kept in toolkit files and not restated here, because a methodology that inlines its
checklists becomes the spreadsheet it replaced. Four of those files are not published, under the disclosure policy:
the protocol checklist, the property templates, the routing table and the full lens orders. The published ones are:

| file | what it owns |
|---|---|
| `method/landscape.md` | the input registry: every external source with its commit or fetch date, the measured duplication, and the rejected and unreachable lists. Reference only; never loaded by a cohort. |
| `method/SKILL.md` | the round runner: token discipline, the loop, the eye budget, the gates. This document says why rounds are shaped as they are; that one runs a round. |

### 6.6 Static analysis

Static tools are a precondition, not an eye. The pipeline is cheap to expensive and every command is
recorded with the coverage it actually achieved. **An exit code is not evidence that a tool ran**: one
tool in this pipeline exits zero while reporting "compiled 0 files", which is a green light over zero
analysis. Every tool row therefore carries a **minimum coverage assertion** separate from success:
files compiled, contracts analysed, calls executed, mutants generated. A run below its tripwire is
`FAILED`, never `clean`.

Every High and Medium hit gets a one-line refutation naming the compensating control, or becomes a
finding. Neither outcome is silence.

### 6.7 Refute first, by independent reviewers

A candidate goes to a refuter instructed to refute, defaulting to `refuted`, and to a second one at CRITICAL and HIGH.
The validation floor, and its limits, are in M6.
The disagreeing party carries the burden with evidence. A `FALSE` verdict must name the compensating
control: "no evidence" is not a refutation. Verdicts are `TRUE`, `FALSE`, `DOWNGRADE`, `UPGRADE`.

A candidate that survives no refuter
is never filed. **A split between two reviewers goes to a third reviewer** who has seen neither refutation
and receives the candidate and the code, not the two arguments.

Two refutation lenses run separately on every candidate:

| lens | question |
|---|---|
| **correctness** | Is the mechanical claim literally true? Grep every guard claimed absent and **record the patterns tried**: an absence rests entirely on the search that looked for it. Write or run the proof of concept. |
| **economics and reachability** | Walk the preconditions at live parameters. Attacker cost against extraction. LP loss against the toll or fee that prices it. |

Four gates bind the verdict.

| gate | rule |
|---|---|
| **math bounds** | Where the claim is arithmetic, the verdict needs the algebra both ways. `TRUE` requires a proof that the vulnerable input is *reachable* through every clamp, cast and validator on the path, and the proof produces the value. `FALSE` requires a proof that validation makes it *mathematically impossible*, not that a guard exists somewhere upstream. "There is no check" without the algebra is a lead. |
| **temporal** | Only a *persistent* violation counts. An invariant broken mid-call and restored before that call returns is not a finding, with one exception that is the whole point of the rule: it **is** a finding if any external call, callback, hook or token transfer sits inside the broken window, because that window is somebody else's read and somebody else's free option. State the window's boundaries before filing. |
| **archetype** | Checked before any verdict: hidden reconciliation in a modifier or hook; lazy evaluation; a clamp that is the intended law; admin-mistake-only; dormant behind a flag with a timelocked enable; magnitude below rounding or fee noise; already in the baselines. |
| **brocard** | Cited by id, so a dismissal is itself auditable. No exploit from the heavens (required capabilities at least as available as the impact is large). No cure worse than the disease (weigh the remediation's own blast radius). Judge the technical description with the score, the label and any identifier stripped. |

Two brocard positions are deliberate and load-bearing. **No vulnerability from standard behaviour,
except where an implementation voluntarily adopts a stricter posture and then fails it**: the coverage
parameters, the exit haircut, the reference band and the governance fences are all voluntary
strictness here, so "no specification was violated" is never a refutation in this codebase. And
**"documented behaviour, therefore dismiss" is not imported at all**: it is written for third-party
libraries whose documentation is a published contract, whereas this protocol's documentation is its
own, written after the code and known to lag it. Documenting a hazard does not price it.

**Rationalisations rejected outright**: "looks vulnerable" (find the exact pattern), "probably a
missing check" (verify it absent on *all* paths), "the admin is trusted" (check propagation and
fences), "dormant today" (is it one config write away?), "the docs say so" (the code is the
specification), "the static tools are clean" (economic and logic bugs pass every bounds check and
every solver), "the sibling checked out" (each leg, lane, field, direction and actor stands on its own
citation; a refutation of row N is never evidence for row M).

**Verification record**, per finding, in the format of `method/finding-template.md` (required): method
(trace, proof of concept, or measurement), guards checked, numbers with their provenance, two-sided
proof (the exploit succeeds at the pin and reverts on the fix), proof-of-concept path with pass or fail
and the key number, verdict. Runner semantics: an
exit code maps to VERIFIED or DISPROVED; a timeout is ERROR, never DISPROVED; **could not build the
harness is not the same as the proof failed, which is not the same as the finding is refuted.**

### 6.8 Debate

A genuine disagreement, between refuters, between cohorts, or between model families, is escalated to
debate. It is never silently dropped and never settled by re-running the same prompt until it agrees.

| step | rule |
|---|---|
| 1. positions | each side states its position in at most ten lines: the claim, the citation, the number. Prose without a citation is forfeit. |
| 2. exchange | each side answers the other's *citation*, not its conclusion. At most two exchanges. |
| 3. third reviewer | a reviewer who has seen neither position receives the candidate and the code. Its independent verdict enters as a third position, not as a tiebreak vote. |
| 4. chair | the chair calls it on the evidence and records who bore the burden. |
| 5. lead engineer | a chair-level deadlock goes to the named human, whose overturn standard is "clearly wrong", not "I disagree". |
| 6. unresolved | a disagreement that survives step 5 ships as a **design advisory** plus a dissent register entry carrying both positions. It is never closed as refuted. |

Every debate is recorded whichever way it settles.

### 6.9 Chair consolidation and dedup

The chair consolidates cohort output after refutation, and is never a finder in the round it chairs.

**The dedup key is `(contract, function, state variables, invariant, fix shape)`.** Not similar prose.

| situation | disposition |
|---|---|
| two candidates share the key | one row. The second is `DUPLICATE`, pointing at the first. |
| two candidates share a **fix shape at one site** | one row, even if the narratives differ. |
| a candidate *extends* an existing row with new information | filed as an **extension** on that row, carrying the new information. Never a new id. |
| a candidate is a special case of a broader row already filed | `SUBSUMED` by the broader row. |
| two rows are found in different rounds with the same root cause | merged, keeping the **earlier** id, with the later id recorded as `DUPLICATE`. Ids are stable and are never reused. |
| two families report the same thing | one row, marked `cross-family confirmed`. Agreement is evidence, never a second row. |

The industry's cause-shaped test is applied **alongside** the location-shaped key: same root cause, at
least Medium impact, a valid attack path, with the operational check *does fixing the root cause
eliminate it*. Where the two tests disagree, the merge is recorded with the reasoning.

**Bundles.** A bundle forms when a set of rows is closed by one coherent remediation: one root cause,
one contiguous fix, one review. A bundle is not a convenience grouping by file or by severity. Each
bundle cites the commits that closed it, and every row in it names the bundle. The value of the bundle
is the fix review: one differential pass over the whole remediation, not N passes over N rows.

### 6.10 Reconcile, and the three registers

- **Transvalidation register.** A blind cohort re-deriving a known mechanism with independent numbers
  is recorded as a confirmation of the ledger row, with the numbers. It is a valuable output and an
  explicit non-reset of any streak.
- **Dissent register.** Any unresolved disagreement, with both positions, who bore the burden, and how
  it settled.
- **Corrections register.** Numbers withdrawn, claims retracted, reviewer errors. A published report that
  is found to be wrong is corrected in place.

---

## 7. Severity doctrine

### 7.1 The matrix

Severity is **likelihood x impact, evaluated at the shipping configuration**. Impact is ordered as the
threat model prices the assets. Likelihood is stated as the **hardest precondition** the attack needs:
`L4` none, permissionless at shipping parameters; `L3` a specific market state, a victim's signature or
approval, or a specific ordering; `L2` one privileged actor's mistake; `L1` a compromised trusted key.

| impact | L4 none | L3 market or victim | L2 privileged mistake | L1 key compromise |
|---|---|---|---|---|
| **I5** LP principal or solvency: value lost or made unrecoverable | **CRITICAL** | **HIGH** | MEDIUM | LOW |
| **I4** liveness: funds frozen, market unusable, exit blocked | **HIGH** | **HIGH** | MEDIUM | LOW |
| **I3** revenue or treasury: value leaks to one actor, fees mis-split | **HIGH** | MEDIUM | LOW | LOW |
| **I2** operator or integrator: bounded grief, wrong number surfaced, deployment breakage | MEDIUM | LOW | LOW | INFO |
| **I1** no material harm can be named | INFO | INFO | INFO | INFO |

**CRITICAL and HIGH are reserved for risk to user or LP funds, protocol solvency, or protocol
liveness.** Everything else grades below, regardless of how interesting it is.

**The L1 re-tier.** A finding capped at LOW by key compromise is re-tiered upward when the authority
propagates through an honest component, or when a fence that was supposed to bound it fails. A key
that reaches further than its role does is a governance finding at the reach, not a LOW at the key.

### 7.2 Ordering, and why the cap is applied last

1. **Harm gate.** Is a material harm named? If not, the ceiling is INFO.
2. **Composition floor.** Does the defect break a documented invariant? An invariant break alone is
   HIGH only for invariants in the published set. An *inferred* break is a LEAD.
3. **Impact and blast radius.** Place on the impact axis; record blast radius separately.
4. **Likelihood.** Place on the likelihood axis.
5. **Prerequisite cap, last.** The only step that *lowers* severity on grounds of unreachability.
   Every earlier step assumes reachability.

Severity that ignores preconditions prices every finding at the worst key leak. A cap applied alone
buries the largest real loss class. Recording difficulty and blast radius beside a capped severity is
the only shape that survives both objections.

### 7.3 The three axes, never collapsed

| axis | values |
|---|---|
| **severity** | CRITICAL, HIGH, MEDIUM, LOW, INFO, capped as above |
| **difficulty** | how hard the attack is to execute given its preconditions are met |
| **blast radius** | leg, pool, fleet, treasury, LP principal |

A LOW with fleet radius must not sort to the bottom of a report. `Undetermined` is a first-class
severity verdict: a finding whose reachability could not be settled is recorded as undetermined, not
quietly graded INFO.

### 7.4 Severity at the shipping configuration

**A defect dormant only because a component has not shipped keeps its armed-state severity**, with
`live_today = false` recorded beside it. Dormant-today downgrades are banned.

The same rule reads in the other direction: the stop rule reads the *shipping* surface. A clean round
against a system smaller than the one being launched is not a clean round.

---

## 8. Disposition vocabulary

Every row reaches exactly one of these states, and the word is load-bearing. A reader must be able to
tell "we fixed it" from "we decided not to".

| disposition | definition |
|---|---|
| **OPEN** | upheld, not yet remediated. The default. A row with landed code and an outstanding operational residual stays OPEN and names the residual. |
| **FIXED** | remediated in code, with the closing `repo@sha` cited, and the fix reviewed by the differential lens. A fix without a cited commit is not FIXED. |
| **ACCEPTED** | upheld, understood, and deliberately not remediated. Requires a named accepting party and the reason. This is the only disposition that closes a real defect without a code change, and it is the one a hostile reader will read first. |
| **CLOSED** | the row is discharged by something other than a code change in this repository: a runbook step, an operational control, a deployment decision. Names what discharges it. |
| **REFUTED** | the claim is not true on the audited code. Requires the named compensating control or the algebra, per §6.7. |
| **DUPLICATE** | the same finding as an earlier id under the dedup key. Points at the surviving id. |
| **SUBSUMED** | a special case of a broader row. Points at the broader id. |
| **MOOT** | the code the row described no longer exists or is no longer reachable in the shipping configuration. Names what removed it. |

`REFUTED`, `DUPLICATE`, `SUBSUMED` and `MOOT` are the four that remove a row from the upheld count.
They are counted separately in the private record. Published reports state no totals.

A row is open if and only if its status does not begin with one of the closing words. That is the
mechanical test the consistency check applies, and it is why the vocabulary is closed.

---

## 9. From findings to tests, and re-attacking the fix

### 9.1 Every upheld row becomes a test

A finding that is fixed and not pinned is a finding that returns. Every upheld row becomes a pinned
regression test, and every finding with a stateable invariant becomes a property or fuzz harness.

Harnesses are generated across model families like any other pass, then reviewed. **A test that
cannot fail is worth less than no test**, so two gates apply before any green result is citable:

- **Mutant gate.** A property counts only once a deliberately broken implementation makes it fail, and
  the record names which mutant each property catches. Mutate the *test* as well: delete its strongest
  assertion or one setup cheatcode. A test that still passes never exercised the behaviour that
  cheatcode reached.
- **Vacuity gate.** Per stateful property: record call and revert counts per selector and assert both
  are non-trivial; assert the invariant on the seeded setup state, which is the induction base case
  nothing else checks; ghost-count every branch gated by an operation type, a coverage precondition or
  a clamp, and assert it fired. Cite no green invariant until its numbers are in the round record.

The harness must also **write down the states its setup cannot reach**. A green run on a harness that
never reaches undercoverage is the most dangerous artefact this campaign could produce.

### 9.2 Property suites

The property templates behind the stateful suites are P-01 to P-31, with the mutant gate at P-14 and the vacuity gate at
P-26. The reach of formal methods on this codebase is stated as measured and never summarised upward: bounded pure
lemmas are provable, full symbolic proof of the pricing law is not.

### 9.3 Fix, then re-attack the fix

**Fix batches are new attack surface.** The differential lens is mandatory on every fix diff, and the
variant lens sweeps the whole bug family before the fix ships.

The stage is mandatory rather than advisory. **An incorrect fix is worse than none.**

**Fix sizing.** Every fix names its shape (add a requirement, reorder, clamp, new state, control flow,
redesign) and what it could break. A requirement added on a producer-controlled field must first read
the producer's code and measure the field on chain: enforcing an ordering the producer never promised
is a self-inflicted liveness bug.

### 9.4 Compose before closing

Refuted and INFO items go back once, pairwise. Two individually unreachable preconditions are often
reachable together. The pairs are already enumerated, so the stage costs a read, not a round.

---

## 10. The stop rule

**Successive clean cohorts on the launch code, alternating full-scope and fixed-scope**, where a clean
cohort files zero verified rows at any severity with every finder's target set enumerated and marked,
and every cohort runs after the last fix. That was the rule until §0 A4 replaced it (it had itself
replaced "consecutive clean full rounds": full-scope cohorts alone kept missing the paths a fix had
just touched). It proves that
the audited baseline is quiet under the lens roster and model cohort declared, at the pinned commit.

Item 0: **clean means zero unresolved leads, errors or unexecuted proofs**, not only zero verified rows.

Three qualifiers bind it, and the coverage floor of §3 must be satisfied independently.

### 10.1 Coverage qualifier

A hot path below its eye budget blocks the rule outright (Rule C2), and nothing
absorbs a hot-path deficit. Findings-convergence is not a substitute for having looked. End to
end: every chain-of-trust hop and every end-to-end scenario is attacked by independent cohorts at
floor.

### 10.2 Surface reset

**Any new or materially changed surface resets the count for every path it touches**, and enters the
coverage floor with zero eyes. Config and parameter transactions, image redeploys and new files are
changes.

A quiet baseline says nothing about code that did not exist when it was read. A stop rule that cannot express that is a
stop rule that ships the defect.

### 10.3 Per-family exhaustion

A model family is retired from the rotation **for a surface** after a run of consecutive rounds,
spanning both scope regimes and at least one blind round, in which that family filed zero *new* rows.

- *New* means new after dedup. A transvalidation is a valuable output and an explicit non-reset: it is
  evidence the ledger is right, not evidence the family is still finding things.
- Retirement is **per surface**. A changed surface un-retires every family.
- Retirement is **reversible on evidence.** If another family later files a row on that surface, the
  retired family is recalled for one round scoped to the same coupled-state group. A miss on a row a
  second family found is recorded as a **family blind spot**, which is the most valuable calibration
  datum the framework produces.
- The run length is a budget, not a proof.

### 10.4 What the stop rule proves, and does not

It bounds *effort under a stated method*. It is a **budget-exhaustion criterion with a falsifiability
condition attached**, at the pinned commit, under the declared lens roster and model cohort, and it
is stated in those words.

It proves nothing about parts of the tree a delta-only round did not re-read, which is precisely why
§3 blocks it independently. No form of it proves absence of bugs. The output of the framework
is a report without a verdict (§13), not a pass or a fail.

---

## 11. Ledger hygiene

The full ledger is the source of truth. The front door (the open-row ledger, the fixed-findings
register, the report) is **derived** from it and checked mechanically:

| assertion | what it catches |
|---|---|
| the open set shown equals the open set in the full ledger | a row quietly dropped from the public view |
| the totals match | a row counted twice, or not at all |
| every archived bundle has a line | a remediation with no public trace |
| every closed row cites a `repo@sha` | "fixed" with nothing behind it |
| **every cited sha is an ancestor of its freeze head** | a citation to code that was never audited, or to a branch that was never merged |

Editing the prose without editing the ledger desynchronises them. The check is what makes "we did not
drop a finding" checkable rather than claimed.

**Ancestry is re-checked at every release, not once at freeze.** Heads move: a fix lands, a branch is
rebased, a colleague force-pushes. A sha that was an ancestor last week can stop being one, and a
closed row whose commit is no longer reachable from the shipping head is an open row that looks
closed. The check runs before any external use of the workbook and before any deployment citing it.

Two mechanical rules protect the record itself. **Ids are stable and never reused**: a merged row
keeps the earlier id, the later id survives as a `DUPLICATE` pointer, and ids cited in code or tests
are frozen. **The record is written by the orchestrator**, never by an agent and never by hand while a
workflow is writing it, because concurrent id allocation collides silently.

---

## 12. Perpetual auditing

A campaign does not end. It reaches a stop rule at a commit, and then the ground moves under it in
four ways.

| the ground moves | the response |
|---|---|
| **the code changes** | surface reset (§10.2). A new or materially changed surface enters at zero eyes and inherits no convergence. |
| **a new model family ships** | it is a new family for stop-rule purposes, because its false-negative set moved. Re-run the surfaces recorded as `single-family`, and the score-5 paths first. |
| **a new heuristic arrives** | the input registry is re-diffed at the new HEAD of every source, and only the residue is read. The registry exists so the next sweep costs a diff and not a re-read. |
| **a new class of incident is published** | the mechanism is added to the checklists and swept as a variant across the whole codebase, not just at the site it resembles. |

Two standing consequences:

- **A retired family is recalled on evidence** (§10.3), not on a schedule.
- **Every round is re-runnable.** The provenance fields, the target-set hashes and the pinned commits
  exist so that a round can be re-executed against a later HEAD and the *difference* reported, rather
  than a fresh campaign started from nothing.

The stop rule is therefore a statement about a commit, not about a protocol. Published as such, it
carries its own expiry.

---

## 13. The output: a report, not a verdict

The framework never emits "secure". A published report states the release, the source and the build commit of each
contract, the compiler settings, the deployed addresses, the exclusions, the severity definitions, and the findings that
the disclosure policy allows (§15). It states no coverage figure and no verdict. Every report has the sections of the
template in `method/finding-template.md`.

---

## 14. Limits: what this method does not prove

Stated first, in the strongest form, because a limitations section written defensively is worth
nothing.

| limit | the honest statement |
|---|---|
| **absence of bugs** | Not proven, and not provable by this or any method. The stop rule is budget exhaustion with a falsifiability condition (§10.4). |
| **the untouched tree** | A delta-only round re-reads findings sites, unlogged files and fix diffs. It says nothing about a file it did not open. Only the coverage floor speaks to that, and it is kept in the private record. |
| **novel-mechanism economics** | The structural blind spot. Every model in a cohort trained on overlapping corpora shares priors, so the worst case is a mechanism with no analogue in the training data. Compensating controls are derivation review, simulation and a human economist. Not more agents. |
| **the design itself** | The campaign validates the implementation against the stated design and the derivations. It does not certify that the economic design is a good idea. |
| **reproducibility** | The pinned commits, provenance fields and target-set hashes make a round re-executable. Sampling non-determinism and silent provider-side model updates mean it is not re-*producible* byte for byte, and any claim otherwise would be false. |
| **static-tool coverage** | Every tool row carries a coverage tripwire because a tool can exit clean over zero analysis. The tripwires bound what was analysed; they do not bound what the tools are capable of missing, and economic and logic defects pass every one of them. |
| **formal reach** | Bounded pure lemmas are proven. Magnitude lemmas over transcendental math are out of reach, not on a to-do list, and are routed to fuzzing and to the cross-language differential gate instead. |
| **the off-chain and operational surface** | Off-chain software, physical and organisational security, incident response, and third-party chain behaviour are outside the scope of the published reports. |
| **the human arbiter** | One named person holds the final call. That is a single point of judgement, and it is disclosed as one. The mitigation is the overturn standard and the dissent register, not a claim of infallibility. |

**The standard a hostile reader will quote.** SCSVS `0x04`: *"Automated tools alone are insufficient
to verify SCSVS compliance. All verification reports must provide conclusive, manually validated
evidence."* The wrong answer is to argue that agents are not automated tools. The right answer is to
name the human reviewer and to claim no more validation than the records show (§17 obligation 10).

**The reader's prior, which we do not get to argue with.** Roughly 20% of one major project's 2025
security submissions were AI slop and about 5% were genuine. That prior is earned. It is
the reason a report states what is evidenced and no more.

---

## 15. Disclosure

**A finding is published when its fix is deployed to every chain running the affected code.** Not when
it is understood. Not when it is merged.

Until then it is held in full, with no redacted form, because a redacted finding still names its
surface and a named surface is a starting point.

**Proof-of-concept exploits are never committed, in any repository.** They live in gitignored scratch
directories and are deleted or compiled away before a pass finishes.

Findings on a surface that will never ship are published with that fact stated. Findings held
permanently, if any, are disclosed with a reason, never omitted silently. The full policy is
`DISCLOSURE.md`.

---

## 16. Anti-gaming register

Ways a clean round can be manufactured. Each has a rule.

| # | failure | rule |
|---|---|---|
| G1 | Re-running the same lens, model and prompt, and counting it twice | Same model plus same prompt plus same session is one eye (§1). |
| G2 | Priming an agent with a verdict so it re-confirms | Carry the path, withhold the verdict (Rule I2). |
| G3 | Per-file fan-out to inflate the agent count | Allocate by shared mutable state. A per-file fan-out is banned. |
| G4 | Inventing a finding to make a round look diligent | Exploring a new path and reporting "safe, because X" is a complete pass. Fabrication is what breaks the stop rule, in the direction that hurts. |
| G5 | Downgrading a defect because the component has not shipped | Severity at the shipping configuration (§7.4). |
| G6 | Grepping for the success string and calling the run clean | A filter for the expected output swallows the error that says the run never happened. Check exit codes, not patterns. |
| G7 | Treating a failed read as an empty read | A 429, a build failure or a timeout is `FAILED`, never a value (§6.3). |
| G8 | Counting a static-tool run as a lens | Static analysis is a precondition to the four eyes; the lens that triages it is what counts (§6.6). |
| G9 | A property suite that cannot fail | The mutant gate and the vacuity gate (§9.1). No green property is citable until both pass. |
| G10 | Free-scope drift onto known ground | Rule S3: re-run blind before concluding the system is quiet. |
| G11 | A clean round on a shrinking scope | The stop rule reads the *shipping* surface. A clean round on a system smaller than the one being launched does not count. |
| G12 | A tool's exit code taken as evidence the tool ran | G6 and G7 generalised from a read to a whole tool. Every tool row carries a minimum coverage assertion (§6.6). |
| G13 | Counting cross-family agreement as extra findings | Agreement is evidence, never a second row (Rule M4). |
| G14 | Closing a row against a commit that is not in the shipping history | Ancestry assertion, re-run every release (§11). |
| G15 | Resolving a disagreement by re-prompting until it agrees | Disagreements go to debate and to the dissent register (§6.8). A re-prompt is not a third opinion. |

---

## 17. Publication obligations

The questions a firm's report answers, and the position on each today.

| # | obligation | position today |
|---|---|---|
| 1 | **Scope freeze and commit pinning** | Each report names the source and the build commit of every contract it lists, and says whether the deployed bytecode was reproduced from it. |
| 2 | **Scope in and scope out, both listed** | Section 2 of each report lists the contracts and the exclusions. |
| 3 | **Severity rubric** | Section 4 of each report defines the severity words. The matrix behind them is in §7. |
| 4 | **Who arbitrates, under what standard** | A named human holds the final call, overturn standard "clearly wrong" (§6.8). |
| 5 | **Dedup stated as a test** | The location-shaped key and the merge situations (§6.9). |
| 6 | **False-positive rate** | Not published. |
| 7 | **Coverage evidence** | Kept in the private record (§3.4). Not published. |
| 8 | **What the stop rule proves, and does not** | §10.4 and §14. |
| 9 | **Reproducibility** | Commits, compiler settings and addresses are published. A review pass is not reproducible byte for byte (§14), and older passes have incomplete provenance. |
| 10 | **Who reviewed the reviewers** | The human reviewer is named. Not every finding was checked by a second independent reviewer, and no rate is published. |
| 11 | **Effort** | Described by the method. No figures are published (§18). |
| 12 | **Non-goals** | §0.2 and §14: no live-incident response, no physical or organisational security review, no review of off-chain software, and no validation of the economic model's *design* beyond what the stated derivations permit. |
| 13 | **The named blind spot** | Novel-mechanism economics with no analogue in the training data, stated as a limitation and not as a solved item (§14). |

### 17.1 Corrections to the received wisdom

The corrections this campaign verified, including the ten-axis code-maturity scorecard, the
Rekt Test provenance, the non-existent "two firms, same codebase" overlap study and its computable
substitute, and a widely repeated scope-drift rule that exists in no primary source, are stated once
with their sources in `method/landscape.md`. Nothing in a published report may restate one
without citing it there.

One prescription belongs here rather than in the registry. At least one firm's published position
makes mathematical correctness *secondary* and the client's job to specify. Use such reports as prior
art for code shape. Do not cite that methodology as authority for treating economic review as a
first-class deliverable, because this framework treats it as the first-class deliverable.

---

## 18. Figures

Published reports state no effort and no coverage figures. The method is described by what it requires, not by how
often it ran.

---

## 19. Files

| file | owns |
|---|---|
| `METHODOLOGY.md` | this document: why rounds are shaped as they are. Read once, outside a round. |
| `method/SKILL.md` | the round runner: token discipline, loop, eye budget, gates. Read to run a round. |
| `method/finding-template.md` | the required finding and report format (published as `method/finding-template.md`): numbers provenance, two-sided proof. |
| `method/landscape.md` | input registry with provenance, duplication measurement, rejected and unreachable lists. Never loaded by a cohort. |
| `DISCLOSURE.md` | the disclosure policy in full. |

---

## Appendix A. Prior art, and what the literature permits us to claim

Trimmed from the input registry. Every figure here is measured by the cited source, not by this
campaign, and the full provenance is in `method/landscape.md`.

### A.1 LLM-assisted auditing

| work | result | what it means for this framework |
|---|---|---|
| **GPTScan** (ICSE 2024) | Raw model precision 57.14% on hard logic bugs at 83.33% recall. The static-confirmation step cut false positives by roughly two-thirds. | Confirmation is not optional. This is the empirical basis for refute-first (§6.7) and for the math-bounds gate: an unconfirmed model claim is a coin flip dressed as a finding. |
| **Self-consistency** (Wang et al. 2022) | Majority vote over sampled reasoning paths raises accuracy. | Supports cohorts, but it is *same-model resampling*. It is not evidence for model-family diversity, and this framework does not cite it as such (Rule M5). |
| **LLM-as-a-judge** (Zheng et al. 2023) | Model judges agree with human preference above 80%, roughly inter-human agreement. | The ceiling on what an automated judge can do. It is why a judge exists in the pipeline at all. |
| **Rating Roulette** (2025) | Judge self-consistency by Krippendorff's alpha as low as 0.27 to 0.56. | **A judge that disagrees with itself cannot arbitrate.** This is why arbitration is a named human and why splits go to a third reviewer rather than a re-run. |
| **Bias in the Loop** (2026) | Framing bias swings judge output by +31.6 points; verbosity bias by -15.7; baseline self-consistency as low as 50.4%. | The direct justification for the neutral scope brief (§6.2), for stripping scores and labels before triage, and for banning persona conditioning. |
| **Curl AI-slop measurement** (2025) | About 20% of one year's security submissions were AI slop; about 5% genuine. | The reader's prior. It is earned. |
| **LogicScan, LLM4Vuln, SmartBugs, SolidiFI, AuditGPT, SmartAuditFlow** | Not fetched, or not searched in the 2026-09-09 sweep. | Recorded as a **gap, not an absence**. A framework that lists only the literature it read as if that were the literature is doing the thing it accuses others of. |

### A.2 Where findings actually come from

| work | result | consequence |
|---|---|---|
| **Code4rena community findings**, 394 contests, 55,461 rows | 33.5% of Highs and 42.3% of Mediums were found by exactly one of a median 39 wardens. | The empirical case for many independent readers rather than one thorough one. It is the numeric backbone of M1 and M2. |
| **ack3 H1-2026 incident dataset**, 135 incidents | 67.6% of exploit paths at audited victims lay **outside the audit scope**, carrying 94.4% of that subset's dollars. Median audit age at an in-scope incident: 18 months. | Scope beats method. This is Rule S4: point free cohorts at the periphery, not at the most-audited kernel. |
| **SoK: DeFi Attacks** (IEEE S&P 2023), 181 incidents | A protocol-*design* layer accounts for 40% of incidents with 6% tool coverage, against 20% for the code layer. Exactly 1 of 181 triggered an emergency pause within the first hour. | Economic review is a first-class deliverable, not an appendix. And a pause lever nobody pulls in time is not a control. |
| **Web3Bugs** (ICSE 2023), 492 labelled bugs | 79.2% of exploitable bugs need a high-level semantic oracle to detect. | Static tools cannot be the audit. They are the precondition (§6.6). |
| **DeFiLlama hacks**, 1,261 incidents, $20.64B | Key compromise: 12.1% of incidents, **41.4% of all dollars**. Frontend and infrastructure: 95 incidents, $1,037M. | Blast radius is recorded as its own axis (§7.3), and the periphery is in scope. |
| **Audit-at-launch against breach probability**, 4,000+ protocols | Not statistically significant. | "It was audited" is never a compensating control, in this ledger or anyone's. |

### A.3 Firm process, adopted or rejected

| practice | source | disposition here |
|---|---|---|
| Effort published in engineer-weeks with headcount and dates | firm reports | Not adopted: effort is described by method (§17 obligation 11). |
| A *Coverage Limitations* section | firm reports | Adopted as §14 and §17 obligation 2. |
| Difficulty as a second axis; `Undetermined` as a verdict | firm reports | Adopted (§7.3). |
| A code-maturity scorecard | firm reports | Noted, and noted as language-dependent: the axis count differs between that firm's own reports, which is one of the corrections in the registry. |
| Heterogeneous multi-person teams, senior arbitration | published engagement handbooks | This is M1 and M3, and the reason the framework exists in this shape. |
| Two senior researchers pairing, understanding and subversion in the same head | firm blog | Adopted as the paired-lens cohort. |
| Same-root-cause dedup, judge and sponsor separation, escalation with a penalty | contest platform rules | Adopted alongside the location-shaped key (§6.9). Escalation cost is not adopted. |
| A mandatory coded proof of concept for High and Medium | contest platform rules | Adopted as the promotion gate (§6.3). |
| Documented behaviour, therefore dismiss | inbound-report triage brocards | **Rejected with reasons** (§6.7). Written for third-party libraries whose documentation is a published contract. |
| Mathematical correctness as secondary, and the client's job to specify | firm documentation | **Rejected as authority** (§17.1). Economic correctness is the first-class deliverable here. |
| Self-reported vendor AI-auditor recall benchmarks | vendor pages | **Rejected as marketing.** No disclosed methodology. |

### A.4 The residue

The 2026-09-09 sweep read every registered source, cloned repositories at a pinned commit, and
measured 88% to 90% duplication against the toolkit that already existed. The residue clustered in
places no checklist pack contains: firm process and report anatomy, coverage-ratio AMM prior art,
compiler and linked-library internals, and invariant-harness doctrine.

The flat return on more checklist items is itself a measured finding. It is why the next sweep is
pointed at scope, and why the three multipliers in §0.3, and not the knowledge layer, are what this
framework claims.
