---
title: "Security review: BTR Pool v2.2"
description: "Security review of BTR Pool v2.2 (kernel v14) on Monad: scope, compiler settings, deployed addresses, method and published findings."
audience: both
type: reference
status: live
lang: en
updated: "2026-12-22"
publish: true
---
# Security review: BTR Pool v2.2

| Field | Value |
|---|---|
| Version | BTR Pool v2.2 ([version table](https://btr.markets/docs/2-4-versions)) |
| Kernel | v14, `storageVersion()` = 14 |
| Chain | Monad mainnet (chain id 143) |
| Review period | 2026-11-20 to 2026-11-30, and 2026-12-22 |
| Deployment | Implementations activated 2026-12-08 02:09:50 UTC (block 128886293) |
| Source | `dex-evm@e3472d0f` |
| Status | Live since 2026-12-08 |

## 1. Summary

v2.2 replaced the pool implementation with a kernel split into a hot path and a cold path, and upgraded the Admin and
Flash implementations behind their existing proxies. The pool address did not change. This report also covers three
additions deployed before the activation: a Curvance yield hook, a factory that lets any address create an open pool,
and an LP token implementation for tokens listed from this release on.

Only the on-chain Solidity code identified in Section 2 is in scope. Off-chain software is not covered by any report in
this series. This is an internal review by the BTR engineering team. It is not an independent third-party audit.

## 2. Scope

### 2.1. Source

The contracts are built from `dex-evm@e3472d0f`, whose contract sources are identical to `dex-evm@b2f51685`, with
access-control primitives at `shared@ccebe7e9`. MarkStoreP8 is built from `dex-evm@b6f12f36`. PoolFactory, Router,
PoolLens, CoopArb, the LPToken implementation of v2.0 and the Aave, ERC-4626 and Pendle yield hooks are not replaced by
this release. Their live code is that of the commits in the v2.0 and v2.1 reports, not that of the release commit.

### 2.2. Compiler and settings

| Setting | Value |
|---|---|
| Applies to | all contracts below except the proxies and clones |
| Compiler | Solar |
| Language version | 0.8.38 |
| Optimizer runs | 2000 (MarkStoreP8: 200) |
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
| PoolHot (implementation) | `PoolHot.sol`, `HotFlash.sol`, `HotIO.sol`, `HotMarks.sol`, `SwapKernel.sol` | `dex-evm@e3472d0f` | Yes | `0x65C69E0c369c8E6b2EF90859439ed7c63e1FB9ED` |
| PoolCold | `PoolCold.sol` | `dex-evm@e3472d0f` | Yes | `0x891dA9CBf485F7C616240f90c8e7d0D924290905` |
| ColdAdmin | `ColdAdmin.sol` | `dex-evm@e3472d0f` | Yes | `0xc5307bDB6ac25094fF5CF18265Fa6054C1Ab06a8` |
| ColdLP | `ColdLP.sol` | `dex-evm@e3472d0f` | Yes | `0xaa0FA626788f28550F74e7C5d973C60f45Bb4E99` |
| ColdHooks | `ColdHooks.sol` | `dex-evm@e3472d0f` | Yes | `0x769b6dd70F6C6C8254951CdCEd1fD5BfD464d943` |
| ColdRef | `ColdRef.sol` | `dex-evm@e3472d0f` | Yes | `0xF9CCa3d8c567e6303cDfCF69868e70cCD6cA1047` |
| PoolMigratorV14 | `PoolMigratorV14.sol` | `dex-evm@e3472d0f` | Yes | `0xAbA50451F94AFce9Cc9Cc3a023BD5F64c2aa1213` |
| ColdAdminLib (library) | `ColdAdminLib.sol` | `dex-evm@e3472d0f` | Yes | `0x8B658F04E442b83a21978D3765E6FbEb72bf9d70` |
| AdminParamsLib (library) | `AdminParamsLib.sol` | `dex-evm@e3472d0f` | Yes | `0x6D0fB1092D90d774E751dAF4c3B1E9B1EDb643e3` |
| CovLib (library) | `CovLib.sol` | `dex-evm@e3472d0f` | Yes | `0xB7D89B1005fD08B4c20c23B0f60F94F36b2b6815` |
| NUQuarticLib (library) | `NUQuarticLib.sol` | `dex-evm@e3472d0f` | Yes | `0xe81d4A755ccF58fb5436f718BB011D38bDf25aa0` |
| MarkStoreP8 | `MarkStoreP8.sol` | unchanged since v2.1 | Yes | `0x37bc525f874ddb1492647be2eE7a668640f2896c` |
| LPToken (implementation) | `LPToken.sol` | `dex-evm@e3472d0f` | Yes | `0x696801cfF078A2e896C85136E929b3c03C0E0BBB` |
| Admin (proxy) | ERC-1967 proxy | unchanged since v2.0 | Yes | `0xbbbbbbb11d97d894264e1928144c2433D8734cea` |
| Admin (implementation) | `Admin.sol` | `dex-evm@e3472d0f` | Yes | `0xD08Aa97A9d8f86bf52e3966ca9318B5b479D0676` |
| Flash (proxy) | ERC-1967 proxy | unchanged since v2.0 | Yes | `0xbbbbbbb16959356457A6F357525Cfea95d463520` |
| Flash (implementation) | `Flash.sol` | `dex-evm@e3472d0f` | Yes | `0xfEE763Be01705F95003cC7992b06f4D3DcfF3B25` |
| OpenPoolFactory | `OpenPoolFactory.sol` | `dex-evm@e3472d0f` | Yes | `0xbbbbbbb3AB9e7Dc880F768421eDA1286F0241063` |
| CurvanceYieldHook (implementation) | `CurvanceYieldHook.sol` | `dex-evm@e3472d0f` | Yes | `0xbbbbbbb3bc7Caff4012f249D0Ab1d5BA67878b39` |
| YieldHookLib (library) | `YieldHookLib.sol` | `dex-evm@e3472d0f` | Yes | `0x2ABA7e65Ae5FF2Bc822268a5Ad1443d94B9B4dAf` |
| YieldHookTraitsLib (library) | `YieldHookTraitsLib.sol` | `dex-evm@e3472d0f` | Yes | `0x01BE6687E14A699C1b7612104A090aaD39eE16Bb` |
| WMON yield hook (clone) | clone of CurvanceYieldHook | as implementation | Yes | `0xbbbbbbb17cC20041654Ceb6ca521F84323abE71D` |

The Pool, Admin and Flash proxies point at the implementations above. The contracts of the release were created on
2026-11-30 between 05:20:15 and 05:20:30 UTC (blocks 126634903 to 126634952). NUQuarticLib and YieldHookLib were
created on 2026-11-16, and CovLib, YieldHookTraitsLib, CurvanceYieldHook, its WMON clone and OpenPoolFactory on
2026-11-28. The WMON clone was attached to the pool on 2026-12-02 at block 127388598, before the activation.
MarkStoreP8 is an address embedded in ColdAdmin, not a linked library. LP tokens listed before this release remain
clones of the v2.0 LPToken implementation.

### 2.4. Library links

The links are read from the deployed bytecode. A contract that is in the table above and not in this one links no
library.

| Contract | Linked libraries |
|---|---|
| ColdAdmin | ColdAdminLib |
| ColdAdminLib | NUQuarticLib |
| ColdLP | CovLib |
| ColdRef | CovLib |
| Admin | AdminParamsLib |
| CurvanceYieldHook | YieldHookLib, YieldHookTraitsLib |
| YieldHookTraitsLib | YieldHookLib |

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

### 5.1. Summary

| ID | Title | Severity | Status | Fix commit |
|---|---|---|---|---|
| V2.2-01 | Cooperative swap accepted the public basis | Informational | Fixed, deployed | `dex-evm@8c15d8bc` |

### 5.2. Details

#### V2.2-01: Cooperative swap accepted the public basis

| Field | Value |
|---|---|
| Severity | Informational |
| Status | Fixed, deployed |
| Affected contracts | PoolHot, ColdRef |
| Introduced in | v2.2 (before activation) |
| Fixed in | v2.2 |
| Fix commit | `dex-evm@8c15d8bc` |

**Description.** The cooperative swap function takes the pricing basis from its caller. It accepted the value that the
kernel reserves for public pricing.

**Impact.** A cooperative call with that value was priced as a public swap instead of being refused. No loss of funds is
associated with this finding.

**Resolution.** The function refuses the reserved value, on both the hot path and its cold-path counterpart. The fix was
in place before v2.2 was activated, so the defect was never live.

## 6. Disclaimer

This report reflects a review of the Solidity code identified in Section 2. It does not cover other versions, later
deployments, off-chain software, third-party protocols the contracts integrate with, token contracts, or parameters set
after the dates above. A security review reduces risk but does not prove the absence of defects, and it is not an
endorsement of the protocol or of any listed asset. Nothing in this report is investment, legal or financial advice.
Using the protocol carries risk, including complete loss of funds.

Report vulnerabilities in deployed BTR contracts to **security@btr.markets**. Please do not open a public issue for
anything exploitable.
