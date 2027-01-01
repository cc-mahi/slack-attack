---
slug: infinox
aliases: []
refs:
  vibepulse: ../VibePulse/.claude/clients/infinox.yaml
  billing: ../MahiProduct/data/billing/clients.json     # entry: infinox
  hosts: ../MahiProduct/data/client-hosts.json          # entry: infinox
  wiki: ../MahiProduct/wiki/clients/infinox.md
channels:
  internal-infinox: C01QGUXPKEY
  mahi-infinox: C022S6NL82D
contacts:
  - {name: "Clio Constantinou", role: "Infinox sales / risk liaison (FSC EU/CY)", confidence: low}
  - {name: "Georgia Tzyrkalli", role: "Infinox trading ops — arb classification, LR/classification queries; Echo access confirmed 2025-05"}
  - {name: "CH", role: "Infinox sales escalation contact — drives commercial asks (discounts, new LR profiles, crypto intro deal)"}
  - {name: "Kerim Horoz", role: "Infinox London dealing desk — toxic flow triage, LR config, order throttle queries; day-to-day ops contact"}
  - {name: "Sadiq", role: "Infinox trading ops — latency, tick-data and spread queries, MT4/MT5 config", confidence: low}
  - {name: "Andreas Lykotrafitis", role: "Infinox trading desk (night shift) — Echo training attendee", confidence: low}
  - {name: "Andreas Kazelas", role: "Infinox trading ops — Heavy/No LR and Toxic XAUUSD requests", confidence: low}
  - {name: "Aditya", role: "Infinox product/strategy head — Mahi bridge-deal advocate; reported leaving for RCX 2026-10", confidence: low}
last_catchup: 2027-01-01T08:12:33Z
status: active
---

## Now
Infinox complained about execution 12-23: Kate turned off real-time arb, aligned CFD arb removal to FX and moved 11 accounts to No LL; Infinox is reviewing her new-year last-look cut proposal, and a skew watch flagged higher price variation since. William cut LDN skew for Christmas (12-24); the pricer2 restart is held by a ~$6.60 Gold3x step.
New 12-29: SPX500 pre-close bid-dip complaint, traced to LP thinning and the 500-size TOB tier; Infinox reviewing a last-minute TOB cut. FinPrime replaces Vantage: PrimeXM rejected Mahi_Finprime_Stream (not found) 12-29, awaiting Sadiq; Vantage kept until switch. CH's A-book question (12-22, separate A Book connection with skew and LR) awaits LPs/instruments; GER40 widened then reverted 12-15; Vantage and B2Broker XCore streams carry identical prices, Infinox to confirm.
Internally Isaac and Andrew want to pivot the stalled crypto-intro deal into a pitch on Infinox's crypto losses; Will's 12-04 NFP value-add awaits the price-path check; November value-add email needs Kate's sign-off; early-Jan QBR to be earmarked.
Gold LR redesign (+$406k/month modelled) went unanswered and is closed. 12-28: Isaac gave Trading Ops the arbitrageur-classification revenue breakdown (~$50.3k on $1.14bn, 241 accounts) and actioned further No LL / Heavy LR moves; Sadiq pinged 12-29 07:28 UTC for someone to check an earlier request (unspecified).

## Streams

### spx500-close-dip — SPX500 bid dip before the 22:00 UTC close
status: open · since: 2026-12-29 · last: 2026-12-29
State: On 12-29 Trading Ops relayed a client complaint that since early November the SPX500 (US500/SP500) bid prints 5-10 points under market in the last ~2 minutes before the 22:00 UTC close and recovers at reopen, letting clients short with take-profits inside the dip; Infinox also sees an asymmetric spread there. Daria analysed 12-28: the mid drop followed the LPs (Finalto, Vantage and MAHI_CFD_LP all fell together); liquidity thinned ~15s before close (Finalto stopped quoting, Vantage cut top-of-book size and widened deeper levels) and Mahi's TOB tier, configured at 500 in all timezones, compares against Vantage's 500-size spread, so it widened too. She offered a per-timezone TOB quantity of 100, then 50, for the last minute (cannot track Vantage's size dynamically). Infinox asked to match Vantage's TOB at all times, then to cut it to 50 for the last 15 seconds, and finally said they would review first; Daria is holding changes.
Next: Infinox to decide on the last-minute TOB quantity (50 or 100); Daria to apply if asked.
Refs: https://mahifx.slack.com/archives/C022S6NL82D/p1798575844260419 https://mahifx.slack.com/archives/C022S6NL82D/p1798581458935809

### finprime-lp-swap — FinPrime replacing Vantage in the price pool
status: open · since: 2026-12-04 · last: 2026-12-29
State: On 12-29 (09:02 UTC) Kate told Sadiq Mahi subscribed to the FinPrime stream when the market opened Sunday 12-27 22:00 but PrimeXM rejected it with "stream not found: Mahi_Finprime_Stream" on XC246/Q008, and asked him to check the stream name and that it is enabled on the market data session; no reply seen. On 12-24 Sadiq said Infinox is in the final stage of onboarding FinPrime (spreads not yet matching Vantage; they asked FinPrime to adjust), wants to add Mahi_FinPrime_Stream with the FinPrime pool under it on the XC246/Q008 connection, and has a Vantage cut-off date. Kate first asked to wait until the week of 4 Jan because of the change freeze to 1 Jan, then agreed to add the market so weekend restarts pick it up, with testing from Tuesday 12-29, monitoring-only at first and Vantage kept running until Mahi confirms; Sadiq sent the FinPrime symbol spec (mostly FX, metals, spot indices) and plans to add the stream over the weekend, asking that it not affect existing pricing. Earlier, on 12-10 Daria noted in #internal-infinox that Vantage had almost 18 minutes of NDXUSD downtime, causing client cancels on orders forcibly internalised while the model kept pricing, which reinforces the Vantage replacement. On 12-04 Sadiq said Infinox is onboarding FinPrime on its PrimeXM bridge to replace Vantage, which will eventually leave Mahi's price aggregation pool; they will first monitor FinPrime spreads, quality and execution internally. Kate asked for FinPrime market data in Compass so Mahi can help analyse its pricing, and pointed to the existing market-data FIX connection (Target XC246, Sender Q008) to which an extra LP stream can be added, needing only the subscription mapping (as with Mahi_Vantage_Stream) and instrument list. Sadiq will send these once onboarded.
Next: Sadiq to fix or confirm the Mahi_Finprime_Stream mapping; Kate then tests FinPrime against Vantage and switches over; Vantage stays on until Mahi confirms.
Refs: https://mahifx.slack.com/archives/C022S6NL82D/p1796381582245619 https://mahifx.slack.com/archives/C01QGUXPKEY/p1796869210499019 https://mahifx.slack.com/archives/C022S6NL82D/p1798117061511769 https://mahifx.slack.com/archives/C022S6NL82D/p1798534968515549

### lr-profile-ops — Routine LR / execution-profile moves
status: open · since: 2026-05-12 · last: 2026-12-29
State: Near-daily requests from Infinox Trading Ops (Andreas Kazelas, Georgia) to move counterparties between Heavy, Extra Heavy, Medium, Short LL, No LL, No LR and Toxic XAUUSD profiles, normally actioned within an hour by Isaac, Kate, Rory, William, Shyam, Nathan or Daria. Latest: 12-29 Kate added MT5_87018814_Centroid_3632963 to Heavy LR within 3 minutes (09:24 UTC); 12-28 Isaac actioned MT5_87018814_Centroid_3634007 to Heavy LR (11:48 UTC) and the spreadsheet of accounts to No LL (13:32 UTC, see arb-class-ll-delays); also 12-28 Trading Ops asked for an invite to #mahi-infinox for Michalis Athanasiou and Liam sent it (21:11 UTC); 12-23 MT5_87018814_Centroid_2145767078 to Heavy LR (Shyam: will do) and MT5_plain_b_88021435 to Short LL at 08:08 UTC (William: sure; completion not seen); 12-16 MT5_plain_b_87963914 to Heavy LR done in 10 minutes. Open completions not seen: 11-27 MT5_c_b_88007889 and MT5_c_b_88009790 to No LL, 11-25 MT5_87018814_Centroid_3605629 to Heavy LR, 11-19 MT5_87018814_Centroid_2145765152 to Heavy LR. Known facts: MT5_87022535_TTCM_n/a is on Heavy LR and earned ~$250k (~$77/M) to its last trade on 06-12, CH accepted that no extra LR was applied in June. Account 87954294 bursts 150+ mostly 0.01-lot NDXUSD orders and hits the 150 orders/second per-account limit (REJECT_SYSTEM_ERROR RATE_LIMIT_EXCEEDED); Trading Ops chose to keep the limit. No LR means LR capped at $0.01/M. Rule order (10-15): rules apply top-down, Kate recommends exclusions first, then harshest to least harsh. 10-21 the 16 MT5_87952662_* accounts moved from Heavy to Extra Heavy LR (Isaac modelled Harsher 26 $/M, Heavy 59, Extra Heavy 141 on 30-day flow). Extra Heavy LR (05-21, CH request) and Gold3X profiles exist. NZ support is on emergency cover only over bank holidays.
Next: Georgia to review rule order and come back to Kate.
Refs: https://mahifx.slack.com/archives/C022S6NL82D/p1779345609246989 https://mahifx.slack.com/archives/C022S6NL82D/p1795121888831389 https://mahifx.slack.com/archives/C022S6NL82D/p1798013299269629 https://mahifx.slack.com/archives/C022S6NL82D/p1798536064303729

### arb-class-ll-delays — Execution complaints, arb classification and last-look delays
status: open · since: 2026-12-23 · last: 2026-12-28
State: On 12-23 Andreas Kazelas said Infinox clients are complaining about execution and asked for all accounts under automated classification and the exact criteria per profile. Kate reported 241 arbitrageur-tagged counterparties traded in 30 days (67 FX, 174 CFD), made CFD arbitrageur removal criteria match FX (loosened in May) and turned off real-time arb protection internally, then sent the arbitrageur account CSV. For 11 example accounts none were arbitrageurs in Nov/Dec; the delay came from the Broker classification (250-300ms last look vs ~50ms) and from Small size - fast (50-75ms). At Clio's request Kate moved those 11 to the No LL rule at 16:06 UTC. Kate proposed cutting standard delays (Normal up to $50k 25-50ms, above $50k 50-75ms, Broker 150-200ms; large gold 200ms, Signal Follow, Fast Hedge, Arbitrageur unchanged), to be rolled out in the new year; Infinox is to review. At 19:53 UTC the change-verification routine flagged published price variation higher since arb detection went off (whole book $4.82/M to $9.92/M at 1h), uncontrolled, and asked Kate whether that is expected and what result would make her revert. On 12-28 Andreas asked for all counterparties containing the accounts in his spreadsheet to go to No LL (Isaac actioned it at 13:32 UTC), and at 15:54 UTC Trading Ops asked for a per-account breakdown of the additional revenue from automatic Arbitrageur classification; Isaac delivered it at 16:35 UTC: about $50.3k extra revenue on $1.14bn volume across the 241 accounts, 1 Jan to 28 Dec 2026, measured as each fill vs the price published at that moment minus the average difference on accounts outside the profile. Trading Ops thanked him; still no Infinox answer on the delay proposal.
Next: Infinox to answer the delay proposal; Kate to answer the skew-watch question and monitor execution; Mahi to supply per-profile criteria and the FX vs CFD difference if still wanted.
Refs: https://mahifx.slack.com/archives/C022S6NL82D/p1798027353935689 https://mahifx.slack.com/archives/C022S6NL82D/p1798042540369339 https://mahifx.slack.com/archives/C01QGUXPKEY/p1798055594963049 https://mahifx.slack.com/archives/C022S6NL82D/p1798478483738719

### xmas-skew-cut — Temporary skew reduction for Christmas
status: open · since: 2026-12-24 · last: 2026-12-24
State: On 12-24 William cut Infinox LDN skew for the holiday period, to be reverted in the new year: attractive/defensive skew sized on base spread is 0.1x (was 0.2x-1x), gold ceiling 40 to 2 pips, NDX ceiling 50 to 16 pips (~32.5 to ~6.5 pips), silver ceilings 0.4 pips, FX ceilings 0.1 pips (0.25 on EURNOK, EURSEK, USDCNH, USDHKD), floors 0, vol widening on gold unchanged; 10 rules in pricing.adjustmentSignalParameters on CLIENT_PRICE_LDN, with the original values attached for revert. Applied needs pricer1 and pricer2 restarts; pricer2 restart is held by the Gold3x step (see xau-x3-gearing).
Next: William to finish the restarts and revert skew in the new year.
Refs: https://mahifx.slack.com/archives/C01QGUXPKEY/p1798115788155379 https://mahifx.slack.com/archives/C01QGUXPKEY/p1798118250207209

### xau-x3-gearing — XAUUSDx3 / Gold3x pricing and abuse
status: open · since: 2026-07-21 · last: 2026-12-24
State: Re-opened 12-24: William could not restart pricer2 after the Christmas skew cut because it reloads a slightly different Sunday-open price for XAUUSDx3 from Graphite (3665.24 from 23:09 on Sunday vs 3668.62 from 23:10 when pricer1 restarted), so a restart would drop the 3x gold price about $6.60 (0.18%) in one step, unrelated to the skew change; no other instruments affected. Still no reply from CH on the 10-26 freeze. On 11-22 at 23:07 UTC Andreas Kazelas asked Mahi to check GOLD3X pricing after Sunday's open; Nathan found the same, pricing appeared by 23:11 and he explained XAUUSDx3 is configured to start pricing only at 18:10 NYT, so it does not price for the first 10 minutes of the open; Trading Ops accepted. Gold3x is built on the post-skew XAUUSD client price, amplifying skew 3x; David and Nathan concluded the fix is an unskewed source (buildGearedPricingNode), and riskPath forms its own mid so analytics.riskpath.formOwnMid would need to be per-instrument. A dedicated Gold3X toxic profile exists. On 09-18 Infinox reverted to a clean 3x and will re-add jitter jointly with Mahi. On 10-26 Andreas reported no Gold3X pricing; Shyam (internal) found none from Sunday's open until ~04:40 UTC, caused by an engine bug in the geared session start triggered by next week's US clock change (Sunday open check thought the session had not started, so no start price loaded); restarting pricers fixed it and Andreas asked for the reason (answered internally, ZD 23699). At 08:12 UTC CH escalated that clients still saw Gold3x frozen; Kate checked the FIX logs, found a live moving XAUUSDx3 price streaming to the PXM MT5 session with no gaps (08:15-08:21 UTC) and asked CH to check or re-subscribe the symbol in PXM; no reply seen. The permanent engine fix is not confirmed. The 07-20 Monday first-tick discrepancy was never closed out.
Next: Mahi to decide when to restart pricer2 given the 3x gold step (pricer2 appears not yet restarted for the skew cut); CH to confirm whether Gold3x is unfrozen in PXM; Mahi to ship the engine fix before the US clock change and tell Infinox the cause; unskewed source fix and jitter re-introduction still unconfirmed.
Refs: https://mahifx.slack.com/archives/C022S6NL82D/p1784673730662679 https://mahifx.slack.com/archives/C022S6NL82D/p1793003403134579 https://mahifx.slack.com/archives/C022S6NL82D/p1795388869668559 https://mahifx.slack.com/archives/C01QGUXPKEY/p1798118250207209

### a-book-skew-lr — Applying skew/LR to an A-book (STP) client
status: open · since: 2026-12-22 · last: 2026-12-22
State: On 12-22 CH asked how to apply Mahi features (skew, LR) to a client Infinox STPs (A-book) to one LP, given Infinox's current setup uses Mahi as an LP for B-book flow. David said both skew and LR can apply to A-book flow; Kate proposed a separate A Book connection routed from Infinox's bridge, priced with skew and LR applied at execution, with hedging via Infinox's LPs through the bridge either STP (each trade hedged straight through) or Hedger (risk in book, cleared with limit orders); several LPs are handled by liquidity position management. No reply from CH yet.
Next: CH to say which LP(s) and instruments to start with; Mahi then drafts the setup.
Refs: https://mahifx.slack.com/archives/C022S6NL82D/p1797933799078689 https://mahifx.slack.com/archives/C022S6NL82D/p1797934673759679

### lp-stream-dup — Identical Vantage and B2Broker XCore streams
status: open · since: 2026-12-17 · last: 2026-12-17
State: On 12-17 at 13:41 UTC Kate told Infinox that Mahi_B2broker_Stream and Mahi_Vantage_Stream over XCore carry identical timestamps, prices and sizes on every tick compared (gold, EURUSD, NAS100, GER40, WTI, BTC), so both likely point at the same source. Mahi uses both streams in pricing; she asked Infinox to confirm the LP assigned to each and not to change anything yet, since an unprepared source change could shift BTC/ETH price levels and some spreads. No reply seen.
Next: Infinox to confirm which LP each stream carries; Mahi then plans the change with them.
Refs: https://mahifx.slack.com/archives/C022S6NL82D/p1797514888239879

### echo-access-request — Echo access for a new Infinox user
status: open · since: 2026-12-17 · last: 2026-12-17
State: On 12-17 Trading Ops asked for Echo access for a new Infinox user; Rory agreed and recommended Compass Yield Profiles and Price Forensics instead, since Echo's functionality now lives in Compass and will be updated more. Trading Ops then asked Rory to send credentials to that user (12:58 UTC); no completion seen.
Next: Rory to provision access and send credentials.
Refs: https://mahifx.slack.com/archives/C022S6NL82D/p1797509174654659 https://mahifx.slack.com/archives/C022S6NL82D/p1797512336793389

### ger40-tob-widen — GER40 pricing vs CFH benchmark
status: open · since: 2026-12-15 · last: 2026-12-15
State: On 12-15 Trading Ops asked Mahi to adjust GER40 pricing to match the CFH book, as the Vantage benchmark was too favourable to clients. Kate found Mahi benchmarks Vantage's 0.2 spreads and Infinox lacks the TOB tier, and at Trading Ops' request widened TOB (offered 0.4) at about 13:57 UTC. At 14:10 Georgia asked Mahi to revert all changes made, saying Infinox will revert later, and Kate agreed and is reverting. Why Vantage's TOB differs from Infinox's screenshot is still being investigated.
Next: Kate to confirm the revert is done and finish the Vantage TOB investigation.
Refs: https://mahifx.slack.com/archives/C022S6NL82D/p1797342054334919 https://mahifx.slack.com/archives/C022S6NL82D/p1797343853316799

### oct-value-add-report — Monthly value-add report and email (Oct, now Nov)
status: open · since: 2026-11-17 · last: 2026-12-14
State: On 12-14 Will's internal todo restated that the November value-add report still needs finalising and sending (email to Denis) and that an early-January QBR should be earmarked, using the Pepperstone anonymised QBR as the guide. On 12-01 Will posted the November value-add report (PDF) and email draft in #internal-infinox, rolled forward from the reviewed October draft; it replaces the unsigned October report, so one email goes out, not two. Kate is asked to reply "signed off" or "hold" with a reason in-thread; no reply yet. Once signed off Kate sends the email herself to the senior contacts on the wiki page in the first week of the month, after the page-2 reviewer notes are removed.
Next: Kate to review and sign off or hold; send the email in the first week of December.
Refs: https://mahifx.slack.com/archives/C01QGUXPKEY/p1794917703589099 https://mahifx.slack.com/archives/C01QGUXPKEY/p1796117450479409 https://mahifx.slack.com/archives/C01QGUXPKEY/p1797247255633799

### fill-tick-queries — Execution, slippage and raw-tick requests
status: open · since: 2026-07-08 · last: 2026-12-10
State: On 12-10 at 00:28 UTC Shyam delivered NAS100 ticks for 12-09 23:40-23:42 (GMT+2) requested by Georgia: the index fell ~2% between 23:40:08 and 23:40:34, Infinox's LPs went indicative (about 30s from 23:40:34 until reopening near 26,800 at 23:41:04) and Mahi's price followed, so N rows in the tradeable column are indicative; Trading Ops thanked him, closed out. On 12-09 Isaac asked whether the 999999xxx MT5 accounts in DEM groups trading large XBTUSD clips were demo or real; Trading Ops confirmed all _DEM groups are demo accounts. On 11-16 Andreas Kazelas asked for XAUUSD tick-by-tick history for 08:55-08:57 GMT+2 and Kate delivered a B_CLIENTS tick CSV in-thread within about 20 minutes; he thanked the team (closed out; Kate also offered to look into whatever he is investigating, no answer seen). On 11-02 Georgia reported many XAUUSD spikes over the prior 2 hours; Kate checked 12:40-14:45 Cyprus time, found pricing aligned with the market and asked for spike times, and Georgia replied no further investigation was needed. On 10-28 Trading Ops asked which execution profile suits XAUUSDmini at 0.1-0.2 lots and what the Small Size Fast 10,000 Base Notional means; Isaac explained the rule applies only to orders of USD 10k or less, so 0.1-0.2 lots (~40-80k) hit mid size fast if under 50k, else the catch-all rule, and Trading Ops accepted. William also confirmed Mahi does not execute tag VIDA_MT5__21246122 (no delay). On 10-29 Clio queried a 0.12-lot XAUUSD stop-loss filled out of market (SL 4037, fill 4036.19 vs low 4036.81); Kate found Mahi's bid was 4036.79 and a client sell influx from 14:36:39 UTC depleted B clients liquidity so channel LR applied within its cap, and offered to review channel LR settings; on 10-30 Clio countered that a 0.12-lot order should fill at TOB. Also on 10-30 Trading Ops asked Mahi to verify an EURUSD tick (1.11871, then back to 1.1182) that stopped out a client and which they cannot find in their vantage feed; Nathan is looking. Infinox periodically queries fills and asks for raw ticks (XAUUSD 09-04, 07-15; EURUSD 10-09 on 10-13). On 10-23 Andreas reported an MT5 pricing issue 13:10:12-13:10:28 GMT+3 and Isaac supplied the XAUUSD Price Forensics tick CSV. On 10-26 Andreas reported many XAUUSD spikes (06:23-06:24 GMT+3 and 04:10-04:11 GMT) and asked for ticks; Shyam said Mahi's XAUUSD pricing looked clean at both times and no spikes were visible, ticks were being pulled, and Andreas replied he needs them to escalate to Infinox's bridge team. Rory delivered the EURUSD ticks (full day, then re-cut to 21:00 UTC 10-08..20:59 UTC 10-09) and confirmed bid_price_0/offer_price_0 is TOB. Will Carter noted internally on 10-15 that the reason behind the request is unknown and the team should not be blindsided on pricing; he has discussed it with Rory. Recent explainers: last-look start-vs-end fill rule (09-08), default LR profile burst mechanics for MT5_plain_b_87997401 (10-08).
Next: Kate to answer Clio on why 0.12 lots took channel LR rather than TOB and whether to review channel LR; Nathan to validate the 10-30 EURUSD tick; still unknown why Infinox wanted 10-09 EURUSD ticks (26.4 upgrade impact?).
Refs: https://mahifx.slack.com/archives/C022S6NL82D/p1791886436475979 https://mahifx.slack.com/archives/C022S6NL82D/p1796811728817929 https://mahifx.slack.com/archives/C022S6NL82D/p1796862499904819

### compass-26-4-upgrade — Compass 26.4 upgrades and LDN infra move
status: open · since: 2026-10-08 · last: 2026-12-04
State: Infinox was upgraded from Compass 26.3 to 26.4 over the weekend of 10-09 (PSM overlays opted out, no pricing change intended), alongside an infra move to LDN, with no fallout reported. On 12-04 Leonardo told Infinox in #mahi-infinox that the Compass environment will be upgraded to the latest version over the weekend, monitored over the open; internally change CHG-2612-FH05 (Compass 26.4 release, staged, live at each weekly reboot, 12-04 16:00Z to 12-06 04:30Z) was raised with Kate informed and its thread shows completion reactions by 12-05 04:05 UTC.
Next: Watch the open for post-upgrade issues.
Refs: https://mahifx.slack.com/archives/C01QGUXPKEY/p1791483335954819 https://mahifx.slack.com/archives/C022S6NL82D/p1796400642412269

### crypto-intro-deal — CH crypto business for broker intros
status: open · since: 2026-10-06 · last: 2026-12-04
State: CH offered Mahi Infinox's crypto business, with help towards a crypto licence, if Mahi introduced 2-3 brokers to take the liquidity; the plan (10-14) was to introduce CH to Youssef at GCC, with Amana GCC plus one more as candidates. On 12-04 Isaac said pricing and executing Infinox's crypto/BTC was blocked by the introductions for CH's B2B business, which has had little success, and proposed pivoting: show Infinox they are losing money on this flow and offer to price and execute it with proper protections. Andrew asked what was decided and whether Infinox has seen it; Isaac has sent nothing and offered to put something together, Andrew suggested drip-feeding / seeding it and thought B-booking it.
Next: Isaac to draft a pivot pitch on Infinox's crypto flow losses for Andrew.
Refs: https://mahifx.slack.com/archives/C01QGUXPKEY/p1791283923202179 https://mahifx.slack.com/archives/C01QGUXPKEY/p1796391182948689

### nfp-hero-moment — NFP value-add posts to Infinox
status: open · since: 2026-11-06 · last: 2026-12-04
State: The 11-06 payrolls post on Infinox's gold book went to #mahi-infinox at 14:51 UTC (corrected figures $157M gold, LR ~$20k at $129/M, skew ~$13k); open then was confirming PXM_GU_CLIENTS is Infinox's own book and who owns the promised predictive spread modulation replay. On 12-04 Will posted an internal value-add moment for the 13:30-13:33 UTC NFP: $486M volume, LR $28.8k ($59/M) against $169 in the baseline hour, skew $26.3k ($54/M), net Mahi levers $55k ($113/M), driven by B_CLIENTS XAUUSD LR $28.4k and skew $12.6k plus PXM_GU_CLIENTS XAUUSD skew $12.8k. Marked not client-ready: price-path and execution check pending, then hand to /client-highlights; skew has no Compass proof view over 3 minutes (UI gap). Kate is lead.
Next: Complete the price-path and execution check, then /client-highlights; name an owner for the spread modulation replay and confirm the PXM_GU_CLIENTS attribution.
Refs: https://mahifx.slack.com/archives/C01QGUXPKEY/p1793976608090879 https://mahifx.slack.com/archives/C01QGUXPKEY/p1796395233770809

### drop-copy-session — PXM drop copy session schedule
status: watching · since: 2026-11-27 · last: 2026-11-27
State: (Watching: no activity since 11-27; Mahi-side schedule amendment not seen confirmed.) On 11-27 at 17:37 UTC Georgia reported an Infinox alert that the Mahi drop connection was disconnected. Isaac found XC130 and MahiFXMT4Bridge to FX_MT4_PXM_TRADES reconnected by 17:01; the long-standing Friday scheduled downtime is 16:59:55-17:00:05 UTC, probably meant to be New York time, and the sessions are analytics-only. Georgia supplied the PXM config (Fri 17:00:05-16:59:55, America/New_York).
Next: Mahi to amend the Mahi-side session schedule to match PXM.
Refs: https://mahifx.slack.com/archives/C022S6NL82D/p1795801049570519 https://mahifx.slack.com/archives/C022S6NL82D/p1795802105000419

### lr-redesign — B_CLIENTS XAUUSD LR redesign proposal
status: closed · since: 2026-10-20 · last: 2026-10-27 · closed: 2026-12-29
State: Closed: no activity since 2026-10-27; assumed shelved, no Infinox go-ahead ever seen (re-open if gold LR comes back up). After Trading Ops asked why Toxic XAUUSD Harsher earned little LR, Isaac proposed (10-21) a gold-only channel Burst cut from $8.5M to $2M, a $5/M cap on Default, and Volume Multiplier 5 on Signal Follow, Dynamic Broker, Dynamic Fast Hedge and Centroid, leaving manual profiles untouched. Backtest on 21 Sep-20 Oct says directional flow rises from 2.9 to 10.7 $/M, benign flow falls from 2.5 to 0.15 $/M and total LR goes from $705k to $1,056k a month (+$406k, CI $215k-$566k), matching production on 97-99% of fills; caveats are no client behaviour change and FX/XAG not modelled. Root cause of weak Harsher: the MT5_87952662 flow fans out over ~48 suffixed IDs with per-ID buckets, and small tickets rarely pass the first 100 oz tier. Infinox asked for the full settings, got them in-thread, and said on 10-21 they will review and revert; no reply seen, and Isaac chased in-channel on 10-27 (14:19 UTC) asking for updates on implementing the LR changes.
Refs: https://mahifx.slack.com/archives/C022S6NL82D/p1792578729447559 https://mahifx.slack.com/archives/C022S6NL82D/p1793110786085069

## Arc
- 2026-05-15 — Lazaros Zografopoulos (trading desk, arb classification oversight) left Infinox
- 2026-05-21 — Extra Heavy LR profile created at CH's request; volume multiplier doubled 05-22
- 2026-06-19 — Infinox Global left #mahi-infinox; staff now use the Infinox Capital Slack account, channel unaffected
- 2026-06-23 — Infinox reported in advanced talks to acquire Admirals
- 2026-07-01 — SPX500/US30 feedback loop via PXM XCore (Mahi price echoed on 7 LP streams); CH claimed 50+ Insti clients hit; formal incident report sent
- 2026-07-02 — CH asked for a ~$350k discount after the incident; declined
- 2026-07 — recurring skew arbs on EURUSD, USDJPY, EURGBP, AUDUSD mitigated by reducing skew and tightening badCheck; no realtime arb detection
- 2026-07-30 — FI PnL flat two weeks after signal dropped from registry in 07-16 release; Shyam re-added it
- 2026-08-24 — $40k one-off discount and $25k volume fee waived
- 2026-09-21 — Infinox rebrand coverage in trade press
- 2026-10-07 — Aditya, Mahi's bridge-deal advocate at Infinox, reported leaving for RCX
- 2026-10-09 — Compass 26.4 upgrade and LDN infra move
- 2026-10-16 — LD hosting network incident; Infinox unaffected, resolved same day
- 2026-10-19 — Infinox requested a custom layered XAUUSD symbol; pricer and channel built 10-20, shelved by Infinox 11-02
- 2026-10-21 — Mahi proposed a gold LR redesign (+$406k/month modelled); Infinox reviewing
- 2026-12-23 — Infinox execution complaints led Mahi to switch off real-time arb and loosen CFD arb removal; last-look cut proposed for the new year
