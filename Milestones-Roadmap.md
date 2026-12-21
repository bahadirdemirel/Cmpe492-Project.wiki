# Milestones and Roadmap

**Baseline:** main `180b0a4`, 21 December 2026. Status describes the code and available evidence, not a dated delivery commitment. Product priorities have changed from the early fixed-duration/global-only plan; [Requirements 2.1](Requirements) is authoritative for the current scope.

## Delivered Implementation

| Milestone | Current result | Evidence / acceptance boundary |
| --- | --- | --- |
| Core web platform | Account/wallet authentication, URL registration, individual paid listening, favorites and public/private playlists | Implemented and automated checks available; complete newest-baseline manual acceptance remains open |
| Global voting and broadcast | Three-song rounds, normal and atomic batch votes, delegation, payouts/refunds and delayed-keeper continuity | Three-song rules introduced by [PR #5](https://github.com/bahadirdemirel/Cmpe492-Project/pull/5); simulated continuity tested |
| Web presentation and staff monitoring | Shared visual shell, staff/member navigation, aggregate charts and JUKE ledger | Staff work in [PR #7](https://github.com/bahadirdemirel/Cmpe492-Project/pull/7), monitoring/player follow-up in [PR #9](https://github.com/bahadirdemirel/Cmpe492-Project/pull/9) |
| Local jukebox and member tools | Fee-based invite rooms, configurable playlists/rules, membership controls, local settlement, favorites drafts, playlist ordering and wallet activity | Integrated by [PR #8](https://github.com/bahadirdemirel/Cmpe492-Project/pull/8); subsequent player/monitoring corrections in PR #9 |
| Golden Vote and personal Vote History | Priority purchase, uploader share, cooldown, own/delegated/local history with corrected batch counting | [PR #10](https://github.com/bahadirdemirel/Cmpe492-Project/pull/10); 213 tests and merged-main CI passed; manual Golden purchase pending |
| Whole-JUKE revenue distribution | Whole-JUKE fees (registration 10, listen 1, vote 1, room 100), treasury income instead of burns, Golden Vote 1 + 9 split, Platform Income in the admin panel, payment-only fee-model check | [PR #11](https://github.com/bahadirdemirel/Cmpe492-Project/pull/11); 224 tests and merged-main CI passed; manual MetaMask payment acceptance pending |
| Wiki design and verification baseline | Requirements, UML, architecture/ERD, acceptance scenarios, traceability, API reference and test/operations records | Documents describe main `180b0a4`, updated to the whole-JUKE model on 21 December 2026 |

## Next Work in Priority Order

| Priority | Work | Completion evidence needed |
| --- | --- | --- |
| 1 | Run SC-01–SC-10 and the repository payment guide against one fresh, named demo deployment, including a real MetaMask Golden Vote | Scenario results, correct wallet/epoch/round, receipts and observed audio/history outcomes |
| 2 | Exercise failures and recovery: rejected wallet prompt, pending receipt, directory retry, unavailable local RPC and later history backfill | No duplicate charge or history entries; original receipts and refunds remain discoverable |
| 3 | Measure real history volume, external-source behavior and a browser/MetaMask matrix | Recorded latency/provider limits, playback outcomes and actionable remaining issues |
| 4 | Decide production network, token acquisition, hosting/database, admission-key custody, funded keeper and operational owners | Reviewed environment/configuration and deployment/restore runbook; no production defaults inferred from the demo |
| 5 | Complete operational/security/accessibility acceptance and a real 24-hour soak | Deployment, backup restore, monitoring, review findings and agreed measurable targets |
| 6 | Reassess deferred product scope after web acceptance | Explicit priorities and requirements for any mobile work, QR invites, upload storage or new commercial/reward model |

The supplied keeper and public Hardhat accounts are for a loopback test chain. Production operation requires a suitable keeper and separately managed secrets. Automated outage tests do not replace the real-duration service soak.

## Decisions Still Needed

- Advisor name, delivery ownership and operational responsibilities (team: Mete Damar and Bahadır Demirel).
- Production network and legitimate JUKE acquisition/distribution model; the test faucet is not that model.
- Hosting, durable storage, recovery, RPC/provider limits, admission signing and keeper funding.
- Numerical performance/concurrency targets and the accepted accessibility/browser scope.
- Rights/source policy and behavior when public audio becomes unavailable.

No dates or individual assignments are asserted without team agreement. [Test Report](Test-Report) records the current evidence; [Scenarios](User-Scenarios-and-Acceptance) and [Deployment](Deployment-and-Operations) describe the next acceptance work.
