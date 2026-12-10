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
last_catchup: 2026-12-10T08:13:09Z
status: active
---

## Now
Active, metals-heavy broker client (XAUUSD) on a NYC Compass stack, hands-on and still learning the tooling (Cyprus staff in weekly training). Live threads: Go questioning Mahi's MT4/MT5 analytics connections (12-09/10, awaiting Go decision); Nathan owes keep-or-revert on the 12-09 skew edits after a 12-10 escalation showing worse availability/variation; removing _HOLDING markets from visibility (asked 11-26); LP position re-sync (~$30M manual-hedge LP positions in B House; evening adjustments booked 2026-11-12, USDJPY B-to-A move still requested); LP-entity migration to AU venues cut over on 2026-11-02 (Finalto disabled, no AU entity yet); unwinding the _HOLDING books by EOD with LDN help, Radex risk-splitting residue plus an incoming MeanFin flow, and Go's gateway saturation from ~20 channels. Pricing smoothness is the live sensitive item: Kieran complained 2026-12-02 that Go's prices jump more than peers; Nathan replaced the shared skew override on the six non-EUR majors on 12-03 and is monitoring (7-day verdict); EURUSD skew signals changed 12-01. HOLDING FIX processes are gone; Go to drop its OZ adapters. A suspicious MINT LP feed was noted earlier. IG Fast Path (gold/silver) execution test attempted 2026-12-04, fell back; analysis due for the 12-08 meeting.

## Streams

### fx-skew-jumpy — Kieran: Go price jumps more than peers; FX majors skew rule replaced
status: open · since: 2026-12-01 · last: 2026-12-10
State: Mahi's change-verification routine escalated in #internal-go on 2026-12-10 04:43 UTC: after Nathan's 12-09 04:12Z edits to adjustmentSignalParameters and orderBookRounding on the six pairs, the 1d read shows skew flat ($2.78/M to $2.63/M, control flat) but price quality worse: variation $2.4/M to $3.6/M, availability 79.6% to 71.3% (USDCAD 42% to 26%, USDJPY 74% to 57%), EURUSD spread p50 $9.2/M to $18.4/M, USDCAD variation +70% (control +32%); lag p99 improved 236 to 10 ms. It asks Nathan to reply keep or revert, naming the result that would make him revert. Pricing spiked again on 2026-12-09 (04:01 UTC): Kieran posted an AUDCAD chart and said symbols needed fixing asap and asked Nathan to raise internally how such spikes can be spotted in future ("my number 1 hate"). Nathan made changes by 04:23 and Kieran replied "100x better"; the specific change is not stated. Earlier: on 2026-12-02 Kieran said Go's prices move too much versus IC, Vantage, Fusion, FP and Pepper (AUDUSD jumping non-stop); Shyam cut AUDUSD skew ceiling 0.3 to 0.1 pips. That evening Kieran posted an AI-assisted analysis: Go had the longest 1-minute wicks on six of seven majors (only EURUSD clean), with a near-constant ~0.6 pip whole-quote jump reverting in ~100 ms, which he reads as a mechanical feed or price-filter problem. Root cause per Nathan (2026-12-03): GBPUSD, NZDUSD, USDCAD, USDCHF, USDJPY and AUDUSD were all skewed by the same override; he moved them to a new skew rule (skews less often, smaller magnitude; counterfactual combined skew about -$1.3/M to $2.0/M over 3 days) and told Kieran it is in prod, FX majors excluding EURUSD. Mahi's skew-watch routine posted 1h reads showing skew on the changed pairs roughly flat to slightly lower ($2.79/M to $1.60/M; $2.44/M to $2.00/M) with its control moving the same way; verdict at day 7. Separately the 2026-12-01 EURUSD signal change (IFMS and Flow-thresh-98) took skew from $0.91/M to $2.85/M over two days.
Next: Nathan to reply keep or revert on the 12-09 edits (unanswered at 12-10 08:13 UTC); Nathan to raise internally how price spikes can be detected earlier; to keep monitoring and tuning skew over the next few days; Kieran to confirm the charts look smoother; skew-watch reads at 6h, 1d, 7d.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1796191232467709 https://mahifx.slack.com/archives/C09J1DP2QQH/p1796270094129579 https://mahifx.slack.com/archives/C09J1DP2QQH/p1796790319840599 https://mahifx.slack.com/archives/CNF3WPNSK/p1796877792762929

### mt-feed-data — Go questions Mahi's MT4/MT5 trade-manager connections
status: open · since: 2026-12-09 · last: 2026-12-10
State: On 2026-12-09 Will Rozet asked whether the MT4/MT5 trade manager connections are used day to day. Nathan said they feed no pricing, routing, execution or hedging, only research and client classification. Kieran pushed back (MT5 is 50% of Go's flow, Mahi had not connected to MT5 for months, what is being done with the data given GDPR). Nathan's 12-10 breakdown: trade reports, balance/equity/margin, positions per server and a user report (registration date, leverage, agent ID, lead source, last login IP, account comment); markups blank. He said Mahi can request data per investigation and it is Go's call to keep the connection live. Will said Go will discuss and reply. Data-access sensitivity at the client.
Next: Go to decide whether to keep the MT connections live; Mahi to supply specifics if asked.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1796856075529729 https://mahifx.slack.com/archives/C09J1DP2QQH/p1796863255402309

### lmax-reduce-only — Go asks LMAX_LDN set to reduce only
status: open · since: 2026-12-08 · last: 2026-12-08
State: On 2026-12-08 Will Rozet asked Mahi to put LMAX_LDN on reduce only and said Go will reverse it later that day; Nathan confirmed it was implemented. No reason given in channel.
Next: Go to ask for the reversal; Mahi (Nathan) to revert when asked.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1796762374791669 https://mahifx.slack.com/archives/C09J1DP2QQH/p1796762604484149

### ig-demo-stream — IG DEMO / Fast Path price stream for latency comparison
status: open · since: 2026-10-22 · last: 2026-12-07
State: Go set up an IG DEMO stream (reusing the dormant HRP bridge connection) with improved Spot Gold and Silver latency; it must not feed any models. IG_DEMO was configured in Compass on 2026-11-04 but had no quotes (Go hub rejecting the subscription). On 2026-12-04 Mac said Go would switch IG XAUUSD/XAGUSD to IG's new Fast Path stream via the MAHI_IG connection to test execution, asked for IG to be removed from XAUUSD/XAGUSD pricing/hedging configs (Nathan did) and for analysis of how the DEMO Fast Path pricing performed over the last week, for the meeting next Tuesday (12-08). Will then had Nathan toggle the IG_DEMO MD and orders sessions; they logged on but no prices streamed (an OZ config on Go's side lets the current IG and Demo streams through but not Fast Path). Go reverted its configs and Nathan put IG back as an eligible hedger/order market (06:20 UTC). On 2026-12-07 03:08 UTC Mac asked Mahi to toggle the IG_DEMO feed again and Nathan said he would do it now (outcome not seen).
Next: Mahi (Nathan/quant) to prepare the DEMO Fast Path performance analysis for the 2026-12-08 meeting (if data exists, as the feed had no quotes earlier); Will Rozet to fix the OZ config next week and retry the Fast Path switch (IG will again need removing from XAU/XAG configs first).
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1792629269396489 https://mahifx.slack.com/archives/C09J1DP2QQH/p1796356649767629 https://mahifx.slack.com/archives/C09J1DP2QQH/p1796612913013509

### psm-nfp-review — PSM earned little on Go through NFP
status: open · since: 2026-11-06 · last: 2026-12-04
State: 2026-12-04 NFP (13:30-13:33 UTC) read from Mahi's value-add-moments routine, posted by Will Carter with Nathan as lead: client books $41.2M in 3 min, LR $1,103 ($27/M vs $2/M baseline hour), skew billing counter $801 ($19/M vs $10/M), net Mahi levers $46/M; drivers are XAUUSD in the MU, AU and SC NYC B books. PSM is not mentioned. Marked not client-ready: 6% of release fills flagged off-market, price-path and execution check pending, then hand to client-highlights. Earlier read, 2026-11-06 (corrected): LR $2.3k on $48M ($48/M) across Go B_CLIENTS books, skew flat, but PSM only ~$245 and almost all on XAUUSD ($239); zero on majors, so either PSM is not wired there or did not fire into the release. The first post showed inflated figures (duplicate yieldprofiles rows, yen counted as dollars), corrected in-thread. Internal concern is the pitch that event minutes are where PSM earns for other clients.
Next: Run /psm-health-check on Go (not seen done); complete the off-market fill check on the 12-04 NFP read before any client use.
Refs: https://mahifx.slack.com/archives/CNF3WPNSK/p1793977091543839 https://mahifx.slack.com/archives/CNF3WPNSK/p1796395278633239

### au-lp-migration — LP migration to Go's Australian entity via *_HOLDING markets
status: open · since: 2026-09-08 · last: 2026-12-02
State: Cutover happened at the 2026-11-02 open: Go switched ISPRIME, 26DEGREES, LMAX_LDN (and IG available) to its AU entity and re-pointed FIX sessions; Nathan reports it went smoothly. In Compass the plain market names are now the AU entity and *_HOLDING are the old MU entity. Go has not set up an AU Finalto entity, so all Finalto trading is disabled in config (FINALTO_HOLDING cleared and reopened with other LPs). Unwinding MU positions uses hybridHedgerSubTrading1 (close at _HOLDING) and hybridHedgerTrading1 (reopen at AU LPs), with small residuals closed manually. Will finds this manual (manual adjustments plus hedger restart per symbol/market), asked for a more automated risk upload, and asked how residual currency amounts in the trading book work and whether they need clearing; Go wants ISPRIME_HOLDING, 26DEGREES_HOLDING and LMAX_LDN_HOLDING closed by EOD 11-02. Daria offered the LDN team and Isaac to run instruments in parallel and sweep residual P&L positions into another book so they do not net with hedger risk; Will accepted and asked Erik and Orpheas to coordinate. Isaac confirmed at 12:00 UTC that all positions were moved MU to AU; by 17:20 Erik reported MU LP accounts and HOLDING connections flat and exposure matching Tapaas, with only the AU LP account cross-check left; Will thanked Isaac. On 2026-11-26 Erik asked Mahi to remove the _HOLDING markets from visibility across Mahi now that the LPs have moved; Shyam agreed. On 2026-12-01 Nathan stopped the fixMarketDataHolding1 and fixOrdersHolding1 processes, removed all references from config and both processes from the infra repo (infra deploy CHG-2612-5ETR successful), i.e. the old MU HOLDING FIX connections are decommissioned. On 2026-12-02 William Denny cleared the resulting dashboard alerts (bounced systemStateMonitor), and Will Rozet confirmed Go turned off pricing to the HOLDING connections and will decommission the matching OZ adapters shortly.
Next: Shyam to remove _HOLDING markets from visibility (not yet confirmed done); Go (Will Rozet) to decommission the OZ HOLDING adapters; Go (Erik) to flag any AU LP cross-check issue; answer Will's question on residual currency amounts if still open; Go to set up AU Finalto (no date).
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1788907409824289 https://mahifx.slack.com/archives/C09J1DP2QQH/p1793640007212149 https://mahifx.slack.com/archives/C09J1DP2QQH/p1795719539704819 https://mahifx.slack.com/archives/C09J1DP2QQH/p1796248978053589

### counterparty-blacklist — Blacklist / exclude counterparties on hedge cancels and rejections
status: open · since: 2026-10-12 · last: 2026-11-26
State: Erik asked on 2026-10-12 for account 81259604 to be excluded from iSAM hedging (Kate added it to the blacklist) and whether a background script could auto-blacklist counterparties reaching X rejections; no substantive answer seen. Since 2026-10-21 ISPRIME has cancelled hedges of a single counterparty within ~13ms nearly daily (HEDGING_MODEL_H1_NYC alerts); the H1 hedger retries ISPRIME every ~200ms with no fallback LP until the account is blacklisted. On 2026-10-29 Isaac blacklisted tag 95000689 from ISPRIME and told Go (Orpheas will investigate on Go's side; hedging cancels only, client execution unaffected). Isaac asked internally whether to make this a routine (flag the CP early) or product automation (auto-blacklist a CP on an LP after N zero-fill cancels and route elsewhere); Shyam replied it would be great automated in the product. On 2026-11-24 Will added account 90800487 to the ISPRIME hedging blacklist; on 2026-11-26 Mac asked if the taglist limit was hit as Go still saw hedge attempts, and Shyam showed the cancels were on IG and 26DEGREES (last ISPRIME attempt 11-24 04:37 UTC) since the blacklist is per-LP; Mac accepted.
Next: Mahi to decide routine vs product automation (and answer Erik's auto-blacklist ask); Go to investigate the ISPRIME cancels.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1791819586672009 https://mahifx.slack.com/archives/C09J1DP2QQH/p1793266711610419 https://mahifx.slack.com/archives/CNF3WPNSK/p1793267765705429 https://mahifx.slack.com/archives/C09J1DP2QQH/p1795673251845719

### huf-pnl-hedge — Hedger trades EURHUF to close residual HUF P&L balance
status: open · since: 2026-11-20 · last: 2026-11-20
State: Will asked on 2026-11-20 why 2k EURHUF was sold at ISPRIME on 11-19 with no A HOUSE client HUF flow. Daria explained the A book carries a small realised HUF P&L balance (about -1.05M HUF, roughly -$3.1k) since old HUF hedges closed on 11-12; hedgers watch combined currency positions including P&L currency, so it was treated as open risk and hedged. Will found the residual in Compass and will confirm the logic next week; Daria offered to transfer or convert P&L positions if that is not how Go handles P&L. Same mechanism as residual-currency question in au-lp-migration.
Next: Will to confirm next week whether Go wants P&L currency positions excluded or swept; Daria to look at options if so.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1795151980508259 https://mahifx.slack.com/archives/C09J1DP2QQH/p1795154226865329

### var-decomposition — Go asks why B Book VaR peaked at 3.7m
status: open · since: 2026-11-16 · last: 2026-11-16
State: Erik asked on 2026-11-16 how to decompose VaR or see why it hit 3.7m at ~12:30 GMT. William Denny answered that B Book positions did not change; the jump is the intraday volatility estimate, highest around the 12:30 and 13:30 GMT US data releases (about 1.5m at 10:00, 3.7m in the 12:00 hour, same pattern daily). The book is mainly long USD and CHF against short EUR, GBP, AUD and JPY, with short EUR the largest VaR contributor. Whether Erik is satisfied was not seen.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1794853780078349 https://mahifx.slack.com/archives/C09J1DP2QQH/p1794854680815019

### warehouse-b-account — Warehouse_B trading account and counterparty
status: open · since: 2026-11-13 · last: 2026-11-16
State: Erik asked on 2026-11-13 for a trading account named Warehouse_B; Rory agreed and Nathan actioned it on 2026-11-15. Re-opened: on 2026-11-16 Erik said that on an orders view he needs the counterparty to be Warehouse_B, not the trading account; William Denny said he will check trade positions on that book in Pulse. Outcome not seen.
Next: William Denny to check the book's positions in Pulse and reply to Erik.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1794593076005619 https://mahifx.slack.com/archives/C09J1DP2QQH/p1794833691585409

### radex-risk-split — Radex A/B risk splitting, residual hedges, MeanFin
status: open · since: 2026-07-21 · last: 2026-11-16
State: Radex flow (A_CLIENTS_RA) is soft-classified and risk-split A to B automatically, which ignores clients closing their own trades, so lumpy flow leaves residual LP hedges: XAU on 2026-09-04 (Isaac netted everything into B for now; he floated turning splitting off or fully A- or B-booking Radex; Erik floated re-splitting open exposure when classification changes), and NZDCAD 12m opened in A and closed in B (2026-09-25), resolved by Daria's options (A-to-B move triggers the hedger to unwind, or close via the trading hedger). Mac adjusted into B_CLIENTS_RA_NYC_SPLIT on 09-28; Daria said adjusting directly into B_CLIENTS_RA_NYC is the correct exception to the child-book rule. Go will onboard a new institutional client MeanFin on the Radex session (tag 1 = MEANFIN, same pricing and risk-splitting config); set up, no start ETA, not enabled without notice. On 2026-10-14 Mac asked why Radex skews more than regular clients; Nathan explained the signal config is identical and Radex's wider XAUUSD base spread (0.11 vs 0.07) scales skew, Mac accepted. On 2026-11-16 Kieran asked why the _RA feed (CLIENT_PRICE_RA_NYC) is tighter than the normal feed on AUDCAD (TOB 5x the size at 100k). Nathan's config history shows RA has always been tighter (500k at 0.1 pip vs 100k at 0.8 pip since 2 Jul; 0.4 pip before); Kieran countered the main feed's AUDUSD/USDCAD inputs are tighter and asked if another setting floors the main feed. Nathan then found AUDCAD is configured as a cross driver, so it takes its directly priced spread profile instead of triangulating from AUDUSD/USDCAD.
Next: Nathan to update the team when Go gives a MeanFin start date; Kieran to say whether the AUDCAD cross-driver explanation settles the RA-vs-main gap. The underlying split-versus-closes design problem is not formally decided.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1788528415870089 https://mahifx.slack.com/archives/C09J1DP2QQH/p1790301122048699 https://mahifx.slack.com/archives/CNF3WPNSK/p1791775388999269 https://mahifx.slack.com/archives/C09J1DP2QQH/p1794792905679019

### lp-position-resync — B House carrying LP positions; re-sync to match A Book risk
status: open · since: 2026-11-12 · last: 2026-11-12
State: Will reported 2026-11-12 that total LP positions do not reflect A Book risk: B House holds many LP positions (likely manual hedges from netting between LPs) and asked for a re-sync. Nathan found about $30M USD-equivalent open in B Manual Hedging (largest USDJPY -16.6M) and offered to move it to the A Book; Kieran had Cyprus (Alexandros) check Tapaas against LPs. That evening Erik confirmed Tapaas and Mahi LP positions match and asked for desk help to fix the books; Rory (Mahi) turned the hedger off and booked position adjustments from Erik's CSVs (non-XAUUSD FX, XAGUSD, then XAUUSD after his go-ahead), VaR spiking as expected, with Nathan picking up the XAGUSD balance. Late on 11-12 Will asked Mahi to move B HOUSE USDJPY (ISPRIME +5.87M, 26DEGREES -3.52M, LMAX_LDN -2.35M) to A HOUSE for the hedgers to execute; not yet seen actioned. Whether the hedger was switched back on is not stated.
Next: Mahi (Nathan/Rory) to action Will's USDJPY B-to-A move and confirm the hedger is back on; Go to confirm the USDJPY B-hedge amount.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1794448433301549 https://mahifx.slack.com/archives/C09J1DP2QQH/p1794525431143559

### compass-ui-asks — Go ops asks on Compass/Echo UI (audit search, multi-value filters)
status: open · since: 2026-11-05 · last: 2026-11-10
State: On 2026-11-10 Erik posted again that he still cannot see history (screenshot, likely the same audit search problem; not stated) and Isaac replied Mahi will look into it. On 2026-11-05 Erik reported the Compass configuration audit search returned nothing for Oct/Nov config edits even after a cache clear (Daria could see edits on the same link; Erik sent a screenshot and Daria said she would look again). Erik also asked for comma-delimited multi-value input in Echo's counterparty filter (28 CP ids); Nathan pointed him to the new Compass yield profiles tab, which supports it.
Next: Mahi (Isaac, Daria) to investigate why Erik still sees no config history.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1793908880645829 https://mahifx.slack.com/archives/C09J1DP2QQH/p1794315419688219

### nzdusd-open-spread — NZDUSD too tight at the Monday open after Finalto
status: watching · since: 2026-11-09 · last: 2026-11-09
State: Downgraded to watching: no activity since 11-09; Finalto disabled since AU cutover. Mac said NZDUSD showed a 1.5 point spread at the 2026-11-09 open (after the NZ election weekend), which he thought too tight; other NZD pairs followed the market. Nathan explained benchmark spread logic widens to 1.3x the tightest LP at roll (Finalto at 1.0 pip until 22:01:25), then to 1.5 when the mid dipped below Finalto's and the no-arbitrage protection node stopped the offer going inside Finalto; when Finalto then widened to 17.3 pips Go's price followed. Nathan is reviewing the NZDUSD config versus the benchmark markets. Mac asked for the settings and will review NZDUSD and AUDNZD (where Go's spread stayed in line with other LPs despite tight Finalto) to decide whether NZDUSD logic needs updating; Nathan sent config links (MWMS, BMSL, arbProtection).
Next: Nathan to finish the NZDUSD config review; Mac to decide on any logic change. Finalto is disabled since the AU cutover, so the benchmark LP set may be worth checking.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1794188482158489 https://mahifx.slack.com/archives/C09J1DP2QQH/p1794200213809719

### lr-benign-flow — Published LR also charged on benign counterparties
status: watching · since: 2026-10-27 · last: 2026-10-27
State: Downgraded to watching: no activity since 10-27, internal-only with no client action. Isaac noted that because Go runs published LR, LR also lands on benign flow: the lr-health check on 2026-10-02 flagged 57 benign counterparties charged about $4.6k in total (mostly a few hundred dollars each, largest ~$1.6k). He dismissed the cards as the expected cost of published LR. If Go asks about fills for good clients, a more targeted setup (Infinox approach: penalise toxic flow harder, benign less) could be offered, but it shows up mostly as slippage so needs client sign-off and probably ties into Go's colour-routing work; unclear Go would be interested.
Next: Nathan to decide whether to raise it with Go; no client action.
Refs: https://mahifx.slack.com/archives/CNF3WPNSK/p1793119374681369

### channel-refactor — Regional channel/book refactor and gateway latency
status: watching · since: 2026-08-27 · last: 2026-10-15
State: Downgraded to watching: no activity since 10-15. Isaac created B_FX_20_METAL_50 and mirror A20_FX_20_METAL_50 markup channels (20 $/M FX, 50 $/M metals, 20% risk split to A) and recommended rolling regional books (e.g. B_CLIENTS_AU_NYC) back into B_CLIENTS_NYC before adding more; Erik is testing and will plan at scale, client sign-off on the cleanup plan was not seen. On 2026-10-14 Isaac and Nathan found Go's gateway saturated: ~20 channels make the single CEP thread on clientDistributionGateway1 recompute each tick per channel (~18k updates/s, ~52% from the 10 regional channels), pushing last-look releases past their window. Decision: raise distribution.node.advanced.numberOfCEPThreads first and hold off asking Go to decommission channels. On 2026-10-15 Isaac set numberOfCEPThreads to 2 (pending EOD restart) and, on Liam's suggestion, switched the sharding strategy to counterparty mode; longer plan is remapping by new trading accounts to markup channels, but riskSplitting cannot split by trading account.
Next: confirm effect on last-look release timing after the EOD restart; Nathan to chase Go on the markup/risk-splitting refactor afterwards.
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1787846033418999 https://mahifx.slack.com/archives/CNF3WPNSK/p1792075782283879

### lp-hedging-limits — LP hedging behaviour, NOP limits, clearing positions
status: closed · since: 2026-06-09 · last: 2026-10-06 · closed: 2026-12-07
State: Finalto hedging stopped from 2026-09-01 because its per-LP NOP limit (10m high / 8m low watermark) tripped and stayed tripped (not a config change); Will cut the position. On 2026-10-01 Go put Finalto reducing-only and Shyam adjusted NOP settings; Kate reverted them 10-02 at Mac's request. On 09-28 Mahi cleared a 14.49m over-hedged ISPRIME AUDUSD via arbHedgerSubTrading1 plus an adjustment from B_HEDGING_MANUAL (worked, hedger switched off). USDMXN residual LP positions (09-18): no auto reduce-exposure model, Daria suggested small internalise rules before brokering. On 2026-10-06 Will reported ~70% LMAX_LDN rejection and very little flow; Nathan said hedgers do not rank LPs (best aggregated quote wins; LMAX_LDN gold spread ~8x ISPRIME so rarely competitive) and is investigating the reject rate. No activity since 10-06; closed as stale (LMAX_LDN reject-rate outcome not seen; re-raise if hedging rejects or NOP limits resurface).
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1788419249269449 https://mahifx.slack.com/archives/C09J1DP2QQH/p1790556017984519 https://mahifx.slack.com/archives/C09J1DP2QQH/p1791253970054589

### mint-inventory-book — Gold inventory hedging and the MINT LP
status: closed · since: 2026-08-25 · last: 2026-09-21 · closed: 2026-11-26
State: Go wants Compass to automate hedging excess gold risk above internal limits (inventory book and hedger, possibly an SI-book, plus an unwind hedger); Nathan confirmed a B-book gold hedger to a specific LP is possible. Go onboarded LP MINT CFD (FIX sessions set 2026-09-16). On 09-21 Nathan found MINT's XAUUSD feed looks like a copy of Go's own client price (0.969 mid correlation vs 0.33-0.57 for real LPs, +$0.04 spread, ~6ms lag) and Kieran had described a special relationship where Go can broker at a price they decide; concerns are MINT benefiting from Go's skew and Mahi hedgers picking MINT off. Logged on the wiki; not seen raised with Go in channel. No activity since 09-21; closed as stale (re-raise if MINT feed concern or inventory book resurfaces).
Refs: https://mahifx.slack.com/archives/C09J1DP2QQH/p1787628603910739 https://mahifx.slack.com/archives/CNF3WPNSK/p1789949763533859

## Arc
- 2026-04-23 — All Books tenant profile migration; execution rules use All Books
- 2026-06-10 — Metal crosses and gram gold (GAUUSD, GAUCNH) live; hedging shifted to LMAX_LDN
- 2026-07-21 — B-book risk splitting added for Radex
- 2026-08-27 — A20/B_FX_20_METAL_50 markup channels created
- 2026-09-16 — LP *_HOLDING connections and MINT CFD LP onboarded
- 2026-11-02 — LPs cut over to Go's AU entity; Finalto disabled
