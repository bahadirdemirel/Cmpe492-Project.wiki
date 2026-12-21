<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/bahadirdemirel/Cmpe492-Project/assets/home-banner.png" alt="RadioJuke banner: the community picks every round, with Golden Vote, JUKE voting, delegated voting, local rooms and uploader payments" width="720">
</p>

# RadioJuke Project Wiki

RadioJuke is a shared music platform where members register public audio links, pay uploaders for individual listening, and use ERC-20 JUKE votes to influence synchronized broadcasts. The current delivery focus is the web application. A mobile prototype remains in the repository; the current web features have not been ported or accepted on mobile.

**Documentation baseline:** [main `180b0a4`](https://github.com/bahadirdemirel/Cmpe492-Project/commit/180b0a4df36add7c86630008b1a6ee354a3e157b), 21 December 2026, after PRs #5–#11. [Requirements 2.1](Requirements) describes the current agreed rules; [Roadmap](Milestones-Roadmap) separates implemented features from remaining acceptance and deployment work.

## Current Product

- **Global jukebox:** three whole songs per round, paid normal/batch/delegated votes, uploader payouts and excluded-vote refunds. Previous-round songs cannot repeat immediately.
- **Golden Vote:** one priority song per target global round; 10 JUKE split into 1 to its uploader and 9 to the platform treasury, with a one-round wallet cooldown.
- **Whole-JUKE payments:** registration 10 JUKE and room creation 100 JUKE go to the platform treasury; a listen (1 JUKE) goes to the uploader; votes cost 1 JUKE each. No application payment burns JUKE.
- **Local jukebox:** a one-time 100 JUKE room fee, invite code/link access, owner-managed playlist/rules and membership, independent live rounds and settlement.
- **Personal library:** URL/Suno-associated/Drive sources, paid individual listening, favorites, ordered shareable playlists and vote drafts.
- **History and monitoring:** personal Vote History and wallet activity, plus a separate staff panel with global/local event monitoring and optional demo controls.

User payments originate in wallets. Django stores application metadata, not user spending balances. Audio remains on public external sources. See [Architecture](Architecture), [Roles](Roles-and-Permissions) and [Security and Limitations](Security-and-Limitations) for the boundaries.

## Requirements and User Flows

| Document | Purpose |
| --- | --- |
| [Requirements](Requirements) | Numbered functional/non-functional scope, parameters and deferred decisions |
| [User Scenarios and Acceptance](User-Scenarios-and-Acceptance) | Ten step-by-step scenarios, including five-account voting and local membership |
| [Requirements Traceability](Requirements-Traceability) | Requirement groups linked to goals, designs, scenarios and test evidence |
| [Roles and Permissions](Roles-and-Permissions) | Visitor, member, contextual owner and staff boundaries |
| [Glossary](Glossary) | Product, wallet, scheduling and settlement terminology |

## Design and Implementation References

| Document | Contents |
| --- | --- |
| [Use Case](UML-Use-Case-Diagram) | Three UML views and UC-01–UC-13 goal catalogue |
| [Class](UML-Class-Diagram) | Backend models and contract relationships |
| [Sequence](UML-Sequence-Diagram) | Eleven authentication, payment, voting, room and recovery flows |
| [Architecture](Architecture) | Components, authority and JUKE paths |
| [Data Model](Data-Model) | ERD, persisted metadata and chain scoping |
| [Activity](UML-Activity-Diagrams) | Selection/settlement and interrupted-payment recovery |
| [State](UML-State-Diagrams) | Room lifecycle, guest access and recorded global rounds |
| [Deployment and Operations](Deployment-and-Operations) | Current demo topology, configuration and proposed production topology |
| [API and Contract Reference](API-and-Contract-Reference) | Active endpoints, contract interfaces and legacy boundaries |

## Validation and Delivery

[Test Plan](Test-Plan) defines the verification layers. [Test Report](Test-Report) records **224 passing automated tests** and the successful merged-main CI run. Full acceptance on the newest deployment, the whole-JUKE payments and Golden Vote through MetaMask, a real 24-hour soak and production operational checks remain pending. These are separate from the existing automated results.

The [Roadmap](Milestones-Roadmap) records those remaining gates. Numerical service targets, production infrastructure and operational owners still need team decisions.

## Project and Team Resources

- [Source repository](https://github.com/bahadirdemirel/Cmpe492-Project)
- [Official project brief](https://github.com/bouncmpe/capstone/issues/38)
- [Pull requests](https://github.com/bahadirdemirel/Cmpe492-Project/pulls) and [CI runs](https://github.com/bahadirdemirel/Cmpe492-Project/actions)
- [Repository contributors](https://github.com/bahadirdemirel/Cmpe492-Project/graphs/contributors)

**Team:** Mete Damar and Bahadır Demirel (Boğaziçi University, CMPE 492). The advisor's name and operational responsibilities will be added when confirmed.
