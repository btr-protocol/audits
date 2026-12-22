---
title: "Security review: BTR Pool v2.3"
description: "Security review of BTR Pool v2.3 (kernel v15) on Monad: scope, compiler settings, deployed addresses, method and published findings."
audience: both
type: reference
status: draft
lang: en
updated: "2026-12-22"
publish: true
---
# Security review: BTR Pool v2.3

| Field | Value |
|---|---|
| Version | BTR Pool v2.3 |
| Kernel | v15, `storageVersion()` = 15 |
| Chain | Monad mainnet (chain id 143) |
| Review period | 2026-12-09, ongoing |
| Deployment | Not deployed |
| Source | Added when the release is deployed |
| Status | Under review, not active |

## 1. Summary

v2.3 is the next BTR Pool release. It replaces the pool, Admin and Flash implementations and the libraries they link,
behind the existing proxies. It is under review and not active: the pool runs v2.2, and user funds are not exposed to
v2.3 code. The addresses and build commit are added when the release is deployed.

Only the on-chain Solidity code identified in Section 2 is in scope. Off-chain software is not covered by any report in
this series. This is an internal review by the BTR engineering team. It is not an independent third-party audit.

The review is ongoing. This report states no conclusion.

## 2. Scope

### 2.1. Source

The build commit is added when the release is deployed.

### 2.2. Compiler and settings

| Setting | Value |
|---|---|
| Applies to | release build profile on 2026-12-22 |
| Compiler | Solar |
| Language version | 0.8.38 |
| Optimizer runs | 2000 |
| Via-IR | `via_ir = true` in the build profile |
| EVM version | `osaka` |
| Bytecode hash | none |
| CBOR metadata | disabled |

### 2.3. Contracts

Every address below returned code from the public Monad RPC on 2026-12-22. "Yes" under Reproduced means that the build
commit compiles to the deployed bytecode, apart from immutable values and linked library addresses. "No" means that
this has not been shown.

| Contract | Source | Build commit | Reproduced | Deployed address |
|---|---|---|---|---|
| Pool (proxy) | `PoolProxy.sol` | unchanged since v2.0 | Yes | `0xbbbbbbbd7060b1CED79c381eAD40d73FcB9Ae0C6` |
| Admin (proxy) | ERC-1967 proxy | unchanged since v2.0 | Yes | `0xbbbbbbb11d97d894264e1928144c2433D8734cea` |
| Flash (proxy) | ERC-1967 proxy | unchanged since v2.0 | Yes | `0xbbbbbbb16959356457A6F357525Cfea95d463520` |

Only the addresses in this table belong to the release. The addresses and build commit are added when the release is
deployed. On 2026-12-22 at block 133020588 the pool returned `storageVersion()` = 14, the three proxies pointed at
their v2.2 implementations, and no upgrade was pending on chain.

### 2.4. Library links

Library links are added when the release is deployed.

### 2.5. Exclusions

Third-party token contracts, external yield venues and all off-chain software are out of scope. External protocols are
treated as trusted to behave per their own specifications; integration assumptions are in scope.

## 3. Methodology

The code is reviewed in passes. Each pass reads the contracts through a defined lens: economic solvency and coverage,
oracle and mark handling, access control and governance, upgradeability and storage layout, flash-loan and reentrancy
paths, arithmetic and rounding, or external yield-venue integration. Candidate findings are checked against the source
and, where practical, reproduced with a test or a trace. The depth of independent verification differs between reviews,
and not every recorded finding has an independent reproduction. The method is described in
[METHODOLOGY.md](https://github.com/btr-protocol/audits/blob/main/METHODOLOGY.md).

Human reviewer and coordinator: Paul de Renty.

## 4. Severity definitions

Severity combines impact and likelihood, assessed at the deployed configuration.

| Severity | Definition |
|---|---|
| Critical | Direct loss or permanent lock of user or LP funds, or protocol insolvency, reachable without privileged access or unusual preconditions. |
| High | Loss or lock of funds, or mispricing, under realistic conditions; or a privileged action that escapes its intended controls or causes loss through a single mistake. |
| Medium | Bounded value leakage, accounting drift or loss of availability that needs specific market or configuration conditions; or a governance or safety control weaker than designed. |
| Low | Limited impact, edge-case misbehaviour, or a defence-in-depth gap with no direct path to loss. |
| Informational | Code quality, consistency or standards-compliance issue with no direct security impact. |

## 5. Findings

The list is not complete. Findings that affect deployed code are published after remediation, under
[DISCLOSURE.md](https://github.com/btr-protocol/audits/blob/main/DISCLOSURE.md). Open findings, and
findings closed without a code change, are not listed.

This report lists no finding.

## 6. Disclaimer

This report reflects a review of the Solidity code identified in Section 2. It does not cover other versions, later
deployments, off-chain software, third-party protocols the contracts integrate with, token contracts, or parameters set
after the dates above. A security review reduces risk but does not prove the absence of defects, and it is not an
endorsement of the protocol or of any listed asset. Nothing in this report is investment, legal or financial advice.
Using the protocol carries risk, including complete loss of funds.

Report vulnerabilities in deployed BTR contracts to **security@btr.markets**. Please do not open a public issue for
anything exploitable.
