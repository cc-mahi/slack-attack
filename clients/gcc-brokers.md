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
last_catchup: 2026-12-03T08:12:30Z
status: active
---
## Now
GCC is a happy, growing internalising client (record 2bn+ volume week to 11-06, heading for the >6bn/mo billing tier) ("client for life", Will Carter 09-28); the Finalto/LMAX hedger tuning has lifted PnL materially since August.
Live work: LMAX perps (test-traded, not yet live), Amana as a third hedging venue (funded and first hedge trade sent 11-10) and an institutional pricing stream (connected 11-25, TOB tuned, awaiting GCC tests before routing).
On 11-19 Youssef said GCC's flow looks sharp to its LPs and wants to discuss hedger order slicing. Finalto spiky since 10-14; the Infinox LP intro was walked back to no pressure after Youssef objected on 10-22. A 10-27 tag-blacklist change blocked a client at Finalto for ~15 min; Youssef is jumpy and Will Carter wants great care with client experience. On 11-02 a perps demo test hit live LMAX (~$5.5k, flattened). After the 10-16 LD network outage (~2h) Youssef wants GCC-provisioned main plus standby servers (Mahi reply pending).

## Streams

### cmc-lp — CMC market data and order connections
status: open · since: 2026-12-02 · last: 2026-12-02
State: The new CMC market data and order connections went live at EOD on 12-01, but CMC rejects Mahi's FIX logon on both sessions ("login details do not match our records"). At 00:02 UTC on 12-02 Nathan Burch asked GCC to check with CMC; Carl Tannous replied they will check and get back. GCC signed up for CMC as a possible insto LP (see insto-pricing).
Next: GCC to get CMC to fix the credentials or confirm the correct ones; Nathan to retest logon.
Refs: https://mahifx.slack.com/archives/C09PNC1MFAA/p1796169756355199

### value-add-nov — November value-add report held
status: open · since: 2026-12-01 · last: 2026-12-01
State: Will Carter posted the November value-add report and client email draft on 12-01 for Rory's sign-off; Rory replied hold, adding that skew PnL should be fixed as of 11-20 so later numbers should be fine (Zendesk 23815). Internal only; nothing sent to GCC.
Next: Rory to rework and re-submit for sign-off; send to GCC senior contacts only after sign-off.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1796117439148599

### layan-adjustments — Daily Finalto gold fill reports, Compass adjustment
status: open · since: 2026-04-30 · last: 2026-12-01
State: Almost every weekday ~15:00 UTC GCC ops (Layan, lately Nael) posts a gold long (occasionally short, sometimes silver) filled on Finalto (from 11-20 also Amana) and asks Mahi to adjust Compass; Rory, Cameron Hughes, William or Isaac Dann acknowledges and confirms. Since 11-04 Rory answers "will do" within minutes and usually confirms done same day, though confirmation sometimes lags 1-3 hours. 12-01: Nael's 828 oz short (11:38) and Layan's 1,098 oz long (17:22) acknowledged within minutes, no done-confirmation visible yet. Earlier gaps: GCC chased on 09-22, 10-07, 10-09, 10-13; no done-confirmation on 10-21, 10-27, 10-29. On 10-27 Compass showed 4,081 XAU vs the client's 6,404; positions aligned after Carl confirmed.
Next: Rory/ops to confirm the 10-21 gold and silver adjustment and the 10-09 2,572 oz Finalto gold adjustment to Layan; confirm each adjustment in thread same day.
Refs: https://mahifx.slack.com/archives/C09PNC1MFAA/p1786976522444999 https://mahifx.slack.com/archives/C09PNC1MFAA/p1793117803222009 https://mahifx.slack.com/archives/C09PNC1MFAA/p1796145744628049

### insto-pricing — Institutional pricing stream
status: open · since: 2026-10-06 · last: 2026-11-30
State: On the 11-27 call (Rory's notes) GCC named the first two insto tags to turn on: broker tag 4004571 (already on, long-standing relationship, expects ~1bn/mo to start, has done 30-40bn/mo) set to internalise for now, with 4004581 the second; GCC is working with FXCubic to concatenate underlying client tags so flow can be managed per counterparty, and GCC has signed up for CMC (possible LP at 250-500oz TOB). On 11-30 Youssef noticed 4004571 subtags duplicated in reporting (Nathan: reporting artifact, not affecting trading) and asked for both subtags (4004571_30608_30608, 4004571_13207_13207) to be internalised; the Dynamic Broker profile had been catching them (classified Broker) before the Inst profiles, so Nathan added an 'Inst Internalise (4004571 subtags)' execution profile above the dynamic counterparty rules and all new and existing 4004571 subtags are now internalised. First trades went through the Inst book on 11-26 (broker flow, per Youssef); Rory asked GCC to concatenate the broker subtags before sending and asked how many unique IDs to expect (Youssef: around a thousand a month each to start). Rory bounced the Inst pricers and hedgers on 11-26 (not live on those). GCC connected to Mahi on 11-25 via the new API connection (Inst A Book profile) for its institutional clients. Nael asked for TOB on the insto feed to go from 100 oz to 200 oz with deeper layers slightly better than the main feed; Daria asked for current TOB per LP (LMAX 10k, Finalto 5k, Amana 2.5k oz). Nael then asked for 5,000 oz TOB on XAUUSD with remaining layers slightly better than main, and Youssef agreed with Daria to increase TOB and retain the next layer ("try it, tweak if needed"). On 11-26 Daria asked GCC to review the model again and suggested a stricter LR since the model is slightly tighter than the existing one; Nael replied (07:23 UTC) the XAUUSD and XAGUSD TOB configs are good and he wants tests before routing flow there.
Next: GCC to answer Daria on the stricter LR; Daria to apply LR change if agreed; Rory/Nathan to watch Inst book flow and treat 4004581 as 4004571 once confirmed; GCC to finish tag concatenation with FXCubic.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1791287464442599 https://mahifx.slack.com/archives/C09QS1NUA80/p1795780920591389 https://mahifx.slack.com/archives/C09QS1NUA80/p1796003293031029

### amana-lp — Amana as hedging venue and taker
status: open · since: 2026-09-14 · last: 2026-11-30
State: On 11-30 13:51 UTC Nael noticed Amana had disconnected; Isaac Dann saw Mahi's logons rejected (END_OF_STREAM) and asked GCC to raise it with Amana, and it was reconnected by 13:56. Amana was set up from 09-14 (test trades approved 09-23); GCC hesitated on 10-20, but on 11-06 Rory confirmed with Youssef that Amana joins the mix the week of 11-09. On 11-10 Youssef confirmed Amana is funded and flow can start; Rory added Amana to the RPMS, BMSL and MWMS pricers and the arb and hybrid hedgers, and the first hedge trade (XAUUSD) went to Amana at 13:03 UTC. On 11-11 Rory set a 40M USD Amana NOP limit (Nael's ask) in risk.nop.perMarket. Daria set up hybridHedgerManualAmana1 for position moving (11-12, tested). Amana mapping covers only XAUUSD, XAGUSD and EURUSD; other instruments to be scoped once Youssef supplies Amana's symbol list. Youssef is thinking of pressuring LMAX and Finalto on TOB and execution; Rory to bring Amana-vs-LP numbers (due 11-13). The Amana tag solution shipped in the 11-14 Compass upgrade. On 11-17 Will Carter noted the Amana side shows GCC's flow in its own Compass yield profiles and that Amana's contact is struggling to read it; Will said Mahi optimises each Compass treating LPs as an anonymous random panel, so Amana's pricing will be optimised on the same basis. On 11-23 Nael asked for the Amana NOP limit to go from 40M to 80M USD and Rory applied it and bounced the hedgers.
Next: Rory to send Amana vs LMAX/Finalto performance numbers (11-13) and hand manual-hedger details to GCC; Youssef to supply Amana symbol list; Rory to map remaining instruments.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1789388024317479 https://mahifx.slack.com/archives/C09PNC1MFAA/p1794504876996289 https://mahifx.slack.com/archives/C09QS1NUA80/p1795446740713619 https://mahifx.slack.com/archives/C09PNC1MFAA/p1796046660164329

### xau-sunday-open — Wider XAUUSD size pricing at the Sunday open
status: open · since: 2026-11-27 · last: 2026-11-27
State: Rory's change (11-27, change record and change-set linked in his post): from Sunday 11-29 23:00-23:15 UTC only, XAUUSD orders above 1,000 oz price off a wider ladder (2,000 oz $3.00, 3,000 oz $4.00 vs $1.37 / $1.69 today), because 700154's large clips at the open were priced well inside LP full-size prices (22 Nov 2,373 oz clip got $1.33 vs Finalto $3.75, LMAX $6.70). Live via a gold-only timetable override plus a wider SINGAPORE_MONDAY ladder on the two LDN client pricers; pricers restarted one at a time on 11-27. Not discussed with the client in Slack.
Next: Rory to check 2,000 oz at or above $3.00 at the 11-29 23:00 open and that small sizes look normal; rollback is delete the rule and restart.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1795797439395129

### billed-skew-rows — Billed skew rows at GCC vs billing counter
status: open · since: 2026-11-14 · last: 2026-11-26
State: GCC is the first install writing per-trade billed skew rows (billedskewprofiles, daily since 11-14). Andrew Morgan's 11-26 reconciliation vs the billing counter: they match on normal days, XAUUSD gap of about $766 at the 11-22 gold reopen (counter blank over the weekend) and an unexplained -$98.94 on 11-25. Andrew ruled billing uses the counter (PRICINGBENCHMARKMIDLIFETIMEPNL) as normal, reopen included; the rows are for slicing skew attribution, not a billing figure. Internal only; no client discussion.
Next: explain the 11-25 difference; roll out the writer to other installs on the fixed 26.4 build.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1795699496411099

### futures-contract-roll — UKOFUT-F price gap and futures month mappings
status: open · since: 2026-10-23 · last: 2026-11-26
State: On 11-26 01:22 UTC Carl reported UKOIL rejected: Finalto mapping UKOILH7 is LCOH7, which Finalto enabled that day but sends no prices on the Mahi session; Shyam Hari scheduled a resubscribe at the next EOD restart (a manual resubscribe would briefly drop all FINALTO pricing). Same pattern on 11-17: USOIL rejected because Finalto mapping USOILG7 (CLG7, Compass USOFUT-G) was subscribed before Finalto enabled it; Nathan Burch scheduled a resubscribe at the EOD restart and agreed GCC gives advance notice of intra-week contract openings (subscriptions only go out when the Finalto session logs on, normally the weekend restart). On 11-18 Carl flagged new silver contract SIH7, mapped to XAGFUT-H and resubscribed with CLG7. Earlier (10-23): UKOFUT-F had no price because Mahi was subscribed to expired LCOF6; Isaac Dann switched it to LCOF7 and proposed rolling all futures mappings (Brent, WTI, gas, metals, indices; still on 2026 contracts) so the two nearest contracts always price together; Nael agreed; needs a short Finalto gateway restart.
Next: Shyam to confirm LCOH7 pricing after the 11-26 EOD restart; Nathan to confirm CLG7 and SIH7 pricing; Isaac to confirm the broader futures mapping roll is applied.
Refs: https://mahifx.slack.com/archives/C09PNC1MFAA/p1792744200127579 https://mahifx.slack.com/archives/C09PNC1MFAA/p1794957744613579 https://mahifx.slack.com/archives/C09PNC1MFAA/p1794974329616059 https://mahifx.slack.com/archives/C09PNC1MFAA/p1795656162463219

### lp-position-split — GCC LP positions split across Finalto/LMAX
status: open · since: 2026-11-20 · last: 2026-11-24
State: On 11-24 Rory bounced the futs hedgers, left them off intentionally while aligning expiries, then set futs to broker temporarily while he reviews the existing config. On 11-20 Will Carter saw GCC's LP positions split Finalto +85k oz XAUUSD, LMAX -80.24k, clients (Dist) -9.96k, called it inefficient and worth getting ahead of; Rory said the only positions GCC trades outside Compass are Finalto fix requests (the daily adjustments) plus a manual trading book used to move positions between LPs; Will then confirmed the HOUSE book is in good shape (he had been looking at the parent book). On 11-23 Daria set expected book status to match actual for the Futs hybrids and asked Rory to check.
Next: Rory to finish the futs config review and restore hedging; check the Futs hybrid expected book status change.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1795173233350249 https://mahifx.slack.com/archives/C09QS1NUA80/p1795523722700339

### sharp-flow-hedging — Youssef: GCC flow "sharp" at LPs, order slicing
status: open · since: 2026-11-19 · last: 2026-11-19
State: Rory forwarded Youssef's overnight message (11-19): after talking to Amana's contact, Youssef says GCC's flow has looked sharp to its LPs since Friday 11-13 (LMAX occasionally, Finalto and its feeds, especially defensive), and wants a discussion with Mahi about how the hedger breaks volume into small pieces to use top of book and "machine guns" orders to the LP; he says fast hedge and short-term intervals are fine. Will Carter's reaction: this is fine because execution can now be tuned from GCC's side, but comms about Amana's view should run between Amana and Youssef.
Next: Mahi to respond to Youssef on the order-slicing question; Rory/Will to decide whether to tune hedger slicing.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1795076441863229

### finalto-execution — Finalto rejections, spikiness and hedger tuning
status: open · since: 2026-07-29 · last: 2026-11-18
State: Finalto fill ratio and rejects have swung. After Aug rejections and throttling (hedger stands down 5s after 500oz of Finalto rejects; LMAX stand-down between waves raised 200 to 500, lifting LMAX fills from 1-3oz to 10-200oz), Finalto removed GCC from its defensive (SOR) tag list and fill rate went from 9-22% to 85-87% with rejects 1,824/day to 12/day (Rory's 09-01 summary); CLIENTS_NET went from +$14.8k/wk to +$44.8k, and Will Carter reported an $80k week on 09-04. On 10-12 the manual Finalto hedger stopped firing because NOP was $87.65m vs an $80m cap; raised to $120m at Nael's request (LMAX limit $80m, $26.58m used). On 10-15 Rory saw Finalto XAUUSD TOB spiky since 10-13; on the 10-20 call Youssef and Nael agreed to an exploratory Infinox LP intro (not named to them) and said Finalto is being asked to widen spreads again and may add a third intermediate feed; GCC stays with Finalto for London fix access. On 10-22 Rory sent the intro email; Youssef objected that he was not told who it was first (bad Infinox stories). Andrew Morgan said to walk it back ("GCC's interests are our number 1"), so Rory will reply that there is no pressure, perhaps a catch-up later.
On 11-18 Rory bounced starfishFilePersisterExternalMarketData1, tracking Finalto's systematic feed in the DB.
Next: Rory to send the no-pressure reply to Youssef on the Infinox intro (do not push it); keep watching Finalto behaviour and the third feed.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1785352468874599 https://mahifx.slack.com/archives/C09QS1NUA80/p1792498517091019 https://mahifx.slack.com/archives/C09QS1NUA80/p1792663706559759 https://mahifx.slack.com/archives/C09QS1NUA80/p1795010103395349

### instrument-mappings — Instrument and spread requests
status: open · since: 2026-09-06 · last: 2026-11-18
State: On 11-18 09:11 UTC Nael asked Mahi to subscribe and map three Finalto instruments not yet mapped in Compass (XAUUCNH, XCUUSD, XALUSD); no reply visible yet. DOWUSD was indicative 09-06 to 09-07 because LMAX was not pricing it (pricing again 09-08). Nael then said the DOWJ spread (~150) was tighter than LMAX (~200); Rory widened the beta and then main DOWUSD spreads with Nael's OK and confirmed 09-08, so that is closed. Youssef asked to delete TONUSD on 09-15 (no liquidity) and Cameron Hughes removed it from the overrides; Nathan noted 09-21 the client has not been told it is done. A VIX proxy and an LMAX trade data request (08-25) remain open.
Next: Mahi to map and subscribe XAUUCNH, XCUUSD, XALUSD; tell Youssef TONUSD removal is done; confirm VIX proxy and LMAX trade data request status.
Refs: https://mahifx.slack.com/archives/C09PNC1MFAA/p1788764770364529 https://mahifx.slack.com/archives/C09QS1NUA80/p1789480193711279 https://mahifx.slack.com/archives/C09QS1NUA80/p1789973503309009 https://mahifx.slack.com/archives/C09PNC1MFAA/p1794993071759659

### high-var-sustain — High VaR alert sustain setting
status: open · since: 2026-11-17 · last: 2026-11-17
State: Cameron Copland posted internally on 11-17 that the High VaR sustain setting came to GCC with Saturday's 26.4 release; GCC generated 56% of all high VaR pages last week (122 of 218), mostly spikes of a few seconds. Suggested setting monitoring.criticalVarThreshold.sustainMs and clearHoldMs to 60000 (1 min), which on the last 4 weeks would cut GCC's alerts by about 98%. One acknowledgement reaction; not yet confirmed applied.
Next: apply sustainMs/clearHoldMs = 60000 at GCC if agreed.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1794916859626179

### inst-hedger-deploy — Inst hedger Puppet deploy left broken
status: open · since: 2026-10-30 · last: 2026-11-16
State: The Inst hedger deploy (CHG-2610-2Q0F, Infra-Deploy #640) failed at Puppet on admin-1 on 10-30 from a corrupt Puppet backup entry, so the arbHedgerInst1 Nagios check and nagios/nsca/collectd refreshes did not apply and the Puppet cron is off on both boxes. William Denny brought up hybridHedgerInst1 and arbHedgerInst1 anyway; after a PagerDuty alert Daria left them off on 11-01 as no trades showed under Inst house for the last week (the institutional stream, see insto-pricing, is not trading yet). Nathan logged it on the GCC wiki 11-02. After the 11-14 Compass upgrade Shyam Hari set the expected book state to off for hybridHedgerInst1 and arbHedgerInst1 (11-16 00:07 UTC) and for hybridHedgerPerps1 (11-15 22:43 UTC), so those hedgers stay down until Inst and perps flow start.
Next: Fix the Puppet backup entry and re-run the deploy; Daria to turn the Inst hedgers on when Inst flow starts (first Inst trades came 11-26, see insto-pricing; hedgers were bounced that day, still not live).
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1793380821002989 https://mahifx.slack.com/archives/C09QS1NUA80/p1793602997317929 https://mahifx.slack.com/archives/C09QS1NUA80/p1794787664562689

### pnl-drop-1116 — 2026-11-16 XAUUSD PnL drop, CP 700124
status: open · since: 2026-11-16 · last: 2026-11-16
State: At 05:46:20 UTC on 11-16 CP 700124 sold 3,000 oz XAUUSD into an already falling market; it was internalised and the hedger began selling out within 17 ms across Amana, Finalto and LMAX. Gold fell a further ~$8/oz while the long cleared, flat by 05:46:32, CLIENTS_NET -7.6k in 2 min. The High VaR alert and the Amana cancel-ratio alert (hedger IoCs cancelled in the fast market; Amana still filled 1,900 oz, cancel rate within its normal range) were the same event. Shyam Hari's analysis; no client discussion yet.
Next: none stated; watch 700124.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1794810189330639

### lmax-perps — LMAX perpetual futures integration (XAUUSD-PERP, BTC)
status: open · since: 2026-09-05 · last: 2026-11-15
State: Youssef asked on 09-05 to bring LMAX Perps (separate platform/FIX account, treated as a new LP) into Compass; Mahi needed material FIX/MD changes (deployed in the weekend maintenance window), LMAX conformance was approved by 09-16 (Justin emailed LMAX), a full release went out the weekend of 09-19/20, perps FIX/MD/hedger processes were added 09-25 to 10-01, and Youssef approved 0.1oz test trades which succeeded on 10-01. Depth widened to LMAX's full 6 layers on 10-01; Rory recommends spreads a bit wider than LMAX's. On 10-09 a mapping slip (XAUUSDPERP vs XAUUSD-PERP) was fixed and Nael's 0.1oz test trade hedged to LMAX_PERPS both legs; he asked to test BTC perps next. A 10-11 weekend dry run succeeded; hybridHedgerPerps1 and arbHedgerPerps are held off via expectedBookStatus overrides (Rory to revisit the arb hedger this week), so it is not live. On the 10-20 call Rory said perps are more or less ready pending his weekend config and pricing review. On 11-02 ~16:30 UTC an XAU-PERP test on the demo server used a live account and moved PnL; see perps-test-misroute. On 11-15 Shyam Hari set hybridHedgerPerps1 expected book state to off. GCC wants a dedicated channel with wider markups and weekend LR; the Saturday 12:00-13:00 GMT+3 maintenance window is agreed because perps run 24/7.
Next: Rory to finish config/pricing review, hedger config, BTC-PERP pricing/test and set a go-live date; GCC to fund the perps account.
Refs: https://mahifx.slack.com/archives/C09PNC1MFAA/p1788610242999719 https://mahifx.slack.com/archives/C09PNC1MFAA/p1790845208134599 https://mahifx.slack.com/archives/C09PNC1MFAA/p1793637180588499 https://mahifx.slack.com/archives/C09QS1NUA80/p1794782597326859

### volume-tier — Record volume week, NFP positioning and billing tier
status: open · since: 2026-11-06 · last: 2026-11-06
State: On 11-06 Will Carter called it a storming week; Rory said GCC trades over 2bn so far this week, which if repeated across the month reaches the next billing tier (above 6bn a month). Into NFP he saw nothing needing change ("pure dependence on the whales"); Will floated brokering to go low risk and Rory said he would raise it with GCC. Post-NFP the book took a ~5k PnL drop, with tag 4004532 flow a bit sharper than usual.
Next: Rory to raise the low-risk/brokering option with GCC; watch 4004532 flow.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1793969013807299 https://mahifx.slack.com/archives/C09QS1NUA80/p1793976030377669

### defensive-feeds — LMAX and Finalto defensive feeds and news hedging
status: open · since: 2026-08-19 · last: 2026-11-05
State: Will added a news hedging rule on 09-04 after a 26s window with no hedge at NFP; the hedger's News config went from 40s to 60s and added both defensive feeds on 09-11 (about +$17k on CPI). Nael approved Finalto defensive test trades 09-15; the first was rejected ("Account not enabled on the gateway", defensive session GCC_Brokers5) until Youssef supplied the right Finalto account id, and buy/sell succeeded 09-17, confirmed by both sides. On 09-21 Nael said two tags had been moved again to Finalto SOR, so William set up Finalto defensive in the pool, blacklisted tags 334380 and 700154 from core Finalto and added 334380 to the defensive-feed execution rules (Finalto defensive in executionMarkets 09-22). On 10-26 Nael said Finalto had moved tag 700154 from its defensive feed back to its main feed again and asked Mahi to mirror it; William made the change on the Finalto side and, per Nael, left the LMAX leg of 700154 on the LMAX main feed.
On 11-02 Nael asked to add tags 8000031, 4004152, 4002083, 4004357 and 4004482 to the defensive feed and move 4004072 and 700106 back to the main feed; Youssef said only Finalto (not LMAX) had changed them, Rory first asked if it applied to both venues, then corrected himself and adjusted. On 11-05 Nael asked to move tag 4004530 from the main feed to defensive; Rory actioned it. On 10-27 Finalto moved tag 4004532 to defensive and the mirror went wrong (see finalto-tag-blacklist).
Next: Rory to confirm the 11-02 tag moves are applied; watch for Finalto moving tags between feeds again.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1788519496962869 https://mahifx.slack.com/archives/C09PNC1MFAA/p1789470718891469 https://mahifx.slack.com/archives/C09PNC1MFAA/p1793024358924139 https://mahifx.slack.com/archives/C09PNC1MFAA/p1793872842787499

### perps-test-misroute — 2026-11-02 XAU-PERP demo test hit live LMAX
status: open · since: 2026-11-02 · last: 2026-11-02
State: From ~16:33 UTC on 11-02 Isaac Dann saw NOT_ENOUGH_FUNDS rejects on LMAX XAU perps and Rory asked Youssef about unexpected trades from tag 4012 with a sizeable PnL gain. It turned out Will Carter had tested the perps setup on the demo server with the wrong demo account, so orders went to live LMAX (about $5.5k equity lost on LMAX Perps; Will asked that the PnL be waived/written off). GCC confirmed no open LMAX perps position and Mahi flattened the books to undo the PnL spike. Will's review: the perps execution rules lacked their own section and trading account and defaulted to broker-first (agreed behaviour is internalise and hedge), and test trades had no yield profiles to show classifier routing; Isaac added the tag to partyToTradeTypeMapping. Will resolved it at 17:18 UTC: no open risk, system brought in line.
Next: finish yield profile setup for XAUUSD-PERP; Will to review sign-off and change-management procedures.
Refs: https://mahifx.slack.com/archives/C09PNC1MFAA/p1793637180588499 https://mahifx.slack.com/archives/C09QS1NUA80/p1793639896746729

### ld-network-incident — 2026-10-16 LD networking outage
status: watching · since: 2026-10-16 · last: 2026-10-20
State: No Slack activity since 10-20; downgraded to watching with the standby/server-provisioning reply and provider incident report still not visible. On 10-16 at 10:31 BST Liam Cordelle told GCC of a networking incident in Mahi's LD environment and advised failing over if possible. Liam said resolved at 12:30 (GCC confirmed stable 11:55); GCC had switched flow directly to its LPs and disabled Mahi as a provider meanwhile. Nael (12:39) said the connection was down about 2 hours, called it very disappointing after a long stable run, and asked for confirmation before re-enabling Mahi. Liam confirmed at 12:40 that the hosting provider had fixed it and that incident details would follow once the provider supplies them. Youssef (10-16, forwarded 10-19) is unhappy: GCC had fallbacks but as the broker bears the consequences; he recalls being steered to Mahi/Beeks, and now prefers to provision a main and a standby server on GCC's side (ThinkHuge) with Mahi access unchanged, asking whether a standby would have let Mahi fail over. Rory confirmed it was Beeks-related and on the 10-20 call promised a full operational review.
Next: Rory/Liam to answer Youssef on the standby/failover and server-provisioning proposal; send the provider's incident report; confirm GCC has re-enabled Mahi.
Refs: https://mahifx.slack.com/archives/C09PNC1MFAA/p1792143095130599 https://mahifx.slack.com/archives/C09QS1NUA80/p1792147398651509 https://mahifx.slack.com/archives/C09QS1NUA80/p1792417622069019 https://mahifx.slack.com/archives/C09QS1NUA80/p1792498517091019

### platform-ops — Stability, maintenance windows, access
status: watching · since: 2026-08-23 · last: 2026-10-11
State: Maintenance moved to Saturday 09:05 UTC (admin) and 09:25 UTC (trading) to fit the LMAX window at 12:00 GMT+3; Youssef agreed the window 09-07 (anything longer must be pre-scheduled with notice to GCC's clients). Liam Cordelle raised the no-weekend-support gap on 09-08 but dropped it as not significant once Rory showed the reboot only moved ~2h; GCC may want weekend support as perps go 24/7. Whitelist for Youssef's additional IP was requested and actioned 10-11.
Next: revisit weekend support if perps go live.
Refs: https://mahifx.slack.com/archives/C09QS1NUA80/p1787462534322929 https://mahifx.slack.com/archives/C09PNC1MFAA/p1789932675132249 https://mahifx.slack.com/archives/C09PNC1MFAA/p1791751897689189

### finalto-tag-blacklist — 2026-10-27 tag 4004532 blacklist rejects
status: closed · since: 2026-10-27 · last: 2026-10-28 · closed: 2026-11-30
State: No activity since 10-28; assumed resolved. Finalto moved tag 4004532 to defensive 10-27; Isaac Dann's blacklist change briefly blocked the client at Finalto on all instruments (~12:34-12:50 UTC), then was scoped to hedgers and reverted. On 10-28 Shyam Hari explained the tag is internalised and fast-hedged (lacks the Signal Follow/Broker classification the defensive rules need); Youssef said "keep as is".
Refs: https://mahifx.slack.com/archives/C09PNC1MFAA/p1793100261800059 https://mahifx.slack.com/archives/C09PNC1MFAA/p1793105234041459 https://mahifx.slack.com/archives/C09QS1NUA80/p1793105896213549 https://mahifx.slack.com/archives/C09PNC1MFAA/p1793223520570629

### compass-26-4-upgrade — Compass 26.4 upgrade (CHG-2611-542H)
status: closed · since: 2026-11-13 · last: 2026-11-14 · closed: 2026-11-20
State: Completed 11-14 (Amana tag solution included); no issue raised.
Refs: https://mahifx.slack.com/archives/C09PNC1MFAA/p1794567605273569 https://mahifx.slack.com/archives/C09PNC1MFAA/p1794679489112679

### lmax-price-outage — 2026-10-29 LMAX pricing gap
status: closed · since: 2026-10-29 · last: 2026-10-29 · closed: 2026-11-20
State: ~16 min LMAX gap on 10-29 recovered.
Refs: https://mahifx.slack.com/archives/C09PNC1MFAA/p1793285629414699 https://mahifx.slack.com/archives/C09PNC1MFAA/p1793285935629259

### lmax-xau-limit — LMAX XAUUSD max-position rejects
status: closed · since: 2026-10-26 · last: 2026-10-26 · closed: 2026-11-20
State: GCC raised its LMAX XAUUSD limit 10-26; no further rejects.
Refs: https://mahifx.slack.com/archives/C09PNC1MFAA/p1792985886827929 https://mahifx.slack.com/archives/C09PNC1MFAA/p1792990642060759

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
