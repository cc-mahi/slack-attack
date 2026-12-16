---
slug: pepperstone
aliases: [pepperstone-crypto, pepperstone-cfd]
refs:
  vibepulse: [../VibePulse/.claude/clients/pepperstone.yaml, ../VibePulse/.claude/clients/pepperstone-crypto.yaml]
  billing: ../MahiProduct/data/billing/clients.json     # entry: pepperstone
  hosts: ../MahiProduct/data/client-hosts.json          # entries: pepperstone, pepperstone-cfd, pepperstone-crypto
  wiki: ../MahiProduct/wiki/clients/pepperstone.md
channels:
  internal-pepperstone: C033K2P0RPT
  mahi-pepperstone-vnd: C06AR8MT8NT
contacts:
  - {name: "Stephen Hendrie", role: "exchange/product lead; main counterpart"}
  - {name: "Marianna Konstantinidi (MK)", role: "trading ops, CFD/crypto config, CFD sponsor"}
  - {name: "Reece Singh", role: "ops; classification, YPs"}
  - {name: "Ruby Wang", role: "OZ/exchange trading ops"}
  - {name: "Diego Arranz", role: "CFD ops, OZ config, IP whitelisting"}
  - {name: "Gabriel Bignon", role: "YP/arb, failover breaks", confidence: low}
  - {name: "Tom Smith", role: "tech/ops: DB/IP (not Tom Williams)", confidence: low}
  - {name: "Tom Williams", role: "COO since 2026-08"}
last_catchup: 2026-12-16T08:13:25Z
status: active
---

## Now
ASX200 and ten other CFD indices flickered at reopens (stale normalisation basis); pepperCFD moved to EWMA 12-16, index review and MK's first-hour-disable question open. NDX buys cancelled 12-09 over a failover session (explained). XBTUSD arb rotation (12-03, ~-$42.8k): new-account gates agreed to try (switch-on unconfirmed), XBT skew cap owed; tickets 23949/23950. HRP-GOLDI fill gap is a funding-shift booking quirk; Stephen's OK on GOLDI selling owed. XAU PSM proposal with MK; FX upload3 awaiting file; FX warehousing-vs-Compass report to MK 12-17. Owed: FX SI report, GBPUSD FI loss look, 26D-Toxic whitelist answer, XBT/XET cross. CFD licence steps to USD 45k/month; day rate contested.

## Streams

### cfd-index-reopen-flicker — CFD index price flicker after reopen (stale normalisation basis)
status: open · since: 2026-12-16 · last: 2026-12-16
State: Ruby asked 12-16 about a bumpy ASX200 price at the 23:00Z reopen. Nathan: Jump and Velocity quoted ~14 points apart and the 30s-average normalisation basis was stale from before the roll, so the combined book crossed and the price flipped between LPs. It hit 11 of 33 ASX200 reopens 1 Nov to 15 Dec (worst 16.1 points 15 Dec) and ten other indices (AEX, C50, HSI, HSF, UKU, CHS, NDX, NDU, S30, RTY). Ruby agreed and Nathan switched benchmarkNormalisedAverageType from SMA to EWMA on pepperCFD, live 03:54Z. 12-16 MK asked whether disabling normalisation and failovers for the first hour is safest, citing her 11-30 G30EUR report; unanswered.
Next: Nathan to review the other indices and report to Ruby; Mahi to answer MK on the first-hour disable and full index review.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1797383395154999 https://mahifx.slack.com/archives/C06AR8MT8NT/p1797405857679139?thread_ts=1797383395.154999&cid=C06AR8MT8NT https://mahifx.slack.com/archives/C033K2P0RPT/p1797392560712899

### cfd-ndx-failover-cancels — NDX buys cancelled for no price on a failover session into NY
status: open · since: 2026-12-14 · last: 2026-12-15
State: Reece asked 12-14 why two NDX buys (10.6 and 3.3, 21:41:05Z 12-09) from one account were cancelled. Rory: 26Degrees and Velocity both pulled NDX quotes in a 200-point drop, leaving Mahi's price blank ~70 ms; the orders arrived in that gap over the LDN bridge failover session into NY (271 ms vs a normal 34 ms). Reece thanked him 12-15; no follow-up asked.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1797259529832169?thread_ts=1797259529.832169&cid=C06AR8MT8NT https://mahifx.slack.com/archives/C06AR8MT8NT/p1797320532247789?thread_ts=1797259529.832169&cid=C06AR8MT8NT

### crypto-yield-psm — Crypto yields down; PSM scoping for XBTUSD/XETUSD
status: open · since: 2026-10-06 · last: 2026-12-14
State: 12-14 Daria: XETXBT is being priced on the beta LDN and beta NYC models in the crypto env. 12-06 she asked where the XBT/XET cross got to; no setup had started. 11-29 the client-approved $9 XBTUSD PSM shape went live on NYC and LDN (average ~$9.05); 12-02 Reece's 15-20 spread query was the shape working as designed.
Next: Isaac to monitor production against the beta numbers and report to MK; Isaac to send MK PnL/spread numbers for PSM variants; XETUSD still to scope; Isaac to say whether the XBT/XET cross hit blockers.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1791285982179839 https://mahifx.slack.com/archives/C033K2P0RPT/p1797282409025389

### ust-reference-price — UST priced off a single B2C2 reference, exploited
status: open · since: 2026-12-11 · last: 2026-12-11
State: Daria 12-11: Pepperstone's exchange showed a UST price off B2C2, the only reference market configured, and it was exploited for a small loss on 12-10. The 12-10 reference and benchmark market changes look promising at smaller scale.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1796957981193249 https://mahifx.slack.com/archives/C033K2P0RPT/p1796958073373909

### xau-psm-proposal — XAU adaptive-spread (PSM) proposal to Pepperstone
status: open · since: 2026-12-09 · last: 2026-12-10
State: Shyam sent the XAU PSM proposal (three options on their own flow 26 Oct to 8 Dec) to Pepperstone in the shared channel 12-09 23:25Z. Option A keeps the quote at or just under today's, adding an estimated $0.78/M (~$11.7k a day), assuming an unconfirmed 8c bridge minimum spread. MK replied 12-10 she will review and come back.
Next: MK to review and respond; Pepperstone to confirm the 8c bridge minimum and any target average spread.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1796787404648169 https://mahifx.slack.com/archives/C06AR8MT8NT/p1796858704135759 https://mahifx.slack.com/archives/C06AR8MT8NT/p1796885575221589?thread_ts=1796858704.135759&cid=C06AR8MT8NT

### crypto-hedging — Crypto spot hedger tuning and LP de-prioritisation
status: open · since: 2026-07-13 · last: 2026-12-09
State: 12-08 Daria: HRP positions stable since the 12-07 changes; B2C2_NYC cancels partly transatlantic latency. Daria offered two LDN options for CFD crypto hedging: switch NY to LDN, or run both regions like spot (over-hedge risk); she favours the latter. Stephen: calmer, wary of both, wants more monitoring time; B2C2 loosened hub settings to 1bp 12-09. 12-01 75% of SI hedger XBTUSD orders to B2C2 were cancelled; Daria raised orderSpeedScaling 0.2 to 0.5 and reviews daily. 11-30 HRP_PROXY XBTUSD limited to 100 XBT. Stephen (10-20): XAUT/PAXG hedging has no cost benefit.
Tag 1003 on the crypto Arb/Hybrid NYC hedgers in FX (MK 11-16; hybrid off in FX is intentional).
Next: Kate to confirm 1003 is live on both hedgers; Daria to keep monitoring B2C2 fill ratio and HRP positions after the B2C2 1bp change; Stephen to discuss LDN hedging with his team and may raise B2C2 infrastructure/speed; Stephen to decide whether to drop XAUT/PAXG from SI hedging; Diego to get HRP's answer on the PEP-LD4_Q feed now tagged HRP-2 (Mahi's HRP_LDN mapping is HRP-Agg, so London has no HRP data since 2026-10-18), then Shyam to update it.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1783981698651339 https://mahifx.slack.com/archives/C06AR8MT8NT/p1796799373709299?thread_ts=1795735350.145989&cid=C06AR8MT8NT

### classification-upload — Pepperstone's own counterparty classification upload (SOW #5)
status: open · since: 2026-05-19 · last: 2026-12-10
State: 12-10 Reece asked to extend the analysis window for upload 1/2/3 to one week; Isaac: uploads have no check keys so the window is not config-driven (1h default), asked hardcoded vs configurable, Reece wants configurable (no commitment yet). 12-09 Reece asked for FX upload3 to map to Dynamic Arb execution; Cameron Hughes added an UPLOAD3 download entry and a "Dynamic Arbitrageurs Upload3" execution rule on B-CHINA, B-RETAIL and B-PRO and bounced backgroundJobs NY and LDN; B Book.upload3.list not yet written, next download 16:00Z, Reece asked to confirm the file is in classifications-upload/fx/. Crypto live since 11-06 with up to three lists; Reece's 116-account list loads hourly into UPLOAD1 (NYC). 12-08 Isaac switched FX uploads on (hourly), Upload 1 routed to B_BOOK_SHARP (unchecked). 12-02 MK asked for crypto upload 1 to route to BSHARP; Kate: no BSHARP channel in crypto yet. 12-04 classifier feeds upload2 into a forced-internalisation rule on crypto NY (delayed). CFD has no download config yet.
Next: Mahi (Isaac) to make the upload analysis window configurable; Reece to confirm upload3.csv is in the FX bucket and Mahi to check the list loads; Pepperstone to cut upload cadence to 30 min and fix the classifier lag; MK to answer Kate on a crypto BSHARP channel; ask whether each platform gets its own list; add FX and CFD download config on request; Liam to confirm the SOW is issued.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1779146841798919 https://mahifx.slack.com/archives/C06AR8MT8NT/p1796750906738129 https://mahifx.slack.com/archives/C06AR8MT8NT/p1796831262899549 https://mahifx.slack.com/archives/C06AR8MT8NT/p1796898660665559?thread_ts=1796898660.665559&cid=C06AR8MT8NT

### data-access — Pepperstone DB, S3/Athena access and IP whitelists
status: open · since: 2026-06-29 · last: 2026-12-09
State: 12-09 Tom Smith asked for SELECT on EnrichedTradeOutputSummary in the CFD and crypto MySQL instances (FX already has it); Liam recommended yieldprofiles_latest in Pulse instead and Tom said that is fine, so the grant looks dropped. Sebastian Andrews' DB access fails on TCP 3306 from WARP (last chased 09-28). Also open: James White's trade_id outliers, Reece's S3 backfill. 11-25 Tom's static IP set up on the DB instances, pending Beeks whitelist. 11-27 Tom asked for an upload endpoint for failover-break adjustments (unanswered).
Next: Mahi to answer Tom on a manual-adjustment upload route; Beeks to whitelist Tom's static IP; Mahi to answer Sebastian, James and Reece.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1782731133990719 https://mahifx.slack.com/archives/C06AR8MT8NT/p1796823442378959

### echo-commission-column — Fills via CP pool markup through execution rules vs the Echo commission column
status: open · since: 2026-12-08 · last: 2026-12-08
State: 12-08 MK asked whether a CP-pool fill with markup from execution rules (not channels) should show under Echo's commission column, or whether it is reserved for channel markups. Cameron Hughes replied he is checking.
Next: Cameron Hughes to answer MK.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1796715386733959 https://mahifx.slack.com/archives/C06AR8MT8NT/p1796716465948269

### cfd-pricing-feeds — CFD feed gaps, reference-market changes and indicative alerts
status: open · since: 2026-09-22 · last: 2026-12-07
State: 12-03 G30EUR spiked at the 23:00Z reopen: JUMP, the only live feed, quoted ~130 points off until Velocity opened. Kate proposed delaying G30 opens a few seconds (MK wants all indices; Daria offered 5s); Nathan removed JUMP from the CFD MWMS benchmarks 12-07 at MK's preference (see cfd-index-reopen-flicker). Reopen delay not set. USDCLP gap (09-22) is QRT-side. IG fallback live 10-27, next cash close unchecked. VELOCITY_LDN does not price JPXJPY. 11-28 three CFD LDN pool processes would not start (AMD24USD has no driver).
Next: MK to say whether she still wants a delay on index opens; Mahi to give AMD24USD a driver or remove it from the pool and confirm the three units are up; Reece to check whether VELOCITY_LDN should stream JPXJPY; Isaac/Shyam to do the OOH timetable update; Pepperstone to chase OneZero on USDCLP.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1790096194336949 https://mahifx.slack.com/archives/C06AR8MT8NT/p1796606817629519?thread_ts=1796316791.872949&cid=C06AR8MT8NT

### perp-hedge-loop — Perp hedges routed back to Compass via HRP_PROXY; position breaks
status: open · since: 2026-12-04 · last: 2026-12-16
State: 12-16 Tom Williams queried why HRP-GOLDI hedge fills sat away from the request price. Diego: quotes carry a Hyperliquid funding shift, but fills carry it only when it hurts the taker (a booking difference, ~7.7 bps per gold round trip); Pepperstone are looking at changing the setting. Daria: that slippage fed the cost behind the 11-26 removal. 12-04 Stephen paused the perp hedger: HRP_PROXY orders looped back into Compass (Diego fixing OZ routing); HRP_GOLDI_NYC was removed 11-26, Stephen did not recall agreeing. 12-06 Shyam: the hybrid could not hedge XAU (no reference mid on HRP_PROXY), XAUUSD-PERP grew ~487 to ~1,001 oz; Pepperstone cut the HRP NOP over the weekend (re-added 12-06). A reboot moved XAU and NDX to HRP_GOLDI_NYC, now selling the long (~690 oz left). The -$82.5k PnL alert is a frozen valuation seed, not real; XAG, SPX, CL1 and CO1 marks look frozen too.
Next: Stephen to confirm GOLDI is acceptable; Mahi to add a reference market for XAUUSD-PERP-NYC and other frozen perps; Diego to finish the OZ routing fix; Daria to adjust PASSTHROUGH_HRP.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1796345661075469 https://mahifx.slack.com/archives/C033K2P0RPT/p1796351976233599 https://mahifx.slack.com/archives/C033K2P0RPT/p1796590567672859 https://mahifx.slack.com/archives/C06AR8MT8NT/p1797390365282049?thread_ts=1797374466.906159&cid=C06AR8MT8NT

### crypto-a-book-arb — Crypto A-book arb rotating accounts; realtime detection and XBT skew
status: open · since: 2026-10-29 · last: 2026-12-04
State: 12-03 an XBTUSD arb on crypto NYC cost about -$42.8k: ~84 sequential MT5 accounts (8 bot users), each classified after ~130 fills then abandoned. Daria turned XBTUSD skew down 12-03 (30 Nov changes replay pending); MK 12-04 wants skew capped and Andrew will review sizes. Andrew 12-04: new-account gates (unseen for 56 days; first 24h: 10 fills and $50k in the last hour below -$50/M) cut the 3 Dec pre-classification loss from ~$16.6k to ~$2.6k; 0.8% false positives. MK: no harm trying; Andrew proposed enabling analytics.realtimeArbDetection.newAccount and bouncing riskPath (execution unseen). Analytics tickets 23949, 23950.
Next: Andrew/Daria to confirm the new-account switch is live and report 1h/6h results; Daria to finish the skew replay and size cap for Stephen/MK; Pepperstone to move upload2 cadence to 30 min and fix the classifier delay; Analytics to work 23949 and 23950; Stephen to try S3 whitelisting.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1792355023754729?thread_ts=1792355023.754729&cid=C06AR8MT8NT https://mahifx.slack.com/archives/C06AR8MT8NT/p1796378761334889?thread_ts=1796356196.614159&cid=C06AR8MT8NT https://mahifx.slack.com/archives/C06AR8MT8NT/p1796383836119479?thread_ts=1796356196.614159&cid=C06AR8MT8NT https://mahifx.slack.com/archives/C06AR8MT8NT/p1796378979930589

### compass-26-4-upgrade — FX and CFD environments upgraded to Compass 26.4
status: open · since: 2026-11-13 · last: 2026-12-04
State: Crypto upgraded to 26.4 12-03/04 (CHG-2612-QX1F), Stephen approved. Liam raised CHG-2612-FRQ2 moving Compass to Java 25 at the 12-06 weekend reboots. FX and CFD upgraded 11-14 (CHG-2611-542H), 8 checks pending. Kill-switch fixes 11-21: FX (P53V), CFD (CRJQ, 6 of 8 checks pending); LDN Java 25 (ZVKQ, 3 of 6 pending).
Next: Arun to verify 542H (was due 2026-11-17); Liam to verify CRJQ, ZVKQ and the Java4Shell stopgap restarts (CHG-2611-8S2H, GD62; 4 of 6 checks pending); Arun/Liam to verify QX1F and FRQ2.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1794567662931909 https://mahifx.slack.com/archives/C06AR8MT8NT/p1796330495169629?thread_ts=1796330495.169629&cid=C06AR8MT8NT

### kraken-entity-move — Kraken credentials swap for Pepperstone crypto (entity move)
status: open · since: 2026-12-02 · last: 2026-12-03
State: Daria swapped the Kraken credentials 12-02 for the entity move; orders failed logon until she restarted fixMDKraken and fixOrdersKraken; connected 02:42Z 12-03.
Next: Confirm Kraken orders stay up through the next session.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1796254976411899 https://mahifx.slack.com/archives/C033K2P0RPT/p1796265744028429

### barclays-adapters — Barclays maker adapters offboarded; UBS via Wedbush coming
status: open · since: 2026-11-11 · last: 2026-12-11
State: 12-11 Daria: UBS_WB_LDN may stop connecting once OZ set a new password (they had set it with the port); unused for now, so it needs the new password and an EOD restart. 12-02 NY reuses the old Barclays session, configured pending EOD restarts; LDN is a new taker over stunnel and Daria asked for X-Connect (Diego checking). Daria switched markets to UBS_WB_LDN/NY 12-02; a 7-day skew watch is open. Barclays maker adapters disabled, being offboarded.
Next: OZ to supply the UBS_WB_LDN password, Mahi to restart at EOD; Diego to get X-Connect details for LDN; Mahi to restart NY at EOD and bring up LDN; Daria to name the skew-watch revert criterion.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1794404269481209 https://mahifx.slack.com/archives/C06AR8MT8NT/p1796251196122419 https://mahifx.slack.com/archives/C033K2P0RPT/p1796958418747899

### crypto-ldn-admin-kernel — Crypto LDN admin server fails to boot new kernel after patching
status: open · since: 2026-11-29 · last: 2026-12-02
State: ln-admin-1 patched 11-29 (CHG-2611-AGAH) failed to boot the new kernel; Beeks booted the previous one; trading and NY unaffected. The new kernel is still the boot default, so avoid restarts until Beeks rebuilds the image (NOCINT-863876, Zendesk 23922); outcome of Beeks' 12-03 look not seen. ny-admin-1 due 6 Dec.
Next: Beeks to rebuild the kernel image; hold ln-admin-1 patching and consider holding ny-admin-1 on 6 Dec.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1795993130227019 https://mahifx.slack.com/archives/C06AR8MT8NT/p1796232313795039

### perps-pricing — Perp instruments: pricing, hedging cost, new perps
status: open · since: 2026-06-26 · last: 2026-11-30
State: 11-30 Daria asked whether hybridHedgerPerpsNYC1 should be off (no reply). Isaac finds perp hedging costly (+$37.3k spread vs -$32.0k hedging); proposes only XAUUSD-PERP stays in the hedger. Copper perps staged 11-17; XAGUSD-PERP unlaunched; 11-26 MK asked for CL1USDPERP.
Next: Pepperstone/Mahi to confirm whether hybridHedgerPerpsNYC1 should be off; Mahi to add CL1USDPERP from HRP; Isaac to raise hedger removal with Stephen/MK; Shyam to confirm copper live after the 11-17 restart; Pepperstone to launch XAGUSD-PERP.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1793788289609159 https://mahifx.slack.com/archives/C06AR8MT8NT/p1795182632653789?thread_ts=1795182632.653789&cid=C06AR8MT8NT https://mahifx.slack.com/archives/C06AR8MT8NT/p1796078134003439

### fi-skew-tuning — FI/skew/LR sizing and signals across FX, CFD and metals
status: open · since: 2026-08-18 · last: 2026-11-30
State: 11-30 Shyam: XAU PSM replay vs prod: ~$8.6k/day uplift if all NYC gold moved onto it. MK approved promoting HSIHKD, JPXJPY, XAUUSD-F, NDXUSD to the price signal (monitoring). 11-16 MK: FI GBPUSD PnL negative 12 Nov; Rory to look.
Next: Rory/Nathan to look at the GBPUSD FI loss on the evening of 2026-11-12; Nathan to report on CFD skew.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1787060801310749 https://mahifx.slack.com/archives/C033K2P0RPT/p1796079442850909

### cfd-session-spreads — CFD custom sessions, BMSL timezone overrides and thin layers
status: open · since: 2026-11-09 · last: 2026-11-23
State: MK (11-09) saw wide ASXAUD spreads at the open (Isaac moved the custom session to 09:30 Sydney) and reports a missing deeper G30EUR layer, broken audit history and G30EUR 0.01 orders cancelling. 11-20 Kate reverted the ASX timezone table. 11-23 MK asked to remove the leftover 22:30-23:00 Sydney entry from Custom 2 so ROLL and SNGMON apply; no reply yet.
Next: Mahi to remove the Custom 2 22:30-23:00 Sydney entry for MK; Isaac/MK to confirm the ASXAUD open under the reverted table; Rory to look at the G30EUR layer and audit history; MK to decide on G30 min quantity.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1794221476797189 https://mahifx.slack.com/archives/C06AR8MT8NT/p1795432877937119

### gateway-cpi-reject — NY gateway kill switch trips on data events (CPI, FOMC)
status: open · since: 2026-10-14 · last: 2026-11-20
State: tripped again 11-20 (LDN clientDistributionGateway1; books off): slow consumer on the NYC failover sessions. Liam: a 26.4 kill-switch regression raises the trip rate, fixed on FX and CFD 11-21, crypto next; a network-path disconnect problem is under review with OZ.
Next: Liam to verify the fix after the weekend and schedule crypto; Mahi (Rory/Nathan) owes Diego the CPI kill-switch explanation; Mahi to decide failover-exempt levels.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1791997243862479 https://mahifx.slack.com/archives/C06AR8MT8NT/p1795185336168619 https://mahifx.slack.com/archives/C033K2P0RPT/p1795187036575319

### cfd-depth-cap — CATTLEUSD 96k trade break: spread layers and distributed quantity cap
status: open · since: 2026-10-29 · last: 2026-11-20
State: 96k CATTLEUSD trade broke (published 40k, cap 70k); Nathan raised depth to 100k; MK asked Cameron Hughes to double cattle quantities. 11-20 HSIHKD buys of 212.4 exceeded the 200 published; William added a 300 tier.
Next: Cameron Hughes to double the cattle quantities as MK asked; Gabriel to confirm his question is answered; check other thin commodity books for single-layer depth.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1793234694691149 https://mahifx.slack.com/archives/C06AR8MT8NT/p1795207562317369?thread_ts=1795207562.317369&cid=C06AR8MT8NT

### fx-si-sims — FX B-book SI/inventory sims for Pepperstone
status: open · since: 2026-08-27 · last: 2026-12-16
State: 12-16 Nathan: MK shared two more years of FX B-book trade data; he simulated warehousing against a Compass-managed book and plans to send her the report 12-17. Stephen thinks pure B-booking is wrong, but every simulated SI method exceeds the USD 200M prime-broker credit limit. Nathan's FX SI report (28 pairs) due 11-20; 11-19 posted amended.
Next: Nathan to send MK the SI report by 2026-11-20; Nathan to rework artefacts toward risk within the USD 200M limit; Stephen to send exact credit numbers.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1787786333971199 https://mahifx.slack.com/archives/C033K2P0RPT/p1797392636992779

### toxic-pool-failover — Toxic client internalised after failover to LD, request for hard 26D whitelist
status: open · since: 2026-10-26 · last: 2026-11-17
State: 10-26 a 26D Toxic Pool client traded EURCAD and was internalised after a brief failover to LD. Stephen asked for a 100% 26D-Toxic whitelist; no answer seen. 11-16 Compass cannot bulk-edit the pool.
Next: Shyam to answer Stephen on a no-exceptions 26D-Toxic whitelist and the failover internalisation.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1792988548313129?thread_ts=1792988548.313129&cid=C06AR8MT8NT https://mahifx.slack.com/archives/C06AR8MT8NT/p1794874640691249?thread_ts=1794870549.915759&cid=C06AR8MT8NT

### crypto-si-hedger-stop — Crypto SI hedger terminated on first order breach over the weekend
status: open · since: 2026-11-14 · last: 2026-11-16
State: RCA: oneZero LD4 hub silent ~6 min from 03:17Z Sat 11-14 after two ETH sells; with order breach limit 0 the NY hedger terminated and the SI book sat unhedged ~24h. Restart slots agreed 11-15; HRP NOP limit cut 11-14.
Next: Engineering to decide breach behaviour (degrade vs terminate, configurable); infra with oneZero on the hub outage and a backup endpoint; review the 30s heartbeat; Daria to leave a bigger gap between regional restarts.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1794798340059999 https://mahifx.slack.com/archives/C033K2P0RPT/p1794798470888159?thread_ts=1794798340.059999&cid=C033K2P0RPT

### baml-ioc-cancels — BAML cancelling NZDUSD hedge IoCs at a displayed price
status: watching · since: 2026-12-07 · last: 2026-12-08
State: BAML cancelled 12 NZDUSD hedge IoCs 12-07, 7 declined at a price it kept displaying; risk cleared elsewhere, nothing wrong on the Mahi side.
Next: Ruby to raise the declined-at-displayed-price IoCs with BAML.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1796686101725089 https://mahifx.slack.com/archives/C06AR8MT8NT/p1796688486038469

### cfd-licence-fee — CFD licence fee step-up at month 4 and quarterly review prep
status: watching · since: 2026-10-19 · last: 2026-11-03
State: no mention since 11-03 (Global Quarterly Steering). CFD licence month 4 lifts the fee from USD 30k to USD 45k a month; Andrew wanted Pepperstone reminded (Bonnie); not visible whether it was.
Next: Check the meeting notes for whether the step-up and open QBR checks were covered; if not, raise it before the next invoice.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1792425618470259 https://mahifx.slack.com/archives/C033K2P0RPT/p1793697818244769

### fx-a-book-hedging — FX A-book metals hedging, LP limits and prime-broker positions
status: watching · since: 2026-09-14 · last: 2026-10-29
State: no activity since 10-29. Metals hedge via Finalto and Invast (since 09-18). 10-26 ISPRIME XAUUSD position despite LPR rules; Kate loosened metals LPR conditions, Daria added immediate LPR rules; 10-29 MK asked to keep XAU risk near 0.
Next: Daria/Kate to answer MK on holding XAU near zero and review the loosened LPR conditions.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1789365103971619 https://mahifx.slack.com/archives/C06AR8MT8NT/p1793272154618899

### dev-day-rate — Pepperstone procurement challenges the USD 1,500 SOW day rate
status: watching · since: 2026-10-22 · last: 2026-10-22
State: Procurement objected to the day rate rising from USD 1,000 to 1,500; SOW #4 agreed at 1,250. Bonnie's reply not seen sent.
Next: Bonnie to send/revise the reply to Lisa; Liam to review the draft.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1792657103153339 https://mahifx.slack.com/archives/C033K2P0RPT/p1792688981792389

### nfp-value-add — NFP value-add draft for Pepperstone, figures corrected
status: closed · since: 2026-11-06 · last: 2026-11-11 · closed: 2026-12-15
State: no activity since 11-11; assumed resolved. Corrected figures (Isaac 11-11) cut Will's 11-06 numbers ~3x.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1794397891032079

### crypto-hedger-tag — Counterparty tag 1003 on crypto hedgers in the FX environment
status: closed · since: 2026-11-16 · last: 2026-11-17 · closed: 2026-12-04
State: merged into crypto-hedging.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1794846344426819

### crypto-restart-window — Agreed restart slots for crypto; HRP NOP limit cut
status: closed · since: 2026-11-14 · last: 2026-11-16 · closed: 2026-12-04
State: merged into crypto-si-hedger-stop.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1794776442047159

### ton-pricing-gap — No TONUSD quotes since 2026-11-10 (LMAX feed stopped)
status: closed · since: 2026-11-12 · last: 2026-11-12 · closed: 2026-12-03
State: LMAX (only feeder) stopped TONUSD 2026-11-10; no activity since; assumed resolved.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1794517157344189

### xau-cpi-price-gap — XAUUSD pricing gap and delayed fills at the 2026-11-10 CPI release
status: closed · since: 2026-11-11 · last: 2026-11-12 · closed: 2026-12-03
State: XAUUSD indicative 13:30:01-06Z 2026-11-10 (all benchmark LPs stopped); fill delay was OZ hub queueing. Assumed resolved.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1794416974543159

### arb-list-gap — 78 of 116 latency arbers missing from the B-book dynamic arb list
status: closed · since: 2026-11-05 · last: 2026-11-06 · closed: 2026-12-07
State: no activity since 2026-11-06; assumed resolved or superseded by the new-account arb gates (see crypto-a-book-arb).
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1793857304268939

### a-book-client-risk — Client losing A-book money, accounts trading both books
status: closed · since: 2026-11-06 · last: 2026-11-06 · closed: 2026-12-03
State: Stephen brokered the client meanwhile; Daria to review the counterparty mid; no activity since 2026-11-06; assumed resolved.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1793929253708569

### normalisation-mid — Model mid diverging from the normalisation market
status: closed · since: 2026-11-05 · last: 2026-11-06 · closed: 2026-12-03
State: Tom saw no issue; assumed resolved.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1793922940079729

### polaris-migration — Spot crypto moving from Modulus to Polaris (SOW)
status: closed · since: 2026-08-21 · last: 2026-11-05 · closed: 2026-12-07
State: no activity since 2026-11-05; assumed resolved (crypto upgraded to 26.4 on 12-03/04, backup trader unconfirmed).
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1793856168156919

### cfd-equities — Pepperstone CFD equities to be priced by Mahi
status: closed · since: 2026-11-03 · last: 2026-11-04 · closed: 2026-12-07
State: no activity since 2026-11-04; assumed resolved.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1793699237499969

### cfd-hedging — CFD inventory hedger rejections, LP liquidity and risk controls
status: closed · since: 2026-07-27 · last: 2026-10-13 · closed: 2026-12-09
State: no activity since 2026-10-13; assumed resolved (NG1 hedging stopped 08-06 at a USD 3M trigger).
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1791898246094219

### lmax-unknown-fills — Unbooked LMAX fills on crypto LDN spot account
status: closed · since: 2026-11-24 · last: 2026-12-10 · closed: 2026-12-11
State: unbooked LMAX fills on crypto LDN spot are Pepperstone treasury moving funds; Tom Smith confirmed 12-10 and Inald agreed to filter the unhandledTradeReport alerts.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1796911990818609?thread_ts=1796911749.801139&cid=C06AR8MT8NT

## Arc
- 2023-07-31 — Pepperstone board approves including CFDs
- 2023-12-21 — 3-year MSA signed (MFXEcho + Compass + Pulse, FX and metals)
- 2024-04 — Compass live in production for FX MM
- 2025-07-16 — 3rd Addendum: term to 2028-07-16, no termination for convenience
- 2026-Q1 — CFD licence signed; crypto SI profitable every week of 2026
- 2026-07-22 — CFD desk live (NY and LDN)
- 2026-08 — Tom Williams promoted to COO; Stephen Hendrie becomes main counterpart
- 2026-08-21 — Rob Bowen leaves Pepperstone; Pepperstone drops Modulus for spot crypto
