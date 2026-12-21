# Test Plan

**Baseline:** Requirements 2.1 / main `180b0a4`. Test counts/results are recorded separately in [Test Report](Test-Report). This plan describes intended verification scope, not measured coverage percentages.

## Layers and Evidence

| Layer | Tools | Main checks |
| --- | --- | --- |
| Contracts | Hardhat, Mocha and assertions | Actual transfers, treasury income and unchanged total supply, eligibility/cutoff, Golden priority/cooldown, atomicity, delegation, local permissions/refunds and outage catch-up |
| Backend | Django TestCase, DRF APIClient | Auth, ownership, index scoping, source handlers, playlist order, local invitation/admission, staff boundaries and RPC recovery |
| Frontend logic | Node test runner | Wallet intent/receipt recovery, source handling, votes/history arithmetic, delegated deduplication and bounded admin ledger recovery |
| Integration | Isolated Hardhat + API + keeper + browser | Receipt/index agreement, payer/recipient identity, real schedule and transaction totals |
| Manual acceptance | MetaMask browser and five demo accounts | Approval prompts, wallet/network switching, audio gestures, usability and complete user scenarios |
| Operations | Future selected environment | Deployment, monitoring, backup restore and 24-hour soak; pending |

## Reproduction Commands

After normal dependency setup, run from each component directory:

```powershell
# backend
.\.venv\Scripts\python.exe manage.py makemigrations --check --dry-run
.\.venv\Scripts\python.exe manage.py test

# frontend
npm.cmd run lint
npm.cmd test
npm.cmd run build

# contracts
npm.cmd test
```

Use the configured non-production test settings and test database. Never point mutation scenarios at an unapproved real-value deployment. The repository's [Web checks workflow](https://github.com/bahadirdemirel/Cmpe492-Project/blob/180b0a4df36add7c86630008b1a6ee354a3e157b/.github/workflows/web.yml) runs backend, frontend and contract jobs independently.

## Priority Acceptance Set

Run [SC-01–SC-10](User-Scenarios-and-Acceptance) and the repository's [payment acceptance guide](https://github.com/bahadirdemirel/Cmpe492-Project/blob/180b0a4df36add7c86630008b1a6ee354a3e157b/docs/PAYMENT-TESTS.md), prioritizing registration/listening, global votes/refunds, Golden Vote, room fee/admission, membership revocation and saved-payment recovery. Verify both successful actions and rejected/expired/stale actions. After a timed-out submission, check the existing hash before attempting another payment.

Every money check records payer/recipient, amounts in JUKE, native gas separately, transaction hash, contract/epoch, and local session/round where relevant. If payer and uploader are the same wallet, net balance alone does not demonstrate the gross transfer.

## Additional Operational Gates

- Test current browser/MetaMask network selection and stale local nonce recovery after a chain reset.
- Repeat complete audio/source flows with actual public direct, Suno-associated and Drive recordings.
- Exercise external-source and RPC failures; confirm restored local history is complete without duplicates.
- Measure personal Vote History against realistic event volumes and provider block/log limits before production acceptance.
- Choose and validate a production keeper, durable database/RPC strategy, backups and restoration.
- Run a real 24-hour service soak and define measurable latency/concurrency/accessibility/browser targets.

Release acceptance requires documented results for the critical manual scenarios and explicit treatment of open operational items. Passing unit tests alone is not production sign-off. [Traceability](Requirements-Traceability) links each feature group to its design and current evidence.
