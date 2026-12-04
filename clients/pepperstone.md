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
last_catchup: 2026-12-04T08:14:56Z
status: active
---

## Now
XBTUSD arb on crypto NYC 12-03 (~-$42.8k, ~84 rotating MT5 accounts): skew turned down, replay and new-account arb criteria pending; Analytics tickets 23949/23950. Perp hedges looped back to Compass via HRP_PROXY 12-04: Stephen paused/flattened, Diego fixing OZ routing, Goldi removal questioned. Crypto upgraded to 26.4 12-03/04; Crypto LDN admin kernel (Beeks 12-03) and UBS-via-Wedbush LDN X-Connect still open.
Kill-switch fixes out on FX and CFD; crypto SI hedger outage (11-14) fix open; G30 reopen delay agreed in principle.
Owed: FX SI report, 1003 tag on crypto hedgers, GBPUSD FI loss look, 78 missing arbers, 26D-Toxic whitelist answer, spot backup trader. CFD licence steps to USD 45k/month; procurement contests the USD 1,500 day rate.

## Streams

### crypto-a-book-arb — Crypto A-book arb rotating accounts; realtime detection and XBT skew
status: open · since: 2026-10-29 · last: 2026-12-04
State: 12-03 an XBTUSD arb on crypto NYC cost about -$42.8k (counter): about 84 sequential 516xxxxx MT5 accounts, a new one every ~6 min, each classified a median 7s after crossing 20 fills / $2M / -$30/M but losing ~$263 (-$127/M) first, then switching account after ~2 fills. Stephen sees 8 distinct bot users (~$2k per profile; user tag not sent on to Mahi). Daria turned XBTUSD skew right down 12-03 20:39Z while reviewing the 30 Nov skew changes (replay pending; p90 fill-through-mid widened 4.5 to 7 bps, 8.6 on 3 Dec). Added a 30 min / -$2k fiPnlDrop alert (would have fired 13:10Z, not 20:12Z). Dev adding realtime-arb criteria to lower new-account thresholds (days); Andrew's proposed thresholds (20 trades/$250k at -$50/M) still need sim replay. Handed to Analytics as Zendesk 23949 (skew PnL split across CLIENTS_NYC vs OFF_BOOK_CLIENTS_3H) and 23950 (XBT skew config review). XBT skew went price-move-relative 11-30; the 12-01 review owed to Stephen not seen.
Next: Analytics to work 23949 and 23950; Daria to finish the replay and update Pepperstone; Dev to ship the new-account arb criteria; Pepperstone to look at linking accounts or exposing a user tag; Stephen to try S3 whitelisting.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1792355023754729?thread_ts=1792355023.754729&cid=C06AR8MT8NT https://mahifx.slack.com/archives/C033K2P0RPT/p1796330382041269 https://mahifx.slack.com/archives/C06AR8MT8NT/p1796359075184229?thread_ts=1796356196.614159&cid=C06AR8MT8NT

### perp-hedge-loop — Perp hedges routed back to Compass via HRP_PROXY; position breaks
status: open · since: 2026-12-04 · last: 2026-12-04
State: 12-04 00:54Z Stephen paused the perp hedger: many non-genuine HRP_PROXY trades, books netting but positions inflated. Daria: XAUUSD-PERP and NDXUSD-PERP (and CL1USD-PERP) route only to HRP_PROXY; OZ routes the order back to Compass, which fills itself, so net exposure stays 0 and the hedger re-sends; no hedge ever left. Diego is fixing the OZ routing. HRP_GOLDI_NYC was removed from these perps on 11-26 (Stephen does not recall agreeing; Goldi positions still open; back in if hedger needs more work). Positions flattened; Stephen re-enabled hedgers 03:15Z (HRP NOP $14m), successful trade 03:25Z. HRP_LDN still shows -4.5k, a duplicate of HRP_PROXY to be adjusted in PASSTHROUGH_HRP.
Next: Isaac to say why Goldi was removed; Diego to finish the OZ routing fix; Daria to adjust PASSTHROUGH_HRP to match HRP_PROXY; decide whether to restore Goldi.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1796345661075469 https://mahifx.slack.com/archives/C033K2P0RPT/p1796351976233599

### kraken-entity-move — Kraken credentials swap for Pepperstone crypto (entity move)
status: open · since: 2026-12-02 · last: 2026-12-03
State: Daria swapped the Kraken credentials for Pepperstone crypto 12-02 as part of Pepperstone's entity move; the orders session failed logon with Authentication failure while she worked it with Stephen. She restarted fixMDKraken and fixOrdersKraken again and reported all connected at 02:42Z 12-03.
Next: Confirm Kraken orders stay up through the next session.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1796254976411899 https://mahifx.slack.com/archives/C033K2P0RPT/p1796265744028429

### crypto-hedging — Crypto spot hedger tuning and LP de-prioritisation
status: open · since: 2026-07-13 · last: 2026-12-03
State: 12-03 Daria changed hybridHedgerSINY1 to cut the HRP position and improve the B2C2 fill ratio, and told the team Stephen is sceptical of the hedgers but not pulling back. Stephen (10-20): XAUT/PAXG hedging has no cost benefit. 11-20: B2C2 gets no XBTUSD hedges (hedgers favour LMAX/Wintermute on skew; over 80% of ~25M attempted were cancelled on price). 12-01 Daria (Stephen's request): 75% of SI hedger XBTUSD orders to B2C2 were cancelled last week, mostly the LowSlow LPR rules (91% cancel rate) since B2C2 lags Wintermute by about 100ms; paying more spread came out even, so she raised orderSpeedScaling 0.2 to 0.5 on the three LowSlow rules and will review cancel rate and time to hedge daily. 11-30 HRP_PROXY XBTUSD position limited to 100 XBT.
Tag 1003 on the crypto Arb/Hybrid NYC hedgers in FX (MK 11-16; Kate switched them and bounced; hybrid off in FX is intentional).
Next: Kate to confirm 1003 is live on both hedgers; Daria to review B2C2 cancel rate and time to hedge daily; Daria can raise B2C2 flow if asked; Stephen to decide whether to drop XAUT/PAXG from SI hedging; Diego to get HRP's answer on the PEP-LD4_Q feed now tagged HRP-2 (Mahi's HRP_LDN mapping is HRP-Agg, so London gets no HRP data since 2026-10-18), then Shyam to update the mapping.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1783981698651339 https://mahifx.slack.com/archives/C033K2P0RPT/p1796277842971199

### barclays-adapters — Barclays maker adapters offboarded; UBS via Wedbush coming
status: open · since: 2026-11-11 · last: 2026-12-03
State: 12-02 Diego found Mahi not connected to the new UBS_Wed takers. NY reuses the old Barclays session (same credentials, now streaming UBS_Wed) and is configured pending EOD restarts; LDN is a new taker with credentials emailed, but it is stunnel and Daria asked for X-Connect (Diego checking, 12-03 00:15Z). Daria switched markets to UBS_WB_LDN/NY in config 12-02 23:50Z; the change-verification routine opened a 7-day skew watch. Barclays maker adapters disabled and being offboarded (Georgios 11-11); takers renamed Mahi_NY/LD_A_UBS_Wed.
Next: Diego to get X-Connect details for LDN; Mahi to restart NY at EOD and bring up LDN; Daria to name the revert criterion for the skew watch.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1794404269481209 https://mahifx.slack.com/archives/C06AR8MT8NT/p1796251196122419

### classification-upload — Pepperstone's own counterparty classification upload (SOW #5)
status: open · since: 2026-05-19 · last: 2026-12-02
State: Live on crypto as of 2026-11-06: Pepperstone can upload up to three counterparty lists (Compass UPLOAD1-3); Reece's 116-account test list loads hourly into UPLOAD1 (NYC). 12-02 MK asked for "upload 1" in MCC to route to BSHARP, crypto env first; Kate replied there is no BSHARP channel in the crypto env yet and asked whether to set one up (no answer yet). FX/CFD have no download config yet.
Next: MK to answer Kate on creating a BSHARP channel in crypto; ask Pepperstone whether each platform gets its own list; add the FX and CFD download config on request; Liam to confirm the SOW is issued.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1779146841798919 https://mahifx.slack.com/archives/C06AR8MT8NT/p1796198069401599?thread_ts=1796198069.401599&cid=C06AR8MT8NT

### crypto-yield-psm — Crypto yields down; PSM scoping for XBTUSD/XETUSD
status: open · since: 2026-10-06 · last: 2026-12-02
State: 12-02 Reece asked why XBTUSD spreads hit 15-20; Isaac said it is the new shape working as designed (US open 14:30Z; 13:15Z data release briefly >$20) and sent the breakdown ($5 31%, $8 31%, $12.30 16%, $15.30 20% of time; day average $8.96 vs $15 before); Reece satisfied. 11-29 22:00Z the client-approved $9 XBTUSD PSM shape went to production on the NYC and LDN pricers; Nathan confirmed 11-30 min $5.00, average ~$9.05 in both regions. Beta ran from 11-23 ($5 floor, $8 base, up to $15.29); first 17h repriced fills -15 $/M vs live 244 $/M (inconclusive).
Next: Isaac to monitor production against the beta numbers and report to MK; Isaac to send MK PnL/spread numbers for PSM variants; XETUSD still to scope.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1791285982179839 https://mahifx.slack.com/archives/C06AR8MT8NT/p1796222034930509

### crypto-ldn-admin-kernel — Crypto LDN admin server fails to boot new kernel after patching
status: open · since: 2026-11-29 · last: 2026-12-02
State: 12-02 Liam announced Beeks will investigate on ln-admin-1 only, 12-03 10:00-11:30Z (CHG-2612-MG4Z, self-approved), with several reboots, alerting noise and no trading impact. ln-admin-1 was patched 11-29 22:01Z (CHG-2611-AGAH) and failed to boot the new kernel; Beeks booted the previous kernel (up 23:02Z); trading and NY unaffected. The new kernel is still the boot default, so any reboot hits the same failure; Beeks recommend avoiding restarts until their RFC rebuilds the kernel image (NOCINT-863876, Zendesk 23922). ny-admin-1 (same build) is due 6 Dec.
Next: Beeks to rebuild the kernel image; hold ln-admin-1 patching and consider holding ny-admin-1 on 6 Dec.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1795993130227019 https://mahifx.slack.com/archives/C06AR8MT8NT/p1796232313795039

### perps-pricing — Perp instruments: pricing, hedging cost, new perps
status: open · since: 2026-06-26 · last: 2026-11-30
State: 11-30 Daria asked whether hybridHedgerPerpsNYC1 is meant to be off this week (switched off Friday); no reply yet. Isaac finds perp hedging costly (+$37.3k client spread vs -$32.0k hedging) and proposes taking all perps except XAUUSD-PERP out of the hedger. Copper perps staged for the 11-17 restart (CHG-2611-CPW7); XAGUSD-PERP unlaunched. 11-20 Isaac added NDXUSD-PERP and XAUUSD-PERP from HRP_PROXY to the price and perps hedger at MK's request; 11-26 MK asked for CL1USDPERP from HRP.
Next: Pepperstone/Mahi to confirm whether hybridHedgerPerpsNYC1 should be off; Mahi to add CL1USDPERP from HRP; Isaac to raise hedger removal with Stephen/MK; Shyam to confirm copper live after the 11-17 restart; Pepperstone to launch XAGUSD-PERP.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1793788289609159 https://mahifx.slack.com/archives/C06AR8MT8NT/p1795182632653789?thread_ts=1795182632.653789&cid=C06AR8MT8NT https://mahifx.slack.com/archives/C06AR8MT8NT/p1796078134003439

### fi-skew-tuning — FI/skew/LR sizing and signals across FX, CFD and metals
status: open · since: 2026-08-18 · last: 2026-11-30
State: 11-30 Shyam: XAU PSM replay (26 Oct-25 Nov) vs prod: 0.23c tighter published, 0.44c wider charged, ~$8.6k/day uplift if all NYC gold moved onto it. 10-14 FX majors moved to IFM-based benchmark adjustments; MK approved promoting HSIHKD, JPXJPY, XAUUSD-F, NDXUSD to the price signal (monitoring). 11-16 MK reported FI GBPUSD PnL negative, the evening of 12 Nov the culprit; Rory will look.
Next: Rory/Nathan to look at the GBPUSD FI loss on the evening of 2026-11-12; Nathan to report on CFD skew.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1787060801310749 https://mahifx.slack.com/archives/C033K2P0RPT/p1796079442850909

### cfd-pricing-feeds — CFD feed gaps, reference-market changes and indicative alerts
status: open · since: 2026-09-22 · last: 2026-12-03
State: 12-03 MK flagged a G30EUR spike at the 23:00Z reopen: Kate found JUMP, the only live feed for that second, quoted ~130 points off (25587.9 then 25448.8) until Velocity opened 23:00:03; normalisation was applied and sanity check cannot catch it. Kate proposed opening G30 a few seconds later; MK agreed and wants it on all indices; Daria offered 5s across the board, or taking Jump out of the MWMS indicative-if-no-benchmark setting (no MK answer yet). USDCLP gap (2026-09-22) is QRT-side. IG fallback for the IG-feed latency exploit live 2026-10-27 (CHG-2610-4GVE); clean fallback at next cash close unchecked. Ten indices moved to Velocity primary; VELOCITY_LDN does not price JPXJPY. 11-28 after patching, three CFD LDN liquidity-pool processes would not start: AMD24USD is in the pool with no market-data driver (outcome not seen).
Next: MK to pick 5s delay vs MWMS change for index opens; Kate/Daria to implement; Mahi to give AMD24USD a driver or remove it from the pool and confirm the three units are up; Reece to check whether VELOCITY_LDN should stream JPXJPY; Isaac/Shyam to do the OOH timetable update (due 1 Nov); Isaac to confirm IG fallback at next cash close; Pepperstone to chase OneZero on USDCLP.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1790096194336949 https://mahifx.slack.com/archives/C06AR8MT8NT/p1796325388121949?thread_ts=1796316791.872949&cid=C06AR8MT8NT

### compass-26-4-upgrade — FX and CFD environments upgraded to Compass 26.4
status: open · since: 2026-11-13 · last: 2026-12-04
State: Crypto upgraded to 26.4 (Kraken alert fix) region by region 12-03 23:15Z to 12-04 00:34Z (CHG-2612-QX1F): LDN then NY completed, Stephen approved. Liam raised CHG-2612-FRQ2 moving Compass to Java 25 at the 12-06 weekend reboots. FX and CFD upgraded 11-14 (CHG-2611-542H), 8 checks pending. 11-21 kill-switch regression fixes: FX (CHG-2611-P53V) and CFD (CHG-2611-CRJQ, 6 of 8 checks pending). LDN on Java 25 (CHG-2611-ZVKQ, 3 of 6 checks pending); 11-27 FX and CFD to be updated again that weekend (CHG-2611-J63F, FIX price backlog conflation).
Next: Arun to verify 542H (was due 2026-11-17); Liam to verify CRJQ, ZVKQ and the Java4Shell stopgap restarts (CHG-2611-8S2H, GD62; 4 of 6 checks pending); Arun/Liam to verify QX1F and FRQ2.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1794567662931909 https://mahifx.slack.com/archives/C06AR8MT8NT/p1796330495169629?thread_ts=1796330495.169629&cid=C06AR8MT8NT

### data-access — Pepperstone DB, S3/Athena access and IP whitelists
status: open · since: 2026-06-29 · last: 2026-11-27
State: Still open: Sebastian Andrews' DB access (2026-09-15) fails on TCP 3306 from Cloudflare WARP despite whitelisted IPs; last chased 09-28. Also open: James White's trade_id outliers, Reece's S3 backfill. 11-25 Tom Smith asked to whitelist an FX range (already accepted on 3306) then a single static IP; Isaac set it up on crypto, FX and CFD DB instances, pending Beeks whitelist. 11-27 Tom asked for an endpoint to upload manual adjustments for failover-trade breaks (unanswered).
Next: Mahi to answer Tom on a manual-adjustment upload route; Beeks to whitelist Tom's static IP; Mahi to answer Sebastian, James and Reece.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1782731133990719 https://mahifx.slack.com/archives/C06AR8MT8NT/p1795774453927919

### cfd-session-spreads — CFD custom sessions, BMSL timezone overrides and thin layers
status: open · since: 2026-11-09 · last: 2026-11-23
State: MK (2026-11-09) saw ASXAUD spreads wider than 2 at the 22:50Z open: the custom session started late; Isaac moved its start to 09:30 Sydney after the 22:00Z restart. MK also reports a missing deeper G30EUR layer, broken Compass audit history and G30EUR 0.01 orders cancelling (min 0.1). 11-20 Kate reverted the ASX timezone table at MK's request. 11-23 MK asked to remove the leftover 22:30-23:00 Sydney entry from Custom 2 so ROLL and SNGMON apply; no reply yet.
Next: Mahi to remove the Custom 2 22:30-23:00 Sydney entry for MK; Isaac/MK to confirm the ASXAUD open under the reverted table; Rory to look at the G30EUR layer and audit history; MK to decide on G30 min quantity.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1794221476797189 https://mahifx.slack.com/archives/C06AR8MT8NT/p1795432877937119

### gateway-cpi-reject — NY gateway kill switch trips on data events (CPI, FOMC)
status: open · since: 2026-10-14 · last: 2026-11-20
State: Tripped again 2026-11-20 (LDN clientDistributionGateway1; books off again): Kate: slow consumer on the A then B NYC failover sessions. Liam: a kill-switch regression in 26.4 raises the trip rate; fix on FX (CHG-2611-P53V) and CFD (CHG-2611-CRJQ) 11-21, crypto next; a network-path problem causing extra disconnects is under review with OZ.
Next: Liam to verify the fix after the weekend and schedule crypto; Mahi (Rory/Nathan) owes Diego the CPI kill-switch explanation; Mahi to decide failover-exempt levels.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1791997243862479 https://mahifx.slack.com/archives/C06AR8MT8NT/p1795185336168619 https://mahifx.slack.com/archives/C033K2P0RPT/p1795187036575319

### cfd-depth-cap — CATTLEUSD 96k trade break: spread layers and distributed quantity cap
status: open · since: 2026-10-29 · last: 2026-11-20
State: A 96k CATTLEUSD trade broke (published 40k, channel cap 70k); Nathan raised depth to 100k. 11-03 a 97k trade failed over; MK asked Cameron Hughes to double cattle quantities. 11-09 Cocoa single layer bumped to 30. 11-20: HK50 cancels: buys of 212.4 HSIHKD exceeded the 200 published; William added a 300 tier (31 HKD base spread).
Next: Cameron Hughes to double the cattle quantities as MK asked; Gabriel to confirm his question is answered; check other thin commodity books for single-layer depth.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1793234694691149 https://mahifx.slack.com/archives/C06AR8MT8NT/p1795207562317369?thread_ts=1795207562.317369&cid=C06AR8MT8NT

### fx-si-sims — FX B-book SI/inventory sims for Pepperstone
status: open · since: 2026-08-27 · last: 2026-11-19
State: Nathan's SI/inventory sims reached Stephen 2026-09-22; he is convinced pure B-booking is wrong, but every simulated method exceeds the USD 200M prime-broker credit limit. 11-16 MK asked for the FX SI test results; Nathan's report (28 FX pairs, Sep 2025 to mid-Nov 2026) was due to MK 11-20; 11-19 he posted it amended with Daria's edits.
Next: Nathan to send MK the SI report by 2026-11-20; Nathan to rework artefacts toward risk within the USD 200M limit; Stephen to send exact credit numbers.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1787786333971199 https://mahifx.slack.com/archives/C033K2P0RPT/p1795082677496309

### toxic-pool-failover — Toxic client internalised after failover to LD, request for hard 26D whitelist
status: open · since: 2026-10-26 · last: 2026-11-17
State: 2026-10-26: a 26D Toxic Pool client traded EURCAD and, after a brief failover to LD, was internalised. Stephen asked for a 100% 26D-Toxic whitelist; no answer seen. 2026-11-16 Stephen asked to export the 26D Toxic Pool counterparties: not possible in Compass, so Shyam pulled a CSV; no bulk edit either, so Stephen prunes accounts by hand.
Next: Mahi (Shyam) to answer Stephen on a no-exceptions 26D-Toxic whitelist and why the failover internalised.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1792988548313129?thread_ts=1792988548.313129&cid=C06AR8MT8NT https://mahifx.slack.com/archives/C06AR8MT8NT/p1794874640691249?thread_ts=1794870549.915759&cid=C06AR8MT8NT

### crypto-hedger-tag — Counterparty tag 1003 on crypto hedgers in the FX environment
status: closed · since: 2026-11-16 · last: 2026-11-17 · closed: 2026-12-04
State: merged into crypto-hedging.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1794846344426819

### crypto-si-hedger-stop — Crypto SI hedger terminated on first order breach over the weekend
status: open · since: 2026-11-14 · last: 2026-11-16
State: RCA: Pepperstone's oneZero LD4 hub went silent ~6 min from 03:17Z Sat 11-14 after two ETH sells to HRP_PROXY with no ack; with order breach limit 0 the NY hedger terminated 03:18:36 and the SI book sat unhedged ~24h until Shyam restarted it Sun 03:21Z.
Restart slots agreed 11-15 (NYC 17:00-17:05, LDN 17:05-17:10 NY time; Stephen wants a bigger gap); HRP_PROXY crypto NOP limit cut to 16.9m/15.4m 11-14.
Next: Engineering to decide breach behaviour (degrade vs terminate, configurable); infra with oneZero on the hub outage and a backup endpoint; review the 30s heartbeat; Daria to leave a bigger gap between regional restarts.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1794798340059999 https://mahifx.slack.com/archives/C033K2P0RPT/p1794798470888159?thread_ts=1794798340.059999&cid=C033K2P0RPT

### crypto-restart-window — Agreed restart slots for crypto; HRP NOP limit cut
status: closed · since: 2026-11-14 · last: 2026-11-16 · closed: 2026-12-04
State: merged into crypto-si-hedger-stop.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1794776442047159

### nfp-value-add — NFP value-add draft for Pepperstone, figures corrected
status: open · since: 2026-11-06 · last: 2026-11-11
State: Isaac 11-11: XAUUSD 12:00-17:00Z B Book FI $229.2k on ~$9.1B (25.1 $/M), LR $21.0k (2.3 $/M); Will's 11-06 figures overstated ~3x; FX skew slightly negative, left out.
Next: Will/Daria to review the corrected figures (was due 2026-11-09) and send to Tom and Tammas; skew-health check on the negative FX skew.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1793976769629449 https://mahifx.slack.com/archives/C033K2P0RPT/p1794397891032079

### arb-list-gap — 78 of 116 latency arbers missing from the B-book dynamic arb list
status: open · since: 2026-11-05 · last: 2026-11-06
State: Reece listed 116 latency arbers (YTD) but only 38 are in the NY B Book arbitrageurs list, leaving 78 uncaught. Daria promised a reply by 11-09; none seen.
Next: Mahi (Daria/London team) to explain why 78 are not picked up and reply to Reece by Monday at the latest.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1793857304268939 https://mahifx.slack.com/archives/C06AR8MT8NT/p1793942588498509?thread_ts=1793857304.268939&cid=C06AR8MT8NT

### polaris-migration — Spot crypto moving from Modulus to Polaris (SOW)
status: open · since: 2026-08-21 · last: 2026-11-05
State: Modulus dropped 2026-08-21; Liam wants an SOW (none seen). Crypto env upgrade: London done 2026-11-05, NY started, completion unseen; Stephen calls the missing spot backup a blocker. NY backup trader ready;
Next: Shyam to confirm NY upgrade completion; Isaac to answer on internalising at the continuity price; Daria to switch on the backup trader if Pepperstone confirm; Liam to scope the SOW.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1787289556446609 https://mahifx.slack.com/archives/C033K2P0RPT/p1793856168156919

### cfd-equities — Pepperstone CFD equities to be priced by Mahi
status: open · since: 2026-11-03 · last: 2026-11-04
State: After the 2026-11-03 quarterly call MK asked which equities Mahi covers; Isaac: anything Pepperstone supplies market data for. MK sent ~45 US names;
Next: MK to confirm coverage/symbol map, supply market data and the quantity/spread/LP parameters; Nathan/Isaac to set up the instruments in the CFD environment.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1793699237499969 https://mahifx.slack.com/archives/C06AR8MT8NT/p1793825895651279

### cfd-licence-fee — CFD licence fee step-up at month 4 and quarterly review prep
status: watching · since: 2026-10-19 · last: 2026-11-03
State: Watching: no mention since 2026-11-03. The Global Quarterly Steering ran 2026-11-03. The CFD licence enters month 4, when the fee uplift moves from USD 30k to USD 45k a month; Andrew wanted Pepperstone reminded (Bonnie); not visible whether it was.
Next: Check the meeting notes for whether the fee step-up and open QBR checks (hero-moment links, cross-region failover) were covered; if not, raise the step-up before the next invoice.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1792425618470259 https://mahifx.slack.com/archives/C033K2P0RPT/p1793697818244769

### fx-a-book-hedging — FX A-book metals hedging, LP limits and prime-broker positions
status: watching · since: 2026-09-14 · last: 2026-10-29
State: Watching: no activity since 2026-10-29. Since 2026-09-18 metals hedge via Finalto and Invast with per-LP backstops. 10-26: ISPRIME XAUUSD position despite LPR rules; Kate loosened metals LPR conditions, Daria added immediate LPR rules. 10-29: MK asked for further changes to keep XAU risk near 0.
Next: Daria/Kate to answer MK on holding XAU near zero and review the loosened LPR conditions.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1789365103971619 https://mahifx.slack.com/archives/C06AR8MT8NT/p1793272154618899

### dev-day-rate — Pepperstone procurement challenges the USD 1,500 SOW day rate
status: watching · since: 2026-10-22 · last: 2026-10-22
State: Procurement (Lisa) objected to the SOW day rate rising from USD 1,000 to 1,500; SOW #4 agreed at 1,250. Bonnie's draft reply not seen sent.
Next: Bonnie to send/revise the reply to Lisa; Liam to review the draft.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1792657103153339 https://mahifx.slack.com/archives/C033K2P0RPT/p1792688981792389

### cfd-hedging — CFD inventory hedger rejections, LP liquidity and risk controls
status: watching · since: 2026-07-27 · last: 2026-10-13
State: No activity since 2026-10-13. CFD inventory hedger hits LP limits: NG1 clips reject on 26Degrees; NG1 hedging stopped 08-06 when the trigger rose USD 2M to 3M.
Next: Reece to ask Invast/OZ whether NG1 depth is capped and whether the book can show remaining depth; Mahi to decide NG1 trigger appetite (USD 3M vs 2M) and the hedge venue review.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1785164826669399 https://mahifx.slack.com/archives/C06AR8MT8NT/p1791898246094219

### cfd-limit-breach — CFD limit orders to IG via OZ filled through their limits
status: closed · since: 2026-11-18 · last: 2026-11-20 · closed: 2026-11-20
State: no activity since 2026-11-20; assumed resolved.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1795150336898869?thread_ts=1795038777.609329&cid=C06AR8MT8NT

### java4shell-stopgap — Java4Shell JVM-flag stopgap restarts on NY and admin servers
status: closed · since: 2026-11-18 · last: 2026-11-18 · closed: 2026-11-30
State: merged into compass-26-4-upgrade.
Refs: https://mahifx.slack.com/archives/C033K2P0RPT/p1795005886462009

### compass-tob-qty — Quantity display in the new Compass top-of-book view
status: closed · since: 2026-11-17 · last: 2026-11-17 · closed: 2026-11-30
State: answered by William (hover shows quantity); assumed resolved.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1794922777524659 https://mahifx.slack.com/archives/C06AR8MT8NT/p1794932549738729?thread_ts=1794922777.524659&cid=C06AR8MT8NT

### gbpjpy-position-break — GBPJPY A-book position mismatch from a 28 Oct cross-book trade
status: closed · since: 2026-11-13 · last: 2026-11-13 · closed: 2026-11-30
State: no activity since 2026-11-13; assumed resolved.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1794531022323509 https://mahifx.slack.com/archives/C06AR8MT8NT/p1794535924722929?thread_ts=1794531022.323509&cid=C06AR8MT8NT

### ton-pricing-gap — No TONUSD quotes since 2026-11-10 (LMAX feed stopped)
status: closed · since: 2026-11-12 · last: 2026-11-12 · closed: 2026-12-03
State: No TONUSD quotes since LMAX stopped it 2026-11-10 (the only feeder); indicative; no activity since 2026-11-12; assumed resolved.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1794517157344189

### xau-cpi-price-gap — XAUUSD pricing gap and delayed fills at the 2026-11-10 CPI release
status: closed · since: 2026-11-11 · last: 2026-11-12 · closed: 2026-12-03
State: XAUUSD went indicative 13:30:01-13:30:06Z on 2026-11-10 when all three benchmark LPs stopped quoting; 5-6s fill delay was OZ hub queueing. No activity since 2026-11-12; assumed resolved.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1794416974543159

### a-book-client-risk — Client losing A-book money, accounts trading both books
status: closed · since: 2026-11-06 · last: 2026-11-06 · closed: 2026-12-03
State: Stephen brokered the client meanwhile; Daria to review the counterparty mid; no activity since 2026-11-06; assumed resolved.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1793929253708569

### normalisation-mid — Model mid diverging from the normalisation market
status: closed · since: 2026-11-05 · last: 2026-11-06 · closed: 2026-12-03
State: Tom saw no issue with the model mid vs the normalisation market (basis over the look-back); no further activity since 2026-11-06; assumed resolved.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1793922940079729

### echo-cfd-ld-parties — LD parties not visible in the CFD Echo
status: closed · since: 2026-11-03 · last: 2026-11-03 · closed: 2026-11-30
State: no activity since 2026-11-03; assumed resolved.
Refs: https://mahifx.slack.com/archives/C06AR8MT8NT/p1793723922411939 https://mahifx.slack.com/archives/C06AR8MT8NT/p1793724158099669?thread_ts=1793723922.411939&cid=C06AR8MT8NT

## Arc
- 2023-07-31 — Pepperstone board approves including CFDs
- 2023-12-21 — 3-year MSA signed (MFXEcho + Compass + Pulse, FX and metals)
- 2024-04 — Compass live in production for FX MM
- 2025-07-16 — 3rd Addendum: term to 2028-07-16, no termination for convenience
- 2026-Q1 — CFD licence signed; crypto SI profitable every week of 2026
- 2026-07-22 — CFD desk live (NY and LDN)
- 2026-08 — Tom Williams promoted to COO; Stephen Hendrie becomes main counterpart
- 2026-08-21 — Rob Bowen leaves Pepperstone; Pepperstone drops Modulus for spot crypto
