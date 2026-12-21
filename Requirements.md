# RadioJuke — Requirements

**Version 2.1 · 21 December 2026 · Code baseline: [`180b0a4`](https://github.com/bahadirdemirel/Cmpe492-Project/commit/180b0a4df36add7c86630008b1a6ee354a3e157b)**

This specification describes the agreed web product after PRs #5–#11. It follows the CMPE354 structure of numbered user, system and non-functional requirements. Implementation and test evidence are separate: [Traceability](Requirements-Traceability), [Test Plan](Test-Plan), [Test Report](Test-Report). A documented requirement is not a claim of production acceptance.

**Current scope:** public audio-link registration, paid individual listening, free synchronized global/local broadcasts, normal/batch/delegated voting, Golden Vote, personal playlists/favorites, invite-based local rooms, wallet history and a staff monitoring panel. Payments use ERC-20 **JUKE** in whole-token amounts, with native gas paid separately. Fees go to the registered uploader or the platform treasury; no application payment burns JUKE. There is no user deposit account or server spending balance. See [Glossary](Glossary) and [Roles](Roles-and-Permissions).

## 1. Functional Requirements

### 1.1 User Requirements

#### 1.1.1 Actors and Access

- **1.1.1.1** Regular authenticated users shall share the same basic listener capabilities; uploader, room owner and room member are contextual roles.
- **1.1.1.2** Users shall be able to vote for their own registered songs under the same eligibility and pricing rules as other songs.
- **1.1.1.3** Visitors shall be able to view a publicly shared playlist before authentication.
- **1.1.1.4** Staff accounts shall use the monitoring panel instead of the member interface.
- **1.1.1.5** Staff accounts shall not link wallets or participate in local rooms through the application API.

#### 1.1.2 Registration and Authentication

- **1.1.2.1** Users shall be able to register a unique username and password.
- **1.1.2.2** Users shall be able to log in using those credentials.
- **1.1.2.3** Users shall be able to authenticate through a wallet ownership challenge.
- **1.1.2.4** An authenticated member shall be able to link a wallet they control.
- **1.1.2.5** A linked-wallet login shall restore the corresponding application account.
- **1.1.2.6** Users shall be able to log out of the application session.

#### 1.1.3 Wallet and Transaction Interaction

- **1.1.3.1** Members shall be able to connect MetaMask and inspect their on-chain JUKE balance.
- **1.1.3.2** The interface shall display a paid action's JUKE cost before requesting wallet confirmation. The wallet prompt shows the contract call and native gas, not the JUKE amount, so the application is the place where the price is shown.
- **1.1.3.3** Wallet actions shall require the connected wallet to match the account's linked wallet.
- **1.1.3.4** Paid actions shall require the configured chain and deployment epoch, not merely a matching contract address.
- **1.1.3.5** Unavailable wallet access, unreadable balances and insufficient funds shall have actionable feedback.
- **1.1.3.6** Members shall be able to check a submitted transaction without paying again.
- **1.1.3.7** A confirmed room creation shall be recoverable after an interrupted directory update without a second creation fee.
- **1.1.3.8** A paid action shall be refused before wallet submission when the deployed contract does not use the current fee model; free listening, balance reads and monitoring shall remain available.

#### 1.1.4 Song Registration

- **1.1.4.1** Members shall be able to register a playable public audio URL, title and optional artist name.
- **1.1.4.2** The web form shall determine a finite duration before enabling registration.
- **1.1.4.3** Registration shall associate the song and its income recipient with the registering wallet.
- **1.1.4.4** Registered songs shall appear in the library and the linked uploader's music view.
- **1.1.4.5** A Suno song/share link shall be accepted together with a separately playable audio URL for the recording.
- **1.1.4.6** Public Google Drive audio-file links shall be supported through the bounded audio relay.
- **1.1.4.7** Inaccessible or unsupported sources shall be reported before requesting registration payment.

#### 1.1.5 Individual Listening

- **1.1.5.1** Members shall be able to buy one individual playback of an available song.
- **1.1.5.2** The listening fee shall transfer directly from listener to the registered uploader.
- **1.1.5.3** Individual playback shall start after the corresponding payment is confirmed.
- **1.1.5.4** Individual playback shall not change the global or local broadcast timeline.
- **1.1.5.5** External audio-loading failures shall be visible to the listener.

#### 1.1.6 Favorites and Personal Playlists

- **1.1.6.1** Members shall be able to add and remove favorites.
- **1.1.6.2** Members shall be able to create, rename and delete their own playlists.
- **1.1.6.3** Playlist owners shall be able to add and remove songs.
- **1.1.6.4** Playlist owners shall choose private or public sharing.
- **1.1.6.5** A shared playlist shall have a persistent public-page identifier.
- **1.1.6.6** Signing in from a shared playlist shall allow returning to that playlist.
- **1.1.6.7** Library, favorite and shared-playlist actions shall use the same global voting/payment rules.
- **1.1.6.8** Owners shall be able to reorder playlists and retain that order after reloading.
- **1.1.6.9** Members shall be able to prepare and persist a favorite-song vote draft with explicit quantities, payer, target round and total price.
- **1.1.6.10** Submitting a draft shall purchase all its votes atomically, or purchase none.
- **1.1.6.11** A stale draft shall require review for the new round rather than silently changing its payment target.

#### 1.1.7 Normal Global Voting

- **1.1.7.1** Members shall be able to buy votes for eligible songs while the target global round is open.
- **1.1.7.2** Repeated vote purchases for one song shall be allowed within that round.
- **1.1.7.3** Members shall be able to vote for several songs within a round.
- **1.1.7.4** The interface shall show vote quantity and total JUKE price.
- **1.1.7.5** All member views shall contribute to the same on-chain global round.
- **1.1.7.6** Songs selected for the immediately preceding global round shall be ineligible for the target round, including Golden Vote.
- **1.1.7.7** The interface shall identify the displayed playing round, next round and voting deadline.

#### 1.1.8 Delegation

- **1.1.8.1** A wallet owner shall be able to authorize a different wallet to purchase normal global votes.
- **1.1.8.2** The owner shall choose a cumulative per-round vote limit and expiry round.
- **1.1.8.3** Delegated purchases shall charge the owner's JUKE; the delegate shall pay transaction gas.
- **1.1.8.4** The owner shall be able to revoke or replace the mandate.
- **1.1.8.5** The interface shall identify the represented payer and remaining authorization.
- **1.1.8.6** A delegate shall be able to return to their own wallet's voting mode.
- **1.1.8.7** Delegated batch purchases shall remain subject to one cumulative mandate budget.

#### 1.1.9 Global Broadcast

- **1.1.9.1** Joining the global broadcast shall not charge an individual listening fee.
- **1.1.9.2** The player shall display the scheduled song and playback position.
- **1.1.9.3** Joining or rejoining shall synchronize with the current broadcast position.
- **1.1.9.4** Pausing one browser shall not stop the broadcast or other listeners.
- **1.1.9.5** Votes cast while a round plays shall choose a following round.
- **1.1.9.6** Each global round shall contain exactly three whole songs; its length shall be their summed durations.
- **1.1.9.7** Moving between dashboard, local directory and transaction sections shall preserve the shared player; a running room opened by the member shall supply the local station.
- **1.1.9.8** Read-only playback shall remain continuous during a delayed keeper, using the same fallback rotation that subsequent catch-up records.

#### 1.1.10 Profile and Personal History

- **1.1.10.1** A profile shall show the linked wallet's registered songs and the account's playlists.
- **1.1.10.2** Vote History shall show the user's own global and local purchases and their outcomes.
- **1.1.10.3** Members shall distinguish selected payments, excluded refunds and unsettled results.
- **1.1.10.4** Vote History shall include votes paid by the member and votes the member placed for another owner, with those roles labelled.
- **1.1.10.5** A delegated batch shall appear once per song in each participant's history.
- **1.1.10.6** The history shall provide All / Global / Local filters and ten entries per page.
- **1.1.10.7** Wallet activity shall show real JUKE transfers, approvals, fees, refunds and income without duplicating semantic event annotations.
- **1.1.10.8** History totals shall distinguish the member's JUKE spending from native gas and spending paid by another owner.

The previous member-facing **Round History And Charts** view was replaced by **Vote History** in PR #10. The staff panel retains its aggregate monitoring charts and completed global round details.

#### 1.1.11 Golden Vote

- **1.1.11.1** A global target round shall accept at most one Golden Vote, awarded to the first eligible transaction executed on-chain.
- **1.1.11.2** Golden Vote shall cost 10 JUKE, transferred immediately: 1 JUKE to the uploader and 9 JUKE to the platform treasury.
- **1.1.11.3** The selected Golden Vote song shall occupy the first place in the target three-song lineup.
- **1.1.11.4** Golden Vote shall not add to normal vote counts.
- **1.1.11.5** Golden Vote shall use the caller's own wallet and shall not be delegated.
- **1.1.11.6** A wallet buying Golden Vote for round N shall skip N+1 and become eligible again from N+2.
- **1.1.11.7** Golden Vote shall follow the global deadline, song validity, replay restriction and sufficient-balance rules.
- **1.1.11.8** Normal votes on a Golden Vote song shall remain eligible for the usual selected-song payout.
- **1.1.11.9** Unsupported older deployments shall hide Golden Vote controls rather than enabling an unsupported payment.

#### 1.1.12 Local Jukebox

- **1.1.12.1** A member shall be able to create a local room by paying 100 JUKE once to the platform treasury.
- **1.1.12.2** A room shall have no automatic rental expiry and shall remain available until its owner closes it.
- **1.1.12.3** The owner shall choose an ordered registered-song playlist and room voting rules.
- **1.1.12.4** Room rules shall support 1–5 tracks per round, a whole-JUKE vote price (0 for free voting, default 1), a cumulative member cap, voting on/off and consecutive repeats on/off.
- **1.1.12.5** Joining shall require a current invite code/link; knowing a room UUID shall not grant directory membership.
- **1.1.12.6** The owner shall be able to rotate invitations without ejecting existing members.
- **1.1.12.7** A joined member shall be able to listen live without a JUKE listening charge.
- **1.1.12.8** Local voting shall require a wallet-bound on-chain membership activated from an application-issued admission.
- **1.1.12.9** Votes and broadcast timelines shall remain independent between rooms and from the global jukebox.
- **1.1.12.10** The owner shall be able to pause, reconfigure, restart and permanently close the room.
- **1.1.12.11** Pausing/closing shall preserve refunds for pending, unselected votes at their original session price.
- **1.1.12.12** Selected local vote funds shall pay the registered uploader; excluded funds shall return to the paying member.
- **1.1.12.13** The owner shall be able to remove members and explicitly allow rejoining.
- **1.1.12.14** Guests shall be able to leave a room.
- **1.1.12.15** Removal/leaving shall revoke future access without erasing existing vote purchases, refund rights or cumulative round usage.
- **1.1.12.16** Restarting a paused room shall not charge another creation fee.

#### 1.1.13 Staff Monitoring

- **1.1.13.1** Only authenticated staff shall access the admin statistics and demo-control APIs.
- **1.1.13.2** The panel shall display users, songs, playlists, global broadcast health, global results and JUKE movements.
- **1.1.13.3** Local fees, votes, payouts and refunds shall have separate transaction labels and room names.
- **1.1.13.4** Local room statistics shall remain separate from global voting totals and round results.
- **1.1.13.5** Room names shall be scoped to the configured chain, contract address and current local epoch.
- **1.1.13.6** A temporary local RPC failure shall not discard global statistics; local discovery shall retry and backfill earlier events after recovery.
- **1.1.13.7** Staff shall be able to pause/resume automatic demo users only when the backend was explicitly started with demo control enabled.
- **1.1.13.8** Pausing the displayed transaction table shall not pause the broadcast or blockchain.

### 1.2 System Requirements

#### 1.2.1 Token and Data Responsibilities

- **1.2.1.1** Platform charges shall use the ERC-20 JUKE token with 18 decimals.
- **1.2.1.2** User transactions shall originate from wallets; the application server shall not send payments on their behalf.
- **1.2.1.3** Contracts shall be authoritative for registrations, balances, votes, delegations, memberships, payouts and refunds.
- **1.2.1.4** Contracts shall hold normal vote funds only as unsettled escrow.
- **1.2.1.5** Django shall retain accounts, favorites, playlist order and room directory metadata without a separate spending balance.
- **1.2.1.6** Successful song registration shall transfer its 10 JUKE fee once to the platform treasury.
- **1.2.1.7** The song index and room metadata shall identify chain, contract, epoch and on-chain entity ID.
- **1.2.1.8** Application fees, shares, payouts and refunds shall be transfers that preserve total JUKE supply; only the test faucet changes supply.

#### 1.2.2 Validation and Recovery

- **1.2.2.1** Insufficient-JUKE operations shall revert without applying a partial charge.
- **1.2.2.2** Votes shall execute only for the explicitly targeted active round/session.
- **1.2.2.3** Registered duration shall be 15–300 seconds; songs shall play whole, without fitting a fixed ten-minute budget.
- **1.2.2.4** Individual listening identifiers shall prevent duplicate use by the same listener.
- **1.2.2.5** Checking a saved action shall not submit another payment.
- **1.2.2.6** Recovery shall verify the expected wallet, contract, epoch, action and parameters against the confirmed transaction.
- **1.2.2.7** Playlist reorder requests shall validate the complete expected visible-song order and reject stale/inconsistent requests.

#### 1.2.3 Selection and Scheduling

- **1.2.3.1** The next fixed round shall start at the previous round's scheduled end, even after late finalization.
- **1.2.3.2** An eligible Golden Vote song shall take first place; remaining voted places shall use descending normal vote totals.
- **1.2.3.3** Ties shall preserve the first candidate vote order within the round.
- **1.2.3.4** A selection shall contain three distinct global songs, with no previous-round selection repeated.
- **1.2.3.5** Unfilled places shall come from the ordered library rotation.
- **1.2.3.6** A Golden Vote may select a song with zero normal votes.
- **1.2.3.7** No selected song shall be clipped at a fixed slot boundary.
- **1.2.3.8** Normal voting shall close 15 seconds before the preceding fixed round ends.

The contract can finalize the next round during that final 15-second window and then expose a later target. The global listener UI waits for the playing round to change before advertising another "next round". Local views expose their explicit session/round target. See [Sequence Diagrams](UML-Sequence-Diagram).

#### 1.2.4 Settlement and Authorization

- **1.2.4.1** Selected normal-vote proceeds shall be paid to each registered uploader.
- **1.2.4.2** Excluded normal votes shall be refunded in full in JUKE to their paying wallets.
- **1.2.4.3** Delegated refunds shall go to the owner who paid, not the delegate.
- **1.2.4.4** Settlement shall use bounded, resumable batches and prevent duplicate settlement.
- **1.2.4.5** Round finalization and payout processing shall be permissionless contract operations.
- **1.2.4.6** Changing a delegation or rejoining a room shall not reset consumed cumulative round limits.
- **1.2.4.7** A global voting mandate shall not grant a general ERC-20 transfer allowance.
- **1.2.4.8** Local creation/voting shall use explicit ERC-20 approvals where needed; approval alone shall not count as a payment.
- **1.2.4.9** Local admission shall bind member, room, nonce, expiry, chain, contract and epoch using the established typed-signature scheme.

#### 1.2.5 Media and Historical Data

- **1.2.5.1** New web registrations shall retain external audio URLs instead of storing uploaded audio files on the backend.
- **1.2.5.2** Suno provenance shall be stored separately from the playable audio URL.
- **1.2.5.3** The Drive relay shall support byte ranges without persisting the audio file.
- **1.2.5.4** Source resolution/relay shall validate supported hosts, identifiers, redirects and response-size limits.
- **1.2.5.5** Personal vote history shall derive payment and outcome information from chain events.
- **1.2.5.6** Event annotations shall not duplicate transfers, Golden Vote uploader/platform share movements or delegated batch purchases.

## 2. Non-Functional Requirements

| ID | Requirement / acceptance boundary |
| --- | --- |
| **2.1.1** | The UI shall show progress for wallet approval, mining, chain reads and source lookup. |
| **2.1.2** | Contract selection/settlement shall respect explicit candidate, payer and playlist bounds. |
| **2.1.3** | Admin ledger and wallet activity reads shall use bounded block windows; this is not a claim that every history screen has bounded or incremental queries. |
| **2.2.1** | Members shall not disclose private keys or recovery phrases to the application. |
| **2.2.2** | Wallet login/link challenges shall be short-lived, single-use and action/account-bound. |
| **2.2.3** | Backend ownership/staff/local-membership checks shall be independent of visible UI controls. |
| **2.2.4** | Production HTTP services shall use HTTPS; development may use loopback HTTP. |
| **2.2.5** | The local admission signer shall authorize membership without holding or spending user funds. |
| **2.3.1** | Core controls shall provide meaningful visible/programmatic labels. |
| **2.3.2** | Validation, pending and failed states shall explain a next action in text. |
| **2.5.1** | Injected EVM wallets shall be supported; MetaMask is the current manual acceptance target. |
| **2.5.2** | Web, backend and keeper shall use consistent RPC, chain, contract and epoch settings. |
| **2.5.3** | Non-wallet functions shall remain usable when wallet-dependent payments are unavailable. |
| **2.6.1** | Automated backend, contract and frontend checks shall be available in CI. |
| **2.6.2** | Setup, deployment and manual scenarios shall be documented against a named code baseline. |
| **2.6.3** | Generated databases, private-key exports and runtime logs shall remain outside version control. |
| **2.7.1** | Continuous playback/recovery shall be tested through simulated missed keeper rounds. |
| **2.7.2** | Deployment shall provide a suitable funded keeper or equivalent external caller. |
| **2.7.3** | Rejoining a live stream shall recover the current schedule position. |

No numerical latency/concurrency SLA, language target or audited accessibility-conformance level has been accepted. Production hosting, independent security review and a real 24-hour soak remain open work; automated outage tests do not prove those outcomes.

## 3. Parameters and Limits

| Parameter | Current implementation |
| --- | --- |
| Token | ERC-20 JUKE; native gas is separate; not native Bitcoin payments |
| Burning | None; every fee and share is a transfer, so total supply changes only through faucet minting |
| Registration | 10 JUKE to the platform treasury |
| Individual listen | 1 JUKE to uploader; self-listening has zero net JUKE change |
| Normal global vote | 1 JUKE each; 1–1000 per song purchase |
| Atomic draft | Up to 24 distinct songs; every entry validates or all revert |
| Global round | Exactly 3 whole songs; summed duration; minimum library 6 songs |
| Global voting cutoff | 15 seconds before the preceding fixed round ends |
| Global repeats | Previous-round songs excluded |
| Golden Vote | One per target round; 10 JUKE = 1 to uploader + 9 to platform treasury; skip next round; no delegation |
| Song duration | 15–300 seconds |
| Candidate/payer bound | 24 voted candidates; 64 paying wallets per candidate/round |
| Delegation | One delegate per owner; 1–1000 votes per round; expiry round at most 143 rounds after the active round (up to 144 rounds including the active one) |
| Local creation | 100 JUKE to treasury once; no automatic expiry; no creation-fee refund on close |
| Local playlist | Up to 50 unique registered songs; minimum round size, or twice round size when repeats are disabled |
| Local rules | 1–5 tracks/round; whole-JUKE vote price, 0 or more (default 1); 1–1000 cumulative member votes/round |
| One-track local rounds | Each song must be longer than the 15-second cutoff |
| Wallet challenge | 5-minute expiry; one use |
| Local admission | At most 10-minute expiry; nonce invalidated by membership changes |
| Test faucet | 1000 JUKE per wallet per 24 hours; not a production acquisition model |

Exact string/source limits remain defined by [contract validation](https://github.com/bahadirdemirel/Cmpe492-Project/blob/180b0a4df36add7c86630008b1a6ee354a3e157b/contracts/contracts/CommunityJukebox.sol) and the supported-source handlers. [API and Contract Reference](API-and-Contract-Reference) identifies the active web paths and legacy prototype APIs.

## 4. Deferred and Open Scope

| Topic | Status |
| --- | --- |
| Mobile | Previous prototype retained; current web features not ported or accepted on mobile |
| Direct MP3 upload | Not part of the active web registration flow |
| Local rooms | Implemented web scope; no longer a deferred rental proposal |
| QR invites | Not implemented/approved; code and link are supported |
| Separate commercial accounts | Not introduced; owner is a contextual member role |
| Extra reward pool | No additional reward formula agreed |
| Deposits/server wallet balances | Excluded |
| Separate promotion product | Not implemented; Golden Vote is the implemented priority mechanism |
| Production network, infrastructure, keeper, recovery and SLA | Decisions and operational acceptance outstanding |

## 5. Version Changes

**2.0 to 2.1 (PR #11):** fractional prices and burns were replaced by whole-JUKE fees distributed to recipients. Registration changed from a 0.01 JUKE burn to 10 JUKE for the platform treasury; listening and normal votes changed from 0.001 to 1 JUKE; Golden Vote's 9.999 JUKE burn became a 9 JUKE platform share, with 1 JUKE (previously 0.001) to the uploader; room creation changed from 10 to 100 JUKE; local vote prices became whole JUKE without the previous 1 JUKE maximum. Requirements 1.1.3.8 and 1.2.1.8 were added.

**1.0 to 2.0:**

The fixed 600/3600-second slot model, fit-to-time selection and clipped filler are superseded by three whole songs per global round (PR #5). The previous allowance for consecutive global repeats is superseded by previous-round exclusion. Duration changed to 15–300 seconds. Local rooms moved from backlog to implemented scope (PR #8), staff monitoring was added (PR #7), shared player/local monitoring improved (PR #9), and Golden Vote/personal Vote History replaced the member chart screen (PR #10). Favorites drafts, playlist order and room membership controls are now included. Existing numbered IDs refer to this version; consult wiki history for older wording.

## Sources

- [Code baseline](https://github.com/bahadirdemirel/Cmpe492-Project/tree/180b0a4df36add7c86630008b1a6ee354a3e157b)
- [Official project brief](https://github.com/bouncmpe/capstone/issues/38); subsequent agreed decisions refine that brief.
- [Use Case](UML-Use-Case-Diagram), [Class](UML-Class-Diagram), [Sequence](UML-Sequence-Diagram)
- [Scenarios](User-Scenarios-and-Acceptance), [Traceability](Requirements-Traceability), [Test Report](Test-Report)
