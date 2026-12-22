<!-- Generated file. Do not edit here. -->

# Finding and report templates

One finding, one file. Doctrine the fields encode: severity `METHODOLOGY.md §7`, dispositions `§8`,
refute-first and the verification record `§6.7`, debate `§6.8`, dedup `§6.9`, provenance Rule M1 `§5.2`,
disclosure `§15`. A field left empty is written `n/a: <reason>`, never omitted, except: severity cell,
root cause `path:line`, scenario numbers, proof (at MEDIUM and above) and dedup key are never `n/a`. A candidate that cannot fill them,
or sits at Undetermined or traced-but-unexecuted, stays a LEAD and is not filed.

## 1. Finding

```markdown
## <ID>  <title: the mechanism and its consequence, one line, no adjectives>

| field | value |
|---|---|
| id | workbook row id (private) · report-local id, for example `V1-01` (public) |
| severity | CRITICAL / HIGH / MEDIUM / LOW / INFO / Undetermined |
| impact × likelihood | I1-I5 × L1-L4 → cell; cap applied: <none / L1 key / L2 privileged mistake>; no other cap exists |
| difficulty | low / medium / high, given the preconditions hold |
| blast radius | leg / pool / fleet / treasury / LP principal |
| class | AUDIT / QA (`§1.1`) · CODE / ECON / ORACLE / GOV / OPS / SPEC / ROUTINE |
| sub-scope · hop | e.g. hooks · pool contracts |
| affected | `Contract.function` @ repo@sha · chains · addresses |
| live_today | true / false (`§7.4`: severity is at the shipping configuration either way) |
| status | OPEN / FIXED / ACCEPTED / CLOSED / REFUTED / DUPLICATE / SUBSUMED / MOOT |
| dedup key | (contract, function, state variables, invariant, fix shape) |
```

**Severity rationale.** The `§7.2` order in one line each: harm named → invariant broken (published or
inferred) → impact level and why → likelihood as the hardest precondition → cap, if any. Example shape:
"I5: LP principal on the leg is sold at par during a real depeg. L3: needs a depeg on both feeds. HIGH
before cap; no cap applies; latent, so live_today = false."

### Root cause

`path:line` (private) or `Contract.function` (public) of the defect, plus the one sentence that states the
**mechanism**, not the symptom: "<untrusted input> reaches <operation> without <guard>", or the invariant
the code fails to preserve. A symptom ("swap succeeds", "balance drops") is not a root cause. Quote the
smallest code excerpt that shows it, headed by its site.

### Preconditions

Numbered, each with its L-level and whether it holds at the shipping configuration:

1. <actor and capability> (L4 / L3 / L2 / L1)
2. <market or protocol state, with the parameter values that make it reachable>
3. <ordering or timing requirement>

### Scenario

Numbered transaction or event steps with concrete numbers at shipping parameters: amounts, prices,
parameter values, block or time deltas, and the state after each step. End with the attacker's net and the
LP / protocol loss, both in token units and in % of the affected leg's TVL. Attacker net is after every
cost the protocol charges (fees, tolls, spreads, caps) and gas. A repeated attack states whether the bound is
a stock (one-shot to a wall) or a flow (per block / per push), and why.

### Numbers

Every number the severity rests on, one row each. Severity cites the bounded formula, not one illustrative
trade. A finding whose key number is `assumed` is not filed.

| quantity | value | provenance | source | sensitivity |
|---|---|---|---|---|
| e.g. LP loss per episode | bps of leg L | derived / measured / assumed | derived: formula + `path:line`; measured: command + snapshot hash; assumed: why | the parameter whose change flips severity, and its flip value |

### Impact

Who loses what, bounded how. Magnitude as a number or a bounded formula evaluated at shipping parameters;
blast radius (which legs, pools, chains); contagion path if any; duration. A finding with harm stated only as
a mechanism is capped at INFO (`§6.3`). Blast radius cites code, never a design memory: a multi-asset pool
whose legs share a counter-asset has radius `pool`.

### Likelihood and difficulty

Attacker cost (capital, gas, fees, tolls, opportunity), detection by existing monitors and how fast, and
what levers stop it once detected. Likelihood is the hardest precondition; difficulty is the effort once it
holds. Do not collapse the two.

### Proof

| field | value |
|---|---|
| method | trace / PoC / measurement / simulation |
| artefact | test or script path and name (PoCs are never committed: name the regression test that replaces it) |
| command | exact command, pinned heads |
| state | fork block and state hash, or the fixture and its parameter set |
| pre-fix | output at the vulnerable code: the exploit succeeds, with the key number |
| post-fix | output at the fix: the same call reverts or the key number is bounded (once a fix exists) |
| attacked direction | every direction or path the scenario uses is exercised, not a neighbour |
| status | VERIFIED (both sides observed) / DISPROVED / ERROR / traced-but-unexecuted: <blocker> (`§6.7` runner semantics) |

A sim counts only with inputs loaded from the recorded state; the validator re-runs it on a perturbed seed.

### Remediation

The fix shape (add-require / reorder / clamp / new state / control flow / redesign) and what it could
break. Precise steps or a diff sketch; for an OPEN row, the recommended option first, alternatives after,
each with its cost and residual. A requirement on a producer-controlled field names the producer's
guarantee and the on-chain measurement that confirms it (`§9.3`).

### Fix status

| field | value |
|---|---|
| fix commit | repo@sha (must descend from the freeze head, `§11`) |
| regression test | path::name, mutant it catches (`§9.1`); run on the pre-fix code and fails there |
| differential review | LN-31 verdict on the fix diff, LN-32 variant sweep result (sites checked, variants found) |
| deployed | per chain: address, tx or block of the upgrade / config change; on-chain codehash = a reproducible build at the fix commit |
| verification | the post-deploy check: tx, call output or test against the deployed code |

### Cross-validation record

| role | count | verdict | key number reproduced | provenance |
|---|---|---|---|---|
| finders | n (blind to each other) | — | — | family, requested and served model, lens, regime, priming per pass |
| challenger(s) | 1 below HIGH, 2 at HIGH+ | TRUE / FALSE / DOWNGRADE / UPGRADE | yes / no | idem; same-family exception recorded |
| cross-cohort validator | ≥ 1 | idem | yes / no | idem |
| third reviewer | on a split | idem | | idem |
| debate | link to record | settled / design advisory + dissent entry | | |
| chair verdict | | | | |

Guards checked and search patterns tried for every absence the finding asserts, listed, not summarised.

## 2. Public and private variants

| rule | private (workbook) | public (mirror, report) |
|---|---|---|
| when | at filing | only when FIXED and deployed on every chain running the code (`§15`); held in full until then, no redacted form |
| code references | `repo/path:line` and excerpts | open repos: `path:line` survives; closed repos: `Contract.function` + verified address + explorer source link; no line numbers |
| commits | full sha links | open repos: links; closed repos: `repo@sha` text |
| off-chain internals (price source, keys, infra) | kept | removed; replaced by the on-chain observable effect and the parity or test claim that bounds it |
| provenance | per pass, Rule M1 fields | none, per finding or in the report (`§5.3`) |
| ids | workbook row id | report-local id only (for example `V1-01`), numbered within each report |
| PoC | path in a gitignored scratch dir, then deleted | never; the regression test name instead |
| numbers | all | no aggregate counts; only per-finding numbers that do not depend on a private internal |

A public variant is generated from the private file, never written by hand.

## 3. Report

Every public report has the same frontmatter, header table, section numbers and shared paragraphs. A script checks it.

```markdown
# Security review: <product> v<version>

| Field | Value |   Version, Kernel, Chain, Review period, Deployment, Source, Status

## 1. Summary
What the release changed, in one paragraph; what the review covers.

## 2. Scope
### 2.1. Source                    build commits
### 2.2. Compiler and settings     one table
### 2.3. Contracts                 Contract, Source, Build commit, Reproduced, Deployed address
### 2.4. Library links             Contract, Linked libraries
### 2.5. Exclusions

## 3. Methodology
## 4. Severity definitions

## 5. Findings
### 5.1. Summary                   ID, Title, Severity, Status, Fix commit
### 5.2. Details                   one block per finding, by severity, then id

## 6. Disclaimer
```

A finding in a public report is one block, and names no person, tool or reviewer:

```markdown
#### V<version>-<number>: <title>

| Field | Value |
|---|---|
| Severity | Critical, High, Medium, Low or Informational |
| Status | Fixed, deployed |
| Affected contracts | names from the scope table |
| Introduced in | version |
| Fixed in | version |
| Fix commit | `repo@sha` |

**Description.** The defect.

**Impact.** Who or what it affected, and how far.

**Resolution.** What the fix does.
```

## 4. Worked example

The worked example lives in the private workbook and publishes with its bundle under the disclosure rule
(`METHODOLOGY.md §15`). Until it does, this template has no published worked example.
