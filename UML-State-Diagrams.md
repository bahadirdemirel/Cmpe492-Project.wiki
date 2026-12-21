# State Diagrams

**Baseline:** main `180b0a4`. These diagrams describe lifecycle states, not additional database columns. Blockchain status is authoritative for payments and on-chain membership.

## ST01 — Local Room Lifecycle

```mermaid
stateDiagram-v2
  [*] --> Draft
  Draft --> Configured: Confirm creation payment and index room
  Draft --> Configured: Recover already confirmed creation
  Configured --> Running: Owner starts room
  Running --> Paused: Owner pauses and cancels pending round
  Paused --> Configured: Owner saves playlist or rules
  Paused --> Running: Owner starts with copied rules in new session
  Configured --> Closed: Owner closes
  Running --> Closed: Owner closes and cancels pending round
  Paused --> Closed: Owner closes
  Closed --> [*]
```

`Draft` belongs to the API creation workflow; a paid but not yet indexed room already exists on-chain. Initial configuration, saved changes and restart-after-start create session versions as implemented by the contract. Starting an unstarted configured session uses that version. Closure is permanent; no new joins/votes are accepted, but outstanding selected payouts and cancellation refunds remain processable. Only creation pays the 100 JUKE room fee.

## ST02 — Guest Access and Voting Membership

```mermaid
stateDiagram-v2
  [*] --> NotJoined
  NotJoined --> JoinedInApp: Valid current invite
  JoinedInApp --> VotingEnabled: Confirm fresh wallet admission
  JoinedInApp --> Left: Leave without active chain membership
  VotingEnabled --> Left: Confirm leave then reconcile API
  JoinedInApp --> Removed: Owner removes application guest
  VotingEnabled --> Removed: Owner confirms removal and API reconciles
  Removed --> RejoinAllowed: Owner explicitly allows return
  RejoinAllowed --> JoinedInApp: Join again with current invite
  Left --> JoinedInApp: Join again with current invite
```

This combines application and chain states: SQL status is `active`, `left` or `removed`; on-chain active/ban flags and nonce are separate. A joined guest can listen before activating wallet voting. The owner is already an on-chain member at creation and cannot use the guest leave operation. Leaving/removal invalidates old admissions, preserves old votes/refunds/caps, and does not automatically grant re-entry. Allowing rejoin still requires a new join and wallet activation.

## ST03 — Recorded Global Round and Settlement

```mermaid
stateDiagram-v2
  [*] --> VotingOpen
  VotingOpen --> VotingClosed: Target cutoff reached
  VotingClosed --> Finalized: Permissionless finalization transaction
  state Finalized {
    [*] --> PaymentsPending
    PaymentsPending --> PaymentsInProgress: Process bounded batch
    PaymentsInProgress --> PaymentsInProgress: More batches needed
    PaymentsInProgress --> PaymentsComplete: Every item settled
    PaymentsPending --> PaymentsComplete: No normal candidates
  }
```

This is the **recorded selection/payment lifecycle**, not an audio timeline. A finalized round has a scheduled start/end and may be future, playing or already ended when a late keeper records it. Money can settle before audio completes. During a keeper outage, read-only rotation can remain audible while recorded finalization is behind. Golden Vote's immediate uploader/platform shares do not wait for these normal payment states.

See [Activity](UML-Activity-Diagrams), [Scenarios](User-Scenarios-and-Acceptance), [Contract Classes](UML-Class-Diagram).
