# User Scenarios and Acceptance

**Baseline:** main `180b0a4` / Requirements 2.1. These are repeatable acceptance procedures, not a declaration that every manual step has passed. See [Test Report](Test-Report) for evidence status.

Use the current launcher's five local members, `demo1`–`demo5`, with their matching Hardhat wallets #1–#5. Keep the admin in a separate browser/profile. Separate normal tabs do not provide independent application sessions or independent selected MetaMask accounts. Pause demo bots before comparing exact manual vote outcomes; start global manual comparisons from target round 3 or later because the launcher's round-2 script is separate from the bot pause flag. Record chain/contract/epoch, session/round, before/after balances and transaction hashes. Native gas is separate.

## SC-01 — Account and Wallet Ownership

**Actor/goal:** a new member signs in and connects their own wallet.

1. Register and sign in by password; then link the selected wallet through the ownership challenge.
2. Log out and sign in through that linked wallet. The original account should return.
3. Switch MetaMask to a different account or another RPC using the same chain ID. Payment controls should explain the mismatch and stay disabled.
4. Expired/reused challenges must be rejected. The server must never request private keys/recovery phrases.

**Pass:** correct account restored, valid ownership required, mismatched deployment cannot authorize application payments. Requirements: 1.1.2.\*, 1.1.3.3–1.1.3.5, 2.2.2.

## SC-02 — Register and Pay for Audio

**Actor/goal:** demo1 registers externally hosted audio; demo2 buys a listen.

1. Supply a playable public URL, metadata and a duration in 15–300 seconds. For Suno, also retain the canonical source; the source page alone is not an audio URL.
2. Confirm registration: demo1 pays 10 JUKE, the platform treasury receives 10 JUKE, total supply is unchanged and the song appears under its uploader wallet.
3. As demo2, buy one listen. Verify a 1 JUKE transfer directly to demo1 and playback after confirmation.
4. Reject a wallet request and test an inaccessible URL. Neither should create a successful registration/listen. A mined contract revert can still cost gas.

**Pass:** one registration fee to the treasury, correct uploader, exact direct listening payment, no burn, no new server audio upload/spending balance. Requirements: 1.1.4.\*, 1.1.5.\*, 1.2.1.6, 1.2.5.1–1.2.5.4.

## SC-03 — Five-Member Global Selection and Refund

**Actors:** demo1 observes/hosts the demo; demo2–demo5 purchase votes.

1. At a new global voting window choose four eligible songs A/B/C/D that are not in the preceding selection. Ensure no Golden Vote or bot changes the target round.
2. demo2 buys 10 votes for A, demo3 buys 7 for B, demo4 buys 5 for C, demo5 buys 3 for D.
3. Record the target round. After cutoff/finalization, A/B/C should play in order. The round lasts the sum of those songs' durations, not ten minutes.
4. Selected normal votes pay uploaders 22 JUKE total; demo5 receives its 3 JUKE back. Check receipts because voters may also earn uploader income.
5. A previous-round song must not be purchasable for the target. Reprocessing settlement must not pay twice.

**Pass:** correct three songs, exact payouts/refund and unchanged payer identity. Requirements: 1.1.7.\*, 1.1.9.6, 1.2.3.\*, 1.2.4.1–1.2.4.5.

## SC-04 — Atomic Draft, Delegation and History

1. demo2 creates a favorite draft with 2 and 3 votes on eligible songs. Reload; payer, target and total 5 JUKE should persist.
2. Submit once: both songs should succeed in one transaction. One invalid row must revert the whole draft; a stale target must require review.
3. demo2 authorizes demo3 for 5 normal votes per round. A 3+3 draft must fail; 3+2 can succeed, charged to demo2 with gas paid by demo3.
4. Revoke/change the mandate; its consumed budget must remain consumed for that round.
5. In both accounts' Vote History, each delegated batch song should appear once with the correct payer/delegate. Refunds return to demo2. Votes paid for someone else must not inflate demo3's own-spending total.

**Pass:** no partial draft purchase, no repeated payment on receipt check, exact mandate/cost attribution and no duplicate history rows. Requirements: 1.1.6.9–1.1.8.7, 1.1.10.4–1.1.10.5, 1.2.4.6–1.2.4.7.

## SC-05 — Golden Vote

**Pending manual MetaMask acceptance on the newest deployment.** Before buying, check that the app shows the 10 JUKE price (1 to the uploader, 9 to the platform); MetaMask itself shows only the contract call and gas.

1. Use a Golden-capable contract and an eligible song uploaded by a different wallet. The caller must hold at least 10 JUKE plus enough native gas.
2. Buy the round's Golden Vote. Verify caller -10 JUKE, uploader +1 JUKE, platform treasury +9 JUKE and unchanged total supply.
3. Give other eligible songs more normal votes. The Golden song should still occupy first place, with only the remaining two places determined by normal ranking/rotation.
4. A second wallet's Golden purchase for that round must fail without another JUKE charge. An owner using it for N must skip N+1 and may buy again from N+2.
5. Confirm no delegation is available and normal votes on the Golden song are settled normally. The staff panel and wallet history must show the two Golden transfers (uploader and platform share) once each; Platform Income rises by 9 JUKE.

Requirements: 1.1.11.\*, 1.2.3.2, 1.2.5.6.

## SC-06 — Ordered Playlists and Sharing

1. Reorder an owned playlist, reload and inspect the shared page. The saved order should match.
2. Attempt a stale/partial/duplicate reorder or another account's edit; the API must reject it.
3. View a public playlist signed out, sign in and return to it. Change it to private and verify public access ends.
4. Import an owned playlist into a paused local room; preserve its order when saving room rules.

Requirements: 1.1.6.1–1.1.6.8, 1.2.2.7.

## SC-07 — Local Creation and Invite Access

1. demo1 creates a room. Approval alone moves no JUKE; actual creation transfers 100 JUKE to the configured treasury.
2. Reload after confirmation before directory activation. Recover the same creation request without paying again.
3. demo2 cannot open the room by UUID alone. Join with its invite, then activate the linked wallet's voting admission. Joining/listening has no JUKE fee; activation costs native gas only.
4. Rotate the invite. A new guest cannot use the old code, while existing members remain joined.
5. Guests cannot change the owner's rules, invites or room lifecycle.

Requirements: 1.1.3.7, 1.1.12.1–1.1.12.9, 1.2.4.8–1.2.4.9.

## SC-08 — Local Votes and Original-Price Refunds

1. Configure 3 tracks/round, 1 JUKE/vote, cap 100 and repeats off, using the ten demo songs. Start the room. This leaves at least four eligible choices after excluding the preceding three-song selection.
2. Joined/admitted demo2–demo5 buy 10/7/5/3 votes on four eligible songs. Verify the top three and excluded 3 JUKE refund, independently of global votes. A fractional price such as 1.5 must be rejected; 0 means free voting.
3. With new pending votes, pause and change the price. Restart into a new session without another room fee.
4. Settle the old session. Pending unselected votes refund at their original price; finalized selections retain their uploader payouts.
5. Close permanently. New joining/voting fails but outstanding payments/refunds remain processable.

Requirements: 1.1.12.3–1.1.12.4, 1.1.12.9–1.1.12.12, 1.1.12.16.

## SC-09 — Remove, Allow, Leave and Rejoin

1. demo2 purchases local votes; demo1 removes demo2 and confirms the required on-chain action/API reconciliation.
2. Access and fresh voting permission must end; old invites/admissions must not re-enable it.
3. demo1 explicitly allows return. demo2 uses the current invite and a fresh wallet admission.
4. Previous purchases still consume the same round's cap. Old vote/refund rights remain recorded.
5. demo2 leaves and rejoins voluntarily. A pending cancellation refund must still reach the original paying wallet.

Requirements: 1.1.12.13–1.1.12.15, 1.2.4.6, 1.2.4.9.

## SC-10 — Shared Player, Staff and Recovery

1. Join global audio, then navigate among Live, Local directory and Transactions. Audio should continue in the shared player; entering a running room supplies its local station, leaving it returns to global.
2. Observe the staff panel separately. Regular accounts must be refused by staff APIs; staff must be redirected away from member pages and refused by local APIs/wallet linking.
3. Check room fee/vote/payout/refund labels and that local money does not inflate global round totals.
4. Compare rooms with colliding on-chain IDs from other networks/epochs; only the current scope may supply names.
5. Simulate temporary local discovery failure in the isolated test environment. Global data remains, and local history backfills without duplicates after recovery.
6. Distinguish table Pause from Demo Users Pause. The first freezes presentation; the second stops new scripted bot activity, not the broadcast/keeper or already submitted transactions.

Requirements: 1.1.9.7–1.1.9.8, 1.1.10.\*, 1.1.13.\*, 2.7.\*.

Keep test outcomes, deployment identifiers, receipts and unresolved manual items in [Test Report](Test-Report). The code-oriented [combined guide](https://github.com/bahadirdemirel/Cmpe492-Project/blob/180b0a4df36add7c86630008b1a6ee354a3e157b/docs/COMBINED-FEATURE-TESTS.md) provides additional procedures, and the [payment acceptance guide](https://github.com/bahadirdemirel/Cmpe492-Project/blob/180b0a4df36add7c86630008b1a6ee354a3e157b/docs/PAYMENT-TESTS.md) gives step-by-step whole-JUKE checks with expected balance changes. Both were updated to the current prices in PR #11; where wording differs, the wiki rules take precedence for this baseline.
