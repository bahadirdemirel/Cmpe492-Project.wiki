# UML Use Case Diagrams

**Baseline:** Requirements 2.1 / main `180b0a4`. The ellipses are user goals inside the RadioJuke boundary; external actors stay outside. Owner and uploader are roles of a regular member, not additional account types. Staff is a separate monitoring role.

## 1. System Overview

![RadioJuke UML use case overview with member roles, visitors, staff and keeper](https://raw.githubusercontent.com/wiki/bahadirdemirel/Cmpe492-Project/assets/use-case-overview.svg)

## 2. Paid Actions

![Paid-action use cases and mandatory wallet confirmation](https://raw.githubusercontent.com/wiki/bahadirdemirel/Cmpe492-Project/assets/use-case-payments.svg)

`include` means a required part of the successful use case. Golden Vote and normal voting are distinct goals: Golden Vote has no delegation and does not increase normal vote counts. Approving local JUKE spending and making the actual payment are distinct transactions.

## 3. Local Room Roles

![Local room member and owner use cases](https://raw.githubusercontent.com/wiki/bahadirdemirel/Cmpe492-Project/assets/use-case-local.svg)

An invite grants application membership; voting additionally requires the linked wallet's on-chain admission. A room owner cannot redirect song income to themselves. Selected votes pay the registered uploader. Room privacy is application access control, not encrypted media.

## Use Case Catalogue

| ID | Goal | Primary actor | Requirements |
| --- | --- | --- | --- |
| UC-01 | Register / authenticate / link wallet | Visitor / member | 1.1.2.\*, 1.1.3.\* |
| UC-02 | Register linked audio | Member acting as uploader | 1.1.4.\*, 1.2.1.6 |
| UC-03 | Buy individual playback | Member | 1.1.5.\* |
| UC-04 | Manage favorites and ordered/shared playlists | Member | 1.1.6.1–1.1.6.8 |
| UC-05 | Buy normal or atomic draft votes | Member | 1.1.6.9–1.1.7.7 |
| UC-06 | Grant/revoke or use voting delegation | Owner of funds / delegate | 1.1.8.\* |
| UC-07 | Buy the round's Golden Vote | Member paying from own wallet | 1.1.11.\* |
| UC-08 | Join/synchronize a live station | Member | 1.1.9.\*, 1.1.12.7 |
| UC-09 | Create/configure/control a local room | Member (creating it makes them the room owner) | 1.1.12.1–1.1.12.4, 1.1.12.10–1.1.12.16 |
| UC-10 | Join a room, activate voting, vote or leave | Invited member | 1.1.12.5–1.1.12.15 |
| UC-11 | Inspect personal votes, payments and income | Member | 1.1.10.\* |
| UC-12 | Monitor activity / control demo bots | Staff | 1.1.13.\* |
| UC-13 | Advance rounds / settle payments | Keeper or any transaction caller | 1.2.3.\*, 1.2.4.\* |

**Staff boundary:** the application does not expose member pages/wallet linking/local participation to staff. The monitoring API cannot reverse blockchain payments, alter contract votes or spend user wallets. The demo-bot switch controls only the explicitly configured local demo process.

Editable Graphviz sources: [overview](https://raw.githubusercontent.com/wiki/bahadirdemirel/Cmpe492-Project/assets/use-case-overview.dot), [payments](https://raw.githubusercontent.com/wiki/bahadirdemirel/Cmpe492-Project/assets/use-case-payments.dot), [local roles](https://raw.githubusercontent.com/wiki/bahadirdemirel/Cmpe492-Project/assets/use-case-local.dot). Graphviz renders standard UML actors/use-case ellipses here; the following class/sequence pages use Mermaid.

See [Roles](Roles-and-Permissions), [Scenarios](User-Scenarios-and-Acceptance), [Traceability](Requirements-Traceability).
