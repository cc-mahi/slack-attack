---
slug: gtcfx
aliases: [gtc-global-trade-capital]                       # MahiProduct billing slug
refs:
  vibepulse: null                                          # no ../VibePulse/.claude/clients/gtcfx.yaml yet
  billing: ../MahiProduct/data/billing/clients.json        # entry: gtc-global-trade-capital
  hosts: ../MahiProduct/data/client-hosts.json             # entry: gtcfx (s3Slug GTCFX; LDN)
  wiki: ../MahiProduct/wiki/clients/gtcfx.md
  onboarding: ../MahiProduct/data/onboarding/gtcfx.json    # stage tracker
channels:
  internal-gtcfx: C0AKAPLU78W
  mahi-gtcfx: C0AKRP8C049
contacts:
  - {name: Manglai, role: "GTC - main day-to-day counterpart; decides which symbols/servers move to Mahi and when"}
  - {name: Marios Lysandrou, role: "GTC - connectivity/ops; requests new OZ/Centroid/HRP sessions, reports rejects and disconnects"}
  - {name: Antreas Florentzou, role: "GTC - ops/trading; pricing controls, tag moves between A/B book, OZ session times"}
  - {name: John (Jun Yang), role: "GTC - raises pricing-quality issues (XAG quote jumps); has Compass access", confidence: low}
  - {name: Ralich, role: "OneZero - waived OZ per-million fees on GTCFX flow to Mahi; David Cooney's contact", confidence: low}
  - {name: Lochlan, role: "OneZero - internal-only escalation route if OZ fee/support talks stall; not to be shared with GTC", confidence: low}
last_catchup: 2026-12-16T08:13:25Z
status: active
---
## Now
GTC is live and ramping: FX, XAGUSD and XAUUSD route to Mahi over 7 OneZero hubs plus PXM and Centroid, with an A Book account live since 2026-10-06.
Main risk is load and stability: cent flow drives ticket rates. 11-30 riskPathBBook crashed four times (heap too small for 2h of ~400 trades/s; PR 1121 moves 12 GiB from riskPathMT, needs a restart window) and gateway2 force-cancelled ~1,161 XAU orders to DB back-pressure; the trading-1 MySQL disk hit 0% again 12-07, with a weekend-TRUNCATE Archiver fix now pushed (see infra-disk-alerting).
24/7 XAU is the priority (hosting/DR plan, new 250k tier). GTC keeps raising XAU price quality: weekend-close spreads (12-01) and a 12-02 XAU vs XAU247 rollover gap, both awaiting Mahi. November value-add $6.17M ($11.21/M), report signed off. NFP gold result still needs an owner.

## Streams

### scope-b2b-feeds — Scope and B2Broker feeds, CFD go-live next
status: open · since: 2026-12-15 · last: 2026-12-16
State: GTC is adding two more feeds alongside the existing connections. Scope: Antreas sent credentials 12-15; Isaac added the session (stream GTC_MAHI_SCOPE for orders and market data, suffix .s, to pick up at EOD) and Antreas confirmed it connected 12-16. B2Broker: credentials sent 12-16 with suffix .b, which will pick up after GTC's bridge restart. Isaac's open question on whether BRN.s and WTI.s also need subscription mappings was unanswered. From the 12-15 call, GTC wants to go live on CFDs next (CL1USD, CO1USD).
Next: GTC (Antreas) to answer the BRN.s/WTI.s mapping question; Mahi to confirm the B2Broker session after GTC's bridge restart; CFD go-live for CL1USD and CO1USD to be scoped.
Refs: https://mahifx.slack.com/archives/C0AKRP8C049/p1797330414305769 https://mahifx.slack.com/archives/C0AKRP8C049/p1797405351786979

### xau247-ha-hosting — 24/7 XAU extra servers, DR and weekend hosting
status: open · since: 2026-11-10 · last: 2026-12-15
State: Plan (Isaac 11-11, Andrew agreed): hot/hot with a secondary set in AWS ($5-8k/month, unverified), primaries on the Beeks cluster; Equinix Private Cloud the alternative. GTC has 9 connections (7 OZ hubs, PXM, Centroid), so 18 secondary session pairs, whitelisting and bridge failover are needed. Andrew wants a written failover/weekend release plan before costing; Isaac's draft to Manglai asks GTC to ask OneZero, PrimeXM and Centroid about Fabric (Megaport an alternative) and which MT servers sit behind each hub. Beeks answers (Martyna) outstanding. 11-23: XAUUSD_24_7 subscribable from EOD, tXAUUSD to be discontinued once GTC confirms. 11-24: GTC asked to own the AWS hosting; Liam favours a flat no and suggests GTC ask OneZero for dedicated AWS connectivity (Fabric/Megaport or Equinix LD5 hosted connection). 12-08 Isaac: GTC treats the AWS secondaries as agreed on their end; Mahi still has to send costs and contract amendments for the new servers. Plan is one doc covering AWS costing and on-charge, banded weekend XAU volume costs and weekend support tiers, formally agreed before the amendment goes out. Liam asked whether GTC was asked about AWS dedicated connectivity; Isaac had and will chase. 12-15 call: Manglai (back from a trip) will revert on the 24/7 pricing proposal and backup servers; Stefanos was concerned about weekend support after 48h of spiky prices, and Isaac said monitoring improves at 24/7 as priced products are 23/5 today.
Next: Isaac to send the costing/on-charge doc and contract amendment, and chase GTC/OneZero on AWS dedicated connectivity; Isaac/Manglai call on hosting and 24/7 commercials; Liam/Dev to confirm the answer on GTC-owned hosting; GTC to confirm the switch to XAUUSD_24_7; GTC (Manglai) to answer the Fabric and MT-server questions; Isaac to finish the DR/release plan and send quote; Beeks (Martyna) to revert.
Refs: https://mahifx.slack.com/archives/C0AKAPLU78W/p1794306401214489 https://mahifx.slack.com/archives/C0AKRP8C049/p1794309472636159 https://mahifx.slack.com/archives/C0AKAPLU78W/p1796724902186209 https://mahifx.slack.com/archives/C0AKAPLU78W/p1797330214712409

### infra-disk-alerting — Trading-server disk, replica and alert hygiene
status: open · since: 2026-08-10 · last: 2026-12-07
State: vg03-mysql extended repeatedly through September (no room left, ZD 23574); replica restored 10-05; CHG-2610-XJSN (10-29) freed 550G on the DB master. The `mysql_optimize_enable=false` question from 2026-08-10 never got a reply. 11-13 Arun saw the B_CLIENTS_LDN USD rounding drift behind tradePositionInconsistent again and proposed an Open adjustment of -0.14829.
On 2026-11-25 the MySQL volume on trading-1 hit 0% free at 02:40 UTC and DB writes stopped until Daria purged binary logs about 03:20; arbHedger1, riskReportingExtended1 and pricerWknd1 died and were back ~03:23. Shyam purged again (207G free); binary logs grow ~11 GB/hour (refill in ~12 hours), the trading-2 replica is also growing, and neither VG can extend. Fourth purge in five days (Zendesk 23911).
On 11-30 15:02:40-50 UTC gateway2 force-cancelled ~1,161 XAUUSD client orders on GTC-B-Orders-OZ-2 (excessive internal latency; broker back-pressure from slow DB writes in messagePersister1), PagerDuty incident raised; Cameron flagged the orders need reconciling. Daria raised risk.currencyPairPositions.quantityValidationEpsilon from 0.1 to 1.0 that evening.
On 12-07 the trading-1 MySQL disk hit 0% again (PagerDuty 13:11Z); Inald emptied five large tables under CHG-2612-X9W3 (13:18Z, 4 verify checks pending). Isaac's fill counts show no gap from 13:06Z. Liam then pushed a longer-term fix: the Archiver could not keep up with GTC's data rate using DELETEs, so a new Archiver mode TRUNCATEs on the weekend (7-day retention, bulk still in Pulse), which also cuts binary log writes.
Next: reconcile the ~1,161 cancelled orders; watch whether the weekend-TRUNCATE Archiver mode holds disk growth and Inald to close the CHG-2612-X9W3 verify checks; someone to answer the mysql_optimize_enable question.
Refs: https://mahifx.slack.com/archives/C0AKAPLU78W/p1790734299323199 https://mahifx.slack.com/archives/C0AKAPLU78W/p1790870773608959 https://mahifx.slack.com/archives/C0AKAPLU78W/p1795587506259939 https://mahifx.slack.com/archives/C0AKAPLU78W/p1796662832032649

### restart-pricing-gaps — Restart windows, pricing cut-offs and S3 data latency
status: open · since: 2026-11-11 · last: 2026-12-14
State: 12-14 Stefanos asked Mahi to look at weekend 24/7 XAU pricing ("seems off", Compass price-forensics link on CLIENT_PRICE_WKND_LDN); Daria said Mahi will review. 12-07 Stefanos showed 6 weekend gold gaps on MT5; Isaac explained: a one-second continuity-pricing issue 12-04 23:11 (protection improved live 12-07), OS patching rebooting one trading server 12-05 02:01-02:10, the Saturday FIX reset 15:01-15:59 UTC, and a central restart 12-06 03:00-03:13. A backup source for weekend gold pricing went live 12-07 so a primary feed restart should no longer gap. Restarts: Sat 10:05-10:40 NY (logoff 10:01-10:59), central source restart Sunday 01:00 UTC, patching one server at a time in the Fri 17:00-Sun 17:00 NY window; the 22:00 UTC EOD restart adds gateway capacity and pricer failovers can gap a single-sourced feed. 12-02 Swift said the 00:00-01:00 GMT+2 indicative pricing was unintended and fixed; a 24h gold feed is being built for GTC to test. 12-01 call: one connection was not on the weekend price (fixed), MWMS and BMSL removed from illiquid timezones, Isaac disabled LP benchmarking on the WKND price outside 23/5 hours and asked GTC to stop XAUUSD streams reaching Mahi over weekends unless sending a legitimate 24_7 price. 12-01/12-02 Stefanos asked why WKND XAUUSD went so wide at the 30 Nov close and reported XAU vs XAU247 inconsistencies at the rollover; Kate said Mahi will look. S3 MarketData lands in 15-minute batches. tXAUUSD went indicative over 14-15 Nov from an over-conservative safeguard (likely the Sanity Check node, Will's backtest to confirm); weekend gold settings still being tuned. 11-24 Stefanos asked what Client_Price_WKND_ldn does at a weekend cut-off; Isaac checking. 11-25 no XAUUSD prices ~02:50-03:20 UTC was the trading-1 MySQL disk fill (see infra-disk-alerting).
Next: Daria/Mahi to review the weekend 24/7 XAU pricing Stefanos flagged 12-14 and reply; Stefanos to confirm the gaps are gone after the backup source; Kate to answer Stefanos on the 12-02 rollover XAU vs XAU247 gap; GTC to disable XAUUSD streams over weekends and roll; Mahi (Kate/Isaac) to explain the 30 Nov close-time wide spread and hiccups on CLIENT_PRICE_WKND_LDN; Isaac to answer the WKND cut-off question and report OZ-2 session health for 02:50-03:20 UTC; Isaac (out this week, back after) to fix the weekend gold safeguard settings; Will's backtest to confirm the Sanity Check node cause; check the 22-23 roll-hour pricing after the weekend restart applies the new HRP sessions.
Refs: https://mahifx.slack.com/archives/C0AKRP8C049/p1794402600953049 https://mahifx.slack.com/archives/C0AKRP8C049/p1794907764858049 https://mahifx.slack.com/archives/C0AKRP8C049/p1795709414893329 https://mahifx.slack.com/archives/C0AKRP8C049/p1797230932893249

### mt-api-ip-whitelist — GTC IP whitelisting of MT Manager/Web API access
status: open · since: 2026-12-14 · last: 2026-12-14
State: On 12-14 Manglai asked for all public IPs Mahi uses to reach GTC's Manager API and Web API, as GTC will restrict access by IP whitelist. Isaac replied that Mahi connects to all MT4/MT5 servers (Live 1-5, MT5 Prime) manager accounts from a single IP (the AWS one), has no backup/failover IP and does not use the Web API, and asked GTC to say when whitelisting goes live. Rory had also agreed to send the requested details.
Next: GTC (Manglai) to confirm when whitelisting goes live; Mahi to watch the MT manager connections when it is applied and warn GTC before any IP change.
Refs: https://mahifx.slack.com/archives/C0AKRP8C049/p1797236910185299 https://mahifx.slack.com/archives/C0AKRP8C049/p1797242862360639

### compass-26-4-upgrade — Compass 26.4 release on GTC's environment
status: open · since: 2026-12-04 · last: 2026-12-05
State: Leonardo announced to GTC on 12-04 that the Compass environment upgrades to the latest version this weekend, monitored over the open. CHG-2612-FH05 (Compass 26.4, staged, live at the weekly reboot, 04 Dec 16:00Z to 06 Dec 04:30Z) was approved (Liam seen) and logged implemented at 12-05 04:05Z, with 8 of 8 verify checks pending.
Next: Leonardo to complete the 8 verify checks by Thu 12-10; watch for post-upgrade issues over the open.
Refs: https://mahifx.slack.com/archives/C0AKAPLU78W/p1796400240041299 https://mahifx.slack.com/archives/C0AKRP8C049/p1796400624656609 https://mahifx.slack.com/archives/C0AKAPLU78W/p1796443557410869

### nfp-gold-review — NFP result: LR, skew and PSM flat on gold
status: open · since: 2026-11-06 · last: 2026-12-04
State: The 12-04 NFP repeated it on gold: in the 13:30-13:33 UTC release XAUUSD skew (billing counter) lost $18.7k (-$33/M) against +$5/M in the baseline hour, LR made $16.2k ($28/M), net Mahi levers -$2.5k; several clients lost XAUUSD skew through the print, so it looks network-wide. Will's skew-health-check calls it a small, wide give-back, not abuse (-$13/M inside a +$267/M inception capture, 47% of fills against the house, no standout counterparty); the XAUUSD rule is an IFMS plus flow-price-thresh composite using MAXIMUM with a benchmark-spread term, so size rose with spread at the print. Ask: fold GTCFX into the same release-time sizing replay as Toponetrader; no standalone change. Will Carter's review of the 2026-11-06 NFP (B_CLIENTS_LDN, 13:30-13:33 UTC, $98M XAUUSD) found LR $343 ($3.3/M, not scaled to the event), skew about -$2.8/M and nothing firing in PSM on gold; his actions (why LR did not scale, sim adaptive skew, check gold in PSM scope) have no owner.
Next: Isaac (named lead on the 12-04 post) to fold GTCFX into the release-time skew sizing replay; owner still needed for the 11-06 lr-health-check and psm-health-check follow-ups.
Refs: https://mahifx.slack.com/archives/C0AKAPLU78W/p1793977971609499 https://mahifx.slack.com/archives/C0AKAPLU78W/p1796395284519859 https://mahifx.slack.com/archives/C0AKAPLU78W/p1796395698189999

### riskpath-stability — riskPath stalls, OOM crash-loops and yield-profile gaps
status: open · since: 2026-09-02 · last: 2026-11-30
State: On 11-30 riskPathBBook (trading-1) crashed four times (01:40, 07:19, 13:26 OOM; 15:20 JVM abort), each taking B-book pricing down 2-16 minutes. Cameron's heap histograms show no leak: it holds the 2h minimum retention of per-trade state (~2.37M trades at ~400 trades/s, ~11.5 KB each, ~33 GB) against a 32 GiB heap. Fix proposed in MfxCompassInfrastructure PR 1121 (Liam reviewing): move 12 GiB from riskPathMT (7-day peak 14 GB of 32) to riskPathBBook, needing a riskPathBBook restart and a short B-book gap, ideally after the London close. Earlier: unbounded-map OOM loop (fixed, process split); yield profiles missed ~31% of XAU fills in Sep and classification is off for A and drop-copy profiles since 09-11 (ZD 23547). The stall/overflow-crash fix (CHG-2610-MBV3) was rescheduled to 10-15 with no completion message seen; stream-overflow crashes are tracked in signalprocess-crash.
Next: Liam to review/merge PR 1121 and a restart window for riskPathBBook agreed; Isaac/Liam to confirm the 10-15 deploy landed; re-enable classification on A/drop copy once safe.
Refs: https://mahifx.slack.com/archives/C0AKAPLU78W/p1788309377675289 https://mahifx.slack.com/archives/C0AKAPLU78W/p1792065637260039 https://mahifx.slack.com/archives/C0AKAPLU78W/p1796056666569069

### pricing-skew-tuning — Skew, spread and last-look tuning
status: open · since: 2026-08-19 · last: 2026-11-27
State: Skew tuned repeatedly (XAG ceilings, IFMS leg removed 10-07, arb protection, FX skew cut 10-26); controls include opening-window last look, indicative XAU around the open, 8 cent min TOB. XAG spikes came from price formation swapping FINALTO/SWIFT; GTC to choose XAG reference markets. 11-11 XAU spikes traced to a crossed market in central formation. 11-25 John reported a repeating XAG spike; Daria removed HRP_XTX from mid formation. 11-26 an XAUUSD open spike (~3577 vs 3567) was traced by Shyam to HRP_ARG, removed from XAUUSD mid formation and the MWMS panel (mid selection may need review). 11-27 Stefanos asked about spike filters and the XAUUSD feed list. Isaac's root cause of the 22 and 26 Nov XAUUSD open spikes: HRP_ARG won crossed-book checks in the adaptive mid because crosses settle on historical Variation score, so the quietest LP beat consensus. Changes: filterBy reordered to Opinion first (distance from consensus decides crosses), adaptive sampling cut from 25/50ms to 10ms with metricUpdateFrequency raised to 250 to keep rescoring cadence, and an engine fix in crossedFiltering (drop the feed furthest from the panel median before falling back to scores) may be needed.
Next: Mahi to answer Stefanos on spike filters and the XAUUSD feed list (no reply seen in channel), confirm the mid-formation changes are deployed and decide on the crossedFiltering engine fix; Daria to investigate the HRP_XTX feed and prevention of XAG spikes; Isaac to return with skew-improvement options incl. predictive spread modulation and give GTC before/after values; GTC to send tick data from both hubs for 23:55-00:15 their time so Isaac can confirm the OZ vs OZ-3 spread difference; Rory checking the 10-12 FX spike report; GTC to pick the XAG reference markets (Shyam will change and restart on request).
Refs: https://mahifx.slack.com/archives/C0AKRP8C049/p1788911767407019 https://mahifx.slack.com/archives/C0AKAPLU78W/p1795778563179789

### commercial-value — Pilot value case and billing
status: open · since: 2026-08-19 · last: 2026-12-02
State: November value-add is $6.17M on $550.36bn ($11.21/M; FI/skew $3.85M, LR $2.32M), up from $1.67M in October, $8.15M since go-live; Isaac signed off the November report 12-01 (fee multiple now ~61.7x against the $100k Fixed Fee); Sep-Nov averages $2.72M/month on pricing and LR, just under the $3M tier (September PSM $1.62M excluded, drop-copy bug). Isaac sent GTC the five standout gold hours ($406.5k); Stefanos will discuss it next Tuesday. Upsell is 24/7 XAUUSD. OZ's fee waiver (quiet) stands. 11-10/11-11: for 24/7 GTC is quoted hosting at cost (AWS), a $3k/month cluster-management fee, a 24/7 support fee and a new 250k/month tier above 5m value-add on the 3-month lookback (current: base 100k, 3m 150k, 4m 200k); needs a contract amendment. 11-16/17: GTC believes its bill is paid (24-hour rule); Bonnie is sending their reply to billing. 11-25 Isaac added a notional cap ladder raising LR on orders over 300k to $100/M (est. +163k/week, internal); 11-26 it was running ~$41,800/day. Andrew set out the contract reading: Aug-Oct were pilot months at $50k, November is the first at $100k (Schedule 1 cl. 2.2), and the step-ups to $150k at $3m/month and $200k at $4m/month use a three-month average of LR, PSM and skew revenue (cl. 2.3); Isaac's understanding is that pilot months count towards it.
Next: Andrew/billing to confirm whether pilot months count towards the cl. 2.3 average; billing to reconcile GTC's payment claim with Bonnie's forwarded reply; Isaac to send the signed-off November email to GTC senior contacts in the first week of the month; Mahi to discuss value-add moments with GTC on Tuesday 12-08; Isaac to present the tier to GTC and send the quote once the Fabric answers, AWS figure and DR plan are in.
Refs: https://mahifx.slack.com/archives/C0AKAPLU78W/p1788950931799769 https://mahifx.slack.com/archives/C0AKAPLU78W/p1790674407124919 https://mahifx.slack.com/archives/C0AKAPLU78W/p1794917700995739 https://mahifx.slack.com/archives/C0AKAPLU78W/p1796137973686069

### sltp-execution — Stop-loss/take-profit orders from OneZero without slippage
status: open · since: 2026-11-24 · last: 2026-11-24
State: On the 2026-11-24 call GTC said it is asking OneZero to pass stop-loss and take-profit info so Mahi can execute those orders without slippage (probably no last look at the touch, maybe no LR). Isaac proposed the cleaner route of a trigger type on the order: Mahi already reads custom FIX tag 9249 on new orders (6 = stop loss, 7 = take profit), so OZ populating it avoids changing the counterparty tag; he also wants open/close flagged, and asked whether GTC accepts cancel-and-retry of the limit price when the market passes through without trading, and what fill ratios are expected (he and Andrew warn it can give undeserved positive slippage; Andrew thinks it is doomed unless clients are deserving). Manglai agreed and asked for the latest FIX spec to pass to OneZero; Liam said to ask him to have OZ email support.
Next: Manglai to get OZ to email support; Mahi to provide FIX spec/answers on 9249, open/close and fill-ratio expectations.
Refs: https://mahifx.slack.com/archives/C0AKAPLU78W/p1795518584012859 https://mahifx.slack.com/archives/C0AKAPLU78W/p1795530609096189

### mt-analytics-plugin — GTC MT server issue and Mahi analytics plugins
status: open · since: 2026-11-19 · last: 2026-11-23
State: On 2026-11-19 Manglai reported an issue on a GTC MT server with a screenshot and an unfamiliar source IP 170.75.204.2, and asked Mahi to advise on it. Liam said it looked like a Beeks IP not allocated to Mahi (Mahi's only direct MT connectivity is 18.130.191.84 in AWS, otherwise via bridge providers), but stopped Mahi's analytics services/plugins on the MT windows server as a precaution and asked if it helped. Manglai said John will confirm; no confirmation seen. On 2026-11-23 Isaac noticed the MT servers (analytics plugins) were off; Daria had stopped them too in case of DB back-pressure, and Isaac said it is probably fine to leave them off.
Next: decide whether the analytics plugins stay off for good; GTC (John) to confirm the MT issue cleared.
Refs: https://mahifx.slack.com/archives/C0AKRP8C049/p1795106224602519 https://mahifx.slack.com/archives/C0AKAPLU78W/p1795106769889399 https://mahifx.slack.com/archives/C0AKAPLU78W/p1795426069406989

### dist-gateway-capacity — Distribution gateway load from cent/small-ticket flow
status: open · since: 2026-09-09 · last: 2026-11-23
State: B_CLIENTS is ~6% of XAU notional but 16-20% of tickets; cent flow on small-ticket servers drives load. Latency cancels (09-21/22) led to gateways 6-8 and dist9 (10-14); OZ-6/OZ-7 ready for cent flow (11-10), capacity added at the 22:00 UTC break; Isaac asked GTC to move one MT server at a time. Andrew is fixing the ZD 23796 scaling problem. 11-20 Marios said GTC was moving XAUUSD off OZ-2. 11-23 clientDistributionGateway2 rejected ~70 XAU orders (full inbound queue, 01:25-02:49 UTC); Daria raised the queue 1024 to 2048 live and staged for 22:00 UTC CHG-2611-VR3K (gateway 2 CEP threads 2 to 5) and CHG-2611-D8ZS (revert persistence buffer to 256, needs eng approval); all nine gateways restart so every GTCFX session drops once. Root cause with dev on ZD 23899.
Next: eng approval for CHG-2611-D8ZS and the 22:00 UTC restart on 23 Nov; dev root cause on ZD 23899; GTC to say which MT server moves to OZ-6/OZ-7 first; GTC to confirm the rebalance across gateways (Isaac to chase); Mahi to compare 1 hour of OZ1 vs OZ7 ticks (binlogs) and explain the differences; dev review of latency cancels requested 2026-09-28.
Refs: https://mahifx.slack.com/archives/C0AKAPLU78W/p1790591684124349 https://mahifx.slack.com/archives/C0AKRP8C049/p1790567720885579 https://mahifx.slack.com/archives/C0AKRP8C049/p1794316873730009 https://mahifx.slack.com/archives/C0AKAPLU78W/p1795405562905789

### signalprocess-crash — Skew flatline and signalProcess1 crashing
status: open · since: 2026-11-06 · last: 2026-11-16
State: Isaac saw skew flatlining since 18:00 on 2026-11-05 and found signalProcess1 had died with no PagerDuty alert; it looks to have been crashing repeatedly, and two PagerDuty incidents followed (16:27 UTC). Likely related to the weak skew on NFP (see nfp-gold-review). Root cause is the stream overflow tracked in Zendesk 23796; the 1M queue flag was applied to signalProcess1 only. On 2026-11-16 Shyam reported riskReportingExtended crashing 5 times between 01:02 and 01:45 UTC on the same overflow: it is still on the 23 Oct build without the fm-throttle fix that bounds the queue, so Compass PR 81 may need deploying here.
Next: decide on deploying Compass PR 81 (https://github.com/MahiFX/Compass/pull/81) to riskReportingExtended; add a PagerDuty alert for signalProcess1.
Refs: https://mahifx.slack.com/archives/C0AKAPLU78W/p1793978437571839 https://mahifx.slack.com/archives/C0AKAPLU78W/p1794797723158549

### crypto-24x7 — Crypto onboarding and 24/7 sessions
status: watching · since: 2026-09-15 · last: 2026-11-03
State: Downgraded to watching 2026-12-07 (no activity for 34d). Crypto is next after gold; GTC's core BTC/ETH LP is Binance (pricing only). The HRP Route28 connection is established (10-15). cryptoMarketData1 fails because Binance returns HTTP 451 for the Beeks IP range; preferred fix (Liam, Isaac) is subscribing from mc-apnortheast-1 and proxying to mahi-central-ln via Fabric, Beeks egress ticket as fallback. After the 10-20 call 24/7 XAU is the priority and crypto deprioritised. On 11-03 Stefanos reported ~$2 mid spikes on the 24/7 XAU symbol; Isaac found none in Mahi's binlogs, blamed a 09:45 safety-check cut-out and a ~$2 basis between GTC's GMG stream and Mahi's; Stefanos is reviewing.
Next: GTC (Stefanos) to find the source of the spikes and explain the basis; Mahi to subscribe to the PXM XAUUSD_24_7 feed and the OZ-4 tXAUUSD stream; Mahi to roll 24/7 tXAUUSD to the other streams; crypto (deprioritised): get mc-apnortheast-1 consuming Binance and proxied to mahi-central-ln (Beeks egress ticket is the fallback); GTC to confirm session changes on PXM and Centroid.
Refs: https://mahifx.slack.com/archives/C0AKRP8C049/p1791975353055319 https://mahifx.slack.com/archives/C0AKRP8C049/p1792053281436189 https://mahifx.slack.com/archives/C0AKRP8C049/p1792147010645739 https://mahifx.slack.com/archives/C0AKRP8C049/p1793702429610309

### hedging-a-book — A Book go-live, STP rules and hedging structure
status: watching · since: 2026-10-05 · last: 2026-10-27
State: Downgraded to watching 2026-11-27 (no activity for 31d). A Book live 2026-10-06 on one account, hedging via HRP markets only (Finalto/Swift still the two LPs in the hedger market, reason to be confirmed). 10-12: flow from one tag was internalised though GTC expected STP to HRP; Mahi closed 267oz and booked a 2100oz position adjustment, two more tags switched to STP. 10-14 hedge split ask (A 30% / B 70%): hybridHedgerSI1/arbHedgerSI1 exist. 10-27 Bruce's A Book group showed as B Book in Compass (only drop copies received, must route via GTC-A-Orders-*); Bruce then said disregard.
Next: GTC (Bruce) to route that A Book group down A Book order sessions; the separate hedged book for the large VIP client (tag 56020001, 100 lots to start, Swift/CBCX) is being configured via the PXM stream (see pxm-xau-counterparty); GTC to give the test-account counterparty (asked 2026-10-15); agree the hedge-percentage setup with GTC; Swift to fix XCUUSD unit (Swift removed from reference markets 10-06, request logged on the wiki 10-12).
Refs: https://mahifx.slack.com/archives/C0AKRP8C049/p1791202994256859 https://mahifx.slack.com/archives/C0AKRP8C049/p1793124148219949

### pxm-xau-counterparty — XAUUSD via PXM xcore sessions, counterparty tag
status: watching · since: 2026-10-16 · last: 2026-10-20
State: GTC tested XAUUSD from its PXM xcore A and B order sessions on 2026-10-16; test trades arrived tagged ABOOK because the PXM bridge sends the Parties block with PartyRole 452=1 (Executing Firm) where Mahi reads PartyRole 3 (Client ID), so orders fill but cannot be attributed. On 2026-10-19 Antreas asked to route XAUUSD from GTC-A-Orders-PXM to Swift only; Isaac explained A Book routing is per distribution channel, not per connection, and suggested a separate PXM trading account tag with an execution rule to a Swift-only pool. Manglai confirmed it is the separate large-client setup (hedged on its own book, starting at 100 lots / 50m); the VIP client tag is 56020001 (sent as 16_71_56020001) and Isaac added it to config. Isaac put a workaround in for the ABOOK tag; the proper counterparty fix needs the EOD restart. A further test from 16_71_50001 on 2026-10-20 looked correct on Mahi's side.
Next (no activity since 2026-10-20, downgraded to watching): GTC to change the PXM bridge to send the counterparty with 452=3; Mahi to confirm the EOD fix and drop the workaround; GTC to retest with the VIP tag.
Refs: https://mahifx.slack.com/archives/C0AKRP8C049/p1792140498426039 https://mahifx.slack.com/archives/C0AKRP8C049/p1792479999175029

### oz-hub-connectivity — OneZero hub sessions, disconnects and tags
status: watching · since: 2026-08-17 · last: 2026-10-17
State: GTC keeps adding OZ hubs because OZ fears it cannot handle their trade rate (7th hub requested 2026-10-09, in progress). Recurring session problems (hub drop-outs, session-time logouts fixed by aligning OZ sessions to Sun 17:00-Fri 17:30 NYT, missing counterparty tags on OZ-4, PTR disconnects) were largely fixed by 10-17; OZ-6 and OZ-7 needed whitelisting and cross-connects and all sessions were reported connected after the 24/7 session-time fix. Downgraded to watching 2026-11-17 (no activity for 31d; OZ-6/OZ-7 now carry cent flow per dist-gateway-capacity).
Next: GTC to confirm OZ-6 working; GTC weekly call is the forum.
Refs: https://mahifx.slack.com/archives/C0AKRP8C049/p1786969418265589 https://mahifx.slack.com/archives/C0AKRP8C049/p1792228566542629

### flow-rollout — Symbol and server migration to Mahi
status: closed · since: 2026-08-17 · last: 2026-11-09 · closed: 2026-12-14
State: Closed: no activity since 2026-11-09; migration complete (FX 08-17..10-05, XAGUSD 09-03, XAUUSD 09-10, MT5 Live2 XAUUSD switched 11-09). Remaining items live in xau247-ha-hosting and crypto-24x7.
Refs: https://mahifx.slack.com/archives/C0AKRP8C049/p1786977281687209 https://mahifx.slack.com/archives/C0AKRP8C049/p1793286194434769 https://mahifx.slack.com/archives/C0AKRP8C049/p1794212384937039

### compass-client-support — GTC's use of Compass, Echo and Pulse
status: closed · since: 2026-08-17 · last: 2026-10-13 · closed: 2026-12-14
State: No activity since 2026-10-13; assumed resolved. Weekly Tuesday call since 2026-08-17; Pulse creds passed to Manglai 10-13.
Refs: https://mahifx.slack.com/archives/C0AKRP8C049/p1787663421577319 https://mahifx.slack.com/archives/C0AKRP8C049/p1791901914330729

## Arc
- 2026-07-14 - A Book first; B Book held pending OZ per-million fee
- 2026-07-28 - OZ waives per-million fees on GTCFX flow (quiet; precedent for joint OZ clients)
- 2026-08-12 - AUDUSD B Book live
- 2026-08-17 - EURGBP moved; weekly Tuesday call agreed
- 2026-08-28 - NZDUSD, USDJPY, USDCHF moved; EURUSD followed 08-31
- 2026-09-03 - XAGUSD routed to Mahi
- 2026-09-10 - XAUUSD routed to Mahi (more servers 09-16, 10-05, 10-08)
- 2026-09-24 - Expo meeting with Manglai fixes the roadmap
- 2026-10-06 - A Book live on one account, HRP-only hedging
