---
slug: fintokei
aliases: []
refs:
  vibepulse: ../VibePulse/.claude/clients/fintokei.yaml
  billing: ../MahiProduct/data/billing/clients.json     # entry: fintokei
  hosts: ../MahiProduct/data/client-hosts.json          # entry: fintokei
  wiki: ../MahiProduct/wiki/clients/fintokei.md
channels:
  internal-fintokei: C08R694QVNX
  mahi-fintokei: C08QWKFARDL
contacts:
  - {name: "Paulina Cajkova (Pau)", role: "Fintokei/Purple Technology ops; account requests, order queries"}
  - {name: "Jan Becan", role: "Fintokei/Purple Technology; MT4/MT5 server and bridge changes"}
  - {name: "Adam Foltyn", role: "Fintokei/Purple Technology; pricing and MT5 gateway issues"}
  - {name: "Lukas Sedlacek", role: "Fintokei/Purple Technology risk; suspicious-client reviews"}
  - {name: "Kristof Heger", role: "Fintokei/Purple Technology; order-fill queries"}
  - {name: "Roman Komurka", role: "Fintokei/Purple Technology; pricing/skew opinions", confidence: low}
last_catchup: 2026-12-08T08:11:49Z
status: active
---

## Now
Reduced-spread LS model signed off; z symbols still showed old pricing 2026-11-10 after the first EOD switch (missed config step), second restart promised at 2026-11-10 EOD as Fintokei clients expect it from midnight. MT5 gateway on the main server stopped 2026-10-23 08:33 UTC (no logs, auto-restart now on; fixed MT4/MT5 build sent, deploy pending). LD-environment networking incident on 2026-10-16 (fleet-wide, hosting provider investigating) hit Fintokei connectivity; Liam reported signs of recovery at 10:46 UTC, no RCA or all-clear seen. Live on Compass 26.4 since the 2026-10-11 weekend restart. Mahi is fighting two pricing-skew problems: arbitrageurs exploiting skew flicker (GBPJPY, XBT) and XAU FI performance collapsing from 2026-10-12. Fintokei wants orders to survive LP feed gaps (TTL / last-price execution); Mahi is offering normalisation instead. New MT4 servers now live for z-symbol pricing (2026-11-11); z execution on MT4 pending Fintokei confirming groups. New batch of 63 MT4R/MT5 accounts requested 2026-11-04, change CHG-2611-6248 pending approval.

## Streams

### compass-26-4-upgrade — Compass 26.3 to 26.4 and related deploys
status: open · since: 2026-10-08 · last: 2026-12-05
State: 26.4 went live at the 2026-10-11 weekend restart; known pricing change: fintokei sets neither adjustmentSignalParametersForWidening nor ForTightening, so prices widen/tighten one increment on PSM-W/PSM-T signals (Liam let it go on). No post-upgrade issues were reported in Slack. A further Compass 26.4 release (CHG-2612-FH05, Leonardo Borsi responsible, Kate informed) was approved by Liam on 2026-12-04, staged for the 2026-12-04 to 12-06 window and applied at the weekend restart; Leonardo told Fintokei on 2026-12-04 and Mahi monitors the open. Status 2026-12-05 04:05Z: implemented, verifying, 8 of 8 checks pending.
Next: Leonardo to complete verification by 2026-12-10; ask Kate whether Zendesk 23102 (BMSL timezone overrides, needs release/26.3+) is unblocked.
Refs: https://mahifx.slack.com/archives/C08R694QVNX/p1791483333881419 https://mahifx.slack.com/archives/C08R694QVNX/p1796400239135909 https://mahifx.slack.com/archives/C08QWKFARDL/p1796400611757949 https://mahifx.slack.com/archives/C08R694QVNX/p1796443556759279?thread_ts=1796400239.135909

### nfp-value-add-moment — NFP 2026-12-04 pricing value-add read (internal)
status: open · since: 2026-12-04 · last: 2026-12-04
State: Will Carter's /value-add-moments run for the 2026-12-04 13:30 UTC NFP print found Mahi levers earned more through the release than in the baseline hour (LR $7/M vs $1/M, billing-counter skew $21/M vs $6/M, net $29/M vs $7/M). Not client-ready: 9% of release fills are flagged off-market and the price-path and execution check is outstanding; the skew figure has no Compass proof view over a 3-minute window (UI gap).
Next: Kate (named lead) to run the price-path/execution check, then hand to /client-highlights.
Refs: https://mahifx.slack.com/archives/C08R694QVNX/p1796395245126059

### usdkrw-symbol — Fintokei adding USD/KRW
status: open · since: 2026-11-25 · last: 2026-11-25
State: Pau said Fintokei is adding USD/KRW and asked whether Mahi supports it. Kate said it is straightforward; Pau is setting up LP pricing, expected after the 2026-11-25 EOD restart. Kate will request an EOD restart to send a market data request for USDKRW and continue setup on 2026-11-26 once pricing is flowing.
Next: Pau to confirm when LP pricing is ready; Kate to finish setup.
Refs: https://mahifx.slack.com/archives/C08QWKFARDL/p1795603512631169 https://mahifx.slack.com/archives/C08QWKFARDL/p1795603925525589

### account-requests — new trading account batches (Sep, Nov)
status: open · since: 2026-09-24 · last: 2026-11-25
State: September batch: Cameron Hughes added 27 accounts (cTrader/MT4/MT5) plus FIX connections and execution rules on LDN on 2026-09-24; completion was never seen confirmed to Pau. On 2026-11-04 Pau sent a new spreadsheet of trading accounts (Nov 2026) and Kate Stagg agreed to set them up. An internal change, CHG-2611-6248, covers 63 new MT4R/MT5 accounts with a Synapse gateway restart on 2026-11-04 21:00-22:15Z, awaiting approval with NZ support to be named responsible. On 2026-11-25 Jan Becan sent another spreadsheet asking for new trading accounts in Compass; Isaac Dann agreed, later said the config is actioned and takes effect after the 22:00-22:05 UTC EOD restart of the MT4 and MT5 FIX gateways (one disconnect per session).
Next: Mahi to create the accounts in the change window and confirm to Pau; Mahi to create the 2026-11-25 batch and confirm to Jan.
Refs: https://mahifx.slack.com/archives/C08QWKFARDL/p1790244899556639 https://mahifx.slack.com/archives/C08QWKFARDL/p1793800767835639 https://mahifx.slack.com/archives/C08QWKFARDL/p1795612163728599 https://mahifx.slack.com/archives/C08QWKFARDL/p1795615890098669

### mt4-server-clone — Fintokei new MT4 server needs copy of feeder and bridge
status: open · since: 2026-10-12 · last: 2026-11-11
State: Jan Becan said (2026-10-12) Fintokei was deploying a new MT4 server as a copy of the existing one and wanted exact copies of the feeder and bridge with all settings; Rory King replied "we'll review and let you know". By 2026-11-11 the new MT4 servers exist and Kate says z-symbol pricing can be subscribed on them. Execution on z symbols on the MT4 servers is not live yet; Kate asked which groups will trade. Adam said he would check the z-symbol connection on MT4 on 2026-11-12.
Next: Fintokei (Adam) to check z pricing on MT4 and confirm which groups will trade; Mahi (Kate) to enable z execution afterwards.
Refs: https://mahifx.slack.com/archives/C08QWKFARDL/p1791806622473929 https://mahifx.slack.com/archives/C08QWKFARDL/p1794397644835969

### ls-reduced-spread — reduced-spread set-up on the LS model (_t symbols)
status: open · since: 2026-11-06 · last: 2026-11-10
State: Kate built Fintokei's requested reduced-spread set-up on the LS model (pricerLS1/2), streaming on _t symbols for review. Spec: reduced spreads all day except 17:00-18:00 New York, weekend unchanged, double depth on zero-spread pairs (100k top of book), XAUUSD depth x2.5 (50 oz top of book), JP225 and BTCUSD as on LSB. Fintokei signed off; change CHG-2611-SMV9 (z symbols from LSB to LS model, 2026-11-09 22:00Z, approved, taken by Nathan Burch) was applied at EOD, but on 2026-11-10 Adam still saw old pricing on z symbols. Nathan found a forgotten config step, now corrected, needing another process restart (3-5 min downtime). Adam asked for it at 2026-11-10 EOD since Fintokei told its clients the change takes effect from that midnight; Rory confirmed. Cause of the persisting old pricing is still being checked.
Next: Mahi (Rory/Nathan) to restart at 2026-11-10 EOD and confirm z symbols on the LS model to Adam.
Refs: https://mahifx.slack.com/archives/C08R694QVNX/p1793960803618309 https://mahifx.slack.com/archives/C08R694QVNX/p1794241704682899 https://mahifx.slack.com/archives/C08QWKFARDL/p1794291652048219

### mt5-gateway-outage — MT5 execution bridge stopped on Fintokei main server
status: watching · since: 2026-10-23 · last: 2026-10-23
State: The Mahi MT5 gateway service on Fintokei's main MT5 server stopped at 08:33 UTC on 2026-10-23 with no logging before or after (last line 08:33:31, next 08:52:56 on restart); Kristof Heger asked for enhanced logging. Maten Rehimi confirmed the service was down, no MT5 EB deploy had gone to Fintokei recently, and no enhanced logging exists (INFO/DEBUG already on). Bridge had been consolidated from primary+backup services into one service, so both went down together. Fintokei switched the service to auto-restart on failure; Maten sent a fixed build for both MT4/MT5 for deployment as soon as this weekend. Isaac wants a fuller picture before going back to the client.
Next: (downgraded to watching 2026-11-26, no activity in 34d) Fintokei to deploy fixed MT4/MT5 build; Mahi (Maten/Isaac) to report root cause back to Fintokei.
Refs: https://mahifx.slack.com/archives/C08QWKFARDL/p1792746330157459 https://mahifx.slack.com/archives/C08R694QVNX/p1792771293748419?thread_ts=1792746534.345579

### xau-fi-skew-perf — XAU FI performance drop, skew rule changes
status: watching · since: 2026-10-15 · last: 2026-10-15
State: Shyam flagged poor XAU FI this week; Kate found the price signal stopped performing from Monday 2026-10-12 (funded XAU skew ~$0.4/M vs $6.6/M the week before, both LS books negative). XAUUSD skew rule moved back to harmonics (as before 2026-10-06) and a new XAUUSD rule on the LSB model with a 5-pip ceiling (was 20). Backtests of price/harmonics/IFM/IFMS on main and LSB models are running.
Next: Kate to post backtest results in #internal-fintokei (none seen since 2026-10-15); downgraded to watching 2026-11-16, no activity in 32d.
Refs: https://mahifx.slack.com/archives/C08R694QVNX/p1792040613876479 https://mahifx.slack.com/archives/C08R694QVNX/p1792061221645329?thread_ts=1792040613.876479

### ld-network-incident — fleet-wide LD networking incident, 2026-10-16
status: watching · since: 2026-10-16 · last: 2026-10-16
State: Liam Cordelle announced a networking incident in the LD environment on 2026-10-16 (~09:31 UTC), advising clients with a failover to switch to it. Adam Foltyn asked which connections were affected and whether it was isolated to Fintokei; Liam said it is fleet-wide, all LD clients affected to some extent, with the hosting provider investigating. At ~10:46 UTC Liam reported signs of recovery. No all-clear, root cause or Fintokei-specific impact summary posted yet.
Next: Mahi (Liam) to post all-clear, RCA and Fintokei-specific details.
Refs: https://mahifx.slack.com/archives/C08QWKFARDL/p1792143076144139 https://mahifx.slack.com/archives/C08QWKFARDL/p1792147616452629

### skew-arb-defence — arbitrageurs exploiting skew flicker (GBPJPY, XBT)
status: watching · since: 2026-09-30 · last: 2026-11-10
State: XBT FI PnL drops on 2026-09-30 came from oversized skew (LSB $5 wide pushed to $17+); Shyam cut floor 500 to 10 and ceiling 2000 to 500 pips on IFMS and harmonic. Fintokei risk (Lukas) reported accounts 6103016 and 6104366 farming GBPJPYz flicker; William Denny confirmed an arber had influenced the neuron signal, switched GBPJPY neuron to harmonics (2026-10-01) and is reducing arber influence on signals. Arbers were auto-classified but stayed on the skewed internal price because executing them on the continuity pool adds slippage; Lukas first asked for both accounts to go to the pool, then he and Roman Komurka agreed (2026-10-02) to try the signal change plus monitoring first. The XBT arber got a fresh tag on each challenge stage (accounts 6094087, 6098579, 6099739; tags do not carry over), so Shyam whitelisted 6099739 as an arber for Funded LS Clients. Andrew Morgan says arb detection/defence should be per instrument; his follow-up fed this into /skew-health-check (adaptive switching over signals by recent skew PnL) and a research backlog item, with no live change or backtest launched. On 2026-11-10 William bounced the signal process and pricer1/2, pricerLS1/2 and pricerLSB1/2 to pick up arbClassificationMultiplier:0 on the FM signals, so arb-classified counterparties no longer influence skew.
Next: William to monitor skew PnL and verify arbing is reduced (continuity-pool execution is the fallback if not); William asked for per-trade skew amount to be persisted to yield profiles (no answer seen).
Refs: https://mahifx.slack.com/archives/C08R694QVNX/p1790733359556629 https://mahifx.slack.com/archives/C08QWKFARDL/p1790856065770089 https://mahifx.slack.com/archives/C08QWKFARDL/p1790941538452089?thread_ts=1790856065.770089 https://mahifx.slack.com/archives/C08R694QVNX/p1794321059393199

### no-price-cancels — orders cancelled when LP feed drops; TTL and SL/TP stuck in MT5
status: closed · since: 2026-09-07 · last: 2026-10-02 · closed: 2026-12-02
State: Triggered orders with no published price are rejected immediately (no TTL parameter exists); on 2026-09-07 the XAUUSD cancel happened because the Fintokei feed and all other LPs dropped together. Pau said TTL would be welcome (used in other engines) and Kate promised updates after internal discussion (none seen); Fintokei also asked on 2026-09-21 for execution on the last available price. Daria declined last-price execution (risk of stale fills when the feed is indicative) and offered to back the feed with other firm feeds. 2026-09-25 USOILp close was cancelled because Fintokei's LP feed stopped at 20:59:30. Adam also reports SL/TP orders rejected for stale price in Compass end up stuck in MT5 (gateway not passing rejection) and wants the tech team to investigate; he has no order IDs because they delete the orders, and will send logs next time. Kate (2026-10-02) will look into what she can without IDs.
No activity since 2026-10-02; assumed resolved.
Refs: https://mahifx.slack.com/archives/C08QWKFARDL/p1788776409327359 https://mahifx.slack.com/archives/C08QWKFARDL/p1789980122311229 https://mahifx.slack.com/archives/C08QWKFARDL/p1790603545212809 https://mahifx.slack.com/archives/C08QWKFARDL/p1790930827758139?thread_ts=1790846280.783699

### cfd-normalisation — Kate proposes second-LP normalisation for CFD pricing
status: closed · since: 2026-09-28 · last: 2026-10-01 · closed: 2026-12-02
State: CFD pricing is built from a single LP feed with no second source, so a feed drop blanks the book. Kate proposed normalisation (align a second LP onto the primary) and optional config to force the model indicative at the 20:59:30 weekly stop; offered a call or setup on the beta model first. Adam (2026-10-01) replied they will think about it but want the stuck SL/TP issue (no-price-cancels) addressed first; no decision on call / beta trial.
No activity since 2026-10-01; assumed resolved.
Refs: https://mahifx.slack.com/archives/C08QWKFARDL/p1790605312090849 https://mahifx.slack.com/archives/C08QWKFARDL/p1790846139509429?thread_ts=1790605312.090849

## Arc
- 2025-07 — Beeks admin server NIC outages, NICs replaced; resolved mid-July
- 2025-09-02 — Crypto addendum fully executed
- 2025-11-24 — Weekly FI PnL snapshots start in #mahi-fintokei (~$310-313k/week)
- 2026-05-25 — MT4 bridge rejection incident; root cause MTB-391 reserveUUID leak (RCA 2026-05-26)
- 2026-07-12 — New LSB pricing model live on z-suffix symbols at Sunday open
- 2026-08-26 — Zero-spread misconfiguration on all z FX symbols found and fixed
- 2026-10-11 — Compass 26.4 live at weekend restart
- 2026-10-16 — Fleet-wide LD networking incident affects Fintokei connectivity; recovering by midday
