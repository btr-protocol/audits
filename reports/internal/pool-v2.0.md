---
title: "Security review: BTR Pool v2.0"
description: "Security review of BTR Pool v2.0 (kernel v12) on Monad: scope, compiler settings, deployed addresses, method and published findings."
audience: both
type: reference
status: live
lang: en
updated: "2026-12-22"
publish: true
---
# Security review: BTR Pool v2.0

| Field | Value |
|---|---|
| Version | BTR Pool v2.0 ([version table](https://btr.markets/docs/2-4-versions)) |
| Kernel | v12, `storageVersion()` = 12 |
| Chain | Monad mainnet (chain id 143) |
| Review period | 2026-10-20 to 2026-11-12 |
| Deployment | Pool proxy created 2026-11-13 00:32:40 UTC (block 121744422) |
| Source | `dex-evm@e8cd88da` (core), `dex-evm@36ca6028` (yield hooks) |
| Status | Superseded by v2.1 on 2026-11-25 |

## 1. Summary

v2.0 is the first BTR Pool v2 release on Monad: a new contract set behind new proxies, with its own access control,
pool factory, router, lens and yield hooks.

Only the on-chain Solidity code identified in Section 2 is in scope. Off-chain software is not covered by any report in
this series. This is an internal review by the BTR engineering team. It is not an independent third-party audit.

## 2. Scope

### 2.1. Source

Commits are the recorded build commits. The core contracts are recorded at `dex-evm@e8cd88da`. The yield-hook contracts
are recorded at `dex-evm@36ca6028`, whose hook sources are identical to `dex-evm@78e7747c` and whose other contract
sources are identical to the core commit. AccessControl is recorded at `shared@ccebe7e9`. The proxies, PoolFactory,
Router, PoolLens, CoopArb and LPToken were not recorded separately and are listed at the core commit.

### 2.2. Compiler and settings

| Setting | Value |
|---|---|
| Applies to | all contracts below except the proxies and clones |
| Compiler | solc (MarkStoreP8: Solar) |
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
| AccessControl | `AccessControl.sol` | `shared@ccebe7e9` | Yes | `0xbbbbbbb10CD446E774fAFE513Bb2B7669Fe823D5` |
| Pool (proxy) | `PoolProxy.sol` | `dex-evm@e8cd88da` | Yes | `0xbbbbbbbd7060b1CED79c381eAD40d73FcB9Ae0C6` |
| Pool (implementation) | `Pool.sol` | `dex-evm@e8cd88da` | No | `0xf1dd174b3540F298809d51E06Ffc9F7F05b161F5` |
| PoolFactory | `PoolFactory.sol` | `dex-evm@e8cd88da` | No | `0xbbbbbbb16b9B5Fa94AD8CD35e696bEA55DB9C8B0` |
| Admin (proxy) | ERC-1967 proxy | `dex-evm@e8cd88da` | Yes | `0xbbbbbbb11d97d894264e1928144c2433D8734cea` |
| Admin (implementation) | `Admin.sol` | `dex-evm@e8cd88da` | No | `0x231f8d727A6082B7aE2F47055640DC2B82a1FA9a` |
| Flash (proxy) | ERC-1967 proxy | `dex-evm@e8cd88da` | Yes | `0xbbbbbbb16959356457A6F357525Cfea95d463520` |
| Flash (implementation) | `Flash.sol` | `dex-evm@e8cd88da` | No | `0xDAb1cc5c72df7bad5e7eBCbadC01956b93E3feA6` |
| MarkStoreP8 | `MarkStoreP8.sol` | `dex-evm@e8cd88da` | No | `0x1B3C22d2Bdc4CB5dCFBcDC12485B8914a70b2027` |
| Router | `Router.sol` | `dex-evm@e8cd88da` | No | `0xbbbbbbb17647a22D61E49d62a95445B1284b1296` |
| PoolLens | `PoolLens.sol` | `dex-evm@e8cd88da` | No | `0x4eC4E80442C8cB0333ce3E58eC68A96e70f24867` |
| CoopArb | `CoopArb.sol` | `dex-evm@e8cd88da` | No | `0xbbbbbbb2A9C5b6DA52F2cC79f6A306EBCB37E5cF` |
| LPToken (implementation) | `LPToken.sol` | `dex-evm@e8cd88da` | No | `0x13Dc03368EfdCF6064c4F8a6a40a587bF6275d3c` |
| PricingLib (library) | `PricingLib.sol` | `dex-evm@e8cd88da` | No | `0x8a87e145C264B7906a7a0769e7e7124d399Ce087` |
| PoolLiquidityLib (library) | `PoolLiquidityLib.sol` | `dex-evm@e8cd88da` | No | `0xaA58f0E0921C6D5d94EAA09a52BFCDc5c6BA9898` |
| PoolConfigLib (library) | `PoolConfigLib.sol` | `dex-evm@e8cd88da` | No | `0x81e0fEfb8261ba482C7b10b2d65Fa52Ae3B14182` |
| AdminParamsLib (library) | `AdminParamsLib.sol` | `dex-evm@e8cd88da` | No | `0x875e6717CFF77333a97706B08972Aa2C5fEAa830` |
| NUQuarticLib (library) | `NUQuarticLib.sol` | `dex-evm@e8cd88da` | No | `0x8f10c8E8C28BE9A092cE967962348728cD80F558` |
| CovLib (library) | `CovLib.sol` | `dex-evm@e8cd88da` | No | `0x4c8583B9FD9fF17c3BdBF231d16e5A1B7DEeC567` |
| AaveV3YieldHook (implementation) | `AaveV3YieldHook.sol` | `dex-evm@36ca6028` | No | `0xbbbbbbb2F8A26017Ee99cCD31ECF2fd54c4a7913` |
| ERC4626YieldHook (implementation) | `ERC4626YieldHook.sol` | `dex-evm@36ca6028` | No | `0xbbbbbbb2FF2C71BDA43e46a70d11bF3A937cb967` |
| PendleYieldHook (implementation) | `PendleYieldHook.sol` | `dex-evm@36ca6028` | No | `0xbbbbbbb34478A467C568E218e4c41cCe508c50e8` |
| YieldHookLib (library) | `YieldHookLib.sol` | `dex-evm@36ca6028` | No | `0x43e26dAb3902e39D12E5bc022a209c1ec787C1d5` |
| YieldHookTraitsLib (library) | `YieldHookTraitsLib.sol` | `dex-evm@36ca6028` | No | `0x8fa2b94eEfA2A2565bc38bA57a6c8daf2B151c1a` |
| PendleLib (library) | `PendleLib.sol` | `dex-evm@36ca6028` | No | `0x1fA26e3f38c387C4C6dFbAac6Db00Ea1d378adeD` |
| USDC yield hook (clone) | clone of AaveV3YieldHook | as implementation | No | `0xbbbbbbbf7a1D4564f863c71DD7547a3c05Cc9ca4` |
| mUSD yield hook (clone) | clone of AaveV3YieldHook | as implementation | No | `0xbbbbbbbF80dD41eAdcCFBaC4BB42a20786c19eBF` |
| AUSD yield hook (clone) | clone of AaveV3YieldHook | as implementation | No | `0xbbbbbbbf9E5FCCEbe6dB57D0eF25b04225Aca99A` |
| GHO yield hook (clone) | clone of AaveV3YieldHook | as implementation | No | `0xbbbbbbbFA7fd15f6179a0c88b4fb7aE7Ba29f017` |
| USDT0 yield hook (clone) | clone of AaveV3YieldHook | as implementation | No | `0xbbbbbbbfb642BC167e3a959763CE54dB27ef60e3` |
| USDe yield hook (clone) | clone of AaveV3YieldHook | as implementation | No | `0xbbbbbbb1E21B49Ff64B3D8444c1eD7C3eCe658de` |
| syrupUSDC yield hook (clone) | clone of AaveV3YieldHook | as implementation | No | `0xbbbbbbb2860E994af6CA63CE2C2bac78D6E485AA` |
| WETH yield hook (clone) | clone of ERC4626YieldHook | as implementation | No | `0xbbbbbbb1a709EA84D0Dd0C0e850068B7b42437Db` |
| USDat yield hook (clone) | clone of PendleYieldHook | as implementation | No | `0xbbbbbbb347517F2476c24852bED79fc805726c76` |

The core contracts and their libraries were created on 2026-11-12 between blocks 121557107 and 121557323, the
yield-hook implementations and their libraries on 2026-11-12 between blocks 121733550 and 121733603, and the yield-hook
clones on 2026-11-13 between blocks 121744498 and 121744647. Proxies keep their address across releases; the
implementation and library addresses are those deployed at v2.0. Yield hooks and LP tokens are EIP-1167 clones of the
implementations above and carry no logic of their own.

### 2.4. Library links

The links are read from the deployed bytecode. A contract that is in the table above and not in this one links no
library.

| Contract | Linked libraries |
|---|---|
| Pool | PricingLib, PoolLiquidityLib, PoolConfigLib |
| PoolLiquidityLib | PricingLib, PoolConfigLib, CovLib |
| PricingLib | CovLib |
| PoolConfigLib | NUQuarticLib |
| Admin | AdminParamsLib |
| AaveV3YieldHook | YieldHookLib, YieldHookTraitsLib |
| ERC4626YieldHook | YieldHookLib, YieldHookTraitsLib |
| PendleYieldHook | YieldHookLib, YieldHookTraitsLib, PendleLib |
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

This report lists no finding.

## 6. Disclaimer

This report reflects a review of the Solidity code identified in Section 2. It does not cover other versions, later
deployments, off-chain software, third-party protocols the contracts integrate with, token contracts, or parameters set
after the dates above. A security review reduces risk but does not prove the absence of defects, and it is not an
endorsement of the protocol or of any listed asset. Nothing in this report is investment, legal or financial advice.
Using the protocol carries risk, including complete loss of funds.

Report vulnerabilities in deployed BTR contracts to **security@btr.markets**. Please do not open a public issue for
anything exploitable.
