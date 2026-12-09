---
slug: rostro
aliases: []
refs:
  vibepulse: ../VibePulse/.claude/clients/rostro.yaml
  billing: ../MahiProduct/data/billing/clients.json     # entry: rostro
  hosts: ../MahiProduct/data/client-hosts.json          # entry: rostro (also: easton for contracting entity)
  wiki: ../MahiProduct/wiki/clients/rostro.md
channels:
  internal-rostro: C08ALS66EDC
  mahi-rostro: C08AQKRU953
contacts:
  - {name: "Oliver Ryan", role: "Rostro trading ops (day-to-day): routing, hedger, books"}
  - {name: "Alexandre Goudergues", role: "ScopeMarkets (CY) trading ops: pricing, hedging, positions"}
  - {name: "Riz Dusoye", role: "Rostro trading ops: pricing models, PSM, Pulse, CMC/XAUFUT"}
  - {name: "Rahul Sanap", role: "ScopeMarkets ops: fill/slippage queries", confidence: low}
  - {name: "Andreas Christofi", role: "ScopeMarkets ops: FIX sessions, new books", confidence: low}
  - {name: "Abdullah Almasharfa", role: "ScopeMarkets ops: PXM connections, IC feeds", confidence: low}
  - {name: "Chrysovalantis Karageorgiou", role: "ScopeMarkets ops: PXM connector/account setup", confidence: low}
  - {name: "Manuel de Cara", role: "Rostro: Pulse/Athena data access", confidence: low}
  - {name: "Sam Steele", role: "Group Chief Strategy Officer at Rostro; commercial counterpart"}
  - {name: "Michael Ayres", role: "senior Rostro contact; named replacement after Lochlan left", confidence: low}
last_catchup: 2026-12-09T08:13:47Z
status: active
---

## Now
Relationship under strain: the 14 Oct CMC futures freeze cost ~178k; five pricing-integrity roadmap outcomes still lack owners and dates. New commercials signed 11 Nov ($150K repayment settlement over 15 months); Sam Steele meeting still to be rebooked. Rostro keeps adding IC sub-account books (sub 7 XAUUSD request 3 Dec; Kate considering charging) and wants index hedging at IC by default.
Recent: 8 Dec call: ladder LR on FA, $200/month sub-book fee, IC LD4 execution hub planned, Integral SI book in the new year. 7 Dec sub 7 XAUUSD book tested, live after EoD restart; 3 Dec pool restart failure left 13 FOK orders pending 20+ min (Mahi fault, explained). Sun 6 Dec Rostro's Centroid FIX sessions were down until 22:53 UTC (Beeks cross-connect ARP fault, same as Amana); Scope still wants a root cause and the B2B session and CMC index prices were not up. 4 Dec: Compass 26.4 upgrade staged for the weekend; NFP release value-add post (not client-ready).

## Streams

### commercials-reneg — Commercial renegotiation, value-add and relationship
status: open · since: 2026-08-19 · last: 2026-12-08
State: 8 Dec call: Rostro still plans to plug into Integral in the new year and run an SI book on that flow sent to HRP; Kate asked for trade data to run a sim. New sub books carry a $200/month channel fee (Alex okayed). New Rostro terms signed (Bonnie, 11 Nov); fees discounted by a $150K repayment settlement over 15 months. Sam Steele wants two sessions (crypto tool, equities portfolio tool); the 13 Nov meeting was postponed by Oliver. 3 Nov call: Rostro open to global LR capped at $5/M; considering pricing into Integral, Kate's early read (-$60/M inception) is poor. 1 Dec: Rostro again looking at Integral flow hedged to HRP; Alexandre meets them 2 Dec and will send trade data. Will Carter posted the November value-add report and email draft for Kate to sign off or hold. 3 Dec: Kate floated charging for extra sub books now the contract review is done.
4 Dec: Will posted an NFP value-add read (Net Mahi levers $71/M in the release vs $13/M baseline hour), flagged not client-ready (8% of fills off-market).
Next: Kate to reply signed off or hold on the November value-add report; Rostro to send Integral flow dataset; set up global LR (max $5/M); rebook the Sam Steele meeting (crypto tool, then equities).
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1787135711511859 https://mahifx.slack.com/archives/C08ALS66EDC/p1794388096504289 https://mahifx.slack.com/archives/C08ALS66EDC/p1796117456008219 https://mahifx.slack.com/archives/C08ALS66EDC/p1796725105282469

### ic-sub-books — IC sub-account rev-share books (SUB 5/9/10/11, C House, Sub SI House)
status: open · since: 2026-08-24 · last: 2026-12-08
State: 8 Dec: sub book channel fee of $200/month to be communicated to Rostro (Alex okayed; decision on charging made). 7 Dec: sub 7 XAUUSD book set up (XAUUSD only for now); Alexandre funded the sub, Kate's 1 oz test was confirmed good; an EoD restart is needed to go live (infra deploying hybridHedgerSub3). Rostro flow from specific counterparty tags is split into separate Compass books, each hedged via a dedicated hybridHedgerSub* to an IC_SUBS_* market through Scope's PXM Mahi_3 connection. Tag 251_* has FX, CFD, futures and "Sub SI House" books (rev share signed 13 Oct); sub 8 (XAU) funded 30 Oct; sub 11 live 2 Nov (indices direct to IC, rest via Mahi hedged to IC_SUBS_11) and going into the 15 min SI cycle (futures pending). 1 Dec: 16 oz of sub 11 gold futures trades sat uncleared (no IC_SUBS_11 XAUFUT-G price; cleared 13:30 UTC, cause not stated). hybridHedgerSISub1 shut down twice on order breaches (1-2 Dec; a sub 11 XAUUSD hedge took 3 min to cancel); Alexandre blames Internet connection problems. Kate added XAUFUT-G to marketInstruments on SIGNALS_INSTI_LDN; the skew-watch 1h/6h reads are inconclusive (no control), replay blocked. 3 Dec: Oliver asked for another book targeting sub 7 for XAUUSD only (VOL feed; 4 tags); Kate checking internally; Scope: MAHI_IC_SUBS_7 ready after EoD restart.
Next: Kate: tell Rostro about the $200/month fee, EoD restart then confirm sub 7 live; revert condition for the XAUFUT-G edit; SISub1 cancel delay; sub 11 XAUFUT-G IC_SUBS_11 price, sub 11 futures 15 min SI cycle, sub 11 XAG risk splitting to IC_SUBS_11, confirm HRP_Saxo, sub 8 go-live, MAHI_IC_SUBS_12 funded, send Sub SI House holding-period page.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1787569899244609 https://mahifx.slack.com/archives/C08AQKRU953/p1796304736385869 https://mahifx.slack.com/archives/C08AQKRU953/p1796649956101939

### ic-ld4-hub — IC LD4 execution hub / pricing session for Rostro
status: open · since: 2026-12-08 · last: 2026-12-08
State: IC is setting up an LD4 hub so Rostro executes from London (NY4 pricing kept) to shorten time to fill and avoid the FIX disconnection; hoped for weekend setup and testing early the week of 14 Dec. Scope says it is the same liquidity as NY4 delivered via IC's LD4 cross connect. Kate asked whether it is a relay of the NY4 book (else hedging off prices NY4 may not honour) and noted a separate order/market-data connection is possible, but moving all IC pricing to it means testing first on a dummy market; alternatively Rostro could do it in its own PXM hub. Kate's view: pricing-only change would not improve time to fill.
Next: Scope/IC to confirm relay vs separate book and the LD4 execution readiness; Mahi to test a new session on a dummy market if needed.
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1796725105282469 https://mahifx.slack.com/archives/C08AQKRU953/p1796747455831329

### fa-lr-cap-72-tag — Tag 72_0_n/a burst on FA stream: LR capped at $30/M, notional cap ladder
status: open · since: 2026-12-01 · last: 2026-12-08
State: 8 Dec call: Rostro happy to set up ladder LR using the notional cap, to be configured on the FA channel; Kate also floated up to $5/M counterparty LR on tags 148_ and 150_ without capping channel LR. Earlier: Alexandre said tag 72_0_n/a consumed FA liquidity ~10:21 UTC without much LR (4,800 oz in 1s). Kate: LR of $24/M applied; the SCOPE_X_FA cap is $30/M. Unlike the C book case (pending in-flight quantity priced the next order), orders were spaced so each priced near TOB and at most 900 oz stacked. A per-channel notional cap ladder (higher LR cap for larger tickets) was backtested by Mahi.
Next: Kate to set up the ladder LR on the FA channel and find a way to add counterparty LR (tags 148_, 150_) without capping channel LR.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796121310291529 https://mahifx.slack.com/archives/C08ALS66EDC/p1796725105282469

### si-hedger-clips — SI hedger XAUUSD: trial of 100 oz clips on IC (26 Nov)
status: open · since: 2026-11-26 · last: 2026-12-08
State: 8 Dec call: Riz asked for faster/more clips; wave gap is 100ms partly due to the 75ms last look, Kate will look at speeding it up, checking how 100 oz max clips performs and having the rule kick in from ~50k VaR. IC is setting up an LD4 execution hub for Rostro (NY4 pricing kept) to cut time to fill, hoped for weekend test (see ic-ld4-hub). Kate's analysis: over 4 weeks SI hedger gold trades of 100 oz or less cost about $15/M on IC vs about $73/M above 100 oz (IC shows ~100 oz at top of book). From 26 Nov hybridHedgerSI1 (XAUUSD only) sends waves of up to 100 oz 100ms apart when VaR is below ~30k; above that a new high VaR rule clears as before (up to 1,000 oz, 500ms). Expected cost ~$37/M to ~$33-34/M, ~1s slower clearing. SI1 bounced 10:52 UTC; judged on the next full days (US Thanksgiving 26 Nov). 1 Dec call: keep tuning max wave size; Kate bounced hybridHedgerSI1 and hybridHedgerOffBook1 at 11:52 UTC. Alexandre wants manual intervention; Kate: lower max VaR on the off-book hedger, force transfer and manual trading exist.
Next: Kate to review cost and clearance speed, then try 50ms and a ~50k VaR switch; revert if clearance slows too much.
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1795689120574719 https://mahifx.slack.com/archives/C08ALS66EDC/p1796725105282469

### tag-brokering-xau — Toxic tags brokered on gold (79_16_1502328, 90_15_praxis; 150_0_1102181_100076 on XAUFUT)
status: open · since: 2026-11-20 · last: 2026-12-08
State: 8 Dec: Alexandre asked where to broker tags under 173_ (the toxic ones, many of them, plus sharp tags and 98_1_*) to the non rev share pool in XAUUSD; Kate checked and adding 173_* to the existing override will do it, 98_1_* pending in the thread. Earlier: Alexandre asked to broker tags 79_16_1502328 and 90_15_praxis to non rev share on all instruments; Kate added them to the SI BOOK execution rule (20 Nov). 23 Nov he saw XAUFUT drifting on 150_0_1102181_100076 (looks like latency arb), got the green light to give it real market price and broker it, gold only; Kate: it is classified Broker&Don't B-Book&Signal Follow and she is setting up a rule. Gold futures flow routes to CMC and the pool override is CMC, so brokering GC to the IC pool needs an EOD restart.
Next: Kate to add 173_* to the override (and confirm 98_1_*); set up the 150_0_1102181_100076 brokering rule; Alexandre to say CMC or IC.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1795189621971919 https://mahifx.slack.com/archives/C08AQKRU953/p1795450753823659 https://mahifx.slack.com/archives/C08AQKRU953/p1796741967956879

### fok-firewall-breach — 3 Dec FOK orders pending 20+ min after liquidity pool failed to restart
status: open · since: 2026-12-07 · last: 2026-12-07
State: Abdullah (Scope) asked what triggered FIREWALL_BREACH and why FOK orders stayed pending (example EUR/USD sell 10k sent 22:03:41 UTC, cancelled 22:24:49). Rory's answer (15:43 UTC 7 Dec): Mahi's liquidity pool service did not restart cleanly in the 3 Dec 22:00 UTC break, so orders routed to it 22:00-22:15 went unacknowledged; the firewall times out IoC/FOK after 5s, and unconfirmed orders needed a manual check before cancel (22:24-22:29). 13 orders affected, none filled, no position.
Next: Mahi: whether the liquidity pool restart failure has a fix; Scope to accept the explanation.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796651676066989 https://mahifx.slack.com/archives/C08AQKRU953/p1796658234354679

### centroid-fix-outage — 6 Dec Centroid FIX sessions down at open (Beeks ARP fault)
status: open · since: 2026-12-06 · last: 2026-12-07
State: Rostro's Centroid FIX sessions (MAHI_B2C, _CENT, SI_B2C) did not connect from the 21:30 UTC open on 6 Dec; Oliver needed them up before the 23:00 gold open. Shyam found rostro-ln-trading-1 could not reach the Beeks cross-connect gateway on VLAN 2203 (same fault as Amana on Saturday, possibly a Beeks switch issue) and Beeks added a static ARP entry about 22:53 UTC; sessions logged on 22:53-22:56 and orders filled before the open. The Centroid B2B session was still not connected and CMC SP500/NAS100/WS30 index feeds had not started streaming (indicative prices); Scope emailed Centroid. 7 Dec 07:12 UTC Rakan asked for the root cause. Compass 26.4 was also upgraded that weekend.
Next: Mahi (Shyam/Kate): give Scope the root cause and Beeks follow-up; confirm B2B session and CMC index feeds recovered.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796593429000159 https://mahifx.slack.com/archives/C08AQKRU953/p1796627530888729

### cmc-futs-dropouts — CMC as sole futures LP: recurring dropouts and rejects
status: open · since: 2026-08-26 · last: 2026-12-03
State: CMC is the only LP pricing gold futures (and XAUFUT, indices), so each dropout (25 Aug, 5 Oct, 29 Oct) leaves no price or fill. 10-11 Nov: Oliver approved DOWFUT/SPXFUT/NDXFUT hedging and pricing on IC_MARKETS. 23 Nov: XAUFUT-G maps to GC.G27; CMC market hedger max size raised to 200. Hedge step-size problem recurred 25 Nov: PXM rejected a GC.Z26 limit sell on MAHI_CMC (size 213.35, step=1.0). 3 Dec: IC now streams a CMC-based index price; Alexandre wants a hedging pool for NDXUSD/DOWUSD/SPXUSD with IC default and some tags to CMC. Kate: LIQUIDITY_POOL_CMC/_IC exist (limited for pooled hedged flow), proposed a call; IC DOW drifted above CMC since ~08:45 UTC, Alexandre asking IC why.
Next: Kate/Alexandre: call on index pool and tag split; Alexandre: IC on DOW drift; Isaac/Kate to fix GC.Z26 hedge size rounding to step 1.0; Kate to apply futures brokering-rule changes after the EOD restart and watch IC rejections; Rostro to confirm IC hedging min quantities, futures widening and that Jump stays off as XAUFUT reference; Alex to fix NDXFUT-Z mapping in PXM.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1787733565831759 https://mahifx.slack.com/archives/C08AQKRU953/p1795442353264769 https://mahifx.slack.com/archives/C08AQKRU953/p1795592107310689 https://mahifx.slack.com/archives/C08AQKRU953/p1796293456618149

### vip-fx-quality — VIP FX hedge-fund client: EURUSD/USDJPY slippage and stale quotes
status: open · since: 2026-12-01 · last: 2026-12-01
State: Alexandre asked if liquidity changed on the VIP model for EURUSD and USDJPY; Oliver: the hedge-fund client facing the stream reports bad EURUSD slippage last week and quotes stale over 500ms 33% of the time. Kate: no changes on Mahi's side; she is going through trades and market-data ticks.
Next: Kate to report what the trades and ticks show.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796134741782799 https://mahifx.slack.com/archives/C08AQKRU953/p1796141564487229

### fx-usd-short-pnl — 30 Nov FX loss ~17k on SI from USD short, PnL comparison
status: open · since: 2026-11-30 · last: 2026-12-01
State: Alexandre reported a ~17k FX loss on 30 Nov on small volume (110M EURUSD) that looks like a short USD position rather than trading, and asked for an FX PnL decomposition page and a way to cut that exposure. Kate noted Mahi's FX book PnLs include XAUUSD and show a much smaller move; Kate asked Alexandre to confirm his coverage table matches Mahi's books. 1 Dec call: Riz thinks some meta markouts were stuck; Kate found Mahi probably held a USDCHF position over the weekend because the Friday_Close hedging rules only had EURCHF, and added USDCHF (digging further).
Next: Kate to finish the USDCHF/Friday_Close check and reconcile Mahi book PnL with Rostro's figure.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796062020624779 https://mahifx.slack.com/archives/C08ALS66EDC/p1796125852852559

### c-book-lr-price — C book slippage: execution channel price differs from streamed price
status: open · since: 2026-10-16 · last: 2026-11-26
State: C book client complained of slippage on 15 Oct gold. On the multi-channel SCOPE_X_FA session, XAUUSD orders from 122_0_* and 117_27* execute on C_CLIENTS and take its LR, but the streamed price carries only SCOPE_X_FA's LR. Options: XAUUSD.c with extra bridge routing, or a global per-process LR; Isaac disabled LR on C_CLIENTS meanwhile.
26 Nov: a 122_0_3518 market order filled at 3534.22 vs PXM ask 3534.04. Rory: the order executes on a separate channel whose offer was already 3534.22 on arrival; price improvement is off on the SI_REV_SHARE Catch-All profile, so the fill is the worse of that and the post-hold 3534.13. Mahi is looking into why the channels differed;
Next: Rory/Mahi to explain the channel price gap; Rostro to decide between XAUUSD.c routing and global LR.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1792138607035239 https://mahifx.slack.com/archives/C08AQKRU953/p1795697422179069 https://mahifx.slack.com/archives/C08AQKRU953/p1795708841519419

### index-widen-cmc — INV model widens indices when CMC widens (NDX, DOW, SPX, G30)
status: open · since: 2026-11-23 · last: 2026-11-23
State: After NDXUSD stopped across LPs at 14:27 UTC, Alexandre asked for spreads to widen when the input source widens. Kate set BMSL and MWMS rules on NDXUSD (INV model, SI only) and then DOWUSD, SPXUSD, G30EUR: at top of book widen to CMC's spread if CMC is wider by more than 0.2 (DOW, NDX, SPX) or 0.7 (G30); past top of book (21+, SPX 201+) never tighter than CMC at the same size. Live 16:09 UTC after pricer bounce.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1795445592491399 https://mahifx.slack.com/archives/C08AQKRU953/p1795446161959399 https://mahifx.slack.com/archives/C08AQKRU953/p1795450352532299

### ndxfut-quote-pulls — NDXFUT-Z/NDXUSD quotes withdrawn ~5s at US data releases (6-12 Nov)
status: open · since: 2026-11-17 · last: 2026-11-23
State: Rahul (Scope) reported a client complaint of NDXFUT-Z rejections; FIX logs show bid and ask withdrawn for about 5s on 6, 10 and 12 Nov (13:30 UTC data releases). Price Forensics showed quotes stopped on all LP feeds: upstream, likely an exchange pause. Recurred 23 Nov 14:27-14:30 UTC (NDXUSD stopped across LPs, Kate saw it elsewhere); see index-widen-cmc.
Next: Scope to take the exchange-pause question to IC Markets; Mahi to say if any quote-pull protection applies.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1794947379209009 https://mahifx.slack.com/archives/C08AQKRU953/p1794951936819419 https://mahifx.slack.com/archives/C08AQKRU953/p1795444054347649

### invast-hedge-cancels — Invast cancelling hedge limit orders and tag 163_0_900235
status: open · since: 2026-11-18 · last: 2026-11-19
State: Scope saw Mahi XAU/EUR hedge limits on MAHI_INVAST_RETAIL blocked: Invast returns PROVIDER_CANCEL despite showing liquidity, and repeated cancels raise rejectCount (10ms TTL). Invast confirmed tag 163_0_900235 executes against a different defensive feed; Kate blacklisted it from the hedger (18 Nov) and four more high-reject tags on 19 Nov at Alexandre's request. Quote blocking at Invast unchanged.
Next: Scope to ask Invast why it does not fill against shown liquidity; Kate to watch whether blocking persists.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1794998625174079 https://mahifx.slack.com/archives/C08AQKRU953/p1795091861719799 https://mahifx.slack.com/archives/C08AQKRU953/p1795092176898129

### vip-trial-skew — VIP end-client final trial: skew off on USDJPY/EURUSD
status: open · since: 2026-10-30 · last: 2026-11-19
State: The end client behind tag ending 100029 (most VIP USDJPY/EURUSD flow) is on its last trial week with Scope; skew is per price stream, so Kate turned skew off on USDJPY and EURUSD on the VIP feed. Alternative: skew on with this tag's trades excluded from the signals. 19 Nov Alexandre asked to check EURUSD VIP skew is off; Kate will double check config and asked for a sample or timestamp.
Next: Kate to double check EURUSD VIP skew is off and review skew after the trial; Alexandre to supply the client's sample/timestamp.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1793361779461789 https://mahifx.slack.com/archives/C08AQKRU953/p1795094040215509 https://mahifx.slack.com/archives/C08AQKRU953/p1795094125777979

### si-xau-sim — Internal sim: XAUUSD SI book loses money on classified flow (18 Nov)
status: open · since: 2026-11-18 · last: 2026-11-18
State: Kate's sim (28 Jul-16 Nov): SI book loses $316k-$522k at every off-book setting. Classified flow earns $25.8/M spread vs $35.3/M hedge cost; arb and signal-follow go negative within seconds. Lever: broker arb ($10.3B) and signal-follow ($8.1B) flow, mostly internalised today via the Force Internalise: VIP profiles.
Next: Kate to continue the hedging-cost analysis; check the VIP price-improvement commitment before changing the VIP internalise profiles.
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1795008610871149 https://mahifx.slack.com/archives/C08ALS66EDC/p1795008638687359

### gbpnzd-roll-price — GBPNZD continuity-pool fallback at roll and continuity markup
status: open · since: 2026-11-10 · last: 2026-11-13
State: GBPNZD fell back to the continuity pool at 22:01 UTC on 2 Nov, and on the 11 Nov roll the INV model dropped out under 0.5s; the pool priced ~42 pips wide vs ~90 for the model and six 127_ accounts bought 1.8M within 30ms. Kate proposed raising the continuity markup (now $50/M) in roll and twilight windows on A_CLIENTS and SCOPE_X_RETAIL/INSTI/VIP; Alexandre agreed, Riz asked to apply it 13 Nov.
Next: Kate to apply the continuity markups.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1794306214114219 https://mahifx.slack.com/archives/C08AQKRU953/p1794507216428059 https://mahifx.slack.com/archives/C08AQKRU953/p1794545552790469

### adaptive-skew-pitch — Move Rostro onto adaptive skew after NFP
status: watching · since: 2026-11-06 · last: 2026-11-06
State: No activity since 2026-11-06; kept as watching, owner still needed. Will Carter: Rostro's B_INSTI_VIP book barely moved on the 6 Nov NFP release (skew ~$3/M, LR $4/M, $56M volume) versus much larger skew and LR at other clients. He proposes replaying the release on a sim with adaptive skew and switching on the measured result. Skew is off on USDJPY/EURUSD for the VIP trial (see vip-trial-skew).
Next: owner needed for the adaptive-skew sim; Kate reviewing the skew set-up.
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1793975301078089 https://mahifx.slack.com/archives/C08ALS66EDC/p1793980120503819

### position-breaks — Position breaks and position recs
status: watching · since: 2026-09-04 · last: 2026-11-05
State: No activity since 2026-11-05; watching, breaks may be resolved. 28 Oct Kate booked rev share positions to fix long-term Centroid breaks. 5 Nov Alexandre flagged a 2k GBPJPY break on the SI book vs Scope's coverage account; Rory asked for its position, no answer seen.
Next: Riz to confirm whether top-up allowed was intended on the rule; Oliver to rec CLIENTS_NET; Alexandre to share the GBPJPY coverage position; Cameron to roll out the VaR alerting.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1788504725919689 https://mahifx.slack.com/archives/C08ALS66EDC/p1793199991187849 https://mahifx.slack.com/archives/C08AQKRU953/p1793892499283759

### pxm-order-handling — PXM order splitting, boost, latency and tick throttle
status: watching · since: 2026-09-30 · last: 2026-10-30
State: Watching: no Slack activity since 30 Oct. PXM splits large FA/VIP orders into tier-sized clips so fills land near TOB. PXM boost off suits limit orders but market orders then sweep; LR is ruled out by the no-slippage agreement. Client latency traced to tick throttles (Mahi VIP 2 per 10ms, PXM 1 per ms); Alexandre will lower the PXM sampling interval (5 to 3) and Mahi ticks per 10ms at 7.
Next: PXM/Alex on pass-through or per-order-type boost; Kate to review tick publishing after the sampling change and check Mahi-side protective throttling before Rostro changes the PXM throttle.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1790776376391349 https://mahifx.slack.com/archives/C08ALS66EDC/p1791883456395629 https://mahifx.slack.com/archives/C08AQKRU953/p1793361779461789

### pxm-connections — PrimeXM connections, LP list and feeds
status: watching · since: 2026-09-04 · last: 2026-10-27
State: No Slack activity since 27 Oct. The VIP price session in PXM never requests XAGUSD, so Alex sees the INV book on VIP silver.
Next: Alexandre to add XAG/USD to the VIP price session in PXM; Alexandre to share target XAGUSD spreads/widening if he wants Kate to check the setup.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1788508022729149 https://mahifx.slack.com/archives/C08AQKRU953/p1793051109437589 https://mahifx.slack.com/archives/C08AQKRU953/p1793109730716639

### cmc-spx-freeze — 14 Oct CMC SPX/NDX freeze, RCA and evidence pack
status: watching · since: 2026-10-14 · last: 2026-10-20
State: CMC's SPX price froze 12:18-12:34 UTC while IC and Jump fell ~38 points; loss ~178k. CMC stayed connected and its size changes reset the stuck-filter's 10 min clock: upstream failure plus a Mahi protection gap. Andrew put five outcomes on roadmap 7.2-PI-1 to 5 (frozen-price detection, divergence alert first, replay-validated quote pull, hedge availability, Jump/CMC recovery reconciliation). 20 Oct: CMC gave no rebate. No Slack activity since; outcomes still lack owners or dates.
Next: roadmap owners and dates for 7.2-PI-1 to 5.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1791981542846109 https://mahifx.slack.com/archives/C08ALS66EDC/p1792139709277749 https://mahifx.slack.com/archives/C08ALS66EDC/p1792490159068509

### news-fill-queries — News-release widening and slippage queries (CPI 10 Nov, NFP 4 Dec)
status: closed · since: 2026-12-04 · last: 2026-12-04 · closed: 2026-12-07
State: 4 Dec: VIP VOL layers widened to $10-26 at NFP via benchmarkMinimumSpread (Invast ~$18-21 wide); Alexandre chose to leave config. Rahul's 10 Nov CPI slippage query answered as in line with LP liquidity (market order). 3 Dec EURUSD stale window judged thin market (Rory).
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796401154626499

### xau-vip-vol-slippage — Last look: 30 Nov XAU VIP-VOL slippage complaint (1 Dec)
status: closed · since: 2026-12-01 · last: 2026-12-01 · closed: 2026-12-02
State: Kate showed four 30 Nov XAUUSD VIP-VOL orders with negative maker slippage were all last look; Rahul accepted. Alexandre added INSTI VIP execution rules for more last look on a latency-arb tag; set-up confirmed.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796162311106799

### mfp-xau-reject — HRP_MFP_Trading rejected an XAU order (24 Nov)
status: closed · since: 2026-11-24 · last: 2026-11-24 · closed: 2026-11-27
State: Kate cleared the risk to other venues after the cancel; MFP filled afterwards. Resolved.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1795528641864379

### rostro-tickstore-disk — Tickstore disk nearly full after hung S3 uploader (19-20 Nov)
status: closed · since: 2026-11-19 · last: 2026-11-20 · closed: 2026-12-07
State: Hung uploader killed 20 Nov, no tick data lost.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1795185855681029

### tag-254-slippage — 254_* tags complaining of slippage, brokered to non rev share
status: closed · since: 2026-11-19 · last: 2026-11-19 · closed: 2026-12-07
State: No activity since 2026-11-19; assumed resolved (INSTI VIP rule brokers classified 254_0_* tags).
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1795094232163479

### xagusd-v-ic-stale — XAGUSD.v latency complaint traced to stale IC feed (18 Nov)
status: closed · since: 2026-11-18 · last: 2026-11-19 · closed: 2026-12-07
State: No activity since 2026-11-19; assumed resolved (XAGUSD.v tracks stale IC feed; IC to link via PXM NY4).
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1795098207570049

### fill-queries — Client execution, slippage and rejection queries
status: closed · since: 2026-08-27 · last: 2026-11-19 · closed: 2026-11-27
State: Resolved (off-market limit reject accepted 19 Nov).
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1795090566237569

### latency-edge-143 — Client 143_0_9963 latency-edge trades and slower Mahi price update
status: closed · since: 2026-11-17 · last: 2026-11-17 · closed: 2026-12-07
State: No activity since 2026-11-17; assumed resolved (longer last look offered on 143_0_9963).
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1794929593046499

### fx-pnl-drop — SI/non-rev-share FX PnL drops (10-12 Nov) and exposure query
status: closed · since: 2026-11-11 · last: 2026-11-12 · closed: 2026-12-07
State: merged into fx-usd-short-pnl.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1794507740719929

### hedger-cp-tag — Hybrid hedger orders to IC lost the HybridHedger counterparty tag
status: closed · since: 2026-11-11 · last: 2026-11-11 · closed: 2026-12-07
State: No activity since 2026-11-11; assumed resolved (config can restore the fixed HybridHedger tag).
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1794415781616949

### exec-rule-requests — Execution rule and routing requests (brokered vs internalised)
status: closed · since: 2026-08-18 · last: 2026-11-04 · closed: 2026-12-07
State: No activity since 2026-11-04; assumed resolved, later per-tag requests live in tag-brokering-xau and ndxfut streams.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1793806802597919

## Arc
- 2025 — Rostro live on Compass (per Kate, 2026-09-14, sanity check disabled before go-live)
- 2026-05 — Lochlan, key contact championing Mahi, left Rostro for OZ; Saul Knapp left for MAS Markets
- 2026-07-14 — oil reference-feed incident (~$350k client loss) raised by Rostro; Mahi offers no goodwill
- 2026-07-30 — Sam Steele intro meeting; wants documented safeguards, not reimbursement
- 2026-08-25 — commercial renegotiation and joint PR started at Rostro's request
- 2026-09-15 — Rostro did not sign the new commercials draft ("a no from the board")
- 2026-10-14 — PSM live on INV; CMC SPX freeze costs ~178k, treated as relationship-level risk
- 2026-10-16 — Andrew accepts five pricing-integrity outcomes from the CMC freeze RCA onto the roadmap
- 2026-10-20 — Rostro accepts new commercials with a $150K repayment settlement over 15 months
- 2026-11-11 — new Rostro terms signed
- 2026-12-06 — Centroid FIX sessions down at the open (Beeks ARP fault); restored 22:53 UTC before gold open
