---
slug: argamon
aliases: []
refs:
  vibepulse: ../VibePulse/.claude/clients/argamon.yaml
  billing: ../MahiProduct/data/billing/clients.json     # entry: argamon
  hosts: ../MahiProduct/data/client-hosts.json          # entry: argamon
  wiki: ../MahiProduct/wiki/clients/argamon.md
channels:
  internal-argamon: C06U76A7ZJR
  mahi-argamon-operations: C06TW3D8NMV
contacts:
  - {name: "Elan Bension", role: "Argamon principal / decision-maker", confidence: low}
  - {name: "Jem (Jeremy)", role: "Argamon exec on calls with Elan; drives leverage / B-book strategy, surname unknown", confidence: low}
  - {name: "Levi Ulman", role: "Argamon ops / connectivity (PXM, Jump, Centroid)", confidence: low}
  - {name: "Tom McLean", role: "Argamon ops / daily trading monitoring", confidence: low}
  - {name: "Hafiz Mehmood", role: "Argamon back-office / analytics tables", confidence: low}
  - {name: "Maitrya Anupam", role: "Argamon ops (copied on bridge migration)", confidence: low}
last_catchup: 2026-12-30T08:12:10Z
status: active
---

## Now
Argamon (Afterprime workspace) is growing beyond FX/XAUUSD into CFD indices via Jump (brokered, internalisation and skew now on) and is pushing for 500:1 leverage, which Mahi sims do not clearly support. NY Centroid bridge moved to PXM on the weekend of 2026-09-26; Compass 26.4 went on the weekend of 2026-10-10. Retail NY book is weak (2026-12-15: higher leverage off the table for now as more internalisation does not pay): toxic INST-1 flow, XAUUSD news-event hedging cost. On 2026-10-21 the retail FX book moved to a 500k G8 inventory cap (G8-Cap) to support higher leverage; being monitored. On 2026-10-27 Argamon asked for all FX on the new risk model; GTS HRP was pulled from NY pools and hedgers. Toa last-look tolerance 0 (from 2026-10-28) was reset on 2026-11-03 and TOA_CHI is back in gold hedging; on the 2026-11-02 call Argamon asked to extend cap internalisation beyond G8 (250k), explore B-booking soft CPs, and try PSM in beta.  On 2026-12-24 skew was cut or switched off across most instruments for Christmas (temporary).

## Streams

### xmas-skew-reduction — Temporary skew cut for Christmas period
status: open · since: 2026-12-24 · last: 2026-12-29
State: William Denny reduced skew on Argamon for Christmas on 2026-12-24, temporary until the new year: gold 0.3x to 0.1x LP spread (ceiling 7 to 4 pips, RETAIL 6 to 2); RETAIL indices (NDX, SPX, DOW, G30) skew off with 5-pip ceilings; FX, silver and everything else skew off on main and RETAIL; PASSIVE 0.25x to 0.1x; BENCHMARK stays 0.01x with ceiling 0.1; floors zeroed, session overrides removed, widening unchanged. 17 rules changed in pricing.adjustmentSignalParameters and the pricer, pricerRetail, pricerBenchmark and pricerPassive processes restarted. Revert by importing the attached original-values file and restarting the same processes. This supersedes the CFD skew sizing and index skew settings in the streams below until reverted. Cameron Hughes made a further pricing.adjustmentSignalParameters edit on 2026-12-29 at 11:33Z; the skew-watch routine reports NYC whole-book published-price variation up ($4.18/M to $5.50/M at 1h, $3.75/M to $7.43/M at 6h; no unchanged control, so a market move could explain it) with skew PnL at 6h $1.04/M to $1.19/M (billing counter, house perspective).
Next: William/Shyam to restore original skew settings in the new year; Cameron Hughes to say whether the 2026-12-29 variation rise is expected.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1798120909194879 https://mahifx.slack.com/archives/C06U76A7ZJR/p1798567109635139

### brokered-lr-eurchf — Brokered LR gave worse client fill than LP fill
status: open · since: 2026-12-22 · last: 2026-12-23
State: Tom asked on 2026-12-22 why a EURCHF client sell brokered to GTS (LP fill 0.92570) was filled to the client at 0.92341 while a similar order passed the LP price through. Rory: liquidity reduction applied after the LP fill used the wide internal price at the 17:05 NY reopen, worse than the GTS fill. Rory disabled brokered LR at 15:19Z as a precaution (internalised LR unaffected; Tom fine with it; ZD 24068). Daria found the cause was CLIENT_PRICE_RETAIL_NYC being wide, added GTSX and HSBC as references in arb protection to keep the model price tighter, and re-enabled brokered LR at 21:21Z; whether LR should reference the internal rather than the shown price is still under review. Tom acked 2026-12-23. Skew watch then flagged EURGBP/EURHUF published spread up after Daria's 2026-12-23 21:06Z arbProtectionParameters edit; Daria replied it was not from the edit (EURGBP flag is pooling plus the 22:00Z break; EURHUF widened but GTSX/HSBC don't quote it and LMAX widened similarly) and is keeping the change.
Next: Mahi to finish reviewing whether LR should use the internal price vs the shown price on brokered fills.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1797932905645139 https://mahifx.slack.com/archives/C06TW3D8NMV/p1798007623796599 https://mahifx.slack.com/archives/C06U76A7ZJR/p1798062520280489

### gts-hrp-nwm-mapping — GTS HRP removal and NWM mapping
status: open · since: 2026-10-27 · last: 2026-12-21
State: NY Compass was sending orders to GTS_HRP, which is no longer active in HRP (Levi, 2026-10-27). Shyam took GTSX_RCTV_HRP_1/2 out of the NY pools and HRP hedgers. 13 trades (118 oz XAUUSD) were actually executed at GTS via NWM, with drop copies split between HRP and NWM; Argamon will honour and manually book them at NWM, so Compass needed no change (only the LP label differs; per-LP reconciliation vs NWM needs mapping). There is no GTS-via-NWM market in Compass; Mahi offered to set one up if Argamon wants to keep trading GTS through NWM. GTS has been dark in Argamon NY pricing references and XAUUSD arb protection since 2026-10-27; change CHG-2611-PA7W (Shyam, awaiting approval, weekend window pending in ZD 23769) remaps the Reactive sessions so the GTS LP moves to NatWest PB, to be applied Sun 2026-11-15 05:00-17:00Z during Sunday checks, after which GTS returns to those references once it ticks on sessions 2 and 4. A further change, CHG-2611-9CS8 (Shyam, 2026-11-27, window Fri 27 Nov 01:30Z to Sun 29 Nov 21:00Z), renames the GTS markets to NatWest and adds Jane to the wide lists. On 2026-12-21 Shyam raised CHG-2612-JQ5B to add GTS back to the NY pool and HRP hedging via NatWest (window Mon 21 Dec 21:45-22:30Z); it was approved by Daria (00:05Z) and Liam (01:02Z).
Next: Shyam to apply CHG-2612-JQ5B in its window and confirm GTS ticks and fills via NatWest; Argamon to say whether it wants a GTS via NWM market in Compass.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1793062310809789 https://mahifx.slack.com/archives/C06U76A7ZJR/p1795742597884209 https://mahifx.slack.com/archives/C06U76A7ZJR/p1797811369174389

### cfd-indices-rollout — CFD / indices via Jump into Compass
status: open · since: 2026-08-24 · last: 2026-12-21
State: Indices (G30EUR, then NDX/DOW/SPX) went live 2026-09-10/11 brokered to Jump after the Jump OZ connection was re-established and MT5 drop copy went live (2026-08-28); internalisation on from 2026-09-23, and Argamon analytics tables now include the A_CFD books. Shyam raised CFD skew sizing in prod to 0.35x of benchmark spread on 2026-10-08 (beta at 0.45x, review next week; raised to 0.45x in prod on 2026-11-26 for DOW, NDX, SPX and G30, est. +$150/week, watching for arbing), added a Broker CFDs - Large rule for >$500k notional (2026-09-30) and added INST-1 to the Retail Book fast-hedge whitelist (2026-10-05).
On 2026-11-09 Jump (via OZ) asked, through Levi, how Mahi would connect if the cross-connect fails and the Jump sessions must fail over via the internet. Shyam said the internet path would come from a different source IP than the cross-connect, asked for an internet endpoint for the Jump hub (host, ports, whether plain TCP is possible) to add as a backup host on both sessions, and suggested a short failover test with OZ; Levi will pass Mahi's public IP to Jump for whitelist confirmation.
On 2026-12-04 Shyam raised CFD maxVar from 300 to 1000 as flow looks softer (est. 10% less hedging, +$1.7/M on internalised flow, about $100-150/wk).
On 2026-12-21 Shyam raised CHG-2612-1CH6 so the Jump CFD order session resets sequence on logon (window Mon 21 Dec 22:00-22:25Z; thread reply not read).
Next: Levi to get Jump to confirm the whitelist and supply the internet failover endpoint, then Shyam to add the backup host and test; Shyam to watch the 0.45x CFD skew for arbing; Argamon wanted internal reconciliations to account for Mahi internalisation (status not seen).
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1787541873458239 https://mahifx.slack.com/archives/C06U76A7ZJR/p1791422519718139 https://mahifx.slack.com/archives/C06U76A7ZJR/p1796357864343209 https://mahifx.slack.com/archives/C06U76A7ZJR/p1797823785700639

### leverage-risk-sims — 500:1 leverage / more risk-holding sims
status: open · since: 2026-08-31 · last: 2026-12-21
State: On the 2026-12-15 call Jem and Elan concluded Argamon cannot profitably internalise more FX than at the current 1M caps: 500k looks more profitable (may change back to it) and 2M looks worse, so Jem said offering higher leverage is probably off the table for now. Jem is happy to widen XAU spreads 1-2c in the SNG session, where flow has been more toxic and causes most of the reval losses of recent months. On the 2026-12-09 call Jem and Elan were very happy with XAU PSM (Wed-Fri vs previous settings: published 0.09c cheaper, charged +2.13c, about $1.6k value add; Elan wants the same on Toa), and the tighter LR drives $26k of $31k book PnL at $16/M vs about $5/M historically with no client complaints; Jem will review execution this week to confirm he is still happy. Jem/Elan say retail growth is blocked without 500:1 leverage (most capped at 100:1). Retail FX book has been on a G8-Cap profile (500k inventory cap on internalised G8 flow, Friday close flatten) since 2026-10-21; rollback is swapping instrumentToProfileMappings G8-Cap to G8 and restarting hybridHedgerHrp1. After the 2026-10-27 call Argamon wants all FX on the new risk model and dark pool hedging explored. On the 2026-11-02 call Argamon asked to extend cap internalisation beyond G8 (done 2026-11-09 for CNH, ZAR, SGD, MXN at a 250k cap, 500k hard backstop; 6-month replay neutral to slightly positive), hold past 500k for soft-looking CPs and try B-booking soft-flow CPs. On the 2026-11-16/17 call they agreed gold needs wider spreads, to push LR harder (Channel LR on XAU tightened 2026-11-17) and to try the 6-12c XAU PSM spread range in beta. On 2026-11-27 Shyam removed whale CP 84000303 from the retail fast-hedge whitelist (soft flow; monitor). On 2026-11-30 Shyam's B-book review concluded holding B-book-classified flow longer does not earn more (every option tested loses or depends on market direction and a couple of big accounts; accounts look best just before classification); better levers are gold hedge cost (about $19/M on $3.2B hedged) and pricing. On the 2026-12-01 call Jem and Elan called November solid (68k PnL, best month since June) and agreed to move XAU PSM to prod, tighten LR further, and raise G8 cap internalisation 500k to 1M (about 2k uplift last month; a 2M cap would have cost about 14k in sim, so monitor closely). Shyam implemented all three on 2026-12-02: XAU PSM in prod, LR tightened to Toa's settings (0 burst, 62.5k/s refill, 1.5x volume multiplier, $250/M cap) and G8 cap 1M. Will Carter's November value-add report was signed off by Shyam with edits (PR #333; email draft still has October labels) but, per Will's routine reminders on 2026-12-18 and 2026-12-21, is still unsent to Argamon and overdue (due 7 Dec).
Next: Shyam to send the November value-add report (or record it with /report-sent); Shyam to decide whether to move the G8 cap back to 500k and to widen XAU spreads 1-2c in the SNG session; Jem to review execution on the tighter LR this week; Shyam to roll PSM out to Toa if agreed; Shyam to monitor the new PSM, LR and 1M cap closely, fix the value-add email draft, review the classification whitelist, and move some quotes and orders sessions from HRP to NWPB once Reactive confirms a window; Shyam to ramp LR incrementally; Shyam to monitor the retail book after the whale whitelist removal; Shyam to look for further internalisation, review the gold internalisation strategy and hedge cost; Argamon to confirm Centroid LP failover is in place.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1788152543060319 https://mahifx.slack.com/archives/C06U76A7ZJR/p1794193748388459 https://mahifx.slack.com/archives/C06U76A7ZJR/p1794778517811549 https://mahifx.slack.com/archives/C06U76A7ZJR/p1797836945069989

### mahi-blue-cme-roll — MAHI_BLUE proxy stuck on expired CME contracts
status: open · since: 2026-12-18 · last: 2026-12-20
State: Andrew found on 2026-12-18 that the MAHI_BLUE Rx proxy instrumentRelabelMap still mapped XAUUSD to GCZ6 and XAGUSD to SIZ6 (last edited 4 Sep) after the late-November roll, so this adaptive reference-price constituent (NY4 signal weights for gold and silver, and the CME feed other environments read via central) had been on a near-untraded contract for three weeks; GCZ6 stops trading around end of December. Daria updated the map to GCG7/SIH7 in Argamon and Mahi Central and restarted the proxyRx processes on 2026-12-20. Auto-roll at the daily break is agreed in principle; Daria opened MahiProduct #385 for a weekly fleet /futures-roll-check run of the proxy-contract check, awaiting Andrew's review.
Next: Andrew to review MahiProduct #385; auto-roll at the daily downtime still to be built.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1797625926531589 https://mahifx.slack.com/archives/C06U76A7ZJR/p1797810481682649

### hedging-pnl-ftp-query — How to compute hedging PnL from the FTP position files
status: open · since: 2026-12-18 · last: 2026-12-20
State: Maitrya asked on 2026-12-18 how to calculate hedging PnL for a currency from Argamon's FTP files. Cameron Hughes explained column P is only the latest-update PnL per position and column I (running realised PnL) is lost once a position goes flat; the clean method is to mark the CLIENTS_HEDGING position at EOD mid at start and end dates and add the hedge-fill cash between (end position x end mid, minus start position x start mid, minus the sum of signed quantity x price), then convert to USD. He asked whether Argamon means revalued LP-position PnL or just hedging spread cost; Maitrya replied on 2026-12-20 that they are investigating drifts and want both.
Next: Cameron Hughes / Shyam to provide both measures for Maitrya.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1797558374909869 https://mahifx.slack.com/archives/C06TW3D8NMV/p1797807848130319

### cboe-fx-hedging — Cboe FX session and hedging setup
status: open · since: 2026-11-30 · last: 2026-12-15
State: On the 2026-12-15 call Elan was still liaising with Cboe about the bad hedging fills. On the 2026-12-09 call Shyam said Cboe hedging fills and yields have not been good (resting orders get picked off on fast moves), so he is removing the Cboe hedging rule for now; Elan will ask Cboe to flag the tags Mahi hedges on so they are not picked off, as on Toa, and Shyam will put the rule back once that is in place. Earlier detail: Cboe cross-connect via Beeks live since 2026-12-01. The XAU Cboe passive hedging pilot (CboePassive rule on the HRP hybrid hedger, up to 75 oz once gold risk is 27 oz+, joins best bid/offer, never crosses, modelled on Toa's Cboe rule) went live 2026-12-03; first fill 53 oz was +$64/M at inception and -$126/M by 500ms (house perspective). Shyam raised the pull-away hold from 50ms to 3s on 2026-12-03 and switched the pull-away signal to SIGN-ADAPT-IMI on 2026-12-04. The CBOE-TOB placement profile broke Argamon's parquet writer Lambda from 2026-12-02 (no data lost); Shyam removed the entry from marketdata.persistedMarketsSelectors on 2026-12-03 with the persister restart due at EOD.
Next: Elan to get Cboe to flag Mahi's hedging tags; Shyam to re-add the hedging rule afterwards; confirm the EOD persister restart cleared the Lambda alerts.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1796029054311209 https://mahifx.slack.com/archives/C06U76A7ZJR/p1796296748619149 https://mahifx.slack.com/archives/C06U76A7ZJR/p1797302409517589

### nyc-flow-thresh-watch — NYC index flow-price-thresh edit under skew watch
status: open · since: 2026-12-06 · last: 2026-12-14
State: Shyam edited the flow-price-thresh signal on the NYC retail rule for DOWUSD, G30EUR, NDXUSD and SPXUSD on 2026-12-06 (adjustment 0.45 to 0.5 of benchmark spread, ceiling and price-improvement caps up about 11%). The 7d skew-watch read (house perspective, billing counter) shows skew capture held on the changed instruments ($0.39/M) while control fell ($0.37/M to $0.10/M), but published price degraded: NDXUSD availability 90.1% to 37.9%, spread p95 DOWUSD $30/M to $150/M and NDXUSD $34/M to $67/M (part may be coverage or market move). Daria's 2026-12-07 minimum-spread edit falls in the same week and has its own watch; replay waits on a Jenkins launch.
Next: Shyam to decide keep or revert and reply with the result that would make him revert.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1797212674477839

### fill-price-6dp-rounding — VWAP fill at 6dp on multi-level fills
status: open · since: 2026-12-10 · last: 2026-12-14
State: Levi reported on 2026-12-10 a USDCAD sell (107605-1, Darwinex giveup via HRP) filled at 6dp while Argamon's FX default is 5dp, so the client's 5dp fill price conflicted with Mahi's. Nathan explained the order swept two book levels (30k at 1.42546, 20k at 1.42538) because Liquidity Reduction on EXCL_STANDARD counts traded volume at 3x with no burst, so a 324k fill 4ms earlier used 972k of 1M; the VWAP 1.425428 was not rounded back to 5dp on that code path. Published prices were 5dp. Nathan raised it with Dev as an edge case and on 2026-12-14 logged the HRP 5dp/6dp rounding fix, plus a PrimeXM leg-split follow-up, as client requests on the Argamon wiki; Levi will watch for the fix.
Next: Dev to round VWAP fills to the instrument's price format on this path.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1796865639959769 https://mahifx.slack.com/archives/C06TW3D8NMV/p1796868281067669 https://mahifx.slack.com/archives/C06U76A7ZJR/p1797230755458309

### toa-axi-ld-excl-deep — Axi LD session on EXCL_DEEP
status: open · since: 2026-12-11 · last: 2026-12-13
State: Tom reported on 2026-12-11 that Axi's LD XAUUSD subscriptions were failing and EXCL_DEEP was not an option in Toa LD. Rory showed EXCL_DEEP exists only in Toa CHI (LD has AGG_SKEW, AGG_STANDARD, EXCL_PREMIUM, EXCL_STANDARD) and Axi has only the AXI-OZ session in CHI, with no LD session or logon attempts yet. James agreed to add EXCL_DEEP and an AXI-LDN connection for LD; on 2026-12-13 he posted the configured LDN/EXCL_DEEP client connection.
Next: Tom to confirm Axi can log on and subscribe in LD.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1796982848428279 https://mahifx.slack.com/archives/C06TW3D8NMV/p1797165914866529

### compass-26-4-upgrade — Compass 26.4 upgrade and deploys
status: open · since: 2026-08-17 · last: 2026-12-13
State: Argamon moved 26.3 to 26.4 at the 2026-10-10/11 weekend restart (approved by James at RC #7224); known pricing change: with no adjustmentSignalParametersForWidening/Tightening set, prices move by one increment on PSM-W/PSM-T signals, Liam decided to let it go on. Infra main to NYC and a dashboard component deploy (2026-10-13) followed. A further Compass 26.4 release (CHG-2612-C6M3) was approved on 2026-12-11 and went live at the weekend restart (window to 2026-12-13 03:45Z); Liam told the client channel it would be monitored over the open. At 2026-12-13 the change was implemented and verifying, 11 of 15 checks pending, Liam to verify by 2026-12-16.
Next: Liam to close out CHG-2612-C6M3 verification by 2026-12-16; watch PSM widening/tightening effect on pricing.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1786964189701069 https://mahifx.slack.com/archives/C06U76A7ZJR/p1791866233863029 https://mahifx.slack.com/archives/C06U76A7ZJR/p1796995457857369 https://mahifx.slack.com/archives/C06TW3D8NMV/p1797170750643079

### xau-fi-arb-cp-105153 — EA 105153 trying to FI-arb XAU, held by LR
status: open · since: 2026-11-30 · last: 2026-12-11
State: Shyam reported on 2026-12-11 that counterparty 105153, an EA, has made up 42% of the Retail Book's XAU volume since 2026-11-30 and trades almost only when the flow-imbalance skew leaves an apparent arb (82% of its volume on the skewed side). LR slips it more than the arb gives, so it nets positive over 28d: skew -$9.0k (-$10.5/M), LR +$25.1k (+$29.1/M), reval positive, skew profitable outside this CP. Skew is left as is to keep the flow; real-time arb protection is on in case it starts arbing profitably.
Next: Shyam to watch whether the CP starts arbing profitably.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1796959390440819

### client-exec-queries — Execution and pricing questions from ops
status: open · since: 2026-08-17 · last: 2026-12-28
State: Recurring one-off ops questions. Earlier queries (Aug-Oct: slippage, order-book age, pricerInstiLight2, B2PRIME increments) were answered. 2026-11-04 Tom asked where the net volume limit config lives after a 600oz XAUUSD trade group was throttled well below the 100,000 base units/ms setting; James pointed to the Execution Rule and distribution.liquidityThrottle.netVolumeLimitingProfile, explaining it is a small amount and most rules use Don't Cancel, which only extends to the max last-look delay on a buy/sell imbalance so trades can be repriced. The Catch-All profile (not Scope) triggered; James advised setting all profiles to Don't Cancel unless flow is very toxic, and Elan agreed. On 2026-11-20 Tom asked why a Toa LDN client buy (order group 042dr11mg3n) was rejected "Internalisation Disabled IoC expired" when external liquidity looked available; Daria found the client order was FOK and no LP in the pool accepts FOKs, and suggested the client send IOCs or enabling top-up on the execution rule so partial fills can be topped up to a full FOK fill. Elan enabled top-up. On 2026-11-26 James forwarded an HRP booking issue (two XAGUSD confirms rejected "No forward route"); Tom said it was his test account for seeing drop values and had already asked HRP to cancel the drops. On 2026-12-10/11 Maitrya asked how penalties applied to a B2Prime XAUUSD fill (order 567543) after a client complained of slippage; Shyam showed last look did not move it (bid 3790.54 on arrival and at the fill 71ms later) and the full 0.95 against published was liquidity reduction alone at its maximum, built up by four 35 oz market sells in under 2.5s. On 2026-12-28 Tom asked why Centroid showed a tighter USDCNH top of book (6.68482/6.68837) than the client prices and the fill (6.68001/6.69319 core, filled 6.69319) at the Monday open; Isaac explained Wide Spread Suppression on A_CLIENTS caps the published spread (USDCNH 35.5 pips for the first open hour vs 249.9 in other sessions) while 'fill at WSS price' is off (set with Jem in September after FOMC fills), so internalised fills can be worse than the published price when the cap is active. Isaac offered to widen the open-hour cap; Tom will come back if wanted.
Next: Tom to say if he wants the USDCNH open-hour WSS cap widened; Maitrya to confirm the slippage answer is enough; Tom to monitor FOK handling after top-up; Tom to set Catch-All to Don't Cancel; Argamon to raise B2PRIME increments; Rory outcome on the 2026-09-03 liquidity reduction.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1786964549641859 https://mahifx.slack.com/archives/C06TW3D8NMV/p1793795725289139 https://mahifx.slack.com/archives/C06TW3D8NMV/p1795704982274269 https://mahifx.slack.com/archives/C06TW3D8NMV/p1798454929081619

### jane-street-ny4 — Jane Street setup on NY4 via Reactive
status: open · since: 2026-11-23 · last: 2026-12-10
State: Levi chased Mahi on 2026-11-23 for an update on the Reactive Markets request to set up Jane Street on NY4 (handled by email). Test trades to Jane over NWPB succeeded on 2026-12-01; Shyam will move all HRP Jane usage to NWPB pending confirmation from Jane's side. On 2026-12-01 Levi reported Jane St rejecting GBPCHF orders with "cancelled retry #1: quote not found" (orders eventually filled, not critical): Daria explained that when Compass fully consumes a Jane quote that Jane does not refresh, Reactive cancels further orders at that price while Compass still treats the quote as valid; Mahi will review pool options for excessive cancels. Shyam asked Levi to check with Jane via Reactive whether quotes can be pulled once filled; Levi will raise it. On 2026-12-10 Tom queried four Toa LD cancellations (USDJPY, brokered to Jane via Hidden Road overnight); Rory showed Hidden Road cancelled each attempt "quote not found" because its Jane feed still showed 161.031 after the price stopped being tradeable (22:16:27 to 22:19:04 UTC on 2026-12-09), i.e. a stale price on the Hidden Road Jane feed, and advised Argamon to ask Hidden Road whether it came from Jane or their side.
Next: Argamon (Tom) to raise the stale Jane feed with Hidden Road; Levi to report Reactive/Jane's answer on pulling filled quotes; Shyam to discuss pool handling with dev; Jane to confirm all good; Shyam to move HRP Jane usage to NWPB.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1795423330035409 https://mahifx.slack.com/archives/C06TW3D8NMV/p1796190948199659 https://mahifx.slack.com/archives/C06TW3D8NMV/p1796904946838019

### eurgbp-price-variation — EURGBP NYC overnight price variation
status: open · since: 2026-12-09 · last: 2026-12-09
State: Daria changed EURGBP pricing on Argamon NYC to address overnight variation on the published price (earlier spikes flagged 2026-10-21 and 2026-10-30). On 2026-12-07 the synapse floor went from 0.2 to 0.1 pips and SIGN-ADAPT-IMSMA was removed; the same edit flipped synapse attractive to false by mistake, set back to true at 02:30 UTC on 2026-12-09. Retail p95 variation baseline is about 15 $/M London and 20 $/M NY; it fell to 3-4 while attractive was off, but lag rose, so that is not a clean read of the floor change.
Next: skew watch reads at 1h/6h/1d/7d from the fix; revert if p95 is back above 10 $/M at 7d or skew drops vs control.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1796785959036289

### cp-classification-108821 — Counterparty 108821 brokered after quiet spell
status: open · since: 2026-12-07 · last: 2026-12-07
State: Tom asked on 2026-12-07 why counterparty 108821, whose Sept 14-18 USDJPY flow was toxic but internalised, is now brokered despite better December flow (back since 2026-12-02). Cameron Hughes confirmed the cause: the 28-day rolling check tagged it for brokering on 2026-10-15 when the early-week trades rolled out, and with no later trades nothing re-scored it, so the tag persisted into December. September is now out of the window and December is judged alone; Mahi offered to remove it from the brokering list manually.
Next: Tom to say whether Mahi should take 108821 off the brokering list now (thread had 4 replies, not visible).
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1796652810265119 https://mahifx.slack.com/archives/C06TW3D8NMV/p1796654868944559

### xau-beta-pricing-tuning — XAU beta pricing and Jane reference remap
status: open · since: 2026-12-02 · last: 2026-12-02
State: Shyam made a series of pricing config edits on 2026-12-02: the seven XAUUSD signal entries (flow-price-thresh at 0.3 of benchmark spread plus six FMR widening tiers) were added to the beta market rule, then a 60s defensive hold and a tightening-strategy change on the beta retail rule, and finally the reference/benchmark market was remapped from JANE_RCTV_HRP_1 to JANE_RCTV_NWPB_1 across arb protection, minimum spread and reference selectors (XAUUSD, MXN, ZAR, EURJPY, AUDCAD, ILS). The skew-watch routine reads the billing counter (house perspective): the 1d read on the first edit was XAUUSD -$0.03/M on $3.62bn before and +$0.86/M on $1.58bn after, vs control $0.21/M to $0.30/M; the verdict comes at day 7 and replays await a Jenkins launch. Shyam has an open PR (MahiProduct #340) to stop Skew watch reading beta prices but cannot merge it.
Next: Shyam to give the revert condition and merge the Skew watch PR; day-7 verdict from skew-watch.
Refs: https://mahifx.slack.com/archives/C06U76A7ZJR/p1796223032153579 https://mahifx.slack.com/archives/C06U76A7ZJR/p1796251706463189

### centroid-ny-to-pxm — Centroid bridge IP change and NY PXM migration
status: closed · since: 2026-06-09 · last: 2026-11-16 · closed: 2026-12-21
State: No activity since 2026-11-16; assumed resolved (Centroid's explanation for the 2026-11-13 stall and the new-IP route change were never confirmed in channel). Argamon NY moved its bridge from Centroid to PXM on the 2026-09-26/27 weekend (ZD 23532). Centroid's bridge IP changed to 192.229.22.160 (2026-10-21), outside the Beeks cross-connect range, so Centroid must advertise it (NOCINT-856420, ZD 23672); Tokyo link cutover 2026-10-31 (CHG-2610-HSJB) dropped Centroid FIX sessions up to 60 min. On 2026-11-13 the Centroid retail price session went quiet 16:01-16:11 UTC (retail MT4/MT5 down ~10 min; nothing restarted on Mahi's side) and Nevio was to ask Centroid why. On 2026-11-16 the Centroid UAT price session was dropping and reconnecting; live sessions fine, Levi checking.
Refs: https://mahifx.slack.com/archives/C06TW3D8NMV/p1781000635571119 https://mahifx.slack.com/archives/C06U76A7ZJR/p1793206534345309 https://mahifx.slack.com/archives/C06TW3D8NMV/p1794589247435179 https://mahifx.slack.com/archives/C06TW3D8NMV/p1794794780957499

## Arc
- 2026-06-26 — TraderEvolution discontinued; Argamon retail clients moved to MT5
- 2026-08-24 — Argamon asks for weekly calls again; plan to bring indices into Compass
- 2026-08-28 — MT5 drop copy live for Argamon
- 2026-08-31 — Argamon exploring 500:1 leverage and B-booking; Mahi starts risk sims
- 2026-09-10 — G30EUR live, brokered to Jump; other indices follow 2026-09-11
- 2026-09-23 — CFD internalisation switched on
- 2026-09-27 — NY bridge moved from Centroid to PXM
- 2026-10-11 — Compass 26.4 live at weekend restart
- 2026-10-21 — Retail FX book moved to G8-Cap (500k internalised inventory cap) to support higher leverage
