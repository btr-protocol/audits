---
title: "Security review: BTR Pool v2.1"
description: "Security review of BTR Pool v2.1 (kernel v12) on Monad: scope, compiler settings, deployed addresses, method and published findings."
audience: both
type: reference
status: live
lang: en
updated: "2026-12-22"
publish: true
---
# Security review: BTR Pool v2.1

| Field | Value |
|---|---|
| Version | BTR Pool v2.1 ([version table](https://btr.markets/docs/2-4-versions)) |
| Kernel | v12, `storageVersion()` = 12 |
| Chain | Monad mainnet (chain id 143) |
| Review period | 2026-12-22 |
| Deployment | Implementations activated 2026-11-25 18:49:37 UTC (block 125364882) |
| Source | `dex-evm@b6f12f36` |
| Status | Superseded by v2.2 on 2026-12-08 |

## 1. Summary

v2.1 upgraded the pool, Admin and Flash implementations behind the v2.0 proxies, with the libraries they link and the
mark store. It moved the flash-loan repayment check from Flash into the pool, gave Flash a fixed reference to the pool
factory, and added a governable fee floor and a one-time function that raises the limits of the cooperative discount.
Proxy addresses, access control and the pool factory did not change.

Only the on-chain Solidity code identified in Section 2 is in scope. Off-chain software is not covered by any report in
this series. This is an internal review by the BTR engineering team. It is not an independent third-party audit.

## 2. Scope

### 2.1. Source

The implementations and libraries are built from `dex-evm@b6f12f36`, with access-control primitives at
`shared@ccebe7e9`. CoopArb is built from `dex-evm@08301be6`. The deployed source was reviewed as a whole on 2026-12-22,
after v2.1 had been superseded. The records of earlier reviews do not cover this exact commit.

### 2.2. Compiler and settings

| Setting | Value |
|---|---|
| Applies to | all contracts below except the proxies |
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
| Pool (implementation) | `Pool.sol` | `dex-evm@b6f12f36` | Yes | `0x997d371684Ccd06A28b3Ba51baA0E8fEc8f37063` |
| Admin (implementation) | `Admin.sol` | `dex-evm@b6f12f36` | Yes | `0x9a3F9848FcC938d336a05ae48E21f80151c4B96b` |
| Flash (implementation) | `Flash.sol` | `dex-evm@b6f12f36` | Yes | `0x2de5FE3Ee7C9AD2c6F726fe771e3898d3A7A9585` |
| MarkStoreP8 | `MarkStoreP8.sol` | `dex-evm@b6f12f36` | Yes | `0x37bc525f874ddb1492647be2eE7a668640f2896c` |
| PricingLib (library) | `PricingLib.sol` | `dex-evm@b6f12f36` | Yes | `0x988dB36b816b9B57fc597CC5AA5e8C701A22715b` |
| PoolLiquidityLib (library) | `PoolLiquidityLib.sol` | `dex-evm@b6f12f36` | Yes | `0x29BC3381d8021B7d223a8D99c3fF9A9CbCd81957` |
| PoolConfigLib (library) | `PoolConfigLib.sol` | `dex-evm@b6f12f36` | Yes | `0x22169178aa623444bfD308f7828Ea83bcF22FcfD` |
| CovLib (library) | `CovLib.sol` | `dex-evm@b6f12f36` | Yes | `0xa7290B1397Dad1c4EdfefeD3DDc7d9316c798Cd5` |
| NUQuarticLib (library) | `NUQuarticLib.sol` | `dex-evm@b6f12f36` | Yes | `0xe81d4A755ccF58fb5436f718BB011D38bDf25aa0` |
| AdminParamsLib (library) | `AdminParamsLib.sol` | `dex-evm@b6f12f36` | Yes | `0x48247c4bB6c31141c209Fe7767AcFc53Eab506D3` |
| Pool (proxy) | `PoolProxy.sol` | unchanged since v2.0 | Yes | `0xbbbbbbbd7060b1CED79c381eAD40d73FcB9Ae0C6` |
| Admin (proxy) | ERC-1967 proxy | unchanged since v2.0 | Yes | `0xbbbbbbb11d97d894264e1928144c2433D8734cea` |
| Flash (proxy) | ERC-1967 proxy | unchanged since v2.0 | Yes | `0xbbbbbbb16959356457A6F357525Cfea95d463520` |
| CoopArb | `CoopArb.sol` | `dex-evm@08301be6` | Yes | `0xbbbbbbb38Bb56E3C5ee4a6742Ef54d658A46a08f` |

The implementations and libraries were created between block 122762916 on 2026-11-16 and block 123291288 on 2026-11-18,
and CoopArb at block 123005840 on 2026-11-17. MarkStoreP8 is an address stored in the Pool implementation, not a linked
library. AccessControl, PoolFactory, Router, PoolLens, the first CoopArb, LPToken and the yield hooks of v2.0 are
listed in the v2.0 report. While v2.1 was active, OpenPoolFactory and CurvanceYieldHook with its libraries and WMON
clone were also deployed, and the WMON clone was attached to the pool on 2026-12-02 at block 127388598. They are listed
in the v2.2 report.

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
