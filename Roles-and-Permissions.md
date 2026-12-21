# Roles and Permissions

**Baseline:** main `180b0a4`. There is one regular member model. Uploader, treasury recipient, owner and delegate describe a wallet/context; they are not subscription tiers or separate commercial accounts.

| Action | Visitor | Regular member | Room owner | Joined guest | Staff |
| --- | --- | --- | --- | --- | --- |
| View public shared playlist | Yes | Yes | Yes | Yes | Member UI redirects to admin |
| Register/login | Yes | Already signed in | Same member flow | Same member flow | Password login |
| Link wallet | Sign in first | Yes, ownership proof | Yes | Yes | Refused |
| Register audio / buy a listen / normal global votes | No | Matching wallet required | As member | As member | Member pages unavailable |
| Golden Vote | No | Own wallet, eligibility and cooldown | As member | As member | Member pages unavailable |
| Manage personal playlist/favorites | No | Own data | Own data | Own data | Not exposed in staff UI |
| Create local room | No | 100 JUKE fee | May create another room | As member | Refused by local API |
| Join by current invite | No | Yes | Already owner member | Yes unless removed/closed | Refused by local API |
| Read room metadata/live view | No | Only owned/joined rooms | Own room | Active membership | Refused by local API |
| Vote in local room | No | Must join and activate wallet | On-chain owner membership | On-chain admitted wallet | No application participation |
| Configure/start/pause/close room | No | Own room only | Yes | No | No application participation |
| Rotate invite / list/remove/allow members | No | Own room only | Yes | No | No application participation |
| Leave room | No | Guest membership | Owner must close instead | Yes | No |
| Read admin stats / demo control API | No | No | No | No | Yes |
| Finalize/process contract payouts | Any gas-funded chain caller | Yes | Yes | Yes | No special privilege is required by the contracts |

Application roles and blockchain access are distinct. Public contracts do not know Django's `is_staff` flag; chain actions are constrained by contract wallet rules. The app prevents staff wallet linking and protects all local APIs, including a previously linked account later promoted to staff. This is not a claim that every legacy/member endpoint rejects all possible staff-originated HTTP requests.

## Separate Authorities

- **Uploader wallet:** receives its registered song's income, even when played in someone else's room.
- **Treasury:** receives registration fees, Golden Vote platform shares and room creation fees. This is not the room owner's income, vote escrow or the admission signer.
- **Delegate:** can spend only the owner's approved normal-vote budget; cannot use that authorization for Golden Vote or arbitrary token transfer.
- **Admission signer:** grants expiring local voting membership. It does not sign payments for users.
- **Keeper:** sends permissionless scheduling/settlement transactions and pays their gas.
- **Staff monitor:** reads aggregate data and controls the local demo-bot pause flag when explicitly configured. It cannot reverse a confirmed contract transaction.

Private playlists and room directories are checked by the backend. Contract controls separately verify owner/member permissions. Possessing an invite is sufficient for application joining, so invite holders can forward it. Invite rotation blocks new use of the old code without removing current members.

See [Use Cases](UML-Use-Case-Diagram), [Member States](UML-State-Diagrams), [Security](Security-and-Limitations).
