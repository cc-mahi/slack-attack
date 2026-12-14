---
slug: alphacapital
aliases: [alpha-capital]
refs:
  vibepulse: ../VibePulse/.claude/clients/alphacapital.yaml
  billing: null
  hosts: ../MahiProduct/data/client-hosts.json
  wiki: ../MahiProduct/wiki/clients/alpha-capital-group.md
channels:
  internal-alphacapitalgroup: C06UHTDQ8JF
  mahi-alphacapitalgroup: C070016ND6X
contacts:
  - {name: "Gerard McConnell", role: "Alpha Capital, routing / platform / prop-product contact", confidence: low}
  - {name: "Jade", role: "Alpha Capital (last name and role unknown; raised statement of account request 2026-05-22)", confidence: low}
last_catchup: 2026-12-14T08:16:26Z
status: active
---

## Now
Prop client mid-build: Alpha is moving to its own broker and Alpha Trader on a DX Trade backend, so routing and platform-scope asks are arriving via Gerard McConnell.
Open: CPI slippage query from Gerard traced to a 50-pip TOB price-improvement cap (sims run, 2026-11-11); NFP value-add message sent to Alpha (2026-11-06) cites ~$10k skew while internal analysis says skew is off, so it needs a rerun.
Meeting 2026-11-27 (Andrew Morgan with Dave and George): Mahi wants to support Alpha's perp platform buildout.
Billing: Alpha still 4 invoices behind (2026-10-29); Mahi is holding the DX direct connection until bills are settled, and Andrew Morgan is preparing a business review plus a tighter-spread proposal alongside the collections chase.

## Streams

### gw-latency-config-264 — Compass upgrade and distribution gateway latencyMonitoring key
status: open · since: 2026-12-01 · last: 2026-12-11
State: Core was staged on 26.4 (CHG-2612-J25F) and the two distribution gateways failed to start on it because `distribution.node.latencyMonitoring` was still in the old array shape. A newer change, CHG-2612-NFNS (Compass 27.1, staged, live at each host's reboot, window 2026-12-11 16:00Z to 2026-12-13 04:05Z), was announced to Alpha on 2026-12-11; it moved to Implemented and verifying on 2026-12-13 with 7 of 8 checks pending, Liam Cordelle to verify by 2026-12-15. Whether the gateways came up cleanly and the key was re-set in the new LatencyMonitoringJSON shape (500 ms critical, 10 s page, same 10 instruments, all channels) is not visible in Slack. Fallback if a gateway will not start: delete the rule on that key and start again.
Next: Liam Cordelle to finish verification by 2026-12-15; Justin Young / on-call to confirm gateways run with the new-schema monitoring.
Refs: https://mahifx.slack.com/archives/C0540PPA5ND/p1796127073970159 https://mahifx.slack.com/archives/C06UHTDQ8JF/p1796999371057769

### ops-trial-plans — Alpha OPS limited-time trial plans on alpha cap prop
status: open · since: 2026-11-30 · last: 2026-11-30
State: George (Alpha) told Cameron Hughes on 2026-11-30 that Alpha is setting up limited-time evaluation trial plans, called OPS plans, on alpha cap prop; Cameron Hughes reads it as similar to BrightFunded's trials. No detail yet on flow, routing or config needs.
Next: Watch for routing / config asks for the OPS plans.
Refs: https://mahifx.slack.com/archives/C06UHTDQ8JF/p1796058106036789

### perp-platform-support — Mahi support for Alpha's perp platform buildout
status: open · since: 2026-11-27 · last: 2026-11-27
State: Andrew Morgan met Dave and George (Alpha) on 2026-11-27 and noted Mahi wants to help support their perp platform buildout. Detail of what was agreed is not in Slack; only the one-line note was posted. Sits alongside the arrears and DX platform threads.
Refs: https://mahifx.slack.com/archives/C06UHTDQ8JF/p1795779679773659

### nov-value-add-report — November 2026 value-add report sent to Alpha
status: watching · since: 2026-12-11 · last: 2026-12-11
State: Cameron Hughes posted Alpha's November value-add in the client channel on 2026-12-11: $865.5k on $94.07bn traded ($9.20/M), pricing $522.1k and liquidity reduction $343.3k, linked to a Compass insights page. Client acknowledged with a reaction only. Figures not independently checked; unrelated to the open NFP skew question.
Refs: https://mahifx.slack.com/archives/C070016ND6X/p1797014675153019

### cpi-slippage — CPI slippage query and model widening from TOB price-improvement cap
status: watching · since: 2026-11-10 · last: 2026-11-11
State: Gerard McConnell forwarded CPI slippage queries (account 3019837, trade 112829227), saying slippage was well below tick data. Daria Horton traced the model widening to `Maximal Price Improvement Pips On Tob` configured at 50 pips in the signal config; if Alpha wants tighter pricing the tolerance should rise significantly, using MWMS/BMSL for intentional widening, and XAUUSD skew could move to composite rather than base-spread relative. She ran two sims (baseline vs no TOB cap) and a Price Forensics view; results not read in this window. No Slack activity since 2026-11-11; downgraded to watching.
Next: Cameron Hughes to review the sims and reply to Gerard; decide on the cap change.
Refs: https://mahifx.slack.com/archives/C08A4RJMQMP/p1794321119855439 https://mahifx.slack.com/archives/C06UHTDQ8JF/p1794365254125719

### nfp-value-add — NFP release value-add figures and client message
status: watching · since: 2026-11-06 · last: 2026-11-06
State: Will Carter's NFP analysis (13:30-13:33 UTC 2026-11-06) was first posted at ~$71k, then corrected for a ~4x volume overcount to LR ~$16.3k on $553M ($29.5/M, gold on Q1 $33/M) plus PSM ~$5.4k, total ~$22k; it claimed skew was zero everywhere, which Cameron Hughes disputed and Will said needs a rerun. Cameron Hughes nonetheless sent Alpha a client message the same day citing LR ~$16.3k, PSM ~$5.3k and skew ~$10k (~$13/M), total ~$32k, so the skew figure sent to the client contradicts the internal finding that skew is off. No Slack activity since 2026-11-06; downgraded to watching. Skew state is unresolved and also bears on the spread-proposal stream.
Next: Rerun the analysis and settle whether skew is on at Alpha; correct the client message if the ~$10k skew figure is wrong. Sim proposal (skew on, adaptive sizing) still needs an owner.
Refs: https://mahifx.slack.com/archives/C06UHTDQ8JF/p1793978158037899 https://mahifx.slack.com/archives/C070016ND6X/p1793985300039609

### spread-proposal — Business review and tighter-spread proposal for Alpha
status: watching · since: 2026-10-30 · last: 2026-10-30
State: Andrew Morgan is pairing the collections chase with a business review (earned $/M from LR, skew, classifier, PSM; competitiveness; cost-out) and Alpha is the first candidate. First-cut proposal: PSM tightening in quiet periods (PSM not running at Alpha today) with skew and classifier keeping flow priced, plus the DX direct connection replacing T4B. Alpha's gold published spread is flat and sits at the top of the network band while paid spread is typical. Must be proven first with a prop challenge sim on Alpha's real trades; internal brief to come before anything goes to Alpha. No Slack activity since 2026-10-30; downgraded to watching.
Next: Prop challenge sim; internal brief from Andrew.
Refs: https://mahifx.slack.com/archives/C06UHTDQ8JF/p1793319742085789 https://mahifx.slack.com/archives/C06UHTDQ8JF/p1793320150310079

### invoices-arrears — ACG Markets and ACG Broker invoices overdue
status: watching · since: 2026-09-08 · last: 2026-10-29
State: As of 2026-10-29 Alpha is still 4 invoices behind; Bonnie Cassidy asked David Cooney to ask George when they will be paid and David said he will message George. Earlier: Alpha futures business hit by Ninja Trader cancelling on a day's notice; challenge sales fell sharply and Alpha goes live with its own broker 21 Sept. George (Alpha) promised arrears cleared by end of September; as of 2026-10-06 Nicole Vivian confirmed 83k and 6k received clearing July, August still overdue, September bill not due until 20 Oct. Outstanding on 2026-10-05 was ACG Markets 249,815 and ACG Broker 19,632 before those payments. Nicole wants to see payments before extending product offering. No Slack activity since 2026-10-29; downgraded to watching.
Next: David Cooney to chase George on payment timing.
Refs: https://mahifx.slack.com/archives/C06UHTDQ8JF/p1788856330954559 https://mahifx.slack.com/archives/C06UHTDQ8JF/p1790720761202929 https://mahifx.slack.com/archives/C06UHTDQ8JF/p1793285424733629

### dx-platform-scope — Alpha Trader / DX Trade platform scope; direct bridge routing off T4B
status: watching · since: 2026-08-26 · last: 2026-10-29
State: Gerard says Alpha Trader (own platform) is being built, temporarily 3-6 months on a DX Trade backend; Mahi has no direct DX Trade connection yet. Long-term goal is MT5 native, cTrader, Alpha Trader, probably DX Trade. Gerard (2026-09-16) said routing and stop-out rules for new plans need access via the Mahi bridge, not T4B; flow is currently via T4B while Alpha builds its draw-down engine and Mahi's build-out estimate is long. Nathan Burch logged the DX Trade platform-scope question as open on the MahiProduct wiki. On 2026-10-29 George was pushing Gerard to get the DX direct connection (dropping T4B) sorted; Cameron Hughes proposed telling him Mahi cannot pick it up until outstanding bills are settled, and Bonnie deferred to David and Susan Cooney (no decision visible). No Slack activity since 2026-10-29; downgraded to watching. Bears on perp-platform-support.
Next: Mahi to answer what the Compass document covers (DX/cTrader direct, own-platform integration); Cameron Hughes started with DXtrade and cTrader bridge docs.
Refs: https://mahifx.slack.com/archives/C06UHTDQ8JF/p1787749386714689 https://mahifx.slack.com/archives/C06UHTDQ8JF/p1790264746444999 https://mahifx.slack.com/archives/C06UHTDQ8JF/p1793286376766659

### pulse-dropcopy-stale — Pulse yield-profile stale alerts from dropped MT5 drop-copy session
status: closed · since: 2026-10-16 · last: 2026-10-16 · closed: 2026-11-30
State: After the Beeks outage, Alpha's MT5 bridge drop-copy session (MahiFXMT5Bridge -> LIVE1Trades) into analyticsFixServerMT1 timed out at 09:13 UTC on 2026-10-16 and had not reconnected; no Alpha trades reached Pulse after 09:12 UTC and the backgroundJobs stale-yield-profile alert keeps firing. Liam Cordelle said a fix for the alert spam ships in 26.4. Reconnection not confirmed in window. Closed: no activity since last; assumed resolved.
Refs: https://mahifx.slack.com/archives/C06UHTDQ8JF/p1792153713986749

### mt5-demo-routing — Routing needed for new Alpha MT5 demo groups
status: closed · since: 2026-10-13 · last: 2026-10-13 · closed: 2026-11-30
State: Gerard McConnell updated feeds for new ACGd demo MT5 groups (Direct, Qualified High Risk, Swing High Risk, Alpha One routed to Mahi Grads MT5 ML / Alpha1 Q1 MT5 ML; Swing Pro/Raw EA to Mahi Q2 MT5 ML) and asked Mahi to confirm routing exists before he puts them live. Cameron Hughes said he will put it in config on Mahi's end. No confirmation visible. Closed: no activity since last; assumed resolved.
Refs: https://mahifx.slack.com/archives/C06UHTDQ8JF/p1791894322304399

### arb-classification — Arbitrageur detection lag and classifier changes
status: closed · since: 2026-05-05 · last: 2026-09-17 · closed: 2026-11-30
State: 2026-05 skew health check found arbitrageur detection lag costing ~35K/week on XAGUSD; continuity-pool fills on arb-classified flow do not apply last look, and Q1-Arbitrageurs profile uses forced internalisation. Arbs are whitelisted manually when auto-detection misses (riskPath reference market changed BLACKWELL to VELOCITY 2026-06-22; CP 5103699 whitelisted 2026-08-19). Liam Cordelle switched the classifier to run against Pulse 2026-09-16, reverted by Daria Horton after PagerDuty alerts, then re-enabled after a Netty fix. Full report in docs/skew-health/alphacapital/2026-05-05-skew-health.md. Closed: no activity since last; assumed resolved.
Refs: https://mahifx.slack.com/archives/C06UHTDQ8JF/p1778009823301759 https://mahifx.slack.com/archives/C06UHTDQ8JF/p1789656162589149

### price-spikes — Spikes from bad Velocity ticks and skew over-amplification
status: closed · since: 2026-05-05 · last: 2026-09-15 · closed: 2026-11-30
State: Recurring spikes traced to bad Velocity ticks (BMSL blowouts 2026-05-04; GBPUSD 2026-05-27 via crossed ticks corrupting TOBPN and 100% benchmark skew; GBPNZD 2026-08-31). Responses: MAHI_BENCHMARK_LDN added to continuity pool for NDXUSD/DOWUSD 2026-09-15, 10 pip ceiling cap added to the global override 2026-09-01. Nathan Burch's proposal to cut max skew from 10,000 to 2 pips (2026-05-28) was never confirmed as actioned. Closed: no activity since last; assumed resolved.
Refs: https://mahifx.slack.com/archives/C06UHTDQ8JF/p1777994333748779 https://mahifx.slack.com/archives/C06UHTDQ8JF/p1779945147921969 https://mahifx.slack.com/archives/C06UHTDQ8JF/p1789460982893339

### weekend-trading — Alpha prop asks about 24/7 weekend trading
status: closed · since: 2026-09-14 · last: 2026-09-14 · closed: 2026-11-30
State: Gerard asked about weekend trading on XAU, XAG, WTI, SPX, NDX with reduced leverage and smaller contracts. Andrew Morgan called it the first prop-side ask; plan is explanatory material without commercials. No activity since; reduced to watching. Closed: no activity since last; assumed resolved.
Refs: https://mahifx.slack.com/archives/C06UHTDQ8JF/p1789378377294579 https://mahifx.slack.com/archives/C06UHTDQ8JF/p1789396646430429

## Arc
- 2026-06-07 — Compass upgraded to latest version over the weekend
- 2026-07-02 — Restricted Compass operator role created for FastMT
- 2026-08-02 — clientDistributionGateway3 removed (unused)
- 2026-09-08 — Invoice arrears escalated (ACG Markets, ACG Broker)
- 2026-09-21 — Alpha planned go-live with its own broker
- 2026-12-04 — Compass 26.4 upgrade announced to Alpha for the weekend
- 2026-12-11 — Compass 27.1 upgrade announced to Alpha for the weekend
