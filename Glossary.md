# Glossary

Terms are scoped to the current web product at main `180b0a4`.

| Term | Meaning |
| --- | --- |
| Admission | Expiring, wallet-bound permission to activate local voting membership; not a payment authorization |
| API song ID | Database identifier used by favorites/playlists; different from an on-chain song ID |
| Approval | ERC-20 allowance given to a spender, used for local fees/votes; moves no JUKE on its own |
| Atomic draft | A multi-song vote purchase that either entirely succeeds or entirely reverts |
| Batch | Bounded grouping of purchases or settlement work; it does not imply multiple identical payments |
| Broadcast | Chain-scheduled live timeline; a listener's pause affects that browser only |
| Candidate | A song receiving normal votes for a target round |
| Chain ID | Network identifier; insufficient alone to distinguish two reset local chains |
| Contract address | Deployed contract identity within a chain; used together with epoch for index scope |
| Delegate | Wallet authorized to buy normal global votes from an owner's capped JUKE budget |
| Deployment epoch | Contract starting timestamp identifying deployment scope alongside network/address |
| Escrow | Normal vote funds held on-chain until selected payment or excluded refund |
| Faucet | Local test-token minting mechanism; not a production business/token-acquisition model |
| Finalization | Recording a selected lineup and its scheduled times on-chain |
| Gas | Native blockchain execution fee; distinct from JUKE and not refunded by the vote-refund mechanism |
| Global round | Exactly three whole songs with length equal to their total duration |
| Golden Vote | One priority purchase per global target round: first position for 10 JUKE, 1 JUKE to the uploader and 9 JUKE to the platform treasury |
| Invite | Current code/link used to join an application local-room directory; stored as a digest |
| JUKE | ERC-20 platform/test token with 18 decimals; application prices are whole JUKE and no application payment burns it; not native Bitcoin |
| Keeper | External gas-funded caller of permissionless advance/finalization/settlement functions |
| Local room | Owner-configured, invite-based independent station paid for once with 100 JUKE |
| Member | Regular authenticated participant; room owner/uploader are contextual roles |
| Nonce | Version/use counter invalidating old wallet challenges or local admission permissions |
| Platform income | JUKE received by the treasury: registration fees, Golden Vote platform shares and room creation fees |
| Payer | Wallet actually charged JUKE, which can differ from the transaction sender in delegated voting |
| Playlist | Backend-owned ordered song collection; not the on-chain rotation line |
| Receipt | Mined transaction result used to verify sender, target, action, parameters and emitted events |
| Refund | Return of excluded/cancelled normal vote JUKE to the original payer; excludes native gas |
| Rotation line | On-chain ordered fallback songs filling unvoted places; selected songs move to its end |
| Session / generation | Local configuration/run version preserving its original votes, prices and settlement |
| Staff | Monitoring account with admin APIs/demo control, without member wallet/local participation in the app |
| Treasury | Platform wallet set at deployment; receives registration fees, Golden Vote platform shares and local room fees; separate from vote escrow and signer |
| Uploader | Wallet registering a song and receiving its individual-listen and selected-vote income |
| Voting target | Explicit round (and local session) for which a vote executes; not necessarily the currently audible round |

See [Requirements](Requirements), [Architecture](Architecture), [Roles](Roles-and-Permissions), [State Diagrams](UML-State-Diagrams).
