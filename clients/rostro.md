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
last_catchup: 2026-12-17T08:14:18Z
status: active
---

## Now
Relationship under strain: the 14 Oct CMC futures freeze cost ~178k; five pricing-integrity roadmap outcomes still lack owners and dates. New commercials signed 11 Nov ($150K repayment settlement over 15 months); Sam Steele meeting still to be rebooked. Rostro keeps adding IC sub-account books and wants index hedging at IC by default. Kate heard second-hand (10 Dec) that Scope is up for sale.
Recent: 16-17 Dec: Scope's three PXM sessions dropped 15:19-15:41 UTC (RCA owed); SI1 hedger down again on a PXM-held IC order; Rostro says IC went latent from ~11:00 UTC 16 Dec and wants it off the reference price. 15 Dec: no IC futures market data after IC moved Scope to LD4 left $5.5M YM.H27 unhedged for hours; Scope disabling Jump feeds; Kate's SI book review shows +$19.7/M after changes. 11 Dec: $1M VaR off-book event, faster clearance tiers agreed; ~1.5M CHF unhedged via PnL netting, currency rec planned. 10 Dec: IC_SUBS_11 3-minute hold traced to PXM; higher-LR-cap FA channel proposed (no extra fee). 8 Dec call: ladder LR on FA, $200/month sub-book fee, IC LD4 hub, Integral SI book in the new year.

## Streams

### ic-latency-ref-price — IC_MARKETS latent from ~11:00 UTC 16 Dec; Rostro wants it off the reference price
status: open · since: 2026-12-17 · last: 2026-12-17
State: Riz asked Mahi to check IC_MARKETS latency from about 11:00 UTC on 16 Dec and, if confirmed, remove it from the reference price and move to CMC until fixed. Rostro were especially hit in US index futures on 16 Dec; they think IC pricing might be OK now but was definitely a problem yesterday. Rory will check and revert. Same day SI1 hedger timed out on an IC_MARKETS order (see ic-sub-books).
Next: Rory: confirm IC latency and revert; Mahi/Rostro: decide whether to drop IC from the reference price.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1797492406110219 https://mahifx.slack.com/archives/C08AQKRU953/p1797492935895559

### fix-sessions-drop-16dec — 16 Dec all three Scope PXM sessions disconnected 15:19-15:41 UTC
status: open · since: 2026-12-16 · last: 2026-12-17
State: Alexandre reported the Scope-X-VIP, VIP-VOL (and Insti) FIX sessions disconnected from 15:19 UTC (heartbeat timeout, then connection timeouts to Mahi's session port). Kate asked Scope to fail over to backup, which they did; sessions returned ~15:42-15:58 (VIP-VOL needed a sequence-number fix and Rostro enabling their side). Kate said trade details would follow. Rahul asked 17 Dec for the root cause for Scope's incident report; Shyam replied Mahi is still investigating.
Next: Mahi (Shyam/Kate): give Scope the root cause for 16 Dec 15:19-15:41; Kate: send trade details promised during the incident.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1797434573537459 https://mahifx.slack.com/archives/C08AQKRU953/p1797465949744209 https://mahifx.slack.com/archives/C08AQKRU953/p1797466373285699

### fdax-min-step — FDAX min size and step 0.25 to 0.1 for IC (16 Dec)
status: open · since: 2026-12-16 · last: 2026-12-16
State: Scope are aligning FDAX min and step to 0.1 on IC; Kate changed it from 0.25 to 0.1 for IC only and scheduled the restarts, which pick it up at EOD. Scope will send other affected symbols (IC product spec shared) so PXM and Mahi match.
Next: Scope: list of other affected symbols; Kate: EOD restart applying FDAX.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1797420684562189 https://mahifx.slack.com/archives/C08AQKRU953/p1797424653137909

### cmc-futs-dropouts — CMC as sole futures LP: recurring dropouts and rejects
status: open · since: 2026-08-26 · last: 2026-12-16
State: CMC is the only LP pricing gold futures (and XAUFUT, indices), so each dropout (25 Aug, 5 Oct, 29 Oct) leaves no price or fill. 16 Dec: Scope's new IC pool for spot indices (NDXUSD, SPXUSD, G30, DOWUSD) is set up; Alexandre asked for a test trade to flip hedging to it 17 Dec. Rakan's 9 Dec NDXFUT-Z stoppage matches the IC pause Kate confirmed 10 Dec. 11 Dec: a Scope-side CMC misconfig is fixed but needs a CMC feed bounce at the weekend restarts. 3 Dec: Alexandre wants an index hedging pool with IC default and some tags to CMC; IC DOW drifted above CMC. 25 Nov PXM rejected a GC.Z26 limit sell (step 1.0).
Next: Kate/Alexandre: call on index pool and tag split; Alexandre: IC on DOW drift; Isaac/Kate: GC.Z26 hedge size rounding to step 1.0; Kate: futures brokering-rule changes after EOD restart; Rostro: confirm IC min quantities, futures widening, Jump off as XAUFUT reference; Alex: NDXFUT-Z mapping in PXM; Rory: CMC feed bounce at weekend restart.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1787733565831759 https://mahifx.slack.com/archives/C08AQKRU953/p1797004116823189 https://mahifx.slack.com/archives/C08AQKRU953/p1797438907448269 https://mahifx.slack.com/archives/C08AQKRU953/p1797417925259219

### ic-sub-books — IC sub-account rev-share books (SUB 5/9/10/11, C House, Sub SI House)
status: open · since: 2026-08-24 · last: 2026-12-16
State: 16 Dec: hybridHedgerSI1 went down 20:43 UTC on an IC_MARKETS order timeout (PXM acked an 80 oz gold IoC then cancelled it 3 minutes later, as on 9 Dec); hedging again 21:00. 10 Dec: IC has no record of the 9 Dec 16:01 order and cannot do cancel-on-disconnect; PXM held it 3 minutes, blocking the IC_SUBS_11 hedger. Kate asked Scope for PXM to reject at once or cancel when the IC leg drops; Alex is checking with PXM. $200/month sub book channel fee okayed 8 Dec. Rostro tag flow is split into Compass sub books, each hedged via a hybridHedgerSub* to an IC_SUBS_* market through Scope's PXM Mahi_3 connection.
Next: Scope: PXM to reject or cancel on IC disconnect; Kate: set expected book status, tell Rostro about the $200/month fee, confirm sub 7 live after EoD restart, XAUFUT-G edit revert condition, SISub1 cancel delay, sub 11 futures 15 min SI cycle and XAG risk splitting, confirm HRP_Saxo, sub 8 go-live, MAHI_IC_SUBS_12 funded, Sub SI House holding-period page.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1787569899244609 https://mahifx.slack.com/archives/C08AQKRU953/p1796649956101939 https://mahifx.slack.com/archives/C08AQKRU953/p1796908759585369 https://mahifx.slack.com/archives/C08ALS66EDC/p1797455066645799

### commercials-reneg — Commercial renegotiation, value-add and relationship
status: open · since: 2026-08-19 · last: 2026-12-16
State: 16 Dec: Kate said Rostro now runs mainly risk managed books hedged to IC rev share books, with a small B book since ~Feb. 10 Dec: Scope reportedly up for sale (second-hand, unconfirmed). 8 Dec call: Rostro plans Integral in the new year with an SI book on that flow sent to HRP; Kate asked for trade data to sim. New sub books carry a $200/month channel fee. New terms signed 11 Nov, fees discounted by a $150K repayment settlement over 15 months. Sam Steele wants two sessions (crypto tool, equities portfolio tool); 13 Nov meeting postponed. Rostro open to global LR capped at $5/M. Will Carter's November value-add report awaits Kate's sign-off.
Next: Kate to reply signed off or hold on the November value-add report; Rostro to send Integral flow dataset; set up global LR (max $5/M); rebook the Sam Steele meeting (crypto tool, then equities).
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1787135711511859 https://mahifx.slack.com/archives/C08ALS66EDC/p1796725105282469 https://mahifx.slack.com/archives/C08ALS66EDC/p1797417936811359

### ld4-futs-md-gap — 15 Dec: $5.5M YM.H27 unhedged, no IC futures market data after move to LD4
status: open · since: 2026-12-15 · last: 2026-12-15
State: Alexandre reported a $5.5M YM.H27 position (since ~06:29 UTC) not hedging. Isaac bounced the hedger, then found no IC market data: Scope's provider moved to IC LD4 and IC had not configured futures there. Sub accounts had data by 09:12 but not standard IC_MARKETS; risk cleared 09:12 UTC. DAXH27 later showed no prices (wrong-symbol subscription, fixed) and a PagerDuty alert prompted Liam to ask for a check of the instrument definitions. Scope asked IC to confirm index futures tick sizes (NDX 0.01, SPX 0.01, DOW 0.1 from fills).
Next: Scope/IC: confirm index futures price increments and that standard IC_MARKETS futures data is configured on LD4; Mahi: check instrument definitions per the PagerDuty alert.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1797324645254259 https://mahifx.slack.com/archives/C08AQKRU953/p1797348449177659 https://mahifx.slack.com/archives/C08ALS66EDC/p1797348189881869

### jump-feeds-off — Scope disabling Jump feeds at EOD 15 Dec (no longer receiving pricing)
status: open · since: 2026-12-15 · last: 2026-12-15
State: Alexandre said Scope would disable the jump and jump_2 feeds at EOD on 15 Dec because Jump pricing is no longer received; Rory noted. Relevant to the Jump reference used for XAUFUT and recovery after CMC freezes.
Next: Mahi: confirm nothing in pricing or hedging still references the Jump feeds.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1797358517722009 https://mahifx.slack.com/archives/C08AQKRU953/p1797358554816809

### ic-ld4-hub — IC LD4 execution hub / pricing session for Rostro
status: open · since: 2026-12-08 · last: 2026-12-15
State: IC is setting up an LD4 hub so Rostro executes from London (NY4 pricing kept) to cut time to fill and avoid the FIX disconnection; testing was hoped for the week of 14 Dec. Kate asked whether it is a relay of the NY4 book (else hedging off prices NY4 may not honour); moving all IC pricing to it needs testing first on a dummy market. See ld4-futs-md-gap for the 15 Dec futures data gap.
Next: Scope/IC to confirm relay vs separate book and the LD4 execution readiness; Mahi to test a new session on a dummy market if needed.
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1796725105282469 https://mahifx.slack.com/archives/C08AQKRU953/p1796747455831329 https://mahifx.slack.com/archives/C08AQKRU953/p1797325333340329

### si-hedger-clips — SI hedger XAUUSD: trial of 100 oz clips on IC (26 Nov)
status: open · since: 2026-11-26 · last: 2026-12-15
State: 15 Dec Kate's review (Rostro happy): SI+off book P&L -$137k (-$7.3/M, 2-25 Nov) to +$289k (+$19.7/M, 26 Nov-15 Dec; +$10.9/M without 11 Dec), SI1 gold hedge cost $36/M to $24/M, includes reval and a short window. 10 Dec: backstop kept on normal clips (it must clear risk; firings rose from ~8 to ~117 orders a day); added orderSpeedScaling 1.4 to VAR-CLEARANCE, VAR-CLEARANCE-HIGH priority -2 to 3, hedger bounced. Remaining cost is the high VaR rule (~$70/M) and backstop (~$42/M). IC fill/reject ~76ms (likely London-NY).
Next: Kate to watch backstop firing after the changes, then the 50k VaR switch (revert if clearance slows too much); re-measure IC response once LD4 hub is live.
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1795689120574719 https://mahifx.slack.com/archives/C08ALS66EDC/p1796725105282469 https://mahifx.slack.com/archives/C08ALS66EDC/p1796907998313449 https://mahifx.slack.com/archives/C08ALS66EDC/p1797328928166019

### fa-lr-cap-72-tag — Tag 72_0_n/a burst on FA stream: LR capped at $30/M, notional cap ladder
status: open · since: 2026-12-01 · last: 2026-12-14
State: 14 Dec: tag 124_0_100149 sold $67.4M XAUUSD on FA in 3s, using up the FA bid's LR allowance; the bid was quoted 12c lower until it refilled at 12:15 UTC, spread 8-10c to ~24c. LR cannot be reset manually. 10 Dec: this tag closes its whole position at once; lowering burst would hit everyone on FA. Kate proposes a separate channel with a higher LR cap via multi channel config (needs an EOD restart) and interim counterparty LR for the tag; Andrew: no additional fee. 8 Dec: Rostro happy with ladder LR on the notional cap, to be configured on the FA channel.
Next: Scope to confirm the separate higher-cap channel and interim counterparty LR for 124_0_100149; Kate to tell Alex no extra fee, set up the ladder LR on the FA channel and find a way to add counterparty LR (tags 148_, 150_) without capping channel LR.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796121310291529 https://mahifx.slack.com/archives/C08AQKRU953/p1797253759110279

### offbook-fast-clear — Off-book XAUUSD risk held ~30M, $1M VaR (11 Dec); faster clearance tiers
status: open · since: 2026-12-11 · last: 2026-12-11
State: With the SI hedger on 1 lot clips, the off-book hedger held about 30M XAUUSD for minutes and VaR reached $1M. Isaac proposed two faster off-book XAUUSD clearance tiers at 5x and 10x max VaR ($200k and $400k at the current $40k; the 10x tier opens the spread filter fully, the 5x tier takes IC's deeper levels). For manual intervention Scope can raise the DTA speed multiplier on hybridHedgerOffBook1 (default 1, base ~1500 VaR/s) and reset it afterwards. Alexandre said it sounds great.
Next: Scope to confirm go-ahead for the faster rules (Alexandre's reply reads as yes); Isaac to add them.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796998330122789 https://mahifx.slack.com/archives/C08AQKRU953/p1797006526381039

### chf-pnl-currency-rec — ~1.5M unhedged CHF risk: non-USD PnL netting hides it from the hedger (11 Dec)
status: open · since: 2026-12-11 · last: 2026-12-11
State: Alex flagged about 1.5M unhedged CHF risk in the risk-managed books. Positions net to ~+1.3M CHF, but the position service holds ~-1.26M CHF of PnL, so the hedger sees ~0 while LPs (which convert PnL to USD) carry the full amount. Kate planned a currency rec over the weekend of 12-13 Dec converting non-USD PnL to USD; it will rebuild until PnL converts to USD automatically. Related to fx-usd-short-pnl (USDCHF weekend position).
Next: Kate: weekend currency rec (confirm done); automatic PnL-to-USD conversion still missing.
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1796987585490529

### tag-brokering-xau — Toxic tags brokered on gold (79_16_1502328, 90_15_praxis; 150_0_1102181_100076 on XAUFUT)
status: open · since: 2026-11-20 · last: 2026-12-08
State: 8 Dec: Alexandre asked where to broker tags under 173_ (the toxic ones, many of them, plus sharp tags and 98_1_*) to the non rev share pool in XAUUSD; Kate checked and adding 173_* to the existing override will do it, 98_1_* pending in the thread. Earlier: 79_16_1502328, 90_15_praxis brokered via SI BOOK rule (20 Nov). 23 Nov: 150_0_1102181_100076 on XAUFUT looks like latency arb; green light to broker it, gold only; Kate is setting up a rule.
Next: Kate to add 173_* to the override (and confirm 98_1_*); set up the 150_0_1102181_100076 brokering rule; Alexandre to say CMC or IC.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1795189621971919 https://mahifx.slack.com/archives/C08AQKRU953/p1795450753823659 https://mahifx.slack.com/archives/C08AQKRU953/p1796741967956879

### centroid-fix-outage — 6 Dec Centroid FIX sessions down at open (Beeks ARP fault)
status: open · since: 2026-12-06 · last: 2026-12-07
State: Rostro's Centroid FIX sessions did not connect from the 21:30 UTC open on 6 Dec. Beeks cross-connect gateway unreachable (VLAN 2203, same fault as Amana); Beeks added a static ARP entry ~22:53 UTC and sessions were up before the gold open. The Centroid B2B session was still not connected and CMC SP500/NAS100/WS30 index feeds had not started streaming (indicative prices); Scope emailed Centroid. 7 Dec Rakan asked for the root cause.
Next: Mahi (Shyam/Kate): give Scope the root cause and Beeks follow-up; confirm B2B session and CMC index feeds recovered.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796593429000159 https://mahifx.slack.com/archives/C08AQKRU953/p1796627530888729

### fx-usd-short-pnl — 30 Nov FX loss ~17k on SI from USD short, PnL comparison
status: open · since: 2026-11-30 · last: 2026-12-01
State: Alexandre reported a ~17k FX loss on 30 Nov on small volume (110M EURUSD) that looks like a short USD position rather than trading, and asked for an FX PnL decomposition page and a way to cut that exposure. Mahi's FX book PnLs include XAUUSD and show a much smaller move. 1 Dec call: Riz thinks some meta markouts were stuck; Kate found Mahi probably held a USDCHF position over the weekend because the Friday_Close hedging rules only had EURCHF, and added USDCHF (digging further).
Next: Kate to finish the USDCHF/Friday_Close check and reconcile Mahi book PnL with Rostro's figure.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796062020624779 https://mahifx.slack.com/archives/C08ALS66EDC/p1796125852852559

### position-breaks — Position breaks and position recs
status: watching · since: 2026-09-04 · last: 2026-12-16
State: 16 Dec: Scope saw a 600k AUDCAD break; Kate showed Mahi booked the ten client sells once (hedged via AUDUSD/USDCAD) and Riz traced it to a late Rostro end-of-day position snapshot (22:03) that double-counted 22:00-22:03 trades in their rec table; no risk, Rostro to fix. Earlier: 28 Oct Kate booked rev share positions to fix long-term Centroid breaks. 28 Oct Kate booked rev share positions to fix long-term Centroid breaks. 5 Nov Alexandre flagged a 2k GBPJPY break on the SI book vs Scope's coverage account; Rory asked for its position, no answer seen.
Next: Rostro: fix the late EOD snapshot; Riz to confirm whether top-up allowed was intended on the rule; Oliver to rec CLIENTS_NET; Alexandre to share the GBPJPY coverage position; Cameron to roll out the VaR alerting.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1788504725919689 https://mahifx.slack.com/archives/C08AQKRU953/p1793892499283759 https://mahifx.slack.com/archives/C08AQKRU953/p1797421157747469 https://mahifx.slack.com/archives/C08AQKRU953/p1797425116952899

### adaptive-skew-pitch — Move Rostro onto adaptive skew after NFP
status: watching · since: 2026-11-06 · last: 2026-11-06
State: No activity since 2026-11-06; kept as watching, owner still needed. Will Carter: Rostro's B_INSTI_VIP book barely moved on the 6 Nov NFP release (skew ~$3/M, LR $4/M, $56M volume) versus much larger skew and LR at other clients. He proposes replaying the release on a sim with adaptive skew and switching on the measured result. Skew is off on USDJPY/EURUSD for the VIP trial (see vip-trial-skew).
Next: owner needed for the adaptive-skew sim; Kate reviewing the skew set-up.
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1793975301078089 https://mahifx.slack.com/archives/C08ALS66EDC/p1793980120503819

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

### order-rate-limit — RATE_LIMIT_EXCEEDED reject on Scope SI session (16 Dec)
status: closed · since: 2026-12-16 · last: 2026-12-16 · closed: 2026-12-17
State: Rakan queried a reject on a 13:30 UTC XAUUSD order. Kate: per-counterparty cap of 150 new orders/s, adjustable within reason or per counterparty; trading resumes when the rate drops. Question answered.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1797430856184219 https://mahifx.slack.com/archives/C08AQKRU953/p1797430946854139

### xaufut-g-twilight — XAUFUT-G layers merge into big TOB qty in Twilight hour (9 Dec)
status: closed · since: 2026-12-09 · last: 2026-12-09 · closed: 2026-12-17
State: Nathan explained the Twilight-hour (21:00-22:00 UTC) anti-spoof hold merging layers into a big TOB quantity; no Rostro reply since 9 Dec; assumed accepted.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796852489559779 https://mahifx.slack.com/archives/C08AQKRU953/p1796857793309629

### hedger-maxvar-fomc — Scope cut max VaR for FOMC; off-book VaR above the limit (9 Dec)
status: closed · since: 2026-12-09 · last: 2026-12-09 · closed: 2026-12-17
State: Resolved 9 Dec: maxVar applies per instrument while Compass shows book-level VaR; config was correct, watch SI Total Net.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796840328408169 https://mahifx.slack.com/archives/C08AQKRU953/p1796844716835359

### fok-firewall-breach — 3 Dec FOK orders pending 20+ min after liquidity pool failed to restart
status: closed · since: 2026-12-07 · last: 2026-12-07 · closed: 2026-12-17
State: Rory explained 7 Dec: liquidity pool service did not restart cleanly in the 3 Dec break, 13 FOK/IoC orders unacknowledged, none filled; no reply since; assumed accepted.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796651676066989 https://mahifx.slack.com/archives/C08AQKRU953/p1796658234354679

### news-fill-queries — News-release widening and slippage queries (CPI 10 Nov, NFP 4 Dec)
status: closed · since: 2026-12-04 · last: 2026-12-04 · closed: 2026-12-07
State: NFP widening and CPI slippage queries answered as market conditions; Alexandre left config unchanged.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796401154626499

### vip-fx-quality — VIP FX hedge-fund client: EURUSD/USDJPY slippage and stale quotes
status: closed · since: 2026-12-01 · last: 2026-12-01 · closed: 2026-12-17
State: No activity since 1 Dec; assumed resolved (Kate found no Mahi-side change).
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1796134741782799 https://mahifx.slack.com/archives/C08AQKRU953/p1796141564487229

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

### rostro-tickstore-disk — Tickstore disk nearly full after hung S3 uploader (19-20 Nov)
status: closed · since: 2026-11-19 · last: 2026-11-20 · closed: 2026-12-07
State: Hung uploader killed 20 Nov, no tick data lost.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1795185855681029

### invast-hedge-cancels — Invast cancelling hedge limit orders and tag 163_0_900235
status: closed · since: 2026-11-18 · last: 2026-11-19 · closed: 2026-12-16
State: No activity since 19 Nov; assumed resolved (tags blacklisted from the hedger).
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1795092176898129

### vip-trial-skew — VIP end-client final trial: skew off on USDJPY/EURUSD
status: closed · since: 2026-10-30 · last: 2026-11-19 · closed: 2026-12-16
State: No activity since 19 Nov; assumed resolved (skew off on USDJPY/EURUSD for the trial).
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1795094125777979

### tag-254-slippage — 254_* tags complaining of slippage, brokered to non rev share
status: closed · since: 2026-11-19 · last: 2026-11-19 · closed: 2026-12-07
State: No activity since 2026-11-19; assumed resolved (INSTI VIP rule brokers classified 254_0_* tags).
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1795094232163479

### xagusd-v-ic-stale — XAGUSD.v latency complaint traced to stale IC feed (18 Nov)
status: closed · since: 2026-11-18 · last: 2026-11-19 · closed: 2026-12-07
State: No activity since 2026-11-19; assumed resolved (XAGUSD.v tracks stale IC feed; IC to link via PXM NY4).
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1795098207570049

### si-xau-sim — Internal sim: XAUUSD SI book loses money on classified flow (18 Nov)
status: closed · since: 2026-11-18 · last: 2026-11-18 · closed: 2026-12-16
State: Superseded by the 15 Dec SI book review in si-hedger-clips; no activity since 18 Nov.
Refs: https://mahifx.slack.com/archives/C08ALS66EDC/p1795008638687359

### latency-edge-143 — Client 143_0_9963 latency-edge trades and slower Mahi price update
status: closed · since: 2026-11-17 · last: 2026-11-17 · closed: 2026-12-07
State: No activity since 2026-11-17; assumed resolved (longer last look offered on 143_0_9963).
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1794929593046499

### gbpnzd-roll-price — GBPNZD continuity-pool fallback at roll and continuity markup
status: closed · since: 2026-11-10 · last: 2026-11-13 · closed: 2026-12-14
State: No activity since 13 Nov; assumed resolved. Continuity markup ($50/M) raise in roll and twilight windows agreed 13 Nov after the 11 Nov GBPNZD model dropout.
Refs: https://mahifx.slack.com/archives/C08AQKRU953/p1794545552790469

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
