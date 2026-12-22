---
title: "Security review: BTR Pool v1"
description: "Security review of BTR Pool v1 (kernel v7) on Monad: scope, compiler settings, deployed addresses, method and published findings."
audience: both
type: reference
status: live
lang: en
updated: "2026-12-22"
publish: true
---
# Security review: BTR Pool v1

| Field | Value |
|---|---|
| Version | BTR Pool v1 ([version table](https://btr.markets/docs/2-4-versions)) |
| Kernel | v7, `storageVersion()` = 7 |
| Chain | Monad mainnet (chain id 143) |
| Review period | 2026-09-02 to 2026-10-02 |
| Deployment | Pool proxy created 2026-10-01 12:40:10 UTC (block 109610388) |
| Source | `dex-evm@4a40bdcb` (core), `dex-evm@942b7294` (yield hooks) |
| Status | Superseded by v2.0 on 2026-11-13 |

## 1. Summary

v1 is the first BTR Pool release on Monad: the pool, its factory, the Admin and Flash contracts, the mark store, the
router, the cooperative-arbitrage contract, the LP token and the first yield hooks.

Only the on-chain Solidity code identified in Section 2 is in scope. Off-chain software is not covered by any report in
this series. This is an internal review by the BTR engineering team. It is not an independent third-party audit.

## 2. Scope

### 2.1. Source

Commits are the recorded build commits. The core contracts are recorded at `dex-evm@4a40bdcb`, which contains the
reviewed launch head `dex-evm@0a7abfc8`. AccessControl is recorded at `shared@1f2d4fc`. The yield-hook implementations
are recorded at `dex-evm@942b7294`. That commit is dated 2026-10-02, one day after the implementations were created, so
it is not shown to be their exact source.

### 2.2. Compiler and settings

| Setting | Value |
|---|---|
| Applies to | all contracts below except the proxies and clones |
| Compiler | solc |
| Language version | 0.8.36 |
| Optimizer runs | 10000 |
| Via-IR | `via_ir = true` in the build profile |
| EVM version | `prague` |
| Bytecode hash | none |
| CBOR metadata | disabled |

### 2.3. Contracts

Every address below returned code from the public Monad RPC on 2026-12-22. "Yes" under Reproduced means that the build
commit compiles to the deployed bytecode, apart from immutable values and linked library addresses. "No" means that
this has not been shown.

| Contract | Source | Build commit | Reproduced | Deployed address |
|---|---|---|---|---|
| AccessControl | `AccessControl.sol` | `shared@1f2d4fc` | No | `0xbbbbbbbb3473f8433A8A1a044E8a102D39dC8779` |
| Pool (proxy) | `PoolProxy.sol` | `dex-evm@4a40bdcb` | No | `0xbbbbbbb04f5b762A4CdD1d89E341e2537e3267e4` |
| Pool (implementation) | `Pool.sol` | `dex-evm@4a40bdcb` | No | `0x154be75fff18c9dFdD15D7F902B64a7b93B2A638` |
| PoolFactory | `PoolFactory.sol` | `dex-evm@4a40bdcb` | No | `0xbbbbbbbbbd5e955E20F323cA1F95f8191fD0E0BF` |
| Admin (proxy) | ERC-1967 proxy | `dex-evm@4a40bdcb` | Yes | `0xbbbbbbbb3f4840848D747b7085C89bf5D9E2E4f0` |
| Admin (implementation) | `Admin.sol` | `dex-evm@4a40bdcb` | No | `0x572288d1378AB3Bd3eaecbd0682B9E513501D434` |
| Flash (proxy) | ERC-1967 proxy | `dex-evm@4a40bdcb` | Yes | `0xbbbbbbbb17d75FF66b3A9521c919a210637F3eCf` |
| Flash (implementation) | `Flash.sol` | `dex-evm@4a40bdcb` | No | `0x399d335D47eB2589b1692b4adB32f315581E6Db8` |
| MarkStoreP8 | `MarkStoreP8.sol`, `MarkStoreBase.sol` | `dex-evm@4a40bdcb` | No | `0x04425AE3b46CbC324B476EB2FfA5537Bfdcd0F6A` |
| Router | `Router.sol` | `dex-evm@4a40bdcb` | Yes | `0xbbbbbbbbb9687Ae7E49AE486e2e5C6408d2AA7fe` |
| CoopArb | `CoopArb.sol` | `dex-evm@4a40bdcb` | No | `0xbbbbbbbb4A77CeD2902712A5d153DA7bCd5942C6` |
| LPToken (implementation) | `LPToken.sol` | `dex-evm@4a40bdcb` | No | `0xfE8f89036eCdA7A3E10D4b66e72b675E880e7B7a` |
| PricingLib (library) | `PricingLib.sol` | `dex-evm@4a40bdcb` | No | `0xd3488f96E70CBc41D8Bbe830C6c8544765E90B16` |
| PoolLiquidityLib (library) | `PoolLiquidityLib.sol` | `dex-evm@4a40bdcb` | No | `0x67D99c763cB9Ed206515944aBe0D77156b04DC46` |
| PoolConfigLib (library) | `PoolConfigLib.sol` | `dex-evm@4a40bdcb` | No | `0x35a0FAa70AFA08048269dCcA7B1278d017207097` |
| NUQuarticLib (library) | `NUQuarticLib.sol` | `dex-evm@4a40bdcb` | No | `0xc1912C1570960cEF293BDeE587d561dbFa3680fA` |
| AdminParamsLib (library) | `AdminParamsLib.sol` | `dex-evm@4a40bdcb` | No | `0xB80970F51aC19031dbe5B9015F785348A18189FA` |
| AaveV3YieldHook (implementation) | `AaveV3YieldHook.sol`, `YieldHook.sol` | `dex-evm@942b7294` | No | `0xbbbbbbb0aE362Ad5Ac176026FEBBAE13a7e7968F` |
| ERC4626YieldHook (implementation) | `ERC4626YieldHook.sol`, `YieldHook.sol` | `dex-evm@942b7294` | No | `0xbbbbbbb085f2DbE947f263Fe339473698B0f7607` |
| USDC yield hook (clone) | clone of AaveV3YieldHook | as implementation | No | `0xbbbbbbb05E438f76770F4109a1feDBE7d04c0bE6` |
| WETH yield hook (clone) | clone of AaveV3YieldHook | as implementation | No | `0xbbbbbbb0CeF7E9E50E39df822eca27d108f1D7ef` |
| WMON yield hook (clone) | clone of ERC4626YieldHook | as implementation | No | `0xbbbbbbb0B455a22D784eC890c1D28Cff7CBA2fB8` |
| cbBTC yield hook (clone) | clone of ERC4626YieldHook | as implementation | No | `0xbbbbbbb0BEaAcf66068BdBa8E2a318492F752353` |

The core contracts and PoolConfigLib were created on 2026-10-01 between blocks 109600703 and 109600817, and the other
linked libraries on 2026-09-29. The yield hooks were created on 2026-10-01 between blocks 109691251 and 109691340 and
attached to the pool on 2026-10-05 between blocks 110698154 and 110698196. The libraries that the contracts inline are
in scope as part of the contracts that use them: PoolSolvencyLib, PoolIOLib, PoolHooksLib, PoolConstantsLib, MarkP8Lib,
MarkWordLib, FeedMathLib, AnchorTreeLib, YieldHookLib, TimelockLib, QuorumLib and UpgradeGate.

### 2.4. Library links

The links are read from the deployed bytecode. A contract that is in the table above and not in this one links no
library.

| Contract | Linked libraries |
|---|---|
| Pool | PricingLib, PoolLiquidityLib, PoolConfigLib |
| PoolLiquidityLib | PricingLib |
| PoolConfigLib | NUQuarticLib |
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
