# UML Class Diagrams

**Baseline:** main `180b0a4`. These are implementation-oriented, selective diagrams; they show important fields and operations, not every framework field. Persistent backend objects and on-chain structs are deliberately shown separately.

## 1. Backend Domain and Persistence

```mermaid
classDiagram
  class User {
    <<DjangoModel>>
    username
    passwordHash
    wallet_address
    is_staff
  }
  class WalletChallenge {
    address
    message
    expires_at
    used_at
  }
  class Song {
    title
    artist
    remote_url
    source_url
    uploader_address
    onchain_id
    chain_id
    contract_address
    chain_epoch
  }
  class Favorite
  class Playlist {
    title
    share_token
    is_public
  }
  class PlaylistSong {
    position
  }
  class LocalRoom {
    id
    title
    creation_key
    invite_digest
    onchain_id
    chain_id
    contract_address
    chain_epoch
  }
  class LocalRoomMember {
    status
    access_nonce
    joined_at
  }
  class Play {
    <<LegacyPrototype>>
    play_id
    tx_hash
    paid_at
  }
  User "0..1" -- "0..*" WalletChallenge : link target
  User "0..1" -- "0..*" Song : optional account index
  User "1" -- "0..*" Favorite
  Song "1" -- "0..*" Favorite
  User "1" -- "0..*" Playlist : owns
  Playlist "1" *-- "0..*" PlaylistSong
  Song "1" -- "0..*" PlaylistSong
  User "1" -- "0..*" LocalRoom : owns
  LocalRoom "1" *-- "0..*" LocalRoomMember
  User "1" -- "0..*" LocalRoomMember
  User "1" -- "0..*" Play : legacy
  Song "1" -- "0..*" Play : legacy
```

`passwordHash` denotes Django's hashed `password` field. Challenge intent is represented by its signed message and optional link-target user, rather than a dedicated database `intent` column. A song's wallet uploader is authoritative on-chain; its optional Django `uploaded_by` reference is an index convenience. `Play` belongs to the earlier paid-file prototype; the active URL-based web player does **not** create a financial server ledger. [Data Model](Data-Model) gives the actual schema and uniqueness rules.

## 2. Contracts and On-Chain Domain

```mermaid
classDiagram
  class ERC20 {
    balanceOf(wallet)
    transfer(to, amount)
    approve(spender, amount)
  }
  class JukeCoin {
    treasury
    claimTokens()
    nextClaimAt(wallet)
  }
  class CommunityJukebox {
    epoch
    registerSong(url, title, artist, duration)
    registerSunoSong(source, url, title, artist, duration)
    listen(song, listenId)
    payForPlay(song, playId)
    vote(round, song, quantity)
    voteBatch(round, songs, quantities)
    voteFor(owner, round, song, quantity)
    voteBatchFor(owner, round, songs, quantities)
    setVotingDelegate(delegate, cap, expiry)
    goldenVote(round, song)
    finalizeRound(round)
    advance()
    processPayouts(round, maxTransfers)
  }
  class SongInfo {
    uploader
    url
    title
    artist
    durationMs
  }
  class RoundInfo {
    candidates
    selected
    votedCount
    startMs
    endMs
    finalized
    payoutsComplete
  }
  class Delegation {
    delegate
    votesPerRound
    expiresAfterRound
  }
  class GoldenVote {
    voter
    songId
  }
  class LocalJukebox {
    registry
    treasury
    admissionSigner
    epoch
    createRoom(requestId, playlist, rules)
    joinRoom(room, expiry, nonce, signature)
    startRoom(room)
    pauseRoom(room)
    configureRoom(room, playlist, rules)
    closeRoom(room)
    removeMember(room, wallet)
    allowMember(room, wallet)
    leaveRoom(room)
    vote(room, session, round, song, quantity)
    processPayouts(room, session, round, maximum)
  }
  class Room {
    owner
    requestId
    session
    payoutSession
    closed
  }
  class Session {
    playlist
    rules
    started
    stopped
    lastFinalized
    nextPayout
  }
  class Rules {
    votePrice
    maxVotes
    tracksPerRound
    votingEnabled
    allowRepeats
  }
  ERC20 <|-- JukeCoin
  JukeCoin <|-- CommunityJukebox
  CommunityJukebox "1" *-- "0..*" SongInfo
  CommunityJukebox "1" *-- "0..*" RoundInfo
  CommunityJukebox "1" *-- "0..*" Delegation
  CommunityJukebox "1" *-- "0..*" GoldenVote
  LocalJukebox --> CommunityJukebox : immutable registry and JUKE token
  LocalJukebox "1" *-- "0..*" Room
  Room "1" *-- "1..*" Session
  Session "1" *-- "1" Rules
```

Composition here describes contract storage ownership; structs/mappings are not SQL tables. `LocalJukebox` is a separate contract consuming the registry/token interface; it does not inherit `CommunityJukebox`. `JukeCoin.treasury` is the platform wallet set at deployment; registration fees and Golden Vote platform shares go there, and `LocalJukebox` sends room fees to its own configured treasury (the same wallet in the demo). Golden Vote pays its uploader and platform shares immediately, whereas normal vote income/refunds are settled later. No operation burns JUKE. See [Architecture](Architecture), [API and Contract Reference](API-and-Contract-Reference).
