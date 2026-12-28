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
last_catchup: 2026-12-28T08:14:00Z
status: active
---

## Now
Exinity gave notice on their contract (12-21, after the year-review call with CEO Chafic Badr): a move to in-house technology, declined offers on strategic autonomy; Chafic open to a slimmed-down engagement. It is a year's notice (Bonnie, 12-23), so Mahi has time to change minds; scope and end date unconfirmed.
A-book gold break (1,128 oz, ~$4.1m, -$250k since 1 Nov) still awaits Exinity's fix; manual trades outside Compass or on the A tree remain open. WAGYU NDXUSD own-price fills await an "intended" reply. Skew sizes are being cut temporarily over Christmas (12-24).
12-19 reboot dropped fixOrders2 and two Insti processes again (admin-1 hazelcast); CHG-2612-MM20 outcome unseen. XBT/ROUTE28, inventory-breach alerts, Centroid FOK still open.

## Streams

### xmas-skew-reduction — Temporary skew-size cut over Christmas close
status: open · since: 2026-12-24 · last: 2026-12-25
State: Kate told Exinity on 12-24 09:44Z that Mahi wants to reduce skew sizes temporarily as liquidity thins into the Christmas close, restoring current settings in the new year. Louie said Daniel and Corey are handling it; Daniel agreed to apply the changes on their side. 12-25 the change-verification routine flagged price variation up at the 1d read after the 12-24 adjustmentSignalParameters edit (DOWUSD $3.80/M to $8.40/M, SPXUSD $4.64/M to $6.24/M); no action, Kate's call.
Next: Kate to decide on the DOWUSD/SPXUSD variation rise; Exinity (Daniel/Corey) to apply the reduction; restore original skew sizes once liquidity normalises in January.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1798105463882149 https://mahifx.slack.com/archives/C0456LSHQQK/p1798105569036949 https://mahifx.slack.com/archives/C040V9LNKT5/p1798196502470139

### xaueur-pricing — XAUEUR_Cf unpriced on Fillet/Chuck, pool override added
status: open · since: 2026-12-23 · last: 2026-12-24
State: Samuel reported XAUEUR_Cf not pricing (XAUEUR_cw fine). Shyam: Fillet and Chuck price XAUEUR from a liquidity pool that lacks it; Wagyu uses another source. Fix is to add XAUEUR to the pool via INVAST, as done for XAUGBP, needing a restart. Daniel added an XAUEUR override to LIQUIDITY_POOL_LDN on 12-24 12:12Z and asked for an EOD restart; Kate said no XAUEUR trading on 12-25 so the weekend restarts will pick it up. Polkadot, Pyth and Uniswap are not set up on Fillet.
Next: weekend restarts to apply the XAUEUR pool change; confirm pricing after.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1798069369506339 https://mahifx.slack.com/archives/C0456LSHQQK/p1798114780659969

### xaufut-equiv-position — XAUFut shows spot-sized volume on Overview page
status: open · since: 2026-12-23 · last: 2026-12-23
State: Mukhammad asked why XAUFut positions show the same volume as spot XAU on the Overview page. Shyam explained the Equivalent Position table repeats the book's total gold exposure on every gold instrument, so it is one exposure, not real futures; B Clients is short about 9,000 oz, only 68 oz in XAUFUT-G. David Cooney added (08:07-08:10Z) that high spot/futures correlation induces the equivalent futures position and the real position is in the book hierarchy.
Next: none unless Exinity follows up.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1798004443836539 https://mahifx.slack.com/archives/C0456LSHQQK/p1798013419770379

### contract-notice — Exinity gave notice on the Mahi contract
status: open · since: 2026-12-21 · last: 2026-12-23
State: Andrew posted "Exinity have given notice on their contract" at 10:15Z on 2026-12-21, after the 10:00 year-review call; Bonnie noted 12-23 it is a year's notice, so there is time to change their minds. Will's call notes: termination is part of a multi-year move to in-house technology (Chafic Badr); Andrew's offer of free prop-firm licences, bridge usage and network insight was declined on strategic autonomy, not cost; Chafic is open to later talks on a slimmed-down pricing/execution engagement. Scope (whole contract vs CFD addendum), notice date and who served it are unconfirmed; the 7th Addendum gives 12 months' notice, the CFD addendum 3 months (Nicole, 12-01).
Next: Mahi (Andrew/Will/Nicole) to confirm scope, notice date and wind-down timeline; decide whether to pursue the slimmed-down engagement.
Refs: https://mahifx.slack.com/archives/C040V9LNKT5/p1797848137427829 https://mahifx.slack.com/archives/C040V9LNKT5/p1797859747481479 https://mahifx.slack.com/archives/C040V9LNKT5/p1796155945926679 https://mahifx.slack.com/archives/C040V9LNKT5/p1798020716661769

### order-reject-queries — Reject and fill investigations
status: open · since: 2026-09-21 · last: 2026-12-23
State: 12-23 GBPCHF cancels for one counterparty: the channel went indicative on EXINITY_PROECN_ARU when spread passed the wide-spread suppression limit (~54 pips) over rollover. 12-09: after the UBS freeze, Rory bounced pricer1/2 and removed UBS from referencePrice and BMSL at Daniel's request; UBS's EURUSD quote froze 17:24-17:33Z and UBS cancelled all orders (hedger filled on Jane Street). 11-18: API_111000021 XAU cancels are limit IoC 950oz buys at top-of-book with ~100oz available, so LIQUIDITY_VIOLATION while same-size market orders fill.
Next: Christian to say what he needs from the FIX logs; Exinity to check its bridge retry behaviour.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1790857668546679 https://mahifx.slack.com/archives/C0456LSHQQK/p1794981508143979 https://mahifx.slack.com/archives/C040V9LNKT5/p1796822264958689 https://mahifx.slack.com/archives/C0456LSHQQK/p1798067638498089

### wagyu-ndx-fill-price — NDXUSD on WAGYU shown pool price, filled on own price
status: open · since: 2026-12-21 · last: 2026-12-21
State: Internal. The change-verification routine reports EXINITY_CONNECT_WAGYU is shown the LDN LP pool price for NDXUSD but all 44 NDXUSD fills (05:51-12:18Z, 12-21) filled on CLIENT_PRICE_LDN, $1.4/M worse for the client than shown (client experience); 13 more index instruments are set the same way and untraded. No edit seen, so possibly always so. Nothing changed; routine stops if someone replies "intended" with the reason in its #internal-trading-operations thread.
Next: Kate to say whether intended or fix the price setting.
Refs: https://mahifx.slack.com/archives/C040V9LNKT5/p1797864412067509 https://mahifx.slack.com/archives/C0A2K4TH090/p1797864400052269

### manual-trades-bookings — Exinity manual trades breaking books or bypassing Compass
status: open · since: 2026-12-17 · last: 2026-12-21
State: On 2026-12-16 two manual orders from A External Wash (30k USDCHF at DB, 10k GBPCHF at Jane Street) left open longs with no client side; Nathan and Rory told Samuel (12-18) to close them or identify the client positions; Samuel (12-20) said Exinity will check. 12-17 Rory saw only two just-actioned manual trades and asked whether Exinity's orders reach Compass; 12-21 Shyam queried two Velocity futures fills (XAUFUT-G, SPXFUT-H) not from Compass, which Samuel confirmed were Exinity's. Kate agrees manual hedges belong outside the A tree; Andrew advises booking them to a party outside the risk tree or a B-book manual book.
Next: Samuel to explain the two CHF trades; Kate to raise moving manual hedges out of the A tree and the reasons for manual trades and futures flow outside Compass.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1797560836265079 https://mahifx.slack.com/archives/C0456LSHQQK/p1797524958704159 https://mahifx.slack.com/archives/C040V9LNKT5/p1797525862945749 https://mahifx.slack.com/archives/C0456LSHQQK/p1797820361370209

### weekend-ops-reliability — Weekend restarts, FIX session windows, hedger recovery
status: open · since: 2026-08-17 · last: 2026-12-19
State: On 2026-12-19 after the reboot, trading-2 fixOrders2 (config read timed out) and clientDistributionInsti3/7 (duplicate instrument IDs) exited at 09:08Z; the admin-1 hazelcast member struggled from ~09:02 and was dropped, the same cause as 12-05. Noel restarted all three. Compass 26.4 change CHG-2612-MM20 was marked Failed 12-06 with a fix-or-rollback deadline of 12-07; outcome unseen. Also 11-14 gateway start failure; 10-17 hedgers down ~2.5h (P2 RCA open).
Next: Mahi to fix the hazelcast member instability on admin-1 (heap above 2 GB on trading-2 hazelcastNode, MySQL connection counts), the gateway start failure, and the CHG-2612-MM20 outcome; Daniel/Kate to revisit weekend support when weekend crypto starts.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1786976101361259 https://mahifx.slack.com/archives/C040V9LNKT5/p1796468187312479 https://mahifx.slack.com/archives/C040V9LNKT5/p1796400491420529 https://mahifx.slack.com/archives/C040V9LNKT5/p1797678447728489

### qbr-planning — Exinity QBR scheduling, value-add report and contract read
status: open · since: 2026-11-25 · last: 2026-12-18
State: Internal only. Will wanted an in-person QBR to show why Exinity underperforms the network; Andrew read Exinity as cagey. Kate's December review microsite went to Chafic and Nicholas on 12-17 (analytics@ copied) with the November value-add, so the overdue-report sweep was wrong and the ledger was updated by hand (12-18). Kate cites B-book skew PnL ~$11.5M YTD. The 12-21 call took place and Exinity then gave notice (see contract-notice).
Next: 12-21 call held; Exinity then gave notice (see contract-notice); Kate to propose skew changes to Daniel; answer Andrew on monthly value-adds.
Refs: https://mahifx.slack.com/archives/C040V9LNKT5/p1795601758993329 https://mahifx.slack.com/archives/C040V9LNKT5/p1797501641099669 https://mahifx.slack.com/archives/C040V9LNKT5/p1797526166698719 https://mahifx.slack.com/archives/C040V9LNKT5/p1797587757400739

### xau-book-realignment — A-book XAU break: A House flat, Clients Net 1,128 oz
status: open · since: 2026-09-25 · last: 2026-12-18
State: Reopened 2026-12-17. Compass shows the A book long 1,128 oz gold (~$4.1m), down ~$250k since 1 Nov, unmoved since 24 Oct. Exinity had said not to read risk or PnL off this book (A clients plus manual hedges). Rory: client 212102179's 1,000 oz short moved A to B on 8-9 Sep; the UBS buy closed its hedge but the matching -1,000 on DISTRIBUTION_LDN was booked on A House not CLIENTS, plus -128 oz of older differences. Nothing adjusted until Exinity answers 4 questions and sends per-LP and client XAU positions at one EOD. 12-18 Matt (via Rory): client exposure flat, probably mis-booked; "let's fix Monday"; he will rec the A book.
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
State: Centroid's liquidity pool has no FOK-capable market, so FOKs brokered to Wedbush LPs expire (11-25 API_111000012 market FOKs on Chuck; as IoC they would fill, no answer yet). Kate offered Allow Top Up on Chuck (10-30). 11-13: Centroid test trades lack the MT5 login tag. 12-02: AUDSGD/AUDNOK arrive as FOK and the Exotics profile brokers them to Wedbush, so they expire in ms; Rory proposes Centroid sending IoC (59=3) or internal pricing so top-up covers them.
Next: Matt to say whether Centroid can send IoC for AUDSGD/AUDNOK; Rory to confirm the cause and the internal-pricing alternative; Louie to say whether API_111000012 can send IoC; Matt to retest the party-ID tags; Exinity (Daniel/Matt) to accept Allow Top Up on Chuck or change Centroid config so FOK is not brokered to WB.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1793264343496069 https://mahifx.slack.com/archives/C0456LSHQQK/p1795611498839669 https://mahifx.slack.com/archives/C0456LSHQQK/p1795613644357589 https://mahifx.slack.com/archives/C0456LSHQQK/p1796211794921879

### eurnok-false-position — Disputed false position in Insti books (EURNOK, then USDNOK)
status: open · since: 2026-11-27 · last: 2026-11-30
State: On 2026-11-27 Christian asked how to close a false EURNOK position in B_INSTI_BROKERED_CLIENT_WASH. On 2026-11-30 Isaac explained the -1,000 EURNOK is the wash for an open client short (111000023, sold 1,000 on 27 Nov, brokered to UBS) and clears when the client closes. Christian then said the wrong position is USDNOK, and at 17:29Z pointed to USDNOK in A_INSTI_HOUSE (DISTRIBUTION_INSTI_LDN). No reply yet.
Next: Mahi (Isaac) to investigate the USDNOK position in A_INSTI_HOUSE and advise or adjust.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1795787366203189 https://mahifx.slack.com/archives/C0456LSHQQK/p1796059788034529

### bbook-weekend-pnl — False -1.7M B-book PnL at Sunday watching
status: open · since: 2026-11-01 · last: 2026-11-26
State: On 2026-11-26 ~22:31Z Mukhammad asked Mahi to check PnL spikes across books after the market open and whether off-market quotes were used for revals again; Shyam confirmed that was the cause (no fix or follow-up seen). On 2026-11-01 Mukhammad queried a -1.7M B-book PnL rebased from Friday close; Shyam: not a real loss, it reverted at the metals open, and Mahi is looking into weekend marking prices.
Next: Mahi (Shyam) to report what weekend marking price caused the false -1.7M, and to say how the recurring off-market reval quotes will be prevented.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1793571776435089 https://mahifx.slack.com/archives/C0456LSHQQK/p1793575936910949 https://mahifx.slack.com/archives/C0456LSHQQK/p1795732290766269

### lp-client-tags-448 — LPs want client tags in tag 448 (party ID)
status: watching · since: 2026-11-26 · last: 2026-11-26
State: On 2026-11-26 George said some Exinity LPs want client tags enabled (tag 448 when tag 452 = 11), which Reactive says Mahi controls. William replied that Mahi's config already sets 452 to 11 on new orders and passes 448 PartyID as Exinity, asked which value Exinity wants (the counterparty tag?) and is checking whether the connector can pass it, possibly needing a software change.
Next: George to say what should go in tag 448; William to confirm connector capability.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1795682520993899 https://mahifx.slack.com/archives/C0456LSHQQK/p1795711187616439

### futures-yield-visibility — Futures and wash-book hedges missing from yield profiles
status: watching · since: 2026-11-17 · last: 2026-11-25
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

### strd-feed-drops — STRD connector and pricing drop-outs
status: watching · since: 2026-10-28 · last: 2026-11-09
State: [watching: no activity since 2026-11-09] Merged strd-partner-logon-gap. 11-09 ExinitySTRDPARTNER orders were down ~two days: sequence numbers reset at the weekly start, Exinity's side rejected the reply (MsgSeqNum too low) and dropped in 4ms, Mahi's gateway disabled the session and nothing re-enables it; Nathan re-enabled it. 11-06 XAUUSD orders on ExinitySTRD-Orders reached the gateway 3.2-4.0s after SendingTime, cause open; the 10-29 errors' cause was never reported.
Next: Nathan to report the 10-29 cause, the review and the missing alert, and a fix so a fast disconnect cannot leave the session disabled; Rory to report why the 11-06 orders arrived late.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1793222374723979 https://mahifx.slack.com/archives/C0456LSHQQK/p1794205214970219

### pricing-spikes-widening — Spiky and wide pricing complaints
status: watching · since: 2026-09-01 · last: 2026-11-06
State: [watching: no activity since 2026-11-06; USDTHB recheck and Wedbush-in-MWMS backtest unconfirmed] On 2026-11-06 ~20:35Z Christian reported USDTHB not ticking for almost 10 min with poor pricing; Cameron Hughes added USDTHB to the referencePriceMarketSelectors override and asked Christian to recheck, no reply seen. Wedbush-in-MWMS backtest pending.
Next: Christian to confirm USDTHB now ticks; Exinity to say whether spikiness persists or send a timestamp; Wedbush-in-MWMS backtest result unconfirmed.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1788299416706969 https://mahifx.slack.com/archives/C0456LSHQQK/p1793997336044029

### chf-pairs-indicative — GBPCHF/CHFJPY unpriced at Sunday open (wide-spread suppression)
status: closed · since: 2026-12-27 · last: 2026-12-27 · closed: 2026-12-28
State: WSS took both indicative on wide spreads; CHFJPY firmed by 22:51Z and Mukhammad confirmed; Exinity will review max-spread thresholds.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1798411938173019

### velocity-xau-outage — Velocity stopped gold prices, rejections in Clients book
status: closed · since: 2026-12-24 · last: 2026-12-24 · closed: 2026-12-25
State: 12-24 09:19Z Louie flagged Clients-book rejections. Kate found the toxic pool held only velocity_defensive for XAUUSD, which stopped sending gold at 08:36:55Z; recovered by 09:42Z, no orders since 09:23Z.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1798105455498049

### wb-reactive-drop — WB feed sessions dropped ~06:02Z 12-24
status: closed · since: 2026-12-24 · last: 2026-12-24 · closed: 2026-12-25
State: Reactive WB feeds dropped ~06:02Z, refused from ~06:06, restored ~06:20Z; no trading impact. Exinity to ask Reactive for a cause, Mahi to check Beeks; none reported.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1798094742520619

### si-insti-hedger-risk — SI Insti XAU hedger sat on risk, position transfer period
status: closed · since: 2026-11-17 · last: 2026-11-17 · closed: 2026-12-21
State: No activity since 2026-11-17; assumed resolved.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1794939240360569

### reactive-feed-gap — Reactive LP price feeds stopped, no alerting
status: closed · since: 2026-11-10 · last: 2026-11-10 · closed: 2026-12-16
State: No activity since 2026-11-10; assumed resolved.
Refs: https://mahifx.slack.com/archives/C040V9LNKT5/p1794309815194049

### strd-partner-logon-gap — STRDPARTNER session disabled after sequence reset
status: closed · since: 2026-11-09 · last: 2026-11-09 · closed: 2026-12-25
State: merged into strd-feed-drops.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1794190632412229

### echo-tob-crash — Echo TOB errors on historical dates
status: closed · since: 2026-11-03 · last: 2026-11-03 · closed: 2026-12-23
State: No activity since 2026-11-03; assumed resolved (no root cause found).
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1793686599906029

### yield-sims-giraffe — Yield simulations on Exinity trade datasets
status: closed · since: 2026-10-05 · last: 2026-10-20 · closed: 2026-12-21
State: No activity since 2026-10-20; assumed resolved.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1792509715236449

### insti-exotics-pricing — Exotic pairs unpriced on Distribution_Insti_LDN
status: closed · since: 2026-10-15 · last: 2026-10-16 · closed: 2026-12-16
State: No Exinity reply since 2026-10-16; assumed resolved.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1792111952713259

### insti-book-moves — Insti routing, tag forwarding and position moves
status: closed · since: 2026-08-31 · last: 2026-10-12 · closed: 2026-12-16
State: No activity since 2026-10-12; assumed resolved.
Refs: https://mahifx.slack.com/archives/C0456LSHQQK/p1791828427289149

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
