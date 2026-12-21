# Activity Diagrams

**Baseline:** main `180b0a4`. These decision flows complement the message-oriented [Sequence Diagrams](UML-Sequence-Diagram).

## A01 — Global Selection and Settlement

```mermaid
flowchart TD
  Start([Target round voting is open]) --> Collect[Accept eligible normal and Golden Vote purchases]
  Collect --> Cutoff{15-second cutoff reached?}
  Cutoff -->|No| Collect
  Cutoff -->|Yes| Wait[Await permissionless finalization call]
  Wait --> Golden{Golden Vote reserved?}
  Golden -->|Yes| Pin[Put Golden song first]
  Golden -->|No| Rank[Rank normal candidates by count and first vote]
  Pin --> Rank
  Rank --> Pick[Take highest remaining candidates without duplicates]
  Pick --> Fill[Fill remaining places from rotation]
  Fill --> Fixed[Record three whole songs after previous scheduled end]
  Fixed --> Batch[Process bounded payment batch]
  Batch --> Selected{Normal voted song selected?}
  Selected -->|Yes| Pay[Pay registered uploader]
  Selected -->|No| Refund[Refund original paying wallets]
  Pay --> More{Unsettled items remain?}
  Refund --> More
  More -->|Yes| Batch
  More -->|No| End([Settlement complete])
```

Previous-round songs are rejected before purchase. Golden Vote transfers its 1 JUKE uploader share and 9 JUKE platform share at purchase; only its normal votes enter later normal settlement. Selection is not constrained by a ten-minute time budget. Ties follow candidate arrival, not playlist title or user identity. Audio timing and payment batches are independent: settlement can complete before the selected audio round ends.

## A02 — Payment Confirmation and Recovery

```mermaid
flowchart TD
  Start([Member requests wallet action]) --> Validate[Check linked wallet, deployment, current fee model for paid actions and explicit parameters]
  Validate --> Save[Persist action intent before submission]
  Save --> Hash{Saved transaction hash exists?}
  Hash -->|No| Wallet[Request wallet submission]
  Wallet --> Rejected{Member rejects before submission?}
  Rejected -->|Yes| Unsent[Keep or discard unsent intent without JUKE payment]
  Rejected -->|No| Persist[Persist returned hash]
  Persist --> Receipt[Read receipt and expected action]
  Hash -->|Yes| Receipt
  Receipt --> Pending{Receipt unavailable?}
  Pending -->|Yes| Retain[Keep hash and offer Check transaction]
  Retain --> Receipt
  Pending -->|No| Valid{Successful and matches saved intent?}
  Valid -->|No| Error[Report failure or mismatch without automatic repayment]
  Valid -->|Yes| Index{Room creation needs directory activation?}
  Index -->|Yes| Activate[Verify confirmed owner and creation key then activate]
  Activate --> Done[Clear confirmed intent and refresh views]
  Index -->|No| Done
  Done --> End([Show confirmed result])
```

A paid action on a contract with an older fee model stops at validation, before any wallet request; free reads are not blocked. An approval is its own wallet action and is not the actual room/vote payment. A rejected or reverted payment does not produce a partial JUKE charge; a mined revert can still cost native gas. A timeout alone is not evidence of transaction failure. Creation recovery discovers a paid room by its persistent request ID rather than charging again.

Requirements: 1.1.3.\*, 1.1.6.9–1.1.6.11, 1.2.2.\*, 1.2.4.\*.
