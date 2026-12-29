---
slug: gomarkets
aliases: []
refs:
  vibepulse: ../VibePulse/.claude/clients/gomarkets.yaml
  billing: ../MahiProduct/data/billing/clients.json     # entry: gomarkets
  hosts: ../MahiProduct/data/client-hosts.json          # entry: gomarkets
  wiki: ../MahiProduct/wiki/clients/gomarkets.md
channels:
  internal-go: CNF3WPNSK
  mahi-gomarkets-2025: C09J1DP2QQH
contacts:
  - {name: "Erik Ogkanesian", role: "client ops — reconciliation / book splits / risk-splitting / blacklist asks", confidence: low}
  - {name: "Mac Nemeth", role: "client ops — hedging, price forensics, book adjustments", confidence: low}
  - {name: "Will Rozet", role: "client ops — LP connections (AU migration), hedger/arb-hedger usage, pricing config", confidence: low}
  - {name: "Kieran Hauenstein", role: "client principal-level ops — pricing/skew calls, inventory hedging, NOP limits", confidence: low}
  - {name: "Alexandros Paraskevopoulos", role: "client ops (Cyprus) — Compass/Echo read-only user, training calls", confidence: low}
  - {name: "Andreas Hatzimitsos", role: "client ops (Cyprus) — Compass/Echo read-only, training calls", confidence: low}
  - {name: "Orpheas Paphitis", role: "client — acknowledged channel/book changes 2026-08", confidence: low}
  - {name: "Regina", role: "client ops — Centroid bridge / FIX session incidents (older context)", confidence: low}
  - {name: "David", role: "client ops — execution-rule / pricing-model questions (older context)", confidence: low}
last_catchup: 2026-12-29T08:13:37Z
status: active
---

## Now
Active, metals-heavy broker (XAUUSD) on a NYC Compass stack, hands-on and still learning the tooling (Cyprus staff in weekly training). Live: Go netting opposing LP exposure via Trading Book/hedgers (USDCAD netted 12-15); IG Fast Path test passed and IG restored to hedgers 12-18; Beeks hosting issues have reopened the failover question internally (call with Kieran proposed for the new year); Compass 26.4 upgrade 12-12 left two hedgers down on hugepages (recovery unconfirmed); skew-watch reads on Nathan's 12-04/06/09 pricing edits await his keep-or-revert after Kieran's price-jump complaint; Go questioning Mahi's MT4/MT5 analytics connections (MT5 reconnected 12-11).
Also open: LP position re-sync and _HOLDING market cleanup after the 11-02 AU-entity LP cutover, Radex risk-splitting residue, gateway saturation from ~20 channels.

## Streams

### fx-skew-jumpy — Kieran: Go price jumps more than peers; FX majors skew rule replaced
status: open · since: 2026-12-01 · last: 2026-12-24
State: On 2026-12-24 12:30 UTC Rory King posted in #internal-go a file named "2-go-markets-skew-REVERT-to-24-Dec-values.json" under "current skew parameters" (no text explaining it; reads as a revert of the recent skew edits, unconfirmed whether applied). Mahi's change-verification routine posted two more skew-watch reads in #internal-go, both still asking Nathan to reply keep or revert (no reply seen). 2026-12-11 (7d read on the 12-04 rounding and flow-thresh-98 widening edits on six non-EUR majors): skew up ($0.71/M to $2.02/M vs control ~$2.5/M flat) but USDCAD availability 32.4% to 26.3%, AUDUSD spread p95 $97/M to $1,046/M, GBPUSD/USDCAD p50 spread +14-15%; the two edits cannot be separated. 2026-12-14 (7d read on the 12-06 flow-thresh-98 addition): changed instruments $2.34/M to $2.74/M, USDCAD availability 30.8% to 26.0%, XAGUSD variation +59%; overlaps the 12-09 edits. A 12-10 read on Nathan's 12-09 edits (adjustmentSignalParameters, orderBookRounding) showed skew flat but worse price quality (availability 79.6% to 71.3%, EURUSD spread p50 $9.2/M to $18.4/M); each read asks him to reply keep or revert. Pricing spiked again 12-09 (AUDCAD): Kieran asked symbols be fixed asap and how spikes can be spotted in future; Nathan changed config and Kieran replied "100x better". On 12-02 Kieran said Go's prices move more than IC, Vantage, Fusion, FP and Pepper and posted analysis of ~0.6 pip whole-quote jumps reverting in ~100 ms (mechanical feed or filter?); Shyam cut AUDUSD skew ceiling 0.3 to 0.1 pips. Per Nathan (12-03) six non-EUR majors shared one skew override; he moved them to a new, less frequent skew rule (7-day verdict). The 12-01 EURUSD signal change took skew from $0.91/M to $2.85/M.
Next: confirm whether Rory's revert file was applied and which edits it covers; Nathan to reply keep or revert on the 12-04, 12-06 and 12-09 skew/rounding edits (three routine reads awaiting a reply as of 12-14); Nathan to raise internally how price spikes can be detected earlier; to keep monitoring and tuning skew over the next few days; Kieran to confirm the charts look smoother; skew-watch reads at 6h, 1d, 7d.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1796191232467709 https://mahifx.slack.com/archives/CNF3WPNSK/p1796877792762929 https://mahifx.slack.com/archives/CNF3WPNSK/p1796986215505839 https://mahifx.slack.com/archives/CNF3WPNSK/p1798115399121419

### xpdusd-no-price — XPDUSD not priced by Finalto; models restarted onto ISPRIME
status: open · since: 2026-12-23 · last: 2026-12-23
State: On 2026-12-23 Daria saw Compass receiving no XPDUSD price from Finalto; internally she said XPDUSD was indicative because adaptive removed ISPRIME earlier in the week and Finalto stopped pricing, with the continuity pool still publishing (no Go impact). She restarted the models at 03:09 UTC to price off ISPRIME again. Mac said Finalto is not quoting it and later that Finalto has XPD and XPT closed for the day (Zurich holidays); he raised it with Finalto directly.
Next: confirm XPDUSD prices off ISPRIME after the restart; check why adaptive removed ISPRIME for XPDUSD.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1797986755251289 https://mahifx.slack.com/archives/CNF3WPNSK/p1797995359765539 https://mahifx.slack.com/archives/C09J1DP2QQH/p1797998001674779

### spread-network-compare — Go likes the new network spread comparison
status: open · since: 2026-12-22 · last: 2026-12-22
State: On 2026-12-22 Will Rozet told the channel the network comparison for spreads Mahi added is very insightful; Shyam thanked him. No follow-up ask seen.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1797907468170279 https://mahifx.slack.com/archives/C09J1DP2QQH/p1797907573635419

### ig-demo-stream — IG DEMO / Fast Path price stream for latency comparison
status: open · since: 2026-10-22 · last: 2026-12-18
State: Go set up an IG DEMO stream (reusing the dormant HRP bridge connection) for Spot Gold/Silver latency comparison; it must not feed any models. IG_DEMO had no quotes (Go hub rejecting the subscription; an OZ config on Go's side blocks Fast Path). In Dec Mahi repeatedly toggled IG out of and back into the XAUUSD/XAGUSD hedgers at Mac's request (12-04, 12-16, 12-17) while Go switched between the old feed and the new IG Fast Path connection; on 12-18 Mac said Go's execution test down Fast Path had no issues and Nathan restored hedgers with IG as a venue (06:03 UTC). Analysis of DEMO Fast Path pricing for the 12-08 meeting was requested; outcome not seen.
Next: DEMO Fast Path performance analysis status unknown; Go may still switch IG XAU/XAG to Fast Path permanently (no date seen).
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1792629269396489 https://mahifx.slack.com/archives/C09J1DP2QQH/p1797399947927199 https://mahifx.slack.com/archives/CNF3WPNSK/p1797548936318659 https://mahifx.slack.com/archives/C09J1DP2QQH/p1797566070324639

### beeks-failover — Beeks hosting issues reopen Go failover question
status: open · since: 2026-12-17 · last: 2026-12-17
State: On 2026-12-17 22:33 UTC Nathan said continued Beeks issues make it worth revisiting Go's failover options in #internal-go. In October Kieran shut the idea down quickly (unwilling to pay extra, though no price was quoted), said hosting is 100% Mahi's responsibility and that an unexpected failure could be grounds to turn Mahi off again; Nathan thinks his own relay of this was softer than what Kieran said. Daria proposed a global call with Kieran in the new year (year review and plans, like the Pepperstone QBR) and asked Will Carter whether to set it up; reaction +1 only.
Next: Will Carter to decide on the new-year call with Kieran; Nathan wants a more concrete failover plan.
Refs: https://mahifx.slack.com/archives/CNF3WPNSK/p1793072238317139 https://mahifx.slack.com/archives/CNF3WPNSK/p1797546802262519

### lp-netting-hedgers — Will nets opposing LP exposure via Trading Book; hedgers reconfigured
status: open · since: 2026-12-14 · last: 2026-12-15
State: Will Rozet tried to net 100k EURUSD (short at 26DEGREES, long at ISPRIME) by uploading to the Trading Book per Isaac's guide, but the trading hedger bought more at ISPRIME. Shyam found the trading hedgers still pinned to one LP each (set for the 11-13 USDJPY move) with a normal clearance rule left over from the 11-02 LP migration, so they were not only reducing LP positions; his first steer on adjustment signs was wrong and he corrected it (Will's file matched the guide). He restored both hedgers to LP-reducing rules only across 26DEGREES, ISPRIME, LMAX_LDN and IG, and the 100k cleared at IG and ISPRIME. Will then limited the Sub hedger's execution markets to 26DEGREES; the restart left it in an "unknown" state because rules referenced markets outside the list, and Nathan removed those rules and brought it back (trades 26DEGREES only). Go wants to net EURUSD, AUDUSD and USDCAD, one instrument at a time. Will said (21:50 UTC 12-14) Go will wait until after the roll period to use a related request Shyam was checking. On 12-15 Erik asked why USDCAD had big opposite LP positions; Nathan explained the A-book hedgers bought USDCAD at LMAX (~9.1M by 4 Dec) to cover a ~15M AUDCAD client long, then sold ~9.6M mostly at 26 Degrees and ISPRIME after 12 SVG accounts closed ~14.9M AUDCAD on 12-14. At Erik's request Nathan netted LMAX/ISPRIME via the Trading/Sub hedgers (2.71M); USDCAD ended flat at LMAX and 26 Degrees, -113k at ISPRIME, overall position unchanged. Isaac also moved NZDUSD positions booked 11-23 from B Manual Hedging to A Manual Hedging without trades.
Next: Go to continue netting EURUSD, AUDUSD; Shyam to report back on the item Will deferred until after the roll.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1797284251506979 https://mahifx.slack.com/archives/C09J1DP2QQH/p1797297078379219 https://mahifx.slack.com/archives/C09J1DP2QQH/p1797360828854159 https://mahifx.slack.com/archives/C09J1DP2QQH/p1797366207852149

### compass-26-4-upgrade — Compass 26.4 / Java 25 weekend upgrade; hedgers down on hugepages
status: open · since: 2026-12-11 · last: 2026-12-12
State: Liam told Go on 2026-12-11 that Compass would be upgraded at the weekend reboot (CHG-2612-C6M3, 26.4 release); Erik asked whether OZ/Centroid adapters are affected and Liam said no, routine upgrade. After the 2026-12-12 01:00 UTC patch reboot (first start on 26.4 + Java 25) arbHedgerSubTrading1, hybridHedgerTrading1 and hybridHedgerSIFX1 on NYC trading-1 failed to start (could not allocate the 2GB heap, hugepages): they are pinned to NUMA node 0 whose hugepage pool was full. Noel (Mahi NZ on-call) brought hybridHedgerTrading1 up by 06:41 but arbHedgerSubTrading1 and hybridHedgerSIFX1 were still down, and asked Liam and Justin to choose between growing node 0's pool at runtime or moving either-node processes off node 0; Axiory and Amana were due the same upgrade that day. No reply or recovery seen in channel (the 12-12 13:05 process check reported all processes running, so likely resolved). Permanent fix (more node-0 pages or pin other processes to node 1) is for Infra.
Next: confirm the two hedgers are up and which option was applied; Infra to make the hugepage fix permanent before the next reboot.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1796998922936409 https://mahifx.slack.com/archives/CNF3WPNSK/p1797057671621369

### mt-feed-data — Go questions Mahi's MT4/MT5 trade-manager connections
status: open · since: 2026-12-09 · last: 2026-12-11
State: On 2026-12-11 03:37 UTC Nathan posted in #internal-go that the MT5 analytics feed had been down since 8 Aug: Go moved its MT5 server to a new IP, Mahi's feed was pinned to the old one and failed at every start from the 9 Aug weekly reboot; he updated the IP and it is connected and receiving MT5 trades again (explains Kieran's "not connected for months"). On 2026-12-09 Will Rozet asked whether the MT4/MT5 trade manager connections are used day to day. Nathan said they feed no pricing, routing, execution or hedging, only research and client classification. Kieran pushed back (MT5 is 50% of Go's flow, Mahi had not connected to MT5 for months, what is being done with the data given GDPR). Nathan's 12-10 breakdown: trade reports, balance/equity/margin, positions per server and a user report (registration date, leverage, agent ID, lead source, last login IP, account comment); markups blank. He said Mahi can request data per investigation and it is Go's call to keep the connection live. Will said Go will discuss and reply. Data-access sensitivity at the client.
Next: Go to decide whether to keep the MT connections live (note Mahi has just reconnected MT5; consider telling Go); Mahi to supply specifics if asked.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1796856075529729 https://mahifx.slack.com/archives/C09J1DP2QQH/p1796863255402309 https://mahifx.slack.com/archives/CNF3WPNSK/p1796960233453329

### lmax-reduce-only — Go asks LMAX_LDN set to reduce only
status: open · since: 2026-12-08 · last: 2026-12-08
State: On 2026-12-08 Will Rozet asked Mahi to put LMAX_LDN on reduce only and said Go will reverse it later that day; Nathan confirmed it was implemented. No reason given in channel.
Next: Go to ask for the reversal; Mahi (Nathan) to revert when asked.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1796762374791669 https://mahifx.slack.com/archives/C09J1DP2QQH/p1796762604484149

### psm-nfp-review — PSM earned little on Go through NFP
status: open · since: 2026-11-06 · last: 2026-12-04
State: 2026-12-04 NFP (13:30-13:33 UTC) read from Mahi's value-add-moments routine, posted by Will Carter with Nathan as lead: client books $41.2M in 3 min, LR $1,103 ($27/M vs $2/M baseline hour), skew billing counter $801 ($19/M vs $10/M), net Mahi levers $46/M; drivers are XAUUSD in the MU, AU and SC NYC B books. PSM is not mentioned. Marked not client-ready: 6% of release fills flagged off-market, price-path and execution check pending, then hand to client-highlights. Earlier read, 2026-11-06 (corrected): LR $2.3k on $48M ($48/M) across Go B_CLIENTS books, skew flat, but PSM only ~$245 and almost all on XAUUSD ($239); zero on majors, so either PSM is not wired there or did not fire into the release. The first post showed inflated figures (duplicate yieldprofiles rows, yen counted as dollars), corrected in-thread. Internal concern is the pitch that event minutes are where PSM earns for other clients.
Next: Run /psm-health-check on Go (not seen done); complete the off-market fill check on the 12-04 NFP read before any client use.
Refs: https://mahifx.slack.com/archives/CNF3WPNSK/p1793977091543839 https://mahifx.slack.com/archives/CNF3WPNSK/p1796395278633239

### au-lp-migration — LP migration to Go's Australian entity via *_HOLDING markets
status: open · since: 2026-09-08 · last: 2026-12-02
State: Cutover happened at the 2026-11-02 open: Go switched ISPRIME, 26DEGREES, LMAX_LDN (and IG available) to its AU entity and re-pointed FIX sessions; Nathan reports it went smoothly. In Compass the plain market names are now the AU entity and *_HOLDING are the old MU entity. Go has not set up an AU Finalto entity, so all Finalto trading is disabled in config (FINALTO_HOLDING cleared and reopened with other LPs). Unwinding MU positions uses hybridHedgerSubTrading1 (close at _HOLDING) and hybridHedgerTrading1 (reopen at AU LPs), with small residuals closed manually. Will found this manual and asked for a more automated risk upload, and how residual currency amounts in the trading book work. Isaac moved all positions MU to AU on 11-02 and by 17:20 Erik reported MU LP accounts and HOLDING connections flat and matching Tapaas, with only the AU LP account cross-check left. On 2026-11-26 Erik asked Mahi to remove the _HOLDING markets from visibility across Mahi now that the LPs have moved; Shyam agreed. On 2026-12-01 Nathan stopped the fixMarketDataHolding1 and fixOrdersHolding1 processes, removed all references from config and both processes from the infra repo (infra deploy CHG-2612-5ETR successful), i.e. the old MU HOLDING FIX connections are decommissioned. On 2026-12-02 William Denny cleared the resulting dashboard alerts (bounced systemStateMonitor), and Will Rozet confirmed Go turned off pricing to the HOLDING connections and will decommission the matching OZ adapters shortly.
Next: Shyam to remove _HOLDING markets from visibility (not yet confirmed done); Go (Will Rozet) to decommission the OZ HOLDING adapters; Go (Erik) to flag any AU LP cross-check issue; answer Will's question on residual currency amounts if still open; Go to set up AU Finalto (no date).
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1788907409824289 https://mahifx.slack.com/archives/C09J1DP2QQH/p1793640007212149 https://mahifx.slack.com/archives/C09J1DP2QQH/p1795719539704819 https://mahifx.slack.com/archives/C09J1DP2QQH/p1796248978053589

### counterparty-blacklist — Blacklist / exclude counterparties on hedge cancels and rejections
status: watching · since: 2026-10-12 · last: 2026-11-26
State: Downgraded to watching: no activity since 11-26. Erik asked on 2026-10-12 for account 81259604 to be excluded from iSAM hedging (Kate added it to the blacklist) and whether a background script could auto-blacklist counterparties reaching X rejections; no substantive answer seen. Since 2026-10-21 ISPRIME has cancelled hedges of a single counterparty within ~13ms nearly daily (HEDGING_MODEL_H1_NYC alerts); the H1 hedger retries ISPRIME every ~200ms with no fallback LP until the account is blacklisted. On 2026-10-29 Isaac blacklisted tag 95000689 from ISPRIME and told Go (Orpheas will investigate on Go's side; hedging cancels only, client execution unaffected). Isaac asked internally whether to make this a routine or product automation (auto-blacklist after N zero-fill cancels); Shyam favoured automation. On 2026-11-24 Will added account 90800487 to the ISPRIME hedging blacklist; on 2026-11-26 Mac asked if the taglist limit was hit as Go still saw hedge attempts, and Shyam showed the cancels were on IG and 26DEGREES (last ISPRIME attempt 11-24 04:37 UTC) since the blacklist is per-LP; Mac accepted.
Next: Mahi to decide routine vs product automation (and answer Erik's auto-blacklist ask); Go to investigate the ISPRIME cancels.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1791819586672009 https://mahifx.slack.com/archives/C09J1DP2QQH/p1793266711610419 https://mahifx.slack.com/archives/CNF3WPNSK/p1793267765705429 https://mahifx.slack.com/archives/C09J1DP2QQH/p1795673251845719

### huf-pnl-hedge — Hedger trades EURHUF to close residual HUF P&L balance
status: watching · since: 2026-11-20 · last: 2026-11-20
State: Downgraded to watching: no activity since 11-20 (Will's confirmation not seen). Will asked on 2026-11-20 why 2k EURHUF was sold at ISPRIME on 11-19 with no A HOUSE client HUF flow. Daria explained the A book carries a small realised HUF P&L balance (about -1.05M HUF, roughly -$3.1k) since old HUF hedges closed on 11-12; hedgers watch combined currency positions including P&L currency, so it was treated as open risk and hedged. Will found the residual in Compass and will confirm the logic next week; Daria offered to transfer or convert P&L positions if that is not how Go handles P&L. Same mechanism as residual-currency question in au-lp-migration.
Next: Will to confirm next week whether Go wants P&L currency positions excluded or swept; Daria to look at options if so.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1795151980508259 https://mahifx.slack.com/archives/C09J1DP2QQH/p1795154226865329

### warehouse-b-account — Warehouse_B trading account and counterparty
status: watching · since: 2026-11-13 · last: 2026-11-16
State: Downgraded to watching: no activity since 11-16 (outcome not seen). Erik asked on 2026-11-13 for a trading account named Warehouse_B; Rory agreed and Nathan actioned it on 2026-11-15. Re-opened: on 2026-11-16 Erik said that on an orders view he needs the counterparty to be Warehouse_B, not the trading account; William Denny said he will check trade positions on that book in Pulse. Outcome not seen.
Next: William Denny to check the book's positions in Pulse and reply to Erik.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1794593076005619 https://mahifx.slack.com/archives/C09J1DP2QQH/p1794833691585409

### radex-risk-split — Radex A/B risk splitting, residual hedges, MeanFin
status: watching · since: 2026-07-21 · last: 2026-11-16
State: Downgraded to watching: no activity since 11-16 (Kieran's reply on the AUDCAD cross-driver explanation not seen). Radex flow (A_CLIENTS_RA) is soft-classified and risk-split A to B automatically, which ignores clients closing their own trades, so lumpy flow leaves residual LP hedges (XAU 2026-09-04, netted into B by Isaac who floated turning splitting off; NZDCAD 09-25, resolved via Daria's options). Daria said adjusting directly into B_CLIENTS_RA_NYC is the correct exception to the child-book rule. Go will onboard a new institutional client MeanFin on the Radex session (tag 1 = MEANFIN, same pricing and risk-splitting config); set up, no start ETA, not enabled without notice. On 2026-10-14 Mac asked why Radex skews more than regular clients; Nathan explained the signal config is identical and Radex's wider XAUUSD base spread (0.11 vs 0.07) scales skew, Mac accepted. On 2026-11-16 Kieran asked why the _RA feed (CLIENT_PRICE_RA_NYC) is tighter than the normal feed on AUDCAD (TOB 5x the size at 100k). Nathan's config history shows RA has always been tighter (500k at 0.1 pip vs 100k at 0.8 pip since 2 Jul; 0.4 pip before); Kieran countered the main feed's AUDUSD/USDCAD inputs are tighter and asked if another setting floors the main feed. Nathan then found AUDCAD is configured as a cross driver, so it takes its directly priced spread profile instead of triangulating from AUDUSD/USDCAD.
Next: Nathan to update the team when Go gives a MeanFin start date; Kieran to say whether the AUDCAD cross-driver explanation settles the RA-vs-main gap. The underlying split-versus-closes design problem is not formally decided.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1788528415870089 https://mahifx.slack.com/archives/C09J1DP2QQH/p1790301122048699 https://mahifx.slack.com/archives/CNF3WPNSK/p1791775388999269 https://mahifx.slack.com/archives/C09J1DP2QQH/p1794792905679019

### lp-position-resync — B House carrying LP positions; re-sync to match A Book risk
status: watching · since: 2026-11-12 · last: 2026-11-12
State: Downgraded to watching: no activity since 11-12 (USDJPY move outcome not seen). Will reported 2026-11-12 that total LP positions do not reflect A Book risk: B House holds many LP positions (likely manual hedges from netting between LPs) and asked for a re-sync. Nathan found about $30M USD-equivalent open in B Manual Hedging (largest USDJPY -16.6M) and offered to move it to the A Book; Kieran had Cyprus (Alexandros) check Tapaas against LPs. That evening Erik confirmed Tapaas and Mahi LP positions match and asked for desk help to fix the books; Rory (Mahi) turned the hedger off and booked position adjustments from Erik's CSVs, VaR spiking as expected. Late on 11-12 Will asked Mahi to move B HOUSE USDJPY (ISPRIME +5.87M, 26DEGREES -3.52M, LMAX_LDN -2.35M) to A HOUSE for the hedgers to execute; not yet seen actioned. Whether the hedger was switched back on is not stated.
Next: Mahi (Nathan/Rory) to action Will's USDJPY B-to-A move and confirm the hedger is back on; Go to confirm the USDJPY B-hedge amount.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1794448433301549 https://mahifx.slack.com/archives/C09J1DP2QQH/p1794525431143559

### compass-ui-asks — Go ops asks on Compass/Echo UI (audit search, multi-value filters)
status: watching · since: 2026-11-05 · last: 2026-11-10
State: Downgraded to watching: no activity since 11-10, Mahi owes an answer on audit history. On 2026-11-10 Erik posted again that he still cannot see history (screenshot, likely the same audit search problem; not stated) and Isaac replied Mahi will look into it. On 2026-11-05 Erik reported the Compass configuration audit search returned nothing for Oct/Nov config edits even after a cache clear (Daria could see edits on the same link; Erik sent a screenshot and Daria said she would look again). Erik also asked for comma-delimited multi-value input in Echo's counterparty filter (28 CP ids); Nathan pointed him to the new Compass yield profiles tab, which supports it.
Next: Mahi (Isaac, Daria) to investigate why Erik still sees no config history.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1793908880645829 https://mahifx.slack.com/archives/C09J1DP2QQH/p1794315419688219

### nzdusd-open-spread — NZDUSD too tight at the Monday open after Finalto
status: watching · since: 2026-11-09 · last: 2026-11-09
State: Downgraded to watching: no activity since 11-09; Finalto disabled since AU cutover. Mac said NZDUSD showed a 1.5 point spread at the 2026-11-09 open (after the NZ election weekend), which he thought too tight; other NZD pairs followed the market. Nathan explained benchmark spread logic follows the tightest LP at roll (Finalto at 1.0 pip, then 17.3 pips) with the no-arbitrage protection node stopping the offer going inside Finalto. Nathan is reviewing the NZDUSD config versus the benchmark markets. Mac asked for the settings and will review NZDUSD and AUDNZD (where Go's spread stayed in line with other LPs despite tight Finalto) to decide whether NZDUSD logic needs updating; Nathan sent config links (MWMS, BMSL, arbProtection).
Next: Nathan to finish the NZDUSD config review; Mac to decide on any logic change. Finalto is disabled since the AU cutover, so the benchmark LP set may be worth checking.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1794188482158489 https://mahifx.slack.com/archives/C09J1DP2QQH/p1794200213809719

### lr-benign-flow — Published LR also charged on benign counterparties
status: closed · since: 2026-10-27 · last: 2026-10-27 · closed: 2026-12-29
State: Closed: no activity since 10-27, internal-only. Isaac noted published LR also lands on benign flow (57 benign CPs, ~$4.6k on 2026-10-02) and dismissed it as the expected cost; a more targeted setup could be offered if Go asks.
Refs: https://mahifx.slack.com/archives/CNF3WPNSK/p1793119374681369

### compass-menu-mode — Go users missing Operations tab (new side menu defaults to Basic)
status: closed · since: 2026-12-28 · last: 2026-12-28 · closed: 2026-12-29
State: On 2026-12-28 Erik said Andreas H, Alexandros P and Orpheas P had no Operations tab. Isaac explained the new Compass side menu starts in Basic mode (Preferences, Menu mode: Advanced); Orpheas and Andreas confirmed it fixed it.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1798460343755359 https://mahifx.slack.com/archives/C09J1DP2QQH/p1798460703533959

### audcad-adjust-price — Position adjustment of ~20M AUDCAD A->B booked at mismatched prices
status: closed · since: 2026-12-23 · last: 2026-12-24 · closed: 2026-12-25
State: Go's rec fix on 2026-12-23 moved ~20M AUDCAD from A Book to B Book with the A-book hedger on, which closed the hedges; the A side was booked at 0.93505 and B at 0.93459 vs market ~0.9340, showing ~$15.6k A-book loss. Shyam explained adjustments book at the entered price and advised using the same price on both sides near live. Mac said it was an accidental price mismatch; Mahi booked Adjust P&L corrections (CLIENTS_NYC +16,277, B_CLIENTS_NYC -9,878 USD) and confirmed 12-24 02:18 UTC. Resolved.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1798069121142459 https://mahifx.slack.com/archives/C09J1DP2QQH/p1798078722493249

### eoy-liquidity-spreads — Kieran asks how spreads react to year-end liquidity
status: closed · since: 2026-12-17 · last: 2026-12-17 · closed: 2026-12-21
State: Kieran asked on 2026-12-17 whether Mahi applies year-end settings as liquidity thins. Nathan said there are none: Market Width Minimum Spread and Benchmark Minimum Spread floor spreads against the LPs automatically, and the Fast Markets multiplier (per instrument, currency or global; 1.2 = 20% wider, instant, reset to 1) can add a fixed holiday buffer. Kieran said that is sufficient.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1797547823412819 https://mahifx.slack.com/archives/C09J1DP2QQH/p1797548859034169

### var-decomposition — Go asks why B Book VaR peaked at 3.7m
status: closed · since: 2026-11-16 · last: 2026-11-16 · closed: 2026-12-21
State: Closed as answered, no follow-up since 11-16: Erik asked why B Book VaR hit 3.7m (~12:30 GMT); William Denny said positions were unchanged and the jump is the intraday vol estimate around US data releases (same daily pattern), short EUR the largest contributor.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1794853780078349 https://mahifx.slack.com/archives/C09J1DP2QQH/p1794854680815019

### channel-refactor — Regional channel/book refactor and gateway latency
status: closed · since: 2026-08-27 · last: 2026-10-15 · closed: 2026-12-15
State: Closed as stale (no activity since 10-15; re-raise if gateway saturation or last-look release timing resurfaces). Isaac created B_FX_20_METAL_50 and A20_FX_20_METAL_50 markup channels; gateway saturated (~20 channels on one CEP thread) so numberOfCEPThreads set to 2 and sharding moved to counterparty mode (10-15).
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1787846033418999 https://mahifx.slack.com/archives/CNF3WPNSK/p1792075782283879

## Arc
- 2026-04-23 — All Books tenant profile migration; execution rules use All Books
- 2026-06-10 — Metal crosses and gram gold (GAUUSD, GAUCNH) live; hedging shifted to LMAX_LDN
- 2026-07-21 — B-book risk splitting added for Radex
- 2026-08-27 — A20/B_FX_20_METAL_50 markup channels created
- 2026-09-16 — LP *_HOLDING connections and MINT CFD LP onboarded
- 2026-11-02 — LPs cut over to Go's AU entity; Finalto disabled
