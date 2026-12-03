---
slug: bright-funded
aliases: [brightfunded]
refs:
  vibepulse: ../VibePulse/.claude/clients/brightfunded.yaml
  billing: ../MahiProduct/data/billing/clients.json
  hosts: ../MahiProduct/data/client-hosts.json
  wiki: ../MahiProduct/wiki/clients/bright-funded.md
channels:
  internal-brightfunded: C084G40JXEE
  mahi-brightfunded: C08473TFD7Z
contacts:
  - {name: "Benjamin Galindo", role: "BrightFunded — primary client contact (product / new programs, payout data)", confidence: low}
  - {name: "Jelle Dijkstra", role: "BrightFunded — co-founder, led commercial renegotiation May 2026"}
  - {name: "Syb Dijkstra", role: "BrightFunded — co-founder, billing / user-count counterpart"}
  - {name: "Mio Knights", role: "BrightFunded — trading-surveillance and pricing requests", confidence: low}
  - {name: "Alfredo", role: "BrightFunded — joined channel 2026-10-07, raised GBPUSD Sunday-open abuse review", confidence: low}
  - {name: "Marcelo", role: "BrightFunded — picks up counterparty / free-account (F1KC) data pulls; surname unconfirmed", confidence: low}
last_catchup: 2026-12-03T08:12:47Z
status: active
retired_at: null
retired_reason: null
---

## Now
Healthy relationship; the live issue is commercial. Mahi proposed a $25k/mo fixed fee (Sep 2026), BF pushed back on 2026-10-06 that Mahi's measured payout reduction is below the proposed bill, and no agreement is visible; at the 2026-11-03 call Mahi showed $70k minimum October payout reduction (3x September) and the 2026-11-06 billing call went badly: Syb will not accept any increase, calls the bill too expensive and cites cheaper rival skew providers (internal summary 2026-11-10; BF counter-figure not yet seen). An NFP review (2026-11-06) found weak LR and skew capture; BF has also turned off LR on their side. Sunday-open GBPUSD pricing was patched three times after a -$21k FI loss on 2026-09-20 (ladder, MWMS, half-tightest-LP floor live 2026-10-09); BF approved each and agreed to discount the PnL. BF is taking perps to a third-party provider. Monthly call cadence; Cameron Hughes is the day-to-day Mahi owner; Susan Cooney (CEO) wants relationship repair; the 2026-11-26 call with Syb went better: he floated alternatives but wants a long-term deal, and the 2026-12-01 monthly call set a final billing call with Syb, Jelle and Benjamin for later this week.

## Streams

### fixed-fee-proposal — Move to a fixed monthly fee
status: open · since: 2026-09-07 · last: 2026-12-02
State: BF currently pays $12k + $1/user (~$15.5-16.2k/mo, trending down; users vs accounts was fought and lost in Dec 2025, billed on distinct counterparty since, with Syb open to renegotiating). After the 2026-09-01 call BF said they were happy to move to a fixed fee and Syb chased on 2026-09-08. Cameron Hughes proposed $25k/mo replacing it, 12-month term, banded on funded volume ($25k up to 10bn then 32/40/48/56/65k); sizing is ~$3,250 per funded bn at $25k vs Fintokei ~$3,700 ($50k) and FundingPips ~$560 ($60k), so $25-30k is "same rate as the network". Andrew Morgan called the first draft too generous: wants a reset toward network fair value (staged if needed), growth triggers (tier steps on active challenges, extra for new asset classes/sims), user definition left settled, and a pre-agreed mandate, floor and walk-away; he accepts ~$25k only with a growth ladder (free accounts counted 10:1) and a client-facing redraft. Cameron Hughes' worry is BF drops the fixed bill if the figure is well above expectation. Call with Syb planned for 2026-09-29 (Dubai week); its outcome is not in Slack. At the 2026-10-06 monthly call BF said the minimum measurable payout reduction is less than the proposed bill; Mahi replied it is only the easy-to-measure part and that the current price is far too cheap. At the 2026-11-03 monthly call Mahi showed October minimum payout reduction of $70k (3x September), which Cameron Hughes notes cuts against BF's earlier argument against bill changes; Syb dropped off before billing was covered. The billing call with Syb happened 2026-11-06: he is not happy to increase the bill. Cameron Hughes' 2026-11-10 summary: BF is not willing to increase at all and thinks the bill is already too expensive (Mahi told them it charges far below other clients, who started on $30k + FI share; $25k fixed is Mahi's preferred option among several). BF is very stringent on active users and constantly questions bills, and Syb reads the increase as Mahi seeing the free accounts, wrongly assuming BF is doing well and wanting a cut. No BF counter-figure is visible in Slack. His reasons: the bill looks high next to their other costs, they have been looking at other skew providers for a while, and he sees the value add as "undeniable" but says other providers will charge less for the same thing (Cameron Hughes presented custom pricing for marketing campaigns, the $70k skew payout cut and sims, which BF says it runs fairly accurately in-house). He values the relationship and wants to make it work. Cameron Hughes is assembling a consolidated doc (including AI growth and what separates Mahi from a competitor, Boltzmann) and expects BF to risk a switch only if an apples-for-apples comparison shows much lower cost. On 2026-11-12 Susan Cooney (CEO) flagged the "leechy" reading as needing relationship repair and feared losing BF without a senior second on the calls. Cameron Hughes replied BF is still discussing the proposal internally and will likely return a middle figure or say no; he noted BF counts server cost in its mental bill and sees him as the messenger for bill increases. His case: per funded billion BF pays ~30% less than other prop clients, started on $30k and was told the price would be revisited, while free accounts were only a billing headache. Will Carter reads Syb as a negotiator who wants the cheapest deal in the network (BF never left pilot commercials), wants competitor benchmarks plus Andrew's research pipeline shown, will join the next call, and suggested Cameron Hughes sound out Mio informally. Susan cited Centroid hiring developers to undercut pricing. On 2026-11-13 Cameron Hughes posted an internal doc and a call sheet for the follow-up call. On 2026-11-16 Will Carter said Cameron Hughes is on holiday this week and a call with Syb to review status and future plans is booked for next week. On 2026-11-26 Will reported on the call with Syb: Syb floated alternative providers, Will argued quality would drop and BF would be paying separate invoices for LP, bridge and analytics instead of one supplier; Will reminded him the initial offer was $30k + 10% FI and the per-user fee was to get BF off the ground. Syb wants a long-term deal locked in; Will expects the process to be drawn out until both sides reach a number but does not think BF will go elsewhere. Gemini notes await approval from Syb's side. Agreed a follow-up call next week, after Syb speaks to his brother, to demo the research pipeline and further value-adds (Will told him the ROI is very strong). Will also flagged a UI gap (prop value-adds do not yet show in the UI) and that Andrew's multi-region upsell point belongs in the final presentation. On the 2026-12-01 monthly call (Gemini notes in-channel) Cameron Hughes reported raw value add of $840k and direct payout reductions of $30k (skew $17k, LR $13k), and BF agreed to a call later this week to finalise the long-term billing changes; Syb asked that Jelle and Benjamin join. On 2026-12-02 Cameron Hughes built the November value-add microsite from Will Carter's report ($839.2k on $65.48bn, $12.82/M: pricing $481.3k, liquidity reduction $358.0k) and is holding it until the fee is settled.
Next: final billing call with Syb, Jelle and Benjamin later this week (week of 2026-12-01); Cameron Hughes to release the November microsite once the fee is settled; BF to return a figure; Mahi to settle the growth metric and bands, include the multi-region upsell, and close the UI gap for prop value-adds.
Refs: https://mahifx.slack.com/archives/C084G40JXEE/p1788788372257979 https://mahifx.slack.com/archives/C084G40JXEE/p1791282278979729 https://mahifx.slack.com/archives/C084G40JXEE/p1795696414349979 https://mahifx.slack.com/archives/C084G40JXEE/p1796209406275009


### weekend-gold-doc — Weekend gold trading doc
status: open · since: 2026-12-02 · last: 2026-12-02
State: Cameron Hughes raised weekend gold trading on the 2026-12-01 monthly call; BF found it exciting but may not need it given the perps setup they are building elsewhere. He posted the doc to BF (Jelle, Syb) on 2026-12-02.
Next: BF to respond on whether they want weekend gold.
Refs: https://mahifx.slack.com/archives/C084G40JXEE/p1796223381773529 https://mahifx.slack.com/archives/C08473TFD7Z/p1796224718047969


### nfp-optimisation — Weak LR and skew capture on NFP
status: open · since: 2026-11-06 · last: 2026-11-06
State: Will Carter's review of the 2026-11-06 NFP release (13:30-13:33 UTC vs the hour before) found BF barely moved while other clients made real money on the same engine. Corrected figures: LR $667 on $74M (~$9/M), and gold LR went backwards (Q1 ~$0.6/M vs ~$3/M the hour before); skew net -$237 (-$3/M), with Q1_FX negative and F_FX slightly positive. He reads skew sizing on the Q and F books as too timid for event flow, and the tight spreads (see pfm-ranking) as a cause. His initial PSM alarm was retracted: the USDJPY counter accrues in yen, so PSM was small but real (~$0.6k). Cameron Hughes added that BF has turned off LR on their side to optimise client experience.
Next: owner needed (unassigned): find why gold LR did not respond (bucket sizing / caps) via /lr-health-check, and sim stronger or adaptive skew on the release before changing config; LR being off BF-side may change the first.
Refs: https://mahifx.slack.com/archives/C084G40JXEE/p1793977310998809 https://mahifx.slack.com/archives/C084G40JXEE/p1793980106246579 https://mahifx.slack.com/archives/C084G40JXEE/p1793981197713629


### payout-reduction — Monthly payout data and value-add report
status: open · since: 2026-07-07 · last: 2026-12-01
State: Each month BF sends the funded-payout spreadsheet and Cameron Hughes returns payout-reduction estimates inside the monthly report or microsite. August data came 2026-09-01 (estimates added the same day); September data came 2026-10-06 ahead of the monthly call and the report went out after it. October data came 2026-11-03 from Benjamin ahead of the monthly call (Mahi asked that morning); the report was sent after the call with October minimum payout reduction at $70k, 3x last month, and Mahi discussed pricing tailored to funded flow. November payouts came 2026-12-01 (Cameron Hughes asked that morning; Benjamin sent the spreadsheet within minutes) and the November report was shared after that day's monthly call. BF's reaction to the size of the reduction is tracked under fixed-fee-proposal.
Next: BF sends December payouts around the first week of January; Cameron Hughes asks ahead of the call.
Refs: https://mahifx.slack.com/archives/C08473TFD7Z/p1783419861147459 https://mahifx.slack.com/archives/C08473TFD7Z/p1788260805308349 https://mahifx.slack.com/archives/C08473TFD7Z/p1793704499567789 https://mahifx.slack.com/archives/C08473TFD7Z/p1796131810397509


### sunday-open-gbpusd — GBPUSD Sunday-open arbing and spread fixes
status: watching · since: 2026-09-21 · last: 2026-10-09
State: On 2026-09-20 counterparty 1008081 (small volumes before, then ~$300M arb volume) hit GBPUSD two-way with IoC limits for ~35 min after the open and ended flat in profit (-$21k FI loss); the classifier missed it (positive inception yield) so it was whitelisted as an arber. Reference feeds were 15+ pips wide and disagreeing while Mahi quoted 0.1 pip. Fixes: SINGAPORE_MONDAY ladder widened (GBPUSD 4 pips, EURUSD 1, USDJPY 2; Mio approved 2026-09-23), then MWMS prioritised over ROLL/TWILIGHT/SNGMON and relaxed in liquid hours (backtested). BF (Mio, Alfredo) raised it again on 2026-10-07; Cameron Hughes showed prices were not stale, but the same trader also hit after 22:00 on 27 Sep and 4 Oct when the front reverts to 0.1 pip (2M clips swept the book at 1-1.6 pips). BF agreed to discount the PnL, approved a floor of half the tightest LP on GBPUSD (Sunday open 0.5-1 pip at the top), live 2026-10-09, Alfredo thanked. Isaac Dann also said Mahi will review spread benchmarking.
Next: BF to flag any recurrence; Mahi to watch the next few Sunday opens for regressions and PFM rank impact; Isaac Dann's spread-benchmarking review has no owner or date.
Refs: https://mahifx.slack.com/archives/C084G40JXEE/p1789964773380629 https://mahifx.slack.com/archives/C08473TFD7Z/p1791366009839959 https://mahifx.slack.com/archives/C08473TFD7Z/p1791389174262399 https://mahifx.slack.com/archives/C08473TFD7Z/p1791554147761909


### sol-ref-selector — SOLUSD pricing freeze on Binance reconnect
status: watching · since: 2026-10-07 · last: 2026-10-07
State: SOLUSD went indicative on CLIENT_PRICE_LDN 2026-10-03 until a pricer bounce 6 Oct: Binance is pulled by the latency filter after each websocket reconnect (~48h) and never returns, and OKX (the other source) dropped out 30 Sep. Change switched referencePriceMarketSelectors from BINANCE|OKX to BINANCE|MATCH_TRADE; Cameron Hughes approved and reported "change done" on 2026-10-07 (pricer restarts, ZD #23601). The underlying Binance triggerTime/latency-filter bug is not fixed: after a reconnect SOL prices off Match alone until the next restart.
Next: Confirm SOLUSD stays firm through Binance reconnects; revert selector and bounce pricers if SOL is indicative or the mid is off Binance/Match; ZD #23601 tracks the filter bug.
Refs: https://mahifx.slack.com/archives/C084G40JXEE/p1791338442138609 https://mahifx.slack.com/archives/C084G40JXEE/p1791386487483589


### pfm-ranking — Prop Firm Match spread ranking
status: watching · since: 2026-05-26 · last: 2026-10-06
State: Downgraded to watching: quiet since 2026-10-06 (34d). BF's position in the Prop Firm Match spread table drives how tight Mahi quotes (the reason GBPUSD sits at 0.1 pip most hours). On 2026-10-01 Cameron Hughes noted BF was less often at the top, reduced MWMS and changed widening signal parameters, then reported "back to the top". Will Carter asked about payout impact; Cameron Hughes said skew and LR counter it well and BF checks the table often and wants to be at the top. On 2026-10-06 he flagged that the PFM spreads table looked broken. Tight quoting is a standing trade-off against Sunday-open and other arb exposure.
Next: none beyond monitoring; tight quoting is now also implicated in weak NFP capture (nfp-optimisation).
Refs: https://mahifx.slack.com/archives/C08473TFD7Z/p1779793894044729 https://mahifx.slack.com/archives/C084G40JXEE/p1790867729276549 https://mahifx.slack.com/archives/C084G40JXEE/p1791300507287019


### free-account-billing — Excluding free F1KC accounts from billing
status: watching · since: 2026-06-01 · last: 2026-10-05
State: Downgraded to watching: quiet since 2026-10-05, awaiting the monthly list. Free $1k Challenge (F1KC) accounts inflate the active-user count, so each month BF supplies a list of counterparties that only traded free accounts and Mahi excludes them. July came out 3,845 billable (of 32,887 raw), BF agreed on 2026-08-28; August 3,996 (of 51,695; BF's list arrived a week past period end after chasing, via Mio, Syb then Marcelo, and the bill went out at 3,996 on 2026-09-08); September 4,196 (of 35,985), BF confirmed 2026-10-05 and Cameron Hughes forwarded to finance. The count depends on BF's monthly list each time; the fixed-fee proposal is meant to remove that dependency.
Next: Syb to send October users data (promised on the 2026-11-03 call); closes if the fixed fee lands.
Refs: https://mahifx.slack.com/archives/C08473TFD7Z/p1780330801690039 https://mahifx.slack.com/archives/C08473TFD7Z/p1787911173849309 https://mahifx.slack.com/archives/C08473TFD7Z/p1788341931661869 https://mahifx.slack.com/archives/C08473TFD7Z/p1791214982915359


## Arc
- 2026-04-14 — New BF program launched using Mahi prop-sim pricing; pass rates tracked sim expectations
- 2026-05 — Commercial renegotiation led by Jelle Dijkstra; BF founders attended Mahi anniversary party
- 2026-06-10 — Futures prop sims delivered (Express / Standard plans)
- 2026-07-18 — Compass upgrade completed in a Saturday maintenance window
- 2026-08-04 — Call cadence moved from bi-weekly to monthly; BF announced Instant Funding Challenge plan and free $1k accounts
- 2026-08-28 — July billable users agreed at 3,845 after excluding free F1KC accounts
- 2026-09-14 — $25k/mo fixed-fee proposal drafted and reviewed internally
- 2026-09-20 — -$21k GBPUSD FI loss at Sunday open; fixes rolled out through 2026-10-09
