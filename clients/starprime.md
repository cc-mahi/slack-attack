---
slug: starprime
aliases: []
refs:
  vibepulse: ../VibePulse/.claude/clients/starprime.yaml
  billing: ../MahiProduct/data/billing/clients.json     # entry: starprime
  hosts: ../MahiProduct/data/client-hosts.json          # entry: starprime
  wiki: ../MahiProduct/wiki/clients/starprime.md
channels:
  internal-starprime: C095MJHC68J
  mahi-starprime: C096422RPKK
contacts:
  - {name: "Samin Arefzaher", role: "Head of Trading; primary day-to-day contact (hedger/NOP/pricing requests)"}
  - {name: "Shahid Afrid", role: "client tech/ops; FIX connectivity, PXM and LP integrations", confidence: low}
  - {name: "Jay M", role: "CEO / co-founder (Jay Mawji)", confidence: low}
  - {name: "Alison Koay", role: "StarPrime; Echo/Compass access (2026-06), Slack invite 2026-10-06", confidence: low}
  - {name: "Umar Bin Aziz", role: "client ops; execution/pricing incident reporting, needs execution-rule-editor write access", confidence: low}
  - {name: "Clarice Frost", role: "overnight ops (startrader.com)", confidence: low}
  - {name: "Allan Maira", role: "overnight ops (startrader.com)", confidence: low}
last_catchup: 2026-12-30T08:14:30Z
status: active
---

## Now
Relationship still fragile after four September incidents (Andrew Morgan promised an improvement review); pricing latency healthy since adaptive was cut 22 Sep, but pricer split, Aeron/CEP fixes and BMSL changes are outstanding. RBF (FINPRIME) white-label is switched off by StarPrime (parent-group politics, no restart date) while Mahi's Stream2 logon attempts still raise false alerts.
4 Dec NFP cost XAUUSD skew -$75/M on the print (network-wide, skew effectively uncapped); 24 Dec skew temporarily cut to 0.1x benchmark spread with ceilings slashed over Christmas, revert due in new year. Day-to-day: Samin's NOP/market edits and hedger restarts, XAG on SI, tag-blacklist problems, and position adjustments; 12 Nov SPXUSD orders rejected under the 0.1 minimum size; 16 Nov UK100 retail quotes filtered at StarPrime hub (kept on Velocity); B_CLIENTS_TIER3 channel set up and test-traded 19 Nov.
15 Dec PPI broker-mode run done cleanly by Cameron Hughes; 16 Dec INVAST pulled from ARB/SI markets (still on the hybrid XAUUSD list). Index chop on the INST pricers found 14 Dec. 16 Dec CBTW config left gateways and hedgers unable to restart until fixed 20 Dec; Nov value-add report still logged overdue 21 Dec.
28 Dec: Samin is moving FX majors onto ARB/SI and reworking pricers; he asked to hold SI switch-on for USDCAD/USDJPY until more Mahi cover is available. Samin wants a redundant Compass instance (pricing owed) and is pitching Compass to the parent group; arb hedger now honours position limits (29 Oct).

## Streams

### si-hedging — SI model, hedger NOP restarts and LP position reconciliation
status: open · since: 2026-08-17 · last: 2026-12-30
State: On 30 Dec Samin said SI and ARB hedgers were over-hedging in particular cases and it is still not fixed; Daria Horton judged a spate of EURUSD hedges to be covar hedging, removed EUR from it and restarted the hedgers (about 1k EURUSD risk left, no further orders without EUR client trades); Samin will DM the original over-hedging thread (not seen). Also 30 Dec Alison Koay asked for maker and distribution adjustments (XAUUSD EDGEWATER -1,356, KAMA_RETAIL 5,800, FINALTO -7,300; USDJPY EDGEWATER 16,492,000; USDCHF ISPRIME_RETAIL -5,329,000), one reply, completion not seen. 28 Dec EDGEWATER -1,091 adjustment booked in about 15 min. Samin updates NOP limits and execution markets most days and asks Mahi to restart the SI and ARB hedgers by hand; Mahi (Isaac Dann, Shyam Hari, Rory King, Daria Horton) restarts within minutes. The arb hedger honours NOP limits and, since 29 Oct, maximumMarketPosition.  FINIOR_CAPITAL was removed from SI/ARB on 3 Dec. LP positions are realigned through paired maker/distribution adjustments after StarPrime sends snapshots (Alison Koay, Shahid, Samin), routinely done by Shyam, Daria or Isaac within 10-45 min; 23 Nov ISPRIME_VIP +712, 25 Nov +835 and the 4 Dec EURUSD ISPRIME adjustment (Samin said ISPRIME_RETAIL) remain unconfirmed. On 22 Dec Samin set B2PRIME and STARTRADER_1 to 0 NOP and removed them from ARB/SI/Broker; Daria Horton restarted the hedgers in about 12 min; hybridHedgerSI1 would not start because those markets were the only ones whitelisted for market-specific LPR rules, so she deleted those rules and added a general backup LPR rule (pool restarts left for EOD). William Denny booked Samin's 22 Dec XAUUSD adjustments, confirmed done. INVAST (16 Dec) is off ARB/SI but stays on the XAUUSD list or the hybrid hedger will not start.
Next: Mahi to book and confirm Alison's 30 Dec adjustments; Samin to send the over-hedging thread and Mahi to confirm the SI/ARB over-hedge is fixed; Mahi to confirm the 4 Dec EURUSD ISPRIME adjustment went on ISPRIME_RETAIL as Samin clarified; Mahi to confirm Alison's 23 Nov ISPRIME_VIP +712 and 25 Nov +835 adjustments (maker and distribution) are done; Isaac Dann to confirm arbHedgerSI1 is back on; enable EURUSD on SI; Isaac Dann to keep monitoring the arb A/B test and roll back if edge drops below -3 $/M; Samin to decide whether to switch the arb hedger back on now it respects position limits; Will Carter owes Samin an answer on SI revenue-share mechanics; dev fix so the backstop skips a venue at its position cap; arb LP position reduction still wanted.
Refs: https://mahifx.slack.com/archives/C096422RPKK/p1786973579898989 https://mahifx.slack.com/archives/C096422RPKK/p1797923332726179 https://mahifx.slack.com/archives/C096422RPKK/p1798613144561489 https://mahifx.slack.com/archives/C096422RPKK/p1798612216566849

### access-data-requests — Access provisioning and ad-hoc data/report requests
status: open · since: 2026-08-18 · last: 2026-12-30
State: On 30 Dec Samin asked for a carbon copy of channel A_INSTI_TIER3_CLIENTS named A_INSTI_TIER4_CLIENTS with FIX creds (one reply, completion not seen). Recurring asks for orders VWAP proofs, hedger fills/rejects reports, FIX logs, and SI breakdown/trade data for revenue shares (forwarded 1 Oct, delivery not seen). Samin said Pulse access is needed; Alison Koay could not join the shared channel on 19 Oct and Liam Cordelle re-invited her as a guest; on 14 Oct Samin asked for Umar to be allowed to edit the execution-rule-editor, which Nathan Burch is investigating. 6 Nov Shahid asked for database access; Cameron Hughes raised a dev ticket. 20 Nov Samin's markets-page admin rights were fixed by Daria Horton (Zendesk 23879). On 25 Nov at 04:00 UTC he again asked for access to the distribution.liquidityThrottle.notionalCap.perchannel edit page; Shyam Hari is checking with dev. On 16 Dec Samin asked Justin Young to enable the config editor in his Compass; Justin and Shyam Hari both said to switch on Advanced menu/mode from the user menu bottom-left (no confirmation it worked).
Next: Mahi to create A_INSTI_TIER4_CLIENTS and FIX creds (30 Dec); Shyam Hari/dev to restore Samin's access to the notionalCap.perchannel page (25 Nov); Cameron Hughes to report on the database access dev ticket; Mahi to confirm Umar's execution-rule-editor access; confirm Alison's guest invite worked; confirm whether the SI data and rev-share file went out.
Refs: https://mahifx.slack.com/archives/C096422RPKK/p1787033520203829 https://mahifx.slack.com/archives/C096422RPKK/p1793083960149769 https://mahifx.slack.com/archives/C096422RPKK/p1793972465733609 https://mahifx.slack.com/archives/C096422RPKK/p1798608128513649

### rbf-finprime — RBF (FINPRIME/Vantage) B-book white-label via PrimeXM
status: open · since: 2026-08-25 · last: 2026-12-30
State: RBF is flowing again by 28-30 Dec (state of the 'off for now' from 3 Nov not confirmed in channel). On 30 Dec Shahid said the RBF hedger-to-PXM connection sends the wrong FIX tag 526 (EURUSD orders carry a numeric id, XAUUSD ok at RBF_5268_n/a; StarPrime wants RBF_Client_Underlying) and asked where the setting lives and which underlying client sent one order; Daria Horton said Mahi will review. Samin then queried EURUSD orders in the RBF book he could not trace, suggested it is the same over-hedging seen in SI/ARB, and at 07:38 asked for an adjustment to flatten EUR in the RBF Compass book as Daria was offline; Isaac Dann picked it up at 08:14. RBF clients come into StarPrime's PXM, reach Mahi via three maker connections (MFX-RBF-RETAIL1-3) and Mahi brokers 1:1 to FINPRIME (OneZero) through MFX-RBF-T1; go-live 6 Oct, first flow 9 Oct, running in broker mode (BROKER_FIRST, passthrough fills, no price improvement). Phase 2 timed 1-1 hedging needs dev; on 13 Oct Samin said he would try SI instead. Samin wants an unskewed FINPRIME price channel (Will Carter wants a neutral name). On 1 Nov Daria Horton reported Stream2 prices logons rejected (Compass sending the unsubstituted password placeholder in tag 554); Samin replied RBF is off for now (3 Nov: internal politics on StarPrime's side, parent group objects to how much is being made; no restart date). Daria asked twice (1, 8 Nov) for logon attempts to stop; no reply. On 4 Dec Samin asked why an RBF trade executed on 3 Dec; Nathan Burch traced it to HybridHedgerRBF1: a 1,000 EURUSD long left in the RBF hedging book since 16 Oct crossed a hedging-rule trigger lowered that morning and was sold to FINPRIME_RETAIL. Samin says a hanging EURUSD position remains and he cannot see the orders in his Compass orders view (RBF_HOUSE party filter).
Next: Isaac Dann to book the EUR flatten adjustment (30 Dec); Mahi to review the tag 526 setting per symbol and tell Shahid where to see it and the source of the 012dxk4blg flow; Nathan Burch to resolve Samin's missing-orders view and the leftover EURUSD position (4 Dec); Mahi to stop the logon attempts (asked 1 and 8 Nov); Samin to say when RBF returns; fix the password config before re-enabling; Samin to confirm whether a 1-1 hedger is still needed; Mahi to create the FINPRIME price channel; call Samin/Cameron Hughes/Liam Cordelle on the 1-1 design.
Refs: https://mahifx.slack.com/archives/C096422RPKK/p1787639946529319 https://mahifx.slack.com/archives/C096422RPKK/p1796364124642639 https://mahifx.slack.com/archives/C096422RPKK/p1798612213169149 https://mahifx.slack.com/archives/C096422RPKK/p1798616303298959

### fx-majors-rollout — FX majors onto SI/ARB hedgers and pricer rework
status: open · since: 2026-12-28 · last: 2026-12-29
State: 29 Dec call with Samin (Isaac Dann's note): going live with the rest of FX on SI; pricing, hedging and test trades done. Pricing edits from 08:34Z and a 09:06Z reference-price selector edit (INVAST to ISPRIME_RETAIL) made EURUSD variation worse ($1.94/M to $4.61/M, spread p50 $10.73/M to $12.36/M at 6h) and USDJPY variation $1.62/M to $2.34/M, per the autonomous skew-watch; the two edits overlap so the reads cannot separate them, and no keep/change reply seen. On 28 Dec Samin added FX_MAJORS to ARB markets and to NOP LP management for ISPRIME and EDGEWATER, removed EURCHF from SI, and Daria Horton restarted the SI and ARB hedgers within about 4 min. Samin will wait for more London-team cover before turning FX_MAJORS on in SI (tomorrow); Daria relayed that he asked to hold USDCAD/USDJPY SI until tomorrow, preferably next week, so more of Mahi's team is available to monitor. Daria confirmed maximumMarketPosition quantity is per instrument per market. Samin investigating NZDUSD widening could not load the JMX page and asked to whitelist his static IP; Daria will request it but Beeks are in a change freeze until next week. He found pricing settings (reference pricing on every node using LPs he does not want) that he wants changed for FX majors, to be handled with the London team.
Next: Isaac Dann to reply in the skew-watch thread (keep or change the 29 Dec edits); Mahi to request the JMX IP whitelist from Beeks after the freeze; Samin and Mahi London team to rework FX majors pricer settings; SI switch-on for FX_MAJORS once cover allows.
Refs: https://mahifx.slack.com/archives/C096422RPKK/p1798435015721699 https://mahifx.slack.com/archives/C096422RPKK/p1798438173523039 https://mahifx.slack.com/archives/C095MJHC68J/p1798556349566479

### skew-xmas-reduction — Temporary Christmas skew cut on LDN pricers
status: open · since: 2026-12-24 · last: 2026-12-24
State: On 24 Dec William Denny cut StarPrime LDN skew for the Christmas period, temporary and due back to original settings in the new year: attractive+defensive skew sized on LP spread now 0.1x LP benchmark spread (was 0.2x-0.7x, up to 2x on news), per-asset-class ceilings cut from 300 pips (gold stays 1 pip), floors zeroed and session overrides removed; vol widening and the beta gold rule unchanged. 15 rules changed in pricing.adjustmentSignalParameters, all pricers and riskReportingExtended1 restarted. Rollback file attached; no replies. Relates to nfp-skew-loss (skew effectively uncapped).
Next: William Denny/Mahi to revert via the rollback import and restart the same processes in the new year.
Refs: https://mahifx.slack.com/archives/C095MJHC68J/p1798113431593059

### nov-value-add — November value-add microsite for StarPrime
status: open · since: 2026-12-02 · last: 2026-12-21
State: On 16 Dec Cameron Hughes posted the November figures with the microsite link in the client channel (Samin thanked him), but Will Carter's report-sent sweep still flagged the report as not sent and overdue (due 7 Dec) on 17 and 18 Dec, and on 21 Dec Nathan Burch logged it on the StarPrime wiki as overdue with two unanswered nags because it was not emailed to the senior contacts with analytics@ copied or recorded via /report-sent. On 2 Dec Cameron Hughes built a November value-add microsite for StarPrime from Will Carter's invoice value-add report: $227.4k on $12.06bn, $18.86/M (pricing $2.4k, liquidity reduction $225.0k). The outage conversation item is left off until the outage summary and the reject-alert question are answered. Isaac Dann also noted NotionalCaps filling a client near the VWAP of its order spam (Price Forensics link posted).
Next: Cameron Hughes to email the report to the senior contacts with analytics@ copied or record it with /report-sent (overdue); add the outage item once the outage summary and reject-alert question are answered.
Refs: https://mahifx.slack.com/archives/C095MJHC68J/p1796209405271869 https://mahifx.slack.com/archives/C096422RPKK/p1797415862494839 https://mahifx.slack.com/archives/C095MJHC68J/p1797835685528109

### cbtw-config-fallout — Config from 16 Dec CBTW changes stopped processes restarting
status: open · since: 2026-12-20 · last: 2026-12-20
State: Shyam Hari found on 20 Dec that LDN clientDistributionGateway1, gateway 3, SSL2, arbHedger1 and riskReportingExtended1 could not start on config from the 16 Dec changes (CHG-2612-CBTW). Gateway1 failed at Saturday's reboot and the trading-2 processes when trading-2 was started that morning; the running gateways had silently rejected the 16 Dec LR profile update (ETH listed in four IDX profiles, StarPrime has no ETH asset) and kept the old ones. Fixes: ETH removed from the four profiles; arbHedger1 given an explicit 17-instrument list without XETUSD (no reference price after the instrument cut); riskReportingExtended1 crypto reprice count limited to 1 (XBTUSD only) because new XBTEUR has no benchmark market. Processes up since 06:42Z (gateways, arbHedger1) and 06:56Z (riskReportingExtended1).
Next: Isaac Dann to provide a proper XBTEUR benchmark so the reprice limit can be undone.
Refs: https://mahifx.slack.com/archives/C095MJHC68J/p1797750063509589

### price-variation-watch — Whole-book published-price variation rise on 16 Dec
status: open · since: 2026-12-16 · last: 2026-12-16
State: The change-verification routine's skew watch escalated on 16 Dec evening: published-price variation up across the whole LDN book at two reads running (1h $43.03/M to $63.10/M, 6h $43.77/M to $72.04/M, against a 25% bound), with availability 100% and spread flat. No unchanged control: the 12:25Z reference.marketInstruments edit (XBTUSD on MAHI_CRYPTO_LP_1), a 14:48Z LOCAL-CRYPTO benchmarkNormalised true to false edit and the day's CHG-2612-CBTW pricer restarts all fall in the window. Billing counter on the book was -$0.09/M on $290m moving to -$0.55/M on $983m over 6h (house perspective). Nothing has been changed; no reply seen.
Next: Isaac Dann to say whether this is expected from the crypto pricing work or what would trigger a revert; relates to inst-index-chop.
Refs: https://mahifx.slack.com/archives/C095MJHC68J/p1797447148976159

### news-brokering — Client switching to broker mode around news
status: open · since: 2026-09-04 · last: 2026-12-15
State: On 4 Sep (NFP) Samin switched all execution rules to broker with top-ups on, shifting about 92k VaR into the SI book and an over-hedge swing of about -23k that finished positive after risk was cleared; Isaac Dann's RCA notes Samin knows to turn top-ups off. He switched to broker again on 11 Sep (about $6k, without top-ups) and on 2 Oct (about +$1k), against Mahi's advice, because the exposure is outside his risk appetite; Will Carter noted he was going to broker mode into NFP again on 6 Nov. On 15 Dec (PPI) Samin, away from desk, asked Mahi to move the AFLOW execution rules to broker mode with top-ups off (except the arbitrageurs rule) and reverse them 2-3 minutes after the news, with Alison Koay to remind Mahi near the release; Nathan Burch offered to switch now or nearer the release and Samin chose closer to PPI. Alison Koay then posted the request for 13:20 UTC reverting at 13:40; Cameron Hughes actioned it at 13:20 after she asked him to wait until 10 minutes before PPI, confirmed flow was brokered, and reverted at 13:39 (flow internalised again). A news-specific broker rule is not currently possible.
Next: check the outcome of the 6 Nov NFP broker-mode run.
Refs: https://mahifx.slack.com/archives/C095MJHC68J/p1788535241170629 https://mahifx.slack.com/archives/C096422RPKK/p1797315102152929 https://mahifx.slack.com/archives/C096422RPKK/p1797341995661809

### inst-index-chop — Index price chop on institutional pricers
status: open · since: 2026-12-14 · last: 2026-12-14
State: During 26.4 release verification (CHG-2612-C6M3) Liam Cordelle found published prices on the INST pricers (CLIENT_PRICE_INST_LDN / INST_AGG) varying far more than their LPs: median variation Sun 22:00Z to Mon 10:00Z was 188 $/M on NDXUSD (25 the week before) and 58 on G30EUR (11). Not release related; NDXUSD INST daily medians were already 162 on 30 Nov, 296 on 8 Dec, 200 on 9 Dec, while LPs and CLIENT_PRICE_LDN were calmer.
Next: someone to investigate INST index pricing (/price-variation-health on those markets is the suggested start); no owner named.
Refs: https://mahifx.slack.com/archives/C095MJHC68J/p1797245040455649

### compass-26-4-upgrade — Compass 26.4 upgrade over the 12-13 Dec weekend
status: open · since: 2026-12-11 · last: 2026-12-13
State: On 11 Dec Liam Cordelle told StarPrime the Compass environment would be upgraded to the latest version that weekend, with monitoring over the open; Jay acknowledged. Change CHG-2612-C6M3 (Compass 26.4, staged, live at the weekly reboot, window 11 Dec 14:00Z to 13 Dec 03:45Z) was approved and by 13 Dec was implemented and in verification with 11 of 15 checks pending.
Next: Liam Cordelle to complete verification by 16 Dec; watch for post-upgrade issues on StarPrime's books.
Refs: https://mahifx.slack.com/archives/C096422RPKK/p1796998963249789 https://mahifx.slack.com/archives/C095MJHC68J/p1797170752369589

### nfp-skew-loss — XAUUSD skew loss through 4 Dec NFP
status: open · since: 2026-12-04 · last: 2026-12-04
State: Will Carter's value-add event scan found XAUUSD skew (billing counter) at -$3,514 (-$75/M) over the 13:30-13:33 UTC NFP print, with LR $0, mostly from the PXM_GU_CLIENTS book; several clients lost on skew, so it looks network-wide. The follow-up skew health check shows 43% of the loss in one counterparty and skew effectively uncapped (300 pip ceilings on the BETA and INST rules, flow-price-thresh 0.4x and IFMS 0.6x benchmark spread). Cameron Hughes is lead.
Next: Cameron Hughes to confirm which market PXM_GU_CLIENTS prices off, run /classifier-diagnose on the top counterparty and include a sane ceiling in the release-time sizing replay.
Refs: https://mahifx.slack.com/archives/C095MJHC68J/p1796395297072309 https://mahifx.slack.com/archives/C095MJHC68J/p1796395704408779

### tag-blacklist-ux — Counterparty tag blacklist scale and wildcard matching
status: open · since: 2026-07-31 · last: 2026-12-04
State: The reference.marketSupport.tagList grows without bound and is slow to edit; Dev was asked for a better mechanism and Justin Young's Compass Tag List Editor has shipped (Reference Data > Markets > LP > pencil > Add tags, batch paste). Wildcards are unsupported (exact match per tag, one block per market); a bad 12 Oct change made Compass reject the whole list, so no blacklists were live until Nathan Burch reverted (19 Oct). Open asks: Samin's 29 Oct query on SXR_5183_5183-1000430 (no confirmation); automatic blacklisting after 10 consecutive rejects (Isaac Dann: worthwhile, not a feature yet; stopgap alert on an LP rejecting most hedger orders within five minutes, Samin asked for it by email); wildcard support for Kama flow (30 Nov, Shyam Hari to raise with dev). On 4 Dec Samin asked why numeric 'funky' tags still hit ISPRIME; Isaac explained a restarted hedger holds no client tags and sends house-account orders until new client flow arrives, Samin said it persists and does not happen at other LPs, and Isaac is re-checking.
Next: Isaac Dann to re-check why numeric tags keep reaching ISPRIME after restarts (4 Dec); Shyam Hari to raise LP tag blacklist wildcards with dev (30 Nov); Isaac Dann to look into auto-blacklisting and whether the alert can reach Samin by email; Mahi to answer Samin's 29 Oct SXR_5183_5183-1000430 query; Samin to blacklist SXR_5255_200291 and add the three SXR_5255 tags and individual SXR_5038 tags to each market's blacklist; Samin to adopt the shipped tag list editor.
Refs: https://mahifx.slack.com/archives/C096422RPKK/p1785477517683469 https://mahifx.slack.com/archives/C096422RPKK/p1792383801728039 https://mahifx.slack.com/archives/C096422RPKK/p1796018707064589 https://mahifx.slack.com/archives/C096422RPKK/p1796382874282249

### toxic-feed-channels — New toxic-flow channels and feed requested by Samin
status: watching · since: 2026-11-23 · last: 2026-11-26
State: No activity since 26 Nov; downgraded to watching. On 23 Nov Samin asked for a feed for toxic (TOX) business, brokering or hedging relative to signals and risk, with fast-moving toxic risk sent to a different set of LPs. Isaac Dann's call notes list the setup: A_TOX_TIER1_CLIENTS and A_TOX_TIER2_CLIENTS channels with new LR settings, a new liquidity pool, new pricing models, new API connections and distribution, and a new hedger. By 25 Nov the build had moved ahead: Isaac posted Tier1 and Tier2 FIX session details (market data and orders) on a new gateway address separate from the existing sessions, Shahid confirmed PrimeXM connectivity to both ports from the expected source IP, and on 26 Nov Samin named the StarPrime providers MFX-TOX-1 and MFX-TOX-2. Session credentials were posted in the shared channel in plain text (not recorded here).
Next: StarPrime to configure MFX-TOX-1/2 and test logon; Isaac Dann to bring the sessions up and confirm; consider rotating the credentials posted in-channel.
Refs: https://mahifx.slack.com/archives/C095MJHC68J/p1795423855319249 https://mahifx.slack.com/archives/C096422RPKK/p1795604604873919 https://mahifx.slack.com/archives/C096422RPKK/p1795670009401599

### weekend-gold-247 — 24/7 gold launch and weekend support scope
status: watching · since: 2026-08-21 · last: 2026-11-23
State: No activity since 23 Nov; downgraded to watching. StarTrader launched 24/7 XAUUSD in August; Mahi learned from the news. Samin said on 16 Sep he could launch it with Mahi, but by 18 Sep it was PR'd and not live. After the incident Jay questioned Mahi's ability to support it, and Andrew told Jay on 20 Sep that the current agreement is market-hours support only, to be scoped alongside weekend trading. On the 22 Oct call StarPrime offered only an indicative feed and lacked weekend support on its side. On 23 Nov Isaac Dann walked Samin through a weekend gold proposal: set up pricing in Compass first, shown to clients as indicative, then add hedging if they want to trade; Samin liked the Perp idea, and perp commissions still need confirming.
Next: Isaac Dann to confirm perp commissions; build the indicative weekend gold pricing in Compass; scope weekend support coverage if it goes ahead.
Refs: https://mahifx.slack.com/archives/C095MJHC68J/p1787313823826079 https://mahifx.slack.com/archives/C095MJHC68J/p1792667868134029 https://mahifx.slack.com/archives/C095MJHC68J/p1795431042887749

### lr-slippage-yield — LR tuning, slippage automation and yield classification
status: watching · since: 2026-08-20 · last: 2026-11-23
State: No activity since 23 Nov; downgraded to watching. A 20 Aug LR health check found LR healthy but the B_CLIENTS profile mis-tuned; whether the recommended burst/cap change was applied is not visible. Dave Cooney wants slippage applied to every classifier-matched counterparty, with StarPrime as pilot (Zendesk 23424). On 28 Oct Shyam Hari moved a 'Bespoke LR' profile that sat below the match-all Default (so Compass rejected the whole LR update) above it, with Samin's approval. Samin asked 27 Oct for LR/signal training. On the 23 Nov call Isaac Dann reported the new notional LR working well, $21,787 added since go-live; Samin wants to calm it down because of large DPM in the morning and agenda item 2 was a more detailed walk-through.
Next: Mahi to schedule Samin's training session; confirm whether the B_CLIENTS LR change was applied; MahiMain first-trade slippage change.
Refs: https://mahifx.slack.com/archives/C095MJHC68J/p1787222052913939 https://mahifx.slack.com/archives/C095MJHC68J/p1790478344455159 https://mahifx.slack.com/archives/C095MJHC68J/p1793097688317799 https://mahifx.slack.com/archives/C095MJHC68J/p1795431042887749

### spxusd-min-size — SPXUSD order rejects below minimum trade size
status: watching · since: 2026-11-12 · last: 2026-11-12
State: No activity since 12 Nov; downgraded to watching, outcome of Shahid's check unconfirmed. On 12 Nov Shahid reported multiple rejected orders; the sample was a 0.01 SPXUSD sell rejected on DISTRIBUTION_LDN (maximumShowQuantity and quantity TOO_SMALL) because Compass has SPXUSD at a 0.1 minimum in 0.1 steps. Nathan Burch offered to set 0.01 in 0.01 steps; Shahid is checking with his team and mentioned the PXM config.
Next: Shahid to confirm whether to lower the SPXUSD minimum to 0.01 (and align PXM config); Nathan Burch to apply if so.
Refs: https://mahifx.slack.com/archives/C096422RPKK/p1794459260350249 https://mahifx.slack.com/archives/C096422RPKK/p1794461125617399

### parent-group-pitch — Samin pitching Compass to the parent group
status: watching · since: 2026-10-29 · last: 2026-11-12
State: No activity since 12 Nov; downgraded to watching, group meeting outcome not seen. On a 29 Oct call Samin said he is pitching Mahi to the parent group and meets its head in a few weeks. Will Carter notes Samin is winning business from other brokers, has a few things needing explanation, and is asking how optimal pricing is now. Isaac Dann is looking at Insti-optimised FI options. On 12 Nov Bonnie Cassidy shared a trade-press article on StarPrime collaborating with HedgX on institutional risk and dealing capabilities (no discussion).
Next: Isaac Dann to report on Insti-optimised FI options; support Samin ahead of the group meeting.
Refs: https://mahifx.slack.com/archives/C095MJHC68J/p1793280003814629 https://mahifx.slack.com/archives/C095MJHC68J/p1793280096631609 https://mahifx.slack.com/archives/C095MJHC68J/p1794477948268379

### compass-redundancy — Redundant Compass instance for failover
status: watching · since: 2026-10-22 · last: 2026-10-22
State: No Slack activity since 22 Oct; downgraded to watching at review (pricing still owed to Samin, no chaser). On a 22 Oct call Samin said the main thing StarPrime wants is a redundant Compass instance for failover; he wants Compass as StarPrime's trading engine long term and is keen to expand to NYC clients, so a NYC system may fit. Mahi also suggested same-region failover across two providers. Follows the September outages and the request to auto-route around Mahi failures (see stability-reviews).
Next: Mahi to get back to Samin on pricing for a redundant instance.
Refs: https://mahifx.slack.com/archives/C095MJHC68J/p1792667868134029

### uk100-retail-filter — UK100 quotes on MFX-RETAIL filtered by StarPrime hub
status: closed · since: 2026-11-16 · last: 2026-11-16 · closed: 2026-12-17
State: Shahid removed the hub filter on 16 Nov and Samin kept Velocity pricing; no recurrence since.
Refs: https://mahifx.slack.com/archives/C096422RPKK/p1794848501096789 https://mahifx.slack.com/archives/C096422RPKK/p1794856950292639

### xau-pricing-config — XAUUSD reference pricing and config-change process
status: closed · since: 2026-08-19 · last: 2026-10-26 · closed: 2026-12-28
State: No activity since 26 Oct; assumed resolved. 19 Aug config change spiked pricing and was reverted (changes now BETA first); 26 Oct wrong Insti gold base spreads after a restart fixed by Kate Stagg.
Refs: https://mahifx.slack.com/archives/C096422RPKK/p1787126774501579 https://mahifx.slack.com/archives/C096422RPKK/p1792144153419059 https://mahifx.slack.com/archives/C096422RPKK/p1792145021644979 https://mahifx.slack.com/archives/C096422RPKK/p1793008562378559

## Arc
- 2026-05-13 — Internal: StarPrime is owned by Vantage (David Cooney confirmed).
- 2026-07-14 — Contract signed; onboarding underway.
- 2026-09-01 — GreySpark (Project Redwood) reference call with Samin, top marks across features, technology and QoS; GUI polish, coverage depth and learning curve raised.
- 2026-09-03 — 4h16m distribution outage from Beeks firewall change; session alerting enabled for all connections.
- 2026-09-09 — Second Beeks-caused outage; on 10 Sep Shahid asks about hosting Mahi in PXM infrastructure.
- 2026-09-18 — Old-price rejects; StarPrime routes flow away and switches the SI model off, "fourth incident in a month".
- 2026-09-21 — Dubai meeting with Jay and Samin; Samin turns SI maker back on after the Sunday open telemetry looks good.
- 2026-10-06 — RBF (FINPRIME) go-live; first flow 2026-10-09.
