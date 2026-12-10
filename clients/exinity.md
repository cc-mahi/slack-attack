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
last_catchup: 2026-12-10T08:12:19Z
status: active
---

## Now
2026-12-07: Compass 26.4 (CHG-2612-MM20) went live 12-05, marked Failed 12-06; fix or roll back by 15:30Z today. XBT sat at 1.2m vs ~$360k limit (ROUTE28 logon failing); new R28 details applied 12-04, outcome unconfirmed. Matt wants inventory-breach alerts. QBR slipping: Exinity unavailable for two weeks (12-01), Nick and MK silent after the gift; exit needs 12 months' notice.
Chuck-session and Centroid AUDSGD/AUDNOK FOKs expire at Wedbush LPs (send IoC). Recurring signal-process errors await a dev fix; trading-2 tickstore fix (PR 1101) awaits deploy.
Exinity is migrating LPs from Hidden Road to Wedbush. Open on Mahi: STRDPARTNER RCA and alert, PnL-drop alerts, XAU realignment, TradersHub A-book move, XCUUSD spreads, adaptive-skew sim owner, oil/silver futures.

## Streams

### order-reject-queries — Reject and fill investigations
status: open · since: 2026-09-21 · last: 2026-12-09
State: 2026-12-09: after the UBS freeze, Rory bounced pricer1/2 and removed UBS from referencePrice and BMSL at Daniel's request. 12-08 Louie asked what UBS's "liquidity temporarily unavailable" cancel meant; Nathan: UBS's own cancel reason; its EURUSD quote froze 17:24:45-17:33:14Z while still sent, looked best offer, UBS cancelled all orders, hedger filled on Jane Street 17:31Z (answered). On 2026-11-18 Samuel asked why API_111000021 gets cancels on XAU; Nathan found they are limit IoC XAUUSD buys of 950oz at Mahi's top-of-book offer with only ~100oz available, so they cancel with LIQUIDITY_VIOLATION while same-size market orders fill. Christian's 10-09 FIX-log request and Mukhammad's 10-02 XAU rejects: no outcome seen. Mahi holds no pending TP/SL; Exinity's bridge must retry.
Next: Christian to say what he needs from the FIX logs; Exinity to check its bridge retry behaviour.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1790857668546679 https://mahifx.slack.com/archives/C0456LSHQQK/p1794981508143979 https://mahifx.slack.com/archives/C040V9LNKT5/p1796822264958689

### weekend-ops-reliability — Weekend restarts, FIX session windows, hedger recovery
status: open · since: 2026-08-17 · last: 2026-12-06
State: 2026-11-14 clientDistributionGateway1 on trading-1 failed to start after the reboot (duplicate consumer registration on CLIENT_PRICE_VIP_LDN, no auto-restart) and James restarted it by hand; a trading-2 patch left two riskPathSI down until 09:59Z. Compass moved to Java 25 at the 12-03 to 12-06 reboots (CHG-2612-FRQ2). The Compass 26.4 release (CHG-2612-MM20, approved 12-04) went live at the 2026-12-05 reboot: trading-2 riskTransferProcess exited at 09:10Z (admin-1 hazelcast member left the cluster during config load); Noel restarted it by 11:07Z. On 2026-12-06 16:04Z the change record was marked Failed and left open for a fix until Mon 12-07 15:30Z (Leonardo to fix or roll back); the failing check is not stated in-channel. 2026-10-17 reboot left hybrid hedgers down ~2.5h (P2 RCA open).
Next: Leonardo to fix or roll back CHG-2612-MM20 by 2026-12-07 15:30Z; Mahi to find why the gateway fails to start after reboot and why the hazelcast member dropped, raise the trading-2 hazelcastNode heap above 2 GB and break down trading-1 MySQL connections; Daniel/Kate to revisit weekend support when weekend crypto starts.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1786976101361259 https://mahifx.slack.com/archives/C040V9LNKT5/p1794780190721359 https://mahifx.slack.com/archives/C040V9LNKT5/p1796468187312479 https://mahifx.slack.com/archives/C040V9LNKT5/p1796400491420529

### route28-hybrid-hedger — ROUTE28 sessions failing logon, XBT risk unhedged
status: open · since: 2026-12-04 · last: 2026-12-04
State: On 2026-12-04 ~06:13Z Mukhammad reported DK inventory (Hybrid CFD House) holding over 1.2m XBT against a ~$360k hedge-out limit. Nathan found an override restricts hybridHedgerCFD1 to ROUTE28 for XBTUSD and the ROUTE28 sessions failed to log on (TLS handshake closed). At 12:16Z Matt relayed R28's answer: connect over plain TCP, sender comp IDs ExinityCCTkrR28MD1 and ExinityCCTkrR28OE1. Kate bounced fixMDCrypto3 and fixOCrypto2 at 13:52Z to pick up the new details; no confirmation seen that the sessions logged on or XBT was hedged.
Next: Mahi to confirm the ROUTE28 sessions are logged on and the XBT inventory has hedged out; Nathan to add or fix alerting for failed logons.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1796364786736819 https://mahifx.slack.com/archives/C0456LSHQQK/p1796386609262209 https://mahifx.slack.com/archives/C040V9LNKT5/p1796392335244759

### signal-process-alerts — Alerts on signal processes, no execution impact
status: open · since: 2026-11-05 · last: 2026-12-04
State: Recurring alerts on the CFD/FI signal processes (2026-11-12, 11-13, 11-19, 11-26, 11-27, 12-02, 12-03, 12-04), each restored by Mahi within minutes (latest: 12-02 19:03Z Shyam, a known issue with a permanent dev fix pending; 12-03 04:50Z Daria; 12-04 01:31Z Samuel flagged a critical alert, Nathan had the process back online by 01:33Z). No trading impact (signal processes are outside execution); may relate to the 2026-10-26 FI1 overflow.
Next: Mahi dev to deliver the fix for the recurring signal-process errors and tell Exinity the cause.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1793854172360089 https://mahifx.slack.com/archives/C0456LSHQQK/p1795667468587179 https://mahifx.slack.com/archives/C0456LSHQQK/p1796273427254979 https://mahifx.slack.com/archives/C0456LSHQQK/p1796347870770589

### pnl-drop-alerts — Per-book PnL-drop alerts and alert email restoration
status: open · since: 2026-09-18 · last: 2026-12-04
State: On 2026-12-04 Matt asked Nathan for an alert when inventory limits see sustained exposure breaches; Kate said Mahi will look at what can be set up. Matt chased 2026-10-29 for the "emergency alerts" (no reply seen). He asked for per-book loss alerts (thresholds $1K-$5K/day given 2026-10-06), an alert when LIQUIDITY_POOL_LDN exposure is above zero, and restoration of old email alerts (hedger throttle, VaR, FIX connection, A/B-book rejections). Alerts froze systemStateMonitor on 2026-10-08 (fixed 2026-10-14). Mukhammad's 2026-10-22 question on execution impact of a systemStateMonitor restart is unanswered.
Next: Mahi (Kate/Nathan) to set up the inventory-limit breach alert and reply to Matt's chase and Mukhammad's question, confirm the other books' PnL alerts and the LP-exposure alert are live, and restore email alerts.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1789753758017939 https://mahifx.slack.com/archives/C0456LSHQQK/p1792683656578339 https://mahifx.slack.com/archives/C0456LSHQQK/p1793265485080539 https://mahifx.slack.com/archives/C0456LSHQQK/p1796367764662709

### nfp-lr-skew-review — NFP skew and missing LR on B_CLIENTS (internal)
status: open · since: 2026-11-06 · last: 2026-12-04
State: Internal only. Will Carter found that over 13:30-13:33 UTC on NFP (2026-11-06) B_CLIENTS booked about $2.1k skew (~$10/M on $203M) and no LR, well below comparators. On 2026-12-04 NFP he posted the release read: $278M in 3 min, LR $333 ($1/M) vs $0 in the baseline hour, skew counter $5,420 ($20/M) vs $6/M, net Mahi levers $21/M, mostly B_CLIENTS XAUUSD. Not client-ready: price-path and execution check pending, then hand to /client-highlights; Kate is lead. Whether LR is off by design on B_CLIENTS and who owns the adaptive-skew sim from 11-06 are still unanswered.
Next: Kate to take the 2026-12-04 NFP read through the price-path/execution check and client-highlights; someone to confirm LR config on B_CLIENTS and own the adaptive-skew sim.
Refs: https://mahifx.slack.com/archives/C040V9LNKT5/p1793975304979759 https://mahifx.slack.com/archives/C040V9LNKT5/p1796395256217239

### centroid-fok-conformance — Centroid conformance: FOK brokered orders expire
status: open · since: 2026-10-29 · last: 2026-12-02
State: Centroid's liquidity pool has no FOK-capable market, so FOKs brokered to Wedbush LPs expire (2026-11-25 API_111000012 market FOKs on the Chuck session expired; sent as IoC they would fill, no answer yet). Kate (2026-10-30) offered Allow Top Up on the Chuck profile. 2026-11-13: Centroid test trades lack the MT5 login tag; Rory gave the party-ID block. 2026-12-02: Matt asked whether it is the no-FOK policy again for AUDSGD; Rory showed AUDSGD/AUDNOK arrive from Centroid as FOK and the Exotics profile on the EXINITY CONNECT rule brokers them to Wedbush, so they expire in ms. Rory is confirming the cause and proposes Centroid sending IoC (59=3) or adding AUDSGD/AUDNOK to internal pricing so top-up covers them.
Next: Matt to say whether Centroid can send IoC for AUDSGD/AUDNOK; Rory to confirm the cause and the internal-pricing alternative; Louie to say whether API_111000012 can send IoC; Matt to retest the party-ID tags; Exinity (Daniel/Matt) to accept Allow Top Up on Chuck or change Centroid config so FOK is not brokered to WB.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1793264343496069 https://mahifx.slack.com/archives/C0456LSHQQK/p1795611498839669 https://mahifx.slack.com/archives/C0456LSHQQK/p1795613644357589 https://mahifx.slack.com/archives/C0456LSHQQK/p1796211794921879

### qbr-planning — Exinity QBR scheduling, value-add report and contract read
status: open · since: 2026-11-25 · last: 2026-12-02
State: Internal only. Will wants an in-person QBR in early December to show why Exinity underperforms the network. On 2026-12-01 Daniel said he, Nick and George cannot make the next two weeks; Kate offered Daniel alone. Andrew reads Exinity as cagey, maybe dialling Mahi down. Nicole: the 7th Addendum (2025-03-28) allows termination for convenience on 12 months' notice (the CFD addendum 3 months). November value-add report awaits Kate's sign-off; Kate will review skew and propose changes to Daniel in a couple of days. On 2026-12-02 Bonnie said wine sent to Exinity and Pepperstone drew no reply from Nick or MK and offered a catch-up with Nick; Kate said Mahi is already arranging one and will check in with MK.
Next: Kate to sign off the value-add report, run the skew review and rearrange the QBR; Andrew to give a date.
Refs: https://mahifx.slack.com/archives/C040V9LNKT5/p1795601758993329 https://mahifx.slack.com/archives/C040V9LNKT5/p1796116772946499 https://mahifx.slack.com/archives/C040V9LNKT5/p1796155945926679 https://mahifx.slack.com/archives/C040V9LNKT5/p1796224390740799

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
status: open · since: 2026-11-20 · last: 2026-11-20
State: Internal only. The trading-2 S3 tick uploader hung 2026-11-19 and the tickstore hit 100% at ~01:15Z on 2026-11-20, so tick data ~01:15-02:16Z is lost or truncated and some un-uploaded 2026-11-19 files were deleted. Lee restored space and crons by 04:32Z; ~260k files were still uploading. Fix (upload timeout, skip vanished files, cleaner lock) is merged in MfxCompassInfrastructure PR 1101 but not yet deployed to trading-2.
Next: Infra-Deploy of PR 1101 to trading-2 with a change record; backlog upload to finish.
Refs: https://mahifx.slack.com/archives/C040V9LNKT5/p1795142350003819 https://mahifx.slack.com/archives/C040V9LNKT5/p1795149262039629

### si-insti-hedger-risk — SI Insti XAU hedger sat on risk, position transfer period
status: open · since: 2026-11-17 · last: 2026-11-17
State: On 2026-11-17 ~18:04Z Matt A urgently asked Mahi to check whether the SI Insti FX hedger performed as expected on XAU, as SI_INSTI_NET sat on risk for much of the afternoon. Rory saw the SI book's position transfer period is ~2 hours and is still confirming; Matt may adjust Exinity's settings. Matt also asked for an explanation of the 'auto-position transfer adjustments' in the position history tab, which Rory will write up.
Next: Rory to finish the hedger check and explain the auto-position transfer adjustments; Matt to decide on settings changes.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1794938681074289 https://mahifx.slack.com/archives/C0456LSHQQK/p1794939240360569

### futures-oil-silver — Exinity asks about adding oil and silver futures
status: open · since: 2026-11-12 · last: 2026-11-12
State: Corey asked on 2026-11-12 whether oil and silver futures are planned. Rory said Mahi would scope it (futures need a new book structure) and asked how Exinity will risk-manage them; no reply yet.
Next: Corey to say how Exinity plans to risk-manage the futures; Mahi to scope the book structure.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1794492374298919 https://mahifx.slack.com/archives/C0456LSHQQK/p1794492465501279

### reactive-feed-gap — Reactive LP price feeds stopped, no alerting
status: open · since: 2026-11-10 · last: 2026-11-10
State: Matt A asked 2026-11-10 whether Reactive's 2026-11-09 API incident (15:43-18:03 UTC) affected Exinity's connections. Nathan found the Reactive-routed feeds (BAML, DB, Jane Street, Jump, Nomura) stopped pricing 15:53Z to 17:05Z while sessions stayed logged on; no orders were attempted there and hedging continued via other LPs. Matt asked whether any alert covers a sustained feed stop. Rory added stale-pricing alerts internally; no confirmation to Exinity seen.
Next: Mahi to tell Exinity the stale-price alerts are live and which LPs they cover.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1794292235121349 https://mahifx.slack.com/archives/C040V9LNKT5/p1794309815194049

### strd-partner-logon-gap — STRDPARTNER session disabled after sequence reset
status: watching · since: 2026-11-09 · last: 2026-11-09
State: [watching: no activity since 2026-11-09] Samuel reported 2026-11-09 ~02:17Z that orders were not going through on ExinitySTRDPARTNER. Nathan re-enabled the session (~03:01Z) and explained at 06:20Z: the session's sequence numbers reset to 1 at the weekly start (Saturday 10:00 UTC); Exinity's side rejected the reply as MsgSeqNum too low and dropped within 4ms; Mahi's gateway treated the half-open logon as faulty and disabled the session; nothing re-enables it automatically. Orders were down ~two days from the 2026-11-07 open.
Next: Nathan to report back on the review and the missing alert; fix so a fast disconnect cannot leave the session disabled.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1794190632412229 https://mahifx.slack.com/archives/C0456LSHQQK/p1794205214970219

### compass-config-questions — Config and UI how-it-works questions
status: watching · since: 2026-09-09 · last: 2026-11-11
State: On 2026-11-11 Matt asked how to view order books at a timestamp for a pricing stream; Rory pointed to Compass price forensics (better than Echo TOB; full depth needs Pulse), Matt found the trade-detail widget sufficient, and Rory confirmed price-forensics spreads are per unit (e.g. $60.80 x 900oz); Matt's extra Compass IP was whitelisted. Daniel's 2026-10-06 AEXEUR/HISKHKD/S30SGD enablement ask has no reply.
Next: Mahi to confirm AEXEUR/HISKHKD/S30SGD enablement.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1790076650019729 https://mahifx.slack.com/archives/C0456LSHQQK/p1791263973364079 https://mahifx.slack.com/archives/C0456LSHQQK/p1792005318722349 https://mahifx.slack.com/archives/C0456LSHQQK/p1794394501162529

### strd-feed-drops — STRD connector and pricing drop-outs
status: watching · since: 2026-10-28 · last: 2026-11-06
State: [watching: no activity since 2026-11-06; causes of the 10-29 errors and the 11-06 late orders never reported back] 2026-11-06 XAUUSD orders on ExinitySTRD-Orders reached Mahi's gateway 3.2-4.0s after SendingTime then filled in ~40ms, so the delay arose before the gateway; cause still under investigation. Samuel's 10-29 errors were handled by bringing processes up; cause open.
Next: Nathan to report the cause of the 2026-10-29 errors; Rory to report why the 2026-11-06 XAU orders arrived 3-4s late.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1793222374723979 https://mahifx.slack.com/archives/C0456LSHQQK/p1793239541468319 https://mahifx.slack.com/archives/C0456LSHQQK/p1793977409207179

### pricing-spikes-widening — Spiky and wide pricing complaints
status: watching · since: 2026-09-01 · last: 2026-11-06
State: [watching: no activity since 2026-11-06; USDTHB recheck and Wedbush-in-MWMS backtest unconfirmed] On 2026-11-06 ~20:35Z Christian reported USDTHB not ticking for almost 10 min with poor pricing; Cameron Hughes added USDTHB to the referencePriceMarketSelectors override and asked Christian to recheck, no reply seen. Exinity is backtesting Wedbush LPs in MWMS after Sep 1 spikes traced to Nomura.
Next: Christian to confirm USDTHB now ticks; Exinity to say whether spikiness persists or send a timestamp; Wedbush-in-MWMS backtest result unconfirmed.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1788299416706969 https://mahifx.slack.com/archives/C0456LSHQQK/p1793100609912989 https://mahifx.slack.com/archives/C0456LSHQQK/p1793127985564209 https://mahifx.slack.com/archives/C0456LSHQQK/p1793997336044029

### echo-tob-crash — Echo TOB errors on historical dates
status: watching · since: 2026-11-03 · last: 2026-11-03
State: [watching: no activity since 2026-11-03] Echo TOB crashes for EURUSD on 2026-10-21 (recent days work); Daria pointed Daniel to Compass price forensics; no root cause.
Next: Daria to investigate; Daniel to say whether 2026-10-25 also fails.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1793686208763259 https://mahifx.slack.com/archives/C0456LSHQQK/p1793686599906029

### wedbush-lp-migration — Hidden Road to Wedbush LPs, IOC/top-up mechanics
status: watching · since: 2026-08-05 · last: 2026-10-30
State: [watching: no activity since 2026-10-30] Wedbush LPs take no FOK/market orders; STP clients top up with IOC Limits (live 08-20). A 2026-09-17 top-up left a 200oz residual on LIQUIDITY_POOL_LDN, unresolved; Allow Top-Up is No on EXINITY_CONNECT_CHUCK.
Next: Exinity to book/move the 200oz residual; confirm where top-up should be on versus off (Kate offered 2026-10-30 to enable it on Chuck, see centroid-fok-conformance).
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1787146976800389 https://mahifx.slack.com/archives/C0456LSHQQK/p1789637820930659 https://mahifx.slack.com/archives/C0456LSHQQK/p1793365009754819

### yield-sims-giraffe — Yield simulations on Exinity trade datasets
status: watching · since: 2026-10-05 · last: 2026-10-20
State: [watching: no activity since 2026-10-20] On 2026-10-20 Matt sent another UTC+3 sim request (TRAD-2510); Rory to confirm when run (benchmark is the LP-feed aggregate in referencePriceMarketSelectors). Rory ran the 10-19 workbook; Keshav's GMT+3 datasets (half the trades 20-40 pips off mid) were not run.
Next: Rory to run and report the 2026-10-20 sim; Matt to review the 2026-10-19 sim; Exinity to decide on excluding or correcting off-market trades.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1791216865711639 https://mahifx.slack.com/archives/C0456LSHQQK/p1791893099757919 https://mahifx.slack.com/archives/C0456LSHQQK/p1792509715236449

### insti-exotics-pricing — Exotic pairs unpriced on Distribution_Insti_LDN
status: watching · since: 2026-10-15 · last: 2026-10-16
State: [watching: no Exinity reply since 2026-10-16] Mukhammad asked why exotics (AUDNOK, AUDSEK etc.) are not priced on the Insti streams. Shyam traced it to the Hidden Road to Wedbush LP switch (21 Aug): AUDNOK/CHFNOK only have Jane Street and go blank 21:00-00:00 UTC; AUDSEK and CHFSGD have no Wedbush LP; TRYJPY, AUDSGD, ZARJPY go blank after rollover. Mahi offered UBS/LMAX.
Next: Exinity to confirm whether to add UBS/LMAX for the exotics.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1792107598604319 https://mahifx.slack.com/archives/C0456LSHQQK/p1792111952713259

### xau-book-realignment — XAU position breaks across A House, Big House and Clients Net
status: watching · since: 2026-09-25 · last: 2026-10-14
State: [watching: awaiting Mahi reply to 2026-10-14 chase] The Big House vs Big Clients Net XAU break (a 2026-05-07 Invast to LMAX move booked to the wrong book) was fixed on 2026-09-28 by Rory with a six-row import into BIG_HEDGING_WASHBOOK_LDN and BIG_HOUSE, with the Big hedger off, plus a 14oz follow-up; Daniel confirmed it looked right. A 1.13k oz visual A House vs Clients Net break is not real risk (Nathan supplied a realignment CSV). On 2026-10-01 Daniel asked for the adjustment to use the CLIENTS book as source of truth instead; Rory said Mahi would look; Daniel chased 10-14, no reply seen.
Next: Mahi (Rory/Nathan) to produce adjustments using CLIENTS as the reference and reply to Daniel's 2026-10-14 chase.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1790329597165279 https://mahifx.slack.com/archives/C0456LSHQQK/p1790613838734949 https://mahifx.slack.com/archives/C0456LSHQQK/p1790555345540849 https://mahifx.slack.com/archives/C0456LSHQQK/p1791976466451139

### insti-book-moves — Insti routing, tag forwarding and position moves
status: watching · since: 2026-08-31 · last: 2026-10-12
State: PrimeXM tag forwarding on CONNECT_FILLET lands in BIG_INSTI_CLIENTS_1 unless new tags avoid the wildcard risk-splitting counterparties. On 2026-10-12 Christian asked to move TradersHub (111000023) to A-book at Wedbush; Nathan promised help, no outcome seen.
Next: Nathan to confirm the steps/books and help with the TradersHub adjustment.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1788203770663179 https://mahifx.slack.com/archives/C0456LSHQQK/p1789471167917609 https://mahifx.slack.com/archives/C0456LSHQQK/p1791828427289149

### skew-ceiling-halved — Exinity halved retail skew ceiling for Thanksgiving
status: closed · since: 2026-11-25 · last: 2026-11-30 · closed: 2026-12-01
State: Retail ceiling halving applied 2026-11-26, then reverted; pricers restarted 2026-11-30.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1796060874653779

### futures-rule-32896 — Rule 32896 force-internalised futures instead of hedging 1:1
status: closed · since: 2026-11-27 · last: 2026-11-27 · closed: 2026-11-30
State: Kate added the "Futures B external Wash" rule to rule 32896 on 2026-11-27 so futures hedge like rule 0; confirmed.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1795787460625069

### insti-500ms-expiry — Institutional client sees ~500ms before orders expire
status: closed · since: 2026-11-11 · last: 2026-11-11 · closed: 2026-12-07
State: Rory found nothing on Mahi's side adding 500ms; Louie was to check two orders on Exinity's side. No reply since 2026-11-11; assumed resolved.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1794419081666329 https://mahifx.slack.com/archives/C0456LSHQQK/p1794422570877219

### adausd-insti-rounding — Stale ADAUSD/DOGUSD on insti feeds
status: closed · since: 2026-11-06 · last: 2026-11-06 · closed: 2026-12-07
State: Stale ADAUSD/DOGUSD on insti feeds came from 3dp liquidity-pool rounding; config set to 5dp pending restart. No complaint since, several reboots passed; assumed resolved.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1793934874890119 https://mahifx.slack.com/archives/C0456LSHQQK/p1793937644348509

### admin-feed-multicast — Multicast change undo to restore admin feeds
status: closed · since: 2026-11-02 · last: 2026-11-02 · closed: 2026-12-03
State: No activity since 2026-11-02; assumed resolved (change CHG-2611-0Z3D undid the 10-31 multicast change that broke admin feeds).
Refs: https://mahifx.slack.com/archives/C040V9LNKT5/p1793646965293749

### compass-26-4-upgrade — Compass 26.4 upgrade and post-upgrade signal overflow
status: closed · since: 2026-10-23 · last: 2026-10-26 · closed: 2026-11-26
State: Live 2026-10-24; FI1 overflow 2026-10-26 fixed. Later alerts: signal-process-alerts.
Refs: https://mahifx.slack.com/archives/C040V9LNKT5/p1793035385218119

### velocity-nomura-onboard — Velocity (VTI C2C) and Nomura Elysium onboarding
status: closed · since: 2026-08-21 · last: 2026-10-08 · closed: 2026-12-09
State: No activity since 2026-10-08; assumed resolved, Wedbush sign-off never confirmed in channel. Velocity VTI C2C set up 2026-09-02, NOMURA_SW_WB live 2026-09-23, Velocity pricing flowing 2026-10-08.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1787314659822969 https://mahifx.slack.com/archives/C0456LSHQQK/p1789999351066319 https://mahifx.slack.com/archives/C0456LSHQQK/p1790864738809539 https://mahifx.slack.com/archives/C0456LSHQQK/p1791462553978629

### copper-xcu-pricing — Copper (XCUUSD) stack and execution routing
status: closed · since: 2026-08-21 · last: 2026-10-05 · closed: 2026-12-07
State: Copper reject and thin-stack fixes were in place by 2026-10-05 (stack deepened, BACKUP and CFD Internalise rules). No activity since; TOB spread decision never returned, assumed resolved.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1787324960613979 https://mahifx.slack.com/archives/C0456LSHQQK/p1789964680045919 https://mahifx.slack.com/archives/C0456LSHQQK/p1791218263170469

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
