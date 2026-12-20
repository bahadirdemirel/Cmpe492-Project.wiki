# API and Smart Contract Reference

**Baseline:** main `678dfbf`. HTTP paths below are relative to `/api/`. Authenticated requests use `Authorization: Token <session-token>`; examples never contain real tokens. The API manages metadata; member JUKE payments are contract transactions.

## HTTP API

| Method and path | Purpose / authorization |
| --- | --- |
| `GET health/` | Public service health |
| `POST auth/register/` | Username/password registration; optional email |
| `POST auth/login/` | Password login; returns token and serialized user |
| `POST auth/logout/` | End authenticated token session |
| `GET auth/me/` | Current authenticated user |
| `POST auth/wallet/challenge/` | Address and login/link intent; link requires signed-in non-staff account |
| `POST auth/wallet/verify/` | Challenge ID and signature; verifies/consumes ownership proof |
| `GET auth/wallet/names/` | Authenticated wallet-name directory |
| `GET library/`, `GET profile/` | Authenticated library index / personal profile metadata |
| `GET favorites/` | Current account's favorite songs |
| `PUT/DELETE favorites/{song-id}/` | Add/remove a favorite |
| `GET/POST playlists/` | List/create owned playlists |
| `PATCH/DELETE playlists/{id}/` | Rename/share/update or delete an owned playlist |
| `PUT/DELETE playlists/{id}/songs/{song-id}/` | Add/remove owned playlist item |
| `PUT playlists/{id}/order/` | Complete visible-song order in `song_ids`; stale set returns 409 |
| `GET shared/playlists/{token}/` | Public shared playlist; private/missing lists are unavailable |
| `POST sources/suno/` | Authenticated Suno source normalization using `url` |
| `GET/HEAD sources/drive/audio/` | Public bounded Drive audio relay using validated `id` and optional resource key/range |
| `GET local/config/` | Member-only current local deployment/epoch, registry, fee, treasury and signer metadata |
| `GET/POST local/rooms/` | Owned/joined directory or creation draft using `title` |
| `POST local/join/` | Join by `code`; does not submit a chain payment |
| `GET/PATCH local/rooms/{uuid}/` | Visible room metadata / owner-only title change |
| `POST local/rooms/{uuid}/activate/` | Owner indexes verified on-chain creation and obtains invite |
| `POST local/rooms/{uuid}/invite/` | Owner rotates invitation |
| `POST local/rooms/{uuid}/admission/` | Joined/linked member requests expiring wallet-bound permission |
| `GET local/rooms/{uuid}/members/` | Owner's paginated membership list |
| `POST local/rooms/{uuid}/leave/` | Reconcile leaving, including confirmed chain revocation when active |
| `POST local/rooms/{uuid}/members/{user-id}/remove/` | Owner removes guest; linked-wallet state must already agree on-chain |
| `POST local/rooms/{uuid}/members/{user-id}/allow/` | Owner explicitly allows rejoin, matching chain permission where relevant |
| `GET admin-panel/stats/` | Staff-only counts, names and current local deployment names |
| `GET/POST admin-panel/demo-users/` | Staff reads/changes `paused` boolean only for an explicitly configured demo |
| `POST dev/gas/` | Authenticated linked-wallet local-Hardhat-only test gas; not production funds |
| `GET/HEAD demo-songs/{name}` | Explicit local-demo sample audio, with range support; not user upload storage |

Member metadata endpoints normally require authentication and ownership as applicable. All local endpoints additionally reject staff. A regular authenticated role alone does not grant access to another user's playlist or unjoined room. State errors commonly return 400, missing authentication 401, forbidden permission 403, invisible entities 404, stale playlist order 409, throttle rejection 429 and local chain-read failures 502 where handled. Clients should read the actual error response rather than assuming one universal status.

Minimal payload examples:

```json
{"username":"example-member","password":"a-user-selected-password"}
```

```json
{"song_ids":[12,9,15]}
```

```json
{"paused":true}
```

These are shapes only. Song IDs are the API's database IDs for playlist edits; contract calls use on-chain song IDs scoped to the current deployment.

## Global Contract — CommunityJukebox

Constructor: no arguments. Inherits JUKE ERC-20 behavior through `JukeCoin`.

| Operation | Effect |
| --- | --- |
| `registerSong(url,title,artist,durationMs)` | Validate and register; burn 0.01 JUKE |
| `registerSunoSong(source,url,title,artist,durationMs)` | Same registration with separate canonical Suno provenance |
| `listen(songId,listenId)` | Transfer 0.001 JUKE directly to uploader; unique listener ID |
| `vote(roundId,songId,quantity)` | Normal vote purchase from caller wallet |
| `voteBatch(roundId,songIds,quantities)` | Atomic direct purchase |
| `setVotingDelegate(delegate,cap,expiryRound)` | Set/revoke normal-vote mandate |
| `voteFor(owner,roundId,songId,quantity)` | Delegate pays gas; owner's capped JUKE is charged |
| `voteBatchFor(owner,roundId,songIds,quantities)` | Atomic delegated purchase under the same cumulative budget |
| `goldenVote(roundId,songId)` | Reserve first place; own-wallet 10 JUKE split into 0.001 share / 9.999 burn |
| `startBroadcast()` | Start first rotation once minimum library is available |
| `finalizeRound(roundId)`, `advance()` | Permissionless bounded scheduling/catch-up |
| `processPayouts(roundId,maxItems)` | Resume normal selected payments/excluded refunds |

Reads include `getSong`, `getLine`, `getRound`, `getVotingStatus`, `getBroadcast`, `getDelegation`, `goldenVotes`, `lastGoldenRound`, `epoch`, `balanceOf`, and capability probes `supportsSunoImport`, `supportsBatchVoting`, `supportsGoldenVote`.

Important events: `SongRegistered`, `SunoSongRegistered`, `ListenPaid`, `VotesPurchased`, `DelegatedVotesPurchased`, `BatchVotesPurchased`, `GoldenVotePurchased`, `RoundFinalized`, `CreatorPaid`, `VoteRefunded`, plus ERC-20 `Transfer`/`Approval`. Multiple semantic events in one receipt do not mean repeated charges. Golden's two transfers are share and burn; delegated batches also emit per-song events.

## Local Contract — LocalJukebox

Constructor: `(registryAddress, treasuryAddress, admissionSignerAddress)`. It consumes the existing global registry/JUKE token; it is not another token.

| Operation | Effect |
| --- | --- |
| `createRoom(requestId,playlist,rules)` | Unique request; create owner membership; transfer 10 JUKE to treasury |
| `configureRoom(roomId,playlist,rules)` | Owner-only configuration while not running; new session version |
| `startRoom`, `pauseRoom`, `closeRoom` | Owner lifecycle controls; pause/close cancel pending unselected votes |
| `joinRoom(roomId,expiresAt,nonce,signature)` | Verify fresh wallet-bound admission; no JUKE joining fee |
| `leaveRoom`, `removeMember`, `allowMember` | Revoke/restore guest eligibility; preserve purchases and consumed round caps |
| `vote(roomId,session,roundId,songId,quantity)` | On-chain member/rule checks; transfer vote cost using token allowance |
| `advance(roomId)` | Permissionless local catch-up |
| `processPayouts(roomId,session,roundId,maxItems)` | Bounded original-session payouts/refunds |

`rules` is `(votePrice,maxVotes,tracksPerRound,votingEnabled,allowRepeats)`. Reads include `getRoom`, `getSession`, `getMember`, `getRound`, `getVoting`, `getBroadcast`, `nextPayment` and `roomForRequest`. JUKE approvals are sent to the token contract with LocalJukebox as spender, not to the backend.

Important events include `RoomCreated`, `RoomConfigured`, `RoomStarted`, `RoomPaused`, `RoomClosed`, `RoomJoined`, `RoomLeft`, `MemberRemoved`, `MemberAllowed`, `RoomVotesPurchased`, `LocalRoundFinalized`, `LocalCreatorPaid`, `LocalVoteRefunded`.

## Legacy and Version Boundaries

`tracks/`, `tracks/{id}/plays/`, `plays/{id}/confirm/`, `plays/{id}/stream/` and inherited `payForPlay` belong to the retained earlier file-payment prototype. They are not the current URL-based web listening flow. The prototype's burn/Play-record behavior must not be confused with direct uploader payment by `listen()`.

Exact ABI/types are defined by the [global source](https://github.com/bahadirdemirel/Cmpe492-Project/blob/678dfbf032c5c774652c93ee4ee2b45ff93a5225/contracts/contracts/CommunityJukebox.sol), [local source](https://github.com/bahadirdemirel/Cmpe492-Project/blob/678dfbf032c5c774652c93ee4ee2b45ff93a5225/contracts/contracts/LocalJukebox.sol), [API routes](https://github.com/bahadirdemirel/Cmpe492-Project/blob/678dfbf032c5c774652c93ee4ee2b45ff93a5225/backend/music/urls.py) and linked auth/admin routes. Upgrading web code cannot add methods to an immutable older contract. See [Deployment](Deployment-and-Operations).
