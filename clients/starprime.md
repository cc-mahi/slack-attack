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
last_catchup: 2026-12-15T08:12:30Z
status: active
---

## Now
Relationship still fragile after four September incidents (Andrew Morgan promised an improvement review); pricing latency healthy since adaptive was cut 22 Sep, but pricer split, Aeron/CEP fixes and BMSL changes are outstanding. RBF (FINPRIME) white-label is switched off by StarPrime (parent-group politics, no restart date) while Mahi's Stream2 logon attempts still raise false alerts.
4 Dec NFP cost XAUUSD skew -$75/M on the print (network-wide pattern, skew effectively uncapped on some rules). Day-to-day: Samin's NOP/market edits and hedger restarts, XAG on SI, tag-blacklist problems, and position adjustments; 12 Nov SPXUSD orders rejected under the 0.1 minimum size; 16 Nov UK100 retail quotes filtered at StarPrime hub (kept on Velocity); B_CLIENTS_TIER3 channel set up and test-traded 19 Nov.
15 Dec PPI: Samin asked for AFLOW rules in broker mode around the release. Index chop on the INST pricers found 14 Dec.
Samin wants a redundant Compass instance (pricing owed) and is pitching Compass to the parent group; arb hedger now honours position limits (29 Oct).

## Streams

### si-hedging — SI model, hedger NOP restarts and LP position reconciliation
status: open · since: 2026-08-17 · last: 2026-12-14
State: Samin updates NOP limits and execution markets most days (FINIOR/FINALTO most recently; FINALTO again 30 Nov, restart actioned by Isaac Dann within 6 min) and asks Mahi to restart the SI and ARB hedgers by hand; Mahi (Isaac, Shyam Hari, Rory King) restarts within minutes. The XAUUSD ISPRIME limit is hedging.rules.execution.maximumMarketPosition (not dynamic). The arb hedger honours NOP limits, and since 29 Oct Isaac's fix makes it enforce maximumMarketPosition; the XAU arb gates were loosened 30 Oct as an A/B test. A 27 Oct hybridHedgerSI1 crash came from a backstop buy at a venue at its position cap. XAG went live on SI 19 Oct; on 10 Nov ISPRIME was removed from the XAGUSD SI/ARB markets and Nathan Burch removed two ISPRIME_VIP LP-reducing rules and emptied the Cannon whitelists. LP positions are realigned through paired maker/distribution adjustments after Alison Koay sends StarPrime snapshots (routinely done by Shyam, Daria or Isaac within 10-45 min; 23 Nov XAUUSD ISPRIME_VIP +712 and 25 Nov +835 still unconfirmed). On 3 Dec Alison Koay asked to remove maker FINIOR_CAPITAL from the SI and ARB hedgers; Daria removed it from the XAUUSD execution markets and restarted the SI arb, but an order still routed there at 06:38 UTC because an override on the hybrid hedger was missed, and Daria restarted the hybrid with FINIOR_CAPITAL removed (07:32 UTC, Alison acknowledged). On 23 Nov Isaac said arbHedgerSI1 being off was unintended and he would switch it on; Samin wants EURUSD turned on for SI (ready). On 4 Dec Samin asked for three more hedger restarts after ISPRIME NOP changes (Rory King restarted both within 2-3 min on the last), and Alison Koay asked for EURUSD maker and distribution adjustments (ISPRIME_VIP 2,985,000, EDGEWATER 96,927,000) which Isaac Dann actioned in 7 min; Samin then clarified the ISPRIME adjustment belongs on ISPRIME_RETAIL, not ISPRIME_VIP, and it is not visible whether the adjustment was corrected. On 10 Dec Alison asked for an XAUUSD ISPRIME_VIP 2,042 maker and distribution adjustment; Daria Horton confirmed it done in 32 min. On 14 Dec Alison asked for an XAUUSD EDGEWATER -643 maker and distribution adjustment; Daria Horton confirmed it done in 11 min.
Next: Mahi to confirm the 4 Dec EURUSD ISPRIME adjustment went on ISPRIME_RETAIL as Samin clarified; Mahi to confirm Alison's 23 Nov ISPRIME_VIP +712 and 25 Nov +835 adjustments (maker and distribution) are done; Isaac Dann to confirm arbHedgerSI1 is back on; enable EURUSD on SI; Isaac Dann to keep monitoring the arb A/B test and roll back if edge drops below -3 $/M; Samin to decide whether to switch the arb hedger back on now it respects position limits; Will Carter owes Samin an answer on SI revenue-share mechanics; dev fix so the backstop skips a venue at its position cap; arb LP position reduction still wanted.
Refs: https://mahifx.slack.com/archives/C096422RPKK/p1786973579898989 https://mahifx.slack.com/archives/C096422RPKK/p1796191916193149 https://mahifx.slack.com/archives/C096422RPKK/p1796381865201489 https://mahifx.slack.com/archives/C096422RPKK/p1797227052854399

### news-brokering — Client switching to broker mode around news
status: open · since: 2026-09-04 · last: 2026-12-15
State: On 4 Sep (NFP) Samin switched all execution rules to broker with top-ups on, shifting about 92k VaR into the SI book and an over-hedge swing of about -23k that finished positive after risk was cleared; Isaac Dann's RCA notes Samin knows to turn top-ups off. He switched to broker again on 11 Sep (about $6k, without top-ups) and on 2 Oct (about +$1k), against Mahi's advice, because the exposure is outside his risk appetite; Will Carter noted he was going to broker mode into NFP again on 6 Nov. On 15 Dec (PPI) Samin, away from desk, asked Mahi to move the AFLOW execution rules to broker mode with top-ups off (except the arbitrageurs rule) and reverse them 2-3 minutes after the news, with Alison Koay to remind Mahi near the release; Nathan Burch offered to switch now or nearer the release and Samin chose closer to PPI. A news-specific broker rule is not currently possible.
Next: Mahi (Nathan Burch) to switch AFLOW rules to broker/top-ups off shortly before the PPI release and reverse 2-3 minutes after; check the outcome of the 6 Nov NFP broker-mode run.
Refs: https://mahifx.slack.com/archives/C095MJHC68J/p1788535241170629 https://mahifx.slack.com/archives/C096422RPKK/p1797315102152929 https://mahifx.slack.com/archives/C096422RPKK/p1797320983961949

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

### rbf-finprime — RBF (FINPRIME/Vantage) B-book white-label via PrimeXM
status: open · since: 2026-08-25 · last: 2026-12-04
State: RBF clients come into StarPrime's PXM, are sent to Mahi via three maker connections (MFX-RBF-RETAIL1-3) and Mahi brokers 1:1 to FINPRIME (OneZero) through MFX-RBF-T1; the OneZero cross-connect and IP whitelist waited on Beeks until the stream connected on 14 Sep (Liam sequenced it after the PXM fix), CFD books and RBF_CFD_TIER1-3 added 16 Sep, go-live 6 Oct, first flow 9 Oct. Running in broker mode (BROKER_FIRST, FINPRIME pool, passthrough fills, no price improvement). Phase 2 timed 1-1 hedging needs dev; on 13 Oct Samin said he would try SI instead. Samin wants an unskewed FINPRIME price channel (Will Carter wants a neutral name). On 28 Oct Shahid asked for Price Forensics on pricing distributed from MFX-RBF to PXM; Kate Stagg added the RBF_TIER1_CLIENTS channel to that screen and Shahid accepted; change CHG-2610-NGR6 recorded RBF Tier 1 prices on 28 Oct. On 1 Nov at 22:10 UTC Daria Horton reported RBF Stream2 prices logons being rejected (Compass sending the unsubstituted password placeholder in tag 554); Samin replied RBF has been turned off for now, and Daria asked that the logon attempts be halted until it is switched back on. On 3 Nov Samin told Cameron Hughes it is off for the time being because of internal politics at StarPrime's side (the parent group objects to how much is being made); no restart date. On 8 Nov at 23:12 UTC Daria Horton again asked in the client channel for the Stream2 logon attempts to stop until the password is fixed, as they cause regular false alerts; no reply yet. On 4 Dec Samin asked why an RBF trade executed on 3 Dec; Nathan Burch traced it to HybridHedgerRBF1: a 1,000 EURUSD long left in the RBF hedging book since 16 Oct crossed a hedging-rule trigger that was lowered on the morning of 3 Dec, so at 09:59 UTC it sold 1,000 to FINPRIME_RETAIL (first attempt expired, second filled). Samin says a hanging EURUSD position remains and he cannot see the orders in his Compass orders view (RBF_HOUSE party filter).
Next: Nathan Burch to resolve Samin's missing-orders view and the leftover EURUSD position (4 Dec); Mahi to stop the logon attempts (asked 1 and 8 Nov); Samin to say when RBF returns; fix the password config before re-enabling; Samin to confirm whether a 1-1 hedger is still needed; Mahi to create the FINPRIME price channel; call Samin/Cameron Hughes/Liam Cordelle on the 1-1 design.
Refs: https://mahifx.slack.com/archives/C096422RPKK/p1787639946529319 https://mahifx.slack.com/archives/C096422RPKK/p1793705535417669 https://mahifx.slack.com/archives/C096422RPKK/p1794179535919299 https://mahifx.slack.com/archives/C096422RPKK/p1796364124642639

### tag-blacklist-ux — Counterparty tag blacklist scale and wildcard matching
status: open · since: 2026-07-31 · last: 2026-12-04
State: The reference.marketSupport.tagList grows without bound, is slow to load and edit, and Samin asked Dev for a more efficient mechanism (Nathan Burch passed it to Dev on 14 Oct); Justin Young mocked up a Compass Tag List Editor that Samin called much cleaner, aiming for the next release. On 19 Oct Samin reported blacklisted tags still hitting ISPRIME, with fill rates about 10%. Cause: the key allows one block per market and Compass rejected the whole list from a 12 Oct change, so no blacklists were live; Nathan reverted and Samin removed the whitelist blocks. Wildcards are unsupported, so each SXR_5038 tag must be blacklisted individually per market. On 27 Oct Shyam Hari found accounts listed under SXR_5164 belong under SXR_5255 and advised adding three SXR_5255 tags to the ISPRIME_VIP block; no confirmation. On 29 Oct Samin chased: SXR_5183_5183-1000430 was still attempted on ISPRIME. On 4 Nov Samin asked for automatic blacklisting of a tag after 10 consecutive rejects at a maker (also counting rejects across interleaved fills elsewhere); Isaac Dann said it is not a current feature but worthwhile, and as a stopgap added alerts flagging an LP rejecting most hedger orders on an instrument within five minutes. Samin asked for it by email. On 16 Nov Shyam Hari asked to blacklist SXR_5255_200291 (many ISPRIME_VIP cancels); Samin will handle it. On 30 Nov Samin asked for a wildcard (asterisk) function so Kama flow never returns to Kama; Shyam Hari said wildcards are still unsupported (exact match per tag), pointed him to the new Compass tag list editor (Reference Data > Markets > LP > pencil > Add tags, batch paste) and agreed to raise wildcard support with dev. On 4 Dec Samin asked why numeric 'funky' tags were hitting ISPRIME; Isaac Dann explained a restarted hedger holds no client tags and sends orders on the house account with a one-off ID until new client flow arrives, but Samin said it persisted and does not happen at other LPs, and Isaac is re-checking.
Next: Isaac Dann to re-check why numeric tags keep reaching ISPRIME after restarts (4 Dec); Shyam Hari to raise LP tag blacklist wildcards with dev (30 Nov); Isaac Dann to look into auto-blacklisting and whether the alert can reach Samin by email; Mahi to answer Samin's 29 Oct SXR_5183_5183-1000430 query; Samin to blacklist SXR_5255_200291 and add the three SXR_5255 tags and individual SXR_5038 tags to each market's blacklist; Samin to adopt the shipped tag list editor.
Refs: https://mahifx.slack.com/archives/C096422RPKK/p1785477517683469 https://mahifx.slack.com/archives/C096422RPKK/p1792383801728039 https://mahifx.slack.com/archives/C096422RPKK/p1796018707064589 https://mahifx.slack.com/archives/C096422RPKK/p1796382874282249

### nov-value-add — November value-add microsite for StarPrime
status: open · since: 2026-12-02 · last: 2026-12-02
State: On 2 Dec Cameron Hughes built a November value-add microsite for StarPrime from Will Carter's invoice value-add report: $227.4k on $12.06bn, $18.86/M (pricing $2.4k, liquidity reduction $225.0k). The outage conversation item is left off until the outage summary and the reject-alert question are answered. Isaac Dann also noted NotionalCaps filling a client near the VWAP of its order spam (Price Forensics link posted).
Next: Cameron Hughes to add the outage item once the outage summary and reject-alert question are answered; share the microsite with Samin.
Refs: https://mahifx.slack.com/archives/C095MJHC68J/p1796209405271869 https://mahifx.slack.com/archives/C095MJHC68J/p1796202631636189

### toxic-feed-channels — New toxic-flow channels and feed requested by Samin
status: open · since: 2026-11-23 · last: 2026-11-26
State: On 23 Nov Samin asked for a feed for toxic (TOX) business, brokering or hedging relative to signals and risk, with fast-moving toxic risk sent to a different set of LPs. Isaac Dann's call notes list the setup: A_TOX_TIER1_CLIENTS and A_TOX_TIER2_CLIENTS channels with new LR settings, a new liquidity pool, new pricing models, new API connections and distribution, and a new hedger. By 25 Nov the build had moved ahead: Isaac posted Tier1 and Tier2 FIX session details (market data and orders) on a new gateway address separate from the existing sessions, Shahid confirmed PrimeXM connectivity to both ports from the expected source IP, and on 26 Nov Samin named the StarPrime providers MFX-TOX-1 and MFX-TOX-2. Session credentials were posted in the shared channel in plain text (not recorded here).
Next: StarPrime to configure MFX-TOX-1/2 and test logon; Isaac Dann to bring the sessions up and confirm; consider rotating the credentials posted in-channel.
Refs: https://mahifx.slack.com/archives/C095MJHC68J/p1795423855319249 https://mahifx.slack.com/archives/C096422RPKK/p1795604604873919 https://mahifx.slack.com/archives/C096422RPKK/p1795670009401599

### access-data-requests — Access provisioning and ad-hoc data/report requests
status: open · since: 2026-08-18 · last: 2026-11-25
State: Recurring asks for orders VWAP proofs for client queries (18 and 20 Aug), hedger fills/rejects reports, FIX logs, and last month's SI breakdown and three months of SI trade data for revenue shares (forwarded 1 Oct, delivery not seen). Samin said Pulse access is needed; Alison Koay was added to Slack (6 Oct) but on 19 Oct could not join the shared channel; Liam Cordelle re-invited her as a guest of Mahi's Slack that day, and on 14 Oct Samin asked for Umar to be allowed to edit the execution-rule-editor, which Nathan Burch is investigating. On 27 Oct Samin asked where to see how his signals perform and was pointed to the Flow predictiveness page. On 6 Nov Shahid asked for database access; Cameron Hughes raised a dev ticket and will report back (Shahid chased once). On 20 Nov Samin lost admin edit rights on the reference-data markets page; Daria Horton fixed it within 30 min by removing a distribution.liquidityThrottle.notionalCap.perchannel role-key permission rule (Isaac Dann suspects his key whitelist on it; Zendesk 23879 raised). On 24 Nov Samin asked for the latest Compass guide and Kate Stagg pointed him to the in-Compass knowledge base (resolved). On 25 Nov at 04:00 UTC he again asked for access to the distribution.liquidityThrottle.notionalCap.perchannel edit page; Shyam Hari is checking with dev.
Next: Shyam Hari/dev to restore Samin's access to the notionalCap.perchannel page (25 Nov); Cameron Hughes to report on the database access dev ticket; Mahi to confirm Umar's execution-rule-editor access; confirm Alison's guest invite worked; confirm whether the SI data and rev-share file went out.
Refs: https://mahifx.slack.com/archives/C096422RPKK/p1787033520203829 https://mahifx.slack.com/archives/C096422RPKK/p1793083960149769 https://mahifx.slack.com/archives/C096422RPKK/p1793972465733609 https://mahifx.slack.com/archives/C096422RPKK/p1795579240680559

### weekend-gold-247 — 24/7 gold launch and weekend support scope
status: open · since: 2026-08-21 · last: 2026-11-23
State: StarTrader launched 24/7 XAUUSD in August; Mahi learned from the news. Samin said on 16 Sep he could launch it with Mahi, but by 18 Sep it was PR'd and not live. After the incident Jay questioned Mahi's ability to support it, and Andrew told Jay on 20 Sep that the current agreement is market-hours support only, to be scoped alongside weekend trading. On the 22 Oct call StarPrime offered only an indicative feed and lacked weekend support on its side. On 23 Nov Isaac Dann walked Samin through a weekend gold proposal: set up pricing in Compass first, shown to clients as indicative, then add hedging if they want to trade; Samin liked the Perp idea, and perp commissions still need confirming.
Next: Isaac Dann to confirm perp commissions; build the indicative weekend gold pricing in Compass; scope weekend support coverage if it goes ahead.
Refs: https://mahifx.slack.com/archives/C095MJHC68J/p1787313823826079 https://mahifx.slack.com/archives/C095MJHC68J/p1792667868134029 https://mahifx.slack.com/archives/C095MJHC68J/p1795431042887749

### lr-slippage-yield — LR tuning, slippage automation and yield classification
status: open · since: 2026-08-20 · last: 2026-11-23
State: An LR health check on 20 Aug found StarPrime's LR healthy ($5.62/M, rank 5 of 17) but the B_CLIENTS profile mis-tuned (burst 5,000,000, cap 25) and B_CLIENTS_TIER2 a stub; recommendation was burst 500,000 and cap 60, and it is not visible whether it was applied. Classification-based brokering is working well. Dave Cooney wants slippage applied to every classifier-matched counterparty, with StarPrime as pilot (Zendesk 23424); first-trade coverage needs a small MahiMain change. BIGG LR went live for the first time on 20 Sep after a reorder fix. On 28 Oct Shyam Hari found a 'Bespoke LR' profile added below the Default profile, which matches every counterparty, so Compass rejected the whole LR update and that profile plus later LR edits had not taken effect; Samin approved and Shyam moved it above Default. On 27 Oct Samin asked for a session with one of the team on reading signal impacts, how execution rules place a counterparty, what rates LR executes at once a stack is depleted, and getting $/M slippage control over LR. On the 23 Nov call Isaac Dann reported the new notional LR working well, $21,787 added since go-live; Samin wants to calm it down because of large DPM in the morning and agenda item 2 was a more detailed walk-through.
Next: Mahi to schedule Samin's training session (signals, execution rules, LR) the week of 27 Oct; confirm whether the B_CLIENTS LR change was applied; MahiMain first-trade slippage change.
Refs: https://mahifx.slack.com/archives/C095MJHC68J/p1787222052913939 https://mahifx.slack.com/archives/C095MJHC68J/p1790478344455159 https://mahifx.slack.com/archives/C095MJHC68J/p1793097688317799 https://mahifx.slack.com/archives/C095MJHC68J/p1795431042887749

### uk100-retail-filter — UK100 quotes on MFX-RETAIL filtered by StarPrime hub
status: open · since: 2026-11-16 · last: 2026-11-16
State: On 16 Nov Shahid reported UK100 quotes on the MFX RETAIL distribution channel being filtered out at StarPrime's hub (ask about 10896 against other makers near 10883). William Denny found the channel publishes the continuity pool for UK100, which is Velocity's rate plus a $20/M markup (max spread 1.9), with Velocity pricing higher than ISPRIME/B2PRIME and possibly slow between updates. He offered to re-point pricing to ISPRIME_RETAIL/B2PRIME_RETAIL; after a call Samin said to keep Velocity as it is a differently derived price (indices are derived differently across makers). Shahid removed the filter on their hub; only UKXGBP/UK100 affected.
Next: none unless Shahid sees filtering recur.
Refs: https://mahifx.slack.com/archives/C096422RPKK/p1794848501096789 https://mahifx.slack.com/archives/C096422RPKK/p1794856950292639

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

### xau-pricing-config — XAUUSD reference pricing and config-change process
status: watching · since: 2026-08-19 · last: 2026-10-26
State: No activity since 26 Oct; downgraded to watching, cause of the 16 Oct widening and roll backtest still unconfirmed. A pricing config change on 19 Aug made pricing spike (merged liquidity tiers) and was reverted; Samin asked that future changes go to BETA first, then PROD, and agreed. A $10 XAUUSD close spread on 20 Aug led to a timezone-scoped sanity-check config; Roll backtest asked, no result visible. On 16 Oct Jay raised an urgent XAUUSD spread widening while Samin was off desk; Liam Cordelle and Cameron Hughes checked, pricing was fine again within about 15 minutes, and Jay asked for a headline on what happened. Cameron promised details; no cause is visible in the channels. On 26 Oct Samin saw CLIENT_PRICE_INST_LDN XAUUSD outputting spreads tighter than base (0.03); Kate Stagg fixed it within the hour: a config setting on the Insti gold model picked up the wrong base spreads after the weekend restart, which Samin tied to a setting he and Isaac Dann had made.
Next: Mahi (Cameron Hughes) to send Jay/Samin the cause of the 16 Oct widening; Daria Horton to report the roll backtest.
Refs: https://mahifx.slack.com/archives/C096422RPKK/p1787126774501579 https://mahifx.slack.com/archives/C096422RPKK/p1792144153419059 https://mahifx.slack.com/archives/C096422RPKK/p1792145021644979 https://mahifx.slack.com/archives/C096422RPKK/p1793008562378559

### compass-redundancy — Redundant Compass instance for failover
status: watching · since: 2026-10-22 · last: 2026-10-22
State: No activity since 22 Oct; watching for Mahi's pricing reply. On a 22 Oct call Samin said the main thing StarPrime wants is a redundant Compass instance for failover; he wants Compass as StarPrime's trading engine long term and is keen to expand to NYC clients, so a NYC system may fit. Mahi also suggested same-region failover across two providers. Follows the September outages and the request to auto-route around Mahi failures (see stability-reviews).
Next: Mahi to get back to Samin on pricing for a redundant instance.
Refs: https://mahifx.slack.com/archives/C095MJHC68J/p1792667868134029

### box-health-freezes — Client price-freeze complaint and box health sign-off
status: closed · since: 2026-10-27 · last: 2026-10-28 · closed: 2026-11-30
State: No activity since 28 Oct; assumed resolved. Isaac Dann and Shyam Hari found the box green (no lag, restarts or FIX gaps) at the times Samin gave for a client's price-freeze complaint.
Refs: https://mahifx.slack.com/archives/C096422RPKK/p1793121509152879 https://mahifx.slack.com/archives/C096422RPKK/p1793169436410739

### pricer-load — Pricer CPU/latency, trading-host balance and rejections
status: closed · since: 2026-08-19 · last: 2026-10-14 · closed: 2026-12-14
State: No activity since 14 Oct, pricing latency rated OK since 7 Oct; assumed resolved, dev split/BMSL follow-ups never confirmed in channel.
Watching: no activity since 14 Oct, pricing latency rated OK since 7 Oct. Next: Mahi dev ships the asset-class split and controlled-release fixes; BMSL changes; Samin to give input on load reduction.
Refs: https://mahifx.slack.com/archives/C096422RPKK/p1787131381126679 https://mahifx.slack.com/archives/C095MJHC68J/p1789749804489599 https://mahifx.slack.com/archives/C095MJHC68J/p1790035269255469 https://mahifx.slack.com/archives/C095MJHC68J/p1791967057451979

### beeks-pxm-connectivity — Beeks/PrimeXM connectivity outages and cross-connect
status: closed · since: 2026-09-03 · last: 2026-10-12 · closed: 2026-12-14
State: No activity since 12 Oct; assumed resolved, RFO/RCA relay never confirmed in channel.
Refs: https://mahifx.slack.com/archives/C096422RPKK/p1788398257009819 https://mahifx.slack.com/archives/C095MJHC68J/p1788407799564089 https://mahifx.slack.com/archives/C096422RPKK/p1789042170691379 https://mahifx.slack.com/archives/C095MJHC68J/p1791788060698099

### stability-reviews — Client confidence, incident follow-up and improvement review
status: closed · since: 2026-09-18 · last: 2026-10-02 · closed: 2026-12-02
State: no activity since 2026-10-02; assumed resolved, review outcome never confirmed in channel.
Refs: https://mahifx.slack.com/archives/C095MJHC68J/p1789745037600429 https://mahifx.slack.com/archives/C095MJHC68J/p1789906351811219 https://mahifx.slack.com/archives/C096422RPKK/p1790932610630419 https://mahifx.slack.com/archives/C095MJHC68J/p1790950414093199

### weekend-boot-race — Saturday reboot leaves trading-2 processes down until fixed by hand
status: closed · since: 2026-09-20 · last: 2026-10-02 · closed: 2026-12-02
State: no activity since 2026-10-02; assumed resolved, start-up retry fix never confirmed.
Refs: https://mahifx.slack.com/archives/C095MJHC68J/p1789882511519159 https://mahifx.slack.com/archives/C095MJHC68J/p1790945628947149 https://mahifx.slack.com/archives/C095MJHC68J/p1790950414093199

## Arc
- 2026-05-13 — Internal: StarPrime is owned by Vantage (David Cooney confirmed).
- 2026-07-14 — Contract signed; onboarding underway.
- 2026-09-01 — GreySpark (Project Redwood) reference call with Samin, top marks across features, technology and QoS; GUI polish, coverage depth and learning curve raised.
- 2026-09-03 — 4h16m distribution outage from Beeks firewall change; session alerting enabled for all connections.
- 2026-09-09 — Second Beeks-caused outage; on 10 Sep Shahid asks about hosting Mahi in PXM infrastructure.
- 2026-09-18 — Old-price rejects; StarPrime routes flow away and switches the SI model off, "fourth incident in a month".
- 2026-09-21 — Dubai meeting with Jay and Samin; Samin turns SI maker back on after the Sunday open telemetry looks good.
- 2026-10-06 — RBF (FINPRIME) go-live; first flow 2026-10-09.
