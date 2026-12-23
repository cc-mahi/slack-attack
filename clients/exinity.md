---
slug: exinity
aliases: []
refs:
  vibepulse: ../VibePulse/.claude/clients/exinity.yaml
  billing: ../MahiProduct/data/billing/clients.json     # entry: exinity
  hosts: ../MahiProduct/data/client-hosts.json          # entry: exinity
  wiki: ../MahiProduct/wiki/clients/exinity.md
channels:
  internal-exinity: C040V9LNKT5
  mahi-exinity: C0456LSHQQK
contacts:
  - {name: "Marianna Konstantinidi", role: "head of trading (MK)", confidence: low}
  - {name: "Matthew Ayub (Matt A)", role: "trading lead — books, hedging, alerting", confidence: low}
  - {name: "Daniel Kurra", role: "trading ops — pricing channels, hedger config", confidence: low}
  - {name: "Mukhammad Khamidov", role: "trading ops — insti pricing, rejects, position recs", confidence: low}
  - {name: "Louie Davidson", role: "ops — order traces, LP test trades", confidence: low}
  - {name: "Christian Lee", role: "ops — book/position investigations", confidence: low}
  - {name: "Samuel Ewebiyi", role: "ops — alerts, PnL checks, position recs", confidence: low}
  - {name: "Corey Pritchard", role: "pricing config / backtests (joined channel 2026-09-02)", confidence: low}
  - {name: "Keshav Woottum", role: "ops — yield simulations, reporting", confidence: low}
  - {name: "George Moore", role: "ops — LP test-trade liaison, sim data", confidence: low}
  - {name: "Justin", role: "Exinity exec — CFD licence / commercial", confidence: low}
last_catchup: 2026-12-23T08:12:20Z
status: active
---

## Now
Exinity gave notice on their contract (Andrew, 2026-12-21 10:15Z, right after the 10:00 year-review call with CEO Chafic Badr). Will pasted call notes at 13:29Z: the vendor contract termination is an internalise-technology decision, commercial alternatives were rejected on strategic autonomy not cost, and Chafic stayed open to a slimmed-down pricing/execution engagement. The notes name "Active Trader" throughout; notice period and end date not stated (7th Addendum: 12 months, CFD addendum 3 months).
A-book gold break (1,128 oz, ~$4.1m, -$250k since 1 Nov) still awaits Exinity's Monday fix; manual trades outside Compass or on the A tree remain open. 12-21 watch routine flagged EXINITY_CONNECT_WAGYU NDXUSD fills on own price $1.4/M worse than shown; awaiting "intended" reply.
2026-12-19 reboot dropped fixOrders2 and two Insti distribution processes again (admin-1 hazelcast member); Compass 26.4 change record outcome unseen. XBT/ROUTE28, inventory-breach alerts, Centroid FOK, STRDPARTNER RCA still open.

## Streams

### xaufut-equiv-position — XAUFut shows spot-sized volume on Overview page
status: open · since: 2026-12-23 · last: 2026-12-23
State: Mukhammad asked why XAUFut positions show the same volume as spot XAU on the Overview page. Shyam explained the Equivalent Position table repeats the book's total gold exposure on every gold instrument, so it is one exposure, not real futures; B Clients is short about 9,000 oz, only 68 oz in XAUFUT-G. David Cooney added (08:07-08:10Z) that high spot/futures correlation induces the equivalent futures position and the real position is in the book hierarchy.
Next: none unless Exinity follows up.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1798004443836539 https://mahifx.slack.com/archives/C0456LSHQQK/p1798013419770379

### contract-notice — Exinity gave notice on the Mahi contract
status: open · since: 2026-12-21 · last: 2026-12-21
State: Andrew posted "Exinity have given notice on their contract" at 10:15Z on 2026-12-21, after the 10:00 year-review call. Will's 13:29Z paste of call notes says the vendor contract was terminated as part of a multi-year move to in-house technology (Chafic Badr), Andrew offered free prop-firm licences and bridge usage plus the network-insight argument, Exinity declined on strategic autonomy rather than cost, and Chafic is open to later talks on a slimmed-down pricing/execution engagement. The notes call the client "Active Trader" and quote a link to the 12-01 thread, so the pasted source and exact scope (whole contract vs CFD addendum) are unconfirmed. Notice date, end date and who served it are not stated; per Nicole (12-01) the 7th Addendum gives 12 months' notice, the CFD addendum 3 months.
Next: Mahi (Andrew/Will/Nicole) to confirm scope, notice date and wind-down timeline; decide whether to pursue the slimmed-down engagement.
Refs: https://mahifx.slack.com/archives/C040V9LNKT5/p1797848137427829 https://mahifx.slack.com/archives/C040V9LNKT5/p1797859747481479 https://mahifx.slack.com/archives/C040V9LNKT5/p1796155945926679

### wagyu-ndx-fill-price — NDXUSD on WAGYU shown pool price, filled on own price
status: open · since: 2026-12-21 · last: 2026-12-21
State: Internal. The change-verification routine reports EXINITY_CONNECT_WAGYU is shown the LDN LP pool price for NDXUSD but all 44 NDXUSD fills (05:51-12:18Z, 12-21) filled on CLIENT_PRICE_LDN, $1.4/M worse for the client than shown (client experience); 13 more index instruments are set the same way and untraded. No edit seen, so possibly always so. Nothing changed; routine stops if someone replies "intended" with the reason in its #internal-trading-operations thread.
Next: Kate to say whether intended or fix the price setting.
Refs: https://mahifx.slack.com/archives/C040V9LNKT5/p1797864412067509 https://mahifx.slack.com/archives/C0A2K4TH090/p1797864400052269

### manual-trades-bookings — Exinity manual trades breaking books or bypassing Compass
status: open · since: 2026-12-17 · last: 2026-12-21
State: On 2026-12-16 11:21Z two manual orders from A External Wash (30k USDCHF at DB, 10k GBPCHF at Jane Street) left open longs with no client side; Nathan and Rory told Samuel (12-18) they must be closed or their offsetting client positions identified; Samuel (12-20) said Exinity will check. On 12-17 Louie found no gold-futures orders for a week; Rory saw only two just-actioned manual trades and asked whether Exinity's orders reach Compass. On 12-21 02:24Z Shyam queried two Velocity (VEL000819) futures fills (XAUFUT-G, SPXFUT-H) not from Compass; Samuel confirmed they were Exinity's, not placed in Compass. Kate agrees manual hedges should move out of the A book tree; Andrew advises booking them to a party outside the normal risk tree (or a B-book manual book) so hedger switch-ons and PnL do not distort.
Next: Samuel to explain the two CHF trades; Kate to raise moving manual hedges out of the A tree and the reasons for manual trades and futures flow outside Compass.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1797560836265079 https://mahifx.slack.com/archives/C0456LSHQQK/p1797524958704159 https://mahifx.slack.com/archives/C040V9LNKT5/p1797525862945749 https://mahifx.slack.com/archives/C0456LSHQQK/p1797820361370209

### weekend-ops-reliability — Weekend restarts, FIX session windows, hedger recovery
status: open · since: 2026-08-17 · last: 2026-12-19
State: On 2026-12-19 after the reboot trading-2 fixOrders2 (config read timed out), clientDistributionInsti3 and clientDistributionInsti7 (duplicate instrument IDs while the cluster changed) exited at 09:08-09:09Z; the admin-1 hazelcast member (restAdminServer1) struggled from ~09:02 and was dropped at 09:08:48, the same cause as 12-05. Noel restarted all three. The 12-05 Compass 26.4 release (CHG-2612-MM20) was marked Failed on 12-06 with a fix-or-rollback deadline of 12-07 15:30Z; the outcome is not seen. Also 11-14 gateway start failure; 10-17 hedgers down ~2.5h (P2 RCA open).
Next: Mahi to fix the hazelcast member instability on admin-1 (heap above 2 GB on trading-2 hazelcastNode, MySQL connection counts), the gateway start failure, and the CHG-2612-MM20 outcome; Daniel/Kate to revisit weekend support when weekend crypto starts.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1786976101361259 https://mahifx.slack.com/archives/C040V9LNKT5/p1796468187312479 https://mahifx.slack.com/archives/C040V9LNKT5/p1796400491420529 https://mahifx.slack.com/archives/C040V9LNKT5/p1797678447728489

### qbr-planning — Exinity QBR scheduling, value-add report and contract read
status: open · since: 2026-11-25 · last: 2026-12-18
State: Internal only. Will wants an in-person QBR to show why Exinity underperforms the network; Andrew reads Exinity as cagey, maybe dialling Mahi down. The 7th Addendum (2025-03-28) allows termination for convenience on 12 months' notice (CFD addendum 3 months). Bonnie reported on 12-17 that Chafic Badr, Exinity's CEO, accepted the Monday 2026-12-21 meeting, and Andrew merged his edits to Kate's December 2026 review microsite and approved it going to Nick and Chafic. Kate sent it on 12-17 to Chafic and Nicholas with analytics@ copied as the year-review email; it carried the November value-add, so the overdue-report sweep was wrong and the ledger was updated by hand (12-18). Kate cites B-book skew PnL ~$11.5M YTD. Andrew's pre-call priority was the gold break (xau-book-realignment).
Next: 12-21 call held; Exinity then gave notice (see contract-notice); Kate to propose skew changes to Daniel; answer Andrew on monthly value-adds.
Refs: https://mahifx.slack.com/archives/C040V9LNKT5/p1795601758993329 https://mahifx.slack.com/archives/C040V9LNKT5/p1797501641099669 https://mahifx.slack.com/archives/C040V9LNKT5/p1797526166698719 https://mahifx.slack.com/archives/C040V9LNKT5/p1797587757400739

### xau-book-realignment — A-book XAU break: A House flat, Clients Net 1,128 oz
status: open · since: 2026-09-25 · last: 2026-12-18
State: Reopened 2026-12-17. Compass shows the A book long 1,128 oz gold (~$4.1m), down ~$250k since 1 Nov, unmoved since 24 Oct. Andrew (CEO call Monday) asked Kate, Rory and Nathan to verify tonight whether it is real. Kate: Exinity had said not to read risk or PnL off this book (mix of A clients and manual hedges); Matt's 13 Nov chase was handled in a separate group chat. Rory: client 212102179 was short 1,000 oz in A on 7 Sep, moved to B on 8-9 Sep; the UBS buy of 1,000 oz closed its hedge, but the matching -1,000 on DISTRIBUTION_LDN was booked on A House not CLIENTS, plus -128 oz of older differences. Nothing adjusted until Exinity answers 4 questions and sends per-LP A-book XAU and client positions at one EOD. 12-18 Matt, via Rory: his check shows the client's exposure flat, probably mis-booked; "let's fix Monday"; he will rec the A book. Rory chased 12-18; Kate agreed manual hedges belong outside the A tree.
Next: Exinity (Matt) to send the per-LP and client positions; Mahi (Rory) to compare with Compass, then book an adjustment with CLIENTS as source of truth and settle how the $250k PnL is corrected; check arbHedger1/hybridHedger1 stay off the book during any adjustment.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1790555345540849 https://mahifx.slack.com/archives/C040V9LNKT5/p1797524323776929 https://mahifx.slack.com/archives/C0456LSHQQK/p1797527552153939 https://mahifx.slack.com/archives/C040V9LNKT5/p1797615628081209

### wedbush-lp-migration — Hidden Road to Wedbush LPs, IOC/top-up mechanics
status: open · since: 2026-08-05 · last: 2026-12-18
State: Wedbush LPs take no FOK/market orders; STP clients top up with IOC Limits (live 08-20). On 2026-12-18 Daniel asked to disable the UBS_FA_WB connection (no longer used); Rory agreed. Matt relayed Reactive saying the Jane Street FA streams are set up and ready for testing; Rory will pass it on. A 2026-09-17 top-up left a 200oz residual on LIQUIDITY_POOL_LDN, unresolved; Allow Top-Up is No on EXINITY_CONNECT_CHUCK.
Next: Rory to disable UBS_FA_WB and arrange Jane Street FA testing; Exinity to book/move the 200oz residual and decide top-up on Chuck (see centroid-fok-conformance).
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1787146976800389 https://mahifx.slack.com/archives/C0456LSHQQK/p1793365009754819 https://mahifx.slack.com/archives/C0456LSHQQK/p1797586086755929 https://mahifx.slack.com/archives/C0456LSHQQK/p1797589420948469

### avaxusd-fill-price — AVAXUSD fill below R28's bid queried
status: open · since: 2026-12-16 · last: 2026-12-16
State: Louie asked why an MT4 client was filled at 5.7280 on AVAXUSD when he could not see that price on R28. Shyam: the fill was on Mahi's own published retail price (bid 5.73 for the first 400 AVAX, 5.72 for the next level, 500 averaged 5.7280); R28's bid was 5.738, and Mahi's AVAXUSD ticks in 1 cent steps against R28's 0.1 cent. Mahi is looking at finer price steps and more size at best price.
Next: Exinity (Louie) to say how many AVAXUSD decimals its platform supports and wants priced, and whether top-of-book size should rise from 400 to 1000.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1797456842363099 https://mahifx.slack.com/archives/C0456LSHQQK/p1797462597564389

### futures-oil-silver — Exinity asks about adding oil and silver futures
status: open · since: 2026-11-12 · last: 2026-12-15
State: Corey asked on 2026-11-12 whether oil and silver futures are planned. Rory said Mahi would scope it (futures need a new book structure) and asked how Exinity will risk-manage them; no reply yet. 2026-12-15 Rory ran an infra deploy adding futures hedgers to trading-1 (internal; link to this ask not stated).
Next: Corey to say how Exinity plans to risk-manage the futures; Mahi to scope the book structure.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1794492374298919 https://mahifx.slack.com/archives/C040V9LNKT5/p1797333978214049

### order-reject-queries — Reject and fill investigations
status: open · since: 2026-09-21 · last: 2026-12-09
State: 2026-12-09: after the UBS freeze, Rory bounced pricer1/2 and removed UBS from referencePrice and BMSL at Daniel's request. 12-08 Louie asked what UBS's "liquidity temporarily unavailable" cancel meant; Nathan: UBS's own cancel reason; its EURUSD quote froze 17:24:45-17:33:14Z while still sent, looked best offer, UBS cancelled all orders, hedger filled on Jane Street 17:31Z (answered). On 2026-11-18 Samuel asked why API_111000021 gets cancels on XAU; Nathan found they are limit IoC XAUUSD buys of 950oz at Mahi's top-of-book offer with only ~100oz available, so they cancel with LIQUIDITY_VIOLATION while same-size market orders fill. Mahi holds no pending TP/SL.
Next: Christian to say what he needs from the FIX logs; Exinity to check its bridge retry behaviour.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1790857668546679 https://mahifx.slack.com/archives/C0456LSHQQK/p1794981508143979 https://mahifx.slack.com/archives/C040V9LNKT5/p1796822264958689

### route28-hybrid-hedger — ROUTE28 sessions failing logon, XBT risk unhedged
status: open · since: 2026-12-04 · last: 2026-12-04
State: On 2026-12-04 ~06:13Z Mukhammad reported DK inventory (Hybrid CFD House) holding over 1.2m XBT against a ~$360k hedge-out limit. Nathan found an override restricts hybridHedgerCFD1 to ROUTE28 for XBTUSD and the ROUTE28 sessions failed to log on (TLS handshake closed). At 12:16Z Matt relayed R28's answer: connect over plain TCP, sender comp IDs ExinityCCTkrR28MD1 and ExinityCCTkrR28OE1. Kate bounced fixMDCrypto3 and fixOCrypto2 at 13:52Z to pick up the new details; no confirmation seen that the sessions logged on or XBT was hedged.
Next: Mahi to confirm the ROUTE28 sessions are logged on and the XBT inventory has hedged out; Nathan to add or fix alerting for failed logons.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1796364786736819 https://mahifx.slack.com/archives/C0456LSHQQK/p1796386609262209 https://mahifx.slack.com/archives/C040V9LNKT5/p1796392335244759

### signal-process-alerts — Alerts on signal processes, no execution impact
status: open · since: 2026-11-05 · last: 2026-12-04
State: Recurring alerts on the CFD/FI signal processes (11-12 to 12-04), each restored by Mahi within minutes (latest 12-04, back online within 2 min; a permanent dev fix is pending). No trading impact (signal processes are outside execution); may relate to the 2026-10-26 FI1 overflow.
Next: Mahi dev to deliver the fix for the recurring signal-process errors and tell Exinity the cause.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1793854172360089 https://mahifx.slack.com/archives/C0456LSHQQK/p1795667468587179 https://mahifx.slack.com/archives/C0456LSHQQK/p1796273427254979 https://mahifx.slack.com/archives/C0456LSHQQK/p1796347870770589

### pnl-drop-alerts — Per-book PnL-drop alerts and alert email restoration
status: open · since: 2026-09-18 · last: 2026-12-04
State: On 2026-12-04 Matt asked Nathan for an alert when inventory limits see sustained exposure breaches; Kate said Mahi will look at what can be set up. Matt chased 2026-10-29 for the "emergency alerts" (no reply). He asked for per-book loss alerts ($1K-$5K/day thresholds), a LIQUIDITY_POOL_LDN exposure alert, and restoration of old email alerts (hedger throttle, VaR, FIX, rejections). Mukhammad's 2026-10-22 question on execution impact of a systemStateMonitor restart is unanswered.
Next: Mahi (Kate/Nathan) to set up the inventory-limit breach alert and reply to Matt's chase and Mukhammad's question, confirm the other books' PnL alerts and the LP-exposure alert are live, and restore email alerts.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1789753758017939 https://mahifx.slack.com/archives/C0456LSHQQK/p1792683656578339 https://mahifx.slack.com/archives/C0456LSHQQK/p1793265485080539 https://mahifx.slack.com/archives/C0456LSHQQK/p1796367764662709

### nfp-lr-skew-review — NFP skew and missing LR on B_CLIENTS (internal)
status: open · since: 2026-11-06 · last: 2026-12-04
State: Internal only. Will Carter found that over 13:30-13:33 UTC on NFP (2026-11-06) B_CLIENTS booked about $2.1k skew (~$10/M on $203M) and no LR, well below comparators. On 2026-12-04 NFP he posted the release read: $278M in 3 min, LR $333 ($1/M) vs $0 in the baseline hour, skew counter $5,420 ($20/M) vs $6/M, net Mahi levers $21/M, mostly B_CLIENTS XAUUSD. Not client-ready: price-path and execution check pending, then hand to /client-highlights; Kate is lead. Whether LR is off by design on B_CLIENTS and who owns the adaptive-skew sim from 11-06 are still unanswered.
Next: Kate to take the 2026-12-04 NFP read through the price-path/execution check and client-highlights; someone to confirm LR config on B_CLIENTS and own the adaptive-skew sim.
Refs: https://mahifx.slack.com/archives/C040V9LNKT5/p1793975304979759 https://mahifx.slack.com/archives/C040V9LNKT5/p1796395256217239

### centroid-fok-conformance — Centroid conformance: FOK brokered orders expire
status: open · since: 2026-10-29 · last: 2026-12-02
State: Centroid's liquidity pool has no FOK-capable market, so FOKs brokered to Wedbush LPs expire (2026-11-25 API_111000012 market FOKs on the Chuck session expired; sent as IoC they would fill, no answer yet). Kate offered Allow Top Up on Chuck (10-30). 2026-11-13: Centroid test trades lack the MT5 login tag. 2026-12-02: Matt asked whether it is the no-FOK policy again for AUDSGD; Rory showed AUDSGD/AUDNOK arrive as FOK and the Exotics profile brokers them to Wedbush, so they expire in ms. Rory is confirming the cause and proposes Centroid sending IoC (59=3) or adding AUDSGD/AUDNOK to internal pricing so top-up covers them.
Next: Matt to say whether Centroid can send IoC for AUDSGD/AUDNOK; Rory to confirm the cause and the internal-pricing alternative; Louie to say whether API_111000012 can send IoC; Matt to retest the party-ID tags; Exinity (Daniel/Matt) to accept Allow Top Up on Chuck or change Centroid config so FOK is not brokered to WB.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1793264343496069 https://mahifx.slack.com/archives/C0456LSHQQK/p1795611498839669 https://mahifx.slack.com/archives/C0456LSHQQK/p1795613644357589 https://mahifx.slack.com/archives/C0456LSHQQK/p1796211794921879

### eurnok-false-position — Disputed false position in Insti books (EURNOK, then USDNOK)
status: open · since: 2026-11-27 · last: 2026-11-30
State: On 2026-11-27 Christian asked how to close a false EURNOK position in B_INSTI_BROKERED_CLIENT_WASH. On 2026-11-30 Isaac explained the -1,000 EURNOK is the wash for an open client short (111000023, sold 1,000 on 27 Nov, brokered to UBS) and clears when the client closes. Christian then said the wrong position is USDNOK, and at 17:29Z pointed to USDNOK in A_INSTI_HOUSE (DISTRIBUTION_INSTI_LDN). No reply yet.
Next: Mahi (Isaac) to investigate the USDNOK position in A_INSTI_HOUSE and advise or adjust.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1795787366203189 https://mahifx.slack.com/archives/C0456LSHQQK/p1796059788034529

### lp-client-tags-448 — LPs want client tags in tag 448 (party ID)
status: open · since: 2026-11-26 · last: 2026-11-26
State: On 2026-11-26 George said some Exinity LPs want client tags enabled (tag 448 when tag 452 = 11), which Reactive says Mahi controls. William replied that Mahi's config already sets 452 to 11 on new orders and passes 448 PartyID as Exinity, asked which value Exinity wants (the counterparty tag?) and is checking whether the connector can pass it, possibly needing a software change.
Next: George to say what should go in tag 448; William to confirm connector capability.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1795682520993899 https://mahifx.slack.com/archives/C0456LSHQQK/p1795711187616439

### bbook-weekend-pnl — False -1.7M B-book PnL at Sunday open
status: open · since: 2026-11-01 · last: 2026-11-26
State: On 2026-11-26 ~22:31Z Mukhammad asked Mahi to check PnL spikes across books after the market open and whether off-market quotes were used for revals again; Shyam confirmed that was the cause (no fix or follow-up seen). On 2026-11-01 ~22:23Z Mukhammad asked whether the B-book PnL of -1.7M when rebased from Friday close was real, since XAU had not reopened (rebased from Sunday close it was fine). Shyam said it was not an actual loss: it reverted at the metals open once live pricing resumed, and Mahi is looking into the pricing used to mark the book over the weekend.
Next: Mahi (Shyam) to report what weekend marking price caused the false -1.7M, and to say how the recurring off-market reval quotes will be prevented.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1793571776435089 https://mahifx.slack.com/archives/C0456LSHQQK/p1793575936910949 https://mahifx.slack.com/archives/C0456LSHQQK/p1795732290766269

### futures-yield-visibility — Futures and wash-book hedges missing from yield profiles
status: open · since: 2026-11-17 · last: 2026-11-25
State: On 2026-11-17 Daniel reported B_EXTERNAL_WASH hedge orders (e.g. XAUFUT-Z, a Velocity fill) not appearing in yield profiles. Internally William added the futures and wash books to analytics.parties and riskPath outsiderBooks. No confirmation to Daniel seen in the shared channel. On 2026-11-25 Christian asked Mahi to flatten positions as the XAUFUT-Z contract had expired; Isaac actioned it that evening.
Next: Mahi to tell Daniel the books are added and confirm the trades now show.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1794926506147159 https://mahifx.slack.com/archives/C040V9LNKT5/p1794937853367899 https://mahifx.slack.com/archives/C0456LSHQQK/p1795625931220089

### tickstore-disk-full — trading-2 tickstore filled, tick data lost
status: watching · since: 2026-11-20 · last: 2026-11-20
State: [watching: no activity since 2026-11-20; deploy of the fix unconfirmed] Internal only. The trading-2 S3 tick uploader hung 2026-11-19 and the tickstore hit 100% at ~01:15Z on 2026-11-20, so tick data ~01:15-02:16Z is lost or truncated and some un-uploaded 2026-11-19 files were deleted. Lee restored space and crons by 04:32Z; ~260k files were still uploading. Fix (upload timeout, skip vanished files, cleaner lock) is merged in MfxCompassInfrastructure PR 1101 but not yet deployed to trading-2.
Next: Infra-Deploy of PR 1101 to trading-2 with a change record; backlog upload to finish.
Refs: https://mahifx.slack.com/archives/C040V9LNKT5/p1795142350003819 https://mahifx.slack.com/archives/C040V9LNKT5/p1795149262039629

### compass-config-questions — Config and UI how-it-works questions
status: watching · since: 2026-09-09 · last: 2026-11-11
State: On 2026-11-11 Matt asked how to view order books at a timestamp for a pricing stream; Rory pointed to Compass price forensics (better than Echo TOB; full depth needs Pulse), Matt found the trade-detail widget sufficient, and Rory confirmed price-forensics spreads are per unit (e.g. $60.80 x 900oz); Daniel's 2026-10-06 AEXEUR/HISKHKD/S30SGD enablement ask has no reply.
Next: Mahi to confirm AEXEUR/HISKHKD/S30SGD enablement.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1790076650019729 https://mahifx.slack.com/archives/C0456LSHQQK/p1794394501162529

### strd-partner-logon-gap — STRDPARTNER session disabled after sequence reset
status: watching · since: 2026-11-09 · last: 2026-11-09
State: [watching: no activity since 2026-11-09] Samuel reported 2026-11-09 ~02:17Z that orders were not going through on ExinitySTRDPARTNER. Nathan re-enabled the session (~03:01Z) and explained at 06:20Z: the session's sequence numbers reset to 1 at the weekly start (Saturday 10:00 UTC); Exinity's side rejected the reply as MsgSeqNum too low and dropped within 4ms; Mahi's gateway treated the half-open logon as faulty and disabled the session; nothing re-enables it automatically. Orders were down ~two days from the 2026-11-07 open.
Next: Nathan to report back on the review and the missing alert; fix so a fast disconnect cannot leave the session disabled.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1794190632412229 https://mahifx.slack.com/archives/C0456LSHQQK/p1794205214970219

### strd-feed-drops — STRD connector and pricing drop-outs
status: watching · since: 2026-10-28 · last: 2026-11-06
State: [watching: no activity since 2026-11-06; causes of the 10-29 errors and the 11-06 late orders never reported back] 2026-11-06 XAUUSD orders on ExinitySTRD-Orders reached Mahi's gateway 3.2-4.0s after SendingTime then filled in ~40ms, so the delay arose before the gateway; cause still under investigation. Samuel's 10-29 errors were handled by bringing processes up; cause open.
Next: Nathan to report the cause of the 2026-10-29 errors; Rory to report why the 2026-11-06 XAU orders arrived 3-4s late.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1793222374723979 https://mahifx.slack.com/archives/C0456LSHQQK/p1793977409207179

### pricing-spikes-widening — Spiky and wide pricing complaints
status: watching · since: 2026-09-01 · last: 2026-11-06
State: [watching: no activity since 2026-11-06; USDTHB recheck and Wedbush-in-MWMS backtest unconfirmed] On 2026-11-06 ~20:35Z Christian reported USDTHB not ticking for almost 10 min with poor pricing; Cameron Hughes added USDTHB to the referencePriceMarketSelectors override and asked Christian to recheck, no reply seen. Wedbush-in-MWMS backtest pending.
Next: Christian to confirm USDTHB now ticks; Exinity to say whether spikiness persists or send a timestamp; Wedbush-in-MWMS backtest result unconfirmed.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1788299416706969 https://mahifx.slack.com/archives/C0456LSHQQK/p1793997336044029

### echo-tob-crash — Echo TOB errors on historical dates
status: closed · since: 2026-11-03 · last: 2026-11-03 · closed: 2026-12-23
State: No activity since 2026-11-03; assumed resolved (no root cause found).
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1793686208763259 https://mahifx.slack.com/archives/C0456LSHQQK/p1793686599906029

### si-insti-hedger-risk — SI Insti XAU hedger sat on risk, position transfer period
status: closed · since: 2026-11-17 · last: 2026-11-17 · closed: 2026-12-21
State: No activity since 2026-11-17; assumed resolved.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1794938681074289 https://mahifx.slack.com/archives/C0456LSHQQK/p1794939240360569

### reactive-feed-gap — Reactive LP price feeds stopped, no alerting
status: closed · since: 2026-11-10 · last: 2026-11-10 · closed: 2026-12-16
State: No activity since 2026-11-10; assumed resolved.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1794292235121349 https://mahifx.slack.com/archives/C040V9LNKT5/p1794309815194049

### yield-sims-giraffe — Yield simulations on Exinity trade datasets
status: closed · since: 2026-10-05 · last: 2026-10-20 · closed: 2026-12-21
State: No activity since 2026-10-20; assumed resolved.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1791216865711639 https://mahifx.slack.com/archives/C0456LSHQQK/p1792509715236449

### insti-exotics-pricing — Exotic pairs unpriced on Distribution_Insti_LDN
status: closed · since: 2026-10-15 · last: 2026-10-16 · closed: 2026-12-16
State: No Exinity reply since 2026-10-16; assumed resolved.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1792107598604319 https://mahifx.slack.com/archives/C0456LSHQQK/p1792111952713259

### insti-book-moves — Insti routing, tag forwarding and position moves
status: closed · since: 2026-08-31 · last: 2026-10-12 · closed: 2026-12-16
State: No activity since 2026-10-12; assumed resolved.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1788203770663179 https://mahifx.slack.com/archives/C0456LSHQQK/p1791828427289149

### velocity-nomura-onboard — Velocity (VTI C2C) and Nomura Elysium onboarding
status: closed · since: 2026-08-21 · last: 2026-10-08 · closed: 2026-12-09
State: No activity since 2026-10-08; assumed resolved, Wedbush sign-off never confirmed in channel. Velocity and Nomura went live Sept-Oct.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1787314659822969 https://mahifx.slack.com/archives/C0456LSHQQK/p1791462553978629

## Arc
- 2026-04-29 — Exinity / Jane Street test-trade meeting
- 2026-05-14 — Jump/Wedbush conformance call held; JUMP_SW_WB EURUSD live
- 2026-06-04 — Centroid migration planned: new FIX connections on Connect channels, gradual move off PXM
- 2026-06-21 — UBS_FA_WB / UBS_SW_WB testing done; Wedbush LP panel live on Insti hedgers
- 2026-07-17 — HYBRID hedger root cause (down ~18 days since 2026-06-12) found and fixed
- 2026-08-08 — XRPUSD went live over the weekend, all weekend flow internalised
- 2026-08-20 — Wedbush top-up / IOC-limit config live
- 2026-09-02 — Corey Pritchard added to the shared channel
- 2026-09-23 — NOMURA_SW_WB live market
- 2026-09-28 — Big book XAU Invast to LMAX realignment booked
- 2026-10-17 — Weekend reboot cascade left hedgers down ~2.5h (P2 RCA)
- 2026-12-21 — Exinity gave notice on the contract after the year-review call with CEO Chafic Badr
