# Internal security reviews

One security review per BTR Pool version, run by the BTR engineering team under
[METHODOLOGY.md](../../METHODOLOGY.md). Every report has the same sections: summary, scope (source, compiler and
settings, deployed addresses, library links), methodology, severity definitions, findings and disclaimer. Only on-chain
Solidity code is in scope.

The lists of findings are not complete. Findings that affect deployed code are published after remediation, under
[DISCLOSURE.md](../../DISCLOSURE.md). These are internal reviews. They are not independent third-party audits.

| Report | Kernel | Review period | Deployment | Status |
|---|---|---|---|---|
| [BTR Pool v1](pool-v1.md) | v7 | 2026-09-02 to 2026-10-02 | Pool proxy created 2026-10-01 12:40:10 UTC (block 109610388) | Superseded by v2.0 on 2026-11-13 |
| [BTR Pool v2.0](pool-v2.0.md) | v12 | 2026-10-20 to 2026-11-12 | Pool proxy created 2026-11-13 00:32:40 UTC (block 121744422) | Superseded by v2.1 on 2026-11-25 |
| [BTR Pool v2.1](pool-v2.1.md) | v12 | 2026-12-22 | Implementations activated 2026-11-25 18:49:37 UTC (block 125364882) | Superseded by v2.2 on 2026-12-08 |
| [BTR Pool v2.2](pool-v2.2.md) | v14 | 2026-11-20 to 2026-11-30, and 2026-12-22 | Implementations activated 2026-12-08 02:09:50 UTC (block 128886293) | Live since 2026-12-08 |
| [BTR Pool v2.3](pool-v2.3.md) | v15 | 2026-12-09, ongoing | Contracts deployed, upgrade requested 2026-12-23 21:55:56 UTC (block 133413450), not executed | Under review, not active |

The earlier address `internal-audit-2026-09.md` redirects to `pool-v1.md`.
