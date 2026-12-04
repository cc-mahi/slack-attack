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
last_catchup: 2026-12-04T08:14:55Z
status: active
---

## Now
Relationship under strain: the 14 Oct CMC futures freeze cost ~178k; five pricing-integrity roadmap outcomes still lack owners and dates. New commercials signed 11 Nov ($150K repayment settlement over 15 months); Sam Steele meeting still to be rebooked. Rostro keeps adding IC sub-account books (sub 7 XAUUSD request 3 Dec; Kate considering charging) and now wants index hedging at IC by default.
Recent: 1 Dec: FX PnL drop likely a USDCHF weekend hold; LR cap ($30/M on FA) let a burst through, cap ladder being backtested. 2 Dec: sub 11 hedge cancel took 3 min and shut SISub1 down again.

## Streams

### ic-sub-books — IC sub-account rev-share books (SUB 5/9/10/11, C House, Sub SI House)
status: open · since: 2026-08-24 · last: 2026-12-03
State: Rostro flow from specific counterparty tags is split into separate Compass books, each hedged via a dedicated hybridHedgerSub* to an IC_SUBS_* market through Scope's PXM Mahi_3 connection. Tag 251_* has FX, CFD, futures and "Sub SI House" books (rev share signed 13 Oct); sub 8 (XAU) funded 30 Oct; sub 11 live 2 Nov (indices direct to IC, rest via Mahi hedged to IC_SUBS_11) and going into the 15 min SI cycle (futures pending). 1 Dec: Oliver saw 16 oz of 30 Nov sub 11 gold futures trades uncleared; Kate found no IC_SUBS_11 price for XAUFUT-G (cleared 13:30 UTC, root cause not stated). hybridHedgerSISub1 went down on an order breach after Kate bounced the process; Cameron brought it back, no order seen in logs. 2 Dec 15:20 UTC: a sub 11 XAUUSD 1 oz hedge took 3 min to get its cancel and HybridHedgerSISub1 shut down again (Cameron: same issue). Alexandre: cancelled in PXM, blames Internet connection problems, will reduce on IC to match. Kate added XAUFUT-G to marketInstruments on SIGNALS_INSTI_LDN; the skew-watch 1h/6h reads are inconclusive (no control), replay blocked. 3 Dec: Oliver asked for another book targeting sub 7 for XAUUSD only (VOL feed; 4 tags); Kate checking internally; Scope: MAHI_IC_SUBS_7 ready after EoD restart. Internally Kate notes sub books were added free during contract review and could now be charged.
Next: Kate: reply on sub 7 XAUUSD book, decide on charging for sub books; revert condition for the XAUFUT-G edit; SISub1 cancel delay; sub 11 XAUFUT-G IC_SUBS_11 price, sub 11 futures 15 min SI cycle, sub 11 XAG risk splitting to IC_SUBS_11, confirm HRP_Saxo, sub 8 go-live, MAHI_IC_SUBS_12 funded, send Sub SI House holding-period page.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1787569899244609 https://mahifx.slack.com/archives/C08AQKRU953/p1793968140238289 https://mahifx.slack.com/archives/C08AQKRU953/p1796304736385869

### commercials-reneg — Commercial renegotiation, value-add and relationship
status: open · since: 2026-08-19 · last: 2026-12-03
State: New Rostro terms signed (Bonnie, 11 Nov); fees discounted by a $150K repayment settlement over 15 months. Sam Steele wants two sessions (crypto tool, equities portfolio tool); the 13 Nov meeting was postponed by Oliver. 3 Nov call: Rostro open to global LR capped at $5/M; considering pricing into Integral, Kate's early read (-$60/M inception) is poor. 1 Dec: Rostro again looking at Integral flow hedged to HRP; Alexandre meets them 2 Dec and will send trade data. Will Carter posted the November value-add report and email draft for Kate to sign off or hold. 3 Dec: Kate floated charging for extra sub books now the contract review is done.
Next: Kate to reply signed off or hold on the November value-add report; Rostro to send Integral flow dataset; set up global LR (max $5/M); rebook the Sam Steele meeting (crypto tool, then equities).
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1787135711511859 https://mahifx.slack.com/archives/C08ALS66EDC/p1794388096504289 https://mahifx.slack.com/archives/C08ALS66EDC/p1796117456008219 https://mahifx.slack.com/archives/C08ALS66EDC/p1796305035185409

### cmc-futs-dropouts — CMC as sole futures LP: recurring dropouts and rejects
status: open · since: 2026-08-26 · last: 2026-12-03
State: CMC is the only LP pricing gold futures (and XAUFUT, indices), so each dropout (25 Aug, 5 Oct, 29 Oct) leaves no price or fill. 10-11 Nov: Oliver approved DOWFUT/SPXFUT/NDXFUT hedging and pricing on IC_MARKETS (brokered rules stay on CMC); all futures go to IC for now. 23 Nov: XAUFUT-G maps to GC.G27; CMC market hedger max size raised to 200. The hedge step-size problem (13 Nov) recurred 25 Nov 07:33 UTC: PXM rejected a GC.Z26 limit sell on MAHI_CMC (size 213.35, step=1.0); Isaac Dann checking. 3 Dec: IC now streams a CMC-based index price; Alexandre wants a hedging pool for NDXUSD/DOWUSD/SPXUSD with IC default and some tags to CMC. Kate: LIQUIDITY_POOL_CMC/_IC exist (easy for STP, limited for pooled hedged flow; slippage likely as IC and CMC price on different bases), proposed a call; IC DOW drifted above CMC since ~08:45 UTC, Alexandre asking IC why.
Next: Kate/Alexandre: call on index pool and tag split; Alexandre: IC on DOW drift; Isaac/Kate to fix GC.Z26 hedge size rounding to step 1.0; Kate to apply futures brokering-rule changes after the EOD restart and watch IC rejections; Rostro to confirm IC hedging min quantities, futures widening and that Jump stays off as XAUFUT reference; Alex to fix NDXFUT-Z mapping in PXM.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1787733565831759 https://mahifx.slack.com/archives/C08AQKRU953/p1795442353264769 https://mahifx.slack.com/archives/C08AQKRU953/p1795592107310689 https://mahifx.slack.com/archives/C08AQKRU953/p1796293456618149

### fa-lr-cap-72-tag — Tag 72_0_n/a burst on FA stream: LR capped at $30/M, notional cap ladder
status: open · since: 2026-12-01 · last: 2026-12-01
State: Alexandre said tag 72_0_n/a consumed a lot of FA stream liquidity around 10:21 UTC without much LR or sweeping the book (4,800 oz in 1s). Kate: Mahi captured $24/M LR between 10:20-10:30; LR applied but the SCOPE_X_FA cap is $30/M. Unlike the C book case (pending in-flight quantity priced the next order), orders were spaced so each priced near TOB and at most 900 oz stacked. Fix under test: a per-channel notional cap ladder that raises the LR cap for larger tickets only; Mahi is backtesting bands on SCOPE_X_FA large-ticket volume.
Next: Kate to come back with cap ladder suggestions.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796121310291529 https://mahifx.slack.com/archives/C08AQKRU953/p1796125554342829

### vip-fx-quality — VIP FX hedge-fund client: EURUSD/USDJPY slippage and stale quotes
status: open · since: 2026-12-01 · last: 2026-12-01
State: Alexandre asked if liquidity changed on the VIP model for EURUSD and USDJPY; Oliver: the hedge-fund client facing the stream reports bad EURUSD slippage last week and quotes stale over 500ms 33% of the time. Kate: no changes on Mahi's side; she is going through trades and market-data ticks.
Next: Kate to report what the trades and ticks show.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796134741782799 https://mahifx.slack.com/archives/C08AQKRU953/p1796141564487229

### fx-usd-short-pnl — 30 Nov FX loss ~17k on SI from USD short, PnL comparison
status: open · since: 2026-11-30 · last: 2026-12-01
State: Alexandre reported a ~17k FX loss on 30 Nov on small volume (110M EURUSD) that looks like a short USD position rather than trading, and asked for an FX PnL decomposition page and a way to cut that exposure. Kate noted Mahi's FX book PnLs include XAUUSD and show a much smaller move; Alexandre posted his coverage table (SI flow, MTM 22:00 to 22:00 UTC) and Kate asked him to confirm it matches Mahi's CLIENTS_NET, SI_BOOK_NET, NON_REV_SHARE and SUB books. 1 Dec call: Riz thinks some meta markouts were stuck; Kate found Mahi probably held a USDCHF position over the weekend because the Friday_Close hedging rules only had EURCHF, and added USDCHF (digging further).
Next: Kate to finish the USDCHF/Friday_Close check and reconcile Mahi book PnL with Rostro's figure.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796062020624779 https://mahifx.slack.com/archives/C08ALS66EDC/p1796125852852559

### si-hedger-clips — SI hedger XAUUSD: trial of 100 oz clips on IC (26 Nov)
status: open · since: 2026-11-26 · last: 2026-12-01
State: Kate's analysis: over 4 weeks SI hedger gold trades of 100 oz or less cost about $15/M on IC vs about $73/M above 100 oz (IC shows ~100 oz at top of book). From 26 Nov hybridHedgerSI1 (XAUUSD only) sends waves of up to 100 oz 100ms apart when VaR is below ~30k; above that a new high VaR rule clears as before (up to 1,000 oz, 500ms). Expected cost ~$37/M to ~$33-34/M, ~1s slower clearing. SI1 bounced 10:52 UTC; judged on the next full days (US Thanksgiving 26 Nov). 1 Dec call: keep tuning max wave size; Kate bounced hybridHedgerSI1 and hybridHedgerOffBook1 at 11:52 UTC. Alexandre wants manual intervention; Kate: lower max VaR on the off-book hedger, force transfer and manual trading exist.
Next: Kate to review cost and clearance speed, then try 50ms and a ~50k VaR switch; revert if clearance slows too much.
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1795689120574719 https://mahifx.slack.com/archives/C08ALS66EDC/p1796125852852559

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

### tag-brokering-xau — Toxic tags brokered on gold (79_16_1502328, 90_15_praxis; 150_0_1102181_100076 on XAUFUT)
status: open · since: 2026-11-20 · last: 2026-11-23
State: Alexandre asked to broker tags 79_16_1502328 and 90_15_praxis to non rev share on all instruments; Kate added them to the SI BOOK execution rule (20 Nov). 23 Nov he saw XAUFUT drifting on 150_0_1102181_100076 (looks like latency arb), got the green light to give it real market price and broker it, gold only; Kate: it is classified Broker&Don't B-Book&Signal Follow and she is setting up a rule. Gold futures flow routes to CMC and the pool override is CMC, so brokering GC to the IC pool needs an EOD restart.
Next: Kate to set up the 150_0_1102181_100076 brokering rule; Alexandre to say CMC or IC.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1795189621971919 https://mahifx.slack.com/archives/C08AQKRU953/p1795450268571809 https://mahifx.slack.com/archives/C08AQKRU953/p1795450753823659

### ndxfut-quote-pulls — NDXFUT-Z/NDXUSD quotes withdrawn ~5s at US data releases (6-12 Nov)
status: open · since: 2026-11-17 · last: 2026-11-23
State: Rahul (Scope) reported a client complaint of NDXFUT-Z rejections; FIX logs show bid and ask withdrawn for about 5s on 6, 10 and 12 Nov (13:30 UTC data releases). Daria showed in Price Forensics that quotes stopped on all LP feeds, so upstream, likely an exchange-level pause. Recurred 23 Nov 14:27-14:30 UTC (NDXUSD stopped across LPs, Kate saw it elsewhere); see index-widen-cmc.
Next: Scope to take the exchange-pause question to IC Markets; Mahi to say if any quote-pull protection applies.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1794947379209009 https://mahifx.slack.com/archives/C08AQKRU953/p1794951936819419 https://mahifx.slack.com/archives/C08AQKRU953/p1795444054347649

### rostro-tickstore-disk — Tickstore disk nearly full after hung S3 uploader (19-20 Nov)
status: open · since: 2026-11-19 · last: 2026-11-20
State: The S3 tick-data uploader on rostro-ln-trading-1 hung 19 Nov (likely a DNS blip), leaving 2.5G free; Daria killed it 20 Nov and the backlog cleared with no tick data lost. No other hosts affected.
Next: deploy the uploader timeout fix (infra PR 1101).
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1795156381462139 https://mahifx.slack.com/archives/C08AQKRU953/p1795185855681029

### tag-254-slippage — 254_* tags complaining of slippage, brokered to non rev share
status: open · since: 2026-11-19 · last: 2026-11-19
State: Alexandre asked Mahi to check 254_* tags complaining of slippage and brokered to non rev share. Kate: an INSTI VIP rule on 254_0_* brokers broker, signal-follow and arb classified tags.
Next: Rory/Kate to check the 254_* tags; Alexandre to decide whether to change the rule for them.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1795092988483999 https://mahifx.slack.com/archives/C08AQKRU953/p1795094232163479

### xagusd-v-ic-stale — XAGUSD.v latency complaint traced to stale IC feed (18 Nov)
status: open · since: 2026-11-18 · last: 2026-11-19
State: For a client XAGUSD latency complaint Kate found XAGUSD.v matches the IC Markets feed tick for tick, not Mahi prices; IC went stale several times (worst 11:41:44-11:42:19 UTC 18 Nov) while Mahi followed the market. 19 Nov (internal): occasional IC to Rostro PXM disconnects from quotes backing up over the internet link; IC will connect to a PXM NY4 server linked to Rostro's PXM LD4 server.
Next: Alexandre to confirm the XAGUSD.v bridge mapping; IC/PXM NY4 link to be set up.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1795018184572319 https://mahifx.slack.com/archives/C08AQKRU953/p1795024174062499 https://mahifx.slack.com/archives/C08ALS66EDC/p1795098207570049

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
State: Kate's sim (28 Jul-16 Nov): the SI book would lose $316k-$522k at every off-book setting. Classified flow earns $25.8/M spread vs $35.3/M hedge cost; arb and signal-follow go negative within seconds. Lever: broker arb ($10.3B) and signal-follow ($8.1B) flow, mostly internalised today via the Force Internalise: VIP profiles.
Next: Kate to continue the hedging-cost analysis; check the VIP price-improvement commitment before changing the VIP internalise profiles.
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1795008610871149 https://mahifx.slack.com/archives/C08ALS66EDC/p1795008638687359

### latency-edge-143 — Client 143_0_9963 latency-edge trades and slower Mahi price update
status: open · since: 2026-11-17 · last: 2026-11-17
State: Alexandre says 143_0_9963 trades a latency edge and Mahi pricing moves a few ms after other LPs. Kate: the client chased stale prices and neither paid off (last look re-priced the sell); she offered a longer last look on this account. Alexandre wants faster pricing.
Next: Kate to come back on whether pricing updates can be faster; Rostro to ask if it wants longer last look for 143_0_9963.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1794919372167019 https://mahifx.slack.com/archives/C08AQKRU953/p1794929593046499

### gbpnzd-roll-price — GBPNZD continuity-pool fallback at roll and continuity markup
status: open · since: 2026-11-10 · last: 2026-11-13
State: GBPNZD fell back to the continuity pool at 22:01 UTC on 2 Nov, and on the 11 Nov roll the INV model dropped out under 0.5s: the pool priced about 42 pips wide vs about 90 for the model, six 127_ accounts bought 1.8M within 30ms and Mahi hedged at roll spreads. Kate proposed raising the continuity markup (now $50/M) in roll (21:59-23:00 UTC: $1,000/M NZD/CHF crosses, $500/M other crosses, $300/M majors) and twilight windows on A_CLIENTS and SCOPE_X_RETAIL/INSTI/VIP; Alexandre agreed, Riz asked to apply it 13 Nov.
Next: Kate to apply the continuity markups.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1794306214114219 https://mahifx.slack.com/archives/C08AQKRU953/p1794507216428059 https://mahifx.slack.com/archives/C08AQKRU953/p1794545552790469

### fx-pnl-drop — SI/non-rev-share FX PnL drops (10-12 Nov) and exposure query
status: open · since: 2026-11-11 · last: 2026-11-12
State: Alexandre reported FX down ~10k (10 Nov), 5k (11 Nov) and ~20k (12 Nov) on small volume. Kate traced 12 Nov partly to the GBPNZD roll fallback (see gbpnzd-roll-price) and the gold part to an off-book long; his -43.5M summed USD exposure is not open exposure. The 11 Nov ~5k drop was never explained. The 10 Nov CPI FI PL drop was a skew-benchmark artefact; Alexandre's question whether it is only reporting got no answer.
Next: Rory/Kate to answer the CPI question and the 11 Nov cause if still wanted.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1794393610189339 https://mahifx.slack.com/archives/C08AQKRU953/p1794507740719929

### hedger-cp-tag — Hybrid hedger orders to IC lost the HybridHedger counterparty tag
status: open · since: 2026-11-11 · last: 2026-11-11
State: Alexandre saw no HybridHedger-tagged trades since 9 Nov and reads a client tag on IC hedges as brokered hedging. Kate: since the post-maintenance restart the SI-book hybrid hedger sends the most recent client trade's counterparty instead of HybridHedger; config can restore it (needs a hedger restart).
Next: Alexandre to decide on restoring the fixed HybridHedger tag.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1794393367585939 https://mahifx.slack.com/archives/C08AQKRU953/p1794415781616949

### adaptive-skew-pitch — Move Rostro onto adaptive skew after NFP
status: open · since: 2026-11-06 · last: 2026-11-06
State: Will Carter: Rostro's B_INSTI_VIP book barely moved on the 6 Nov NFP release (skew ~$3/M, LR $4/M, $56M volume) versus much larger skew and LR at other clients. He proposes replaying the release on a sim with adaptive skew and switching on the measured result. Skew is off on USDJPY/EURUSD for the VIP trial (see vip-trial-skew).
Next: owner needed for the adaptive-skew sim; Kate reviewing the skew set-up.
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1793975301078089 https://mahifx.slack.com/archives/C08ALS66EDC/p1793980120503819

### position-breaks — Position breaks and position recs
status: open · since: 2026-09-04 · last: 2026-11-05
State: 28 Oct Kate booked rev share positions to fix long-term Centroid breaks. 5 Nov Alexandre flagged a 2k GBPJPY break on the SI book vs Scope's coverage account; Rory asked for its position, no answer seen. 26 Oct SI XAUUSD -1.2M short came from partial FOK brokering fills; Kate set a high-VAR alert on Retail A Book.
Next: Riz to confirm whether top-up allowed was intended on the rule; Oliver to rec CLIENTS_NET; Alexandre to share the GBPJPY coverage position; Cameron to roll out the VaR alerting.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1788504725919689 https://mahifx.slack.com/archives/C08ALS66EDC/p1793199991187849 https://mahifx.slack.com/archives/C08AQKRU953/p1793892499283759

### exec-rule-requests — Execution rule and routing requests (brokered vs internalised)
status: open · since: 2026-08-18 · last: 2026-11-04
State: Rostro keeps asking for per-tag rule changes (internalise XAGUSD from 122_*, toxic tags to the LDN pool, blacklist 163_0_88068 from brokering, broker tags on gold and index futures). 2 Nov Kate published an INSTI VIP execution rule (Force Internalise: VIP plus counterparty criteria) for a VIP end client wanting price improvement; 4 Nov an NDX FUT brokering rule for 165_0_n/a. 9 Nov NDXUSD 0.01 order rejected (CMC min qty 0.02); Kate changed it.
Next: Alexandre to confirm the INSTI VIP rule gives the intended price improvement and the NDXUSD retry works.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1787068816321309 https://mahifx.slack.com/archives/C08AQKRU953/p1793640528566759 https://mahifx.slack.com/archives/C08AQKRU953/p1793806802597919

### pxm-order-handling — PXM order splitting, boost, latency and tick throttle
status: watching · since: 2026-09-30 · last: 2026-10-30
State: Watching: no Slack activity since 30 Oct. PXM splits large FA/VIP orders into tier-sized clips so fills land near TOB. PXM boost off suits limit orders but market orders then sweep; LR is ruled out by the no-slippage agreement. Client latency traced to tick throttles (Mahi VIP 2 per 10ms, PXM 1 per ms); Alexandre will lower the PXM sampling interval (5 to 3) and Mahi ticks per 10ms at 7.
Next: PXM/Alex on pass-through or per-order-type boost; Kate to review tick publishing after the sampling change and check Mahi-side protective throttling before Rostro changes the PXM throttle.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1790776376391349 https://mahifx.slack.com/archives/C08ALS66EDC/p1791883456395629 https://mahifx.slack.com/archives/C08AQKRU953/p1793361779461789

### pxm-connections — PrimeXM connections, LP list and feeds
status: watching · since: 2026-09-04 · last: 2026-10-27
State: No Slack activity since 27 Oct. The VIP price session in PXM never requests XAGUSD, so Alex sees the INV book on VIP silver. 26-27 Oct Alexandre added the missing XAGUSD spread config on FA; risk splitting fine; still tweaking spreads (no BMSL on silver).
Next: Alexandre to add XAG/USD to the VIP price session in PXM; Alexandre to share target XAGUSD spreads/widening if he wants Kate to check the setup.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1788508022729149 https://mahifx.slack.com/archives/C08AQKRU953/p1793051109437589 https://mahifx.slack.com/archives/C08AQKRU953/p1793109730716639

### cmc-spx-freeze — 14 Oct CMC SPX/NDX freeze, RCA and evidence pack
status: watching · since: 2026-10-14 · last: 2026-10-20
State: CMC's SPX price froze 12:18-12:34 UTC while IC and Jump fell ~38 points; loss ~178k. CMC stayed connected and its size changes reset the stuck-filter's 10 min clock: upstream failure plus a Mahi protection gap. Andrew put five outcomes on roadmap 7.2-PI-1 to 5 (frozen-price detection, divergence alert first, replay-validated quote pull, hedge availability, Jump/CMC recovery reconciliation). 20 Oct: CMC gave no rebate. No Slack activity since; outcomes still lack owners or dates.
Next: roadmap owners and dates for 7.2-PI-1 to 5.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1791981542846109 https://mahifx.slack.com/archives/C08ALS66EDC/p1792139709277749 https://mahifx.slack.com/archives/C08ALS66EDC/p1792490159068509

### xau-vip-vol-slippage — Last look: 30 Nov XAU VIP-VOL slippage complaint (1 Dec)
status: closed · since: 2026-12-01 · last: 2026-12-01 · closed: 2026-12-02
State: Kate showed four 30 Nov XAUUSD VIP-VOL orders with negative maker slippage were all last look; Rahul accepted. Alexandre added INSTI VIP execution rules for more last look on a latency-arb tag; set-up confirmed.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796140644577549 https://mahifx.slack.com/archives/C08AQKRU953/p1796162311106799

### mfp-xau-reject — HRP_MFP_Trading rejected an XAU order (24 Nov)
status: closed · since: 2026-11-24 · last: 2026-11-24 · closed: 2026-11-27
State: Kate cleared the risk to other venues after the cancel; MFP filled afterwards. Resolved.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1795527839720459 https://mahifx.slack.com/archives/C08AQKRU953/p1795528641864379

### hedger-ew-ic-split — Temporary hedger bias: sell at EW, buy at IC (20 Nov)
status: closed · since: 2026-11-20 · last: 2026-11-20 · closed: 2026-11-23
State: Dropped (needs fake positions plus hedging rules).
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1795170989628879

### fill-queries — Client execution, slippage and rejection queries
status: closed · since: 2026-08-27 · last: 2026-11-19 · closed: 2026-11-27
State: Resolved (off-market limit reject accepted 19 Nov).
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1795090566237569

### hedge-step-size — Hedging with an incorrect step size (13 Nov)
status: closed · since: 2026-11-13 · last: 2026-11-13 · closed: 2026-11-20
State: merged into cmc-futs-dropouts.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1794577665079449

### cpi-skew-drop — 10 Nov CPI drop in FI PL on SI and retail skew
status: closed · since: 2026-11-10 · last: 2026-11-11 · closed: 2026-11-20
State: merged into fx-pnl-drop.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1794393541339619

### ndx-min-qty-reject — NDXUSD 0.01 order rejected by CMC min quantity
status: closed · since: 2026-11-09 · last: 2026-11-09 · closed: 2026-11-20
State: merged into exec-rule-requests.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1794239314132049

### fok-partial-fill — 26 Oct SI XAUUSD partial-fill FOK break
status: closed · since: 2026-10-26 · last: 2026-10-26 · closed: 2026-11-20
State: merged into position-breaks.
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1793015998283009

### psm-inv-rollout — Predictive spread modulation on the INV model
status: closed · since: 2026-09-01 · last: 2026-10-14 · closed: 2026-11-23
State: PSM live on INV 13-14 Oct (+$0.83/M in beta); no activity since; assumed resolved.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1791971029551609

### compass-26-4 — Compass 26.4 upgrade and dashboard deploys
status: closed · since: 2026-10-08 · last: 2026-10-09 · closed: 2026-11-23
State: 26.4 live at the 10-11 Oct restart; assumed resolved.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1791543772435149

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
