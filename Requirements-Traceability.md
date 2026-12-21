# Requirements Traceability

**Baseline:** Requirements 2.1 / main `180b0a4`. Each row maps a requirement group to a user goal, design flow and available verification. `.*` covers that section's numbered statements. A test-file reference identifies relevant evidence, not a claim that every statement has a dedicated unit assertion. Manual/operational gaps remain explicit in [Test Report](Test-Report).

| Requirements | Use cases | Design | Acceptance | Relevant evidence |
| --- | --- | --- | --- | --- |
| 1.1.1.\* | UC-01, UC-12 | Roles matrix, S01/S11 | SC-01, SC-10 | Backend user/admin/local permission tests; manual redirects |
| 1.1.2.\* | UC-01 | S01; backend classes | SC-01 | Backend users tests; wallet challenge expiry/use tests |
| 1.1.3.\* | UC-01–UC-10 | A02; S01/S08 | SC-01, SC-02, SC-07 | `wallet-network.test.js`, `wallet-actions.test.js`, local creation/recovery tests |
| 1.1.4.\* | UC-02 | S02 | SC-02 | Contract registration tests; backend source handlers; `sources.test.js` |
| 1.1.5.\* | UC-03 | S03 | SC-02 | Contract direct-listen tests; transaction-history tests; manual audio acceptance |
| 1.1.6.1–1.1.6.8 | UC-04 | ERD; S11 | SC-06 | Backend `music/test_platform.py`; manual shared playlist/order |
| 1.1.6.9–1.1.6.11 | UC-05 | S04, A02 | SC-04 | Contract atomic-batch tests; `vote-draft.test.js`, `wallet-actions.test.js` |
| 1.1.7.\* | UC-05 | S04/S06; A01 | SC-03 | Global contract selection, eligibility, cutoff and refund tests |
| 1.1.8.\* | UC-06 | S05 | SC-04 | Global mandate/cap/refund tests; personal-history delegation tests |
| 1.1.9.\* | UC-08, UC-13 | S06; Architecture; ST03 | SC-03, SC-10 | `BroadcastContinuity.ts`; shared-player browser acceptance remains a manual scenario |
| 1.1.10.\* | UC-11 | S11; ERD | SC-04, SC-06, SC-10 | `vote-history.test.js`, `transaction-history.test.js`; manual paging/filter/player checks |
| 1.1.11.\* | UC-07 | S07; global contract classes | SC-05 | Four Golden contract cases; ledger/transaction/history cases; MetaMask acceptance pending |
| 1.1.12.1–1.1.12.4 | UC-09 | S08; ST01 | SC-07, SC-08 | `LocalJukebox.ts` fee/rule tests; backend creation activation tests |
| 1.1.12.5–1.1.12.9 | UC-08, UC-10 | S09; ST02 | SC-07 | Backend invite/admission tests; local contract admission and isolation tests |
| 1.1.12.10–1.1.12.12 | UC-09, UC-13 | S10; ST01 | SC-08 | Local pause/reconfigure/close/refund tests |
| 1.1.12.13–1.1.12.16 | UC-09, UC-10 | ST01/ST02; S10 | SC-08, SC-09 | Backend and contract remove/allow/leave/cap/refund cases |
| 1.1.13.\* | UC-12 | S11; architecture boundaries | SC-10 | `backend/api/tests.py`, `ledger-reader.test.js`; manual demo switch |
| 1.2.1.\* | UC-02–UC-13 | Architecture money paths, ERD | SC-02–SC-10 | Contract balance, treasury-transfer and unchanged-supply assertions; backend index and play-reservation scope tests |
| 1.2.2.\* | UC-02–UC-10 | A02; S02/S04/S08 | SC-01, SC-02, SC-04, SC-06, SC-07 | Contract rollback; saved-action/receipt tests; playlist reorder tests |
| 1.2.3.\* | UC-07, UC-08, UC-13 | A01; S06/S07; ST03 | SC-03, SC-05, SC-10 | Global round/Golden/continuity tests |
| 1.2.4.\* | UC-05–UC-10, UC-13 | S05/S06/S09/S10 | SC-03–SC-09 | Global/local settlement, mandate and admission cases |
| 1.2.5.\* | UC-02, UC-11, UC-12 | S02/S11; data boundaries | SC-02, SC-04, SC-10 | Source, ledger and history tests; manual external-media availability |
| 2.1.\* | All interactive flows | A02; bounded contract/ledger reads | SC-01–SC-10 | Limits/retry tests exist; numerical SLA and large-history measurements pending |
| 2.2.\* | UC-01, UC-06, UC-09, UC-12 | Roles/security; S01/S09 | SC-01, SC-07, SC-09, SC-10 | Auth/ownership/admission/source tests; production controls/audit pending |
| 2.3.\* | Member/staff UI | Shared shell/player | Manual usability checks | Labels/text feedback in UI; formal accessibility audit pending |
| 2.5.\* | Wallet and playback flows | D01; S01/S03 | SC-01, SC-02, SC-10 | Wallet-network/source tests; browser matrix pending |
| 2.6.\* | Maintenance | CI and deployment reference | Reproducible setup | Main CI run and repository guides; docs baseline/link validation |
| 2.7.\* | UC-08, UC-13 | S06; D01/D02 | SC-10 and operations gates | Simulated continuity tests pass; production keeper/24-hour soak pending |

## Evidence Locations

- [Backend tests](https://github.com/bahadirdemirel/Cmpe492-Project/tree/180b0a4df36add7c86630008b1a6ee354a3e157b/backend)
- [Contract tests](https://github.com/bahadirdemirel/Cmpe492-Project/tree/180b0a4df36add7c86630008b1a6ee354a3e157b/contracts/test)
- [Frontend tests](https://github.com/bahadirdemirel/Cmpe492-Project/tree/180b0a4df36add7c86630008b1a6ee354a3e157b/frontend/tests)
- [Test Plan](Test-Plan), [Validation Report](Test-Report), [Acceptance Scenarios](User-Scenarios-and-Acceptance)

The retired fixed-duration slot/chart requirements are documented in Requirements section 5; they are not silently treated as current acceptance targets. Keep IDs and this mapping synchronized whenever a product decision changes a rule.
