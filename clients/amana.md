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
last_catchup: 2026-12-08T08:12:02Z
status: active
---
## Now
Migrating everything onto Mahi in stages; Nikos drives, escalates fast.
12-05: Beeks ARP fault cut the bridge ~1h40m (static workaround lost at 12-12 reboot; RCA owed); crypto hedger stopped twice on CMC IoC timeouts; Amana asks to move maintenance to Sunday.
12-04: NFP gold skew -$22/M (Rory to review).
Open: TRADEVOLUME reset bug, DAXFUT-Z spread, IG NOP/commission, hedger session hours.

## Streams

### crypto-hedger-cmc-stops — Crypto hedger stopping on CMC IoC timeouts
status: open · since: 2026-12-05 · last: 2026-12-07
State: 12-05 hybridHedgerCrypto1 stopped twice (~6h15m total; 10:52Z XBTUSD, 13:37Z XETUSD): CMC_CENTROID acked an IoC then sent no fill/cancel for 180s, tripping the zero-breach hedger. Nothing filled; carried-position P&L net about +$0.4k. 12-07 CMC told Amana it was connectivity drops (10:52-11:00Z, 13:37:13-13:37:54Z); NOC still chasing the cause.
Next: Analytics to check P&L and decide on a write-up; decide a weekend breach-limit override (seventh zero-breach stop fleet-wide, first for Amana); Riordan to confirm CMC's cause.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1796492497086839 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796629501901889?thread_ts=1796491865.770519&cid=C08SYSMP0EB

### maint-window-move — Moving the weekly maintenance window to Sunday
status: open · since: 2026-12-06 · last: 2026-12-07
State: 12-06 Karen asked to move Mahi's weekly maintenance from Sat 11:01-11:59 UTC to Sun 3 PM DXB (11:00 UTC) after two weekend FIX incidents. The Saturday slot was set in Aug to match a former crypto LP's downtime that Amana no longer uses; Noel gave a holding reply and asked for CMC's weekly crypto maintenance time. 12-07 internally Justin's view is that the window should not change; Amana needs better weekend cover and checks instead. James: patch pipeline preps pre-window, installs 11:01-11:04, skips the weekly reboot if already rebooted.
Next: Amana to share CMC's crypto maintenance time; Rory/account team to reply to Karen (internal lean: keep window, improve weekend cover).
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796551291675769 https://mahifx.slack.com/archives/C08T42TMKU3/p1796635874093879

### aswaqi-book-tag — Separate flow tag/book for another part of Amana's business (ASWAQI)
status: open · since: 2026-12-07 · last: 2026-12-07
State: 12-07 Karen asked whether a new book/tag (e.g. ASWAQI) can be created to flag flow from another part of Amana's business, alongside BBOOK, ABOOK and SWAPFREE. Rory: possible; if it behaves like B book, positions, risk and hedging stay as the existing B book workflow. For separate PnL reporting and recs; Amana discussing internally.
Next: Amana to decide whether and for which flow.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796639940110589 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796649911442239

### beeks-arp-outage — Amana bridge cut off after the Sat 12-05 patch window (Beeks gateway ARP)
status: open · since: 2026-12-05 · last: 2026-12-06
State: After the 12-05 11:01-11:59Z patch the bridge could not reach its gateway host for ~1h40m: the Beeks gateway stopped answering ARP (ticket NOCINT-864802). Leonardo's static ARP entry at 13:22Z restored sessions (CHG-2612-9F8V); Nikos was about to switch to a backup provider. The entry is lost at the 12-12 weekly reboot. Amana wants an RCA; Compass checks fine 12-06.
Next: Beeks to fix and explain before 12-12; Justin to update Amana and deliver the RCA.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796473158294739 https://mahifx.slack.com/archives/C08T42TMKU3/p1796474916317529

### futures-expiry-recs — Futures rolls, expiries and position adjustments
status: open · since: 2026-08-17 · last: 2026-12-06
State: 12-06 Mohamad Malkani gave notice that SM7H and NG7G start 12-07, to be activated after EOD. 11-26 11-25 GC6Z/SI6Z settlement flattened by Nathan; BrentOil7H started 11-27. Amana posts expiry/start notices; Mahi zeroes positions at EOD and re-subscribes new contracts.
Next: Mahi to check futures contract rolls are fully remapped at EOD; Daria to confirm CrudeOilG7 is live.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1786993422025149 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796592716370919

### nfp-lr-review — NFP: LR and skew on gold
status: open · since: 2026-11-06 · last: 2026-12-04
State: Recurring: 11-06 NFP B_CLIENTS_LDN had $28M volume with LR $0 and net skew about -$721. 12-04 NFP (Will's value-add-moments): 3 min $87M, LR $977 ($11/M), skew -$1,901 (-$22/M), net Mahi levers -$924; several clients' XAUUSD skew lost through the print, so a network pattern. Rory is lead; no result yet.
Next: Rory to run /skew-health-check on XAUUSD for the 12-04 window and decide whether skew should widen or flatten on scheduled releases; confirm LR-off-by-design question and CARTER-1000.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1793977507421709 https://mahifx.slack.com/archives/C08T42TMKU3/p1796395302834169

### btc-rate-limit-rejects — BTCUSD rate-limit rejects for one account (39000697)
status: open · since: 2026-12-03 · last: 2026-12-03
State: 12-03 PH NOC reported REJECTSYSTEMERROR rejects on BTCUSD for account 39000697. Daria: RATE_LIMIT_EXCEEDED, triggered above 150 orders/s per counterparty; the account spams 0.000001 XBT orders, most filled; it should stay under the limit and send larger orders.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796276651745689 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796277093709449

### ndx-price-flip — NDXUSD / NDXFUT price flipping, not publishing; indices/oil moved to A-book pricing market
status: open · since: 2026-11-12 · last: 2026-12-03
State: 12-03 Isaac found NDXUSD unpublished because it was not on the signal process's pricing market; NDX, DOW, SPX, CL1, CO1 now price off CLIENT_PRICE_ABOOK_LDN with new flow-price-thresh signal config. 4h backtest (12-02, B_CLIENTS_LDN): NDX and SPX clearly positive skew PnL, DOW/CL1/CO1 too thin; 24h runs pending. CHG-2612-24X2 (pricers to 26.4 tip) rescheduled 12-04. 11-12 NDXUSD flip root cause never reported.
Next: Isaac to post 24h backtest results; Nathan to report the 11-12 flip root cause; confirm CHG-2612-24X2 ran.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794458187874679 https://mahifx.slack.com/archives/C08T42TMKU3/p1796309096792569

### hedger-offhours-rejects — Hedger sending orders outside session hours
status: open · since: 2026-11-13 · last: 2026-12-02
State: 12-02 CHG-2612-B72G (index/futures hedgers pause in the US break, 06:45-07:45Z) implemented, 5 checks pending. 11-30 SPXUSD out-of-session rejects (acct 555 to CMC); Shyam toggled the Indices hedger and asked if to disable it 17:00-18:00 NY. 11-27 out-of-session XAUUSD trade (acct 8011508); A-book hedger off as stopgap; Amana to explain the 19:45 trade. 11-26 D30/G30 orders hit CMC's 02:00-02:15Z break; G30EUR override offered, per-market override raised with Dev.
Next: Shyam to verify CHG-2612-B72G and SPX rejects stop; Amana to explain the 19:45 trade; Isaac to re-enable A-book hedger; Nikos to decide G30EUR override; Dev on per-market sessions; Daria on roll hold-back.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794607758054459 https://mahifx.slack.com/archives/C08T42TMKU3/p1796192514966119

### market-order-brokered — Market orders from the hedger when out of time or client brokered
status: open · since: 2026-11-30 · last: 2026-11-30
State: 11-30 Nikos asked whether Mahi can execute with a market order when the hedging algo runs out of time or a client is brokered; Kate says not currently possible; Nikos then asked if only for a brokered client (no answer yet).
Next: Mahi (Kate) to answer Nikos's follow-up.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796022477653479 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796026147597669

### cp-39001415-lr — Counterparty LR for a bursty XAUUSD client (39001415)
status: open · since: 2026-11-17 · last: 2026-11-30
State: 11-30 Shyam created the "39001415 - Roll & Twilight" LR profile (default values, not binding) for Nikos to edit; LR gives worse fills up to the cap, not rejects. 11-17 Rory offered burst options A (1M then 125k/500ms) or B (2M then 2M/10s, recommended; Will notes B degrades execution).
Next: Nikos to set the roll/twilight profile values.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794923308374639 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796018377997599

### ig-xau-hedging — IG_CENTROID as a metals hedge venue
status: open · since: 2026-11-03 · last: 2026-11-30
State: 11-30 IG cancelled XAGUSD hedge orders and its price went stale (Amana: IG network disruption); Rory removed IG from XAGUSD A-book hedging and bounced hybridHedger1. IG enabled for A-book XAU hedging 11-05 (temporary max position pending IG NOP/margin). 11-16 Nikos asked to enable IG for XAGUSD aggregation; Kate's hedging-or-pricing question unanswered. Omar asked if per-LP commission can feed aggregation.
Next: Rory to re-enable IG for XAGUSD A-book hedging; Nikos to answer Kate; Daria to answer Omar on LP commission.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1793784345213029 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796050379848259

### cbook-opposite-lps — Opposite C-book exposure across LPs
status: open · since: 2026-11-27 · last: 2026-11-27
State: 11-27 Masri reported opposite C-book positions on different LPs (AUDUSD, AUS200, F40EUR, JP225, N25EUR, USDJPY). Isaac, after talking with Nikos, will clean up the hedging rules to add LPR and simplify the index markets. Nikos is closing opposing AEX/IBX/ASX and CMC legs, leaving only JUMP on.
Next: Isaac to clean up the indices hedging rules (LPR, markets).
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1795777977973039 https://mahifx.slack.com/archives/C08SYSMP0EB/p1795784088985829

### fx-crosses-async — Async for FX crosses on the A book
status: open · since: 2026-11-26 · last: 2026-11-26
State: 11-26 Nikos asked whether turning on Async for FX crosses (A book) is just a matter of directing flow to the A book; Isaac said yes, routing and hedging are set up and testing is optional. Moving a client needs an Amana repoint plus pre-repoint positions for Mahi to adjust B into A. Nikos: no one moving yet.
Next: Amana to decide whether and when to move clients.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1795693557738829 https://mahifx.slack.com/archives/C08SYSMP0EB/p1795697787990009

### client-tag-passthru — Client login tag for CMC dynamic logins
status: open · since: 2026-09-28 · last: 2026-11-25
State: 11-25 Nikos could not find markouts per tag in Yield Profiles; Isaac: the tag 58 value is stored in Pulse as Comment on yieldprofiles, but only on B_CLIENTS_LDN (the pre-risk-split order), not carried to B_FX_CLIENTS_LDN, though present in SWAPFREE_CLIENTS_LDN. Amana wants to send CMC dynamic logins on tag 109 for Mahi to consume and echo; execution reports do not return 109 today. Tag 58 sub-login live for one client since 11-03.
Next: Mahi to say whether tag 109 (or 90017) can be consumed and returned; Amana to extend tag 58 to more clients/instruments.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1790602136754039 https://mahifx.slack.com/archives/C08SYSMP0EB/p1795602679174819

### gateway-split — Distribution gateway split (dist3 / HP dist4)
status: open · since: 2026-10-23 · last: 2026-11-25
State: 11-25 Isaac called the instrument split complete and began dropping the gateway throttle from 1/10ms to 1/8ms, aiming for 1/5ms or 2/10ms. FX/Metals stay on dist1/HP dist2; the rest moved to dist3/HP dist4 (11-11). Karen's question on removing a throttle unanswered.
Next: Rory to answer Karen; Isaac to remove migrated symbols from dist1/HP dist2 at an EOD restart and keep stepping the throttle down.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1792765304547529 https://mahifx.slack.com/archives/C08T42TMKU3/p1795598397306789

### delay-rule-client — Removing a lone client from the 500 ms delay rule
status: open · since: 2026-11-24 · last: 2026-11-24
State: 11-24 Masri could not remove a client from the 500 ms delay because he is the only client on that rule; Nikos then put the client on another profile (08:06 UTC). No Mahi reply yet.
Next: Mahi to advise how to empty/remove the rule.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1795506928637669 https://mahifx.slack.com/archives/C08SYSMP0EB/p1795507614464439

### weekend-reboot-outage — Gateways not relaunching after the weekly reboot (CFD/crypto down 11-21)
status: open · since: 2026-11-21 · last: 2026-11-23
State: 11-21 ~12:00Z CFD/crypto sessions did not reconnect until ~15:20Z. 11-23 RCA: after the reboot gateway3/HP4 failed building B_CRYPTO_CLIENTS (Hazelcast HZ-003) and were not relaunched. Daria offered moving the reboot before Sunday checks. Hot-hot failover option: second Compass in AWS London needing a dedicated Centroid AWS link (Liam drafted the ask). See maint-window-move, beeks-arp-outage.
Next: Nikos to ask Centroid for dedicated AWS connectivity; Engineering to make gateways self-recover; Liam to decide on in-band rollout; Amana to reply on reboot time; David to raise weekend support.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1795277723540489 https://mahifx.slack.com/archives/C08T42TMKU3/p1795430924104739

### vip-feed — Third (VIP) pricing feed for XAU/XAG, now A_CLIENTS_VIP channel
status: open · since: 2026-10-08 · last: 2026-11-20
State: CLIENT_PRICE_VIP_LDN pricers added 10-08 (CMC only from 10-14). 11-19 Nikos moved a large client onto A_CLIENTS_VIP (shares the VIP feed; riskSplitting set). 11-20 feed rounding to 9c fixed by Isaac.
Next: Rory to add the VIP_CLIENTS_CFD session and Dist3 restart; Mahi to adjust depth/spread after Nikos's tuning.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1791457134754879 https://mahifx.slack.com/archives/C08T42TMKU3/p1795084157976699

### last-look-tuning — Last look and TP slippage
status: open · since: 2026-08-20 · last: 2026-11-20
State: 11-20 a client's EURUSD fill took 500ms (arber rule last look). Nikos wants last look cut from 50ms to 25ms then 10-15ms.
Next: Nathan to confirm minimum last-look setting; William to raise the VWAP price-generation issue internally.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1787200767810479 https://mahifx.slack.com/archives/C08SYSMP0EB/p1795190587378189

### si-books — SI energies and SI indices books
status: open · since: 2026-08-17 · last: 2026-11-18
State: SI PnL went blank repeatedly; fix MahiMain#1203 deployed 10-29. 11-18 SI net book PnL stuck from the morning, believed due to a new oil futures contract; Rory bounced riskReportingCore1.
Next: confirm indices PnL shows at Monday's open and the riskReportingCore log shows the Graphite last-mids load line.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1786981181951769 https://mahifx.slack.com/archives/C08T42TMKU3/p1795014015075649

### gold-hedger-params — Gold B-book hedge/unhedge parameters
status: open · since: 2026-11-18 · last: 2026-11-18
State: 11-18 Masri asked why gold B-book hedging and unhedging felt slow. Rory: hedging starts above 15M USD XAU notional and immediately above about 18M; unhedging starts once LP exposure exceeds client exposure, straight away if bigger by roughly 100-160 oz (moves with volatility), else after 5 minutes of staying bigger.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1795012985651829 https://mahifx.slack.com/archives/C08SYSMP0EB/p1795016416372829

### fx-hedge-pool-nop — FX exotic hedging pool, NOP and hedger stalls
status: open · since: 2026-11-10 · last: 2026-11-13
State: 11-10 USDTRY A-book hedger blocked (CMC too wide); LMAX for all FX with 5M NOP on MXN and TRY agreed and actioned. 11-13 residual TRY/MXN exposure: A-book hedger clips 50k USD with 50k minimum, so VaR fired but sent no order.
Next: Mahi to decide whether to lower the 50k clip/minimum on USDTRY/USDMXN and finish explaining normal quantity to Nikos; Isaac to add the max-spread alert; Mahi to confirm LMAX NOP limits for exotics once Omar hears back.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794312795036509 https://mahifx.slack.com/archives/C08SYSMP0EB/p1794546126185519

### spread-widening-check — Is the illiquid-hours spread widening still enabled?
status: open · since: 2026-11-11 · last: 2026-11-11
State: 11-11 Nikos asked Mahi to investigate spread widening during illiquid hours back in August. He knows it is an algo feature protecting against arbers on sudden moves but does not remember whether it is still enabled or whether the maximum widening was reduced.
Next: Rory to check the current widening feature and its max-spread cap and reply to Nikos.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794384286346449 https://mahifx.slack.com/archives/C08SYSMP0EB/p1794384343189959

### xpt-xpd-exposure — XPT/XPD A-book exposure stuck (hedger blocked)
status: open · since: 2026-11-11 · last: 2026-11-11
State: 11-11 Masri flagged XPD/XPT A House exposure. Rory: built up since pricing moved to Jump-only 10-07, as Jump's spread (about 2.4 XPT, 6.7 XPD) exceeded the hedger's max distance from mid. Cleared 10:42 UTC after fixes and restarts; Rory set a separate XPD/XPT hedging profile. Nikos's why-stuck question unanswered.
Next: Rory to answer Nikos's last question and add alerting for a persistently blocked hedger; further hedger-rule review.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794385645413669 https://mahifx.slack.com/archives/C08SYSMP0EB/p1794400320702809

### dax-spread-vs-cmc — DAXFUT-Z spread wider than CMC
status: open · since: 2026-11-10 · last: 2026-11-10
State: On 11-10 Nikos said CMC is the main LP for DAX futures but Mahi's client spread does not follow CMC; Rory saw a different comparison on his side; Nikos posted a Light-vs-CMC spread comparison (Mahi significantly wider) and asked Mahi to act as clients complain.
Next: Rory to investigate the DAXFUT-Z spread config against CMC and reply.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794297408817199 https://mahifx.slack.com/archives/C08SYSMP0EB/p1794297567238929

### fx-bbook-roll-pnl — FX B-book PnL differs Friday close vs Sunday roll
status: open · since: 2026-11-09 · last: 2026-11-09
State: Nikos noted FX B-book at -28.9K from Friday close vs -17.4K at the Sunday 11-08 roll. Rory: Friday close is correct; the Saturday server restart reloaded weekend prices from Friday's average instead of the close, shifting the book about -11.5k on paper and so the roll figure. Raised internally for review.
Next: Mahi to decide whether to fix weekend price reload after restart and update Nikos.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794238430106659 https://mahifx.slack.com/archives/C08SYSMP0EB/p1794240841128049

### ibxeur-precision — IBXEUR rejections at Jump (1dp prices)
status: open · since: 2026-11-09 · last: 2026-11-09
State: 11-09 IBXEUR rejections (E35EUR first reported); Rory: fills at JUMP_CENTROID, which accepts only 1dp prices. Rory agreed to change the config (min/step size 1) by EOD.
Next: Rory to confirm the IBXEUR precision change was applied.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794228473570299 https://mahifx.slack.com/archives/C08SYSMP0EB/p1794233939269029

### analytics-data-asks — Yield profiles, party IDs and data access
status: open · since: 2026-08-17 · last: 2026-11-09
State: 11-09 Nikos found TRADEVOLUME in riskreportingmetrics resetting after a restart; Nathan: no volume lost, gave workaround queries, creating a dev ticket; skew PnL (PRICINGBENCHMARKMIDLIFETIMEPNL) same-issue question unanswered. FP fee YTD: B_GOLD_CLIENTS_LDN double counts B_CLIENTS_LDN.
Next: Isaac to confirm the FP YTD figure excluding the B_GOLD double count; Nathan to file the TRADEVOLUME ticket and answer on skew PnL.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1786982712342769 https://mahifx.slack.com/archives/C08SYSMP0EB/p1794221465833699

### crude-futures-pricing — Crude oil futures price missing from CMC, switch to IG
status: watching · since: 2026-12-02 · last: 2026-12-04
State: 12-04 Hadeel: IG now prices all energies as a CMC backup. 12-02 CMC gave no crude/Brent prices; Brent moved to IG and returned; IG crude showed no ticks (Amana says IG maps to EN.D.CL.FN3B.IP / FN3C.IP). Rory reviewed config and bounced starfishFilePersister for CL/NG; Kate promised findings.
Next: Mahi (Kate/Rory) to send the mapping findings; Cameron Hughes to check the symbol mapping.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796212034431629 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796379483435759

### hedger-swapfree1-down — hybridHedgerSwapfree1 down (PagerDuty)
status: watching · since: 2026-12-02 · last: 2026-12-02
State: 12-02 16:15 UTC PagerDuty flagged hybridHedgerSwapfree1 down; Isaac restarted it. No confirmation yet that it is healthy.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1796228118788049 https://mahifx.slack.com/archives/C08T42TMKU3/p1796228132903929

### friday-hedger-off — Weekly Friday gold B-book hedger switch-off
status: watching · since: 2026-11-06 · last: 2026-11-22
State: 11-22 Daria updated the expected-status alert for the weekend-off gold hedgers. Amana turns the gold B-book hedgers off every Friday night.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1793996267458159 https://mahifx.slack.com/archives/C08SYSMP0EB/p1795360163943539

### dashboard-releases — Dashboard deploys and fixes
status: watching · since: 2026-08-26 · last: 2026-11-08
State: Mahi ships dashboard-only releases to Amana PROD roughly weekly; NOC checks clean through 11-22.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1787731205446379 https://mahifx.slack.com/archives/C08SYSMP0EB/p1794175624367319

### ng-depth-feed — Natgas client depth (TOB only) on the light feed
status: watching · since: 2026-11-06 · last: 2026-11-06
State: Downgraded to watching (no activity since 11-06). 11-06 Karen and Hadeel reported NGXUSD and NG futures reaching Centroid as top of book only, though Mahi pricing shows full depth. Fix CHG-2611-JMEA (full client depth) was set for Sat 11-07 11:25-11:59 UTC; no client confirmation seen.
Next: Amana (Karen/Hadeel) to confirm depth now arrives; Rory to confirm the change went through.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1793972045779729 https://mahifx.slack.com/archives/C08SYSMP0EB/p1793981700994789

### manual-intervention — Manual risk transfers and desk processes
status: watching · since: 2026-11-04 · last: 2026-11-05
State: Downgraded to watching (no activity since 11-05). 11-04 SI energies (CL) swung +20k to -90k; Mahi manual risk transfer saved about $177k. 11-05 Nikos wants a defined manual-intervention process; Isaac and Will plan a protocol and runbooks; no news calendar.
Next: Isaac to send Nikos the energies VaR and saving; Mahi to draft the manual intervention protocol with Nikos.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1793811329971989 https://mahifx.slack.com/archives/C08T42TMKU3/p1793865062079869

### min-size-rejects — Below-minimum reject storms after quantity-rule changes
status: watching · since: 2026-11-01 · last: 2026-11-04
State: Downgraded to watching (no activity since 11-04). 11-03 CMC crypto rejects (BTCUSD rule 0.001 vs CMC 0.005), Nathan reverted; 11-01 1,498 AVAXUSD 0.01 orders rejected by GCEX, crypto hedge book switched off (~6k VaR unhedged).
Next: Amana to get CMC's real crypto minimums; Isaac to fix the 10-30 rule and confirm the crypto hedge book is back ON.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1793513045608259 https://mahifx.slack.com/archives/C08SYSMP0EB/p1793747127837329

### crypto-rollout — Crypto go-live and hedging
status: watching · since: 2026-08-17 · last: 2026-11-04
State: Downgraded to watching (see crypto-hedger-cmc-stops for recent issues). First cryptos live 09-04, BTC 09-21, GCEX coins 10-01; risk committee stopped GCEX 10-21; crypto hedging and pricing moved to CMC_CENTROID by 11-04. B2C2 later.
Next: Cameron Hughes to delete GCEX-PRIMARY from reference.lists.instrument.custom after clean EOD restarts; onboard B2C2 when asked; Daria's ZD-23543 root cause.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1793513045608259 https://mahifx.slack.com/archives/C08T42TMKU3/p1793813241969279

### dowusd-continuity-gap — DOWUSD price gap and continuity-pool failover
status: watching · since: 2026-10-30 · last: 2026-11-02
State: Downgraded to watching (no activity since 11-02; continuity-pool LP matching question unanswered). 10-30 2s DOWUSD gap from a Mahi restart (continuity pool at failover; Kate fixed exclusions). 11-02 Nikos: continuity-pool LPs must match the main LP for CFDs.
Next: Mahi to answer Nikos on continuity-pool LP matching per CFD; dev to root-cause the restart gap.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1793346104217759 https://mahifx.slack.com/archives/C08SYSMP0EB/p1793602301837479

### fx-metals-rollout — FX B-book and XPT/XPD go-lives
status: watching · since: 2026-09-25 · last: 2026-11-02
State: Downgraded to watching (no activity since 11-02; go-lives done). 11-02 USDMXN flow moved onto Mahi; MXN to SI 11-05. FX B-book live 10-14 (USD majors, no hedger by Amana's choice); 10-19 FX execution aggregation enabled.
Next: Rory to clarify the all-FX hedger execution config with Nikos; confirm FX qty config and spread aggregation.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1790335963373189 https://mahifx.slack.com/archives/C08SYSMP0EB/p1793632582556009

### hp-indices-energies — Indices and energies onto Mahi_A_HP
status: watching · since: 2026-10-20 · last: 2026-10-29
State: Watching (no activity since 10-29). Indices and energies live on Mahi_A_HP from 10-20, then min/increment problems (NDX futures, SPXUSD, E35EUR) and D30 out-of-session orders from hybridHedgerIndicesSI1.
Next: Mahi to apply Hadeel's 10-26 indices Min/Step sheet and answer Nikos on market-closed trading; Amana to answer Shyam on disabling hybridHedgerIndicesSI1 17:00-18:00 NY and say whether NDX futures need 0.01.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1792497820771659 https://mahifx.slack.com/archives/C08SYSMP0EB/p1793285687915249

### pricing-load-latency — Pricing model load and latency
status: watching · since: 2026-08-20 · last: 2026-10-28
State: Watching (no activity since 10-28). 219 instruments on CLIENT_PRICE_LDN caused an XAU/XAG gap 08-20; 10-23 unannounced 10ms A_CLIENTS throttle; 10-28 Karen asked for a Centroid tick capture.
Next: William to remove the 10ms A_CLIENTS throttle and explain the 40ms gap; Isaac to run the Centroid capture for Karen; Isaac to complete the instrument reduction on CLIENT_PRICE_LDN.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1787240208405969 https://mahifx.slack.com/archives/C08SYSMP0EB/p1793198412378569

### hp-gateway-precision — High-precision (HP2) gateway and quantity precision
status: watching · since: 2026-08-13 · last: 2026-10-23
State: Quiet since 10-23. HP2 gateway (8dp) live after 08-18; 08-23 XAU/XAG increment mismatch rejected ~120k orders.
Next: Amana to fix HP vs non-HP account routing; Mahi dev to fix the 1e-8 over-fill, confirm quantityDefinition fix is live, send Nikos the RCA response.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1786632001568829 https://mahifx.slack.com/archives/C08SYSMP0EB/p1792769478527769

### outage-rcas — Outages with written RCAs
status: watching · since: 2026-09-05 · last: 2026-10-16
State: Quiet since 10-16. 09-05 weekend crypto outage; 10-14 CMC froze SPX/NDX 16 min; 10-16 17 XAUUSD fills force-cancelled. 11-21: see weekend-reboot-outage.
Next: Mahi to raise the user-create/CEP-core engineering ticket; Mahi to decide on non-CMC NDXUSD hedge routing.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1788769386806729 https://mahifx.slack.com/archives/C08T42TMKU3/p1792168920916789

### hedger-execution — Hedger partial-fill crashes and swapfree sizing
status: closed · since: 2026-08-18 · last: 2026-09-28 · closed: 2026-11-30
State: No activity since 09-28; assumed resolved (crash fixed 08-23; rules re-tuned 09-28).
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1787084603512219 https://mahifx.slack.com/archives/C08SYSMP0EB/p1790584111487529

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
