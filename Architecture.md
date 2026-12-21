# Architecture and Data Responsibilities

**Baseline:** main `180b0a4`. RadioJuke is a web application using an EVM chain and ERC-20 JUKE. Its UI/API are not an independent payment authority.

```mermaid
flowchart LR
  User[Member or staff] --> Web[React and shared audio player]
  Web -->|Authentication and metadata| API[Django REST API]
  API --> DB[(Accounts, playlists and room directory)]
  Web -->|User-approved transaction| Wallet[MetaMask]
  Wallet --> RPC[Configured EVM RPC]
  Web -->|Read events and state| RPC
  API -->|Index and verify state| RPC
  RPC --> Global[CommunityJukebox and JUKE]
  RPC --> Local[LocalJukebox]
  Local -->|Registry and token interface| Global
  Keeper[External keeper caller] -->|Advance and settle| RPC
  API -->|Membership admission only| Signer[Dedicated admission signer]
  Signer -->|Wallet-bound permission via browser| Wallet
  Web --> Audio[Public external audio]
  Web -->|Drive audio ranges| Relay[Bounded Django Drive relay]
  Relay --> Drive[Public Google Drive audio]
```

## Component Contracts

| Component | Responsibility | Does not establish |
| --- | --- | --- |
| React | Common navigation/player, source validation, transaction intent/recovery, chain reads | A user's wallet balance or payment success without chain confirmation |
| MetaMask | Member-controlled signatures and transactions | Application directory membership |
| CommunityJukebox | JUKE, immutable song registration, global votes/delegation/Golden Vote, schedule and settlement | Availability or ownership rights of external recordings |
| LocalJukebox | Treasury creation fee, room rules, on-chain membership, local schedule and escrow | Secret/encrypted room media |
| Django | Authentication, private/shared playlist data, ordered index, hashed invitations, room access, staff metadata | A user deposit balance or a new web financial ledger |
| Platform treasury | Wallet receiving registration fees, Golden Vote platform shares and room creation fees | Room owner income, vote escrow or admission authority |
| Admission signer | Expiring room/member permission, bound to deployment scope and nonce | Spending JUKE or paying gas for members |
| Keeper | Periodic, gas-funded calls to permissionless finalization/settlement | Privileged ownership of the global selection |
| Audio source | Supplies playable bytes | Guaranteed lifetime availability |

The API song index is keyed by chain, contract, epoch and song ID. It can be rebuilt from the registry. Personal accounts/playlists and hashed invite membership cannot be rebuilt from public song events alone. Financial events are read from RPC; backend metadata must never override a confirmed payer or recipient.

## Money Paths

| Action | Route |
| --- | --- |
| Registration | Wallet → platform treasury, 10 JUKE |
| Individual listen | Listener → registered uploader, 1 JUKE |
| Global normal/delegated vote | Paying wallet → global escrow → uploader or paying wallet refund |
| Golden Vote | Paying wallet → uploader 1 JUKE and platform treasury 9 JUKE |
| Local creation | Owner → platform treasury, 100 JUKE |
| Local paid vote | Member → local escrow → uploader or original member refund |

Gas is a separate native-currency expense. An ERC-20 approval changes allowance and moves no JUKE itself. No application payment burns JUKE: every fee and share is a transfer, so total supply changes only through the test faucet. The local creation fee does not enter global voting escrow. Before a paid action, the web client checks that the deployed contract reports the current fee model (`supportsRevenueDistribution` and its price constants); free listening and reads do not depend on that check.

## Playback and Recovery

One shared dashboard player remains mounted across member sections. A running opened local room supplies its station; elsewhere the global schedule is used. A paid individual listen temporarily uses the individual player. Browser permission to play audio still requires a user gesture.

The schedule is chain-based. Read-only rotation continues through a delayed keeper, while finalization and money settlement still require transactions. The included keeper is restricted to the local Hardhat environment; a production keeper is an open operational deliverable, not a service already deployed.

See [Sequence Diagrams](UML-Sequence-Diagram), [Deployment](Deployment-and-Operations), [Data Model](Data-Model), [Security](Security-and-Limitations).
