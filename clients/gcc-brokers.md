---
slug: gcc-brokers
aliases: []
refs:
  vibepulse: ../VibePulse/.claude/clients/gcc-brokers.yaml
  billing: ../MahiProduct/data/billing/clients.json     # entry: gcc-brokers
  hosts: ../MahiProduct/data/client-hosts.json          # entry: gcc-brokers
  wiki: ../MahiProduct/wiki/clients/gcc-brokers.md
channels:
  internal-gcc-brokers: C09QS1NUA80
  mahi-gcc-brokers: C09PNC1MFAA
contacts:
  - {name: Youssef Bouz, role: "GCC head of trading/ops; main client voice, routes perps, MFXPulse and SI asks", confidence: low}
  - {name: Nael Abu Yousef, role: "GCC trading ops; approves test trades, NOP limits, LP routing", confidence: low}
  - {name: Layan, role: "GCC ops; posts daily Finalto gold fills asking Compass adjustment", confidence: low}
  - {name: Carl Tannous, role: "GCC ops; closes positions, escalates Finalto unresponsiveness", confidence: low}
  - {name: Khalil, role: "senior GCC contact above Youssef; pushed $70k compensation demand after 2026-05-15 XAGUSD incident", confidence: low}
last_catchup: 2026-12-30T08:13:10Z
status: active
---
## Now
GCC is a happy, growing internalising client (record 2bn+ volume week to 11-06, heading for the >6bn/mo billing tier) ("client for life", Will Carter 09-28); the Finalto/LMAX hedger tuning has lifted PnL materially since August.
Live work: LMAX perps (test-traded, not yet live), Amana as a third hedging venue (funded and first hedge trade sent 11-10) and an institutional pricing stream (connected 11-25, TOB tuned, awaiting GCC tests before routing).
On 11-19 Youssef said GCC's flow looks sharp to its LPs and wants to discuss hedger order slicing. Finalto defensive tags cut gold fill rate to 31% (12-18); the Infinox LP intro was walked back to no pressure after Youssef objected on 10-22. Youssef is jumpy; Will Carter wants great care with client experience. After the 10-16 LD network outage (~2h) Youssef wants GCC-provisioned main plus standby servers (Mahi reply pending).

## Streams

### defensive-consolidation — Defensive market positions consolidated, Amana to LMAX move
status: open · since: 2026-12-30 · last: 2026-12-30
State: 12-30 00:47 UTC Daria moved 2k oz XAU from Amana to LMAX at Youssef's request. At 01:38 UTC she consolidated the defensive market positions: GCC ran almost 35k oz XAU long across its LPs, and the markets the hedger watches showed larger longs because shorts were split across the defensive markets, which risked the LPR rules "reducing" standard-feed positions when clients close and increasing the real position rather than reducing it at Amana. Internal only.
Next: none stated; watch whether the position split recurs (see lp-position-split, closed).
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1798591664970909 https://mahifx.slack.com/archives/C09QS1NUA80/p1798594682480039

### broker-only-1224 — GCC goes broker-only into the Christmas early close
status: open · since: 2026-12-24 · last: 2026-12-27
State: On 12-24 Rory reported Nael confirmed GCC are happy to go broker-only from about 3pm UTC into the early close; Rory enabled it by 15:30 UTC. Earlier (12:14 UTC) he posted a skew config file named as a revert to the 24-Dec values; reason not stated in channel. Internal only.
Next: Rory to take GCC back from broker-only (not stated). 12-27 Daria posted only "Reverted the risk management changes" (unspecified; likely the holiday broker-only/risk changes).
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1798108011830299 https://mahifx.slack.com/archives/C09QS1NUA80/p1798126218595479 https://mahifx.slack.com/archives/C09QS1NUA80/p1798413035667069

### layan-adjustments — Daily Finalto gold fill reports, Compass adjustment
status: open · since: 2026-04-30 · last: 2026-12-29
State: 12-29 AM fix (4,889 oz gold long, Finalto, Nael) confirmed done by Isaac Dann in about 15 min; 12-29 PM fix (704 oz, Layan) confirmed done in 2 min. 12-24 AM fix (3,679 oz gold long, Finalto) posted by Nael; Rory replied "will do" (done-confirmation not seen). 12-23 PM fix (2,143 oz gold long, Finalto) posted by Layan; Rory replied "will do". 12-22 PM fix (2,383 oz gold long, Finalto) posted by Nael; Rory confirmed done in about 1h40. 12-21 AM fix (4,862 oz gold long, Finalto) posted by Nael; Rory confirmed done in 8 minutes. Almost every weekday ~15:00 UTC (and AM fix) GCC ops (Layan, lately Nael) posts a gold fill on Finalto (from 11-20 also Amana) and asks Mahi to adjust Compass; Mahi ops (Rory, Isaac Dann, others) confirm, usually same day, sometimes 1-3 hours late or only "will do". GCC chased missing confirmations on 09-22, 10-07, 10-09, 10-13.
Next: Rory/ops to confirm the 10-21 gold and silver adjustment and the 10-09 2,572 oz Finalto gold adjustment to Layan; confirm each adjustment in thread same day.
Refs: https://mahifx.slack.com/archives/C09PNC1MFAA/p1786976522444999 https://mahifx.slack.com/archives/C09PNC1MFAA/p1796829913378039 https://mahifx.slack.com/archives/C09PNC1MFAA/p1797952178851539 https://mahifx.slack.com/archives/C09PNC1MFAA/p1798556922516949

### brokered-lr-1222 — Brokered LR switched off then back on
status: open · since: 2026-12-22 · last: 2026-12-22
State: 12-22 15:24 UTC Rory turned off distribution.liquidityThrottle.brokeredLiquidityReduction for the moment, citing a thread in another channel (not read). At 22:20 UTC Daria judged it worth reverting and re-enabled it. Internal only.
Next: none stated; watch whether the underlying issue recurs.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1797953053050559

### amana-lp — Amana as hedging venue and taker
status: open · since: 2026-09-14 · last: 2026-12-22
State: 12-22 Nael asked what NOP limit applies on Amana; Daria checked and confirmed 80m (unchanged since 11-23). Set up from 09-14; Rory confirmed with Youssef 11-06 that Amana joins the mix, funded 11-10 and first hedge trade (XAUUSD) went to Amana 11-10 13:03 UTC; added to pricers and arb/hybrid hedgers, and hybridHedgerManualAmana1 set up for position moving. NOP limit set to 40M USD 11-11, raised to 80M on 11-23 at Nael's ask (hedgers bounced). Mapping covers only XAUUSD, XAGUSD and EURUSD pending Youssef's symbol list. Amana tag solution shipped in the 11-14 upgrade. Will Carter 11-17: Amana sees GCC flow in its own Compass yield profiles and is struggling to read it; Mahi optimises each Compass treating LPs as an anonymous random panel. On 11-30 13:51 UTC Amana disconnected (Mahi logons rejected, END_OF_STREAM); GCC raised it with Amana and it reconnected by 13:56.
Next: Rory to send Amana vs LMAX/Finalto performance numbers (11-13) and hand manual-hedger details to GCC; Youssef to supply Amana symbol list; Rory to map remaining instruments.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1789388024317479 https://mahifx.slack.com/archives/C09PNC1MFAA/p1794504876996289 https://mahifx.slack.com/archives/C09QS1NUA80/p1795446740713619 https://mahifx.slack.com/archives/C09PNC1MFAA/p1797973167032229

### finalto-execution — Finalto rejections, spikiness and hedger tuning
status: open · since: 2026-07-29 · last: 2026-12-18
State: 12-18: Finalto has blacklisted tags on its defensive (SOR) path: defensive-tag orders fill only at the defensive price (about twice as wide as main) roughly 13% of the time and are rejected otherwise; those tags are now two thirds of what Mahi sends Finalto, so the gold fill rate fell from 59% to 31% since late November and hedges take 13-15s rather than 3.5-6s. After Daria's change, Rory asked Finalto for detail on blacklisted tags via GCC and put 700106 on Finalto's tagList 1-2h before Friday close (and for next week's open); it hedged 330 oz of 1.4k at 21:58 UTC with zero rejections or cancellations, so he will use it around open/close only, since leaving it on risks spreading 'bad' flow across other tags; he is also checking whether a timezone-gated tagList is possible. Earlier: after Aug rejections Finalto removed GCC from its defensive (SOR) tag list (fill rate 9-22% to 85-87%, CLIENTS_NET +$14.8k/wk to +$44.8k); NOP cap raised to $120m 10-12; XAUUSD TOB spiky from 10-13. The 10-20 Infinox LP intro was walked back on Youssef's objection (Andrew Morgan: "GCC's interests are our number 1"); GCC stays with Finalto for London fix access.
Next: Rory to get Finalto's blacklisted-tag detail via GCC, assess a timezone-gated tagList, and re-apply 700106 tagList for the next open; send the no-pressure Infinox reply to Youssef (do not push it); watch the third feed.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1785352468874599 https://mahifx.slack.com/archives/C09QS1NUA80/p1792498517091019 https://mahifx.slack.com/archives/C09QS1NUA80/p1792663706559759 https://mahifx.slack.com/archives/C09QS1NUA80/p1797604304279439

### roll-onboarding — XAUUSD 2,700 oz onboarded 1 min before roll, hedger stood down
status: open · since: 2026-12-17 · last: 2026-12-17
State: 12-17 22:48 UTC Daria flagged GCC onboarded 2,700 oz XAUUSD one minute before the NY roll; the hedger had only 20s before it stands down 45s pre-roll and 847 oz stayed open. She changed the disabled timetable to extend hedging to 15s before roll (30s more) and restarted hybridHedger1 (23:25). Proposed but not yet applied: set XAUUSD to broker during the Roll timezone (from 4:59 NY). Internal only.
Next: decide whether to set XAUUSD to broker in the Roll timezone.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1797547693384399

### dow-futs-decimals — Finalto rejects Dow futures orders priced to 2dp
status: open · since: 2026-12-15 · last: 2026-12-15
State: Finalto rejected Dow futures (US30Z6) hedger orders on 12-15 around 14:35 UTC with "Price tag must not contain more than 1 decimal places" although it prices and fills GCC to 2dp; risk cleared. Rory asked GCC to confirm with Finalto whether it is Dow only or all indices; Nael is checking (Finalto asked for time, timezone and logs, which Rory supplied with a rejected and an accepted example). Meanwhile Rory changed priceFormatPipRelative for Dow futs and restarted the futs hedgers (and bounced hybrid and inst hedgers with LMAX LPR spread-cap rules) so orders go at 1dp.
Next: Nael to relay Finalto's answer on index price precision.
Refs: https://mahifx.slack.com/archives/C09PNC1MFAA/p1797345492044319 https://mahifx.slack.com/archives/C09PNC1MFAA/p1797347912835059

### lmax-timeout-1215 — FXCubic order timeouts from LMAX disconnect
status: closed · since: 2026-12-15 · last: 2026-12-15 · closed: 2026-12-21
State: LMAX closed the connection 18:51 UTC 12-15 after two 20 oz XAUUSD orders got no response; Nathan Burch traced it, both cancelled on Mahi side, Nael thanked him. Resolved.
Refs: https://mahifx.slack.com/archives/C09PNC1MFAA/p1797361729352529 https://mahifx.slack.com/archives/C09PNC1MFAA/p1797363379493949

### lr-700106 — LR protection for tag 700106 after 5.2k oz position
status: open · since: 2026-12-03 · last: 2026-12-15
State: Fed decision passed; Rory proposed to Youssef and Nael on 12-14 (700106 has paid $116/M in LR since the 3 Dec changes; LR was 100k of 250k total PnL over two weeks) a lower cap in the shape 700124 already has (Asia sessions cap 250 to 150, refill and multiplier unchanged, more in his post), noting wider pricing on deeper layers stays. GCC agreed on 12-15 with a volume multiplier of 1.5x during LDN/NY rather than 1x. 12-08: GCC up nearly 100k PnL that week, much from LR and price improvement on 700106 (~500M of 1.1bn weekly volume); GCC wanted LR kept through the 12-09 Fed decision. 12-03 (after a 5.2k oz position on 700106) Rory set its LR volume multiplier 2x, rate limit 100k to 50k, global and per-channel LR profiles to 250 so the $/M cap binds at 250 for 700106 (100 for other profiles), and 3k/5k oz spreads up 50c.
12-04: Will Carter said the extra ~$20/M of LR kept the book above water through an overnight 3.5k oz trade.
Next: Rory to confirm the agreed 700106 LR settings are applied; keep watching flow and slippage.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1796315767406059 https://mahifx.slack.com/archives/C09QS1NUA80/p1796743458312389 https://mahifx.slack.com/archives/C09QS1NUA80/p1797351803883979

### mt5-dropcopy — MT5 drop copy bridge feed down over the 12-11 weekend
status: open · since: 2026-12-11 · last: 2026-12-14
State: The MT5 drop copy FIX session (MahiFXMT5Bridge to GCCMT5Trades, analytics only, no effect on pricing or trading) stopped heartbeating at ~23:39 UTC Fri 12-11 and did not reconnect; Noel S flagged it internally on 12-13 as GCC-side. Nathan Burch told GCC at 21:52 UTC on 12-13 to restart it, then found it is Mahi's own bridge (Windows service "MFX MT5Bridge - GCC Brokers Trades" on the MT Prod box, stuck in "Starting" after a failed reconnect) and restarted it himself; the session is back up. Youssef, minutes before the open and unaware of this connection, asked for clarification and for confirmation that the two FIX connections he cares about were fine (Nathan confirmed both); he then asked what caused it (Nathan: lost connection to GCC's MT5 server seconds after connecting, hung while reconnecting). Nathan posted the restart steps internally for reuse.
Next: none stated; watch for recurrence (the bridge hung on reconnect rather than retrying).
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1797150329339399 https://mahifx.slack.com/archives/C09PNC1MFAA/p1797201719930979

### beeks-route-1208 — 2026-12-08 Beeks BGP route change dropped GCC FIX sessions
status: open · since: 2026-12-08 · last: 2026-12-08
State: Inald Gjoni flagged (17:23 UTC 12-08) a ~25-30s disconnect, noticed by the client: Beeks made a BGP routing change for another IP in GCC's range and an upstream carrier briefly misrouted traffic while it propagated (NOCINT-865146, CHG-2612-NRF1; change record says ~50s, executed 10:19Z). Change record verified and closed 19:06Z. Second Beeks-related drop since the 10-16 outage; no client reply seen.
Next: Mahi to decide whether to tell Youssef beyond what the client already flagged, given the open ld-network-incident follow-up.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1796750582335569 https://mahifx.slack.com/archives/C09QS1NUA80/p1796753787338569

### cmc-lp — CMC market data and order connections
status: open · since: 2026-12-02 · last: 2026-12-07
State: On 12-07 Liam Cordelle posted CHG-2612-Z5W0 (Compass PR 208: CMC logon brand set per session, LP startup-alert fixes), self-approved, staged to go live at the 22:00-22:05Z restart; NZ also sets CMC logon brand to 2 on both CMC session rules at the break (ZD-23943), and the LMAX and LMAX_DEFENSIVE sessions drop and log back on then too. Marked implemented 23:05Z with 5 of 5 verify checks pending (Liam to verify by 12-08). The new CMC market data and order connections went live at EOD on 12-01, but CMC rejects Mahi's FIX logon on both sessions ("login details do not match our records"). At 00:02 UTC on 12-02 Nathan Burch asked GCC to check with CMC; Carl Tannous replied they will check and get back. GCC signed up for CMC as a possible insto LP (see insto-pricing).
Next: Liam to complete verify checks by 12-08 and confirm CMC logon succeeds; GCC to get CMC to confirm credentials if it still rejects.
Refs: https://mahifx.slack.com/archives/C09PNC1MFAA/p1796169756355199 https://mahifx.slack.com/archives/C09QS1NUA80/p1796654530758639

### compass-26-4-weekend — Compass 26.4 release staged for weekend reboot (CHG-2612-FH05)
status: open · since: 2026-12-04 · last: 2026-12-04
State: Leonardo Borsi posted CHG-2612-FH05 on 12-04 (Compass 26.4 release, staged, live at each weekly reboot, window 12-04 16:00Z to 12-06 04:30Z); approved 16:07Z (Liam Cordelle), marked implemented at 04:05Z 12-05 with 8 of 8 verify checks pending. He told GCC in the client channel (16:10Z); Youssef acknowledged.
Next: Leonardo to complete the verify checks by 12-10; confirm GCC processes healthy after the weekend open.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1796400239620329 https://mahifx.slack.com/archives/C09PNC1MFAA/p1796400620064989

### java25-upgrade — Compass Java 25 move (CHG-2612-FRQ2)
status: open · since: 2026-12-03 · last: 2026-12-03
State: Liam Cordelle posted change CHG-2612-FRQ2 on 12-03: Compass moves to Java 25, going live at the weekend reboots (window 12-03 15:00Z to 12-06 22:00Z), approval pending from the approvers group, Rory informed. Not discussed with GCC in Slack.
Next: approvers to approve; confirm weekend reboot completes and processes come up healthy.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1796305297336139

### value-add-nov — November value-add report held
status: open · since: 2026-12-01 · last: 2026-12-01
State: Will Carter posted the November value-add report and client email draft on 12-01 for Rory's sign-off; Rory replied hold, adding that skew PnL should be fixed as of 11-20 so later numbers should be fine (Zendesk 23815). Internal only; nothing sent to GCC.
Next: Rory to rework and re-submit for sign-off; send to GCC senior contacts only after sign-off.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1796117439148599

### insto-pricing — Institutional pricing stream
status: open · since: 2026-10-06 · last: 2026-11-30
State: On the 11-27 call GCC named the first insto tags: broker tag 4004571 (on, ~1bn/mo expected to start, internalised for now) and 4004581 second; GCC is concatenating underlying client tags with FXCubic and signed up for CMC (possible LP). GCC connected via the new API connection (Inst A Book profile) on 11-25; first Inst book trades 11-26 (broker flow). On 11-30 Youssef saw 4004571 subtags duplicated in reporting (artifact, not trading) and asked for the subtags to be internalised; Nathan added an 'Inst Internalise (4004571 subtags)' profile above the dynamic counterparty rules, so all 4004571 subtags are internalised. TOB on the insto feed: XAUUSD set to 5,000 oz with deeper layers slightly better than main (Youssef agreed to try and tweak; per-LP TOB LMAX 10k, Finalto 5k, Amana 2.5k oz). 11-26 Daria suggested a stricter LR since the model is slightly tighter; Nael (07:23 UTC) said XAUUSD and XAGUSD TOB configs are good and wants tests before routing flow there. Rory bounced Inst pricers and hedgers 11-26 (not live).
Next: GCC to answer Daria on the stricter LR; Daria to apply LR change if agreed; Rory/Nathan to watch Inst book flow and treat 4004581 as 4004571 once confirmed; GCC to finish tag concatenation with FXCubic.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1791287464442599 https://mahifx.slack.com/archives/C09QS1NUA80/p1795780920591389 https://mahifx.slack.com/archives/C09QS1NUA80/p1796003293031029

### xau-sunday-open — Wider XAUUSD size pricing at the Sunday open
status: watching · since: 2026-11-27 · last: 2026-11-27
State: No activity since 2026-11-27; downgraded to watching. Rory's change (11-27, change record and change-set linked in his post): from Sunday 11-29 23:00-23:15 UTC only, XAUUSD orders above 1,000 oz price off a wider ladder (2,000 oz $3.00, 3,000 oz $4.00 vs $1.37 / $1.69 today), because 700154's large clips at the open were priced well inside LP full-size prices (22 Nov 2,373 oz clip got $1.33 vs Finalto $3.75, LMAX $6.70). Live via a gold-only timetable override plus a wider SINGAPORE_MONDAY ladder on the two LDN client pricers; pricers restarted one at a time on 11-27. Not discussed with the client in Slack.
Next: Rory to check 2,000 oz at or above $3.00 at the 11-29 23:00 open and that small sizes look normal; rollback is delete the rule and restart.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1795797439395129

### billed-skew-rows — Billed skew rows at GCC vs billing counter
status: watching · since: 2026-11-14 · last: 2026-11-26
State: No activity since 2026-11-26; downgraded to watching. GCC is the first install writing per-trade billed skew rows (billedskewprofiles, daily since 11-14). Andrew Morgan's 11-26 reconciliation vs the billing counter: they match on normal days, XAUUSD gap of about $766 at the 11-22 gold reopen (counter blank over the weekend) and an unexplained -$98.94 on 11-25. Andrew ruled billing uses the counter (PRICINGBENCHMARKMIDLIFETIMEPNL) as normal, reopen included; the rows are for slicing skew attribution, not a billing figure. Internal only; no client discussion.
Next: explain the 11-25 difference; roll out the writer to other installs on the fixed 26.4 build.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1795699496411099

### futures-contract-roll — UKOFUT-F price gap and futures month mappings
status: watching · since: 2026-10-23 · last: 2026-11-26
State: No activity since 2026-11-26; downgraded to watching. 11-26: UKOIL rejected because Finalto mapping UKOILH7 (LCOH7) was enabled that day but sent no prices; Shyam Hari scheduled a resubscribe at the next EOD restart (a manual one drops all FINALTO pricing briefly). Same pattern 11-17 (USOILG7/CLG7, Nathan Burch resubscribed at EOD; GCC to give advance notice of intra-week contract openings) and 11-18 (new silver SIH7 mapped to XAGFUT-H). 10-23: UKOFUT-F had no price (expired LCOF6); Isaac Dann switched to LCOF7 and proposed rolling all futures mappings (still on 2026 contracts) so the two nearest contracts always price together; Nael agreed; needs a short Finalto gateway restart.
Next: Shyam to confirm LCOH7 pricing after the 11-26 EOD restart; Nathan to confirm CLG7 and SIH7 pricing; Isaac to confirm the broader futures mapping roll is applied.
Refs: https://mahifx.slack.com/archives/C09PNC1MFAA/p1792744200127579 https://mahifx.slack.com/archives/C09PNC1MFAA/p1794957744613579 https://mahifx.slack.com/archives/C09PNC1MFAA/p1794974329616059 https://mahifx.slack.com/archives/C09PNC1MFAA/p1795656162463219

### sharp-flow-hedging — Youssef: GCC flow "sharp" at LPs, order slicing
status: watching · since: 2026-11-19 · last: 2026-11-19
State: No activity since 11-19; downgraded to watching, no reply seen. Rory forwarded Youssef's overnight message (11-19): after talking to Amana's contact, Youssef says GCC's flow has looked sharp to its LPs since Friday 11-13 (LMAX occasionally, Finalto and its feeds, especially defensive), and wants a discussion with Mahi about how the hedger breaks volume into small pieces to use top of book and "machine guns" orders to the LP; he says fast hedge and short-term intervals are fine. Will Carter's reaction: this is fine because execution can now be tuned from GCC's side, but comms about Amana's view should run between Amana and Youssef.
Next: Mahi to respond to Youssef on the order-slicing question; Rory/Will to decide whether to tune hedger slicing.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1795076441863229

### instrument-mappings — Instrument and spread requests
status: watching · since: 2026-09-06 · last: 2026-11-18
State: No activity since 11-18; downgraded to watching, no reply seen. On 11-18 09:11 UTC Nael asked Mahi to subscribe and map three Finalto instruments not yet mapped in Compass (XAUUCNH, XCUUSD, XALUSD); no reply visible yet. DOWUSD was indicative 09-06 to 09-07 because LMAX was not pricing it (pricing again 09-08). Nael then said the DOWJ spread (~150) was tighter than LMAX (~200); Rory widened the beta and then main DOWUSD spreads with Nael's OK and confirmed 09-08, so that is closed. Youssef asked to delete TONUSD on 09-15 (no liquidity) and Cameron Hughes removed it from the overrides; Nathan noted 09-21 the client has not been told it is done. A VIX proxy and an LMAX trade data request (08-25) remain open.
Next: Mahi to map and subscribe XAUUCNH, XCUUSD, XALUSD; tell Youssef TONUSD removal is done; confirm VIX proxy and LMAX trade data request status.
Refs: https://mahifx.slack.com/archives/C09PNC1MFAA/p1788764770364529 https://mahifx.slack.com/archives/C09QS1NUA80/p1789480193711279 https://mahifx.slack.com/archives/C09QS1NUA80/p1789973503309009 https://mahifx.slack.com/archives/C09PNC1MFAA/p1794993071759659

### high-var-sustain — High VaR alert sustain setting
status: watching · since: 2026-11-17 · last: 2026-11-17
State: No activity since 11-17; downgraded to watching, no reply seen. Cameron Copland posted internally on 11-17 that the High VaR sustain setting came to GCC with Saturday's 26.4 release; GCC generated 56% of all high VaR pages last week (122 of 218), mostly spikes of a few seconds. Suggested setting monitoring.criticalVarThreshold.sustainMs and clearHoldMs to 60000 (1 min), which on the last 4 weeks would cut GCC's alerts by about 98%. One acknowledgement reaction; not yet confirmed applied.
Next: apply sustainMs/clearHoldMs = 60000 at GCC if agreed.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1794916859626179

### inst-hedger-deploy — Inst hedger Puppet deploy left broken
status: watching · since: 2026-10-30 · last: 2026-11-16
State: No Slack activity since 11-16; downgraded to watching (hedgers intentionally off until Inst flow goes live). The Inst hedger deploy (CHG-2610-2Q0F, Infra-Deploy #640) failed at Puppet on admin-1 on 10-30 from a corrupt Puppet backup entry, so the arbHedgerInst1 Nagios check and nagios/nsca/collectd refreshes did not apply and the Puppet cron is off on both boxes. William Denny brought up hybridHedgerInst1 and arbHedgerInst1 anyway; after a PagerDuty alert Daria left them off on 11-01 as no trades showed under Inst house for the last week (the institutional stream, see insto-pricing, is not trading yet). After the 11-14 Compass upgrade Shyam Hari set the expected book state to off for hybridHedgerInst1 and arbHedgerInst1 (11-16 00:07 UTC) and for hybridHedgerPerps1 (11-15 22:43 UTC), so those hedgers stay down until Inst and perps flow start.
Next: Fix the Puppet backup entry and re-run the deploy; Daria to turn the Inst hedgers on when Inst flow starts (first Inst trades came 11-26, see insto-pricing; hedgers were bounced that day, still not live).
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1793380821002989 https://mahifx.slack.com/archives/C09QS1NUA80/p1793602997317929 https://mahifx.slack.com/archives/C09QS1NUA80/p1794787664562689

### lmax-perps — LMAX perpetual futures integration (XAUUSD-PERP, BTC)
status: watching · since: 2026-09-05 · last: 2026-11-15
State: No Slack activity since 11-15; downgraded to watching (hedgers held off, not live). Youssef asked 09-05 to bring LMAX Perps (separate FIX account, treated as a new LP) into Compass; conformance approved 09-16, release the weekend of 09-19/20, perps FIX/MD/hedger processes added 09-25 to 10-01, 0.1oz test trades succeeded 10-01, BTC perps test next (10-09). hybridHedgerPerps1 and arbHedgerPerps are held off via expectedBookStatus overrides (Shyam Hari set hybrid off again 11-15). On 10-20 Rory said perps were nearly ready pending his config and pricing review; 11-02 demo test misrouted to live LMAX (closed perps-test-misroute). GCC wants a dedicated channel with wider markups and weekend LR; Saturday 12:00-13:00 GMT+3 maintenance is agreed because perps run 24/7.
Next: Rory to finish config/pricing review, hedger config, BTC-PERP pricing/test and set a go-live date; GCC to fund the perps account.
Refs: https://mahifx.slack.com/archives/C09PNC1MFAA/p1788610242999719 https://mahifx.slack.com/archives/C09PNC1MFAA/p1790845208134599 https://mahifx.slack.com/archives/C09PNC1MFAA/p1793637180588499 https://mahifx.slack.com/archives/C09QS1NUA80/p1794782597326859

### ld-network-incident — 2026-10-16 LD networking outage
status: closed · since: 2026-10-16 · last: 2026-10-20 · closed: 2026-12-21
State: No activity since 10-20; assumed resolved (watching 62d; standby reply never seen in Slack). Earlier: with the standby/server-provisioning reply and provider incident report still not visible. 10-16 Liam Cordelle told GCC of a Beeks-related networking incident in Mahi's LD environment (resolved 12:30 BST); GCC switched flow to its LPs and disabled Mahi for ~2h. Nael called it very disappointing and asked for confirmation before re-enabling Mahi; Youssef is unhappy and prefers GCC-provisioned main and standby servers (ThinkHuge) with Mahi access unchanged, asking whether a standby would have let Mahi fail over. Rory promised a full operational review 10-20.
Next: Rory/Liam to answer Youssef on the standby/failover and server-provisioning proposal; send the provider's incident report; confirm GCC has re-enabled Mahi.
Refs: https://mahifx.slack.com/archives/C09PNC1MFAA/p1792143095130599 https://mahifx.slack.com/archives/C09QS1NUA80/p1792147398651509 https://mahifx.slack.com/archives/C09QS1NUA80/p1792417622069019 https://mahifx.slack.com/archives/C09QS1NUA80/p1792498517091019

### pnl-drop-1116 — 2026-11-16 XAUUSD PnL drop, CP 700124
status: closed · since: 2026-11-16 · last: 2026-11-16 · closed: 2026-12-17
State: No activity since 11-16; assumed resolved. At 05:46:20 UTC on 11-16 CP 700124 sold 3,000 oz XAUUSD into an already falling market; it was internalised and the hedger began selling out within 17 ms across Amana, Finalto and LMAX. Gold fell a further ~$8/oz while the long cleared, flat by 05:46:32, CLIENTS_NET -7.6k in 2 min. The High VaR alert and the Amana cancel-ratio alert (hedger IoCs cancelled in the fast market; Amana still filled 1,900 oz, cancel rate within its normal range) were the same event. Shyam Hari's analysis; no client discussion.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1794810189330639

### lp-position-split — GCC LP positions split across Finalto/LMAX
status: closed · since: 2026-11-20 · last: 2026-11-24 · closed: 2026-12-25
State: No activity since 11-24; assumed resolved. Will Carter's 11-20 worry about GCC LP positions split across Finalto/LMAX was answered (only Finalto fix requests and a manual book move positions outside Compass; HOUSE book fine). 11-24 Rory left the futs hedgers on broker while reviewing config.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1795173233350249 https://mahifx.slack.com/archives/C09QS1NUA80/p1795523722700339

## Arc
- 2026-04-23 — CFD internalisation go-live list proposed; live 2026-05-07
- 2026-05-15 — XAGUSD ~45k oz unhedged ~90 min (~$70k loss); post-mortem 05-18
- 2026-06-22 — post-pilot volume-band commercial options drafted
- 2026-07-22 — commercial terms locked for 12 months
- 2026-08-07 — fully signed contract received
- 2026-09-01 — hedger and 700106 improvements: Finalto fill rate 85-87%, best PnL week to date
- 2026-09-07 — Youssef: "much better shape compared to a year ago"
- 2026-10-01 — LMAX perps test trades succeeded; perps go-live pending funding
- 2026-10-16 — LD networking incident, GCC down ~2h, flow moved to its LPs
