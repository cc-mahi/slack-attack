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
last_catchup: 2026-12-22T08:13:01Z
status: active
---
## Now
Migrating everything onto Mahi in stages; Nikos drives, escalates fast.
Beeks ARP fault recurred Sat 12-19 (~35 min down); Liam chasing Beeks for a permanent fix. Daily 22:00-22:05 UTC FX hedge break added; VIX/Russell test hedging. Jump NOP raised to 30M after the 12-21 JPXJPY position.
12-22 Amana moves the rest of the FX today (positions need updating) and wants a Crypto-specific LR.
Open: Beeks fix, NOP-utilisation alert, swapfree gold hedge cost, LR on 39001415, skew-watch keep/revert, November value-add report overdue.

## Streams

### lr-asset-class — Asset-class-specific global LR (Crypto, maybe Indices)
status: open · since: 2026-12-22 · last: 2026-12-22
State: 12-22 Nikos said Crypto is hard to hit LR on with one algo and asked for separate global LR per asset class. Daria: LR can be configured by asset. Nikos asked for a Crypto one now and will confirm later whether Indices needs one.
Next: Daria/Mahi to create the Crypto LR; Nikos to say if Indices needs its own.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1797918613345729 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797921948980499

### fx-move-positions — Moving the rest of the FX onto Mahi today
status: open · since: 2026-12-22 · last: 2026-12-22
State: 12-22 Hadeel said Amana plans to move the rest of the FX today and positions must be updated as well; William said Mahi will assist.
Next: Mahi (William) to apply the FX position updates as Amana moves flow.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1797924639817879 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797924953112579

### valueadd-report-nov — November 2026 value-add report overdue
status: open · since: 2026-12-17 · last: 2026-12-22
State: Not sent as of 12-22: the prospect-stage-sweep bot flagged it 12-17, 12-18, 12-21 and 12-22 (due 7 Dec); Rory is asked to send it to the senior contacts with analytics@ copied, or record it with /report-sent. Draft is on the review branch.
Next: Rory to send the report (or run /report-sent).
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1797491287260699 https://mahifx.slack.com/archives/C08T42TMKU3/p1797923315790089

### vix-russell-test-hedging — VIX and Russell futures test hedging (price precision at Jump)
status: open · since: 2026-12-18 · last: 2026-12-21
State: 12-18 Princess/Hadeel test-traded VIX and Russell futures (tag 222). VIX hedges hit price-increment rejections (21.249 rejected, 21.25 accepted): Jump needs 2dp while Amana's MT is 3dp; the hedger fix needs an orders-process restart, due with the weekend restarts. Russell fine. 12-21 Hadeel asked Rory to confirm VIX retest is OK; Rory bounced the CFD hedger 11:35Z to pick up the fix, then turned it off 12:40Z to enter VIX positions.
Next: Rory to confirm the 2dp fix is live and reply to Hadeel's 12-21 retest request; Amana to confirm digits (MT limit orders at 3dp).
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1797587122905089 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797856805937459

### jpxjpy-algo-position — JPXJPY (Nikkei) algo held ~300K position
status: open · since: 2026-12-21 · last: 2026-12-21
State: 12-21 Nikos asked why an algo held about 300K JPXJPY for about an hour. William: Jump NOP was capped at 15M USD; after a 500 fill of a 1316 sell, the NDX short at Jump (~$15.4M) blocked more JPX selling until a client trade cleared it. Nikos asked for a Jump NOP raise: JUMP_CENTROID NOP now 30M USD (confirmed 10:12Z). Nikos also asked for an alert near NOP limit (e.g. 80% utilisation); William is asking internally.
Next: William to report back on an 80% NOP-utilisation alert.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1797839306084339 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797847959073459

### futures-expiry-recs — Futures rolls, expiries and position adjustments
status: open · since: 2026-08-17 · last: 2026-12-21
State: 12-21 Nikos queried Friday-to-Sunday Futures W Book PnL (-755 vs +31): William said new DAXFUT-H was valued in the DAX cash index until the weekend riskReportingCore1 restart, overstating last week's PnL by $786. 12-21 Masri asked for an internal XAUUSD adjustment (IG_Centroid +4000 / CMC_Centroid -4000 at 3650.42); William imported it with the A-book hedgers off. 12-17 Nathan flattened expiring Dec index futures and CrudeOilF7; CrudeOilH7 activated post EOD; 7H index/DX futures 12-14/15. 12-09 Masri's XAUUSD adjustment (IG +3000 / LMAX -3000 at 3753.93) awaited book confirmation.
Next: Mahi to confirm the 12-09 XAUUSD adjustment is superseded or still owed; Mahi to check futures contract rolls are fully remapped at EOD; Daria to confirm CrudeOilG7 is live.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1786993422025149 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797839482333269

### beeks-arp-outage — Amana bridge cut off after the Sat 12-05 patch window (Beeks gateway ARP)
status: open · since: 2026-12-05 · last: 2026-12-20
State: Recurred Sat 12-19 ~11:51Z: a trading-2 reboot lost the static ARP entry and the bridge dropped; Noel re-applied the 5 Dec `ip neigh replace` fix, sessions back 12:38Z; Justin told Amana it was a Beeks fault and an RCA will be requested. 12-20 Liam: Beeks allegedly installed their script Friday evening; he will follow up. Original 12-05 (NOCINT-864802): Beeks LD4 switch fault, sessions blocked 11:59-13:22Z; Beeks took 11h to answer, no alert fired. Open: permanent fix, paging on session loss, weekend watcher, Beeks RCA.
Next: Liam to follow up Beeks (NOCINT-864802) on why the script did not persist; name a weekend watcher; send Amana the RCA once Beeks gives the cause.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796473158294739 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797682092930079 https://mahifx.slack.com/archives/C08T42TMKU3/p1797797128842419

### hedger-offhours-rejects — Hedger sending orders outside session hours
status: open · since: 2026-11-13 · last: 2026-12-20
State: 12-18 Rory set executionDisabledTimetable 22:00-22:05 UTC daily (not Sunday) and bounced the FX hedgers. 12-18 22:06Z post-close the hedgers sent USDCHF and NDXUSD orders, rejected out of session (login 555); Rory turned off hybridHedgerBFX1 and the SI indices hedgers; Daria confirmed them back 12-20. 12-02 CHG-2612-B72G (index/futures hedgers pause 06:45-07:45Z) implemented, 5 checks pending; 11-30 SPXUSD rejects to CMC.
Next: Rory to find why hedgers sent orders post-close 12-18; Shyam to verify CHG-2612-B72G and SPX rejects stop; Amana to explain the 19:45 trade; Isaac to re-enable A-book hedger; Nikos to decide G30EUR override; Dev on per-market sessions.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794607758054459 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797631588986919 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797804009620169

### analytics-data-asks — Yield profiles, party IDs and data access
status: open · since: 2026-08-17 · last: 2026-12-16
State: 12-16 internal_cancel_reason in Yield Profiles is now Outcome. 12-10 CMC LPs not visible in yield profiles; Rory shared unfiltered links. 11-09 TRADEVOLUME resets after restart (dev ticket); skew PnL question unanswered. FP fee YTD double counts B_GOLD_CLIENTS_LDN.
Next: Isaac to confirm the FP YTD figure excluding the B_GOLD double count; Nathan to file the TRADEVOLUME ticket and answer on skew PnL.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1786982712342769 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797428022842559

### skew-watch-edits — Automated skew-watch flags on recent pricing edits
status: open · since: 2026-12-09 · last: 2026-12-15
State: 12-15 a 7d skew-watch flag on Isaac's 12-08 reference.externalMarketsSelectors edit: skew counter $0.89/M to $0.83/M, variation $7.23/M to $9.83/M (+36%), no revert condition set. Also flagged 12-10: Daria's signal-parameter edit and Isaac's 12-09 XAUUSD benchmark edit (variation +54%). Replays await a Jenkins launch.
Next: Daria and Isaac to keep or revert each edit, including the 12-08 externalMarketsSelectors one.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1796910950599769 https://mahifx.slack.com/archives/C08T42TMKU3/p1797346413520859

### crypto-hedger-cmc-stops — Crypto hedger rejects at CMC (IoC cancels, size limits)
status: open · since: 2026-12-05 · last: 2026-12-14
State: 12-14 many BTCUSD rejects at CMC; Nikos: only fix is more LPs, accepts longer internalisation. 12-13 DOGUSD IOC hedges of 100k+ rejected since 12-12; Justin reads a CMC DOGE size limit, Amana's NOC asked CMC. 12-11 CMC said small BTC clips in quick succession cause rejections; Rory offered an order-rate cap or larger minimum; Nikos declined a 2000ms retry gap. XBTUSD hedger rejects hit 72% (CMC '58=Execution').
Next: Amana to get CMC's answer on the DOGE size limit and 58=Execution reason; Nikos adding crypto liquidity; decide weekend breach-limit override; Cameron Hughes to delete GCEX-PRIMARY from reference.lists.instrument.custom after clean EOD restarts; onboard B2C2 when asked; Daria's ZD-23543 root cause.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796961239145959 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797236886137459

### crypto-hp-move — 11 cryptos onto Mahi A HP CFDCRY for FIX API clients
status: open · since: 2026-12-11 · last: 2026-12-11
State: 12-11 Princess: Amana plans to move 11 cryptos (AAVE, ADA, AVX, BTC, DOGE, DOT, ETH, LTC, SOL, TRX, XRP) from A CFDCRY to Mahi A HP CFDCRY for FIX API clients. No Mahi reply seen.
Next: Mahi to action or confirm timing with Amana.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796991823556289

### vip-feed — Third (VIP) pricing feed for XAU/XAG, now A_CLIENTS_VIP channel
status: open · since: 2026-10-08 · last: 2026-12-10
State: CLIENT_PRICE_VIP_LDN pricers added 10-08 (CMC only from 10-14). 11-19 Nikos moved a large client onto A_CLIENTS_VIP; 12-10 one swapfree FIX client live on it.
Next: Rory to add the VIP_CLIENTS_CFD session and Dist3 restart; Mahi to adjust depth/spread after Nikos's tuning.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1791457134754879 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796899027439139

### twilight-tz-override — Twilight/roll timetable change, Singapore zone at 9am SGT
status: open · since: 2026-12-10 · last: 2026-12-10
State: 12-10 Nikos found winter twilight (23-00Z) overlapped the Singapore zone (07:00 SGT), still illiquid. Agreed: twilight 23:00Z, Singapore zone from 09:00 SGT; Isaac applies timezone overrides (CHG-2612-WSMG, 12-10); the overnight LR profile now applies all day.
Next: Isaac to confirm the change took effect after the EOD restart.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796892225133409 https://mahifx.slack.com/archives/C08T42TMKU3/p1796902934421369

### cp-39001415-lr — Counterparty LR for a bursty XAUUSD client (39001415)
status: open · since: 2026-11-17 · last: 2026-12-09
State: 12-09 Nikos suspected 39001415 behind a swapfree PnL drop and extended the anti-burst overnight LR profile to NY; Shyam agrees. Nikos thought its LR PnL too low for the 2M-per-5s burst profile; Shyam: protection shows as cancels not LR PnL (since the roll $170.8M XAUUSD sent, $69.7M cancelled); LR can be tightened.
Next: Nikos to say whether to tighten LR settings in the profile; Shyam to confirm the NY extension took effect.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794923308374639 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796792967980209

### swapfree-gold-hedge — Swapfree gold overnight loss: hedge cost vs published price
status: open · since: 2026-12-09 · last: 2026-12-09
State: 12-09 PnL drop alerts on SWAPFREE_CLIENTS_NET (39001415, 8006315). Shyam: the overnight swapfree gold loss (-$2.3k) is hedge cost, not reval: CMC FreeFix gold is fixed at 40c 6-8pm NY while A_SWAPFREE_CLIENTS_FAT prices off CLIENT_PRICE_LDN (~10c): ~$17/M earned vs $53/M cost, about -$35k since October. Options: move FAT to CLIENT_PRICE_ABOOK_LDN and floor the spread, add LMAX as hedge venue, or a separate ~40c overnight feed (Omar).
Next: Nikos/Omar to choose an option; Mahi to implement; Shyam to finish the review of the original evening drop.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1796798355830999 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796846551352849

### aswaqi-book-tag — Separate flow tag/book for another part of Amana's business (ASWAQI)
status: open · since: 2026-12-07 · last: 2026-12-07
State: 12-07 Karen asked for a new book/tag (e.g. ASWAQI) flagging flow from another part of Amana's business, for separate PnL and recs. Rory: possible; if it behaves like B book, risk and hedging stay as the B book workflow. Amana discussing internally.
Next: Amana to decide whether and for which flow.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796639940110589 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796649911442239

### nfp-lr-review — NFP: LR and skew on gold
status: open · since: 2026-11-06 · last: 2026-12-04
State: Recurring: 11-06 NFP $28M volume, LR $0, net skew about -$721. 12-04 NFP: 3 min $87M, LR $977, skew -$1,901 (-$22/M); a network pattern. No result yet.
Next: Rory to run /skew-health-check on XAUUSD for 12-04 and decide whether skew widens/flattens on scheduled releases; confirm LR-off-by-design and CARTER-1000.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1793977507421709 https://mahifx.slack.com/archives/C08T42TMKU3/p1796395302834169

### ndx-price-flip — NDXUSD / NDXFUT price flipping, not publishing; indices/oil moved to A-book pricing market
status: open · since: 2026-11-12 · last: 2026-12-03
State: 12-03 Isaac found NDXUSD unpublished (not on the signal process's pricing market); NDX, DOW, SPX, CL1, CO1 now price off CLIENT_PRICE_ABOOK_LDN with new flow-price-thresh config. 4h backtest: NDX/SPX positive skew PnL, others thin; 24h runs pending.
Next: Isaac to post 24h backtest results; Nathan to report the 11-12 flip root cause; confirm CHG-2612-24X2 ran.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794458187874679 https://mahifx.slack.com/archives/C08T42TMKU3/p1796309096792569

### market-order-brokered — Market orders from the hedger when out of time or client brokered
status: open · since: 2026-11-30 · last: 2026-11-30
State: 11-30 Nikos asked for a market order when the hedging algo runs out of time or a client is brokered; Kate: not currently possible; his follow-up (brokered client only) is unanswered.
Next: Mahi (Kate) to answer Nikos's follow-up.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796022477653479 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796026147597669

### ig-xau-hedging — IG_CENTROID as a metals hedge venue
status: open · since: 2026-11-03 · last: 2026-11-30
State: 11-30 IG cancelled XAGUSD hedge orders and its price went stale; Rory removed IG from XAGUSD A-book hedging and bounced hybridHedger1. IG enabled for A-book XAU hedging 11-05 (temporary max position pending IG NOP/margin). Omar asked about per-LP commission.
Next: Rory to re-enable IG for XAGUSD A-book hedging; Nikos to answer Kate; Daria to answer Omar on LP commission.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1793784345213029 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796050379848259

### cbook-opposite-lps — Opposite C-book exposure across LPs
status: open · since: 2026-11-27 · last: 2026-11-27
State: 11-27 Masri reported opposite C-book positions on different LPs. Isaac will clean up hedging rules (add LPR, simplify index markets); Nikos is closing opposing AEX/IBX/ASX and CMC legs, leaving JUMP on.
Next: Isaac to clean up the indices hedging rules (LPR, markets).
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1795777977973039 https://mahifx.slack.com/archives/C08SYSMP0EB/p1795784088985829

### fx-crosses-async — Async for FX crosses on the A book
status: open · since: 2026-11-26 · last: 2026-11-26
State: 11-26 Nikos asked whether Async for FX crosses (A book) is just directing flow to the A book; Isaac: yes, routing and hedging are set up. Moving a client needs an Amana repoint plus a B-to-A position adjustment. No one moving yet.
Next: Amana to decide whether and when to move clients.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1795693557738829 https://mahifx.slack.com/archives/C08SYSMP0EB/p1795697787990009

### client-tag-passthru — Client login tag for CMC dynamic logins
status: open · since: 2026-09-28 · last: 2026-11-25
State: 11-25 Nikos could not find markouts per tag in Yield Profiles; Isaac: tag 58 is stored as Comment on yieldprofiles only for B_CLIENTS_LDN, not B_FX_CLIENTS_LDN (present in SWAPFREE_CLIENTS_LDN). Amana wants CMC dynamic logins on tag 109 echoed; not returned today. Tag 58 sub-login live for one client since 11-03. 12-14 Nikos asked for execution rules on client subtag (login 8008930, tag 1100329); Rory: only if Amana sends it concatenated as counterparty tag, which hurts yield profiles.
Next: Rory to check concatenation; Mahi to say if tag 109 can be returned; Amana to extend tag 58 to more clients/instruments.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1790602136754039 https://mahifx.slack.com/archives/C08SYSMP0EB/p1795602679174819

### gateway-split — Distribution gateway split (dist3 / HP dist4)
status: open · since: 2026-10-23 · last: 2026-11-25
State: 11-25 Isaac called the instrument split complete and began dropping the gateway throttle from 1/10ms to 1/8ms (aiming 1/5ms or 2/10ms). FX/Metals stay on dist1/HP dist2; rest on dist3/HP dist4. Karen's throttle question unanswered.
Next: Rory to answer Karen; Isaac to remove migrated symbols from dist1/HP dist2 at an EOD restart and keep stepping the throttle down.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1792765304547529 https://mahifx.slack.com/archives/C08T42TMKU3/p1795598397306789

### weekend-reboot-outage — Gateways not relaunching after the weekly reboot (CFD/crypto down 11-21)
status: open · since: 2026-11-21 · last: 2026-11-23
State: 11-21 ~12:00Z CFD/crypto sessions did not reconnect until ~15:20Z. RCA 11-23: after the reboot gateway3/HP4 failed building B_CRYPTO_CLIENTS (Hazelcast HZ-003) and were not relaunched. Options: earlier reboot; hot-hot failover via a second Compass in AWS London.
Next: Nikos to ask Centroid for dedicated AWS connectivity; Engineering to make gateways self-recover; Liam to decide on in-band rollout; Amana to reply on reboot time.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1795277723540489 https://mahifx.slack.com/archives/C08T42TMKU3/p1795430924104739

### fat-rate-limit-rejects — REJECTSYSTEMERROR on the FAT session (150 orders/s limit)
status: watching · since: 2026-12-21 · last: 2026-12-21
State: 12-21 Karen asked about REJECTSYSTEMERROR trades on the FAT session; Isaac: the counterparty exceeded the configured client order rate limit of 150 orders per second. No reply from Amana yet.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1797848869362589 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797849008149059

### friday-hedger-off — Weekly Friday gold B-book hedger switch-off
status: watching · since: 2026-11-06 · last: 2026-12-13
State: 12-13 Ahmad could not enable the gold hedger after the weekend; Nathan: enter a reason and the confirm button enables. Amana turns the gold B-book hedgers off every Friday night.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1793996267458159 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797203423663159

### compass-ui-rollout — New Compass UI rollout (advanced mode, Trade & Price Monitor)
status: closed · since: 2026-12-15 · last: 2026-12-16 · closed: 2026-12-22
State: 12-16 Nikos found Trade & Price Monitor under Operations in advanced mode; resolved.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1797404931575219

### si-var-alert — SI_IDX_BOOK_NET high-VaR emergency alert
status: closed · since: 2026-12-16 · last: 2026-12-16 · closed: 2026-12-21
State: 12-16 Nikos queried a 201k high-VaR alert on SI_IDX_BOOK_NET (SI total only 14.6K); Isaac moved the alert to the Total book, then all SI models.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1797430089452479 https://mahifx.slack.com/archives/C08SYSMP0EB/p1797431098813649

### uk100-leftover — UK100 min/step and small A CFD House leftover
status: closed · since: 2026-12-14 · last: 2026-12-14 · closed: 2026-12-22
State: 12-14 Shyam explained the UK100 leftover (one open client buy from 28 Oct); resolved.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1797282054389729

### subtag-exec-rules — Execution rules keyed on client subtag
status: closed · since: 2026-12-14 · last: 2026-12-14 · closed: 2026-12-22
State: merged into client-tag-passthru.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1797234592821029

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
- 2026-08-23 — XAU/XAG precision reject incident (~20 min)
- 2026-09-04 — First cryptos live (XRP, SOL, XET)
- 2026-09-11 — SI Energies book live
- 2026-09-21 — BTC live
- 2026-09-25 — SI Indices book live
- 2026-10-01 — Seven GCEX cryptos live
- 2026-10-07 — XPT/XPD live
- 2026-10-14 — FX B-book flow live (EURUSD, GBPUSD, USDJPY)
- 2026-12-05 — Beeks gateway ARP fault cut the Amana bridge ~1h40m after patching; Amana nearly switched to backup provider
