# Validation Report

**Recorded 20 December 2026 · Baseline: [`678dfbf`](https://github.com/bahadirdemirel/Cmpe492-Project/commit/678dfbf032c5c774652c93ee4ee2b45ff93a5225)**

This records the implementation validation completed during PR #10 review and the successful CI run on merged main. Wiki-only editing did not rerun the application suites or restart the demo.

## Automated Evidence

| Check | Result | Scope |
| --- | --- | --- |
| Backend | **91 passed** | Authentication, API/source/index behavior, playlist/member/staff checks and recovery |
| Frontend | **59 passed** | Transaction/source logic, exact history totals, Golden event classification, delegated batch deduplication and ledger retry/backfill |
| Contracts | **63 passed** | Global/local transfers, selection, refunds, Golden priority/burn/cooldown, delegation and simulated keeper outages |
| Total | **213 passed** | Test count, not coverage percentage or complete browser acceptance |
| Frontend lint/build | Passed | Production build completes; existing large-bundle advisory remains |
| Migration consistency | Passed | No uncommitted model migration detected |
| GitHub main CI | Passed | Backend, frontend and contracts jobs on the merged baseline |

Evidence: [merged main run](https://github.com/bahadirdemirel/Cmpe492-Project/actions/runs/50633639642), [PR #10 checks](https://github.com/bahadirdemirel/Cmpe492-Project/actions/runs/50633513908), [PR #10](https://github.com/bahadirdemirel/Cmpe492-Project/pull/10).

## Important Regression Cases

- Golden Vote charges 10 JUKE, pays 0.001 JUKE, burns 9.999 JUKE and takes first position without creating normal votes. Failure leaves no partial charge; one-round wallet cooldown is enforced.
- Real delegated batch event sequences produce one personal-history entry per song for both payer and delegate, preserving correct payout/refund attribution.
- Local discovery can fail temporarily while global data remains readable. The reader retries, backfills old events and avoids duplicates.
- Admin room names exclude other chains and previous epochs even with colliding room IDs.
- Member removal/leave/rejoin retains old vote/refund rights and the consumed cumulative round budget.
- Simulated long keeper outages keep the read-only rotation consistent with later finalized history.

Relevant sources: [global contract tests](https://github.com/bahadirdemirel/Cmpe492-Project/blob/678dfbf032c5c774652c93ee4ee2b45ff93a5225/contracts/test/CommunityJukebox.ts), [local tests](https://github.com/bahadirdemirel/Cmpe492-Project/blob/678dfbf032c5c774652c93ee4ee2b45ff93a5225/contracts/test/LocalJukebox.ts), [backend admin tests](https://github.com/bahadirdemirel/Cmpe492-Project/blob/678dfbf032c5c774652c93ee4ee2b45ff93a5225/backend/api/tests.py), [frontend tests](https://github.com/bahadirdemirel/Cmpe492-Project/tree/678dfbf032c5c774652c93ee4ee2b45ff93a5225/frontend/tests).

## Manual and Operational Status

| Item | Status |
| --- | --- |
| Earlier five-account demo, staff login/guard checks and local/player/history smoke | Checked on prior working demo baselines; not evidence that every new Golden UI path was repeated |
| Golden Vote purchase through MetaMask on newest contract | **Pending manual acceptance** |
| Full SC-01–SC-10 execution on a fresh baseline deployment | **Pending recorded user acceptance** |
| 24-hour real environment soak | **Pending**; simulated outage tests are separate |
| Production network, keeper, deployment and backup restore | **Not deployed/accepted** |
| Independent security audit, accessibility audit and performance/browser matrix | **Not completed** |

When a manual scenario is run, append its baseline, date, scenario ID, role/wallet, receipt references, observed result and unresolved issues. Do not publish private keys or session tokens. New test counts should replace this baseline only after a named run is verified.

## Documentation Validation

The wiki update contains 19 public pages and 25 diagrams: three Use Case SVGs, two Class, eleven Sequence, one architecture, one ERD, two Activity, three State and two deployment views. All 22 Mermaid blocks passed syntax parsing, and all three Use Case sources rendered to SVG. Internal page/asset targets, pinned repository paths, numbered requirement references and named test-file references passed consistency checks. After publication, all 22 Mermaid render frames appeared without parse errors on their GitHub pages, and all three Use Case images loaded successfully. This checks document structure, rendering and references; application test results above remain evidence from the recorded code baseline.
