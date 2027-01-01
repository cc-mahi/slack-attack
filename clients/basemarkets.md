---
slug: basemarkets
aliases: []
refs:
  vibepulse: ../VibePulse/.claude/clients/basemarkets.yaml
  billing: ../MahiProduct/data/billing/clients.json     # entry: basemarkets
  hosts: ../MahiProduct/data/client-hosts.json          # entry: basemarkets
  wiki: ../MahiProduct/wiki/clients/base-markets.md
channels:
  internal-base-markets: C09D05EPCTV
  mahi-base-markets: C09D8V41JAG
contacts:
  - {name: "Alex Kolpokchi", role: "Base Markets CEO; primary client contact (algo / flow, Tegis relay)", confidence: low}
  - {name: "Kate B", role: "Base Markets - client contact (A book hedger, LMAX/Scope accounts, group codes)", confidence: low}
  - {name: "Aytugan Khafizov", role: "FastMT/Tegis - integration contact (Centroid setup, TEM config)", confidence: low}
  - {name: "Anatoly", role: "Base Markets / Tegis - sign-off contact for TEM switch", confidence: low}
last_catchup: 2027-01-01T08:13:24Z
status: active
---

## Now
On 30-31 Dec LMAX threatened to worsen execution on one counterparty's aggressive XAUUSD flow; Daria Horton slowed hedging to half speed, then raised it again on 31 Dec (about 40 oz/sec); that tag's classification is limited to the A book. The trader is away until 4 Jan; A book lost $12.1k on 31 Dec, cause not found. On 28 Dec the same counterparty's XAUUSD sweeps ($424M) made CLIENTS_NET about $158k with VaR near $1.0M; XAUUSD LP NOP limits were corrected from ounces to USD and Scope's margin cap raised. Tegis (Base's main flow) is paused for algo testing until about January (hybridHedgerC1 off, removed from hiera); it will take only a FIX 4.4 price feed from Mahi and trade via MT5's API. Kate Stagg paused hybridHedger1 on 2026-12-18 to align LP positions before setting maximumMarketPosition config. XPDUSD is indicative with no feed after Starprime removed it; XPTUSD falls back to the continuity pool. The November value-add report is overdue; HBARUSD pricing and the XAGUSD 50oz SCOPE step are in progress.

## Streams

### lmax-xau-hedge-speed — LMAX objects to aggressive XAUUSD hedge flow; hedger slowed
status: open · since: 2026-12-30 · last: 2026-12-31
State: On 2026-12-30 Alex (Base) relayed that LMAX wanted to thin the feed Base sends it because one client opens 100-150 lots of gold in 5-10 clips and closes in one go, and asked for a way to limit client impact. BaseMarkets_200493 (also hedger tag BaseMarkets_110071) holds a B-book broker classification: about 200M via that versus 2B via A, and over half of last week's hedger flow, 70% of the flow to LMAX, went through XAU.DYNAMIC-BROKER-FASTERx200%. Will Carter called Alex (VaR of 500k hedged in about 2s vs a typical 30s) and slowed the hedger; by 2026-12-31 Daria Horton had restricted classifications to the A book, put LMAX back in its previous rules, set wave stand-down to 500ms, halved all hedging rule speeds, added a standard fast hedge rule, and left greedy orders on with shorten-on-surplus off. Her view: P&L is large enough to cede some to LPs as reval, ideally, or spread with a separate defensive feed. Will to speak to Alex again; Q1 review agreed. On 2026-12-31 Will Carter framed the counterparty as whale retail with LR P&L near $40/M and flow onside to a minute; the trader timed trades well and was underwater between 10 and 30s, and Will told Kate (Base) Mahi has time to work risk to LMAX without smashing them, and that Kate Stagg capped slippage at $30/M via counterparty LR settings. A separate LMAX sub-account to split flow is being considered. Alex relayed the trader is on a break until Mon 4 Jan. At 20:36 UTC Daria found clearing at about 20 oz/sec, a big cut, and set dynamic order speed scaling back to 1.0 (about 40 oz/sec, still slower than before). NZ daily: A book lost $12.1k on 31 Dec at $164M volume (usual $11M), cause not found.
Next: Kate Stagg to find the cause of the 31 Dec A book loss; Will Carter to tell Kate (Base) hedging is faster again and chase LMAX feedback via Base; watch VaR and P&L swings when the trader returns 4 Jan; decide whether to turn greedy orders off for VaR clearance rules only.
Refs: https://mahifx.slack.com/archives/C09D05EPCTV/p1798654366427499 https://mahifx.slack.com/archives/C09D05EPCTV/p1798749415990319

### xau-sweep-1228 — 28 Dec XAUUSD sweeps: CLIENTS_NET +$158k, VaR spike
status: open · since: 2026-12-28 · last: 2026-12-28
State: Daria Horton reported CLIENTS_NET made about $158k on XAUUSD 09:00-21:00 UTC on 28 Dec (normally under $4k). One counterparty, BaseMarkets_200493, traded $424M (94% of client volume; prior best day $80M), paying about $219/M and losing about $245k. About half was six 8,000-10,000 oz sweeps at about $334/M; fills matched published VWAP, tighter than LMAX_2 and 26 Degrees but 6-9% wider than SCOPE_B (20-24% wider on the two around 13:30). VaR hit about $1.0M at 13:30 UTC on a roughly 14,000 oz long; most of the $67k reval gain came from that position and could as easily have been a loss. Daria then asked Kate Stagg whether excluding CLIENTS_LDN from the FI optimisation parties is intentional.
Next: Kate Stagg to answer the FI optimisation parties question.
Refs: https://mahifx.slack.com/archives/C09D05EPCTV/p1798496299980639 https://mahifx.slack.com/archives/C09D05EPCTV/p1798499446739369

### xau-hedge-limits-1228 — XAUUSD LP NOP limits entered in ounces; 26 Degrees 1dp; Scope margin cap
status: open · since: 2026-12-28 · last: 2026-12-28
State: Kate (Base) said XAUUSD NOPs added the previous fortnight were breached on 26 Degrees. Isaac Dann found the limits had been entered as ounce quantities, not USD; corrected on 2026-12-28 to 10M (26 Degrees), 20M (LMAX), 100M (Scope), confirmed by Kate, hedger bounced. Kate also relayed that 26 Degrees only accepts 1dp quantity (the earlier 26degrees-xau-qty suspicion), so Isaac changed quantity precision and bounced the hedger; limit IOCs missing a price are expected cost-saving cancels. Scope then rejected XAUUSD hedges on a margin check at about $15M (4,177 oz) despite a $100M limit; Kate raised it with Scope and reported it fixed.
Next: Isaac Dann to verify Scope accepts larger XAUUSD hedges next time risk hits the book.
Refs: https://mahifx.slack.com/archives/C09D8V41JAG/p1798456236084429 https://mahifx.slack.com/archives/C09D8V41JAG/p1798467307687369

### pm-indicative-pricing — XPTUSD/XPDUSD indicative after Starprime removed them
status: open · since: 2026-12-21 · last: 2026-12-21
State: Daria Horton explained 2026-12-21 that XPTUSD and XPDUSD show indicative because they price only from KAMA_RETAIL at Starprime, which removed both. XPTUSD now prices MAHI_LP via the continuity pool; XPDUSD has no feeds in this env, so no quick fix.
Next: Mahi to decide a feed source for XPDUSD.
Refs: https://mahifx.slack.com/archives/C09D05EPCTV/p1797816660848759

### lp-position-align — LP positions uploaded to Compass ahead of maximumMarketPosition config
status: open · since: 2026-12-18 · last: 2026-12-18
State: Kate Stagg turned hybridHedger1 off on 2026-12-18 to upload LP positions so Compass aligns with the LPs before setting up maximumMarketPosition config. Continues the long-running pattern of Compass positions drifting from LPs after manual hedges (earlier A book netting, off-system LMAX_2 fills). No confirmation seen that the hedger is back on.
Next: Mahi (Kate Stagg) to finish the upload, set maximumMarketPosition config and turn the hedger back on.
Refs: https://mahifx.slack.com/archives/C09D05EPCTV/p1797615421904649

### valueadd-report-nov — November 2026 value-add report overdue
status: open · since: 2026-12-18 · last: 2026-12-18
State: Automated sweep flagged 2026-12-18 that the November value-add report (due 7 Dec) has not been sent to Base's senior contacts; William Denny is asked to send it or record it with /report-sent.
Next: William Denny to send and log it.
Refs: https://mahifx.slack.com/archives/C09D05EPCTV/p1797577683929459

### xagusd-scope-step — XAGUSD hedging rejects from SCOPE; 50oz step added
status: open · since: 2026-12-11 · last: 2026-12-11
State: Shyam Hari saw XAGUSD hedging rejects from Scope (25oz IoCs, not a 50oz increment; PagerDuty incident) and added a 50oz step for XAGUSD on SCOPE_B under CHG-2612-SJJM on 2026-12-11. Same shape as the 1dp quantity-precision issue in 26degrees-xau-qty.
Refs: https://mahifx.slack.com/archives/C09D05EPCTV/p1796951204124679

### group-additions-1019 — Base requests for new A/B book MT groups in Compass config
status: open · since: 2026-10-19 · last: 2026-12-09
State: Recurring request type. On 2026-10-19 Kate (Base) asked for three A book and four B book USD MT groups, done the same day. On 2026-10-21 she asked for two more A book groups and one B book group; no Mahi reply seen. On 2026-11-26 she asked for two more B book and two more A book groups; Shyam Hari acknowledged. On 2026-12-09 she asked for real\USD-MU-SD-NAS-S and Shyam Hari added it under the A book the same morning. Whether the 10-21 and 11-26 groups were added is unconfirmed.
Next: Mahi (Shyam Hari / Kate Stagg) to confirm the 10-21 and 11-26 groups exist.
Refs: https://mahifx.slack.com/archives/C09D8V41JAG/p1792404682249699 https://mahifx.slack.com/archives/C09D8V41JAG/p1796797865651879

### hbarusd-pricing — Base added HBARUSD; Mahi enabling pricing
status: open · since: 2026-12-03 · last: 2026-12-03
State: Kate (Base) added HBARUSD to Base's platform on 2026-12-03 and asked for pricing. Nathan Burch found no HBARUSD pricing from any LP; Kate said Scope_B price it. Daria Horton added HBARUSD to the subscribed instruments, scheduled EOD restarts, and will set up Compass pricing once prices arrive.
Next: Mahi (Daria Horton) to confirm pricing after the EOD restarts and set up the Compass pricing for Base to subscribe to.
Refs: https://mahifx.slack.com/archives/C09D8V41JAG/p1796268569646639 https://mahifx.slack.com/archives/C09D8V41JAG/p1796274784020969

### tegis-book-pause — Tegis C book warehoused while Tegis tests algo/API
status: watching · since: 2026-05-18 · last: 2026-12-01
State: Pause stands while Tegis recodes its algo; on 2026-12-01 Kate Stagg relayed from Base's Kate that Tegis expects to start trading again in January. Tegis flow runs through the Compass-managed C book hedged to LMAX (positions migrated 2026-06-29; VIP zero-spread prices via CLIENT_PRICE_VIP_LDN routed to C_CLIENTS). Tegis closed out positions around 2026-10-02 to change algos, and on 2026-10-13 asked for the book to be warehoused while they test. Kate Stagg turned off hybridHedgerC1 with startInOffState=TRUE, then said she is stopping it and removing it from hiera; it must not be turned on until testing is done and positions are flat.
Next: Tegis to confirm go-live in January; re-add hybridHedgerC1 to hiera then.
Refs: https://mahifx.slack.com/archives/C09D05EPCTV/p1782780254069969 https://mahifx.slack.com/archives/C09D05EPCTV/p1791885596379839 https://mahifx.slack.com/archives/C09D05EPCTV/p1791886158813629 https://mahifx.slack.com/archives/C09D05EPCTV/p1796121144906819

### tegis-mt5-api — Tegis moving to MT5 API trading with Mahi price feed only
status: watching · since: 2026-04-29 · last: 2026-11-10
State: Downgraded to watching (no activity since 2026-11-10; Tegis paused until about January per tegis-book-pause). Direct-API ask began 2026-04-29 (Alex asked about piping trades off MT4/MT5; Mahi has FIX but no margin or credit checks). Call held 2026-09-04: Tegis wanted off the MT5 EA/copy-trading setup, Mahi gave no timelines. On 2026-10-14 Alex said Tegis will trade via MT5's API (MT5 handles balances, rejections, no coverage account) and need only pricing from Mahi. Kate Stagg replied Mahi can give a FIX 4.4 price connection plus a conformance environment to build against; internally she asked whether Tegis could take prices from MT5's API since Mahi has no API clients today. Tegis's proposed workflow (FIX 4.4 pricing to its algo, orders via MT5 API into a Base MT5 account, hedging via Mahi into LMAX as today) was posted in the client channel and Kate Stagg accepted it 2026-10-20: the only change on Mahi's side is the new pricing connection. Kate Stagg posted the FIX pricing connection details in the client channel on 2026-10-21 (credentials are in that message; not copied here). FastMT (Aytugan) also asked whether the Mahi gateway executes orders initiated from MT5 Manager (Dealer); Kate Stagg confirmed it is supported.
Whitelisting: Tegis first had connection timeouts 2026-10-27; Alex gave two static IPs, Kate Stagg confirmed them dedicated and Mahi whitelisted on port 9022 on 2026-10-28. On 2026-11-02 Alex asked to drop one IP (no longer in use) and add a new one, and chased on 2026-11-04 ("this should be final"); Kate Stagg acknowledged 2026-11-04 and will request it and confirm; Alex chased again 2026-11-06 asking to be told when the whitelisting is done. On 2026-11-10 Kate Stagg asked Alex to get a traceroute from Tegis (109.161.57.211) to Mahi's pricing endpoint, suggesting connectivity is still failing; no confirmation yet that Tegis is connected and receiving prices.
Next: Alex/Tegis to supply the traceroute; Mahi (Kate Stagg) to swap the whitelisted IP and confirm; Tegis to connect to the price feed.
Refs: https://mahifx.slack.com/archives/C09D05EPCTV/p1777470115067619 https://mahifx.slack.com/archives/C09D8V41JAG/p1788345375042849 https://mahifx.slack.com/archives/C09D8V41JAG/p1792572631430259 https://mahifx.slack.com/archives/C09D8V41JAG/p1794318831741919

### partial-ab-book-split — Partial A / partial B book risk split by counterparty tag
status: watching · since: 2026-10-29 · last: 2026-11-02
State: Downgraded to watching (no activity since 2026-11-02). Kate Stagg noted 2026-10-29 that Base wants a partly-B-book, partly-A-book setup: Base supplies counterparty tags and Mahi risk-splits a percentage to the Compass book. On 2026-11-02 she posted the tag list (200493, 200356, 200505, 200414, 200494, 200469) with the split 25% B book / 75% A book. No client-channel request seen and no confirmation yet that the config is applied.
Next: Mahi (Kate Stagg) to configure the 25/75 risk split for those tags and confirm.
Refs: https://mahifx.slack.com/archives/C09D05EPCTV/p1793286795594799 https://mahifx.slack.com/archives/C09D05EPCTV/p1793623127357889

### xbtusd-cancels-1030 — XBTUSD orders cancelled: continuity pool missing for crypto
status: closed · since: 2026-10-30 · last: 2026-10-30 · closed: 2026-12-31
State: no activity since 2026-10-30; assumed resolved. Kate (Base) asked 2026-10-30 why an XBTUSD order was cancelled. Kate Stagg found the trades were being force-internalised, i.e. filled on the continuity pool, which had not been set up for crypto; she has now set it up so these cancels should stop. Kate (Base) then asked whether the order was also classified as a dynamic arbitrageur; no answer seen yet. Related to the earlier XBTUSD cancels in brokered-xau-slippage.
Next: Kate Stagg to answer whether dynamic-arb classification contributed.
Refs: https://mahifx.slack.com/archives/C09D8V41JAG/p1793349196856979 https://mahifx.slack.com/archives/C09D8V41JAG/p1793376640811379

### lmax2-offsystem-fills — LMAX_2 fills placed outside Compass, positions out of sync
status: closed · since: 2026-10-21 · last: 2026-10-22 · closed: 2026-12-22
State: no activity since 2026-10-22; assumed resolved (Compass correction never confirmed). Nathan Burch told Base on 2026-10-21 that two LMAX_2 fills (AUDUSD sell 7,000 on 10-21, XAGUSD buy 500oz on 10-15) did not come from Compass orders, while Compass shows both instruments flat at A_HOUSE with offsetting SCOPE_B positions. Kate (Base) replied 2026-10-22 that the trades were placed outside Compass and that LMAX_2 and SCOPE_B both hold zero in both instruments. Compass was not confirmed adjusted to match.
Refs: https://mahifx.slack.com/archives/C09D8V41JAG/p1792620629451529 https://mahifx.slack.com/archives/C09D8V41JAG/p1792653037394839

### margin-call-1112 — Base margin called 2026-11-12; Mahi clearing risk, LP positions to move SCOPE to LMAX
status: closed · since: 2026-11-12 · last: 2026-11-12 · closed: 2026-12-21
State: no activity since 2026-11-12; assumed resolved. Kate Stagg said in the internal channel on 2026-11-12 that Base was margin called and she was doing position adjustment to clear risk, asking that the hedger not be turned on; later she reported 3,200oz bought with a few oz left to close once Base's Kate confirms numbers. In the client channel she asked whether Base wanted positions moved from SCOPE to LMAX (per a message in the base-scope-mahi-fastmt channel); Base's Kate said yes and offered to send current LP positions that need updating.
Next: Base (Kate) to send the LP positions to move; Mahi (Kate Stagg) to move them, finish closing the residual oz, and keep the hedger off until she says otherwise.
Refs: https://mahifx.slack.com/archives/C09D05EPCTV/p1794493628126709 https://mahifx.slack.com/archives/C09D8V41JAG/p1794492530220489

### 26degrees-xau-qty — 26Degrees cancelling XAUUSD hedger orders sent to 2dp
status: closed · since: 2026-11-12 · last: 2026-11-12 · closed: 2026-12-21
State: no activity since 2026-11-12; assumed resolved. Rory King reported 2026-11-12 that 26Degrees cancelled XAUUSD hedger trades, with risk already cleared. He suspects 26Degrees only accepts 1dp quantity (a 25.39oz request filled for 25.3) and asked Base to confirm; Base's Kate said she will check. If confirmed Mahi will switch to 1dp and restart the hedgers.
Next: Base (Kate) to confirm the 1dp limit; Rory to change quantity precision and restart hedgers.
Refs: https://mahifx.slack.com/archives/C09D8V41JAG/p1794472494169219 https://mahifx.slack.com/archives/C09D8V41JAG/p1794474722274159

### xauusd-1000oz-tob — Suffixed XAUUSD symbol with 1000oz top of book for a larger client
status: closed · since: 2026-10-13 · last: 2026-10-21 · closed: 2026-12-21
State: no activity since 2026-10-21; assumed resolved. Kate (Base) wants a suffixed XAUUSD symbol for a larger client wanting 1000oz TOB. On 2026-10-16 Kate Stagg said Rory will set up a new XAUUSD-only pricing model replicating LMAX_2 tiers (1000oz TOB; LMAX being asked to switch feeds) with markup, streamed under a suffix via MCC to one Base client. Change CHG-2610-DYQM (two pricers for a new full pricing model) was approved 2026-10-21 and Rory bounced restAdminServer1 and dashboardGateway to pick it up; likely this model, not confirmed in-channel.
Next: Rory to finish the pricing model; LMAX feed switch.
Refs: https://mahifx.slack.com/archives/C09D05EPCTV/p1791886072967149 https://mahifx.slack.com/archives/C09D05EPCTV/p1792573543784969

### a-book-hedger-netting — Base switches A book hedger off while netting LP positions
status: closed · since: 2026-09-04 · last: 2026-10-15 · closed: 2026-12-21
State: merged into lp-position-align.
Refs: https://mahifx.slack.com/archives/C09D8V41JAG/p1790055333398639 https://mahifx.slack.com/archives/C09D8V41JAG/p1792073335429129

### mt4-decom — Base decommissioned MT4; Mahi removing MT4 bridge connections
status: closed · since: 2026-10-11 · last: 2026-10-13 · closed: 2026-12-21
State: no activity since 2026-10-13; assumed resolved. Shyam Hari saw SYNAPSE_MT4 disconnected on 2026-10-11; Kate (Base) confirmed 2026-10-13 that MT4 is decommissioned. Shyam asked whether Mahi may remove the primary and backup MT4 bridge connections; no reply yet.
Next: Base to confirm nothing still needs the MT4 bridge; then Mahi removes both connections.
Refs: https://mahifx.slack.com/archives/C09D8V41JAG/p1791755009916399 https://mahifx.slack.com/archives/C09D8V41JAG/p1791925041012299

## Arc
- 2026-04 — Base Markets onboarding Tegis flow; Tegis/Centroid FIX integration begins
- 2026-05-11 — Distribution FIX credentials sent; Centroid workaround adopted for MT4/MT5 zero-spread split
- 2026-05-21 — First LMAX end-to-end test trades confirmed
- 2026-06-16 — Tegis goes live on copy-trade setup
- 2026-06-29 — Tegis positions migrated; C book with LMAX hedging live
- 2026-08-07 — Fast hedging live on FX/CFD A book for Base's -S accounts; R group phasing into S
- 2026-08-26 — Tegis grid paid $93.6k C book gain on data print; Tegis plug-in in use
- 2026-09-29 — ~$8.7k A book loss from 111125; overnight clearance rule added
- 2026-10-13 — Base decommissions MT4; Tegis book paused for algo/API testing
- 2026-10-16 — Beeks LD campus network incident disconnects Base for about 2 hours
