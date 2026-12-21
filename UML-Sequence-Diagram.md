# UML Sequence Diagrams

**Baseline:** Requirements 2.1 / main `180b0a4`. Solid calls request an action; dashed returns report a response or confirmation. The wallet signs/sends user transactions. The backend never pays from a member's wallet. Native gas is omitted from value arrows and remains separate.

**Where prices are shown:** the web app shows the JUKE amount before it opens the wallet. MetaMask then asks to confirm a contract call and its native gas; for these custom contract calls it does not display the JUKE amount (an ERC-20 `approve` is the exception). Before every paid action the web app also checks that the deployed contract uses the current whole-JUKE fee model. No flow burns JUKE.

## S01 — Wallet Authentication / Linking

```mermaid
sequenceDiagram
  actor U as Member
  participant W as Web
  participant M as MetaMask
  participant A as Django API
  participant D as Database
  U->>W: Log in with wallet or link wallet
  W->>M: Request selected wallet address
  M-->>W: Address
  W->>A: POST auth/wallet/challenge with intent
  A->>D: Store single-use 5-minute challenge
  A-->>W: Challenge ID and bound message
  W->>M: Request message signature
  M->>U: Ask for approval
  U-->>M: Approve signature
  M-->>W: Signature
  W->>A: POST auth/wallet/verify
  A->>A: Verify ownership, expiry, intent and account
  A->>D: Consume challenge and find or link account
  A-->>W: Session token and user
  Note over A,D: Staff cannot link a wallet. Password login remains available.
```

Requirements: 1.1.2.\*, 1.1.3.3–1.1.3.4, 2.2.2.

## S02 — Register an Audio URL / Suno Recording

```mermaid
sequenceDiagram
  actor U as Uploader
  participant W as Web
  participant A as Django API
  participant X as External audio source
  participant M as MetaMask
  participant C as CommunityJukebox
  participant T as Platform treasury
  U->>W: Enter source, playable URL and metadata
  opt Suno provenance
    W->>A: POST sources/suno
    A-->>W: Canonical source metadata
  end
  W->>X: Probe playable duration
  X-->>W: Finite duration within 15 to 300 seconds
  Note over W,X: Drive playback uses the bounded API relay. A Suno page alone is not the audio URL.
  W->>U: Show 10 JUKE registration fee
  W->>M: Register song or Suno song
  M->>U: Confirm contract call plus gas
  U-->>M: Approve
  M->>C: registerSong or registerSunoSong
  C->>C: Validate metadata
  C->>T: Transfer 10 JUKE
  C-->>W: SongRegistered, SongRegistrationPaid and song ID
  W->>A: Refresh library and profile
  A->>C: Read registration index
  A-->>W: Indexed song and uploader
```

Requirements: 1.1.4.\*, 1.2.1.6–1.2.1.7, 1.2.5.1–1.2.5.4.

## S03 — Individual Paid Listen

```mermaid
sequenceDiagram
  actor U as Listener
  participant W as Web
  participant M as MetaMask
  participant C as CommunityJukebox
  participant P as Uploader wallet
  participant X as Audio source
  U->>W: Buy one listen (button shows 1 JUKE)
  W->>M: listen with a new listen ID
  M->>U: Confirm contract call plus gas
  U-->>M: Approve
  M->>C: listen(songId, listenId)
  C->>C: Validate song and unused listener ID
  C->>P: Transfer 1 JUKE
  C-->>W: Confirmed ListenPaid receipt
  W->>X: Play recording once
  Note over W,C: Global/local timelines continue. No web payment ledger is created on the server.
```

Requirements: 1.1.5.\*, 1.2.2.4–1.2.2.6.

## S04 — Normal Vote / Atomic Favorite Draft

```mermaid
sequenceDiagram
  actor U as Member
  participant W as Web
  participant M as MetaMask
  participant C as CommunityJukebox
  U->>W: Choose song quantities and target round
  W->>C: Refresh round, eligibility and budget
  C-->>W: Current state
  W->>U: Show payer, target and exact total
  W->>M: vote or voteBatch
  U-->>M: Confirm
  M->>C: Execute targeted purchase
  alt Every song and quantity is valid
    C->>C: Transfer payer JUKE into voting escrow
    C-->>W: Vote events and confirmed receipt
    W->>W: Clear confirmed draft and refresh
  else Round changed or any entry is invalid
    C-->>W: Revert whole transaction
    Note over W,C: No partial JUKE purchase. Native gas may still be spent.
  end
```

Requirements: 1.1.6.9–1.1.7.7, 1.2.2.\*.

## S05 — Delegated Voting

```mermaid
sequenceDiagram
  actor O as Owner of JUKE
  actor D as Delegate
  participant W as Web and wallet
  participant C as CommunityJukebox
  O->>W: Set delegate, per-round cap and expiry
  W->>C: setVotingDelegate
  D->>W: Select represented owner and quantities
  W->>C: Read mandate and remaining budget
  D->>W: Confirm voteFor or voteBatchFor
  W->>C: Send from delegate wallet
  C->>C: Enforce mandate and cumulative budget
  C->>C: Move owner's JUKE to voting escrow
  C-->>W: Purchase and delegation events
  Note over O,D: Owner pays JUKE. Delegate pays gas. No general token allowance.
  O->>W: Revoke or replace mandate when needed
  W->>C: setVotingDelegate
  Note over C: Already spent round budget is not reset.
```

Requirements: 1.1.8.\*, 1.2.4.3, 1.2.4.6–1.2.4.7.

## S06 — Global Selection, Payouts and Refunds

```mermaid
sequenceDiagram
  participant K as Keeper or any caller
  participant C as CommunityJukebox
  participant P as Registered uploaders
  participant V as Paying wallets
  participant W as Listener web clients
  K->>C: Finalize when cutoff is reached
  C->>C: Golden song first, then ranked normal candidates
  C->>C: Fill missing places from rotation without previous-round repeats
  C->>C: Schedule three whole songs after previous end
  C-->>W: RoundFinalized and broadcast schedule
  loop Bounded settlement batches
    K->>C: processPayouts
    alt Normal votes on selected song
      C->>P: Pay selected vote proceeds
    else Excluded normal votes
      C->>V: Refund original paying wallet
    end
  end
  Note over C,P: Golden Vote shares were already paid at purchase. They are not paid a second time.
  W->>C: Poll current scheduled song and time
```

Requirements: 1.1.9.\*, 1.2.3.\*, 1.2.4.1–1.2.4.5.

## S07 — Golden Vote

```mermaid
sequenceDiagram
  actor U as Member
  participant W as Web
  participant M as MetaMask
  participant C as CommunityJukebox
  participant P as Uploader wallet
  participant T as Platform treasury
  U->>W: Select Golden Vote for an eligible song
  W->>C: Read availability and wallet cooldown
  Note over U,W: The app shows the price, 10 JUKE, with 1 to the uploader and 9 to the platform
  W->>M: goldenVote with explicit round and song
  M->>U: Confirm contract call plus gas
  U-->>M: Approve
  M->>C: Submit transaction
  alt First eligible transaction and sufficient balance
    C->>C: Reserve the round's unique Golden Vote
    C->>P: Transfer 1 JUKE
    C->>T: Transfer 9 JUKE
    C->>C: Record wallet cooldown
    C-->>W: GoldenVotePurchased
    Note over W,C: Target song plays first. Normal vote counts are unchanged.
  else Taken, closed, ineligible or cooldown
    C-->>W: Revert without a partial JUKE charge
  end
```

Requirements: 1.1.11.\*. Cooldown skips the following round; it is not a wall-clock timer.

## S08 — Create and Activate a Local Room

```mermaid
sequenceDiagram
  actor O as Owner
  participant W as Web and wallet
  participant A as Django API
  participant L as LocalJukebox
  participant T as JUKE token
  participant P as Platform treasury
  O->>W: Enter title, playlist and rules
  W->>A: POST local/rooms
  A-->>W: Draft UUID and persistent creation key
  W->>L: Check roomForRequest for recovery
  alt No confirmed room exists
    W->>T: Approve exact creation fee when needed
    W->>L: createRoom with creation key and rules
    L->>T: TransferFrom owner
    T->>P: 100 JUKE
    L-->>W: Confirmed RoomCreated
  else Creation already confirmed
    L-->>W: Existing on-chain room ID
  end
  W->>A: POST room activation
  A->>L: Verify owner and creation request
  A-->>W: Room metadata and current invite
  O->>W: Start room
  W->>L: startRoom
  Note over W,P: Recovery/start do not charge another creation fee.
```

Requirements: 1.1.3.7, 1.1.12.1–1.1.12.4, 1.1.12.16.

## S09 — Join by Invite and Activate Wallet Voting

```mermaid
sequenceDiagram
  actor U as Invited member
  participant W as Web and wallet
  participant A as Django API
  participant D as Membership directory
  participant L as LocalJukebox
  U->>W: Enter current invite code or link
  W->>A: POST local/join
  A->>A: Validate invite digest, room scope and access
  A->>D: Store joined application membership
  A-->>W: Accessible room metadata
  Note over U,W: Live listening is free after joining. Wallet activation is for voting.
  U->>W: Enable voting for linked wallet
  W->>A: POST room admission
  A->>L: Check current room, nonce and membership status
  A->>A: Sign short-lived wallet-bound admission
  A-->>W: Expiry, nonce and signature
  W->>L: joinRoom from member wallet
  L->>L: Verify admission and activate member
  L-->>W: RoomJoined
  Note over A,L: The signer grants membership only. It does not spend user funds.
```

Requirements: 1.1.12.5–1.1.12.9, 1.2.4.9.

## S10 — Local Voting and Cancellation Refunds

```mermaid
sequenceDiagram
  actor U as Member
  actor O as Room owner
  participant W as Web and wallet
  participant L as LocalJukebox
  participant T as JUKE token
  participant K as Keeper or any caller
  U->>W: Select room session, round, song and quantity
  W->>T: Approve exact vote amount if necessary
  W->>L: vote with explicit session and round
  L->>L: Check membership, eligibility and cumulative cap
  L->>T: Move paid vote amount to local escrow
  alt Room continues normally
    K->>L: Advance and processPayouts
    L->>T: Pay selected uploaders and refund excluded payers
  else Owner pauses or closes
    O->>W: Pause or close room
    W->>L: pauseRoom or closeRoom
    L->>L: Cancel pending unselected round
    K->>L: processPayouts for old session
    L->>T: Refund pending votes at their original price
  end
  Note over L,T: Finalized selected proceeds remain payable. Leaving/removal never erases refund rights.
```

Requirements: 1.1.12.10–1.1.12.16, 1.2.4.4, 1.2.4.8.

## S11 — Personal History and Staff Monitoring Reads

```mermaid
sequenceDiagram
  actor U as Member or staff
  participant W as Appropriate web view
  participant A as Django API
  participant R as Chain RPC
  U->>W: Open permitted history or monitoring view
  W->>A: Read role-appropriate metadata
  A->>A: Enforce account, ownership and staff rules
  A->>R: Resolve current local deployment scope when needed
  A-->>W: Names and directory data
  W->>R: Read contract events and receipts
  R-->>W: Transfers, votes, payouts and refunds
  W->>W: Attribute payer and delegate and deduplicate annotations
  W-->>U: Display amounts, results and pending states
  opt Temporary local discovery failure in admin ledger
    W->>W: Keep global data and retry local discovery
    W->>R: Backfill older local events after recovery
  end
  Note over A,R: No new server spending ledger. Staff cannot turn a read into a user-wallet payment.
```

Requirements: 1.1.10.\*, 1.1.13.\*, 1.2.5.5–1.2.5.6. The admin ledger and wallet activity have bounded log ranges; personal Vote History currently loads its matching history on refresh, so large-history performance remains an acceptance item.

See [State Diagrams](UML-State-Diagrams), [Activity Diagrams](UML-Activity-Diagrams), [Traceability](Requirements-Traceability).
