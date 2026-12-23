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
last_catchup: 2026-12-23T08:15:10Z
status: active
---

## Now
Relationship under strain: the 14 Oct CMC futures freeze cost ~178k; five pricing-integrity roadmap outcomes lack owners and dates. New commercials signed 11 Nov ($150K repayment settlement over 15 months); Sam Steele meeting to be rebooked. Rostro keeps adding IC sub-account books and wants index hedging at IC by default. Scope reportedly up for sale.
Recent: 22 Dec: pre-Christmas defensive measures agreed, hedged CFD flow starts going to IC, Mahi change freeze to 2 Jan; 100149 routed to FA_Defensive. 21 Dec: IC index pool tested, CMC to IC flip planned; steering meeting being booked for mid-Jan. 16-21 Dec: Beeks network fault dropped Scope's sessions 16 Dec (RCA still owed, no failover); IC latency and roll arbitrage under review; Beeks added an unannounced ARP persistence script. 15 Dec: IC LD4 futures data gap left $5.5M YM.H27 unhedged.

## Streams

### centroid-fix-outage — 6 Dec Centroid FIX sessions down at open (Beeks ARP fault)
status: open · since: 2026-12-06 · last: 2026-12-20
State: Rostro's Centroid FIX sessions did not connect from the 21:30 UTC open on 6 Dec: Beeks cross-connect gateway unreachable (VLAN 2203); Beeks added a static ARP entry ~22:53 UTC, sessions up before the gold open.  19-20 Dec (internal): Beeks, unannounced and with no change record, added a script restoring the gateway ARP entry at network-up, so it survives the weekly reboot (NOCINT-864802); No impact.
Next: Shyam/Kate: give Scope the 6 Dec root cause; confirm B2B session and CMC index feeds recovered; chase Beeks for a change record.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796593429000159 https://mahifx.slack.com/archives/C08AQKRU953/p1796627530888729 https://mahifx.slack.com/archives/C08ALS66EDC/p1797764961569939

### fix-sessions-drop-16dec — 16 Dec all three Scope PXM sessions disconnected 15:19-15:41 UTC
status: open · since: 2026-12-16 · last: 2026-12-21
State: Scope's VIP, VIP-VOL and Insti FIX sessions disconnected from 15:19 UTC 16 Dec; Scope failed over to backup, sessions back ~15:42-15:58. 17 Dec holding reply: Beeks network fault, suspected fibre break between two London data centres; no automated failover for Scope's sessions if London is unreachable. 18 Dec Abdullah: Centroid price session never disconnected but NAS100, SP500, WS30, DAX40, DJ.XX, SP.XX, UKOIL, USOIL prices were deleted until ~22 min later; Rory pointed to the holding reply. 21 Dec: Alexandre asked for the post mortem; Kate gave the Beeks cause, will chase the full RCA, and reopened the NYC server / failover question (Scope still discussing internally). Beeks RCA outstanding.
Next: Kate: chase the Beeks RCA for 16 Dec 15:19-15:41 and update Scope; Scope: answer on NYC server / failover; Kate: trade details promised during the incident.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1797434573537459 https://mahifx.slack.com/archives/C08AQKRU953/p1797858046313749 https://mahifx.slack.com/archives/C08AQKRU953/p1797861510566949

### xmas-defensive — Pre-Christmas defensive measures, CFD flow to IC, change freeze (22 Dec)
status: open · since: 2026-12-22 · last: 2026-12-22
State: 22 Dec call (Kate's notes): BMSL and MWMS rules to be made more active (IC removed from them, as IC keeps tighter spreads), skew reduced, CFD, futures and SI sub-book flow routed straight to the SI book rather than the off book; the FX off book keeps its own hedger. Last Christmas Scope received Christmas Day ticks and a published price was traded: Alexandre to check his feeds, Mahi may set force-indicative config where models use proxied markets. Scope starts sending CFD flow to IC (now matching CMC pricing), hedged flow first. Mahi change freeze runs to 2 Jan; Alexandre will use a temporary solution and revert in the New Year. Connector 114_0 sub setup (Oct) was repurposed for 121_1_/121_9_ (not live), so could be repurposed back; sales sign-off awaited.
Next: Kate: tweak BMSL/MWMS, check force-indicative config for proxied markets; Alexandre: confirm no Christmas Day ticks; Kate/Alexandre: decide on 114_0 sub setup.
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1797935641126139 https://mahifx.slack.com/archives/C08AQKRU953/p1797953441886259

### scope-owen-access — Scope asks for Compass login and spread-config rights for Owen (21 Dec)
status: open · since: 2026-12-21 · last: 2026-12-21
State: Alexandre asked for a Compass login for Owen (Scope Prime) and permission for Owen to change the spread config; both threads had replies from Mahi on 21 Dec (not expanded), outcome unconfirmed. Also asked which pricing model serves SenderCompID Scope-X-Insti-Prices: CLIENT_PRICE_LDN, used only by the SCOPE-X-INSTI channel, so a TOB qty change affects only that channel.
Next: Mahi: confirm Owen's login and spread-config permission are in place.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1797845539638609 https://mahifx.slack.com/archives/C08AQKRU953/p1797850920307039

### fa-lr-cap-72-tag — Tag 72_0_n/a burst on FA stream: LR capped at $30/M, notional cap ladder
status: open · since: 2026-12-01 · last: 2026-12-22
State: 22 Dec: Alexandre asked for the ladder back on the FA stream for 100149 (done 14:01 UTC); Kate: only two of its trades were over the $1M tier, both hit the $250/M cap, adding ~$630 (total LR ~$1.7k, rest mostly 32oz clips too small for the ladder); she is setting up defensive_FA channel LR and routing the counterparty there (the tag builds a position slowly then closes in one go; higher burst, higher caps being simulated). 18 Dec: the FA defensive channel (higher LR caps) is live after EOD restarts; Alexandre agreed to map 124_0_100149 on XAUUSD to it via multi channel config on SCOPE_X_FA (no restart, no extra fee). Interim: the FA ladder LR sits on a dummy override. Kate: since the ladder went live 8 Dec, 100149 slippage averages ~28/M (tickets over 1M pay ~120/M, the rest ~6); 124_0_100139 started 18 Dec with ~1.47M clips at ~35/M. 17 Dec Alexandre asked where the ladder config is ($250/M cap on FA orders over $1M; call offered). 14 Dec: 100149 sold $67.4M XAUUSD on FA in 3s, using up the bid's LR allowance.
Next: Kate: finish defensive_FA LR setup and route 100149 to it, keep the ladder on the dummy override; Scope: call on the ladder if wanted; Kate: counterparty LR for tags 148_, 150_ without capping channel LR.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796121310291529 https://mahifx.slack.com/archives/C08AQKRU953/p1797521809253979 https://mahifx.slack.com/archives/C08AQKRU953/p1797589036645809 https://mahifx.slack.com/archives/C08AQKRU953/p1797949845503689

### offbook-fast-clear — Off-book XAUUSD risk held ~30M, $1M VaR (11 Dec); faster clearance tiers
status: open · since: 2026-12-11 · last: 2026-12-18
State: With the SI hedger on 1 lot clips, the off-book hedger held about 30M XAUUSD for minutes and VaR reached $1M. Isaac proposed faster off-book XAUUSD clearance tiers at 5x and 10x max VaR; Alexandre agreed 11 Dec. Scope can raise the DTA speed multiplier on hybridHedgerOffBook1 (default 1); on 18 Dec Alexandre asked for it back to 1. 18 Dec: ~222 NAS100 and 350 SP500 off-book positions swept into SI at 16:27:42 UTC were hedged within seconds (see si-index-sweep-18dec).
Next: Isaac: add the faster rules if not yet live.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796998330122789 https://mahifx.slack.com/archives/C08AQKRU953/p1797006526381039 https://mahifx.slack.com/archives/C08AQKRU953/p1797588561206519

### ic-latency-ref-price — IC_MARKETS latent from ~11:00 UTC 16 Dec; Rostro wants it off the reference price
status: open · since: 2026-12-17 · last: 2026-12-17
State: Riz asked Mahi to check IC_MARKETS latency from ~11:00 UTC 16 Dec and, if confirmed, drop it from the reference price and use CMC until fixed; US index futures were hit worst. 17 Dec Riz noted IC_MARKETS is the only reference market for these futures and asked for alerting; Rory will look. No IC latency finding posted yet.
Next: Rory: confirm IC latency, look at alerting, revert; Mahi/Rostro: decide whether to drop IC from the reference price.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1797492406110219 https://mahifx.slack.com/archives/C08AQKRU953/p1797492935895559

### roll-arb-aud-17dec — GBPAUD/EURAUD roll arbitrage on SCOPE_X_INSTI (16-17 Dec); expired index futures
status: open · since: 2026-12-17 · last: 2026-12-17
State: Daria found arbitrage on GBPAUD and EURAUD at the roll: the continuity pool widened bids more than offers, pulling mid off market, then the WSS on SCOPE_X_INSTI tightened offers so the channel quoted below pre-roll prices and 221_0_n traded on it. Alexandre agreed to set the channel indicative and widen max spread 10x overnight, review next day. Scope disabled expired Z contracts on DAX, DOW, NDX, SPX futures; Daria: fine if closed.
Next: Daria: confirm pricing and trading are off for expired Z contracts; Scope/Daria: review the roll settings (indicative style, max spread).
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1797542771458699 https://mahifx.slack.com/archives/C08AQKRU953/p1797543922943799

### fdax-min-step — FDAX min size and step 0.25 to 0.1 for IC (16 Dec)
status: open · since: 2026-12-16 · last: 2026-12-21
State: Kate changed FDAX min and step from 0.25 to 0.1 for IC only, applied at the EOD restarts. 21 Dec: Alexandre confirmed min and step are 0.1 at IC for the spot indices; Kate: the CFD hedger already sends 0.1 to IC_MARKETS but the STP Liquidity Pool needs a restart to pick it up (intraday risks stuck orders on brokered flow). Oliver: restart tonight (21 Dec EOD), the CMC to IC switch tomorrow.
Next: Kate: LP restart at 21 Dec EOD; Scope: list of other affected symbols.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1797420684562189 https://mahifx.slack.com/archives/C08AQKRU953/p1797856490072439

### cmc-futs-dropouts — CMC as sole futures LP: recurring dropouts and rejects
status: open · since: 2026-08-26 · last: 2026-12-21
State: CMC is the only LP pricing gold futures (and XAUFUT, indices), so each dropout (25 Aug, 5 Oct, 29 Oct) leaves no price or fill. 16 Dec: Scope's new IC pool for spot indices is set up. 21 Dec: Kate's 0.1 test trades at IC_MARKETS on NDX, G30, DOW, SPX looked fine to Oliver; CMC to IC flip planned 22 Dec. 22 Dec: Scope starts sending hedged CFD flow to IC (see xmas-defensive). 11 Dec: a Scope-side CMC misconfig is fixed but needs a CMC feed bounce at the weekend restarts. 3 Dec: Alexandre wants an index hedging pool with IC default and some tags to CMC.
Next: Kate: check pricing alignment after the CMC to IC index flip; Kate/Alexandre: tag split; Isaac/Kate: GC.Z26 hedge size rounding; Kate: futures brokering-rule changes; Rory: CMC feed bounce at weekend restart.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1787733565831759 https://mahifx.slack.com/archives/C08AQKRU953/p1797438907448269 https://mahifx.slack.com/archives/C08AQKRU953/p1797852633361819

### ic-sub-books — IC sub-account rev-share books (SUB 5/9/10/11, C House, Sub SI House)
status: open · since: 2026-08-24 · last: 2026-12-16
State: 16 Dec: hybridHedgerSI1 went down 20:43 UTC on an IC_MARKETS order timeout (PXM acked an 80 oz gold IoC then cancelled it 3 minutes later, as on 9 Dec). IC has no record of the 9 Dec order and cannot do cancel-on-disconnect; Kate asked Scope for PXM to reject at once or cancel when the IC leg drops. $200/month sub book channel fee okayed 8 Dec. Rostro tag flow is split into Compass sub books, each hedged to an IC_SUBS_* market via Scope's PXM.
Next: Scope: PXM to reject or cancel on IC disconnect; Kate: tell Rostro about the $200/month fee, confirm sub 7 live, SISub1 cancel delay, sub 11 futures SI cycle and XAG splitting, HRP_Saxo, sub 8 go-live, MAHI_IC_SUBS_12 funded.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1787569899244609 https://mahifx.slack.com/archives/C08AQKRU953/p1796908759585369 https://mahifx.slack.com/archives/C08ALS66EDC/p1797455066645799

### commercials-reneg — Commercial renegotiation, value-add and relationship
status: open · since: 2026-08-19 · last: 2026-12-22
State: 22 Dec: Bonnie says the Sam Steele call was postponed and Oli was then on paternity leave; Oli suggests covering it with Alex at the steering meeting, so Kate will add it to the agenda as a section. 21 Dec: Kate is booking a steering meeting for the 2nd/3rd week of January with Alex; Bonnie asked to be added to the invite. 16 Dec: Rostro runs mainly risk managed books hedged to IC rev share books, small B book. 10 Dec: Scope reportedly up for sale (unconfirmed). 8 Dec: Integral planned in the new year; Kate asked for trade data to sim. New sub books carry a $200/month channel fee. New terms signed 11 Nov, fees discounted by a $150K repayment settlement over 15 months. Sam Steele wants two sessions (crypto tool, equities portfolio tool); 13 Nov meeting postponed. Rostro open to global LR capped at $5/M.
Next: Kate to reply signed off or hold on the November value-add report; Rostro to send Integral flow dataset; set up global LR (max $5/M); add the Sam Steele topics (crypto tool, equities portfolio tool) to the steering meeting agenda.
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1787135711511859 https://mahifx.slack.com/archives/C08ALS66EDC/p1796725105282469 https://mahifx.slack.com/archives/C08ALS66EDC/p1797855175108279 https://mahifx.slack.com/archives/C08ALS66EDC/p1797935014165869

### ld4-futs-md-gap — 15 Dec: $5.5M YM.H27 unhedged, no IC futures market data after move to LD4
status: open · since: 2026-12-15 · last: 2026-12-15
State: Alexandre reported a $5.5M YM.H27 position (since ~06:29 UTC) not hedging. Isaac found no IC market data: Scope's provider moved to IC LD4 and IC had not configured futures there. Risk cleared 09:12 UTC when sub accounts got data. DAXH27 later showed no prices (wrong-symbol subscription, fixed); Liam asked for an instrument-definition check after a PagerDuty alert. 
Next: Scope/IC: confirm index futures price increments and that standard IC_MARKETS futures data is configured on LD4; Mahi: check instrument definitions per the PagerDuty alert.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1797324645254259 https://mahifx.slack.com/archives/C08AQKRU953/p1797348449177659 https://mahifx.slack.com/archives/C08ALS66EDC/p1797348189881869

### jump-feeds-off — Scope disabling Jump feeds at EOD 15 Dec (no longer receiving pricing)
status: open · since: 2026-12-15 · last: 2026-12-15
State: Alexandre said Scope would disable the jump and jump_2 feeds at EOD on 15 Dec because Jump pricing is no longer received; Rory noted. Relevant to the Jump reference used for XAUFUT and recovery after CMC freezes.
Next: Mahi: confirm nothing in pricing or hedging still references the Jump feeds.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1797358517722009 https://mahifx.slack.com/archives/C08AQKRU953/p1797358554816809

### ic-ld4-hub — IC LD4 execution hub / pricing session for Rostro
status: open · since: 2026-12-08 · last: 2026-12-15
State: IC is setting up an LD4 hub so Rostro executes from London (NY4 pricing kept) to cut time to fill and avoid FIX disconnection; testing hoped for the week of 14 Dec. Kate asked whether it relays the NY4 book; moving all IC pricing to it needs testing on a dummy market first. See ld4-futs-md-gap.
Next: Scope/IC to confirm relay vs separate book and the LD4 execution readiness; Mahi to test a new session on a dummy market if needed.
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1796725105282469 https://mahifx.slack.com/archives/C08AQKRU953/p1796747455831329 https://mahifx.slack.com/archives/C08AQKRU953/p1797325333340329

### si-hedger-clips — SI hedger XAUUSD: trial of 100 oz clips on IC (26 Nov)
status: open · since: 2026-11-26 · last: 2026-12-15
State: 15 Dec Kate's review (Rostro happy): SI+off book P&L -$137k (-$7.3/M, 2-25 Nov) to +$289k (+$19.7/M, 26 Nov-15 Dec; +$10.9/M without 11 Dec), SI1 gold hedge cost $36/M to $24/M, includes reval and a short window. 10 Dec: backstop kept on normal clips; added orderSpeedScaling 1.4 to VAR-CLEARANCE, VAR-CLEARANCE-HIGH priority -2 to 3, hedger bounced. Remaining cost: high VaR rule (~$70/M), backstop (~$42/M). IC fill/reject ~76ms.
Next: Kate: watch backstop firing; re-measure IC response once LD4 hub is live.
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1795689120574719 https://mahifx.slack.com/archives/C08ALS66EDC/p1796907998313449 https://mahifx.slack.com/archives/C08ALS66EDC/p1797328928166019

### chf-pnl-currency-rec — ~1.5M unhedged CHF risk: non-USD PnL netting hides it from the hedger (11 Dec)
status: open · since: 2026-12-11 · last: 2026-12-11
State: Alex flagged ~1.5M unhedged CHF risk in the risk-managed books: positions net to ~+1.3M CHF but the position service holds ~-1.26M CHF of PnL, so the hedger sees ~0 while LPs carry the full amount. Kate planned a weekend currency rec converting non-USD PnL to USD; it rebuilds until conversion is automatic. Related to fx-usd-short-pnl.
Next: Kate: weekend currency rec (confirm done); automatic PnL-to-USD conversion still missing.
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1796987585490529

### tag-brokering-xau — Toxic tags brokered on gold (79_16_1502328, 90_15_praxis; 150_0_1102181_100076 on XAUFUT)
status: open · since: 2026-11-20 · last: 2026-12-08
State: 8 Dec: Alexandre asked where to broker tags under 173_ (toxic; plus 98_1_*) to the non rev share pool in XAUUSD; Kate: adding 173_* to the existing override will do it, 98_1_* pending. Earlier: 79_16_1502328, 90_15_praxis brokered via SI BOOK rule (20 Nov); 23 Nov 150_0_1102181_100076 on XAUFUT looks like latency arb, green light to broker it, gold only.
Next: Kate to add 173_* to the override (and confirm 98_1_*); set up the 150_0_1102181_100076 brokering rule; Alexandre to say CMC or IC.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1795189621971919 https://mahifx.slack.com/archives/C08AQKRU953/p1795450753823659 https://mahifx.slack.com/archives/C08AQKRU953/p1796741967956879

### fx-usd-short-pnl — 30 Nov FX loss ~17k on SI from USD short, PnL comparison
status: open · since: 2026-11-30 · last: 2026-12-01
State: Alexandre reported a ~17k FX loss on 30 Nov on small volume (110M EURUSD) that looks like a short USD position rather than trading, and asked for an FX PnL decomposition page and a way to cut that exposure. Mahi's FX book PnLs include XAUUSD, so show a smaller move. 1 Dec call: Riz thinks some meta markouts were stuck; Kate found Mahi probably held a USDCHF position over the weekend because the Friday_Close hedging rules only had EURCHF, and added USDCHF (digging further).
Next: Kate to finish the USDCHF/Friday_Close check and reconcile Mahi book PnL with Rostro's figure.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796062020624779 https://mahifx.slack.com/archives/C08ALS66EDC/p1796125852852559

### cmc-spx-freeze — 14 Oct CMC SPX/NDX freeze, RCA and evidence pack
status: closed · since: 2026-10-14 · last: 2026-10-20 · closed: 2026-12-23
State: CMC's SPX price froze 12:18-12:34 UTC 14 Oct while IC and Jump fell ~38 points; loss ~178k. CMC size changes reset the stuck-filter's 10 min clock: upstream failure plus a Mahi protection gap. Andrew put five outcomes on roadmap 7.2-PI-1 to 5 (frozen-price detection, divergence alert, quote pull, hedge availability, Jump/CMC recovery). CMC gave no rebate (20 Oct). Closed quiet 64d; owners/dates for 7.2-PI-1 to 5 never posted in Slack (track on roadmap).
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1791981542846109 https://mahifx.slack.com/archives/C08ALS66EDC/p1792139709277749 https://mahifx.slack.com/archives/C08ALS66EDC/p1792490159068509

### position-breaks — Position breaks and position recs
status: watching · since: 2026-09-04 · last: 2026-12-16
State: 16 Dec: Scope saw a 600k AUDCAD break; Riz traced it to a late Rostro EOD position snapshot (22:03) double-counting trades; no risk, Rostro to fix. 28 Oct Kate booked rev share positions to fix Centroid breaks. 5 Nov: 2k GBPJPY SI break, Rory's question unanswered.
Next: Rostro: fix the late EOD snapshot; Oliver to rec CLIENTS_NET; Alexandre to share the GBPJPY coverage position; Cameron to roll out the VaR alerting.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1788504725919689 https://mahifx.slack.com/archives/C08AQKRU953/p1797421157747469 https://mahifx.slack.com/archives/C08AQKRU953/p1797425116952899

### adaptive-skew-pitch — Move Rostro onto adaptive skew after NFP
status: watching · since: 2026-11-06 · last: 2026-11-06
State: No activity since 2026-11-06; owner still needed. Will Carter: B_INSTI_VIP barely moved on the 6 Nov NFP (skew ~$3/M, LR $4/M, $56M volume) versus much larger skew and LR elsewhere; proposes a sim replay with adaptive skew.
Next: owner needed for the adaptive-skew sim; Kate reviewing the skew set-up.
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1793975301078089 https://mahifx.slack.com/archives/C08ALS66EDC/p1793980120503819

### pxm-order-handling — PXM order splitting, boost, latency and tick throttle
status: watching · since: 2026-09-30 · last: 2026-10-30
State: No Slack activity since 30 Oct. PXM splits large FA/VIP orders into tier-sized clips; boost off suits limit orders, market orders then sweep. Latency traced to tick throttles; Alexandre to lower the PXM sampling interval (5 to 3) and Mahi ticks per 10ms at 7.
Next: Kate: review tick publishing after the sampling change; check Mahi-side protective throttling before Rostro changes the PXM throttle.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1790776376391349 https://mahifx.slack.com/archives/C08ALS66EDC/p1791883456395629 https://mahifx.slack.com/archives/C08AQKRU953/p1793361779461789

### pxm-connections — PrimeXM connections, LP list and feeds
status: watching · since: 2026-09-04 · last: 2026-10-27
State: No Slack activity since 27 Oct. The VIP price session in PXM never requests XAGUSD, so Alex sees the INV book on VIP silver.
Next: Alexandre to add XAG/USD to the VIP price session in PXM; Alexandre to share target XAGUSD spreads/widening if he wants Kate to check the setup.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1788508022729149 https://mahifx.slack.com/archives/C08AQKRU953/p1793051109437589 https://mahifx.slack.com/archives/C08AQKRU953/p1793109730716639

### gbp-exposure-20dec — 26.7M GBP exposure query at the 20 Dec open
status: closed · since: 2026-12-20 · last: 2026-12-21 · closed: 2026-12-21
State: Luke saw 26.7M GBP exposure on the SI book. Shyam: SI is flat on GBP; the ~26M EURGBP sits on the INV stream in the non rev share book, with the GBP side hedged by selling ~21.4M GBPUSD (mostly Edgewater). Luke saw no GBP trades or PnL and will review internally.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1797808892884189

### fok-lp-hold-17dec — 7 XAUUSD FOK sells filled 1.87s late (17 Dec 18:15 UTC)
status: closed · since: 2026-12-18 · last: 2026-12-18 · closed: 2026-12-21
State: Abdullah asked why seven 1 oz FOKs were acked in 1-2 ms but filled ~1.87s later. Kate: Mahi passed them to the LP within 2-4 ms, the LP held and returned all seven together; nothing queued at Mahi; LP median 74 ms, this was one of two holds over 1s that day.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1797593156023749

### si-index-sweep-18dec — SI not hedging NAS100/SP500 above VaR (18 Dec)
status: closed · since: 2026-12-18 · last: 2026-12-18 · closed: 2026-12-21
State: Alexandre asked why SI did not hedge NAS100 and SP500 above VaR. Kate: off-book positions were swept into SI at 16:27:42 UTC and hedged immediately (SP500 on CMC in 3 orders, NAS100 222 to 1.3 lots in 6s, last at 16:28:29).
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1797611263014779

### order-rate-limit — RATE_LIMIT_EXCEEDED reject on Scope SI session (16 Dec)
status: closed · since: 2026-12-16 · last: 2026-12-16 · closed: 2026-12-17
State: Rakan queried a reject on a 13:30 UTC XAUUSD order. Kate: per-counterparty cap of 150 new orders/s, adjustable within reason or per counterparty; trading resumes when the rate drops. Question answered.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1797430946854139

### xaufut-g-twilight — XAUFUT-G layers merge into big TOB qty in Twilight hour (9 Dec)
status: closed · since: 2026-12-09 · last: 2026-12-09 · closed: 2026-12-17
State: Nathan explained the Twilight-hour (21:00-22:00 UTC) anti-spoof hold merging layers into a big TOB quantity; no Rostro reply since 9 Dec; assumed accepted.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796857793309629

### hedger-maxvar-fomc — Scope cut max VaR for FOMC; off-book VaR above the limit (9 Dec)
status: closed · since: 2026-12-09 · last: 2026-12-09 · closed: 2026-12-17
State: Resolved 9 Dec: maxVar applies per instrument while Compass shows book-level VaR; config was correct, watch SI Total Net.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796844716835359

### fok-firewall-breach — 3 Dec FOK orders pending 20+ min after liquidity pool failed to restart
status: closed · since: 2026-12-07 · last: 2026-12-07 · closed: 2026-12-17
State: Rory explained 7 Dec: liquidity pool service did not restart cleanly in the 3 Dec break, 13 FOK/IoC orders unacknowledged, none filled; no reply since; assumed accepted.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796658234354679

### vip-fx-quality — VIP FX hedge-fund client: EURUSD/USDJPY slippage and stale quotes
status: closed · since: 2026-12-01 · last: 2026-12-01 · closed: 2026-12-17
State: No activity since 1 Dec; assumed resolved (Kate found no Mahi-side change).
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796141564487229

### c-book-lr-price — C book slippage: execution channel price differs from streamed price
status: closed · since: 2026-10-16 · last: 2026-11-26 · closed: 2026-12-16
State: No activity since 26 Nov; assumed resolved or folded into fa-lr-cap-72-tag.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1795708841519419

### index-widen-cmc — INV model widens indices when CMC widens (NDX, DOW, SPX, G30)
status: closed · since: 2026-11-23 · last: 2026-11-23 · closed: 2026-12-16
State: Widening rules live 23 Nov; no activity since; assumed resolved.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1795450352532299

### ndxfut-quote-pulls — NDXFUT-Z/NDXUSD quotes withdrawn ~5s at US data releases (6-12 Nov)
status: closed · since: 2026-11-17 · last: 2026-11-23 · closed: 2026-12-16
State: Upstream exchange pause on all LPs; no activity since 23 Nov; assumed resolved (see ld4-futs-md-gap for index futures).
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1795444054347649

### invast-hedge-cancels — Invast cancelling hedge limit orders and tag 163_0_900235
status: closed · since: 2026-11-18 · last: 2026-11-19 · closed: 2026-12-16
State: No activity since 19 Nov; assumed resolved (tags blacklisted from the hedger).
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1795092176898129

### vip-trial-skew — VIP end-client final trial: skew off on USDJPY/EURUSD
status: closed · since: 2026-10-30 · last: 2026-11-19 · closed: 2026-12-16
State: No activity since 19 Nov; assumed resolved (skew off on USDJPY/EURUSD for the trial).
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1795094125777979

### si-xau-sim — Internal sim: XAUUSD SI book loses money on classified flow (18 Nov)
status: closed · since: 2026-11-18 · last: 2026-11-18 · closed: 2026-12-16
State: Superseded by the 15 Dec SI book review in si-hedger-clips; no activity since 18 Nov.
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1795008638687359

### gbpnzd-roll-price — GBPNZD continuity-pool fallback at roll and continuity markup
status: closed · since: 2026-11-10 · last: 2026-11-13 · closed: 2026-12-14
State: No activity since 13 Nov; assumed resolved. Continuity markup ($50/M) raise in roll and twilight windows agreed 13 Nov after the 11 Nov GBPNZD model dropout.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1794545552790469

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
