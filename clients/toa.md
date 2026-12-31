---
slug: toa
aliases: []
refs:
  vibepulse: ../VibePulse/.claude/clients/toa.yaml
  billing: null
  hosts: ../MahiProduct/data/client-hosts.json          # entry: toa
  wiki: null
channels:
  internal-toa-ops: C035H1VNCAD
  toa-nado-shared: C09RGU1T1GE
contacts: []
last_catchup: 2026-12-31T08:11:36Z
status: active
---

## Now
Toa is a sister company (same CTO, James Furness; also posts as James@toalabs.xyz). Nado is wound down; the live workload is Argamon FX/metals market making on LDN, CHI and APN1, with ops watching PagerDuty in `internal-toa-ops`. `toa-nado-shared` has been silent since the wind-down.
Main threads: the CBOE hedger on CHI keeps tripping its PnL firewall (six trips on 10-30, more on 11-04, 11-05, 11-12, 11-23 and 11-25; daily limit -3M, likely to rise), the CBOE state-mismatch code fix is due, and LDN insti pricing goes indicative around rolls since the EBS feed was killed.
Several Argamon-raised issues arrive as forwards from `mahi-argamon-operations`, which is not in this dossier's channels.

## Streams

### infra-releases — releases, new gateways and box changes on Argamon/Toa
status: open · since: 2026-08-17 · last: 2026-12-30
State: A further change, CHG-2612-9R7F (B2Prime orders split by client; LDN FIX sessions reconnect), is scheduled for Wed 12-30 22:00-22:05Z via NZ on-call (James is the requester; one approval so far). James self-approved CHG-2612-Z4GW on 12-04 (window 12-04 23:50Z to 12-06 03:30Z): Java 25 under every process, live at Saturday's reboots. On 12-06 Lee flagged paidGivenProfileProcess down on the Toa APN1 Argamon box and James fixed it the same day. On 11-29 Shyam made the same switch for GTSX_RCTV_NYC (GTSX_RCTV_HRP_1 to GTSX_RCTV_NWPB_1, CHG-2611-9CS8) since GTS no longer comes over HRP; GTS data arrives over NWPB once GTS enable it. On 11-26 Shyam switched the Toa CHI pricing subscription proxied in from Args NY4 from XTXM_RCTV_HRP_2 to XTXM_RCTV_NWPB_1 (the HRP_2 stream is no longer received; CHG-2611-52WA), picked up on weekend reboots. James self-approved change CHG-2611-Z81H on 11-20 for Sat 11-21 08:00-09:00Z: Compass 26.4 with in-band Aeron metadata on every market (extends the APN KRAKEN-only test from 09-26). On 11-12 traderBinance on Argamon APN1 came down on a BINANCE_FUTURES_UM cancel timeout (order breaches limit 0); Arun was starting it back up. On 11-04 marketDataNado1 on Toa APN1 OOMed again (Inald); James (Toa Labs) disabled PagerDuty for Toa APN1 and Isaac Dann agreed it is fine to stop the box, so the leftover Nado process is being retired. Kraken Futures market data on Argamon APN1 has been down since about 02:20 UTC on 10-30 (Kraken-side incident, PagerDuty open, no resolution seen). Licence renewed 2026-08-17. 26.4 deployed to Argamon LDN/CHI on 09-26, then APN with `connectivity.aeron.metadata.inband` enabled for KRAKEN as a low-risk test. FX contracts were rolled by restart on 09-11. Lee set up new gateways on CHI (09-22), removed the natwest channel from LDN clientDist (restart planned EOD 09-24), and began setting up a new LP in TKY on 10-14. The secondary APN1 box was decommissioned but its multi-region infra was not unwound, so config updates queue up (09-07). hazelcastNode OOMs recurred (08-18, 09-07) and marketDataNado1 OOMed on 10-28 (Shyam restarted it, PagerDuty incident; a Nado process still running despite the wind-down) and CENTROID_NY4_A-MD sessions dropped for about 2 minutes on 09-16, flowing through to Argamon's TOA_CRYPTO-ORDER.
Next: confirm CHG-2612-9R7F went through and the LDN FIX sessions reconnected; confirm the Java 25 reboot went clean everywhere; confirm the weekend reboot picks up the XTXM_RCTV_NWPB_1 change; GTS to enable NWPB feed; confirm the 11-21 in-band Aeron change went through; stop the Toa APN1 box (approved 11-04); Lee to finish the TKY LP; unwind the multi-region infra left from the sec-1 decommission.
Refs: https://mahifx.slack.com/archives/C035H1VNCAD/p1787001242923619 https://mahifx.slack.com/archives/C035H1VNCAD/p1793148848983029 https://mahifx.slack.com/archives/C035H1VNCAD/p1794474981996009 https://mahifx.slack.com/archives/C035H1VNCAD/p1798599348378449

### reactive-wb-feed-drop — Reactive WB feed sessions dropped 12-24 (Args LDN/CHI)
status: open · since: 2026-12-24 · last: 2026-12-24
State: On 12-24 Reactive WB feed connections dropped at ~06:02 UTC; reconnects timed out, then were refused from ~06:06 until restored ~06:20 UTC. Args LDN and CHI were hit, Reactive NY sessions were fine. Daria saw no trading impact on Toa. Cause unknown; Reactive and Beeks are being asked (in the originating channel).
Next: Reactive/Beeks to say whether they changed or worked on anything at ~06:00 UTC.
Refs: https://mahifx.slack.com/archives/C035H1VNCAD/p1798094006173249 https://mahifx.slack.com/archives/C035H1VNCAD/p1798094424528029

### pnl-var-alerting — PnL-drop, VaR, not-ticking and pricer alert noise
status: open · since: 2026-06-25 · last: 2026-12-20
State: HRP_CLIENTS_NET PnL-drop alerts recur on LDN. James raised `monitoring.pnlDrop` limits on 2026-08-11 because Toa is running more risk. Leonardo flagged a -16,953 in 8 minutes drop on 09-11 with no follow-up. The 08-27 high-VaR alert was CHI and had cleared. On 08-31 Justin asked for auto-resolve on cleared-risk alerts, and James pointed at MXC-66. No tuning change after the 08-11 limit rise. On 2026-11-02 Daria said not-ticking alerts fire regularly around roll for ISAM_NW_LDN (down about 16:20-18:00 NY) and KGI_RCTV_NYC (about 16:50-18:15 NY) and asked whether to extend the alert threshold or disable monitoring for them; one thumbs-up, no decision seen. On 12-20 Daria said PagerDuty alerts fire each market open for the pricers in Args LDN and CHI; the only config change she can see since the last pricer restarts is an LR change by Elan, and she asked whether to expect them weekly or treat them as false alarms (not urgent, no reply yet).
Next: answer Daria on the weekly open-time pricer alerts; Toa/Mahi to answer Daria on extending or disabling the ISAM/KGI not-ticking alerts; MXC-66 for auto-resolve.
Refs: https://mahifx.slack.com/archives/C035H1VNCAD/p1782371422081669 https://mahifx.slack.com/archives/C035H1VNCAD/p1788162803181199 https://mahifx.slack.com/archives/C035H1VNCAD/p1793662534164719 https://mahifx.slack.com/archives/C035H1VNCAD/p1797809134555449

### expiring-open-positions — PagerDuty alert: open positions on derivatives expiring early next week
status: open · since: 2026-12-10 · last: 2026-12-10
State: On 12-10 at 02:04Z Daria relayed a PagerDuty alert that positions are still open on derivatives expiring early next week; the instruments and book are not named in-channel and no replies yet.
Next: identify the expiring contracts and close or roll the open positions before expiry.
Refs: https://mahifx.slack.com/archives/C035H1VNCAD/p1796868263920799

### janest-minqty-reject — Jane St orders rejected on min-quantity mismatch (LDN)
status: open · since: 2026-12-07 · last: 2026-12-08
State: On 12-07 about 100 orders to Jane St from Toa Argamon LDN were rejected (PagerDuty incident) because the SOR passed on the client order's minimum quantity of 100 while the JANE_HR_LDN venue minimum is 1000; Daria found no config that takes the larger minimum to satisfy both (example order 500k USD). On 12-08 Lee pushed a fix to 26.4, pending release.
Next: release the 26.4 fix to Toa Argamon LDN and confirm no further Jane St min-qty rejects.
Refs: https://mahifx.slack.com/archives/C035H1VNCAD/p1796681489306609 https://mahifx.slack.com/archives/C035H1VNCAD/p1796703727130699

### cme-hedger-chi — hedgerHrpCME1 and COMEX/CME gateway outages on CHI
status: open · since: 2026-07-21 · last: 2026-12-08
State: hedgerHrpCME1 keeps going down on CHI. On 09-07 a `hedging.rules.profiles.profileDefinitions` edit caused "No rule for converting: XAU to: ZAR", and Leonardo reverted it via the LDN audit log (audit does not replicate between regions). On 08-30 propTrader1HrpChi1 was down after the weekend restart because a profile mapping pointed at expired MGCQ6; Nathan repointed it to MGCZ6. On 09-27 the hedger tripped on order breaches and ordersCME1/ordersCOMEX1 were stuck in starting; Lee left the hedger off, turned it back on, and said he would fix ordersCOMEXMarex1 later. On 11-25 Shyam flagged (PagerDuty) that gold hedging on Toa Args CHI is still on the Dec contracts although the market has rolled to Feb; James announced the roll at 11:22 UTC: Dec close-only since 11:11 GMT, new gold hedging goes into Feb (GCG7/MGCG7) and silver into Mar; whether the hedger profile mapping was repointed is not confirmed. On 12-08 at 22:04Z Lee restarted the CME gateways in Chicago to pick up new session credentials; no outcome posted.
Next: confirm the CME gateways came back after the 12-08 credentials restart; confirm gold hedging profile mapping points at the Feb contracts (as Nathan did for MGCQ6 to MGCZ6 on 08-30); Lee to fix ordersCOMEXMarex1.
Refs: https://mahifx.slack.com/archives/C035H1VNCAD/p1784613134154519 https://mahifx.slack.com/archives/C035H1VNCAD/p1788800584804799 https://mahifx.slack.com/archives/C035H1VNCAD/p1795605763725059 https://mahifx.slack.com/archives/C035H1VNCAD/p1796767467165809

### ldn-beeks-xconnect — Argamon LDN trading-1 cannot reach Beeks cross-connect gateway
status: open · since: 2026-12-06 · last: 2026-12-06
State: On 12-06 Shyam saw 13 client FIX sessions on toa-argamon-ln-trading-1 down since the weekend (Centroid and Lucera groups) and traced it to the host being unable to reach the Beeks cross-connect gateway on VLAN 2203; Rostro trading-1 shows the same, and it resembles a fault Amana hit on 12-05 that was fixed by pinning the gateway address on the host. Beeks ticket NOCINT-864802 raised. James then said the Centroid sessions were removed from config so their being down is expected, and the Lucera sessions had reconnected by 22:47Z. Whether the gateway itself is still unreachable is not confirmed.
Next: Beeks to resolve NOCINT-864802 (or pin the gateway address as on Amana); confirm the gateway fault is cleared.
Refs: https://mahifx.slack.com/archives/C035H1VNCAD/p1796597024940109 https://mahifx.slack.com/archives/C035H1VNCAD/p1796597261442849

### cboe-hedger-chi — hedgerCBOE1 on CHI: firewall/PnL trips and state mismatches
status: open · since: 2026-08-03 · last: 2026-12-04
State: On 12-04 at 20:21Z Arun raised realisedPnlLimitPerHour from -2.5M to -3.0M and restarted it after repeated firewall trips on restart that evening; net PnL was flat. hedgerCBOE1 (moved to Chicago 2026-07-22/23 after the London book was left off) trips repeatedly: firewall on 08-03, 08-05, 08-06 (Lee raised limits per a Zendesk ticket), PnL breach 09-17, firewall 09-28, down at the US CPI release 10-14, restarted again 10-22 by James ("looks fine"), and on 10-30 tripped `UnrealisedPnlFirewall` (`pnlProfitLimitPerDay`, 2M) six times in about three hours from 13:04 UTC, re-tripping after each restart until Lee bumped the unrealised limits and restarted it. On 11-04 it tripped again: realised P&L firewall at about 05:58 UTC (Daria restarted it, suggested reviewing the sweep config), then the unrealised 1-hour firewall as XAUUSD gained about $60 in an hour; Daria raised PnL Limit Per Hour from 1.6m to 2m, then to 2.2m after another trip at 06:57, and Inald restarted it after another hedgerCBOE down alert at 07:50. At 00:30 UTC on 11-05 it crashed again, this time on the daily realised-PnL firewall (the hourly limit had been raised, not the daily); Shyam restarted it and, with James's go-ahead ("we want a bigger limit"), raised realisedPnlLimitPerDay from -2M to -3M. At 14:58 UTC on 11-12 it came down again on a 24-hour PnL breach (4,002,402, past the -3M daily limit); Arun is checking, and James said net PnL looks fine (bigger offsetting positions) and limits will be raised further if it stays a pain. On 11-23 at about 13:56 UTC it came down once more on the daily realised firewall (-3,004,723 in 24h, just past the -3M limit); Maten restarted it after checking the trading overview P&L looked OK. At about 01:12 UTC on 11-25 it came down again, this time on the unrealised firewall (24h breach 4,323,392 on HRP_HEDGING_MODEL_CBOE_CHI, past pnlProfitLimitPerDay); Shyam restarted it and it is on. At about 18:01 UTC on 11-25 Isaac Dann brought it back up after it hit the hourly PnL firewall and raised that limit from -2m to -2.5m. On 12-03 Cameron restarted it twice after the realised firewall (-3.0M in 24h on HRP_HEDGING_MODEL_CBOE_CHI) tripped at 10:54Z and again at 13:12Z (-3.06M), with HRP_CLIENTS_NET flat so the loss sat in the hedging book; he expects further trips until the morning's loss leaves the 24h window (~10:50Z on 12-04). Cameron also restarted it on 09-17 and 10-14 after checking net PnL. James's guidance (09-17): hedger PnL firewalls see only the hedger side, so restart is fine if net PnL is healthy. Separately, ordersCboe1 state-mismatch alerts (price 1.32503 vs 1.325, and a 100 EURUSD mismatch) are on the Argamon-to-CBOE side. On 2026-09-30 Lee said a code fix is ready and "should be sorted this week"; no confirmation of release seen.
Next: daily limits (realised -3M, unrealised profit limit) keep being hit, so James/Shyam to raise them as James said (hourly limit now -2.5m); Lee/James to ship the state-mismatch fix and confirm; ops ignore mismatches meanwhile; Arun to restart/check after the 11-12 breach and James to raise the limit further if needed; limit tuning or root cause of the repeated PnL trips (sweep config review suggested 11-04) is open.
Refs: https://mahifx.slack.com/archives/C035H1VNCAD/p1785757251842839 https://mahifx.slack.com/archives/C035H1VNCAD/p1792683541640309 https://mahifx.slack.com/archives/C035H1VNCAD/p1793376250627589 https://mahifx.slack.com/archives/C035H1VNCAD/p1796415744958849

### insti-indicative-pricing — LDN insti pricing indicative after EBS decommission and around rolls
status: watching · since: 2026-08-17 · last: 2026-11-01
State: EBS decommission removed `EBS_IMP_CHI`, which LDN insti pricing relied on, so insti FX went indicative; the EBS feed is now killed. During rolls CBOE_HR_LDN is the main reference and CBOE liquidity can be too thin for a stable price (Elan was to ask CBOE). Ops muted alerts via `monitoring.pricing.suppressAlertsDuring` and Lee removed SINGAPORE_MONDAY. James: CLIENT_PRICE_INSTI_LDN may be indicative because it is the only model without index reference-price fallback ("rather no price than a degraded price"). 2026-10-15 Nathan Burch asked whether 6A/6B/6E/6J/6M/6N/6S/6Z, GC, MGC, SI and SIL Dec-26 futures should be priced: LDN pricerInsti reference markets changed, and no base spreads exist on CHI or LDN insti. Lee replied that they are not published to clients but are available via CME/COMEX. On 2026-11-01 Daria restarted the Argamon LDN prices and pricerInsti1 raised `marketData.pricing.modelError` (unable to create 12 of 35 pricing models, all no-reference-price markets, same as the 10-15 case); she asked whether those instruments should be removed.
Next: Downgraded to watching: no activity for 31 days. Toa/Argamon to answer whether those futures (and the 12 failing models) should be priced or removed; Elan to follow up with CBOE on liquidity.
Refs: https://mahifx.slack.com/archives/C035H1VNCAD/p1787002323906439 https://mahifx.slack.com/archives/C035H1VNCAD/p1787003951012219 https://mahifx.slack.com/archives/C035H1VNCAD/p1792028629227619 https://mahifx.slack.com/archives/C035H1VNCAD/p1793571986506049

### dropcopy-no-fwd-route — hrpFxDropCopy1 rejects on Toa-Argamon LDN
status: closed · since: 2026-11-26 · last: 2026-11-26 · closed: 2026-12-30
State: No activity since 2026-11-26; assumed resolved (James forwarded it elsewhere). On 11-26 Maten flagged four XAG/USD forward trades (value date 2026-11-30, 1000 and 50 lots, 14:13-14:15 UTC) rejected on hrpFxDropCopy1 for Toa-Argamon LDN with "No forward route". James forwarded the details to another channel; root cause and fix not visible here.
Refs: https://mahifx.slack.com/archives/C035H1VNCAD/p1795702942965179 https://mahifx.slack.com/archives/C035H1VNCAD/p1795703704149239

### arg-chi-disk — Argamon CHI /app/fx/apps/mahifx at 90%
status: closed · since: 2026-10-05 · last: 2026-10-11 · closed: 2026-12-21
State: No activity since 2026-10-11; assumed resolved after the volume extension. Disk alert on 2026-10-05. Most space is model weights under `common/var`, plus EBS data that James said can be deleted. On 10-11 Nathan extended the volume by 50GB (422GB of 470GB, about 90%, down to about 80%) rather than the 200GB first proposed. 
Refs: https://mahifx.slack.com/archives/C035H1VNCAD/p1791220309661789 https://mahifx.slack.com/archives/C035H1VNCAD/p1791711442423979

## Arc
- 2025-09 — CVEX wound down (rebranded Pascal/Jetstream).
- 2025-11-21 — Nado live; markets expanded rapidly through April 2026 (replace workflow 2026-02-23, FX perps 2026-03-26, ETF pricing 2026-03-31).
- 2026-06-15 — Nado wind-down announced; NLP set to Close Only.
- 2026-06-17 — Nado flat, traders/order processes stopped; USDC position closed after an exploit of the passive close-out.
- 2026-06-26 — Argamon Tokyo relaunched on minor coins.
- 2026-07-04 — toa-apnortheast1-prod-sec-1 stopped (no longer needed for Nado).
- 2026-07-16 — Vertex formally closed; crypto-1 AWS box shut down.
- 2026-07-22 — hedgerCBOE1 moved from LDN to Chicago.
- 2026-08-17 — EBS decommission on Argamon CHI removes `EBS_IMP_CHI`; LDN insti pricing indicative.
- 2026-09-26 — 26.4 deployed to Argamon LDN/CHI/APN.
