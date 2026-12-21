# Security Boundaries and Known Limitations

**Baseline:** main `180b0a4`. This is a description of implemented controls and open acceptance work, not an independent security audit.

## Implemented Boundaries

- User wallets retain private keys and approve their own actions. The API uses established wallet-signature verification; it does not ask for recovery phrases.
- Authentication challenges expire, are single-use and bind the intended login/link account and message context.
- Private metadata mutations enforce ownership. Local APIs additionally enforce membership and reject staff participation.
- Contract payment, deadline, budget, song eligibility and membership checks remain authoritative when UI controls are bypassed.
- Local admission binds wallet, room, nonce, expiry, chain, contract and epoch. The configured signer must match the contract's signer; admission has no payment authority.
- Before a paid action, the web client confirms that the deployed contract uses the current fee model (`supportsRevenueDistribution` and matching price constants) and refuses to send otherwise. The check is cached per deployment, and a temporary RPC error can be retried. Free listening and reads do not depend on it.
- Persisted transaction intents verify their exact confirmed action before being cleared, preventing recovery from becoming a second payment.
- Current-chain/current-epoch scoping separates reused song/room IDs. Admin names are withheld while local scope cannot be verified, and discovery retries after failure.
- The backend applies request throttles to authentication, source lookup and local creation/join operations. Source handlers restrict supported URLs and bounded Drive responses.

## Public Data and Media

Public blockchain data and external song URLs remain readable independently of the app. Invite controls protect the application room directory and voting admission; they do not encrypt songs or make on-chain room data secret. A paid listen is an application playback/payout rule, not DRM. The project does not establish copyright/licence rights to a submitted recording; rights checks and a publishing policy remain operational scope to define. External-source availability is not guaranteed by the application.

The legacy `payForPlay` path and `Play` records belong to an earlier prototype. Current web individual listening uses `CommunityJukebox.listen`; since PR #11, `payForPlay` pays the registered uploader in the same way, and the backend reserves a play only for a song registered on the current deployment. New documents and tests distinguish these paths rather than treating legacy records as a web financial ledger.

## Development versus Production

The bundled JUKE faucet is a test-token mechanism. Demo wallets are public Hardhat accounts. Known demo login credentials are provisioned only for an explicit local debug/demo configuration; normal deployments do not receive a default admin account. A staff viewer is not automatically a Django superuser.

The supplied keeper mines local development blocks and uses an unlocked Hardhat signer. It rejects non-loopback/non-Hardhat operation. A production keeper, funded signing identity, secure admission-key storage, durable infrastructure, HTTPS, backup/restore policy and operational monitoring still need deployment decisions and validation.

## Open Acceptance Items

| Item | Current boundary |
| --- | --- |
| Whole-JUKE payments and Golden Vote through MetaMask | Contract/unit checks pass; manual purchases on the newest deployment, following the repository's payment acceptance guide, remain pending. |
| 24-hour service operation | Simulated outage/continuity tests pass; no real 24-hour production soak is claimed. |
| Large history queries | Admin ledger and wallet activity have bounded windows; personal Vote History still reads matching history from deployment on refresh. Provider limits and large histories need performance validation. |
| Audio continuity | External URLs may expire, reject ranges or disappear; the interface reports failures but cannot restore third-party media. |
| Mainnet/public network | Not selected or accepted. Current signing/deployment/demo settings are not production configuration. |
| Accessibility/browser matrix | Labels and text feedback exist; formal conformance and a complete browser/device matrix are not audited. |
| Mobile | Current web behavior has not been ported or accepted on mobile. |

Further work is tracked in [Roadmap](Milestones-Roadmap) and [Test Plan](Test-Plan). No numerical SLA or security guarantee is inferred from passing unit tests.
