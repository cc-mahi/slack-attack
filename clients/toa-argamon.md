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
last_catchup: 2027-01-01T08:14:22Z
status: active
---

## Now
Argamon is the NY retail tenant (Mahi) plus Toa-hosted LDN/CHI/APN1 boxes (insti, hedging, crypto). Skew is cut temporarily for Christmas (12-24), reverting in the new year; a Thursday flatten and lower HybridHRP maxVARs (12-31) revert Mon 01-04. Weekly calls drive the agenda; on 12-15 they shelved higher leverage and agreed to widen XAU 1-2c in SNG.
Argamon is moving connectivity from Centroid to PrimeXM; Cboe has been connected since 12-01 (passive XAU hedging rule paused 12-09 pending Cboe tag flagging). Compass 26.4 is on all boxes; NY went live 12-12/13 (CHG-2612-C6M3), close-out not seen.
Open threads: USDCNH open WSS cap (12-28), brokered LR on reopen, Jane St rejects via Reactive, CHI hedger breaches, LDN insti pricer reference-market gap, EA 105153 arbing XAU skew but netting positive via LR.

## Streams

### xmas-skew-reduction — Argamon skew cut for the Christmas period
status: open · since: 2026-12-24 · last: 2026-12-31
State: William Denny cut skew on Argamon at 14:01Z on 12-24, temporary until the new year (17 rules in pricing.adjustmentSignalParameters, pricers restarted): gold 0.3x to 0.1x LP spread with lower ceilings, RETAIL indices skew off, FX/silver/other skew off, PASSIVE and BENCHMARK reduced, floors zeroed; widening unchanged. Original values are in an attached file for revert. On 12-31 (18:38-18:41Z) Will Carter also bounced hybrid1, added Thursday to the Friday flatten rule for the holiday, and dropped the HybridHRP maxVARs; both need reverting on Monday 2027-01-04.
Next: William/Daria to revert the skew cut in the new year; Will Carter to revert the Thursday flatten rule and HybridHRP maxVARs on Mon 01-04.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1798120909194879 https://mahifx.slack.com/archives/C06U76A7ZJR/p1798742461512639

### wss-usdcnh-open — Published price tighter than fill price under Wide Spread Suppression (USDCNH open)
status: open · since: 2026-12-28 · last: 2026-12-28
State: Tom asked why a USDCNH fill from the 12-27 Monday open (internalised at core 6.69319) showed a much tighter top of book in Centroid (6.68482/6.68837). Isaac explained Wide Spread Suppression on the A_CLIENTS distribution channel capped the published spread (USDCNH first-hour-of-open cap 35.5 pips vs 249.9 in other sessions), while "fill at WSS price" is off (changed with Jem in September after FOMC fills), so fills can be worse than the published price whenever the cap is active. Isaac offered to widen the open cap; Tom said he will come back if needed.
Next: Tom to say whether he wants the USDCNH open WSS cap widened.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1798454929081619 https://mahifx.slack.com/archives/C06TW3D8NMV/p1798457118905729

### platform-ops — Toa box housekeeping, config landmines, capacity
status: open · since: 2026-08-17 · last: 2026-12-24
State: Reactive WB feed sessions dropped on Args LDN and CHI at about 06:02Z on 12-24 (timeouts, then refused from 06:06, restored 06:20Z); NY sessions were fine and Daria saw no trading impact; she asked Toa to check with Reactive and said she would check with Beeks. Daria queried on 12-20 why PagerDuty alerts fire at each open for the Argamon LDN and CHI pricers (weekly-expected or false alarm); no reply yet. CHG-2612-1CH6 (Jump CFD order session resets sequence on logon) is scheduled for Mon 21 Dec 22:00-22:25Z via NZ on-call. CHG-2612-C6M3 (Compass 26.4 on NY) went live at the 12-12/13 weekend restart, verification was due by 12-16 and no close-out seen. APN1 box can be stopped; Toa has not answered on roll-time not-ticking alerts.
Next: Toa to check the 12-24 Reactive drop with Reactive; Toa/Mahi to answer Daria on the open-time pricer alerts; confirm CHG-2612-C6M3 closed; Toa to answer on the roll-time not-ticking alerts; stop the APN1 box.
Refs: https://mahifx.slack.com/archives/C035H1VNCAD/p1791220342201259 https://mahifx.slack.com/archives/C035H1VNCAD/p1793148848983029 https://mahifx.slack.com/archives/C06U76A7ZJR/p1797823785700639 https://mahifx.slack.com/archives/C035H1VNCAD/p1798094006173249

### brokered-lr-reopen — Client filled worse than GTS hedge fill on brokered EURCHF (brokered LR)
status: open · since: 2026-12-22 · last: 2026-12-23
State: Tom asked on 12-22 why a EURCHF client sell right at the 17:05 NY reopen filled at 0.92341 when the GTS brokered fill was 0.92570. Rory: liquidity reduction applied after the LP fill used the very wide internal price (bid 0.92341) rather than the tightened 0.92564 shown, whereas a similar order passed straight through because the LP fill was worse than the internal price. Rory disabled brokered LR at 15:23Z on 12-22 as a precaution (ZD 24068; internalised LR unaffected); Daria added GTSX and HSBC as references in the arb protection config to keep the model price tighter and re-enabled brokered LR at 21:21Z. Tom acked 12-23. Whether LR should reference the internal price rather than the displayed one is still under review.
Next: Mahi to conclude whether brokered LR should use the displayed price and review the wide reopen widening.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1797932905645139 https://mahifx.slack.com/archives/C06TW3D8NMV/p1798007623796599?thread_ts=1797932905.645139

### eurgbp-price-var — EURGBP overnight price variation on NYC retail
status: open · since: 2026-12-07 · last: 2026-12-23
State: A 12-23 skew-watch flag (EURGBP and EURHUF published spread up after Daria's 21:06Z 12-22 arbProtectionParameters edit) was answered by Daria: not from the edit (EURGBP retail spread unchanged outside the daily break; EURHUF widened in line with LMAX), change kept. Daria changed EURGBP pricing on Argamon NYC for overnight price variation on the published price. On 12-07 she lowered the synapse floor from 0.2 to 0.1 pips and removed SIGN-ADAPT-IMSMA; the same edit flipped synapse attractive to false by mistake, set back to true at 02:30Z on 12-09. Retail p95 variation baseline is about 15 $/M London, 20 $/M NY; it fell to 3-4 while attractive was off, but lag rose, so it is not a clean read of the floor change.
Next: Skew watch reads at 1h/6h/1d/7d from the 12-09 fix; revert if p95 is back above 10 $/M at 7d or skew drops vs control.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1796785959036289 https://mahifx.slack.com/archives/C06U76A7ZJR/p1796785965304149?thread_ts=1796785959.036289 https://mahifx.slack.com/archives/C06U76A7ZJR/p1798064764550379?thread_ts=1798062520.280489

### retail-leverage-risk — Argamon wants 500:1 leverage and to hold more risk
status: open · since: 2026-08-31 · last: 2026-12-21
State: On the 12-15 call (Shyam's notes) Jem and Elan concluded more FX cannot be internalised profitably than at the current 1M caps: 500k looks more profitable so Shyam may change back to it, 2M looks worse, and Jem said offering higher leverage is probably off the table for now. The G8 internalisation cap went from 500k to 1M at 00:58Z on 12-02 (agreed 12-01; a 2M cap lost about 14k in sim). November value-add report signed off 12-02 (email draft still has October labels) but still unsent: Will Carter's sweep flagged it overdue (due 7 Dec) to Shyam on 12-18 and 12-21. Shyam's 11-30 review: holding B-book flow longer does not earn more; better levers are gold hedge cost (about $19/M) and pricing. Argamon's 500:1 leverage ask is shelved.
Next: Shyam to decide whether to revert the G8 cap to 500k, monitor it, run the classification whitelist review, review gold internalisation strategy and fix the November email draft; William Denny to monitor retail PnL on the cap.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1788152543060319 https://mahifx.slack.com/archives/C06U76A7ZJR/p1796173104204139 https://mahifx.slack.com/archives/C06U76A7ZJR/p1797302409517589 https://mahifx.slack.com/archives/C06U76A7ZJR/p1797836945069989

### gts-hrp-nwm — HRP LP sessions wound down in favour of NWM/NWPB
status: open · since: 2026-10-27 · last: 2026-12-21
State: CHG-2612-JQ5B (GTS added to the NY pool and HRP hedging via NatWest, Mon 21 Dec 21:45-22:30Z, Shyam responsible) was raised 12-21 00:02Z and approved by Daria and Liam. Shyam repointed the NY pricing config from JANE_RCTV_HRP_1 to JANE_RCTV_NWPB_1 at 21:47Z on 12-02 (CHG-2612-3B6Z, ZD 23870); same Jane stream under the NatWest PB name, 6h read fine. Levi asked on 12-01 to replace JANE_RCTV_HRP_1 with NWPB_1 in all NY pools; no reply seen. On 11-29 GTSX_RCTV_HRP_1 moved to GTSX_RCTV_NWPB_1 (CHG-2611-9CS8) as GTS no longer arrives over HRP.
Next: Shyam to implement CHG-2612-JQ5B and confirm; Mahi to confirm the NY pool changes were applied; Argamon to say whether they want a GTS via NWM market in Compass.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1793062310809789 https://mahifx.slack.com/archives/C083GP5F1CL/p1794365783062669 https://mahifx.slack.com/archives/C06U76A7ZJR/p1796273024134399?thread_ts=1796251706.463189 https://mahifx.slack.com/archives/C06U76A7ZJR/p1797811369174389

### mahi-blue-cme-roll — MAHI_BLUE proxy pinned to stale CME contracts
status: open · since: 2026-12-18 · last: 2026-12-20
State: Andrew found on 12-18 (20:32Z) that the Rx proxy's instrumentRelabelMap on MAHI_BLUE still mapped XAUUSD to GCZ6 and XAGUSD to SIZ6 (set 4 Sep), so the feed has been on near-untraded contracts since volume moved to GCG7/SIH7 around 25 Nov; GCZ6 stops trading around year end, and MAHI_BLUE feeds adaptive reference price and NY4 signal weights and other environments via central. Daria relabelled it in Args and Mahi Central and restarted proxyRx on 12-20 (22:05Z). For the recurrence, Andrew proposed auto-rolling at the daily downtime; Daria opened MahiProduct PR 385 on 12-20 for a weekly fleet futures-roll-check of proxy contracts (Sun 19:00Z, 14-day horizon), awaiting Andrew's review.
Next: Andrew to review PR 385; Mahi to implement the proxy auto-roll.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1797625926531589 https://mahifx.slack.com/archives/C06U76A7ZJR/p1797810481682649?thread_ts=1797625926.531589

### hedging-pnl-query — Argamon asking how to compute hedging PnL from FTP files
status: open · since: 2026-12-18 · last: 2026-12-20
State: Maitrya asked on 12-18 how to get hedging PnL for a currency from the FTP position files. Cameron Hughes explained column P only shows PnL from the latest update, column I (running realised PnL) disappears once a position goes flat, and suggested marking the CLIENTS_HEDGING position at EOD mid on start and end dates plus the cash of the hedge fills in between. Maitrya replied 12-20 (23:04Z) they are investigating drifts and will look at both PnL from LP positions revalued and hedging spread cost.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1797558374909869 https://mahifx.slack.com/archives/C06TW3D8NMV/p1797807848130319?thread_ts=1797558374.909869

### xau-spread-lr-psm — Wider gold spreads via higher LR and PSM beta
status: open · since: 2026-11-17 · last: 2026-12-15
State: On the 12-15 call Jem was happy to widen XAU spreads 1-2c in the SNG session, as flow there has been more toxic and caused most of the reval losses of the past few months. On the 12-09 call (Shyam's notes, 01:55Z) Jem and Elan were stoked with XAU PSM: Wed to Fri against the previous settings it published 0.09c cheaper and charged +2.13c, about $1.6k value add, and Elan wants the same on Toa. The tighter LR drives most book PnL ($26k of $31k, $16/M vs about $5/M historically) with no client complaints; Jem to review execution. Shyam is extending the same signal set to the beta XAU markets (beta rule got the retail entries 12-02, reads pending). Absorbs xauusd-hedging.
Next: Shyam to widen XAU 1-2c in SNG and roll the XAU PSM setup out to Toa as Elan asked; Jem to review execution.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1794887022544449 https://mahifx.slack.com/archives/C06U76A7ZJR/p1796173104204139 https://mahifx.slack.com/archives/C06U76A7ZJR/p1796781356146799 https://mahifx.slack.com/archives/C06U76A7ZJR/p1797302409517589

### fx-fill-price-dp — Fill VWAP at 6dp vs 5dp FX price format (HRP giveup)
status: open · since: 2026-12-10 · last: 2026-12-14
State: Nathan logged the 5dp/6dp rounding fix on the Argamon wiki 12-14 (06:45Z). On 12-10 (01:20Z) Levi reported a USDCAD fill for a HRP giveup client at 6dp (1.425428) while Argamon's FX default is 5dp, so the client-reported price conflicted; he asked to lock FX prices at 5dp. Nathan explained a 4ms-earlier 324k sell used 972k of the 1M Liquidity Reduction allowance (3x, no burst) on EXCL_STANDARD, so the next 50k sell filled 30k at 1.42546 and 20k at 1.42538; on that code path the VWAP is not rounded back to 5dp. Raised with Dev; Levi accepted and will watch for the fix.
Next: Dev to round average fill price to the instrument price format on this path.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1796865639959769 https://mahifx.slack.com/archives/C06U76A7ZJR/p1797230755458309

### cfd-indices-rollout — CFDs and indices into Compass (NY4)
status: open · since: 2026-08-24 · last: 2026-12-14
State: On 12-06 (21:03Z) Shyam raised the CFD flow-price-thresh adjustment (DOWUSD, G30EUR, NDXUSD, SPXUSD) from 0.45 to 0.5 of benchmark spread; the 12-14 skew-watch 7d read shows skew capture held ($0.39/M vs control falling $0.37 to $0.10/M) but NDXUSD availability fell 90.1% to 37.9% and p95 spreads rose (DOWUSD $30 to $150/M); keep-or-revert is Shyam's call, and Daria's 12-07 minimum-spread edit overlaps the window. On 12-04 (04:17Z) Shyam raised maxVar on CFDs from 300 to 1000 as flow looks softer: est. 10% less hedging and +$1.7/M on internalised flow (about $100-150/wk).
Next: Shyam to decide keep or revert on the 0.5x change; monitor the maxVar 1000 effect; Daria to see whether PSM suits indices.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1787541873458239 https://mahifx.slack.com/archives/C06U76A7ZJR/p1789003323456489 https://mahifx.slack.com/archives/C06U76A7ZJR/p1791422519718139 https://mahifx.slack.com/archives/C06U76A7ZJR/p1797212674477839

### axi-ld-excl-deep — Axi XAUUSD subscriptions failing on Toa LDN (no EXCL_DEEP/Axi session)
status: open · since: 2026-12-11 · last: 2026-12-13
State: On 12-11 Tom said Axi's LD XAUUSD subscriptions were failing; Rory explained EXCL_DEEP exists only in Toa CHI (Axi's only session is AXI-OZ there) and LD has no Axi session or logon attempts. James agreed to add it and Tom asked for it; on 12-13 (12:45Z) James posted the LDN EXCL_DEEP client-connection config for AXI-LDN.
Next: Tom/Axi to confirm the LD subscriptions now work.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1796982848428279 https://mahifx.slack.com/archives/C06TW3D8NMV/p1797165914866529?thread_ts=1796982848.428279

### xau-arb-cp-105153 — EA 105153 FI-arbing XAU price on NY retail, netting positive via LR
status: open · since: 2026-12-11 · last: 2026-12-11
State: Shyam found on 12-11 that CP 105153, an EA, is 42% of the Retail Book's XAU volume since 30 Nov and trades almost only when FI shows an arb. Skew loses -$9.0k (-$10.5/M) on it but LR gains +$25.1k (+$29.1/M) and reval is positive, so the flow is a net benefit; skew is left as is to keep the flow, with real-time arb on as protection if the CP starts arbing profitably.
Next: Shyam to watch whether 105153 starts arbing profitably.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1796959390440819

### jane-quote-not-found — Jane St GBPCHF rejects via Reactive ("quote not found")
status: open · since: 2026-12-01 · last: 2026-12-10
State: On 12-01 Levi reported Jane St (via Reactive, JANE_RCTV_HRP_1) rejecting GBPCHF orders ("quote not found"); they eventually filled. Daria explained a fully consumed Jane quote stays up, Reactive cancels further orders at that price, and Compass keeps sending as the quote was never cancelled; Shyam asked Levi (12-02) to check with Jane via Reactive whether quotes can be pulled once filled. Recurred on LDN 12-09 (four USDJPY orders); Rory found Hidden Road, not Jane, cancelled each attempt, because its Jane feed kept showing 161.031 from 22:16:27Z to 22:19:04Z after the price stopped being tradeable, so a stale price on the Hidden Road Jane feed. Tom accepted; raising it with Hidden Road is the suggested next step.
Next: Levi to raise the consumed-quote behaviour with Reactive and report; Argamon to ask Hidden Road whether the stale Jane price came from Jane or their side; Shyam to ask dev about Mahi-side options.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1796163309036039 https://mahifx.slack.com/archives/C06TW3D8NMV/p1796190948199659 https://mahifx.slack.com/archives/C06TW3D8NMV/p1796901574259819

### cboe-maker-session — Argamon requesting Cboe ECN Maker session
status: open · since: 2026-11-05 · last: 2026-12-09
State: On the 12-09 call Shyam said Cboe hedging fills and yields have not been good, as resting orders get picked off on fast moves, so he is removing the Cboe hedging rule for now; Elan is to ask Cboe to flag the tags Argamon hedges on so they are not picked off (as on Toa), and Shyam will put the rule back once that is in place. Cboe XAU hedging pilot went live by 12-03 00:21Z: a new passive CboePassive rule on the HRP hybrid hedger rests up to 75 oz once gold risk is 27 oz+, joining Cboe's best bid/offer without crossing, only on the side the OR-IMI-IMS signal allows, with a 4 orders/s throttle.
Next: Elan to ask Cboe to flag the hedging tags; Shyam to restore the Cboe hedging rule after that; Levi checking with HRP and CBOE whether it can be called live.
Refs: https://mahifx.slack.com/archives/C083GP5F1CL/p1793840550520559 https://mahifx.slack.com/archives/C083GP5F1CL/p1796169443252949 https://mahifx.slack.com/archives/C06U76A7ZJR/p1796781356146799

### jane-min-qty — Jane St min-qty rejects on LDN SOR (client min 100 vs LP min 1000)
status: open · since: 2026-12-07 · last: 2026-12-08
State: On 12-07 Daria found ~100 orders to Jane St rejected at Toa Argamon LDN: the SOR passed on the client order's minimum quantity of 100 while JANE_HR_LDN requires 1000, with no config to take the larger. Lee pushed a fix to 26.4 on 12-08 (04:22Z), pending release.
Next: Lee's 26.4 fix to be released to Toa LDN; confirm rejects stop.
Refs: https://mahifx.slack.com/archives/C035H1VNCAD/p1796681489306609 https://mahifx.slack.com/archives/C035H1VNCAD/p1796703727130699?thread_ts=1796681489.306609

### cp-brokering-tag — Stale brokering tag on counterparty 108821
status: open · since: 2026-12-07 · last: 2026-12-07
State: Tom (Argamon) asked on 12-07 why counterparty 108821's improved December flow was brokered while poor September flow had been internalised. Cameron Hughes explained the classifier checks a rolling 28 days; it tagged the account for brokering on 10-15 after the better trades rolled out, nothing traded to re-score it, and the tag persisted when they returned 12-02. He removed the account from the automated brokering list as a one-off at Tom's request (15:02Z); the classifier keeps scoring and will re-tag if flow breaches thresholds again.
Next: watch whether 108821 stays internalised.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1796652810265119 https://mahifx.slack.com/archives/C06TW3D8NMV/p1796655923902209?thread_ts=1796654868.944559

### pxm-centroid-migration — Argamon moving connectivity from Centroid to PrimeXM
status: open · since: 2026-07-21 · last: 2026-12-06
State: LDN Centroid FIX sessions have been down since 12-05, expected as Toa removed them from config, so the move is progressing on LDN. Argamon chose PrimeXM over the Mahi bridge. Levi is to set PXM to pass through all slippage. The Centroid IP changed 10-21 outside the Beeks cross-connect range (NOCINT-856420); Centroid must advertise it. No Centroid move date yet.
Next: Levi to apply the PXM passthrough setting and report; Beeks to confirm cross-connect changes for the new Centroid IP; Tom to supply a Centroid move date.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1784590345336939 https://mahifx.slack.com/archives/C06TW3D8NMV/p1792647126311719 https://mahifx.slack.com/archives/C06U76A7ZJR/p1793206534345309 https://mahifx.slack.com/archives/C035H1VNCAD/p1796597024940109

### chi-hedgers — Toa CHI hedger breaches and CBOE state mismatches
status: open · since: 2026-08-03 · last: 2026-12-04
State: hedgerCBOE1 at Toa CHI keeps going down on PnL firewall breaches (about weekly since 10-30; on 12-04 it tripped repeatedly and Arun raised realisedPnlLimitPerHour from -2.5M to -3.0M; on 12-03 it was restarted at about -3.0M in 24h, clients net flat so the loss sits in the hedging book) and is restarted by whoever is on call; Daria suggests reviewing the sweep config. Toa says the firewalls see only the hedger side, so restart is fine when net PnL is healthy, and limits will be raised further if it continues. ordersCboe1 state mismatches (price 1.32503 vs 1.325) were referred to CBOE via Argamon; Lee had a code fix ready 09-29.
Next: Mahi to review the CBOE sweep config and firewall limits (and the 12-03 CBOE hedging-book losses, possibly linked to the new passive hedging); Lee to confirm the CBOE state-mismatch code fix shipped.
Refs: https://mahifx.slack.com/archives/C035H1VNCAD/p1785757251842839 https://mahifx.slack.com/archives/C035H1VNCAD/p1791982032259119 https://mahifx.slack.com/archives/C035H1VNCAD/p1793838638143019 https://mahifx.slack.com/archives/C035H1VNCAD/p1796415744958849

### ny-order-cancels — Cancel volume from XAU signal pull-away
status: open · since: 2026-12-03 · last: 2026-12-03
State: On 12-03 (02:29Z) Shyam found NY was sending many order cancels and raised the signal pull-away hold from 50ms to 3s to cut orders and cancels. Daria (05:30Z) pointed to a monitoring.orderRejects.externalOrders override to suppress cancel alerts for "cancel request was processed successfully". 
Next: Shyam to watch cancel volume.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1796264951401449 https://mahifx.slack.com/archives/C06U76A7ZJR/p1796275830857659?thread_ts=1796264951.401449

### pxm-hrp-dropcopy — PrimeXM drop copy legs vs ATFX aggregate at HRP
status: watching · since: 2026-11-24 · last: 2026-12-01
State: Downgraded to watching: no activity since 12-01 (31d), HRP/CBOE confirmation never seen. On 12-01 a manual 1k EURUSD trade to CBOE_HRP_1 filled but HRP rejected the drop copy ('No forward route'); Levi found an HRP-side mapping issue, and a second test trade was accepted, pending his check with HRP and CBOE. ARGAMAU PrimeXM drop-copy trades split into legs while ATFX is aggregated (sums match): per Nathan (11-24) PrimeXM sends each attempt with its own suffix and Compass treats each as an independent order and trade.
Next: Levi to continue the PrimeXM leg investigation and confirm with HRP and CBOE that Cboe can be considered live.
Refs: https://mahifx.slack.com/archives/C083GP5F1CL/p1795497703909559 https://mahifx.slack.com/archives/C083GP5F1CL/p1795503640247509?thread_ts=1795497703.909559 https://mahifx.slack.com/archives/C083GP5F1CL/p1796105384633839

### fast-hedge-whitelist — Retail book fast-hedge whitelist pruning
status: watching · since: 2026-11-27 · last: 2026-11-27
State: Downgraded to watching: no activity since 11-27, no follow-up on the monitoring. On 11-27 Shyam removed whale counterparty 84000303 from the retail book fast-hedge whitelist: it was whitelisted earlier for toxic flow around news events but recent flow looks soft. INST-1 was added to the same whitelist on 10-05 (see inst-toxic-flow).
Next: Shyam to monitor the counterparty closely next week.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1795748476687579

### roll-fok-topup — FOK market orders cancelled over roll; Allow Top Up enabled
status: watching · since: 2026-11-05 · last: 2026-11-20
State: Downgraded to watching: no activity since 11-20 (31d), confirmation Catch-All is set to Don't Cancel never seen. On 11-20 Tom McLean asked why an LDN order group was rejected ("Internalisation Disabled IoC expired"): Daria explained the client order was FOK and no LP in the pool accepts FOK, suggested client IOC or Allow Top Up on the execution rule, and Elan enabled top up on LDN that morning. Allow Top Up (agreed 11-05) sends IoC and lets the house top up partials, adding book risk. Elan agreed (11-04) to set profiles incl. Catch-All to Don't Cancel.
Next: Argamon to set Catch-All and other profiles to Don't Cancel as agreed; Mahi to watch book risk from top-ups after the next roll.
Refs: https://mahifx.slack.com/archives/C083GP5F1CL/p1793839256914529 https://mahifx.slack.com/archives/C06TW3D8NMV/p1793795725289139 https://mahifx.slack.com/archives/C06TW3D8NMV/p1795159478772559

### jump-failover — Jump (via OZ) asking about internet failover route
status: watching · since: 2026-11-09 · last: 2026-11-09
State: Downgraded to watching: no activity since 11-09 (31d), awaiting Jump/OZ endpoint. Levi says Jump (via OZ) are setting up failover protocols; the current Jump connection runs over the cross-connect. Jump must whitelist the server's public IP and supply an endpoint (host, ports, TCP vs SSL) for a backup host.
Next: Levi to get Jump/OZ to confirm the whitelist and supply the internet endpoint; Shyam to add the backup host and test the switch with OZ.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1794189940988869 https://mahifx.slack.com/archives/C06TW3D8NMV/p1794192953592729

### lucera-fill-delay — Lucera insti fill report delayed 42ms (HARD_TIMEOUT)
status: watching · since: 2026-10-18 · last: 2026-11-02
State: Downgraded to watching: no activity since 11-02 (31d), 42ms cause never reported. Levi (Argamon) saw an EUR/USD Lucera order filled over 120ms after placement and wants the expiry to match Lucera's 90ms. Nathan: fill at 80ms in Compass, execution report 42ms later. Levi to clean up counterparty tags with Lucera (11-02).
Next: Nathan to find the cause of the 42ms delay before the execution report was sent.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1792362870440649 https://mahifx.slack.com/archives/C06TW3D8NMV/p1792375513540999 https://mahifx.slack.com/archives/C06TW3D8NMV/p1793602642195049

### b2prime-lr-slippage — B2Prime XAU slippage query: liquidity reduction at maximum
status: closed · since: 2026-12-10 · last: 2026-12-11 · closed: 2026-12-23
State: Slippage on LDN XAUUSD order 567543 was LR at its maximum, not last look; Maitrya accepted.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1796946981393749 https://mahifx.slack.com/archives/C06TW3D8NMV/p1796950490068249

### jane-st-ny4 — Reactive Markets setup of Jane Street on NY4
status: closed · since: 2026-11-23 · last: 2026-11-23 · closed: 2026-12-25
State: No activity since 11-23; assumed resolved: Jane St trades in NY via Reactive (JANE_RCTV_NWPB_1, see gts-hrp-nwm).
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1795423330035409 https://mahifx.slack.com/archives/C06TW3D8NMV/p1795425066327019

### ny-link-failover — NY link failover retest and flaky SSH
status: closed · since: 2026-11-13 · last: 2026-11-16 · closed: 2026-12-21
State: No activity since 11-16; assumed resolved. CHG-2611-DHA8 retest closed 11-14; SSH flakiness sits on Beeks NOCINT-861819.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1794587467071369 https://mahifx.slack.com/archives/C06U76A7ZJR/p1794793297361489?thread_ts=1794587467.071369

### inst-toxic-flow — INST-1 large toxic flow in retail book
status: closed · since: 2026-10-05 · last: 2026-10-27 · closed: 2026-12-29
State: No activity since 10-27; assumed resolved. INST-1 large toxic flow in NY retail; added to the fast-hedge whitelist 10-05.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1791171597533909 https://mahifx.slack.com/archives/C06U76A7ZJR/p1793068905149339

### ioc-timeouts-chi — XAUUSD IoC orders timed out with no LP response (CHI)
status: closed · since: 2026-10-22 · last: 2026-10-22 · closed: 2026-12-21
State: No activity since 10-22; assumed resolved. 8 XAUUSD AXI-OZ IoC orders timed out at Toa CHI.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1792644401138689 https://mahifx.slack.com/archives/C06TW3D8NMV/p1792646965509099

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
