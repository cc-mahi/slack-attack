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
last_catchup: 2026-12-11T08:12:22Z
status: active
---

## Now
Relationship under strain: the 14 Oct CMC futures freeze cost ~178k; five pricing-integrity roadmap outcomes still lack owners and dates. New commercials signed 11 Nov ($150K repayment settlement over 15 months); Sam Steele meeting still to be rebooked. Rostro keeps adding IC sub-account books and wants index hedging at IC by default. Kate heard second-hand (10 Dec) that Scope is up for sale.
Recent: 10 Dec: IC_SUBS_11 3-minute order hold traced to PXM, VAR-CLEARANCE hedging tuned, separate higher-LR-cap FA channel proposed (no extra fee). 8 Dec call: ladder LR on FA, $200/month sub-book fee, IC LD4 hub, Integral SI book in the new year. 6-7 Dec: Centroid FIX outage (Beeks ARP) and 3 Dec FOK pool restart failure, both Mahi/Beeks-side.

## Streams

### commercials-reneg — Commercial renegotiation, value-add and relationship
status: open · since: 2026-08-19 · last: 2026-12-08
State: 10 Dec: Kate relayed that MK mentioned Scope is up for sale (second-hand, unconfirmed). 8 Dec call: Rostro still plans to plug into Integral in the new year and run an SI book on that flow sent to HRP; Kate asked for trade data to run a sim. New sub books carry a $200/month channel fee (Alex okayed). New Rostro terms signed (Bonnie, 11 Nov); fees discounted by a $150K repayment settlement over 15 months. Sam Steele wants two sessions (crypto tool, equities portfolio tool); 13 Nov meeting postponed. Rostro open to global LR capped at $5/M; Kate's early read on Integral pricing is poor. Will Carter posted the November value-add report for Kate to sign off or hold; his 4 Dec NFP read ($71/M Net Mahi levers) was not client-ready.
4 Dec:
Next: Kate to reply signed off or hold on the November value-add report; Rostro to send Integral flow dataset; set up global LR (max $5/M); rebook the Sam Steele meeting (crypto tool, then equities).
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1787135711511859 https://mahifx.slack.com/archives/C08ALS66EDC/p1794388096504289 https://mahifx.slack.com/archives/C08ALS66EDC/p1796117456008219 https://mahifx.slack.com/archives/C08ALS66EDC/p1796725105282469

### ic-sub-books — IC sub-account rev-share books (SUB 5/9/10/11, C House, Sub SI House)
status: open · since: 2026-08-24 · last: 2026-12-10
State: 10 Dec: IC has no record of the 9 Dec 16:01 order (tag 251_0_5200762, 13 oz XAUUSD) and cannot implement cancel-on-disconnect; Scope says the IC market was down. So PXM acked the order and held it 3 minutes until timeout, leaving the hedger blocked and risk unhedged. Kate asked Scope to have PXM either reject immediately or cancel as soon as the IC leg drops; Alex is checking with PXM. 9 Dec 16:05 UTC IC_SUBS_11 hit timeouts and its hedger went down; Liam restarted it (trading again 16:10), flagged a 3 minute response time on an XAUUSD order (tag 251_0_5200762) for Kate to investigate and asked for expected book status to be set correctly in this environment too. Kate is removing the unused internal FIX/gateway processes. 8 Dec: $200/month sub book channel fee okayed by Alex, to be communicated. 7 Dec: sub 7 XAUUSD-only book funded and tested; goes live after an EoD restart. Rostro tag flow is split into separate Compass books, each hedged via a hybridHedgerSub* to an IC_SUBS_* market through Scope's PXM Mahi_3 connection. Tag 251_* has FX, CFD, futures and "Sub SI House" books (rev share signed 13 Oct); sub 8 (XAU) funded 30 Oct; sub 11 live 2 Nov (indices direct to IC, rest hedged to IC_SUBS_11), futures going into the 15 min SI cycle.
Next: Scope: PXM to reject or cancel on IC disconnect; Kate: set expected book status; tell Rostro about the $200/month fee, EoD restart then confirm sub 7 live; revert condition for the XAUFUT-G edit; SISub1 cancel delay; sub 11 XAUFUT-G IC_SUBS_11 price, sub 11 futures 15 min SI cycle, sub 11 XAG risk splitting to IC_SUBS_11, confirm HRP_Saxo, sub 8 go-live, MAHI_IC_SUBS_12 funded, send Sub SI House holding-period page.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1787569899244609 https://mahifx.slack.com/archives/C08AQKRU953/p1796304736385869 https://mahifx.slack.com/archives/C08AQKRU953/p1796649956101939 https://mahifx.slack.com/archives/C08AQKRU953/p1796908759585369

### xaufut-g-twilight — XAUFUT-G layers merge into big TOB qty in Twilight hour (9 Dec)
status: open · since: 2026-12-09 · last: 2026-12-09
State: Alexandre (Scope) saw XAUFUT-G layers merging into a big quantity at TOB with wide spreads. Nathan: 21:00-22:00 UTC (Twilight) XAUFUT-G uses a wider base spread (0.20 to 0.35, TOB qty 100) with anti-spoof protection on; when the price moves by more than the base spread the tightening side is held at its recent average for up to ~1.5s, and layers that would price better are moved to the held price, so XCore shows them combined (100+200+500+1,000 = 1,800, 4,800 for the full stack). It fires far more often in post-FOMC volatility. No Rostro reply yet.
Next: Scope to accept the explanation or ask for different Twilight settings.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796852489559779 https://mahifx.slack.com/archives/C08AQKRU953/p1796857793309629

### hedger-maxvar-fomc — Scope cut max VaR for FOMC; off-book VaR above the limit (9 Dec)
status: open · since: 2026-12-09 · last: 2026-12-09
State: Alexandre lowered max VaR in config ahead of FOMC; Cameron Hughes confirmed the change looks good and that the non rev share hedger is at $100 max VaR. Alexandre then saw 5k max VaR set but 2.5M risk and 19.7k off-book VaR in Compass. Nathan: maxVar applies per instrument while Compass shows book-level VaR; the off-book hedger only hedges what the SI book has not offset, so SI Total Net is the number to watch. Config was set correctly.

Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796840328408169 https://mahifx.slack.com/archives/C08AQKRU953/p1796844716835359

### ic-ld4-hub — IC LD4 execution hub / pricing session for Rostro
status: open · since: 2026-12-08 · last: 2026-12-08
State: IC is setting up an LD4 hub so Rostro executes from London (NY4 pricing kept) to shorten time to fill and avoid the FIX disconnection; hoped for weekend setup and testing early the week of 14 Dec. Scope says it is the same liquidity as NY4 delivered via IC's LD4 cross connect. Kate asked whether it is a relay of the NY4 book (else hedging off prices NY4 may not honour) and noted a separate order/market-data connection is possible, but moving all IC pricing to it means testing first on a dummy market; alternatively Rostro could do it in its own PXM hub.
Next: Scope/IC to confirm relay vs separate book and the LD4 execution readiness; Mahi to test a new session on a dummy market if needed.
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1796725105282469 https://mahifx.slack.com/archives/C08AQKRU953/p1796747455831329

### fa-lr-cap-72-tag — Tag 72_0_n/a burst on FA stream: LR capped at $30/M, notional cap ladder
status: open · since: 2026-12-01 · last: 2026-12-10
State: 10 Dec: tag 124_0_100149 closes its whole position at once and cost Scope "a little fortune"; most of its orders are small so they never reach the ladder's higher cap, and lowering burst would hit everyone on FA. Kate offered interim counterparty LR for the tag and proposes a separate channel with a higher LR cap, routed via multi channel config (needs an EOD restart). Alex asked if it costs extra given the $200/month sub-book fee; Andrew: BAU, no additional fee. 8 Dec call: Rostro happy to set up ladder LR using the notional cap, to be configured on the FA channel; Kate floated up to $5/M counterparty LR on tags 148_/150_. Earlier: tag 72_0_n/a took 4,800 oz of FA liquidity in 1s at $24/M LR vs the $30/M cap; Mahi backtested a per-channel notional cap ladder (higher LR cap for larger tickets).
Next: Scope to confirm the separate higher-cap channel and interim counterparty LR for 124_0_100149; Kate to tell Alex no extra fee, set up the ladder LR on the FA channel and find a way to add counterparty LR (tags 148_, 150_) without capping channel LR.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796121310291529 https://mahifx.slack.com/archives/C08AQKRU953/p1796917787187429

### si-hedger-clips — SI hedger XAUUSD: trial of 100 oz clips on IC (26 Nov)
status: open · since: 2026-11-26 · last: 2026-12-10
State: 10 Dec: Kate did not move the backstop onto small clips (it must be able to clear risk; it went from ~8 to ~117 orders a day, usually when VAR-CLEARANCE wanted to trade but IC was just outside its allowance). Instead orderSpeedScaling 1.4 added to VAR-CLEARANCE, then VAR-CLEARANCE-HIGH priority changed from -2 to 3 so the small clip rule goes first (cost of its sends since 26 Nov as 100 oz clips ~$2-3.5k/day); hedger bounced. 9 Dec review (Kate): cost on IC ~$24/M vs ~$30/M in the prior 10 days (~$36/M over 4 weeks), about $25k saved; clearance roughly unchanged. Remaining cost is mostly the high VaR rule (~$70/M) and the backstop (~$42/M, now firing ~140 times a day vs ~5). Shorter wave gap gives no gain (IC fill/reject takes ~76ms, likely London-NY round trip; revisit after the LD4 hub). Suggestions: move the backstop onto small clips with a looser TOB spread allowance (~$11k over 9 days), then raise the high VaR switch from 30k to 50k (~$1.2k/day, slower clearing 0.5-2.5s), rollback if clearance slows. 8 Dec call: Riz asked for faster/more clips (see ic-ld4-hub). Background: gold clips of 100 oz or less cost ~$15/M on IC vs ~$73/M above; since 26 Nov hybridHedgerSI1 (XAUUSD) sends waves of up to 100 oz 100ms apart below ~30k VaR, above it a high VaR rule clears as before.
Next: Kate to watch backstop firing after the changes, then the 50k VaR switch (revert if clearance slows too much); re-measure IC response once LD4 hub is live.
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1795689120574719 https://mahifx.slack.com/archives/C08ALS66EDC/p1796725105282469 https://mahifx.slack.com/archives/C08ALS66EDC/p1796907998313449

### tag-brokering-xau — Toxic tags brokered on gold (79_16_1502328, 90_15_praxis; 150_0_1102181_100076 on XAUFUT)
status: open · since: 2026-11-20 · last: 2026-12-08
State: 8 Dec: Alexandre asked where to broker tags under 173_ (the toxic ones, many of them, plus sharp tags and 98_1_*) to the non rev share pool in XAUUSD; Kate checked and adding 173_* to the existing override will do it, 98_1_* pending in the thread. Earlier: 79_16_1502328 and 90_15_praxis brokered via the SI BOOK execution rule (20 Nov). 23 Nov: 150_0_1102181_100076 on XAUFUT looks like latency arb; green light to broker it, gold only; Kate is setting up a rule.
Next: Kate to add 173_* to the override (and confirm 98_1_*); set up the 150_0_1102181_100076 brokering rule; Alexandre to say CMC or IC.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1795189621971919 https://mahifx.slack.com/archives/C08AQKRU953/p1795450753823659 https://mahifx.slack.com/archives/C08AQKRU953/p1796741967956879

### fok-firewall-breach — 3 Dec FOK orders pending 20+ min after liquidity pool failed to restart
status: open · since: 2026-12-07 · last: 2026-12-07
State: Abdullah (Scope) asked why FOK orders stayed pending and FIREWALL_BREACH fired. Rory (7 Dec): Mahi's liquidity pool service did not restart cleanly in the 3 Dec 22:00 UTC break, so orders routed to it 22:00-22:15 went unacknowledged; the firewall times out IoC/FOK after 5s, and unconfirmed orders needed a manual check before cancel (22:24-22:29). 13 orders affected, none filled, no position.
Next: Mahi: whether the liquidity pool restart failure has a fix; Scope to accept the explanation.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796651676066989 https://mahifx.slack.com/archives/C08AQKRU953/p1796658234354679

### centroid-fix-outage — 6 Dec Centroid FIX sessions down at open (Beeks ARP fault)
status: open · since: 2026-12-06 · last: 2026-12-07
State: Rostro's Centroid FIX sessions did not connect from the 21:30 UTC open on 6 Dec. Beeks cross-connect gateway unreachable (VLAN 2203, same fault as Amana); Beeks added a static ARP entry ~22:53 UTC and sessions were up before the gold open. The Centroid B2B session was still not connected and CMC SP500/NAS100/WS30 index feeds had not started streaming (indicative prices); Scope emailed Centroid. 7 Dec Rakan asked for the root cause.
Next: Mahi (Shyam/Kate): give Scope the root cause and Beeks follow-up; confirm B2B session and CMC index feeds recovered.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796593429000159 https://mahifx.slack.com/archives/C08AQKRU953/p1796627530888729

### cmc-futs-dropouts — CMC as sole futures LP: recurring dropouts and rejects
status: open · since: 2026-08-26 · last: 2026-12-03
State: CMC is the only LP pricing gold futures (and XAUFUT, indices), so each dropout (25 Aug, 5 Oct, 29 Oct) leaves no price or fill. 10-11 Nov: DOWFUT/SPXFUT/NDXFUT hedging and pricing approved on IC_MARKETS. 25 Nov PXM rejected a GC.Z26 limit sell (size 213.35, step 1.0). 3 Dec: IC streams a CMC-based index price; Alexandre wants a hedging pool for NDXUSD/DOWUSD/SPXUSD with IC default and some tags to CMC. Kate proposed a call; IC DOW drifted above CMC, Alexandre asking IC.
Next: Kate/Alexandre: call on index pool and tag split; Alexandre: IC on DOW drift; Isaac/Kate to fix GC.Z26 hedge size rounding to step 1.0; Kate to apply futures brokering-rule changes after the EOD restart and watch IC rejections; Rostro to confirm IC hedging min quantities, futures widening and that Jump stays off as XAUFUT reference; Alex to fix NDXFUT-Z mapping in PXM.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1787733565831759 https://mahifx.slack.com/archives/C08AQKRU953/p1795442353264769 https://mahifx.slack.com/archives/C08AQKRU953/p1795592107310689 https://mahifx.slack.com/archives/C08AQKRU953/p1796293456618149

### vip-fx-quality — VIP FX hedge-fund client: EURUSD/USDJPY slippage and stale quotes
status: open · since: 2026-12-01 · last: 2026-12-01
State: Alexandre asked if liquidity changed on the VIP model for EURUSD and USDJPY; Oliver: the hedge-fund client facing the stream reports bad EURUSD slippage last week and quotes stale over 500ms 33% of the time. Kate: no changes on Mahi's side; she is going through trades and market-data ticks.
Next: Kate to report what the trades and ticks show.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796134741782799 https://mahifx.slack.com/archives/C08AQKRU953/p1796141564487229

### fx-usd-short-pnl — 30 Nov FX loss ~17k on SI from USD short, PnL comparison
status: open · since: 2026-11-30 · last: 2026-12-01
State: Alexandre reported a ~17k FX loss on 30 Nov on small volume (110M EURUSD) that looks like a short USD position rather than trading, and asked for an FX PnL decomposition page and a way to cut that exposure. Mahi's FX book PnLs include XAUUSD and show a much smaller move. 1 Dec call: Riz thinks some meta markouts were stuck; Kate found Mahi probably held a USDCHF position over the weekend because the Friday_Close hedging rules only had EURCHF, and added USDCHF (digging further).
Next: Kate to finish the USDCHF/Friday_Close check and reconcile Mahi book PnL with Rostro's figure.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796062020624779 https://mahifx.slack.com/archives/C08ALS66EDC/p1796125852852559

### c-book-lr-price — C book slippage: execution channel price differs from streamed price
status: open · since: 2026-10-16 · last: 2026-11-26
State: C book client complained of slippage on 15 Oct gold. On the multi-channel SCOPE_X_FA session, XAUUSD orders from 122_0_* and 117_27* execute on C_CLIENTS and take its LR, but the streamed price carries only SCOPE_X_FA's LR. Options: XAUUSD.c routing or a global per-process LR; LR disabled on C_CLIENTS meanwhile.
26 Nov: a 122_0_3518 market order filled 3534.22 vs PXM ask 3534.04; Rory: it executes on a separate channel whose offer was already 3534.22 and price improvement is off on that profile. Mahi is looking into why the channels differed.
Next: Rory/Mahi to explain the channel price gap; Rostro to decide between XAUUSD.c routing and global LR.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1792138607035239 https://mahifx.slack.com/archives/C08AQKRU953/p1795697422179069 https://mahifx.slack.com/archives/C08AQKRU953/p1795708841519419

### index-widen-cmc — INV model widens indices when CMC widens (NDX, DOW, SPX, G30)
status: open · since: 2026-11-23 · last: 2026-11-23
State: After NDXUSD stopped across LPs at 14:27 UTC, Alexandre asked for spreads to widen when the input source widens. Kate set BMSL and MWMS rules (INV model, SI only) on NDXUSD, DOWUSD, SPXUSD, G30EUR: at top of book widen to CMC's spread if CMC is wider by >0.2 (>0.7 G30); deeper never tighter than CMC. Live 16:09 UTC after pricer bounce.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1795445592491399 https://mahifx.slack.com/archives/C08AQKRU953/p1795446161959399 https://mahifx.slack.com/archives/C08AQKRU953/p1795450352532299

### ndxfut-quote-pulls — NDXFUT-Z/NDXUSD quotes withdrawn ~5s at US data releases (6-12 Nov)
status: open · since: 2026-11-17 · last: 2026-11-23
State: Rahul (Scope) reported a client complaint of NDXFUT-Z rejections; FIX logs show bid and ask withdrawn for about 5s on 6, 10 and 12 Nov (13:30 UTC data releases). Quotes stopped on all LP feeds: upstream, likely an exchange pause. Recurred 23 Nov 14:27-14:30 UTC (see index-widen-cmc).
Next: Scope to take the exchange-pause question to IC Markets; Mahi to say if any quote-pull protection applies.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1794947379209009 https://mahifx.slack.com/archives/C08AQKRU953/p1794951936819419 https://mahifx.slack.com/archives/C08AQKRU953/p1795444054347649

### invast-hedge-cancels — Invast cancelling hedge limit orders and tag 163_0_900235
status: open · since: 2026-11-18 · last: 2026-11-19
State: Invast returns PROVIDER_CANCEL on Mahi XAU/EUR hedge limits on MAHI_INVAST_RETAIL despite showing liquidity; repeated cancels raise rejectCount. Tag 163_0_900235 executes against a different defensive feed; Kate blacklisted it from the hedger (18 Nov) plus four more high-reject tags (19 Nov). Blocking unchanged.
Next: Scope to ask Invast why it does not fill against shown liquidity; Kate to watch whether blocking persists.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1794998625174079 https://mahifx.slack.com/archives/C08AQKRU953/p1795091861719799 https://mahifx.slack.com/archives/C08AQKRU953/p1795092176898129

### vip-trial-skew — VIP end-client final trial: skew off on USDJPY/EURUSD
status: open · since: 2026-10-30 · last: 2026-11-19
State: The end client behind tag ending 100029 (most VIP USDJPY/EURUSD flow) is on its last trial week with Scope; skew is per price stream, so Kate turned skew off on USDJPY and EURUSD on the VIP feed. 19 Nov Alexandre asked to check EURUSD VIP skew is off; Kate will double check config and asked for a sample or timestamp.
Next: Kate to double check EURUSD VIP skew is off and review skew after the trial; Alexandre to supply the client's sample/timestamp.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1793361779461789 https://mahifx.slack.com/archives/C08AQKRU953/p1795094040215509 https://mahifx.slack.com/archives/C08AQKRU953/p1795094125777979

### si-xau-sim — Internal sim: XAUUSD SI book loses money on classified flow (18 Nov)
status: open · since: 2026-11-18 · last: 2026-11-18
State: Kate's sim (28 Jul-16 Nov): SI book loses $316k-$522k at every off-book setting. Classified flow earns $25.8/M spread vs $35.3/M hedge cost; arb and signal-follow go negative within seconds. Lever: broker arb ($10.3B) and signal-follow ($8.1B) flow, mostly internalised today via the Force Internalise: VIP profiles.
Next: Kate to continue the hedging-cost analysis; check the VIP price-improvement commitment before changing the VIP internalise profiles.
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1795008610871149 https://mahifx.slack.com/archives/C08ALS66EDC/p1795008638687359

### gbpnzd-roll-price — GBPNZD continuity-pool fallback at roll and continuity markup
status: open · since: 2026-11-10 · last: 2026-11-13
State: On the 11 Nov roll GBPNZD INV model dropped out (<0.5s) and the continuity pool priced ~42 pips wide vs ~90 for the model; six 127_ accounts bought 1.8M within 30ms. Kate proposed raising the continuity markup (now $50/M) in roll and twilight windows on A_CLIENTS and SCOPE_X_RETAIL/INSTI/VIP; Alexandre agreed, Riz asked to apply it 13 Nov.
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
State: Watching: no Slack activity since 30 Oct. PXM splits large FA/VIP orders into tier-sized clips. Boost off suits limit orders but market orders then sweep; LR ruled out by the no-slippage agreement. Latency traced to tick throttles (Mahi VIP 2 per 10ms, PXM 1 per ms); Alexandre will lower the PXM sampling interval (5 to 3) and Mahi ticks per 10ms at 7.
Next: PXM/Alex on pass-through or per-order-type boost; Kate to review tick publishing after the sampling change and check Mahi-side protective throttling before Rostro changes the PXM throttle.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1790776376391349 https://mahifx.slack.com/archives/C08ALS66EDC/p1791883456395629 https://mahifx.slack.com/archives/C08AQKRU953/p1793361779461789

### pxm-connections — PrimeXM connections, LP list and feeds
status: watching · since: 2026-09-04 · last: 2026-10-27
State: No Slack activity since 27 Oct. The VIP price session in PXM never requests XAGUSD, so Alex sees the INV book on VIP silver.
Next: Alexandre to add XAG/USD to the VIP price session in PXM; Alexandre to share target XAGUSD spreads/widening if he wants Kate to check the setup.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1788508022729149 https://mahifx.slack.com/archives/C08AQKRU953/p1793051109437589 https://mahifx.slack.com/archives/C08AQKRU953/p1793109730716639

### cmc-spx-freeze — 14 Oct CMC SPX/NDX freeze, RCA and evidence pack
status: watching · since: 2026-10-14 · last: 2026-10-20
State: CMC's SPX price froze 12:18-12:34 UTC while IC and Jump fell ~38 points; loss ~178k. CMC size changes reset the stuck-filter's 10 min clock: upstream failure plus a Mahi protection gap. Andrew put five outcomes on roadmap 7.2-PI-1 to 5 (frozen-price detection, divergence alert first, replay-validated quote pull, hedge availability, Jump/CMC recovery reconciliation). 20 Oct: CMC gave no rebate. No Slack activity since; outcomes still lack owners or dates.
Next: roadmap owners and dates for 7.2-PI-1 to 5.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1791981542846109 https://mahifx.slack.com/archives/C08ALS66EDC/p1792139709277749 https://mahifx.slack.com/archives/C08ALS66EDC/p1792490159068509

### news-fill-queries — News-release widening and slippage queries (CPI 10 Nov, NFP 4 Dec)
status: closed · since: 2026-12-04 · last: 2026-12-04 · closed: 2026-12-07
State: NFP widening and CPI slippage queries answered as market conditions; Alexandre left config unchanged.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796401154626499

### xau-vip-vol-slippage — Last look: 30 Nov XAU VIP-VOL slippage complaint (1 Dec)
status: closed · since: 2026-12-01 · last: 2026-12-01 · closed: 2026-12-02
State: negative-slippage orders were last look; Rahul accepted; INSTI VIP last look rules added.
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
