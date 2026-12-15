# RadioJuke — Requirements

**Version:** 1.0 · **Updated:** 16 December 2026

This specification defines the agreed web scope of RadioJuke, a blockchain-governed social jukebox for discovering, registering, listening to and voting for publicly accessible songs, including AI-generated music. It incorporates the project description and subsequent product decisions. Verified implementation checks are documented separately in the [validation report](https://github.com/bahadirdemirel/Cmpe492-Project/blob/feature/features/qa/web/TEST-REPORT.md).

The structure follows the CMPE354 requirements format: numbered user requirements, system requirements and non-functional requirements. Each numbered statement describes one independently reviewable behavior. A requirement being specified does not imply that production operation has already been verified.

## Terminology

| Term | Meaning |
| --- | --- |
| User | An authenticated participant with the same basic capabilities as every other user. |
| Uploader | The wallet address that registers a song and receives that registration's listening and selected-vote income. |
| JUKE | The ERC-20 platform token used for registration, paid listening and voting. |
| Gas | The network execution fee paid in the configured blockchain's native currency, separately from JUKE. |
| Voting round | The interval in which users purchase votes for the following broadcast period. |
| Broadcast slot | A fixed-duration period containing selected whole songs and, when needed, library filler. |
| Deployment epoch | The contract's starting timestamp, used to identify the deployment and calculate its schedule. |
| Delegation | A revocable authorization for another wallet to purchase votes using the owner's capped JUKE budget. |
| Unsettled vote funds | JUKE held by the contract until selected-track payments or excluded-track refunds are processed. |

## 1. Functional Requirements

### 1.1 User Requirements

#### 1.1.1 User Model

- **1.1.1.1** The system shall give all authenticated users the same basic capabilities to register songs, listen, manage playlists and participate in voting.
- **1.1.1.2** The system shall allow a user to vote for songs registered by their own wallet under the same rules and prices as other songs.
- **1.1.1.3** The system shall allow visitors to view a shared public playlist before signing in.

#### 1.1.2 Registration and Authentication

- **1.1.2.1** Users shall be able to create an account with a unique username and password.
- **1.1.2.2** Users shall be able to log in with their username and password.
- **1.1.2.3** Users shall be able to authenticate by signing a wallet ownership challenge.
- **1.1.2.4** Users shall be able to link a wallet they control to their authenticated account.
- **1.1.2.5** A linked wallet login shall restore its existing user account.
- **1.1.2.6** Users shall be able to log out of their application session.

#### 1.1.3 Wallet and Payment Interaction

- **1.1.3.1** Users shall be able to connect a compatible wallet and view its on-chain JUKE balance.
- **1.1.3.2** The interface shall display the JUKE cost of a paid action before requesting wallet confirmation.
- **1.1.3.3** Paid actions shall use the connected wallet linked to the signed-in account.
- **1.1.3.4** The interface shall require the configured network and contract deployment before enabling paid actions.
- **1.1.3.5** The interface shall explain when missing wallet access, an unreadable balance or insufficient JUKE prevents an action.
- **1.1.3.6** Users shall be able to view a submitted transaction's progress and confirmed result.

#### 1.1.4 Song Registration

- **1.1.4.1** Users shall be able to register a song using a public HTTPS audio URL, a title and an optional artist name.
- **1.1.4.2** The submission interface shall determine a finite audio duration before enabling registration.
- **1.1.4.3** A successful registration shall associate the song with the registering wallet.
- **1.1.4.4** Newly registered songs shall become available in the music library and the uploader's profile.
- **1.1.4.5** Users shall be able to submit a Suno song or share link together with a playable audio URL for the same recording.
- **1.1.4.6** Users shall be able to submit a public Google Drive audio-file share link within the supported file-size limit.
- **1.1.4.7** The interface shall report unsupported or inaccessible sources before enabling registration.

#### 1.1.5 Individual Listening

- **1.1.5.1** Users shall be able to select an available song for individual paid playback.
- **1.1.5.2** The system shall transfer the individual listening fee directly from the listener's wallet to the registered uploader's wallet.
- **1.1.5.3** Individual playback shall start after the corresponding listening payment is confirmed.
- **1.1.5.4** Individual playback shall affect only the requesting listener's player, while the global broadcast timeline continues.
- **1.1.5.5** The interface shall display audio-loading failures when an external recording cannot be played.

#### 1.1.6 Favorites and Playlists

- **1.1.6.1** Users shall be able to add songs to and remove songs from their personal favorites.
- **1.1.6.2** Users shall be able to create, rename and delete their own playlists.
- **1.1.6.3** Users shall be able to add songs to and remove songs from their own playlists.
- **1.1.6.4** Playlist owners shall be able to choose whether a playlist is private or publicly shared.
- **1.1.6.5** Each shared playlist shall have an identifier that can be used to access its public page.
- **1.1.6.6** After signing in from a shared playlist, users shall be able to return to that playlist.
- **1.1.6.7** Authenticated users shall be able to listen or vote from library, favorite and shared-playlist views under the same payment rules.

#### 1.1.7 Paid Voting

- **1.1.7.1** Users shall be able to buy votes for eligible songs while the next broadcast period's voting round is open.
- **1.1.7.2** A user shall be able to buy multiple votes for the same song within one round.
- **1.1.7.3** A user shall be able to vote for more than one song within one round.
- **1.1.7.4** The interface shall display the chosen vote quantity and its total JUKE cost.
- **1.1.7.5** Votes cast from different application views shall contribute to the same global voting round.
- **1.1.7.6** Users shall be able to vote again for a song in the period immediately after it was selected.
- **1.1.7.7** The interface shall display the active round, its remaining time and the user's recorded votes.

#### 1.1.8 Voting Delegation

- **1.1.8.1** A wallet owner shall be able to authorize another wallet to purchase votes on their behalf.
- **1.1.8.2** The owner shall be able to set the delegation's vote limit per round and its expiry round.
- **1.1.8.3** Delegated voting shall charge JUKE to the owner and native gas to the delegate.
- **1.1.8.4** The owner shall be able to revoke or replace their voting delegation.
- **1.1.8.5** The interface shall display the paying owner and remaining authorization when delegated voting is active.
- **1.1.8.6** The delegate shall be able to return to voting with their own wallet balance.

#### 1.1.9 Global Jukebox

- **1.1.9.1** Users shall be able to join the global broadcast without paying an individual listening fee.
- **1.1.9.2** The interface shall display the globally scheduled song and its playback position.
- **1.1.9.3** Joining or rejoining the broadcast shall position the listener at the current global playback time.
- **1.1.9.4** One listener stopping playback shall not stop other listeners or change the global timeline.
- **1.1.9.5** Users shall be able to vote for the following slot while the current slot is playing.
- **1.1.9.6** A song shall be eligible to play in consecutive slots when it is selected independently for each slot.

#### 1.1.10 Profiles and Historical Results

- **1.1.10.1** A user's profile shall display songs registered by their linked wallet and playlists owned by their account.
- **1.1.10.2** Users shall be able to inspect completed rounds, including vote totals, selected songs and settlement status.
- **1.1.10.3** Users shall be able to view whether their votes funded a selected song or received a refund.
- **1.1.10.4** The system shall provide song and uploader charts for a selected completed round.
- **1.1.10.5** Charts shall show delegated votes as a subset of total votes rather than counting them twice.

### 1.2 System Requirements

#### 1.2.1 Token and Data Responsibilities

- **1.2.1.1** The system shall use the ERC-20 JUKE token for platform payments.
- **1.2.1.2** Registration, listening and voting payments shall be executed from user wallets through smart-contract transactions.
- **1.2.1.3** The smart contract shall be the source of truth for song registration, JUKE balances, paid votes, delegations, creator payments and refunds.
- **1.2.1.4** The contract shall hold vote funds only until the corresponding round's payments and refunds are settled.
- **1.2.1.5** The application backend shall maintain account, favorite, playlist and song-index data without maintaining a separate spending balance.
- **1.2.1.6** A successful song registration shall burn the configured registration fee once.

#### 1.2.2 Validation and Transaction Integrity

- **1.2.2.1** The contract shall reject paid operations when the paying wallet has insufficient JUKE.
- **1.2.2.2** A vote shall be accepted only when its transaction executes within the targeted active voting round.
- **1.2.2.3** The contract shall reject a song from voting when its full registered duration exceeds the slot's duration.
- **1.2.2.4** The contract shall prevent the same listening identifier from charging the same wallet twice.
- **1.2.2.5** Checking a saved transaction shall verify its result without submitting another payment.
- **1.2.2.6** A recovered transaction shall match the expected account, contract, action and action parameters before being accepted as successful.

#### 1.2.3 Selection and Scheduling

- **1.2.3.1** The system shall use fixed broadcast boundaries derived from the deployment epoch and configured interval.
- **1.2.3.2** The system shall rank voted candidates by descending total paid votes for broadcast selection.
- **1.2.3.3** Equal vote totals shall preserve the order in which candidates first received a paid vote in that round.
- **1.2.3.4** The system shall select a ranked song only when its whole duration fits the remaining slot budget.
- **1.2.3.5** Selection shall continue to lower-ranked candidates after skipping a song that does not fit.
- **1.2.3.6** Songs with no paid votes shall not enter the voted selection for that round.
- **1.2.3.7** The system shall fill unused broadcast time with library rotation, clipping only filler when a fixed slot boundary is reached.

#### 1.2.4 Settlement and Delegation Enforcement

- **1.2.4.1** The contract shall pay each selected song's vote proceeds to its registered uploader.
- **1.2.4.2** The contract shall return all JUKE spent on excluded songs to the wallets that paid for those votes.
- **1.2.4.3** A delegated-vote refund shall return to the paying owner rather than the delegate.
- **1.2.4.4** Settlement shall support bounded, resumable batches without paying or refunding the same amount twice.
- **1.2.4.5** Round finalization and payout processing shall be callable without a privileged application administrator.
- **1.2.4.6** Delegation limits and expiry shall be enforced on-chain, and changing a mandate shall not reset already consumed allowance within the same round.
- **1.2.4.7** A voting delegation shall authorize vote purchases without granting a general ERC-20 transfer allowance.

#### 1.2.5 Media Sources and Charts

- **1.2.5.1** Registered audio shall remain at its external source rather than being saved as an uploaded audio file on the backend.
- **1.2.5.2** A Suno registration shall preserve its canonical source URL separately from its playable audio URL.
- **1.2.5.3** Public Drive audio shall be relayed without persisting an audio file, including byte-range support for playback positioning.
- **1.2.5.4** The Drive relay shall accept only supported Google file identifiers and shall not forward authentication credentials or follow redirects to arbitrary hosts.
- **1.2.5.5** Song charts shall rank total paid votes first, paid-listen engagement second, registration recency third and song identifier as a deterministic final tie-breaker.
- **1.2.5.6** Uploader charts shall aggregate those metrics across the uploader's chart-eligible songs without duplicating delegated votes.

## 2. Non-Functional Requirements

### 2.1 Performance and Responsiveness

- **2.1.1** The interface shall display progress while waiting for wallet approval, transaction confirmation or external metadata.
- **2.1.2** Blockchain settlement and statistics reads shall use bounded operations so that individual calls do not require processing an unlimited number of candidates or voters.

No numerical response-time, concurrent-user or throughput target has been agreed. These targets remain to be defined and measured before production acceptance.

### 2.2 Security and Privacy

- **2.2.1** Production authentication and transaction signing shall not require users to disclose private keys or recovery phrases to the application server.
- **2.2.2** Wallet authentication challenges shall be short-lived, single-use and bound to the intended wallet and login/link action.
- **2.2.3** Private playlists and playlist mutations shall enforce ownership on the backend independently of visible client controls.
- **2.2.4** Production application and API communications shall use HTTPS; local development may use loopback HTTP.
- **2.2.5** The system shall validate user-provided URLs and external responses before using them for supported source-resolution or relay operations.

Public song URLs and on-chain registration data are visible outside the paid-listening interface. Private media hosting and DRM are outside the agreed scope.

### 2.3 Accessibility

- **2.3.1** Core web controls shall have meaningful text or programmatic labels for navigation, wallet actions, registration and playback.
- **2.3.2** Validation, pending and failure states shall provide textual feedback that explains the available next action.

A formal accessibility-conformance level has not yet been selected or audited.

### 2.4 Internationalization

No multilingual UI or localization target has been approved. Additional languages remain an open scope decision rather than an implemented requirement.

### 2.5 Interoperability

- **2.5.1** The web application shall support an injected EVM-compatible wallet; MetaMask is the current integration and demo target.
- **2.5.2** The configured RPC, chain identifier and contract deployment shall be consistent across the web client, API and keeper.
- **2.5.3** Library browsing, playlists and free global playback shall remain available in the web flow when wallet-dependent payment actions are unavailable.

Mobile integration and a complete browser/device support matrix are deferred.

### 2.6 Maintainability

- **2.6.1** The repository shall provide automated checks for backend behavior, smart-contract rules and frontend transaction/source handling.
- **2.6.2** Setup, migrations, contract deployment and manual acceptance scenarios shall be documented.
- **2.6.3** Generated demo credentials, private-key export files, databases and runtime logs shall remain outside version control.

### 2.7 Availability and Recovery

- **2.7.1** The global jukebox shall be designed for continuous 24-hour operation while its required services and playable external sources are available.
- **2.7.2** Deployment shall provide an external keeper or equivalent caller for deadline-based finalization and settlement.
- **2.7.3** A listener rejoining after interruption shall recover the current global playback position from the active schedule.

Production hosting, keeper operation, security review and a 24-hour soak test remain acceptance work. The local Hardhat demo chain is held in memory and is not a durable chain backup.

## 3. Agreed Parameters and Current Limits

These values describe the present deployment and implementation constraints; changing a contract constant or immutable interval requires an appropriate new deployment.

| Parameter | Current value or constraint |
| --- | --- |
| Platform token | ERC-20 JUKE, 18 decimals; payments are not native Bitcoin transactions. |
| Song registration | 0.01 JUKE, burned once per successful registration. |
| Individual listening | 0.001 JUKE, paid to the registered uploader. |
| Paid vote | 0.001 JUKE per vote. |
| Vote quantity | 1–1000 per transaction; repeated purchases are allowed. |
| Default period | 600 seconds / 10 minutes. |
| Future one-hour period | Supported by deploying with a 3600-second interval. |
| Interval bounds | 30–86,400 seconds per deployment. |
| Candidate limit | 24 voted candidates per round. |
| Paying-wallet limit | 64 distinct paying wallets per song per round. |
| Delegation | One active delegate per owner; 1–1000 votes per round; expiry covers at most 144 rounds. |
| Registered duration | 0.5–3600 seconds; voting additionally requires fitting the slot. |
| Title / artist | At most 200 UTF-8 bytes each; a nonempty title is required. |
| Audio URL | HTTPS, at most 2048 bytes as enforced by the contract. |
| Public Drive file | Smaller than 20 × 1024 × 1024 bytes. |
| Gas and refunds | Native gas is separate from JUKE and is not included in vote refunds. |
| Development faucet | 1000 JUKE per wallet per 24 hours; not a production token-acquisition design. |

## 4. Deferred, Excluded and Open Scope

| Topic | Decision |
| --- | --- |
| Android/mobile client | Deferred while the web application is prioritized. |
| Direct MP3-file upload | Deferred; current submissions use supported external links. |
| Local jukebox rooms and server rental | Planned for a later phase, deferred from the current web delivery. See Section 5. |
| QR-code access/sharing | Candidate functionality, not approved web scope. |
| Commercial account type | Excluded; all users share the common user model. |
| Separate paid promotion system | Excluded; uploaders may promote visibility through ordinary paid self-voting. |
| Platform deposit or server spending ledger | Excluded; payments originate from wallets and unsettled votes are held on-chain. |
| Recent-selection replay restriction | Removed by product decision; consecutive periods may select the same song. |
| Additional reward pool | No extra reward formula is agreed; current income consists of individual-listen payments and selected-song vote proceeds. |
| Production network and hosting | Final environment and operational acceptance remain open. |
| Performance SLA / language targets | Not specified; no numerical SLA or additional language support is claimed. |

## 5. Planned Extension: Local Jukebox

**Planning decision recorded on 16 December 2026:** local jukebox functionality will be added in a later phase. The following items form the retained backlog for that work; they are not claims of current implementation.

| ID | Planned capability |
| --- | --- |
| LJ-01 | Obtain or rent access to a jukebox server using the existing common user model. |
| LJ-02 | Create and terminate a local jukebox session with its own identifier. |
| LJ-03 | Join a local jukebox session using its identifier. |
| LJ-04 | Cast votes within the joined local session, independently of global voting. |
| LJ-05 | Maintain and play a local queue independently of the Global Jukebox timeline. |

Rental pricing, session permissions, local voting/payment rules and playback configuration will be defined when this phase starts. The existing decision to use one common user model continues to apply; a separate commercial account type is not introduced by this plan.

## References

- [Official project description — Blockchain Governed Social Jukebox](https://github.com/bouncmpe/capstone/issues/38)
- [CMPE354 requirements structure](https://github.com/bounswe/bounswe2026group8/wiki/Requirements)
- [Web acceptance guide](https://github.com/bahadirdemirel/Cmpe492-Project/blob/feature/features/docs/WEB-TESTING.md)
- [Suno import guide](https://github.com/bahadirdemirel/Cmpe492-Project/blob/feature/features/docs/SUNO-IMPORT.md)
- [Drive audio guide](https://github.com/bahadirdemirel/Cmpe492-Project/blob/feature/features/docs/DRIVE-AUDIO.md)
- [Demo guide](https://github.com/bahadirdemirel/Cmpe492-Project/blob/feature/features/docs/DEMO-GUIDE.md)
- [Validation report](https://github.com/bahadirdemirel/Cmpe492-Project/blob/feature/features/qa/web/TEST-REPORT.md)

The latest agreed product decisions in the project conversations take precedence over earlier draft suggestions. Candidate features and unverified production targets are not promoted to completed requirements.
