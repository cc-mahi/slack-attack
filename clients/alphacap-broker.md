---
slug: alphacap-broker
aliases: []
refs:
  vibepulse: ../VibePulse/.claude/clients/alphacap-broker.yaml
  billing: null
  hosts: ../MahiProduct/data/client-hosts.json
  wiki: ../MahiProduct/wiki/clients/alpha-capital-group.md
channels:
  internal-alpha-cap-broker: C09FFSWHZ8W
  mahi-alpha-cap-broker: C09F15FRTAB
contacts:
  - {name: "Chris Demetriou", role: "ACG Markets CRO; joined shared channel 2026-12-18", confidence: low}
  - {name: "Gerard McConnell", role: "ACG Markets — sign-off / Prop side ops contact; queried abnormal rollover prints", confidence: low}
last_catchup: 2026-12-25T08:12:05Z
status: active
---

## Now
William Denny cut Alpha's skew to near zero for Christmas on 2026-12-24 (temporary, revert in the new year) and answered Rapp's hedge-check on account 300000069 (hedged at Argamon, house up $30). Alpha is live (first trades 2026-11-09). David Rapp's in-person risk session happened 2026-11-12; Will Carter posted the written summary 2026-11-16 and awaits David's reply (prop-to-broker account list, logins, training call). George (Alpha) got a Compass login and a walkthrough call on 2026-11-30, pending IP whitelist. CFD pricing was rebased on Argamon 2026-12-17/18 (watching thin flow) and ACG's CRO Chris Demetriou is now engaged. Rapp is pressing for resilience decisions (2026-12-10); the backup proposal is approved internally and going to him. Other follow-up: a backup hedging LP scope. Hedger activation, re-enabling expectedBookStatusOnTimezones and Softs/XNG/XAGEUR spikes remain open. Aug/Sep invoices still a soft overhang.

## Streams

### xmas-skew-cut — Temporary Christmas skew reduction
status: open · since: 2026-12-24 · last: 2026-12-24
State: On 2026-12-24 William Denny cut skew on Alpha's broker pricing for the Christmas period: attractive and defensive skew set to 0.1x spread, ceilings lowered (gold 15/25 to 2.5 pips, silver to 0.85, indices and commodities 20 to 5, FX 1 to 0.1), floors zeroed and session overrides removed, widening unchanged (4 rules in pricing.adjustmentSignalParameters). pricer1 restarted; pricer2 could not be restarted yet because SUGARUSD would lose its price: benchmarkNormalised is on for AlphaCFDs with Argamon as benchmark and Argamon has not quoted sugar since 18:00 on 2026-12-23. Revert by importing the original-values file and restarting the same processes.
Next: William Denny to restart pricer2 once Argamon quotes sugar again; revert skew to original settings in the new year.
Refs: https://mahifx.slack.com/archives/C09FFSWHZ8W/p1798120902130019 https://mahifx.slack.com/archives/C09FFSWHZ8W/p1798123501936429

### cfd-benchmark-base — CFD pricing and yields on Argamon base
status: open · since: 2026-12-17 · last: 2026-12-18
State: On 2026-12-17 Cameron Hughes switched AlphaCFDs so every process (pricers, riskPath, pool) prices and marks off Argamon's level, the CFD hedge venue. Pricers had been normalised to a Velocity/Argamon midpoint while riskPath and the pool were raw, the LPs are about 30 pts apart on indices, yields read about ±$650/M off, and one account was tagged an arbitrageur after slipping about 19 pts to the pool price. Processes were bounced (liquidityPoolSOR1 at EOD). riskPath then failed to restart on a new bug, so skew yield profiles were temporarily removed from its output; a ticket exists. On 2026-12-18 he reported the change worked: NDXUSD client mid within 0.4 pts of Argamon 95% of the time, pool mid within 0.3 pts of internal mid (16.8 pts off on the 16th), CFD client fills centred at +$39 to +$55/M, hedge legs about -$21 to -$28/M. Sample is only 3 CFD client fills since the break.
Next: Cameron Hughes to keep watching as more CFD flow arrives; restore skew yield profile output once the riskPath bug is fixed.
Refs: https://mahifx.slack.com/archives/C09FFSWHZ8W/p1797515414563549 https://mahifx.slack.com/archives/C09FFSWHZ8W/p1797605730861289

### acg-cro-intro — ACG CRO call and new contact
status: open · since: 2026-12-17 · last: 2026-12-18
State: Cameron Hughes held a call with ACG's CRO Chris Demetriou on 2026-12-17: covered the origin of the initial base spreads and commission, Demetriou raised a potential broker client and the spreads they want, Mahi offered to simulate its system on their flow and he will send data, and client slippage was discussed (Cameron Hughes to review riskPath and continuity for CFDs as slippage looked too high, feeding cfd-benchmark-base). Bonnie Cassidy added Demetriou to the shared client channel on 2026-12-18.
Next: Demetriou to send prospective client data; Cameron Hughes to review riskPath and CFD continuity.
Refs: https://mahifx.slack.com/archives/C09FFSWHZ8W/p1797505055126359 https://mahifx.slack.com/archives/C09F15FRTAB/p1797594405376469

### redundancy-swaps — Redundancy, backup Compass and MT5 resilience
status: open · since: 2026-10-27 · last: 2026-12-15
State: The 2026-12-15 14:00 UK call with Rapp did not happen: Rapp is unwell and asked to move to Friday 2026-12-18 (Will Carter forwarded it in the internal channel). On 2026-12-10 Will Carter forwarded Rapp pressing for decisions ASAP: one Compass (broker side) in LD4, backup MT5 in the same place, no backup Compass in another geo, and last Beeks outage relied on T4B stepping in; Alpha is spinning up servers to move off T4B but needs to know when and where. Andrew Morgan then posted the resilience/backup proposal page; Cameron Hughes and Liam Cordelle approved it and it goes to Rapp (Cameron Hughes to DM it). After the Beeks issue Rapp wants redundancy; on 2026-11-27 he forwarded that George wants proper backup in place ASAP and asked Mahi to chat with the team and keep them posted (Cameron Hughes told him Mahi is working out the best solutions). Current setup per Cameron Hughes: MT5 main and backup both sit in Beeks LD4 Slough on one network device, so a Beeks LDN outage takes out MT5 whatever hosts a backup Compass; Compass is one admin and one trading box at Beeks LDN with no second site; Rapp wants main in LD4 with the MT backup elsewhere (Frankfurt) and a backup Compass alongside. Mahi's bridge to the backup MT5 has not been confirmed reconnected since the migration (FastMT "will do later" on 2026-10-30). Andrew Morgan wants the bridge verified on the backup, said Alpha needs MQ backup outside Beeks, and posted a very provisional resilience/backup proposal page (not to be shared yet). The 2026-11-19 hosting decision has three tiers (large dedicated bare metal in two regions, medium bare metal plus virtual standby, small virtual in two regions); Alpha's MT5 backup must sit in the same second region as Mahi's backup box. Still open from earlier: swaps source for crosses Argamon will not price, cross-connect (Beeks says not needed), cost.
Next: Will Carter speaks to Rapp Friday 2026-12-18 (moved from 2026-12-15; no readout seen yet); Cameron Hughes to send the approved proposal to Rapp and get a tier and region decision; confirm bridge to backup MT5 reconnected via FastMT; pick tier and second region; scope a backup hedging LP alongside Argamon (ACG has a Velocity account); answer Rapp on swaps and cross-connect.
Refs: https://mahifx.slack.com/archives/C09FFSWHZ8W/p1793094782250149 https://mahifx.slack.com/archives/C09FFSWHZ8W/p1795776374810539 https://mahifx.slack.com/archives/C09FFSWHZ8W/p1796901547890349 https://mahifx.slack.com/archives/C09FFSWHZ8W/p1797343839958489

### compass-changes — Compass 26.4 release and Aeron unicast change
status: open · since: 2026-12-04 · last: 2026-12-04
State: Two change records on Alpha's install went through the 2026-12-04 weekend reboot. Compass 26.4 (CHG-2612-FH05, Leonardo Borsi) was approved by Liam Cordelle and implemented 2026-12-05, with 8 of 8 checks pending. The Aeron market data to admin over unicast config change (CHG-2612-BDDW, Liam, self-approved) was implemented 2026-12-05 with 2 of 3 checks pending. Cameron Hughes is the informed party on both.
Next: Leonardo Borsi to verify 26.4 by 2026-12-10; Liam Cordelle to verify the Aeron change by 2026-12-08.
Refs: https://mahifx.slack.com/archives/C09FFSWHZ8W/p1796400479797819 https://mahifx.slack.com/archives/C09FFSWHZ8W/p1796405068830909

### nfp-value-add — NFP print value-add read
status: open · since: 2026-12-04 · last: 2026-12-04
State: Will Carter's /value-add-moments run on the 2026-12-04 NFP release (13:30-13:33 UTC, house perspective) showed LR $24,680 ($31/M) against $3/M in the baseline hour; the skew billing counter did not print around the event, so read it as LR only. Not client-ready: 22% of release fills are flagged off-market, so the price path needs checking before it goes to /client-highlights.
Next: Cameron Hughes (lead) to check the off-market fills, then hand to /client-highlights.
Refs: https://mahifx.slack.com/archives/C09FFSWHZ8W/p1796395239438229

### value-add-microsite — November value-add microsite
status: open · since: 2026-12-02 · last: 2026-12-02
State: On 2026-12-02 Cameron Hughes posted a November value-add microsite for Alpha Capital (prop side), built from Will Carter's invoice value-add report and laid out like the 5ers page: funded accounts $9.20/M, all stages $9.59/M. The funded-only pricing figure has no Compass proof view, so it carries no link. No client reaction seen yet.
Next: Share with Alpha contacts once reviewed (not yet confirmed sent).
Refs: https://mahifx.slack.com/archives/C09FFSWHZ8W/p1796209404760799

### inperson-risk-session — In-person risk management session
status: open · since: 2026-11-09 · last: 2026-11-30
State: The 2026-11-12 session with ACG went very well (Will Carter's 2026-11-13 readout). On 2026-11-16 Will posted the written summary in the client channel: ACG is close to fully hedged to Argamon by design, LR/skew/PSM/news widening already run on every price, and over 4-6 weeks Mahi reads each account then proposes what to keep via SI, replayed on ACG's own trades first. He also offered prop Compass logins/resets and a walkthrough (George has not logged in for a while), quoted October prop-book skew and LR value-add, and asked for a list of prop accounts likely to move to the broker so their trades can be simulated through the broker setup. David Rapp said he will revert ASAP and joked he would like a figure to stay at 153.4$/m; Will said the yield profiles now look fixed and flagged "George the sniper?". Will offered another product training call. Not covered in session: tiered margin and prop-book payrolls value-add numbers. On 2026-11-30 Bonnie Cassidy asked for Compass details to be sent to George; Cameron Hughes created his login, requested his IP be whitelisted (needed before he can log in), and later held a call covering Compass basics, internal and external yield profiles, how they tie to classification and live individual trades. George will play around and ask for another call.
Next: David to revert with prop-to-broker account list and a time for more training; Mahi to complete George's IP whitelist and send credentials; George to request a follow-up call; backtest SI and classification on prop accounts; follow up on tiered margin and payrolls value-add; Cameron Hughes still owes Gerard's open items (3 Nov quoting gap, 15 Oct stop-loss follow-ups) on return.
Refs: https://mahifx.slack.com/archives/C09FFSWHZ8W/p1794236304666409 https://mahifx.slack.com/archives/C09F15FRTAB/p1794826877947969 https://mahifx.slack.com/archives/C09F15FRTAB/p1794829419514859 https://mahifx.slack.com/archives/C09FFSWHZ8W/p1796051771281719

### ddos-concern — Rapp DDoS worry (context unclear)
status: open · since: 2026-11-25 · last: 2026-11-25
State: On 2026-11-25 Cameron Hughes (back from leave) forwarded into the internal channel a message from David Rapp saying he does not want to be discussing it "after the DDOS attack happens and we have a million complaints", and said he is discussing it with Maten. The topic Rapp is pressing is not visible in the window (screenshot only); likely a resilience or exposure concern, possibly tied to redundancy-swaps (the 2026-11-27 backup push suggests it is). Older context not searched.
Next: Cameron Hughes and Maten to settle a response for Rapp; read the thread context before assuming the subject.
Refs: https://mahifx.slack.com/archives/C09FFSWHZ8W/p1795624880214399 https://mahifx.slack.com/archives/C09FFSWHZ8W/p1795624918081259

### acct-300000069-hedge — Rapp check on one account's hedging
status: watching · since: 2026-12-24 · last: 2026-12-24
State: Rapp asked (not urgent) whether flow from account 300000069 is being hedged at Argamon as the account steadily profits. William Denny replied it is handled well: client up about $650 since 11 Dec, fully hedged at Argamon, house net +$30; he gave a 14 Dec XAUUSD example. No further reply from Rapp seen.
Refs: https://mahifx.slack.com/archives/C09F15FRTAB/p1798102399462589 https://mahifx.slack.com/archives/C09F15FRTAB/p1798122768374499

### dashboard-access — Client dashboard access restored
status: watching · since: 2026-11-11 · last: 2026-11-11
State: Client dashboard access was restored 2026-11-11 via a firewall rule (CHG-2611-X6GK, green change) after the host's deny-all required a rule for the outside address; David confirmed it works and will be logged in during the in-person meeting. A paired Beeks SSH request (CHG-2611-MDV9) was aborted after Beeks withdrew it (the address was likely their engineer's remote IP).
Refs: https://mahifx.slack.com/archives/C09FFSWHZ8W/p1794388590395709 https://mahifx.slack.com/archives/C09FFSWHZ8W/p1794427016536779

### argamon-shared-chan — Shared Slack channel with Argamon
status: watching · since: 2026-10-08 · last: 2026-11-03
State: Rapp wants a Slack group including Argamon so the LP and Mahi can resolve issues directly when he is offline. Mahi had hoped to avoid one (Will Carter asked for risks on 2026-10-08; Cameron Hughes listed them and proposed a Mahi-admined, ops-only channel). On 2026-11-03 Rapp asked Bonnie Cassidy to move it along and she agreed; Cameron Hughes accepted it as Rapp really wants it. Argamon's Tom McLean supplied seven Argamon addresses to add.
Next: Bonnie Cassidy to create the channel; Cameron Hughes to confirm membership.
Refs: https://mahifx.slack.com/archives/C09FFSWHZ8W/p1791455602185639 https://mahifx.slack.com/archives/C09F15FRTAB/p1793693990087839 https://mahifx.slack.com/archives/C09FFSWHZ8W/p1793700342470859

### prop-deposit-accounts — Risk managing deposit-funded prop accounts
status: watching · since: 2026-11-03 · last: 2026-11-03
State: Rapp asked how Mahi will risk manage prop-based accounts that are given the deposit and can only withdraw PnL. Cameron Hughes replied the best approach is to B-book and optimise the rest, as props usually do, and Rapp is setting up an MT5 group so they can be identified in Compass. Related to the earlier LPOA retail-account grouping.
Next: Rapp to create the group; Cameron Hughes to tailor execution for it.
Refs: https://mahifx.slack.com/archives/C09FFSWHZ8W/p1793708733600729 https://mahifx.slack.com/archives/C09FFSWHZ8W/p1793708760060049

### acg-mt5-sessions — Saturday gateway session hours
status: watching · since: 2026-10-31 · last: 2026-10-31
State: The AlphacapBroker* MT5 bridge sessions on clientDistributionGateway* run Sat 17:00 to Sat 08:00 UTC, so they are closed 08:00-17:00 every Saturday. FastMT reported the gateway offline when it closed at 08:00 on 2026-10-31. Justin Young asked Maten Rehimi what hours they should run and told FastMT Mahi is checking whether Saturday sessions should run longer. No reply seen yet; downgraded to watching 2026-12-01 (no activity in 31d).
Next: Maten Rehimi to confirm intended session hours; reply to FastMT.
Refs: https://mahifx.slack.com/archives/C09FFSWHZ8W/p1793438994201189

### pricing-spikes — Open and rollover price spikiness
status: watching · since: 2026-09-21 · last: 2026-10-30
State: By 2026-10-30 Cameron Hughes reported most open-spike issues resolved via MWMS, BMSL and WSS changes; Alpha still flags Softs, XNG and XAGEUR, being looked into. Rapp reported on the 2026-10-27 call that many spiky candles had gone but some remained. Cameron Hughes cut cross widening factors on CLIENT_PRICE_LDN (AUDCAD 10.6 bps vs 276.7 the night before), added ARGAMON back as MWMS benchmark for Metals and AlphaCFDs, switched off XAGUSD benchmark minimum spread, re-firmed metals at 18:00:05 NY, and added WSS caps for 26 uncapped instruments (reset to about 3x LP average spread). Pricers and Beta restarted cleanly; CHFSGD added to AlphaFx. On 2026-10-29 pricers were bounced again to pick up an XAGUSD benchmark minimum spread change and fix indicative pricing. Earlier work (sanity checks, yardsticks, rollover backtests) stands.
Next: (watching: no signal since 2026-10-30, reviewed 2026-11-30) Cameron Hughes to fix Softs, XNG and XAGEUR spikiness and confirm with Rapp.
Refs: https://mahifx.slack.com/archives/C09FFSWHZ8W/p1790006846789019 https://mahifx.slack.com/archives/C09FFSWHZ8W/p1793285270001749 https://mahifx.slack.com/archives/C09FFSWHZ8W/p1793366099309859

### go-live-testing — Live test trading and go-live readiness
status: closed · since: 2026-04-29 · last: 2026-11-09 · closed: 2026-12-11
State: Closed: Alpha went live 2026-11-09 (hedger activation tracked in alert-suppression). Cameron Hughes reported the first couple of real trades on 2026-11-09. Before that, Alpha's first live client was meant to activate 2026-10-29; on 2026-11-02 Rapp asked for the hedgers to be activated, then said the flow now seen is real but internal people doing live testing, not yet the first client (Cameron Hughes had asked which). Earlier Rapp said next week after teething issues including charts. Cameron Hughes was setting up analytics alerting on 2026-10-29 ahead of go-live. Argamon told Rapp on 2026-10-06 "I've enabled all instruments and volumes we can consider this live". Cameron Hughes ran manual, hybrid and GUI test trades (FX, metals, indices, CFDs, softs, XCUUSD, metal crosses) with hedger config tweaks (riskQuantisation, quantityDefinition, covariance matrix); all finished 2026-10-13, "systems working as expected". Hedgers are held off (startInOffState) so test trades do not reach Argamon; Argamon moved from Centroid to PXM, order and market-data connections were swapped on 2026-09-29 and PXM creds for position visibility obtained 2026-10-09. Earlier tests were slowed by the client's $1k deposit hitting NOP.
Refs: https://mahifx.slack.com/archives/C09FFSWHZ8W/p1777462009649679 https://mahifx.slack.com/archives/C09FFSWHZ8W/p1793628933742509 https://mahifx.slack.com/archives/C09FFSWHZ8W/p1794236304666409

### alert-suppression — Monitoring noise before hedgers go on
status: closed · since: 2026-08-17 · last: 2026-09-10 · closed: 2026-12-21
State: Closed: no activity since 2026-09-10; assumed resolved (hedge legs are now live per 2026-12-18 CFD check). expectedBookStatusOnTimezones was set empty on 2026-08-17 to stop false alerts while hedgers are off and must be switched back on at go-live. On 2026-09-10 a PagerDuty alert for the SYNAPSE_MT5_B and backup sessions was a stopped Windows service on the backup MT5 trade server; Maten restarted it.
Refs: https://mahifx.slack.com/archives/C09FFSWHZ8W/p1786998729725629 https://mahifx.slack.com/archives/C09FFSWHZ8W/p1789031144504449

### invoices-fees — Overdue invoices and additional fees
status: closed · since: 2026-10-14 · last: 2026-10-14 · closed: 2026-12-21
State: Closed: no activity since 2026-10-14; assumed resolved, no payment confirmation seen. Bonnie Cassidy chased again on 2026-10-14: prop and broker August invoices 24 days overdue, September due next week. Andrew asked whether go-live unlocks additional fees and asked Cameron Hughes to raise arrears with multiple ACG contacts. Cameron Hughes told Rapp he wanted the final outstanding bill paid before go-live; Andrew judged that too harsh ("I don't want to disrupt their ability to make more money") and Cameron Hughes retracted it and sent a softer nudge. Rapp replied he would sort it. Broker-side work was unfunded until fees start.
Refs: https://mahifx.slack.com/archives/C09FFSWHZ8W/p1791965549448229 https://mahifx.slack.com/archives/C09FFSWHZ8W/p1791966476920889 https://mahifx.slack.com/archives/C09FFSWHZ8W/p1791972502451699

## Arc
- 2026-04-16 — MT5 group/symbol plan signed off by Rapp and Gerard McConnell; test trades succeeded 2026-04-17.
- 2026-04-24 — Spread/commission/markup file V5.4 signed off by Rapp.
- 2026-04-27 — Account manager handoff from Maten back to Cameron Hughes for setup work.
- 2026-10-06 — Argamon enabled all instruments and volumes; live test trading began.
- 2026-11-09 — First real client trades arrived; Alpha officially live.
- 2026-10-13 — Test trading finished across all asset classes; awaiting client go-live.
- 2026-10-30 — First live client missed 2026-10-29 target; Rapp now says next week.
