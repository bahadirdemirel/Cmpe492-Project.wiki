# Data Model and ERD

**Baseline:** Django models and migrations at main `180b0a4`. Entity names below are application models; framework auth/token tables are omitted. This ERD contains SQL relationships, not blockchain storage.

```mermaid
erDiagram
  USER ||--o{ FAVORITE : saves
  SONG ||--o{ FAVORITE : referenced_by
  USER ||--o{ PLAYLIST : owns
  PLAYLIST ||--o{ PLAYLIST_SONG : orders
  SONG ||--o{ PLAYLIST_SONG : appears_in
  USER o|--o{ SONG : optional_uploaded_by
  USER o|--o{ WALLET_CHALLENGE : optional_link_target
  USER ||--o{ LOCAL_ROOM : owns
  USER ||--o{ LOCAL_ROOM_MEMBER : joins
  LOCAL_ROOM ||--o{ LOCAL_ROOM_MEMBER : includes
  USER ||--o{ PLAY : legacy_request
  SONG ||--o{ PLAY : legacy_recording
  USER {
    int id PK
    string username UK
    string password
    string wallet_address UK
    boolean is_staff
  }
  SONG {
    int id PK
    string title
    string artist
    string remote_url
    string source_url
    string uploader_address
    int onchain_id
    int chain_id
    string contract_address
    int chain_epoch
  }
  FAVORITE {
    int user_id FK
    int song_id FK
  }
  PLAYLIST {
    int id PK
    int user_id FK
    string title
    uuid share_token UK
    boolean is_public
  }
  PLAYLIST_SONG {
    int playlist_id FK
    int song_id FK
    int position
  }
  LOCAL_ROOM {
    uuid id PK
    int owner_id FK
    string title
    string creation_key UK
    string invite_digest
    int onchain_id
    int chain_id
    string contract_address
    int chain_epoch
  }
  LOCAL_ROOM_MEMBER {
    uuid room_id FK
    int user_id FK
    string status
    int access_nonce
    datetime joined_at
  }
  WALLET_CHALLENGE {
    uuid id PK
    string address
    string message
    int user_id FK
    datetime expires_at
    datetime used_at
  }
  PLAY {
    int id PK
    int user_id FK
    int song_id FK
    string play_id UK
    string tx_hash UK
    datetime paid_at
  }
```

`USER.wallet_address`, challenge link target, song account reference and some legacy fields are nullable. Django's `password` holds a hash, not plaintext. The `Play` model and local audio-file fields are retained for the legacy prototype; current web `listen()` payments are read directly from chain receipts and are not inserted as `Play` spending records. A legacy play reservation is accepted only for a song indexed on the current chain, contract and epoch.

## Important Constraints

| Model | Rule |
| --- | --- |
| User | Wallets normalize to lowercase. Empty wallets become NULL so multiple unlinked users can exist. Username and non-null wallet are unique. |
| Song | Unique `(chain_id, contract_address, chain_epoch, onchain_id)`; a reused ID after reset cannot silently replace a song from another deployment. |
| Favorite | Unique `(user, song)`. |
| Playlist | Owner-controlled mutations; public page uses a unique UUID share token. |
| PlaylistSong | Unique `(playlist, song)`; explicit position and ID determine ordering. Reorder validates the expected visible set. |
| LocalRoom | Unique creation key; unique `(chain_id, contract_address, chain_epoch, onchain_id)` for indexed rooms. A draft can have no on-chain ID yet. |
| LocalRoomMember | Unique `(room, user)`; status is active, left or removed. Access nonce reconciles on-chain revocation. |
| WalletChallenge | Expiring, single-use ID; signed message binds the intended action/account. |

## On-Chain State Is Separate

`CommunityJukebox` stores the authoritative registry, balances, normal vote quantities, delegations, Golden Vote reservations, rotation line and rounds. `LocalJukebox` stores rooms, session versions, rules, members/bans/nonces, votes and settlement progress. The class diagram shows these structs separately: [Contract Classes](UML-Class-Diagram).

No SQL table in this design supplies a user's spendable JUKE balance or overrides chain payouts. Room titles and invite metadata are API data; finances are contract data. Account/playlist/invite backups and chain/RPC durability are different operational concerns.

Sources: [music models](https://github.com/bahadirdemirel/Cmpe492-Project/blob/180b0a4df36add7c86630008b1a6ee354a3e157b/backend/music/models.py), [user models](https://github.com/bahadirdemirel/Cmpe492-Project/blob/180b0a4df36add7c86630008b1a6ee354a3e157b/backend/users/models.py), [migrations](https://github.com/bahadirdemirel/Cmpe492-Project/tree/180b0a4df36add7c86630008b1a6ee354a3e157b/backend/music/migrations).
