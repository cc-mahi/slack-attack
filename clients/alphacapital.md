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
last_catchup: 2027-01-01T08:12:46Z
status: active
---

## Now
Christmas skew cut on prop was reverted 2026-12-29. Gerard McConnell asked about adding individual stock CFDs (2026-12-29); Cameron Hughes to raise internally.
Prop client mid-build: Alpha is moving to its own broker and Alpha Trader on a DX Trade backend, so routing and platform-scope asks are arriving via Gerard McConnell.
Open: CPI slippage query from Gerard traced to a 50-pip TOB price-improvement cap (sims run, 2026-11-11); NFP value-add message sent to Alpha (2026-11-06) cites ~$10k skew while internal analysis says skew is off, so it needs a rerun.
Perp platform buildout support discussed 2026-11-27. Billing: Alpha still 4 invoices behind (2026-10-29); Mahi is holding the DX direct connection until bills are settled, and Andrew Morgan is preparing a business review plus a tighter-spread proposal alongside the collections chase.

## Streams

### pulse-stale-alerts — Stale Pulse yield-profile alerts; dev.error alerts suppressed
status: open · since: 2027-01-01 · last: 2027-01-01
State: Daria Horton suppressed PagerDuty `system.dev.error` alerts for Alpha on 2027-01-01 because of repeated "Pulse yield profiles are stale: newest Pulse trade is 149 minutes old" incidents. Suppression is a stopgap; the cause (Pulse trade feed lag vs. genuinely quiet flow over the holiday) is not stated in Slack.
Next: Someone to establish whether Pulse ingestion is lagging and re-enable the alerts.
Refs: https://mahifx.slack.com/archives/C06UHTDQ8JF/p1798763318249129

### stock-cfd-proposal — Alpha asks about adding individual stock CFDs
status: open · since: 2026-12-29 · last: 2026-12-29
State: Gerard McConnell sent Cameron Hughes a potential stock-list CFD proposal with a list of questions, to gauge what is possible. Cameron told him he will raise it internally and come back; no internal reply yet.
Next: Cameron Hughes to raise internally and answer Gerard.
Refs: https://mahifx.slack.com/archives/C06UHTDQ8JF/p1798562112522429

### archiver-retention-45d — Compass archiver retention set to 45 days, not 90
status: open · since: 2026-12-14 · last: 2026-12-14
State: Change CHG-2612-4GWE (Arun Patel responsible, Cameron Hughes informed) sets the archiver to keep 45 days of orders and analytics rather than 90, staged on 2026-12-14 and live at each host's activation in the window 2026-12-15 06:30Z to 2026-12-18 23:00Z. Approved by Liam Cordelle (seen 12:05Z). Verification not yet visible in Slack.
Next: Arun Patel / verifier to confirm after activation.
Refs: https://mahifx.slack.com/archives/C06UHTDQ8JF/p1797248237465069 https://mahifx.slack.com/archives/C06UHTDQ8JF/p1797253473037679

### dx-platform-scope — Alpha Trader / DX Trade platform scope; direct bridge routing off T4B
status: open · since: 2026-08-26 · last: 2026-12-14
State: Gerard says Alpha Trader (own platform) is being built, temporarily 3-6 months on a DX Trade backend; Mahi has no direct DX Trade connection yet. Long-term goal is MT5 native, cTrader, Alpha Trader, probably DX Trade. Gerard (2026-09-16) said routing and stop-out rules for new plans need access via the Mahi bridge, not T4B; flow is currently via T4B. On 2026-10-29 George was pushing Gerard to get the DX direct connection (dropping T4B) sorted; Cameron Hughes proposed telling him Mahi cannot pick it up until outstanding bills are settled, and Bonnie deferred to David and Susan Cooney (no decision visible). On 2026-12-14 Cameron Hughes, after speaking to Gerard, noted Alpha Trader is in sandbox testing and Alpha wants to go live with it next week, so routing and bridge asks are likely imminent. Bears on perp-platform-support and invoices-arrears.
Next: Mahi to answer what the Compass document covers (DX/cTrader direct, own-platform integration); watch for routing asks ahead of the Alpha Trader go-live; DX direct connection still held pending bills.
Refs: https://mahifx.slack.com/archives/C06UHTDQ8JF/p1787749386714689 https://mahifx.slack.com/archives/C06UHTDQ8JF/p1797239237127049

### gw-latency-config-264 — Compass upgrade and distribution gateway latencyMonitoring key
status: open · since: 2026-12-01 · last: 2026-12-11
State: Core was staged on 26.4 (CHG-2612-J25F) and the two distribution gateways failed to start on it because `distribution.node.latencyMonitoring` was still in the old array shape. A newer change, CHG-2612-NFNS (Compass 27.1, staged, live at each host's reboot, window 2026-12-11 16:00Z to 2026-12-13 04:05Z), was announced to Alpha on 2026-12-11; it moved to Implemented and verifying on 2026-12-13 with 7 of 8 checks pending, Liam Cordelle to verify by 2026-12-15. Whether the gateways came up cleanly and the key was re-set in the new LatencyMonitoringJSON shape (500 ms critical, 10 s page, same 10 instruments, all channels) is not visible in Slack. Fallback if a gateway will not start: delete the rule on that key and start again.
Next: Liam Cordelle to finish verification by 2026-12-15; Justin Young / on-call to confirm gateways run with the new-schema monitoring.
Refs: https://mahifx.slack.com/archives/C0540PPA5ND/p1796127073970159 https://mahifx.slack.com/archives/C06UHTDQ8JF/p1796999371057769

### ops-trial-plans — Alpha OPS limited-time trial plans on alpha cap prop
status: watching · since: 2026-11-30 · last: 2026-11-30
State: No activity since 2026-11-30; downgraded to watching. George (Alpha) told Cameron Hughes on 2026-11-30 that Alpha is setting up limited-time evaluation trial plans, called OPS plans, on alpha cap prop; Cameron Hughes reads it as similar to BrightFunded's trials. No detail yet on flow, routing or config needs.
Next: Watch for routing / config asks for the OPS plans.
Refs: https://mahifx.slack.com/archives/C06UHTDQ8JF/p1796058106036789

### perp-platform-support — Mahi support for Alpha's perp platform buildout
status: watching · since: 2026-11-27 · last: 2026-11-27
State: Andrew Morgan met Dave and George (Alpha) on 2026-11-27 and noted Mahi wants to help support their perp platform buildout. Detail of what was agreed is not in Slack; only the one-line note was posted. Sits alongside the arrears and DX platform threads.
Refs: https://mahifx.slack.com/archives/C06UHTDQ8JF/p1795779679773659

### dash-notif-clear — Dashboard notification history clear to free DB disk
status: watching · since: 2026-12-17 · last: 2026-12-20
State: Change CHG-2612-RH95 (Arun Patel responsible, Cameron Hughes informed) planned to clear dashboard notification history to free DB disk, 2026-12-17 16:00-16:30Z; approved by Liam Cordelle, rescheduled to 2026-12-18 10:00Z, then aborted on 2026-12-20. Reason not visible in Slack; the underlying DB disk pressure may remain.
Next: Arun Patel to say whether it is re-planned.
Refs: https://mahifx.slack.com/archives/C06UHTDQ8JF/p1797518508164429 https://mahifx.slack.com/archives/C06UHTDQ8JF/p1797775803022989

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

### invoices-arrears — ACG Markets and ACG Broker invoices overdue
status: watching · since: 2026-09-08 · last: 2026-12-18
State: On 2026-12-18 David Rapp (ACG Markets) asked in the client channel that future invoices go to the invoicing mailbox because the accounts mailbox is being retired; Cameron Hughes said he will forward it to finance. Payment status since 2026-10-29 is not visible in Slack. As of 2026-10-29 Alpha is still 4 invoices behind; Bonnie Cassidy asked David Cooney to ask George when they will be paid and David said he will message George. Earlier: Alpha futures business hit by Ninja Trader cancelling on a day's notice; challenge sales fell sharply and Alpha goes live with its own broker 21 Sept. George (Alpha) promised arrears cleared by end of September; as of 2026-10-06 Nicole Vivian confirmed 83k and 6k received clearing July, August still overdue, September bill not due until 20 Oct. Outstanding on 2026-10-05 was ACG Markets 249,815 and ACG Broker 19,632 before those payments. Nicole wants to see payments before extending product offering. No Slack activity since 2026-10-29; downgraded to watching.
Next: David Cooney to chase George on payment timing; Cameron Hughes to pass the new invoicing address to finance.
Refs: https://mahifx.slack.com/archives/C06UHTDQ8JF/p1788856330954559 https://mahifx.slack.com/archives/C06UHTDQ8JF/p1793285424733629 https://mahifx.slack.com/archives/C070016ND6X/p1797593127781349

### xmas-skew-reduction — Temporary skew cut on alpha cap prop for Christmas
status: closed · since: 2026-12-24 · last: 2026-12-29 · closed: 2026-12-30
State: William Denny cut skew on the prop pricers for Christmas (2026-12-24, 12 rules in `pricing.adjustmentSignalParameters`, pricers restarted). Cameron Hughes reported the Xmas skew changes reverted on 2026-12-29.
Refs: https://mahifx.slack.com/archives/C06UHTDQ8JF/p1798120906218119 https://mahifx.slack.com/archives/C06UHTDQ8JF/p1798542446951699

### spread-proposal — Business review and tighter-spread proposal for Alpha
status: closed · since: 2026-10-30 · last: 2026-10-30 · closed: 2026-12-30
State: no activity since 2026-10-30; assumed stalled. Proposal (PSM tightening plus DX direct connection, to be proven by a prop challenge sim) never progressed in Slack; revisit only if Andrew Morgan raises it.
Refs: https://mahifx.slack.com/archives/C06UHTDQ8JF/p1793319742085789 https://mahifx.slack.com/archives/C06UHTDQ8JF/p1793320150310079

## Arc
- 2026-06-07 — Compass upgraded to latest version over the weekend
- 2026-07-02 — Restricted Compass operator role created for FastMT
- 2026-08-02 — clientDistributionGateway3 removed (unused)
- 2026-09-08 — Invoice arrears escalated (ACG Markets, ACG Broker)
- 2026-09-21 — Alpha planned go-live with its own broker
- 2026-12-04 — Compass 26.4 upgrade announced to Alpha for the weekend
- 2026-12-11 — Compass 27.1 upgrade announced to Alpha for the weekend
