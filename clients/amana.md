---
slug: amana
aliases: []
refs:
  vibepulse: ../VibePulse/.claude/clients/amana.yaml
  billing: ../MahiProduct/data/billing/clients.json     # entry: amana
  hosts: ../MahiProduct/data/client-hosts.json          # entry: amana
  wiki: ../MahiProduct/wiki/clients/amana.md
channels:
  internal-amana: C08T42TMKU3
  mahi-amana: C08SYSMP0EB
contacts:
  - {name: "Karen Montero", role: "ops / test trading liaison"}
  - {name: "Nikos", role: "primary desk contact: skew, LR, roadmap, escalations"}
  - {name: "Princess Rosete", role: "test trading / ops liaison"}
  - {name: "Hadeel Salah", role: "dealer / ops", confidence: low}
  - {name: "Mohamad El Masri", role: "ops: manual hedging, adjustments", confidence: low}
  - {name: "PH NOC (Jake Denley Alvaro, Maynard Notario et al)", role: "monitoring, rejections, checks", confidence: low}
  - {name: "Andreas Kleanthous / Mohamad Malkani / Rafik Mansour", role: "ops: futures notices", confidence: low}
  - {name: "Omar Maatouk", role: "ops: pricing / hedging config, LP NOP", confidence: low}
  - {name: "Ali Wehbe / Ahmad Hashem", role: "ops: energy futures specs, reject reports", confidence: low}
last_catchup: 2026-12-21T08:14:40Z
status: active
---
## Now
Migrating everything onto Mahi in stages; Nikos drives, escalates fast.
Beeks ARP fault recurred Sat 12-19 after a trading-2 reboot (~35 min down); Liam is chasing Beeks for a permanent fix. Amana added a daily 22:00-22:05 UTC FX hedge break and is test-hedging VIX/Russell futures. 12-21 Nikos flagged a ~300K JPXJPY algo position held ~1h.
Open: Beeks fix, JPXJPY review, swapfree gold hedge cost, LR on 39001415, skew-watch keep/revert, November value-add report overdue.

## Streams

### vix-russell-test-hedging — VIX and Russell futures test hedging (price precision at Jump)
status: open · since: 2026-12-18 · last: 2026-12-21
State: 12-18 Princess/Hadeel test-traded VIX and Russell futures (tag 222). VIX hedges hit price-increment rejections (21.249 rejected, 21.25 accepted): Jump needs 2dp while Amana's MT is 3dp; the hedger fix needs an orders-process restart, due with the weekend restarts. Russell fine. 12-21 Hadeel asked Rory to confirm VIX retest is OK.
Next: Rory to confirm the 2dp fix is live and reply to Hadeel's 12-21 retest request; Amana to confirm digits (MT limit orders at 3dp).
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1797587122905089 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797837994354999

### jpxjpy-algo-position — JPXJPY (Nikkei) algo held ~300K position
status: open · since: 2026-12-21 · last: 2026-12-21
State: 12-21 Nikos asked Mahi to look at the Nikkei trades, noting an algo had an open position of about 300K for about an hour (CFD_HOUSE, JPXJPY orders view). William said they will look into it.
Next: William to review and report back to Nikos.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1797839306084339 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797839500424939

### valueadd-report-nov — November 2026 value-add report overdue
status: open · since: 2026-12-17 · last: 2026-12-21
State: Not sent as of 12-21: the prospect-stage-sweep bot flagged it 12-17, 12-18 and 12-21 (due 7 Dec); Rory is asked to send it to the senior contacts with analytics@ copied, or record it with /report-sent. Draft is on the review branch.
Next: Rory to send the report (or run /report-sent).
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1797491287260699 https://mahifx.slack.com/archives/C08T42TMKU3/p1797836942277109

### futures-expiry-recs — Futures rolls, expiries and position adjustments
status: open · since: 2026-08-17 · last: 2026-12-21
State: 12-21 Masri asked for an internal XAUUSD adjustment (IG_Centroid +4000 / CMC_Centroid -4000 at 3650.42); William turned off the A-book hedgers, imported it, done 07:51Z. 12-17 Nathan flattened the expiring Dec index futures and CrudeOilF7 in Compass; CrudeOilH7 starts 12-18, activated post EOD. 12-14/15 7H index/DX futures and SMI7H activated after EOD. 12-09 Masri's XAUUSD adjustment (IG +3000 / LMAX -3000 at 3753.93) awaited book confirmation. Mahi zeroes positions at EOD and re-subscribes.
Next: Mahi to confirm the 12-09 XAUUSD adjustment is superseded or still owed; Mahi to check futures contract rolls are fully remapped at EOD; Daria to confirm CrudeOilG7 is live.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1786993422025149 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797839482333269

### beeks-arp-outage — Amana bridge cut off after the Sat 12-05 patch window (Beeks gateway ARP)
status: open · since: 2026-12-05 · last: 2026-12-20
State: Recurred Sat 12-19 ~11:51Z: after a trading-2 reboot the static ARP entry was lost and Amana's bridge dropped; Noel re-applied the 5 Dec `ip neigh replace` fix with Justin's OK, sessions back 12:38Z (Nikos had asked about the backup LP); Justin told Amana it was a Beeks fault and an RCA will be requested. 12-20 Liam: Beeks allegedly installed their script Friday evening; he will follow up. Original 12-05 (NOCINT-864802): Beeks LD4 switch fault, sessions blocked 11:59-13:22Z; Beeks took 11h to answer the P1, no alert fired. Open: permanent fix, paging on session loss, weekend watcher, Beeks RCA.
Next: Liam to follow up Beeks (NOCINT-864802) on why the script did not persist; name a weekend watcher; send Amana the RCA once Beeks gives the cause.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796473158294739 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797682092930079 https://mahifx.slack.com/archives/C08T42TMKU3/p1797797128842419

### hedger-offhours-rejects — Hedger sending orders outside session hours
status: open · since: 2026-11-13 · last: 2026-12-20
State: 12-18 Amana asked to mirror the CMC/LMAX 5-minute break; Omar widened it to all FX; Rory set executionDisabledTimetable 22:00-22:05 UTC daily (not Sunday) and bounced the FX hedgers. 12-18 22:06Z post-close the hedgers sent USDCHF and NDXUSD orders, rejected out of session (login 555); Rory turned off hybridHedgerBFX1 and the SI indices hedgers, asked Noel to repeat after weekend restarts; Daria confirmed them back 12-20 22:00Z. 12-02 CHG-2612-B72G (index/futures hedgers pause 06:45-07:45Z) implemented, 5 checks pending. 11-30 SPXUSD out-of-session rejects to CMC; 11-27 out-of-session XAUUSD trade.
Next: Rory to find why hedgers sent orders post-close 12-18; Shyam to verify CHG-2612-B72G and SPX rejects stop; Amana to explain the 19:45 trade; Isaac to re-enable A-book hedger; Nikos to decide G30EUR override; Dev on per-market sessions.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794607758054459 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797631588986919 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797804009620169

### compass-ui-rollout — New Compass UI rollout (advanced mode, Trade & Price Monitor)
status: open · since: 2026-12-15 · last: 2026-12-16
State: 12-15 Compass briefly inaccessible while Justin deployed a UI update. 12-16 Nikos could not find the trading screen; Rory: Trade & Price Monitor is under Operations in advanced mode, which Nikos's basic instance lacked; Hadeel showed him the switch.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1797357566655149 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797404931575219

### analytics-data-asks — Yield profiles, party IDs and data access
status: open · since: 2026-08-17 · last: 2026-12-16
State: 12-16 Nikos could not find internal_cancel_reason in Yield Profiles; Rory: replaced by Outcome. 12-10 he could not see LPs / external yield profiles for CMC; Rory shared unfiltered links; XAUUSD not selectable for the FAT-feed spread config, Justin looking. 11-09 TRADEVOLUME in riskreportingmetrics resets after restart (dev ticket); skew PnL same-issue question unanswered. FP fee YTD double counts B_GOLD_CLIENTS_LDN.
Next: Isaac to confirm the FP YTD figure excluding the B_GOLD double count; Nathan to file the TRADEVOLUME ticket and answer on skew PnL.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1786982712342769 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797428022842559

### skew-watch-edits — Automated skew-watch flags on recent pricing edits
status: open · since: 2026-12-09 · last: 2026-12-15
State: 12-15 a 7d skew-watch flag on Isaac's 12-08 reference.externalMarketsSelectors edit: skew counter $0.89/M to $0.83/M, variation $7.23/M to $9.83/M (+36%), second flagged read, no revert condition set. Also flagged 12-10: Daria's signal-parameter edit (six instruments), Isaac's 12-09 XAUUSD benchmark edit (variation +54%, skew $0.81/M to $0.67/M) and 12-03 indices/oil move to CLIENT_PRICE_ABOOK_LDN (availability 72.6% to 67.0%). Replays await a Jenkins launch.
Next: Daria and Isaac to keep or revert each edit, including the 12-08 externalMarketsSelectors one.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1796910950599769 https://mahifx.slack.com/archives/C08T42TMKU3/p1797346413520859

### uk100-leftover — UK100 min/step and small A CFD House leftover
status: open · since: 2026-12-14 · last: 2026-12-14
State: 12-14 Masri asked if UK100 min/increment are 0.01 (A CFD House showed -0.02 and -0.0138). Shyam: LP hedges go in at 0.01 but client orders accept up to 8 decimals; the -0.0138 is one open client buy from 28 Oct, leaving a small house leftover (short 0.0338 lots, ~GBP 370).
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1797281079764319 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797282054389729

### subtag-exec-rules — Execution rules keyed on client subtag
status: open · since: 2026-12-14 · last: 2026-12-14
State: 12-14 Nikos asked for Manual Broker Selection Rule conditions on client subtag (login 8008930, tag 1100329). Rory: not possible that way; Amana could send 8008930_1100329 as counterparty tag, he will check concatenation; Nikos: that makes yield profiles hard to use. See client-tag-passthru.
Next: Rory to review whether Mahi can concatenate or otherwise rule on the subtag.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1797234248543059 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797234592821029

### crypto-hedger-cmc-stops — Crypto hedger rejects at CMC (IoC cancels, size limits)
status: open · since: 2026-12-05 · last: 2026-12-14
State: 12-14 many BTCUSD rejects at CMC; Nikos: only fix is more LPs, accepts longer internalisation. 12-13 DOGUSD IOC hedges rejected; since 12-12 every order of 100k+ rejected while BTC/ETH fill larger; Justin reads a CMC DOGE size limit, Amana's NOC asked CMC. 12-11 CMC emailed that small BTC clips in quick succession cause rejections; Rory offered an order-rate cap or larger minimum; ADAUSD/SOLUSD 'Boundary' rejects, Nikos declined a 2000ms retry gap. XBTUSD hedger rejects hit 72% (CMC cancels '58=Execution'). Background: crypto live from 09-04, GCEX stopped 10-21, hedging/pricing on CMC_CENTROID by 11-04; B2C2 later.
Next: Amana to get CMC's answer on the DOGE size limit and 58=Execution reason; Nikos adding crypto liquidity; decide weekend breach-limit override; Cameron Hughes to delete GCEX-PRIMARY from reference.lists.instrument.custom after clean EOD restarts; onboard B2C2 when asked; Daria's ZD-23543 root cause.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796961239145959 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797236886137459

### crypto-hp-move — 11 cryptos onto Mahi A HP CFDCRY for FIX API clients
status: open · since: 2026-12-11 · last: 2026-12-11
State: 12-11 Princess: Amana plans to move 11 cryptos (AAVE, ADA, AVX, BTC, DOGE, DOT, ETH, LTC, SOL, TRX, XRP) from A CFDCRY to Mahi A HP CFDCRY for FIX API clients. No Mahi reply seen.
Next: Mahi to action or confirm timing with Amana.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796991823556289

### vip-feed — Third (VIP) pricing feed for XAU/XAG, now A_CLIENTS_VIP channel
status: open · since: 2026-10-08 · last: 2026-12-10
State: CLIENT_PRICE_VIP_LDN pricers added 10-08 (CMC only from 10-14). 11-19 Nikos moved a large client onto A_CLIENTS_VIP; 12-10 one swapfree FIX client goes live on it (see swapfree-gold-hedge).
Next: Rory to add the VIP_CLIENTS_CFD session and Dist3 restart; Mahi to adjust depth/spread after Nikos's tuning.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1791457134754879 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796899027439139

### twilight-tz-override — Twilight/roll timetable change, Singapore zone at 9am SGT
status: open · since: 2026-12-10 · last: 2026-12-10
State: 12-10 Nikos found winter twilight (23-00Z) overlapped the Singapore zone (07:00 SGT), still illiquid. Agreed: twilight 23:00Z, Singapore zone from 09:00 SGT; Isaac applies trading-timezone overrides (CHG-2612-WSMG, 22:00-22:30Z 12-10, restarts). The overnight LR profile now applies all day.
Next: Isaac to confirm the change took effect after the EOD restart.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796892225133409 https://mahifx.slack.com/archives/C08T42TMKU3/p1796902934421369

### cp-39001415-lr — Counterparty LR for a bursty XAUUSD client (39001415)
status: open · since: 2026-11-17 · last: 2026-12-09
State: 12-09 Nikos suspected 39001415 behind a swapfree PnL drop and extended the anti-burst overnight LR profile to NY; Shyam agrees it contributed. Nikos thought its LR PnL too low for the expected 2M-per-5s burst profile; Shyam: profile applies; since the roll the account sent $170.8M XAUUSD, $69.7M cancelled (~$38M by LR). Protection shows as cancels not LR PnL; LR can be tightened.
Next: Nikos to say whether to tighten LR settings in the profile; Shyam to confirm the NY extension took effect.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794923308374639 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796792967980209

### swapfree-gold-hedge — Swapfree gold overnight loss: hedge cost vs published price
status: open · since: 2026-12-09 · last: 2026-12-09
State: 12-09 PnL drop alerts on SWAPFREE_CLIENTS_NET around FOMC (39001415, 8006315). Shyam: the overnight swapfree gold loss (-$2.3k) is hedge cost, not reval: CMC FreeFix gold (only swapfree hedge venue) is fixed at 40c 6-8pm NY, but A_SWAPFREE_CLIENTS_FAT prices off CLIENT_PRICE_LDN (~10c): ~$17/M earned vs $53/M hedge cost, about -$35k since October. Options: move FAT to CLIENT_PRICE_ABOOK_LDN, floor the gold spread then, or add LMAX as hedge venue (~$13/M); Omar proposes a separate ~40c overnight feed/hedger.
Next: Nikos/Omar to choose an option; Mahi to implement; Shyam to finish the review of the original evening drop.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1796798355830999 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796846551352849

### aswaqi-book-tag — Separate flow tag/book for another part of Amana's business (ASWAQI)
status: open · since: 2026-12-07 · last: 2026-12-07
State: 12-07 Karen asked for a new book/tag (e.g. ASWAQI) flagging flow from another part of Amana's business, for separate PnL and recs. Rory: possible; if it behaves like B book, risk and hedging stay as the B book workflow. Amana discussing internally.
Next: Amana to decide whether and for which flow.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796639940110589 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796649911442239

### nfp-lr-review — NFP: LR and skew on gold
status: open · since: 2026-11-06 · last: 2026-12-04
State: Recurring: 11-06 NFP $28M volume, LR $0, net skew about -$721. 12-04 NFP: 3 min $87M, LR $977, skew -$1,901 (-$22/M); several clients' XAUUSD skew lost through the print, a network pattern. Rory leads; no result yet.
Next: Rory to run /skew-health-check on XAUUSD for 12-04 and decide whether skew widens/flattens on scheduled releases; confirm LR-off-by-design and CARTER-1000.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1793977507421709 https://mahifx.slack.com/archives/C08T42TMKU3/p1796395302834169

### ndx-price-flip — NDXUSD / NDXFUT price flipping, not publishing; indices/oil moved to A-book pricing market
status: open · since: 2026-11-12 · last: 2026-12-03
State: 12-03 Isaac found NDXUSD unpublished because it was not on the signal process's pricing market; NDX, DOW, SPX, CL1, CO1 now price off CLIENT_PRICE_ABOOK_LDN with new flow-price-thresh config. 4h backtest: NDX/SPX positive skew PnL, others thin; 24h runs pending. CHG-2612-24X2 (pricers to 26.4) rescheduled 12-04. 11-12 flip root cause never reported.
Next: Isaac to post 24h backtest results; Nathan to report the 11-12 flip root cause; confirm CHG-2612-24X2 ran.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794458187874679 https://mahifx.slack.com/archives/C08T42TMKU3/p1796309096792569

### market-order-brokered — Market orders from the hedger when out of time or client brokered
status: open · since: 2026-11-30 · last: 2026-11-30
State: 11-30 Nikos asked for a market order when the hedging algo runs out of time or a client is brokered; Kate: not currently possible; his follow-up (brokered client only) is unanswered.
Next: Mahi (Kate) to answer Nikos's follow-up.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796022477653479 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796026147597669

### ig-xau-hedging — IG_CENTROID as a metals hedge venue
status: open · since: 2026-11-03 · last: 2026-11-30
State: 11-30 IG cancelled XAGUSD hedge orders and its price went stale (IG network disruption); Rory removed IG from XAGUSD A-book hedging and bounced hybridHedger1. IG enabled for A-book XAU hedging 11-05 (temporary max position pending IG NOP/margin). 11-16 Nikos asked to enable IG for XAGUSD; Omar asked about per-LP commission in aggregation.
Next: Rory to re-enable IG for XAGUSD A-book hedging; Nikos to answer Kate; Daria to answer Omar on LP commission.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1793784345213029 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796050379848259

### cbook-opposite-lps — Opposite C-book exposure across LPs
status: open · since: 2026-11-27 · last: 2026-11-27
State: 11-27 Masri reported opposite C-book positions on different LPs (AUDUSD, AUS200, F40EUR, JP225, N25EUR, USDJPY). Isaac will clean up hedging rules (add LPR, simplify index markets); Nikos is closing opposing AEX/IBX/ASX and CMC legs, leaving JUMP on.
Next: Isaac to clean up the indices hedging rules (LPR, markets).
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1795777977973039 https://mahifx.slack.com/archives/C08SYSMP0EB/p1795784088985829

### fx-crosses-async — Async for FX crosses on the A book
status: open · since: 2026-11-26 · last: 2026-11-26
State: 11-26 Nikos asked whether Async for FX crosses (A book) is just directing flow to the A book; Isaac: yes, routing and hedging are set up. Moving a client needs an Amana repoint plus a B-to-A position adjustment. No one moving yet.
Next: Amana to decide whether and when to move clients.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1795693557738829 https://mahifx.slack.com/archives/C08SYSMP0EB/p1795697787990009

### client-tag-passthru — Client login tag for CMC dynamic logins
status: open · since: 2026-09-28 · last: 2026-11-25
State: 11-25 Nikos could not find markouts per tag in Yield Profiles; Isaac: tag 58 is stored as Comment on yieldprofiles only for B_CLIENTS_LDN, not B_FX_CLIENTS_LDN (present in SWAPFREE_CLIENTS_LDN). Amana wants to send CMC dynamic logins on tag 109 for Mahi to echo; execution reports do not return 109 today. Tag 58 sub-login live for one client since 11-03.
Next: Mahi to say whether tag 109 (or 90017) can be consumed and returned; Amana to extend tag 58 to more clients/instruments.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1790602136754039 https://mahifx.slack.com/archives/C08SYSMP0EB/p1795602679174819

### gateway-split — Distribution gateway split (dist3 / HP dist4)
status: open · since: 2026-10-23 · last: 2026-11-25
State: 11-25 Isaac called the instrument split complete and began dropping the gateway throttle from 1/10ms to 1/8ms (aiming 1/5ms or 2/10ms). FX/Metals stay on dist1/HP dist2; the rest moved to dist3/HP dist4 (11-11). Karen's question on removing a throttle unanswered.
Next: Rory to answer Karen; Isaac to remove migrated symbols from dist1/HP dist2 at an EOD restart and keep stepping the throttle down.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1792765304547529 https://mahifx.slack.com/archives/C08T42TMKU3/p1795598397306789

### weekend-reboot-outage — Gateways not relaunching after the weekly reboot (CFD/crypto down 11-21)
status: open · since: 2026-11-21 · last: 2026-11-23
State: 11-21 ~12:00Z CFD/crypto sessions did not reconnect until ~15:20Z. RCA 11-23: after the reboot gateway3/HP4 failed building B_CRYPTO_CLIENTS (Hazelcast HZ-003) and were not relaunched. Options: earlier reboot; hot-hot failover via a second Compass in AWS London. See beeks-arp-outage.
Next: Nikos to ask Centroid for dedicated AWS connectivity; Engineering to make gateways self-recover; Liam to decide on in-band rollout; Amana to reply on reboot time.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1795277723540489 https://mahifx.slack.com/archives/C08T42TMKU3/p1795430924104739

### friday-hedger-off — Weekly Friday gold B-book hedger switch-off
status: watching · since: 2026-11-06 · last: 2026-12-13
State: 12-13 Ahmad could not enable the gold hedger after the weekend; Nathan: enter a reason and the confirm button enables. Amana turns the gold B-book hedgers off every Friday night.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1793996267458159 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797203423663159

### si-var-alert — SI_IDX_BOOK_NET high-VaR emergency alert
status: closed · since: 2026-12-16 · last: 2026-12-16 · closed: 2026-12-21
State: 12-16 Nikos queried a 201k high-VaR alert on SI_IDX_BOOK_NET (SI total only 14.6K); Isaac moved the alert to the Total book, then all SI models.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1797430089452479 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797431098813649

### compass-26-4-upgrade — Compass 26.4 release and 12-12 reboot follow-ups
status: closed · since: 2026-12-11 · last: 2026-12-13 · closed: 2026-12-21
State: 26.4 went live at the 12-12 reboot (criticalVarThreshold 200k); echoFirehoseTx1 Java 25 start failure fixed 12-13; NOC pre/post checks passed 12-13 and 12-20. Done.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1796989118771879 https://mahifx.slack.com/archives/C08T42TMKU3/p1797197823069259

### maint-window-move — Moving the weekly maintenance window to Sunday
status: closed · since: 2026-12-06 · last: 2026-12-10 · closed: 2026-12-11
State: 12-10 Karen kept the weekly window at Sat 3-4pm DXB (11:00-12:00 UTC)
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796911009671609

### crude-futures-pricing — Crude oil futures price missing from CMC, switch to IG
status: closed · since: 2026-12-02 · last: 2026-12-04 · closed: 2026-12-14
State: Quiet since 12-04; assumed resolved.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796379483435759

### btc-rate-limit-rejects — BTCUSD rate-limit rejects for one account (39000697)
status: closed · since: 2026-12-03 · last: 2026-12-03 · closed: 2026-12-09
State: Quiet since 12-03; assumed resolved.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796277093709449

### hedger-swapfree1-down — hybridHedgerSwapfree1 down (PagerDuty)
status: closed · since: 2026-12-02 · last: 2026-12-02 · closed: 2026-12-09
State: No activity since 12-02; restarted by Isaac, assumed healthy.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1796228132903929

### delay-rule-client — Removing a lone client from the 500 ms delay rule
status: closed · since: 2026-11-24 · last: 2026-11-24 · closed: 2026-12-14
State: No activity since 11-24; Nikos moved the client to another profile, so the rule question is moot.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1795507614464439

### last-look-tuning — Last look and TP slippage
status: closed · since: 2026-08-20 · last: 2026-11-20 · closed: 2026-12-21
State: no activity since 2026-11-20; assumed resolved. Last known: 11-20 Nikos wanted last look cut from 50ms to 25ms, then 10-15ms.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1787200767810479 https://mahifx.slack.com/archives/C08SYSMP0EB/p1795190587378189

### si-books — SI energies and SI indices books
status: closed · since: 2026-08-17 · last: 2026-11-18 · closed: 2026-12-21
State: no activity since 2026-11-18; assumed resolved. Last known: SI PnL blanks fixed (MahiMain#1203, 10-29); 11-18 SI net PnL stuck on a new oil contract, riskReportingCore1 bounced.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1786981181951769 https://mahifx.slack.com/archives/C08T42TMKU3/p1795014015075649

### gold-hedger-params — Gold B-book hedge/unhedge parameters
status: closed · since: 2026-11-18 · last: 2026-11-18 · closed: 2026-12-09
State: Quiet since 11-18; assumed resolved.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1795016416372829

### fx-hedge-pool-nop — FX exotic hedging pool, NOP and hedger stalls
status: closed · since: 2026-11-10 · last: 2026-11-13 · closed: 2026-12-14
State: Quiet since 11-13; assumed resolved.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794546126185519

### spread-widening-check — Is the illiquid-hours spread widening still enabled?
status: closed · since: 2026-11-11 · last: 2026-11-11 · closed: 2026-12-14
State: Quiet since 11-11; assumed resolved.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794384343189959

### xpt-xpd-exposure — XPT/XPD A-book exposure stuck (hedger blocked)
status: closed · since: 2026-11-11 · last: 2026-11-11 · closed: 2026-12-14
State: Quiet since 11-11; assumed resolved.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794400320702809

### dax-spread-vs-cmc — DAXFUT-Z spread wider than CMC
status: closed · since: 2026-11-10 · last: 2026-11-10 · closed: 2026-12-11
State: Nikos said Mahi's DAXFUT-Z client spread is wider than CMC (11-10).
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794297567238929

### fx-bbook-roll-pnl — FX B-book PnL differs Friday close vs Sunday roll
status: closed · since: 2026-11-09 · last: 2026-11-09 · closed: 2026-12-10
State: Friday close was correct; Saturday restart reloaded weekend prices from Friday's average.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794240841128049

### ibxeur-precision — IBXEUR rejections at Jump (1dp prices)
status: closed · since: 2026-11-09 · last: 2026-11-09 · closed: 2026-12-10
State: JUMP_CENTROID accepts only 1dp; Rory agreed a min/step size 1 config change.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794233939269029

### dashboard-releases — Dashboard deploys and fixes
status: closed · since: 2026-08-26 · last: 2026-11-08 · closed: 2026-12-14
State: No activity since 11-08; weekly dashboard-only releases, NOC checks clean.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794175624367319

### ng-depth-feed — Natgas client depth (TOB only) on the light feed
status: closed · since: 2026-11-06 · last: 2026-11-06 · closed: 2026-12-09
State: Quiet since 11-06; assumed resolved.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1793981700994789

### manual-intervention — Manual risk transfers and desk processes
status: closed · since: 2026-11-04 · last: 2026-11-05 · closed: 2026-12-09
State: Quiet since 11-05; assumed resolved.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1793865062079869

### crypto-rollout — Crypto go-live and hedging
status: closed · since: 2026-08-17 · last: 2026-11-04 · closed: 2026-12-21
State: merged into crypto-hedger-cmc-stops.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1793513045608259 https://mahifx.slack.com/archives/C08T42TMKU3/p1793813241969279

### min-size-rejects — Below-minimum reject storms after quantity-rule changes
status: closed · since: 2026-11-01 · last: 2026-11-04 · closed: 2026-12-09
State: Quiet since 11-04; assumed resolved.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1793747127837329

### dowusd-continuity-gap — DOWUSD price gap and continuity-pool failover
status: closed · since: 2026-10-30 · last: 2026-11-02 · closed: 2026-12-09
State: Quiet since 11-02; assumed resolved.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1793602301837479

### fx-metals-rollout — FX B-book and XPT/XPD go-lives
status: closed · since: 2026-09-25 · last: 2026-11-02 · closed: 2026-12-09
State: Quiet since 11-02; assumed resolved.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1793632582556009

### hp-indices-energies — Indices and energies onto Mahi_A_HP
status: closed · since: 2026-10-20 · last: 2026-10-29 · closed: 2026-12-09
State: Quiet since 10-29; assumed resolved.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1793285687915249

### pricing-load-latency — Pricing model load and latency
status: closed · since: 2026-08-20 · last: 2026-10-28 · closed: 2026-12-09
State: Quiet since 10-28; assumed resolved.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1793198412378569

### hp-gateway-precision — High-precision (HP2) gateway and quantity precision
status: closed · since: 2026-08-13 · last: 2026-10-23 · closed: 2026-12-09
State: Quiet since 10-23; assumed resolved.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1792769478527769

### outage-rcas — Outages with written RCAs
status: closed · since: 2026-09-05 · last: 2026-10-16 · closed: 2026-12-09
State: Quiet since 10-16; assumed resolved.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1792168920916789

## Arc
- 2026-04-30 — Amana management happy with Mahi; goal is all flow through Mahi
- 2026-06-29 — XAGUSD B-book go-live; XAUUSD B-book 2026-07-01; mobile clients on Mahi B-book 2026-07-03
- 2026-07-21 — Nikos submits cross-asset migration roadmap (gold futures, indices, crypto, oils; FX deprioritised)
- 2026-08-17 — A-book live for all spot energies and indices except VIX; XAUUSD A-book execution aggregation on 2026-08-18
- 2026-08-23 — XAU/XAG precision reject incident (~20 min); RCA 2026-08-24
- 2026-09-04 — First cryptos live (XRP, SOL, XET)
- 2026-09-11 — SI Energies book live
- 2026-09-21 — BTC live
- 2026-09-25 — SI Indices book live
- 2026-10-01 — Seven GCEX cryptos live (ADA, AAVE, AVAX, DOG, DOT, LTC, TRX)
- 2026-10-07 — XPT/XPD live
- 2026-10-14 — FX B-book flow live (EURUSD, GBPUSD, USDJPY)
- 2026-12-05 — Beeks gateway ARP fault cut the Amana bridge ~1h40m after patching; Amana nearly switched to backup provider
