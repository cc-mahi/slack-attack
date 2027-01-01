---
slug: kama-capital
aliases: []
refs:
  vibepulse: null   # no ../VibePulse/.claude/clients/kama-capital.yaml yet
  billing: ../MahiProduct/data/billing/clients.json     # entry: kama-capital
  hosts: ../MahiProduct/data/client-hosts.json          # entry: kama-capital
  wiki: ../MahiProduct/wiki/clients/kama-capital.md
channels:
  internal-kama: C0B6FMU96G2
  mahi-kama-capital: C0B7T6S6D0C
  mahi-kama-config-updates: C0C1L6G37HN
contacts:
  - {name: "Mohamad (Moe) Ibrahim", role: "COO, decision-maker; sets execution rules and LP choices"}
  - {name: "Ali Chayto", role: "dealing; day-to-day on routing, LPs, test trades"}
  - {name: "Jad Hayek", role: "ops / access, whitelisting, Compass users"}
  - {name: "Mahmoud Kleit", role: "built Kama's swap sync tool; on holiday as of 2026-10-09", confidence: low}
  - {name: "Sammy (xrigroup)", role: "third-party consultant helping Kama on SI and tags; pushes SI", confidence: low}
last_catchup: 2027-01-01T08:12:33Z
status: active
---

## Now
Live Compass-managed A Book on XAUUSD (plus HFT and Kama Securities flow); pilot ended 5 Nov and Kama signed the new terms (3-month rolling, volume tiers, futures/CFDs at no extra cost) on 20 Nov. SI parked by Kama (5 Nov) to get CFDs and futures live first: futures in the client DB since 6 Nov (verification due 10 Nov, no result seen), Velocity live in the hedger for FX/XAG/oil, Kama quantity limits applied and test trades passed 12 Nov; on 18 Nov CFD test trades on the skewed, non-skewed and HFT feeds routed correctly and futures tests are next. All markups removed 6 Nov. Open: FX Edge fill delays and PXM timeouts, two Kama orders missing in Compass (21 Dec), new HNR LP connector, node 0 huge-page shortage after the 26.4 move (FutsW1 failed to start 19 Dec, housePositionServer1 crashed 24 Dec; CPU-list fix lands at the 26 Dec reboot), GBPCAD rejects. November value-add report held by Kate (LR cannot go on the page).

## Streams

### tag-blacklist — Moe asks to blacklist a whole LP tag by wildcard
status: open · since: 2026-12-31 · last: 2026-12-31
State: On 31 Dec 07:40 UTC Moe asked whether the LP tag blacklist can take a whole tag prefix (example 42965_*) rather than single tags; Isaac is checking (08:10). Moe edited reference.marketSupport.tagList three times via the admin server between 07:46 and 07:52 UTC. At 08:03 Moe asked Kate for a quick 5-minute call on a few Kama questions; Kate offered the weekly 12 UTC slot and Moe asked for earlier, as soon as possible.
Next: Isaac to answer Moe on wildcard tag blacklisting; Kate to call Moe (earlier than 12 UTC).
Refs: https://mahifx.slack.com/archives/C0B7T6S6D0C/p1798702838928629 https://mahifx.slack.com/archives/C0B7T6S6D0C/p1798704751014469

### fxedge-delays — FX Edge fill delays and cancels via PXM
status: open · since: 2026-11-05 · last: 2026-12-30
State: On 22 Dec 14:11 UTC Ali reported another client timeout and session disconnect (order 012dtfwm1k) and asked whether FX Edge delayed the fill. Kate found one 88oz XAUUSD order sent to FX Edge within 4ms and accepted at once, but the fill came back 1.57s later (13:50:14.642; tag 64 says executed 13:50:13.078, so the report was held); Scope orders over the same PXM session returned in 15-20ms. About 3.5% of Mahi's gold orders to FX Edge since 14 Dec took over 250ms, none on other instruments. Kate warned Kama would be left short 88oz at FX Edge if the client had timed out while the fill was passed back. Ali asked for max waves = 1 on FX Edge; Kate said max waves is pool-wide and would not have helped (single order). Her advice: Kama raise it with FX Edge and PXM (ask PXM when it got the exec report: ~13:50:13.08 means PXM, ~13:50:14.64 means FX Edge or the link); if unfixed, pull FX Edge from the gold pool once HNR is tested, but wait since FX Edge fills about a third of Kama's brokered gold and is often best price. Ali said he will go back to them. Same pattern on 21 Dec: two orders Ali could not find in Compass (client timeout) were under order ID with "-1" appended; William found them cancelled after 3 attempts (max wave 3) to FXEDGE_KL, each taking 150-400ms; Mahi retries straight after each cancel, the firewall is 5s, and no liquidity within the limit ends the retries. Earlier: on 16 Dec a PXM/Edgewater timeout (order 716804: accepted in 14ms, cancel took 3 minutes); every LP order carries a 10ms TTL, PXM re-sends retries as new attempts, Mahi accepts only IOC/FOK; Ali is chasing PXM on why TTL does not stop retries (Rory to reply to his 17 Dec question). On 5 Nov a GBPNZD order took 12s to fill on SOR retries of a delayed FX Edge leg (Cameron Hughes to gather details); on 2 Dec FX Edge removed a ~250ms quote throttle. No decision yet on removing FX Edge from the pool.
On 30 Dec 07:20 UTC Ali reported order 5744828 timing out for the client again and asked Mahi to confirm it is the LP side, as last time (internet path disruption between xcore and the provider: fill in time, execution report delayed); no reply yet.
Next: Mahi to answer Ali on order 5744828; Ali to get FX Edge and PXM answers on 5671924 (exec report timing) and report back; Kama/Ali to get PXM and Edgewater answers on order 716804 and on TTL and retry behaviour; Rory to reply to Ali's 17 Dec question; Kate to monitor FX Edge fills; Cameron Hughes to answer Ali on SOR retry behaviour; decide whether to pull FX Edge from the pool.
Refs: https://mahifx.slack.com/archives/C0B7T6S6D0C/p1793859648388519 https://mahifx.slack.com/archives/C0B7T6S6D0C/p1797414201575719 https://mahifx.slack.com/archives/C0B7T6S6D0C/p1797852043907929 https://mahifx.slack.com/archives/C0B7T6S6D0C/p1798615259667879

### skew-signal-revert — Kate reverts signal parameters to 24 Dec values (internal)
status: open · since: 2026-12-24 · last: 2026-12-29
State: On 24 Dec at 10:28 UTC Kate posted a file named 2-kama-skew-REVERT-to-24-Dec-values.json in #internal-kama ("current signal parameters") and imported config at 10:30 UTC, updating pricing.adjustmentSignalParameters (content and reason not visible). Kate edited pricing.adjustmentSignalParameters again on 29 Dec at 10:43 UTC. Marcus Matthews' autonomous change-verification routine posted a skew watch in #internal-kama at 17:06 UTC: after that edit, published price is flagged against unchanged instruments on spread p50 (GBPUSD 1h $21.39/M to $31.02/M, 6h $23.48/M to $24.61/M; GBPJPY 1h $59.77/M to $68.85/M, 6h $66.31/M to $65.39/M); at 6h the flag is mostly unchanged instruments narrowing. Routine output, not human-reviewed.
Next: Kate to decide on the skew watch flag (the call is hers).
Refs: https://mahifx.slack.com/archives/C0B6FMU96G2/p1798108094306209 https://mahifx.slack.com/archives/C0C1L6G37HN/p1798563968721389

### compass-26-4-upgrade — Compass 26.4 release to Kama
status: open · since: 2026-12-11 · last: 2026-12-24
State: Compass 26.4 (CHG-2612-C6M3, Liam) was staged to go live at the weekend reboot (window 11 Dec 14:00Z to 13 Dec 03:45Z) and Liam told Kama on 11 Dec. By 13 Dec it was marked implemented with 11 of 15 checks pending. hybridHedgerCFD1 did not restart after the 12 Dec 05:36Z patch reboot (first start on 26.4 with Java 25: could not allocate the 2048M heap, node 0 out of huge pages); Noel started it at 06:47Z and all processes run, but node 0 is down to 570 free huge pages, so any node 0 restart is a risk (same cause as gomarkets). It happened again at the 19 Dec 08:44Z reboot: hybridHedgerFutsW1 on trading-1 failed the same 2048M heap allocation (node 0 about 700 free pages since the Java 25 move); Noel started it by hand at 10:29Z (node 0 back to about 1,650 free, roughly 400 spare). On 24 Dec housePositionServer1 crashed after config saves (same node 0 huge-page shortage; CHG-2612-14JJ, ZD-24075): Liam added huge pages on trading-1 (node 0 about 1,700 free, up from 680; a save needs at most about 1,250, untested by a real save) and deployed the CPU-list fix, which takes effect at the Sat 26 Dec 08:40Z reboot. Verification result for CHG-2612-C6M3 not seen.
Next: Watch housePositionServer1 after the next config save and avoid back-to-back saves before Saturday; after the 26 Dec reboot check all processes came back; Liam to close verification of CHG-2612-C6M3.
Refs: https://mahifx.slack.com/archives/C0B6FMU96G2/p1796995465800949 https://mahifx.slack.com/archives/C0B6FMU96G2/p1798079797304989

### portal-pool-view — Moe cannot find liquidity pool screens on the new portal
status: open · since: 2026-12-23 · last: 2026-12-23
State: On 23 Dec Moe asked where Kama can see the liquidity pool and other screens on the new portal and whether they can be shown by default and all screens made visible. William is sending a link and asked which page Moe is on (the liquidity pool view for LIQUIDITY_POOL_LDN, CFD Compass Book).
Next: William to get Moe the right page and answer whether all screens can be shown by default.
Refs: https://mahifx.slack.com/archives/C0B7T6S6D0C/p1798010489003949 https://mahifx.slack.com/archives/C0B7T6S6D0C/p1798011861827409

### hnr-lp-connector — New LP HNR connector request
status: open · since: 2026-12-20 · last: 2026-12-23
State: On 20 Dec Ali asked Mahi to add a connector for a new Kama LP, HonorPro (stream and account MAHI_HNR), to subscribe XAUUSD and XAGUSD on the LLC connection (KL; a new KS FIX later). Kate needs EOD restarts to pick up the new market, asked Ali to confirm the LPs expected live on each connection to avoid overloading it (Ali: FX Edge KL, Scope KL, Velocity KL, Edgewater KS), and edited the market selectors (externalOrder, externalMarketData, reference.externalMarketsSelectors) on 22 Dec 11:20-11:24 UTC. She said market data should be there on 23 Dec so test trades can go that morning; Ali asked for tests on 22 Dec.
Kate ran HONOR_PRO test trades on 23 Dec, turning the hedger off 16:40-16:44 UTC for them and updating ui.orders.manualOrder.marketWhitelist at 16:42; at 20:47 UTC she changed distribution.pools.marketInstrumentOverrides, which flagged that a poolMDAgg and poolSOR restart is needed for LIQUIDITY_POOL_LDN (result of the tests not visible).
Next: Pool restart to apply the HNR change (EOD or intraday); then decide FX Edge in the gold pool (see fxedge-delays).
Refs: https://mahifx.slack.com/archives/C0B7T6S6D0C/p1797748326272679 https://mahifx.slack.com/archives/C0B6FMU96G2/p1798044029851289

### value-add-nov-held — November value-add report held (internal)
status: open · since: 2026-12-18 · last: 2026-12-18
State: Will's routine flagged the November report overdue (due 7 Dec). Kate is holding it: 80% of November's LR was the brokered LR that ran 19-25 Nov, and Moe said on 6 Nov no markup of any kind without approval, so LR cannot go on the page; without it the page is skew of $19.2k ($3.51/M on the B book), which does not stand against the fee. December will be the first report; a hold note was added to the spec.
Next: Kate to produce the December report as the first one.
Refs: https://mahifx.slack.com/archives/C0B6FMU96G2/p1797577696274309 https://mahifx.slack.com/archives/C0B6FMU96G2/p1797592793433389

### futures-cfd-onboarding — Futures and CFDs added to Kama's Compass
status: open · since: 2026-10-29 · last: 2026-12-04
State: Kama want futures and CFDs live (added to the contract at no extra cost, see pilot-commercials). Indices are set up on the pricing model; futures went into the client DB 6-7 Nov (CHG-2611-X9VR, verification due 10 Nov, no result seen); CFD and futures books, hedgers and channels were staged under CHG-2611-G9MP and CHG-2611-0KWV (approved 10 Nov). Velocity is the main CFD LP except oil. On 12 Nov Kate applied Kama's quantity limits and futures, index and oil test trades passed; contract sizes agreed (Kama oil lot 1,000 barrels, min 10 barrels). Hedging: US/UK oil to Velocity, futures and spot indices to Scope, HFT CFD flow to Edgewater; Moe wants no two-way flow with Velocity (Kate to check). On 18 Nov CFD test trades on the skewed, non-skewed and HFT feeds routed on the correct channels; Ali will check futures test trades per feed and give spread feedback. hybridHedgerCFD1 alerted on a duplicate CL1USD hedging rule (18 Nov, no resolution visible). Kate has asked repeatedly (19, 23 Nov) when CFD flow routes to Mahi; Kama are discussing internally. Kama edited execution rules and spread profile via the admin server 23 Nov to 4 Dec (content not visible). Ali (25 Nov) asked about FX Edge test trades for spot indices (unanswered). On 2 Dec Kate asked if Kama are ready to go live with CFDs; Ali would update on 3 Dec (no reply seen in Slack through 7 Dec). Open: decimal places for futures/CFD pricing (unanswered); UKOFUT-F test trade error 'Cannot convert from CO1 to USD' (needs adding to a pricer process, internal).
Next: Kate to answer Ali on FX Edge test trades for spot indices; Ali to confirm CFD go-live on the morning of 3 Dec (Moe/Ali discussing internally), send futures test trades on each feed and give CFD spread feedback; Kate to check the Velocity two-way flow question, resolve the CL1USD duplicate-rule alert, fix the CO1 to USD pricer-process error and get the dp answer; Inald to finish verification (CHG-2611-X9VR); Kate/William to finish CFD and futures books and hedgers (CHG-2611-G9MP, CHG-2611-0KWV), apply Kama's quantity limits, then enable client routing.
Refs: https://mahifx.slack.com/archives/C0B7T6S6D0C/p1793283834284999 https://mahifx.slack.com/archives/C0B7T6S6D0C/p1795087595740039 https://mahifx.slack.com/archives/C0B7T6S6D0C/p1796219930521319 https://mahifx.slack.com/archives/C0C1L6G37HN/p1796391754429929

### nfp-value-add — NFP 4 Dec pricing value-add read (internal)
status: open · since: 2026-12-04 · last: 2026-12-04
State: Will's /value-add-moments read of the 4 Dec NFP release (13:30-13:33 UTC, client books, house perspective): volume $62.8M in 3 min vs $93.6M in the prior hour, LR $0 in both, skew (billing counter) $1,909 ($30/M) vs $898 ($10/M) baseline, driven by B_CLIENTS_LDN XAUUSD. Not client-ready: 4% of release fills flagged off-market, price-path and execution check still pending. The skew figure has no Compass proof view over a 3-minute window (UI gap).
Next: Kate (lead) to run the price-path and execution check, then hand to /client-highlights.
Refs: https://mahifx.slack.com/archives/C0B6FMU96G2/p1796395272965129

### billed-skew-fix — Billed-skew rows fix (CHG-2612-SD40)
status: open · since: 2026-12-03 · last: 2026-12-03
State: Liam self-approved CHG-2612-SD40 (analytics: fix billed-skew rows, widen tuple column; 3 Dec 14:00-15:00 UTC), implemented 15:07 UTC and now verifying (4 of 4 checks pending, Liam to verify by 7 Dec). At 16:31 UTC Liam deleted analytics.billedSkewProfile.persist on Kama via the admin server, so per-trade billed-skew rows are no longer persisted there until the key is set again.
Next: Liam to complete verification by 7 Dec.
Refs: https://mahifx.slack.com/archives/C0B6FMU96G2/p1796305226597559 https://mahifx.slack.com/archives/C0C1L6G37HN/p1796315465821889

### lp-pool-expansion — LP pool and hedging markets, KL/KS connectors
status: watching · since: 2026-09-21 · last: 2026-11-30
State: Pool started as Scope only; FXEdge and Arts joined after test trades (5-6 Oct), Arts was pulled for latency. On 14-15 Oct Star and Velocity were added; Moe's final list: LIQUIDITY_POOL_HFT_LDN = Edgewater_2_KS, MAS_Toxic_KS, Scope_Toxic_KL; LIQUIDITY_POOL_LDN = Edgewater_2_KS, Scope_KL, MAS_KS, FX_EDGE_KL. Fusion, Arts and Star are subscribed but not in the pools. Removing a market from a pool is dynamic; adding one needs a restart (EOD, or intraday on request).  MAS Markets was removed from all pools on 21 Oct (see mas-xau-removal). On 9 Nov Ali asked to test Velocity (FX only for now; not to be used for XAUUSD until CFDs/futures are live). Kate's EURUSD and XAGUSD tests filled on Velocity and she put it in the hedger for FX and XAG.
On 30 Nov Ali asked whether Mahi uses connector MAHI_EDGEWATER_11 (Kama Securities); Kate said it maps to EDGEWATER_KS and was used in price formation but not execution, Kama planned to turn it off, and after pricing config edits (referencePriceMarketSelectors, 14:07-14:16 UTC) Kate confirmed at 14:25 UTC that EDGEWATER_KS is no longer used in pricing formation. Kama use only Edgewater 2 KS.
Next: Downgraded to watching (no activity since 30 Nov; pool changes now run through hnr-lp-connector). Kate to confirm Velocity is in the LDN pool after the EOD restart; Ali to flag when Star is ready for test trades.
Refs: https://mahifx.slack.com/archives/C0B7T6S6D0C/p1789990153651149 https://mahifx.slack.com/archives/C0B7T6S6D0C/p1796048740203519

### xau-execution-style — Broker vs Broker First, HFT book and markup
status: watching · since: 2026-09-21 · last: 2026-11-13
State: A 21 Sep cancel burst led to Kama moving all A_CLIENTS to Broker First (29 Sep). HFT flow got its own book and hedgers (30 Sep); markups of $20/M HFT and $10/M A Book internalised flow were agreed 1 Oct and set via MultiChannelConfig 2 Oct. On 17 Nov Kate removed the MCC rules routing toxic A-book flow to a default channel (Broker First no longer set). Kate asked (30 Sep) Kama to turn off PXM sweep/boost; no outcome visible. On 15 Oct Kama asked for Broker (not Broker First) over high-impact news; Moe set twilight and roll flow to Broker. Execution rules cannot be day-specific. On 21 Oct FOK orders (21:00-23:00 UTC) expired as no HFT-channel LP accepted FOK; Kate set reference.marketSupport.FOK across the board. Kama staff edited distribution.executionRules repeatedly (22 Oct to 13 Nov, and 23 Dec; content not visible). The agreed $20/M and $10/M markups were removed on 6 Nov (see markup-removal).
Next: Mahi to confirm whether news criteria can be added to execution rules.
Refs: https://mahifx.slack.com/archives/C0B7T6S6D0C/p1790009143944299 https://mahifx.slack.com/archives/C0C1L6G37HN/p1793098819391439 https://mahifx.slack.com/archives/C0C1L6G37HN/p1794578047239229

### markup-removal — Moe orders all markups removed
status: watching · since: 2026-11-06 · last: 2026-11-06
State: On 6 Nov Moe told Kate to remove any markup on the system, saying nothing like this should happen without Kama approving it and that Kama only marks up its own clients; Kate removed all internalise and broker markups (markupProfiles edits 12:45-12:52 UTC). Kate explained the internalisation markup (agreed 1-2 Oct) also hit brokered trades, since brokered fills peg to the channel price. Moe and Ali acknowledged; HFT and A-book internalised flow now carries no markup, which may affect the A/HFT economics in the SI and pilot-commercials discussions.
Next: Downgraded to watching (no activity since 6 Nov). Kama to confirm any markup they do want, via explicit approval.
Refs: https://mahifx.slack.com/archives/C0B7T6S6D0C/p1793969043880159 https://mahifx.slack.com/archives/C0B7T6S6D0C/p1793970050098779

### gbpcad-quote-block — GBPCAD rejects at market open (quote blocked)
status: watching · since: 2026-11-06 · last: 2026-11-06
State: On 6 Nov Ali asked Mahi to check the reject reasons on GBPCAD at the market open the night before: Kama's logs show quote blocked and he thinks Scope was not quoting then (screenshot only). No reply yet.
Next: Downgraded to watching (no activity since 6 Nov). Mahi to diagnose and reply.
Refs: https://mahifx.slack.com/archives/C0B7T6S6D0C/p1793948581789389

### si-and-risk-golive — Risk-management go-live and SI
status: watching · since: 2026-09-15 · last: 2026-11-05
State: Risk go-live began 2026-09-14 but the first A Book client switched off after a position-rec scare and an SOR restart that tripped PXM's firewall; flow came back 17-23 Sep. Mahi view (Andrew, Will): flow with Kama in aggregation (e.g. Star, tag 42060) is not SI material. Kate's SI sims (22-26 Oct): Compass-good flow beat A-booking by about $400k, other flow did not reliably, and the gain leaned on four HFT-routed logins and tag 42060. On the 29 Oct call Kama were disappointed; Kate said hardly any accounts are round-trip, so Mahi is likely in aggregation. Kama wanted their own tags and to exclude a few physical gold hedgers (Moe to send list). Kama also wants to add 26degrees and ISAM and asked for anonymised reject-rate data from other clients; Kate recommends giving no figure and offering to measure on Kama's own flow (no sign it was sent). On 5 Nov Kate posted follow-up SI analysis on the 51 logins using sub tags (proposal: 2h time box, no cap; about +$476k vs A-book, $16M peak). On the 5 Nov call Kama chose to park SI and get CFDs and futures live first, since new clients are arriving and they want to see that flow; they can go live later and review new tags in real time. Kama want FX and XAG flow sent to Velocity (tested 9 Nov, see lp-pool-expansion).
Next: Downgraded to watching (SI parked by Kama, no activity since 5 Nov); revisit once CFDs/futures are live; Moe to send the physical-hedger exclusion list if SI resumes; Kate to reply on reject rates (recommended: no number).
Refs: https://mahifx.slack.com/archives/C0B6FMU96G2/p1789482321712589 https://mahifx.slack.com/archives/C0B6FMU96G2/p1793275423756799 https://mahifx.slack.com/archives/C0B6FMU96G2/p1793877406602359 https://mahifx.slack.com/archives/C0B6FMU96G2/p1793883514943189

### cross-pricing-spreads — Direct cross pricing and spread control
status: watching · since: 2026-10-29 · last: 2026-11-02
State: Quiet since 2 Nov, no Kama feedback on the crosses; downgraded to watching. GBPNZD looked wider than Ali's provider (29 Oct) because crosses were triangulated from the wider SNGLDN driver spreads; on 29 Oct Kama asked to price crosses directly with Kama setting the level. On 2 Nov Kate went live with 19 directly priced crosses (JPY, AUD, NZD, CAD, CHF and EURSGD crosses; 19 total), uploaded to pricing.spreadprofile (12:11-15:24 UTC). Each cross has its own base spread per size tier and timezone; two non-dynamic floors (Benchmark Minimum Spread, Market Width Minimum Spread) stop the price being tighter than the LPs, so cutting base spreads below them shows no change. Hedging is unchanged and still goes through the drivers.
Next: Kama to tune base spreads and report crosses or sessions still flagged by clients; Kate to review the market-widening config if Kama wants tighter than the LP floor.
Refs: https://mahifx.slack.com/archives/C0B7T6S6D0C/p1793258682451549 https://mahifx.slack.com/archives/C0B7T6S6D0C/p1793640066486849

### orders-missing-timeout — Orders Ali cannot find in Compass after client timeouts
status: closed · since: 2026-12-21 · last: 2026-12-21 · closed: 2026-12-23
State: merged into fxedge-delays.
Refs: https://mahifx.slack.com/archives/C0B7T6S6D0C/p1797839857954669 https://mahifx.slack.com/archives/C0B7T6S6D0C/p1797852043907929

### slippage-gold-drop — Kama query on gold sell slippage in a sharp drop
status: closed · since: 2026-11-25 · last: 2026-11-25 · closed: 2026-12-30
State: No activity since 2026-11-25; assumed resolved or dormant (closed in stale review 2026-12-30). On 25 Nov Ali asked Mahi to check slippage on a set of XAUUSD sells (screenshot only). Kate found all were during a ~$23 drop in 30s at 11:58:47-11:59:16 UTC. MT5 market orders fill at the better of start or end of a short last-look window; most filled at or near arrival bid, the two at 11:58:48 filled $1.30-1.50 lower. The requested prices were Mahi's bid 120-180ms before arrival while the Kama-bridge round trip is a few ms, so she suspects a delay between Mahi price reaching MT5 and the order reaching the bridge and is checking Mahi's side too. A-book orders went straight to FX Edge, held 670-800ms and filled $1.40-1.90 below arrival; a further $0.50-0.90 was liquidity reduction, applied to orders passed to the market since 19 Nov.
Refs: https://mahifx.slack.com/archives/C0B7T6S6D0C/p1795611790972399 https://mahifx.slack.com/archives/C0B7T6S6D0C/p1795627379373449

### rate-limit-rejects — RATE_LIMIT_EXCEEDED rejects on a rapid-fire A-book client
status: closed · since: 2026-10-30 · last: 2026-11-25 · closed: 2026-12-30
State: No activity since 2026-11-25; assumed resolved or dormant (closed in stale review 2026-12-30). On 30 Oct Ali showed a client's market orders rejected with REJECT_SYSTEM_ERROR RATE_LIMIT_EXCEEDED (counterparty sending consecutive trades, XAUUSD, via the Mahi_Nonskewed_A provider). Isaac explained these come from a per-counterparty throttle of 150 trades per second, set Compass-side and adjustable per counterparty on request. Internally Isaac noted the same counterparty is machine-gunning market orders that are brokered with no LR collected, and suggested turning on brokered liquidity reduction (distribution.liquidityThrottle.brokeredLiquidityReduction). No Kama reply on raising the threshold, and On 19 Nov 09:50 UTC Kate edited distribution.liquidityThrottle.brokeredLiquidityReduction on Kama (content not visible; possibly acting on Isaac's suggestion), and edited liquidityRefreshProfiles.perchannel at 10:30 and 11:35 UTC.
On 25 Nov 17:12 UTC Kate edited distribution.liquidityThrottle.brokeredLiquidityReduction again (content not visible).
Refs: https://mahifx.slack.com/archives/C0B7T6S6D0C/p1793354921588429 https://mahifx.slack.com/archives/C0C1L6G37HN/p1795626757877579

### roll-stp-rejects — Market order cancels over roll (no HFT-pool liquidity)
status: closed · since: 2026-10-29 · last: 2026-10-30 · closed: 2026-12-30
State: No activity since 2026-10-30; assumed resolved or dormant (closed in stale review 2026-12-30). On 29 Oct 21:33 UTC Ali reported market order rejections. Shyam explained they were cancels over the roll: all flow goes STP under the 'STP: Twighlight and Roll' execution rule and can only fill from the HFT pool (EDGEWATER_2_KS and SCOPE_TOXIC_KL), and neither LP had a price, so orders came back not marketable and expired. Shyam offered to make pricing go indicative when there is no LP liquidity; Ali declined on 30 Oct (not worth the risk) and asked whether twilight/roll STP is also set on the HFT channel (screenshot only, unanswered).
Refs: https://mahifx.slack.com/archives/C0B7T6S6D0C/p1793309589660289 https://mahifx.slack.com/archives/C0B7T6S6D0C/p1793341714371219

### position-rec-nop — LP/client position reconciliation and NOP limits
status: closed · since: 2026-10-02 · last: 2026-10-27 · closed: 2026-12-30
State: No activity since 2026-10-27; assumed resolved or dormant (closed in stale review 2026-12-30). On 26-27 Oct Kate asked Kama for LP position snapshots over roll and at EOD; Jad said Kama's set-up cannot split positions into the Compass format, Kate said per-LP is enough since markets are grouped for NOP limits, and Jad sent the 27 Oct EOD file. Nathan compared it with Compass' roll snapshot: instruments missing from the file are flat at that LP (Jad confirmed; e.g. a -29k EURGBP adjustment), plus XPTUSD 86 at Scope; Nathan is applying the adjustments in Compass. Unreconciled positions earlier blocked the hedger (see nop-hedger-outage), so NOP limits were removed. Only apply NOP limits on reconciled positions.
Refs: https://mahifx.slack.com/archives/C0B7T6S6D0C/p1791557796452229 https://mahifx.slack.com/archives/C0B7T6S6D0C/p1793145150334519

### nop-hedger-outage — 19 Oct unhedged XAUUSD, SOR crash, VaR alerting
status: closed · since: 2026-10-19 · last: 2026-10-21 · closed: 2026-12-21
State: From about 06:58 UTC on 19 Oct the hedger stopped clearing XAUUSD, most likely blocked by per-LP NOP limits running against unreconciled positions (Kama had posted positions in a thread, so they were missed); VaR hit about 146k (26,000oz unhedged) and Kama raised it at 07:31. At 07:35 Isaac deleted risk.nop.perPB to unblock the hedger; a missing null check crashed liquidityPoolSOR and the hybrid and arb hedgers, ten XAUUSD orders sat open 6-9 min and Kama's 180s timeout disabled Mahi as provider until about 07:51. Fix (null guard in MarketGroupTradePositionNOPTracker) is on release/26.4 and 26.3, not yet deployed; until then do not delete NOP keys on Kama (set marketListNOPConfigs to [] or raise watermarks). All NOP limits were removed on Ali's request. Kate set a sustained critical-VaR alert and, on 21 Oct, a Kama notifications channel.
Closed: no activity since 21 Oct; assumed resolved. The null-check fix is on release/26.4, which went live at Kama on 13 Dec (deployment of the fix itself not confirmed in Slack).
Refs: https://mahifx.slack.com/archives/C0B7T6S6D0C/p1792395096025849 https://mahifx.slack.com/archives/C0B6FMU96G2/p1792397763936839 https://mahifx.slack.com/archives/C0B7T6S6D0C/p1792572412812379

### lp-timeouts-pxm-unsub — LP latency and timeouts triggering PXM unsubscribes
status: closed · since: 2026-09-15 · last: 2026-10-19 · closed: 2026-12-21
State: Recurring pattern: an order sitting unanswered trips PXM's firewall timeout and PXM unsubscribes XAUUSD on Kama's price sessions with no automatic resubscribe (15 Sep SOR restart; 2 Oct misconfigured MCC restart; 19 Oct, see nop-hedger-outage). On 19 Oct Kate recommended keeping the 180,000ms timeout and having PXM reject the client order on a pending-leg timeout while keeping the provider enabled; Moe says PXM disables the provider on timeout, Moe will ask PXM. Kate will give notice of planned restarts. Mahi: never resend an open order (double-fill risk); hardTimeoutLength can strand risk.
Closed: no activity since 19 Oct; assumed resolved. PXM timeout and retry behaviour is now tracked in fxedge-delays.
Refs: https://mahifx.slack.com/archives/C0B6FMU96G2/p1791257314493849 https://mahifx.slack.com/archives/C0B7T6S6D0C/p1792409733558559

### brokered-flow-review — Brokered vs internalised flow review (internal)
status: closed · since: 2026-10-16 · last: 2026-10-16 · closed: 2026-12-17
State: Closed, no activity since 16 Oct; assumed resolved. Roll/twilight brokered XAUUSD kept $14.2/M vs about $1.7/M if internalised, so brokering is right there; 40874_30033000 was the only steady internalise candidate.
Refs: https://mahifx.slack.com/archives/C0B6FMU96G2/p1792160321472259 https://mahifx.slack.com/archives/C0B6FMU96G2/p1792165670366029

## Arc
- 2026-06-02 — Deal accepted; pilot agreement signed 2026-06-08
- 2026-08-05 — B Book flow live on Compass (pricing and execution)
- 2026-09-14 — Risk-management go-live (A Book), interrupted and restored 17-23 Sep
- 2026-09-23 — Kama Securities MT5 A/B flow routed to Compass
- 2026-09-29 — Almost all Kama connectors routed to Compass; HFT clients added; VaR raised to 2,000
- 2026-11-20 — Kama signed post-pilot terms
- 2026-12-13 — Compass 26.4 released to Kama at the weekend reboot
