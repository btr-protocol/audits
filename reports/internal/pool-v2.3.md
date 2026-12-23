---
title: "Security review: BTR Pool v2.3"
description: "Security review of BTR Pool v2.3 (kernel v15) on Monad: scope, compiler settings, deployed addresses, method and published findings."
audience: both
type: reference
status: draft
lang: en
updated: "2026-12-23"
publish: true
---
# Security review: BTR Pool v2.3

| Field | Value |
|---|---|
| Version | BTR Pool v2.3 |
| Kernel | v15, `storageVersion()` = 15 |
| Chain | Monad mainnet (chain id 143) |
| Review period | 2026-12-09, ongoing |
| Deployment | Contracts deployed, upgrade requested 2026-12-23 21:55:56 UTC (block 133413450), not executed |
| Source | `dex-evm@1af7724f` |
| Status | Under review, not active |

## 1. Summary

v2.3 is the next BTR Pool release. It replaces the pool, Admin and Flash implementations and the libraries they link,
behind the existing proxies. The contracts are deployed and the upgrade was requested on chain on 2026-12-23. The
upgrade can be executed from 2026-12-30 21:55:56 UTC at the earliest, and it has not been executed. The release is under
review and not active: the pool runs v2.2, and user funds are not exposed to v2.3 code.

Only the on-chain Solidity code identified in Section 2 is in scope. Off-chain software is not covered by any report in
this series. This is an internal review by the BTR engineering team. It is not an independent third-party audit.

The review is ongoing. This report states no conclusion.

## 2. Scope

### 2.1. Source

The contracts are built from `dex-evm@1af7724f`, with access-control primitives at `shared@00df7bfd`.

### 2.2. Compiler and settings

| Setting | Value |
|---|---|
| Applies to | all contracts below except the proxies |
| Compiler | Solar |
| Language version | 0.8.38 |
| Optimizer runs | 2000 |
| Via-IR | `via_ir = true` in the build profile |
| EVM version | `osaka` |
| Bytecode hash | none |
| CBOR metadata | disabled |

### 2.3. Contracts

Every address below returned code from the public Monad RPC on 2026-12-23. "Yes" under Reproduced means that the build
commit compiles to the deployed bytecode, apart from immutable values and linked library addresses. "No" means that
this has not been shown.

| Contract | Source | Build commit | Reproduced | Deployed address |
|---|---|---|---|---|
| Pool (proxy) | `PoolProxy.sol` | unchanged since v2.0 | Yes | `0xbbbbbbbd7060b1CED79c381eAD40d73FcB9Ae0C6` |
| PoolHot (implementation) | `PoolHot.sol`, `HotIO.sol`, `HotMarks.sol`, `SwapKernel.sol` | `dex-evm@1af7724f` | Yes | `0xbbbbbbb74E99c379703254e524d6468efa0996cb` |
| PoolCold | `PoolCold.sol` | `dex-evm@1af7724f` | Yes | `0xbbbbbbb77c2184aeC38aFb0d0a09E503fb9bEd5A` |
| PoolPush | `PoolPush.sol`, `HotMarks.sol` | `dex-evm@1af7724f` | Yes | `0xbbbbbbb7B32537f01462Cb79ecE13Ee2AeB79e80` |
| ColdAdmin | `ColdAdmin.sol` | `dex-evm@1af7724f` | Yes | `0xbbbbbbb7869F1bD0049550233Dbe8A76DE51f4C9` |
| ColdLP | `ColdLP.sol` | `dex-evm@1af7724f` | Yes | `0xbbbbbbb78Ea783F723e392fB4e81486C57A71370` |
| ColdHooks | `ColdHooks.sol` | `dex-evm@1af7724f` | Yes | `0xbbbbbbb7a08FCDEd52C46808324F1BF9130c1d0b` |
| ColdRef | `ColdRef.sol` | `dex-evm@1af7724f` | Yes | `0xbbbbbbb7AC2b25b7601Caac85812481a311CfA96` |
| ColdAdminLib (library) | `ColdAdminLib.sol` | `dex-evm@1af7724f` | Yes | `0xbbbbbbb73AF04404e533F6b3980DaE033578c5F6` |
| AdminParamsLib (library) | `AdminParamsLib.sol` | `dex-evm@1af7724f` | Yes | `0xbbbbbbb73eFBE57178e8673009Be562A5cDd5d7d` |
| Admin (proxy) | ERC-1967 proxy | unchanged since v2.0 | Yes | `0xbbbbbbb11d97d894264e1928144c2433D8734cea` |
| Admin (implementation) | `Admin.sol` | `dex-evm@1af7724f` | Yes | `0xbbbbbbb7440Eb16307E32B715B5b814FE2b6CaC1` |
| Flash (proxy) | ERC-1967 proxy | unchanged since v2.0 | Yes | `0xbbbbbbb16959356457A6F357525Cfea95d463520` |
| Flash (implementation) | `Flash.sol` | `dex-evm@1af7724f` | Yes | `0xbbbbbbb3e0d6FF3E02C7CbdA6d878B19199C00b9` |

Only the addresses in this table belong to the release. The contracts were created on 2026-12-23 between 13:55:46 and
13:55:54 UTC (blocks 133317935 to 133317962), except the Flash implementation, created on 2026-12-20 at 22:19:21 UTC
(block 132559518). The pool and Flash upgrades were requested on 2026-12-23 at 21:55:25 UTC (block 133413349), and the
Admin upgrade at 21:55:56 UTC (block 133413450). On 2026-12-23 at block 133414678 the pool returned `storageVersion()`
= 14, and the three proxies pointed at their v2.2 implementations.

### 2.4. Library links

The links are read from the deployed bytecode. A contract that is in the table above and not in this one links no
library.

| Contract | Linked libraries |
|---|---|
| PoolCold | ColdAdminLib |
| ColdAdmin | ColdAdminLib |
| Admin | AdminParamsLib |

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
