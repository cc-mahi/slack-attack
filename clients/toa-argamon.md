---
slug: toa-argamon
aliases: []
refs:
  vibepulse: ../VibePulse/.claude/clients/toa-argamon.yaml
  billing: null                     # no billing entry
  hosts: ../MahiProduct/data/client-hosts.json            # entry: toa-argamon
  wiki: null                        # ../MahiProduct/wiki/clients/argamon.md is referenced in Slack but not checked here
channels:
  internal-argamon: C06U76A7ZJR
  mahi-argamon-operations: C06TW3D8NMV
  mahi-argamon-trading: C083GP5F1CL
  internal-toa-ops: C035H1VNCAD
contacts:
  - {name: "Tom McLean", role: "Argamon analyst; day-to-day contact in mahi-argamon-operations (client queries, crypto outages)"}
  - {name: "Levi Ulman", role: "Argamon ops; FIX connectivity (Centroid, PXM, Jump), give-ups, bridge migration lead"}
  - {name: "Elan Bension", role: "Argamon senior; decision-maker on spreads, LP/pricing config, PXM move"}
  - {name: "Hafiz Mehmood", role: "Argamon analytics; Analytics_Position / TradePosition table requests"}
  - {name: "Maitrya Anupam", role: "Argamon; raises rejects in mahi-argamon-trading, copied on bridge migration"}
  - {name: "Mo Srouji", role: "Argamon; supplies MT5 equity/report exports"}
  - {name: "Jem", role: "Argamon exec (also 'Jeremy'); on weekly strategy calls with Elan, Daria and Shyam; surname unknown", confidence: low}
  - {name: "Joanna Theofanous", role: "Argamon ops; no activity seen in window", confidence: low}
  - {name: "Alexander Karnadi", role: "Argamon analytics/reconciliation; no activity seen in window", confidence: low}
last_catchup: 2026-12-04T08:16:46Z
status: active
---

## Now
Argamon is the NY retail tenant (Mahi) plus Toa-hosted LDN/CHI/APN1 boxes (insti, hedging, crypto). Weekly calls with Jem/Elan/Daria/Shyam drive the agenda: 500:1 leverage and more risk held, so Mahi runs sims and rolls CFDs/indices into Compass with internalisation and skew.
Argamon is moving connectivity from Centroid to PrimeXM; the NY4 Cboe X-connect went in over 11-27/29 and Cboe has been connected since 12-01 (test trades pending). Compass 26.4 is on LDN/CHI/APN1; NY was staged for the 10-10/11 weekend restart (outcome unconfirmed).
On the 12-01 call (68k Nov PnL, best since June) Argamon agreed XAU PSM to prod, tighter LR and G8 cap 500k to 1M; all three went live 12-02 00:58Z. Cboe passive XAU hedging pilot went live 12-03 and is being tuned. Open operational threads: Jane St 'quote not found' rejects via Reactive, CHI hedger breaches/CBOE state mismatches, LDN insti pricer reference-market gap, B2PRIME XAU increment rejects.

## Streams

### cfd-indices-rollout — CFDs and indices into Compass (NY4)
status: open · since: 2026-08-24 · last: 2026-12-04
State: On 12-04 (04:17Z) Shyam raised maxVar on CFDs from 300 to 1000 as flow looks softer: est. 10% less hedging and +$1.7/M on internalised flow (about $100-150/wk). On 11-26 Shyam raised CFD skew (DOW, NDX, SPX, G30) from 0.35 to 0.45 of the benchmark spread, est. $150/week uplift, to be watched for arbing; the flow-price-thresh signal looks optimal. Indices (NDX, SPX, DOW, G30) moved from Jump STP to Compass in September (G30EUR 09-10, others 09-11), with CFD internalisation from 09-23 and skew sizing raised from 0.25x to 0.35x on 10-08. A "Broker CFDs - Large" rule brokers trades above $500k.
Next: Shyam to monitor arbing at 0.45x and the maxVar 1000 effect; Daria to see whether PSM suits indices.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1787541873458239 https://mahifx.slack.com/archives/C06U76A7ZJR/p1789003323456489 https://mahifx.slack.com/archives/C06U76A7ZJR/p1791422519718139 https://mahifx.slack.com/archives/C06U76A7ZJR/p1796357864343209


### xau-spread-lr-psm — Wider gold spreads via higher LR and PSM beta
status: open · since: 2026-11-17 · last: 2026-12-03
State: Shyam's 12-03 (20:58Z) read, two days after XAU PSM went live on NY: publishing 0.16c tighter on average over 23h and charging 2.2c more at fills than the old setup, about $3/M extra (~$1k so far). Shyam is extending the same signal set to the beta XAU markets: the CLIENT_PRICE_BETA_NYC XAU rule got the retail rule's seven entries at 03:17Z on 12-02 (1d read: XAUUSD -$0.03/M on $3.62bn to $0.86/M on $1.58bn, control $0.21 to $0.30/M, billing counter, house perspective), and at 20:50Z he set a 60s defensive hold on the six FMR widening entries and moved tightening to PricingModelRelative on the beta retail XAU rule (reads pending). Shyam implemented the approved changes at 00:58Z on 12-02: XAU PSM live in prod, LR tightened to Toa's settings (0 burst, 62.5k/s refill, 1.5x vol multiplier, $250/m cap). On the 12-01 call (Shyam's notes) Jem and Elan were happy to move XAU PSM into prod and tighten LR further, with no client complaints and execution fine; November was a solid 68k PnL, best month since June. On 11-26 Shyam's PSM sim showed +$5.4k over 3 months (about +$1.05/M). On the 11-17 call Jem and Elan agreed they need wider gold spreads to be profitable on gold. LR on XAU was tightened that evening (Daria, 22:06Z) from 500k surplus / 250k per 500ms to 150k surplus / 75k per 500ms, as Shyam proposed and Jem tightened further. They will go harder on LR for bursty flow (no big-client complaints since Toa LR went to $15/M; retail is $4/M), ramped incrementally. They are happy with the 6-12c spread range on beta XAU with PSM. Absorbs the old xauusd-hedging thread.
Next: watch gold spread and LR outcome after the 12-02 prod change; no complaints expected.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1794887022544449 https://mahifx.slack.com/archives/C06U76A7ZJR/p1796173104204139 https://mahifx.slack.com/archives/C06U76A7ZJR/p1796331495836899


### ny-order-cancels — Cancel volume from XAU signal pull-away
status: open · since: 2026-12-03 · last: 2026-12-03
State: On 12-03 (02:29Z) Shyam found NY was sending many order cancels and raised the signal pull-away hold from 50ms to 3s to cut orders and cancels. Daria (05:30Z) pointed to a monitoring.orderRejects.externalOrders override to suppress cancel alerts for "cancel request was processed successfully". Shyam also has MahiProduct PR 340 open (unable to merge) to make Skew watch stop reading beta prices, to stop the noisy routine posts.
Next: Shyam to watch cancel volume; Shyam to get PR 340 merged.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1796264951401449 https://mahifx.slack.com/archives/C06U76A7ZJR/p1796275830857659?thread_ts=1796264951.401449


### gts-hrp-nwm — HRP LP sessions wound down in favour of NWM/NWPB
status: open · since: 2026-10-27 · last: 2026-12-03
State: Shyam repointed the NY pricing config from JANE_RCTV_HRP_1 to JANE_RCTV_NWPB_1 at 21:47Z on 12-02 (arb protection, benchmark and market-width min-spread rules, reference selectors for AUDCAD, EURJPY, USDILS, USDMXN, USDZAR, XAUUSD; CHG-2612-3B6Z, ZD 23870); same Jane stream under the NatWest PB name, 6h read fine. Revert if NWPB_1 stops ticking or spreads shift without market cause. Levi asked on 12-01 (21:51Z) to replace JANE_RCTV_HRP_1 with JANE_RCTV_NWPB_1 in all NY pools after testing it; no reply yet. Test trades to Jane over NWPB (JANE_RCTV_NWPB_1) succeeded early 12-01 (Shyam); all HRP Jane usage moves to NWPB pending Jane confirming their side. On 11-29 Shyam switched GTSX_RCTV_HRP_1 to GTSX_RCTV_NWPB_1 (CHG-2611-9CS8) as GTS no longer arrives over HRP; Toa CHI XTXM moved to NWPB_1 on 11-26. Levi's 11-11 pool changes moved HSBC, UBS, NWM (and JLQD) to NWPB. On 10-27 13 trades went to GTS via NWM after NY Compass kept sending to the retired GTS_HRP; Argamon booked them manually and Compass keeps them under GTSX_RCTV_HRP_1, so per-LP reconciliation needs a mapping. There is no GTS via NWM market in Compass. On 10-28 JPM and HSBC moved to NWPB feeds (Levi to decomm unused _2 and HRP feeds); HSBC market data is to be restarted at EOD.
Next: Mahi to replace JANE_RCTV_HRP_1 with NWPB_1 in all pools; GTS to enable NWPB so GTS prices arrive; Mahi to confirm the NY pool changes were applied; Argamon to say whether they want a GTS via NWM market in Compass; Mahi to restart HSBC market data at EOD and confirm prices stream.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1793062310809789 https://mahifx.slack.com/archives/C083GP5F1CL/p1794365783062669 https://mahifx.slack.com/archives/C083GP5F1CL/p1796161881524019 https://mahifx.slack.com/archives/C06U76A7ZJR/p1796273024134399?thread_ts=1796251706.463189


### cboe-maker-session — Argamon requesting Cboe ECN Maker session
status: open · since: 2026-11-05 · last: 2026-12-03
State: At 02:10Z on 12-04 Shyam switched the pull-away signal for Cboe passive hedging from OR-IMI-IMS to SIGN-ADAPT-IMI (about 250 vs 17,000 direction flips/hr; +28 vs +6 $/M mid move its way at 1s over 20 trading days) and will monitor markouts. The new CBOE-TOB placement profile made the parquet writer Lambda fail every 15 min from 23:06Z on 12-02 (PASSIVE_HEDGER_PRICE persisted twice); Arun's fix (drop it from marketdata.persistedMarketsSelectors, restart the persister at EOD) was done by Shyam on 12-03, no data lost. Cboe XAU hedging pilot went live by 12-03 00:21Z: a new passive CboePassive rule on the HRP hybrid hedger rests up to 75 oz once gold risk is 27 oz+, joining Cboe's best bid/offer without crossing, only on the side the OR-IMI-IMS signal allows, with a 4 orders/s throttle; first fill (53 oz) was +$64/M at inception and -$126/M by 500ms, so Shyam is monitoring and tuning. Levi said on 12-01 Cboe is tested and ready for trading and asked how to add it to hedging; Shyam is looking at how Toa uses it and will implement similar (Cboe passive hedging was added per the 12-02 client-call notes). Cboe has no formal minimum size (under 100k base units pays a $1 fee, not metals; metals whole ounces only). Beeks' X-connect went in over 11-27/29 (NOCINT-863225) and Cboe has been connected since 12-01; the market data session flapped on 11-30 and has been stable from 12-01 00:03Z after two Mahi-side settings. Argamon accepted the quoted 99 GBP/month for the hidden peg setup (11-24).
Next: Shyam to tune the CboePassive rule from early fills and watch markouts on the new signal; Levi checking with HRP and CBOE whether it can be called live.
Refs: https://mahifx.slack.com/archives/C083GP5F1CL/p1793840550520559 https://mahifx.slack.com/archives/C083GP5F1CL/p1796169443252949 https://mahifx.slack.com/archives/C06U76A7ZJR/p1796350255360019


### chi-hedgers — Toa CHI hedger breaches and CBOE state mismatches
status: open · since: 2026-08-03 · last: 2026-12-03
State: hedgerCBOE1 at Toa CHI keeps going down on PnL firewall breaches (about weekly since 10-30, twice on 12-03: Cameron restarted it after 10:54Z (-3.0M in 24h on HRP_HEDGING_MODEL_CBOE_CHI) and 13:12Z (-3.06M), clients net flat so the loss sits in the hedging book, and it may keep tripping until the morning's loss leaves the 24h window around 10:50Z on 12-04; earlier 11-25, 11-23, 11-12, 11-05, 11-04) and is restarted by whoever is on call; limits keep being raised (11-25 hourly -2m to -2.5m by Isaac Dann; 11-05 realisedPnlLimitPerDay to -3M; 11-04 hourly 1.6m to 2.2m, Daria suggests reviewing the sweep config). Toa says the firewalls see only the hedger side, so restart is fine when net PnL is healthy, and limits will be raised further if it continues. ordersCboe1 state mismatches (price 1.32503 vs 1.325) were referred to CBOE via Argamon; Lee had a code fix ready in the week of 09-29. ordersCOMEXMarex1 was awaiting a fix (09-27).
Next: Mahi to review the CBOE sweep config and firewall limits (and the 12-03 CBOE hedging-book losses, possibly linked to the new passive hedging); Lee to confirm the CBOE state-mismatch code fix shipped and ordersCOMEXMarex1 fixed.
Refs: https://mahifx.slack.com/archives/C035H1VNCAD/p1785757251842839 https://mahifx.slack.com/archives/C035H1VNCAD/p1791982032259119 https://mahifx.slack.com/archives/C035H1VNCAD/p1793838638143019 https://mahifx.slack.com/archives/C035H1VNCAD/p1796303941295579


### retail-leverage-risk — Argamon wants 500:1 leverage and to hold more risk
status: open · since: 2026-08-31 · last: 2026-12-02
State: The G8 internalisation cap went from 500k to 1M at 00:58Z on 12-02 (agreed on the 12-01 call by Jem and Elan ; about 2k uplift last month, a 2M cap would have lost about 14k in sim, so monitor closely). Will Carter posted the November value-add report on 12-01 and Shyam signed it off on 12-02 with edits (PR 333; email draft still has October labels). Shyam's 11-30 B-book review concluded holding B-book-classified flow longer does not earn more: every option tested loses or depends on direction and a couple of big accounts, and accounts look best just before classification; better levers are gold hedge cost (about $19/M on $3.2B hedged) and pricing. Classification whitelist review is a TODO. On the 11-23/24 call Jem wanted to try full B-book for some tags; Shyam to sim SI on them. On 11-09 Shyam extended the capped internalisation to CNH/ZAR/SGD/MXN (250k cap); Argamon asked for more internalisation and a gold strategy review (losing on reval). Argamon wants 500:1 leverage vs 100:1 now and to hold more risk, with no timeline; open to holding past 500k for soft CPs. The G8 cap profile dates from 10-21 (replay +$62k; rollback swaps instrumentToProfileMappings G8-Cap to G8 and restarts hybridHedgerHrp1). Argamon also runs a prop-style challenge business outside Compass.
Next: Shyam to monitor the 1M cap, run the classification whitelist review, review gold internalisation strategy and fix the November email draft; William Denny to monitor retail PnL on the cap.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1788152543060319 https://mahifx.slack.com/archives/C06U76A7ZJR/p1796075811887899 https://mahifx.slack.com/archives/C06U76A7ZJR/p1796173104204139


### jane-quote-not-found — Jane St GBPCHF rejects via Reactive ("quote not found")
status: open · since: 2026-12-01 · last: 2026-12-02
State: On 12-01 Levi reported Jane St (via Reactive, JANE_RCTV_HRP_1) rejecting GBPCHF orders with "cancelled retry #1: quote not found"; they eventually filled. Daria explained a fully consumed Jane quote stays up, Reactive cancels further orders at that price, and Compass keeps sending as the quote was never cancelled. Mahi is reviewing pool options to route elsewhere after excessive cancels. Shyam asked Levi on 12-02 to check with Jane via Reactive whether quotes can be pulled once filled (came up last year); Levi will raise it.
Next: Levi to raise with Reactive and report; Shyam to ask dev about options on the Mahi side.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1796163309036039 https://mahifx.slack.com/archives/C06TW3D8NMV/p1796190948199659


### pxm-hrp-dropcopy — PrimeXM drop copy legs vs ATFX aggregate at HRP
status: open · since: 2026-11-24 · last: 2026-12-01
State: On 12-01 a manual 1k EURUSD trade to CBOE_HRP_1 (05:49Z) filled but HRP rejected the drop copy with 'No forward route'; Nathan flagged it, Levi found HRP had a mapping issue on their side, booked it, and a second test trade was accepted by HRP, so both sides look good pending Levi's check with HRP and CBOE. The 11-26 XAG/USD drop copy rejects were Tom's test, not a fault. Levi (Argamon) found ARGAMAU trades from the PrimeXM drop copy to HRP via Toa LDN are split into legs while the ATFX side is aggregated, though sums match, and could not see the legs in LDN Compass. Nathan explained on 11-24 that PrimeXM sends each attempt with its own suffix (e.g. 73376-1 and -2 rejected, then -3 and -4 filled at one price) and Compass treats each as an independent order and trade; Compass trade ID maps to HRP Execution ID and Compass order ID to HRP client order ID, so the legs match many-to-one to ATFX's single trade.
Next: Levi to continue the PrimeXM leg investigation and confirm with HRP and CBOE that Cboe can be considered live.
Refs: https://mahifx.slack.com/archives/C083GP5F1CL/p1795497703909559 https://mahifx.slack.com/archives/C083GP5F1CL/p1795503640247509?thread_ts=1795497703.909559 https://mahifx.slack.com/archives/C083GP5F1CL/p1796105384633839


### fast-hedge-whitelist — Retail book fast-hedge whitelist pruning
status: open · since: 2026-11-27 · last: 2026-11-27
State: On 11-27 Shyam removed whale counterparty 84000303 from the retail book fast-hedge whitelist: it was whitelisted earlier for toxic flow around news events but recent flow looks soft. INST-1 was added to the same whitelist on 10-05 (see inst-toxic-flow).
Next: Shyam to monitor the counterparty closely next week.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1795748476687579


### jane-st-ny4 — Reactive Markets setup of Jane Street on NY4
status: open · since: 2026-11-23 · last: 2026-11-23
State: On 11-23 Levi chased an email request (Reactive Markets<>Argamon, set up Jane Street on NY4) with no update; Rory King said he would check status and revert. Related to the Jane Street exclusion awaiting NWM sessions in the HRP to NWPB pool change.
Next: Rory King to check status and revert to Levi.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1795423330035409 https://mahifx.slack.com/archives/C06TW3D8NMV/p1795425066327019


### roll-fok-topup — FOK market orders cancelled over roll; Allow Top Up enabled
status: open · since: 2026-11-05 · last: 2026-11-20
State: On 11-20 Tom McLean asked why an LDN order group was rejected ("Internalisation Disabled IoC expired"): Daria explained the client order was FOK and no LP in the pool accepts FOK, suggested client IOC or Allow Top Up on the execution rule, and Elan enabled top up on LDN that morning. Over roll, FOK market orders were brokered to the LDN pool and cancelled; Allow Top Up on the rollover profile (agreed 11-05) sends IoC and lets the house top up partials, adding book risk. Elan agreed (11-04) to set profiles incl. Catch-All to Don't Cancel.
Next: Argamon to set Catch-All and other profiles to Don't Cancel as agreed; Mahi to watch book risk from top-ups after the next roll.
Refs: https://mahifx.slack.com/archives/C083GP5F1CL/p1793839256914529 https://mahifx.slack.com/archives/C06TW3D8NMV/p1793795725289139 https://mahifx.slack.com/archives/C06TW3D8NMV/p1795159478772559


### platform-ops — Toa box housekeeping, config landmines, capacity
status: open · since: 2026-08-17 · last: 2026-11-20
State: CHG-2611-Z81H (21 Nov) put Compass 26.4 with in-band Aeron metadata on every market; CHG-2611-9BCQ (21-22 Nov) renamed the LDN/CHI client price streams, with receiver-side config live at weekend restarts and Mahi to check each environment had a live book before the Sunday open. CHI app disk hit 90% (dead EBS model data); 50GB added 10-11. marketDataNado1 on APN1 OOMed 10-28 and 11-04; Toa disabled its PagerDuty and Isaac agreed the APN1 box can be stopped. Kraken Futures MD on APN1 down since 10-30 (Kraken's side). Toa has not answered on suppressing roll-time not-ticking alerts (ISAM_NW_LDN, KGI_RCTV_NYC). On 11-12 traderBinance on APN1 went down on an order-breach limit (max breaches 0); Arun is looking into it.
Next: Mahi to check live books Sunday before open after the price-stream rename; Toa to answer on the roll-time not-ticking alerts; stop the APN1 box; watch for Kraken Futures MD recovery on APN1; confirm the leftover EBS model data is actually deleted; unwind multi-region infra from the decommissioned secondary box.
Refs: https://mahifx.slack.com/archives/C035H1VNCAD/p1791220342201259 https://mahifx.slack.com/archives/C035H1VNCAD/p1793148848983029 https://mahifx.slack.com/archives/C035H1VNCAD/p1793805125223629 https://mahifx.slack.com/archives/C035H1VNCAD/p1795193614817319


### pxm-centroid-migration — Argamon moving connectivity from Centroid to PrimeXM
status: open · since: 2026-07-21 · last: 2026-11-16
State: On 11-16 Shyam told Argamon the Centroid UAT price session keeps disconnecting, apparently because Centroid's UAT side falls behind on the price stream; live Centroid sessions are fine and Levi is checking with Centroid. Centroid has been poor and Elan has spent months negotiating a PrimeXM deal; the Mahi bridge was pitched but Argamon needs margin and reporting, which Mahi lacks. Levi is to set PXM to pass through all slippage (10-08 price-improvement mismatch). On 10-21 the Centroid IP changed to 192.229.22.160, outside the range the Beeks cross-connect covers; Shyam raised NOCINT-856420 and ZD 23672, and Centroid must advertise the new IP over the cross-connect. No Centroid move date yet.
Next: Levi to apply the PXM passthrough setting and report; Beeks to confirm cross-connect changes for the new Centroid IP; Tom to supply a Centroid move date.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1784590345336939 https://mahifx.slack.com/archives/C06TW3D8NMV/p1792647126311719 https://mahifx.slack.com/archives/C06U76A7ZJR/p1793206534345309 https://mahifx.slack.com/archives/C06TW3D8NMV/p1794794780957499


### ny-link-failover — NY link failover retest and flaky SSH
status: open · since: 2026-11-13 · last: 2026-11-16
State: CHG-2611-DHA8 (NY link failover retest, Tokyo crypto feeds may blip, Fri 13 Nov 22:00-22:20Z) was approved, implemented and verified/closed on 11-14. On 11-16 Daria asked whether the intermittent SSH failures (about 50% of attempts succeed) are related; she has Beeks ticket NOCINT-861819 open.
Next: Beeks to resolve NOCINT-861819; confirm whether SSH flakiness relates to the failover retest.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1794587467071369 https://mahifx.slack.com/archives/C06U76A7ZJR/p1794793297361489?thread_ts=1794587467.071369


### jump-failover — Jump (via OZ) asking about internet failover route
status: open · since: 2026-11-09 · last: 2026-11-09
State: Levi says Jump (via OZ) are setting up failover protocols; the current Jump connection runs over the cross-connect. Shyam replied that over the internet the sessions would come from the server's public IP, not the cross-connect one, so Jump may need to confirm its whitelist covers it, and asked for an internet endpoint (host, quote/trade ports, plain TCP vs SSL) so it can be added as a backup host on both sessions. Levi will pass the public IP to Jump and come back with the endpoint.
Next: Levi to get Jump/OZ to confirm the whitelist and supply the internet endpoint; Shyam to add the backup host and test the switch with OZ.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1794189940988869 https://mahifx.slack.com/archives/C06TW3D8NMV/p1794192953592729


### lucera-fill-delay — Lucera insti fill report delayed 42ms (HARD_TIMEOUT)
status: watching · since: 2026-10-18 · last: 2026-11-02
State: Downgraded to watching: no activity since 11-02 (31d), 42ms cause never reported. Levi (Argamon) saw an EUR/USD Lucera order filled over 120ms after placement and wants the expiry to match Lucera's 90ms. Nathan explained the hard timeout is per FIX session (hardTimeoutLength, 80ms here) and a HARD_TIMEOUT comment means it fired and the order filled because the pool price still crossed. The fill was at 80ms in Compass but the execution report went out 42ms later on Mahi/Toa's side.  On 11-02 Levi asked which FIX tag sets the counterparty ID on LD Compass account CLIENTS_HRP_LUCERA; Daria says it uses tag 109 if present, else falls back to 1+448, and Levi will clean up the tags with Lucera.
Next: Nathan to find the cause of the 42ms delay before the execution report was sent.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1792362870440649 https://mahifx.slack.com/archives/C06TW3D8NMV/p1792375513540999 https://mahifx.slack.com/archives/C06TW3D8NMV/p1793602642195049


### inst-toxic-flow — INST-1 large toxic flow in retail book
status: watching · since: 2026-10-05 · last: 2026-10-27
State: Downgraded to watching: no INST-1 discussion since 10-27 (31d). On 11-27 Shyam separately removed whale counterparty 84000303 from the retail fast-hedge whitelist (see fast-hedge-whitelist). INST-1 began trading the NY retail book with large, highly toxic volumes that are internalised under the "Internalise <500k - INST" rule, causing most of the recent PnL drops. Shyam added INST-1 to the Retail Book fast-hedge whitelist on 10-05; no follow-up on whether it worked. On the 10-27 call Elan agreed that INST-tagged retail flow can be sent to Chi if it gets too toxic.
Next: Shyam to review the effect on retail PnL and decide whether to route INST flow to Chi.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1791171597533909 https://mahifx.slack.com/archives/C06U76A7ZJR/p1793068905149339


### ioc-timeouts-chi — XAUUSD IoC orders timed out with no LP response (CHI)
status: watching · since: 2026-10-22 · last: 2026-10-22
State: Between 03:39 and 03:40 UTC on 10-22, 8 XAUUSD orders from the AXI-OZOrders session were brokered to UBS, JPM and DB at Toa CHI and got no ack or execution report, so they timed out and clients were sent cancels. Nathan asked Argamon to check with the LPs whether any were received or filled; Maitrya replied they cannot see the trades on either reactive or Mahi NYC, and Nathan acknowledged. Cause of the missing LP responses is not stated.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1792644401138689 https://mahifx.slack.com/archives/C06TW3D8NMV/p1792646965509099


### xau-invalid-increment — XAU price increment rejects (TOA_CHI, B2PRIME)
status: watching · since: 2026-09-09 · last: 2026-10-09
State: No activity since 2026-10-09; downgraded to watching, no confirmation that B2PRIME fixed the increment. On 09-09 TOA_CHI/A_EXTERNAL_WASH rejected 410 XAU orders with INVALID_INCREMENT; Mahi pulled TOA_CHI from the market, changed the increment and re-added it at EOD. On 2026-10-09 B2PRIME XAU orders after the 10-08 rollover were all priced to 3dp and rejected on increment; Shyam asked Argamon to raise it with B2PRIME and Maitrya agreed. A PD incident was also raised in internal-toa-ops.
Next: Argamon to get B2PRIME to price XAU to the right increment; Mahi to confirm rejects stopped.
Refs: https://mahifx.slack.com/archives/C083GP5F1CL/p1788912414279449 https://mahifx.slack.com/archives/C06TW3D8NMV/p1791507691705119


### compass-26-4 — Compass 26.3 to 26.4 upgrade
status: watching · since: 2026-09-26 · last: 2026-10-09
State: 26.4 deployed to Toa LDN/CHI and APN1 on 09-26 (aeron inband metadata enabled for KRAKEN as a test). The NY retail env was staged on 10-09 with a weekend restart planned (CHG-2610-FX8E, Argamon told in mahi-argamon-operations); Liam flagged that argamon sets neither widening nor tightening adjustment params, so prices will widen/tighten by one increment on PSM signals after the upgrade and decided to let it go on; James approved the RC.
Next: confirm NY upgrade went live and PSM overlays behaved at the open (no post-restart report seen).
Refs: https://mahifx.slack.com/archives/C035H1VNCAD/p1790435088325269 https://mahifx.slack.com/archives/C06U76A7ZJR/p1791483328149119 https://mahifx.slack.com/archives/C06TW3D8NMV/p1791543787933719


### chi-gold-roll — Toa CHI gold hedging still on Dec contracts after roll to Feb
status: closed · since: 2026-11-25 · last: 2026-11-25 · closed: 2026-11-26
State: Shyam flagged on 11-25 (PagerDuty incident) that CHI gold hedging was still on Dec although the market had rolled to Feb; Toa said they were starting the roll that day. James announced the roll underway at 11:22Z: Dec close-only since 11:11Z, new gold hedging into Feb (GCG7/MGCG7), silver moved to Mar.
Refs: https://mahifx.slack.com/archives/C035H1VNCAD/p1795582253672819 https://mahifx.slack.com/archives/C035H1VNCAD/p1795605763725059


### toa-last-look-hedge — Toa last-look tolerance 0 rejecting Mahi gold hedges
status: closed · since: 2026-11-02 · last: 2026-11-03 · closed: 2026-11-26
State: Toa set last-look tolerance to 0 on 10-28 (fill rate fell from about 40% to 7%); Shyam pulled TOA_CHI from gold hedging on 11-02. Toa reset it by 11-03 and Shyam added TOA_CHI back; no further reports, assumed resolved.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1793588984698429 https://mahifx.slack.com/archives/C06U76A7ZJR/p1793678514931149


### insti-ldn-pricing — LDN insti pricing indicative / reference markets
status: closed · since: 2026-08-17 · last: 2026-11-01 · closed: 2026-12-02
State: No activity since 2026-11-01; assumed resolved. CLIENT_PRICE_INSTI_LDN has repeatedly gone indicative (EBS_IMP_CHI removal in the EBS decommission on 2026-08-17; index pricing during roll). James says it is acceptable for this model to be indicative (it alone has no reference-price fallback, deliberately); CBOE liquidity may be too thin for stable index pricing and Elan was to ask CBOE. On 10-15 a change to LDN pricerInsti reference markets left CME FX/metals futures (6AZ6, GCZ6 etc.) with none; Lee says they are not published to clients. On 11-01 Daria restarted the Argamon LDN prices and pricerInsti1 again alarmed (unable to create 12 of 35 pricing models, all no-reference-price markets); she asked whether those instruments should be removed.
Refs: https://mahifx.slack.com/archives/C035H1VNCAD/p1786949906190919 https://mahifx.slack.com/archives/C035H1VNCAD/p1787003951012219 https://mahifx.slack.com/archives/C035H1VNCAD/p1792028629227619 https://mahifx.slack.com/archives/C035H1VNCAD/p1793571986506049


### crypto-pricing — Toa crypto pricing outages and sizes
status: closed · since: 2026-08-19 · last: 2026-09-21 · closed: 2026-11-23
State: No activity since 2026-09-21; assumed resolved. Crypto pricing dropped on Sunday 09-13 (APN1 pricers failed to start after a reboot) and again 09-21; root cause never posted.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1787099040590799 https://mahifx.slack.com/archives/C06TW3D8NMV/p1789286838789979 https://mahifx.slack.com/archives/C06TW3D8NMV/p1789997451357139

## Arc
- 2026-06 — Centroid migration from OneZero completed; Centroid test trades through July.
- 2026-07-01 — Contract split: Mahi keeps the retail tenant, Toa takes B2B/crypto/RI; Toa-hosted LDN/CHI/APN1 boxes carry insti and hedging.
- 2026-07-24 — FSS markets (14) decommissioned from Argamon.
- 2026-08 — Jonah Ink left Argamon; Elan weighing switching off NY insti routing around Mahi.
- 2026-08-17 — EBS feed decommissioned.
- 2026-08-24 — Weekly strategy calls with Jem/Elan restarted.
- 2026-08-31 — Argamon asked to offer 500:1 leverage and hold more risk; sims started.
- 2026-09-04 — NFP XAUUSD loss on retail; RCA completed.
- 2026-09-26 — Compass 26.4 live on LDN/CHI/APN1.
- 2026-09-29 — Argamon confirmed to be moving from Centroid to PrimeXM.
- 2026-10-21 — NY retail FX book moved to G8 500k inventory cap with Friday flatten.
