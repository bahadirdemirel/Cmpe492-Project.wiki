# Validation Report

**Recorded 21 December 2026 · Baseline: [`180b0a4`](https://github.com/bahadirdemirel/Cmpe492-Project/commit/180b0a4df36add7c86630008b1a6ee354a3e157b)**

This records the validation of PR #11 (whole-JUKE fees and revenue distribution) and the successful CI run on merged main. Wiki-only editing did not rerun the application suites or restart the demo.

## Automated Evidence

| Check | Result | Scope |
| --- | --- | --- |
| Backend | **94 passed** | Authentication, API/source/index behavior, playlist/member/staff checks, recovery and current-deployment play reservations |
| Frontend | **65 passed** | Transaction/source logic, exact history totals, Golden 1 + 9 classification, platform income, delegated batch deduplication, ledger retry/backfill and payment-only fee-model checks |
| Contracts | **65 passed** | Global/local transfers, treasury income, unchanged supply, selection, refunds, Golden priority/split/cooldown, whole-JUKE room prices, delegation and simulated keeper outages |
| Total | **224 passed** | Test count, not coverage percentage or complete browser acceptance |
| Frontend lint/build | Passed | Production build completes; existing large-bundle advisory remains |
| Migration consistency | Passed | No uncommitted model migration detected |
| GitHub main CI | Passed | Backend, frontend and contracts jobs on the merged baseline |

Evidence: [merged main run](https://github.com/bahadirdemirel/Cmpe492-Project/actions/runs/50885377777), [PR #11](https://github.com/bahadirdemirel/Cmpe492-Project/pull/11). The PR's contract, backend and frontend suites were also rerun locally during review with the same counts.

Previous baseline: `678dfbf` (PR #10) passed 213 tests (91 backend, 59 frontend, 63 contracts) in its [merged main run](https://github.com/bahadirdemirel/Cmpe492-Project/actions/runs/50633639642).

## Important Regression Cases

- Golden Vote charges 10 JUKE, sends 1 JUKE to the uploader and 9 JUKE to the platform treasury, and takes first position without creating normal votes. Failure leaves no partial charge; one-round wallet cooldown is enforced.
- Registration transfers 10 JUKE to the treasury, a listen 1 JUKE to the uploader and room creation 100 JUKE to the treasury; total supply is unchanged by every application payment.
- Local room vote prices must be whole JUKE (0 allowed); fractional prices are rejected by the form and the contract.
- A paid action on a contract with an older fee model is refused before wallet submission, while free listening, balances and admin reads keep working; the check is cached and retries after temporary RPC errors.
- Real delegated batch event sequences produce one personal-history entry per song for both payer and delegate, preserving correct payout/refund attribution.
- Local discovery can fail temporarily while global data remains readable. The reader retries, backfills old events and avoids duplicates.
- Admin room names exclude other chains and previous epochs even with colliding room IDs.
- Member removal/leave/rejoin retains old vote/refund rights and the consumed cumulative round budget.
- Simulated long keeper outages keep the read-only rotation consistent with later finalized history.

Relevant sources: [global contract tests](https://github.com/bahadirdemirel/Cmpe492-Project/blob/180b0a4df36add7c86630008b1a6ee354a3e157b/contracts/test/CommunityJukebox.ts), [local tests](https://github.com/bahadirdemirel/Cmpe492-Project/blob/180b0a4df36add7c86630008b1a6ee354a3e157b/contracts/test/LocalJukebox.ts), [backend admin tests](https://github.com/bahadirdemirel/Cmpe492-Project/blob/180b0a4df36add7c86630008b1a6ee354a3e157b/backend/api/tests.py), [frontend tests](https://github.com/bahadirdemirel/Cmpe492-Project/tree/180b0a4df36add7c86630008b1a6ee354a3e157b/frontend/tests).

## Manual and Operational Status

| Item | Status |
| --- | --- |
| Earlier five-account demo, staff login/guard checks and local/player/history smoke | Checked on prior working demo baselines; not evidence that every new payment or Golden UI path was repeated |
| Whole-JUKE payments and Golden Vote through MetaMask on the newest contract | **Pending manual acceptance** using the repository [payment acceptance guide](https://github.com/bahadirdemirel/Cmpe492-Project/blob/180b0a4df36add7c86630008b1a6ee354a3e157b/docs/PAYMENT-TESTS.md) |
| Full SC-01–SC-10 execution on a fresh baseline deployment | **Pending recorded user acceptance** |
| 24-hour real environment soak | **Pending**; simulated outage tests are separate |
| Production network, keeper, deployment and backup restore | **Not deployed/accepted** |
| Independent security audit, accessibility audit and performance/browser matrix | **Not completed** |

When a manual scenario is run, append its baseline, date, scenario ID, role/wallet, receipt references, observed result and unresolved issues. Do not publish private keys or session tokens. New test counts should replace this baseline only after a named run is verified.

## Documentation Validation

The wiki contains 19 public pages and 25 diagrams: three Use Case SVGs, two Class, eleven Sequence, one architecture, one ERD, two Activity, three State and two deployment views. The 20 December publication checked all 22 Mermaid blocks, the three Use Case renders and every internal link. The 21 December update changed prices, recipients and the MetaMask confirmation steps in existing diagrams, and added the missing member associations to the Use Case overview. The two changed Use Case SVGs were checked by rendering them in a browser; the Mermaid changes are label and participant edits inside existing blocks, and their live rendering should be confirmed on GitHub.
