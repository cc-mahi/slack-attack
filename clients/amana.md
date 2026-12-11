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
last_catchup: 2026-12-11T08:12:22Z
status: active
---
## Now
Migrating everything onto Mahi in stages; Nikos drives, escalates fast.
12-11 XBTUSD hedge rejects at CMC hit 72% (CMC cancelling limit IoCs, no throttling on Amana's side); Nikos adding crypto liquidity. 12-10 twilight/Singapore timetable change (needs EOD restart); maintenance window stays Sat 3-4pm DXB.
12-09 swapfree gold hedge cost vs published spread (options pending with Nikos); LR on 39001415 questioned. 12-12 reboot will drop the Beeks ARP workaround.
Open: TRADEVOLUME reset bug, IG NOP/commission, hedger session hours, skew-watch keep/revert calls.

## Streams

### crypto-hedger-cmc-stops — Crypto hedger stopping on CMC IoC timeouts
status: open · since: 2026-12-05 · last: 2026-12-11
State: 12-11 XBTUSD hedger rejects climbed from 30% (12-08) to 72%; CMC is cancelling Mahi's limit IoCs with only '58=Execution' as reason. NOC sees normal limit rejections, found no Centroid throttling (07:17Z). Daria: CMC executes at prices different from those published (hidden liquidity cut); the rising price meant no loss. Nikos: CMC crypto is weak, more liquidity coming; Muhammad asked which other crypto LPs exist (hedger is CMC-only, GCEX prices received). 12-05 hybridHedgerCrypto1 stopped twice (~6h15m) on CMC IoC timeouts; 12-07 CMC blamed connectivity drops.
Next: Nikos to ask CMC what '58=Execution' means and add crypto liquidity (GCEX hedging?); decide weekend breach-limit override and P&L write-up; Riordan to confirm CMC's cause.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796961239145959 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796968624413159

### vip-feed — Third (VIP) pricing feed for XAU/XAG, now A_CLIENTS_VIP channel
status: open · since: 2026-10-08 · last: 2026-12-10
State: CLIENT_PRICE_VIP_LDN pricers added 10-08 (CMC only from 10-14). 11-19 Nikos moved a large client onto A_CLIENTS_VIP. 11-20 rounding to 9c fixed. 12-10 Princess: one swapfree FIX client goes live on the VIP feed (see swapfree-gold-hedge).
Next: Rory to add the VIP_CLIENTS_CFD session and Dist3 restart; Mahi to adjust depth/spread after Nikos's tuning.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1791457134754879 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796899027439139

### analytics-data-asks — Yield profiles, party IDs and data access
status: open · since: 2026-08-17 · last: 2026-12-10
State: 12-10 Nikos could not see LPs / external yield profiles for CMC execution: Yield Profiles opened from Price Forensics pre-populates a Party (B CFD Clients); Rory shared an unfiltered link and a CMC_CENTROID series link. Nikos also could not pick XAUUSD for the FAT-feed spread config (shows signal proxy), Justin looking. 11-09 TRADEVOLUME in riskreportingmetrics resets after restart (Nathan: no volume lost, dev ticket); skew PnL same-issue question unanswered. FP fee YTD: B_GOLD_CLIENTS_LDN double counts B_CLIENTS_LDN.
Next: Isaac to confirm the FP YTD figure excluding the B_GOLD double count; Nathan to file the TRADEVOLUME ticket and answer on skew PnL.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1786982712342769 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796910150180359

### twilight-tz-override — Twilight/roll timetable change, Singapore zone at 9am SGT
status: open · since: 2026-12-10 · last: 2026-12-10
State: 12-10 Nikos found winter twilight (23-00Z) overlapped the Singapore zone (07:00 SGT) and 7am SGT is still illiquid. Agreed timetable: twilight 23:00Z, Singapore zone from 09:00 SGT (01:00Z); Isaac applies trading-timezone overrides (CHG-2612-WSMG, 22:00-22:30Z 12-10, gateway/pricer/hedger restarts, client notice flagged). Nikos notes the overnight LR profile now applies all day; there is no separate twilight/roll LR profile.
Next: Isaac to confirm the change took effect after the EOD restart.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796892225133409 https://mahifx.slack.com/archives/C08T42TMKU3/p1796902934421369

### skew-watch-edits — Automated skew-watch flags on recent pricing edits
status: open · since: 2026-12-09 · last: 2026-12-10
State: The change-verification routine flagged three edits in #internal-amana on 12-10: Daria's 12-10 signal-parameter edit on XAUUSD/XAGUSD/NDXUSD/SPXUSD/XBTUSD/XETUSD (spread and variation fell; 6h skew XAUUSD $0.87/M to $1.06/M; SPX too thin to read); Isaac's 12-09 XAUUSD benchmark/reference-market edit (variation +54%, skew $0.81/M to $0.67/M, volume up 68%); Isaac's 12-03 move of indices/oil spread market to CLIENT_PRICE_ABOOK_LDN (availability 72.6% to 67.0%). Market moves could explain each. Replays await a Jenkins launch.
Next: Daria and Isaac to keep or revert each edit.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1796910950599769 https://mahifx.slack.com/archives/C08T42TMKU3/p1796910950266209

### futures-expiry-recs — Futures rolls, expiries and position adjustments
status: open · since: 2026-08-17 · last: 2026-12-09
State: 12-09 Masri asked for an internal position adjustment on XAUUSD (IG_Centroid +3000 / LMAX_Centroid -3000 at 3753.93); Nikos asked him to confirm book and instrument. 12-06 Mohamad Malkani gave notice that SM7H and NG7G start 12-07, to be activated after EOD. 11-25 GC6Z/SI6Z settlement flattened; BrentOil7H started 11-27. Amana posts expiry/start notices; Mahi zeroes positions at EOD and re-subscribes new contracts.
Next: Mahi to action the 12-09 XAUUSD adjustment once Amana confirms the book; Mahi to check futures contract rolls are fully remapped at EOD; Daria to confirm CrudeOilG7 is live.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1786993422025149 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796799893952749

### cp-39001415-lr — Counterparty LR for a bursty XAUUSD client (39001415)
status: open · since: 2026-11-17 · last: 2026-12-09
State: 12-09 evening Nikos suspected 39001415 behind a swapfree PnL drop and extended the anti-burst overnight LR profile to NY himself; Shyam agrees it contributed. 12-09 Nikos said LR PnL for 39001415 looked too low and he expected a 2M-per-5s burst profile applied (he had set 10s, dropped to 5s, and shortened the window for client experience). Shyam: profile is applying; since the roll the account sent $170.8M XAUUSD, $101.1M filled, $69.7M cancelled, ~$38M of those by LR. Limit IoC orders get rejected, not filled worse, so protection shows as cancels not LR PnL; LR can be tightened. 11-17 burst option B (2M then 2M/10s) recommended over A (1M then 125k/500ms); Will notes B degrades execution.
Next: Nikos to say whether to tighten LR settings in the profile; Shyam to confirm the NY extension took effect.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794923308374639 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796792967980209

### swapfree-gold-hedge — Swapfree gold overnight loss: hedge cost vs published price
status: open · since: 2026-12-09 · last: 2026-12-09
State: 12-09 evening PnLDropAlerts on SWAPFREE_CLIENTS_NET (-4.7k/4min, then -11.6k/8min around FOMC; VaR shot to 100K); Shyam: large client volumes, 39001415 and 8006315 contributing, Nikos unsure it is the main cause; PnL back near neutral. 12-09 VIP feed swapfree test: first XAU trade brokered, then scoped to the swapfree workflow and sent to CMC free. Overnight swapfree gold loss (-$2.3k) raised by Nikos. Shyam: hedge cost, not reval. CMC FreeFix gold (only swapfree hedge venue) is fixed at 40c 6-8pm New York after the reopen, but A_SWAPFREE_CLIENTS_FAT prices off CLIENT_PRICE_LDN (~10c, follows LMAX), so about $17/M earned vs $53/M hedge cost; about -$35k since October. Options: move the FAT channel to CLIENT_PRICE_ABOOK_LDN, floor gold spread to CMC in that window (widens all FAT channels), or add LMAX as swapfree hedge venue (~$13/M). Omar proposes a separate feed/hedger for FIX API clients at ~40c overnight.
Next: Nikos/Omar to choose an option; Mahi to implement; Shyam to finish the review of the original evening drop.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1796798355830999 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796846551352849

### beeks-arp-outage — Amana bridge cut off after the Sat 12-05 patch window (Beeks gateway ARP)
status: open · since: 2026-12-05 · last: 2026-12-08
State: Sat 12-05 11:22Z a Beeks LD4 switch stopped routing for some servers incl. amana-ln-trading-2 (Rostro and TOA hit too); sessions blocked 11:59-13:22Z until Leo's manual static ARP workaround (ticket NOCINT-864802, CHG-2612-9F8V). Beeks took 11h to answer the P1, confirmed the fault is theirs, no permanent fix; no alert fired, Amana told Mahi. 12-08 Isaac posted actions and logged the RCA in MahiProduct; the workaround is lost at the 12-12 11:45 reboot, so Liam must make it survive or skip the reboot. Open: paging on session loss, someone watching Sat 11:00-12:30, Beeks RCA and formal complaint, phone line to Beeks (RingCentral quote).
Next: Liam to decide on persistent workaround before 12-12; name a weekend watcher; Rory to reply to Karen and send Amana the RCA once Beeks gives the cause.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796473158294739 https://mahifx.slack.com/archives/C08T42TMKU3/p1796732387311329

### aswaqi-book-tag — Separate flow tag/book for another part of Amana's business (ASWAQI)
status: open · since: 2026-12-07 · last: 2026-12-07
State: 12-07 Karen asked whether a new book/tag (e.g. ASWAQI) can be created to flag flow from another part of Amana's business, alongside BBOOK, ABOOK and SWAPFREE. Rory: possible; if it behaves like B book, positions, risk and hedging stay as the existing B book workflow. For separate PnL reporting and recs; Amana discussing internally.
Next: Amana to decide whether and for which flow.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796639940110589 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796649911442239

### nfp-lr-review — NFP: LR and skew on gold
status: open · since: 2026-11-06 · last: 2026-12-04
State: Recurring: 11-06 NFP B_CLIENTS_LDN had $28M volume with LR $0 and net skew about -$721. 12-04 NFP (Will's value-add-moments): 3 min $87M, LR $977 ($11/M), skew -$1,901 (-$22/M), net Mahi levers -$924; several clients' XAUUSD skew lost through the print, so a network pattern. Rory is lead; no result yet.
Next: Rory to run /skew-health-check on XAUUSD for the 12-04 window and decide whether skew should widen or flatten on scheduled releases; confirm LR-off-by-design question and CARTER-1000.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1793977507421709 https://mahifx.slack.com/archives/C08T42TMKU3/p1796395302834169

### ndx-price-flip — NDXUSD / NDXFUT price flipping, not publishing; indices/oil moved to A-book pricing market
status: open · since: 2026-11-12 · last: 2026-12-03
State: 12-03 Isaac found NDXUSD unpublished because it was not on the signal process's pricing market; NDX, DOW, SPX, CL1, CO1 now price off CLIENT_PRICE_ABOOK_LDN with new flow-price-thresh signal config. 4h backtest (12-02, B_CLIENTS_LDN): NDX and SPX clearly positive skew PnL, DOW/CL1/CO1 too thin; 24h runs pending. CHG-2612-24X2 (pricers to 26.4 tip) rescheduled 12-04. 11-12 NDXUSD flip root cause never reported.
Next: Isaac to post 24h backtest results; Nathan to report the 11-12 flip root cause; confirm CHG-2612-24X2 ran.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794458187874679 https://mahifx.slack.com/archives/C08T42TMKU3/p1796309096792569

### hedger-offhours-rejects — Hedger sending orders outside session hours
status: open · since: 2026-11-13 · last: 2026-12-02
State: 12-02 CHG-2612-B72G (index/futures hedgers pause in the US break, 06:45-07:45Z) implemented, 5 checks pending. 11-30 SPXUSD out-of-session rejects (acct 555 to CMC); Shyam toggled the Indices hedger and asked if to disable it 17:00-18:00 NY. 11-27 out-of-session XAUUSD trade (acct 8011508); A-book hedger off as stopgap. 11-26 D30/G30 orders hit CMC's 02:00-02:15Z break; G30EUR override offered, per-market override with Dev.
Next: Shyam to verify CHG-2612-B72G and SPX rejects stop; Amana to explain the 19:45 trade; Isaac to re-enable A-book hedger; Nikos to decide G30EUR override; Dev on per-market sessions; Daria on roll hold-back.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794607758054459 https://mahifx.slack.com/archives/C08T42TMKU3/p1796192514966119

### market-order-brokered — Market orders from the hedger when out of time or client brokered
status: open · since: 2026-11-30 · last: 2026-11-30
State: 11-30 Nikos asked whether Mahi can execute with a market order when the hedging algo runs out of time or a client is brokered; Kate says not currently possible; Nikos then asked if only for a brokered client (no answer yet).
Next: Mahi (Kate) to answer Nikos's follow-up.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796022477653479 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796026147597669

### ig-xau-hedging — IG_CENTROID as a metals hedge venue
status: open · since: 2026-11-03 · last: 2026-11-30
State: 11-30 IG cancelled XAGUSD hedge orders and its price went stale (Amana: IG network disruption); Rory removed IG from XAGUSD A-book hedging and bounced hybridHedger1. IG enabled for A-book XAU hedging 11-05 (temporary max position pending IG NOP/margin). 11-16 Nikos asked to enable IG for XAGUSD aggregation; Kate's question unanswered. Omar asked if per-LP commission can feed aggregation.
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
State: 11-21 ~12:00Z CFD/crypto sessions did not reconnect until ~15:20Z. 11-23 RCA: after the reboot gateway3/HP4 failed building B_CRYPTO_CLIENTS (Hazelcast HZ-003) and were not relaunched. Daria offered moving the reboot before Sunday checks. Hot-hot failover option: second Compass in AWS London needing a dedicated Centroid AWS link. See maint-window-move, beeks-arp-outage.
Next: Nikos to ask Centroid for dedicated AWS connectivity; Engineering to make gateways self-recover; Liam to decide on in-band rollout; Amana to reply on reboot time; David to raise weekend support.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1795277723540489 https://mahifx.slack.com/archives/C08T42TMKU3/p1795430924104739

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

### crude-futures-pricing — Crude oil futures price missing from CMC, switch to IG
status: watching · since: 2026-12-02 · last: 2026-12-04
State: 12-04 Hadeel: IG now prices all energies as a CMC backup. 12-02 CMC gave no crude/Brent prices; Brent moved to IG and returned; IG crude showed no ticks (Amana says IG maps to EN.D.CL.FN3B.IP / FN3C.IP). Rory reviewed config and bounced starfishFilePersister for CL/NG; Kate promised findings.
Next: Mahi (Kate/Rory) to send the mapping findings; Cameron Hughes to check the symbol mapping.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796212034431629 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796379483435759

### friday-hedger-off — Weekly Friday gold B-book hedger switch-off
status: watching · since: 2026-11-06 · last: 2026-11-22
State: 11-22 Daria updated the expected-status alert for the weekend-off gold hedgers. Amana turns the gold B-book hedgers off every Friday night.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1793996267458159 https://mahifx.slack.com/archives/C08SYSMP0EB/p1795360163943539

### dashboard-releases — Dashboard deploys and fixes
status: watching · since: 2026-08-26 · last: 2026-11-08
State: Mahi ships dashboard-only releases to Amana PROD roughly weekly; NOC checks clean through 11-22.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1787731205446379 https://mahifx.slack.com/archives/C08SYSMP0EB/p1794175624367319

### crypto-rollout — Crypto go-live and hedging
status: watching · since: 2026-08-17 · last: 2026-11-04
State: Downgraded to watching (see crypto-hedger-cmc-stops for recent issues). First cryptos live 09-04, BTC 09-21, GCEX coins 10-01; risk committee stopped GCEX 10-21; crypto hedging and pricing moved to CMC_CENTROID by 11-04. B2C2 later.
Next: Cameron Hughes to delete GCEX-PRIMARY from reference.lists.instrument.custom after clean EOD restarts; onboard B2C2 when asked; Daria's ZD-23543 root cause.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1793513045608259 https://mahifx.slack.com/archives/C08T42TMKU3/p1793813241969279

### maint-window-move — Moving the weekly maintenance window to Sunday
status: closed · since: 2026-12-06 · last: 2026-12-10 · closed: 2026-12-11
State: 12-10 Karen kept the weekly window at Sat 3-4pm DXB (11:00-12:00 UTC) with Mahi support, Mahi sessions down the full hour; Rory confirmed no change this weekend.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796551291675769 https://mahifx.slack.com/archives/C08SYSMP0EB/p1796911009671609

### dax-spread-vs-cmc — DAXFUT-Z spread wider than CMC
status: closed · since: 2026-11-10 · last: 2026-11-10 · closed: 2026-12-11
State: Nikos said Mahi's DAXFUT-Z client spread is wider than CMC (11-10). No activity since; assumed resolved.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794297408817199 https://mahifx.slack.com/archives/C08SYSMP0EB/p1794297567238929

### btc-rate-limit-rejects — BTCUSD rate-limit rejects for one account (39000697)
status: closed · since: 2026-12-03 · last: 2026-12-03 · closed: 2026-12-09
State: No activity since 12-03; answered (150 orders/s per counterparty limit, one account spamming.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1796277093709449

### hedger-swapfree1-down — hybridHedgerSwapfree1 down (PagerDuty)
status: closed · since: 2026-12-02 · last: 2026-12-02 · closed: 2026-12-09
State: No activity since 12-02; restarted by Isaac, assumed healthy.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1796228132903929

### gold-hedger-params — Gold B-book hedge/unhedge parameters
status: closed · since: 2026-11-18 · last: 2026-11-18 · closed: 2026-12-09
State: No activity since 11-18; answered (hedge above ~15-18M USD XAU notional, unhedge on LP.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1795016416372829

### ng-depth-feed — Natgas client depth (TOB only) on the light feed
status: closed · since: 2026-11-06 · last: 2026-11-06 · closed: 2026-12-09
State: No activity since 11-06; assumed resolved (CHG-2611-JMEA full client depth set for 11-07, no.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1793981700994789

### manual-intervention — Manual risk transfers and desk processes
status: closed · since: 2026-11-04 · last: 2026-11-05 · closed: 2026-12-09
State: No activity since 11-05; assumed resolved (manual risk transfer saved ~$177k on 11-04.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1793865062079869

### min-size-rejects — Below-minimum reject storms after quantity-rule changes
status: closed · since: 2026-11-01 · last: 2026-11-04 · closed: 2026-12-09
State: No activity since 11-04; assumed resolved (CMC crypto minimums vs rules; Nathan reverted).
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1793747127837329

### dowusd-continuity-gap — DOWUSD price gap and continuity-pool failover
status: closed · since: 2026-10-30 · last: 2026-11-02 · closed: 2026-12-09
State: No activity since 11-02; assumed resolved (continuity-pool failover gap fixed by Kate.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1793602301837479

### fx-metals-rollout — FX B-book and XPT/XPD go-lives
status: closed · since: 2026-09-25 · last: 2026-11-02 · closed: 2026-12-09
State: No activity since 11-02; go-lives done (FX B-book 10-14, MXN onto SI 11-05).
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1793632582556009

### hp-indices-energies — Indices and energies onto Mahi_A_HP
status: closed · since: 2026-10-20 · last: 2026-10-29 · closed: 2026-12-09
State: Quiet since 10-29; assumed resolved (indices/energies live on Mahi_A_HP from 10-20; min/step.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1793285687915249

### pricing-load-latency — Pricing model load and latency
status: closed · since: 2026-08-20 · last: 2026-10-28 · closed: 2026-12-09
State: Quiet since 10-28; assumed resolved (instrument reduction and throttle work continued in.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1793198412378569

### hp-gateway-precision — High-precision (HP2) gateway and quantity precision
status: closed · since: 2026-08-13 · last: 2026-10-23 · closed: 2026-12-09
State: Quiet since 10-23; assumed resolved (HP2 gateway 8dp live; 08-23 increment mismatch RCA.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1792769478527769

### outage-rcas — Outages with written RCAs
status: closed · since: 2026-09-05 · last: 2026-10-16 · closed: 2026-12-09
State: Quiet since 10-16; assumed resolved (09-05, 10-14, 10-16 RCAs written); later outages in.
Refs: https://mahifx.slack.com/archives/C08T42TMKU3/p1792168920916789

### hedger-execution — Hedger partial-fill crashes and swapfree sizing
status: closed · since: 2026-08-18 · last: 2026-09-28 · closed: 2026-11-30
State: No activity since 09-28; assumed resolved (crash fixed 08-23; rules re-tuned 09-28).
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1790584111487529

### fx-bbook-roll-pnl — FX B-book PnL differs Friday close vs Sunday roll
status: closed · since: 2026-11-09 · last: 2026-11-09 · closed: 2026-12-10
State: Friday close was correct; Saturday restart reloaded weekend prices from Friday's average.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794240841128049

### ibxeur-precision — IBXEUR rejections at Jump (1dp prices)
status: closed · since: 2026-11-09 · last: 2026-11-09 · closed: 2026-12-10
State: JUMP_CENTROID accepts only 1dp; Rory agreed a min/step size 1 config change. No activity.
Refs: https://mahifx.slack.com/archives/C08SYSMP0EB/p1794233939269029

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
