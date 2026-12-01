---
slug: infinox
aliases: []
refs:
  vibepulse: ../VibePulse/.claude/clients/infinox.yaml
  billing: ../MahiProduct/data/billing/clients.json     # entry: infinox
  hosts: ../MahiProduct/data/client-hosts.json          # entry: infinox
  wiki: ../MahiProduct/wiki/clients/infinox.md
channels:
  internal-infinox: C01QGUXPKEY
  mahi-infinox: C022S6NL82D
contacts:
  - {name: "Clio Constantinou", role: "Infinox sales / risk liaison (FSC EU/CY)", confidence: low}
  - {name: "Georgia Tzyrkalli", role: "Infinox trading ops — arb classification, LR/classification queries; Echo access confirmed 2025-05"}
  - {name: "CH", role: "Infinox sales escalation contact — drives commercial asks (discounts, new LR profiles, crypto intro deal)"}
  - {name: "Kerim Horoz", role: "Infinox London dealing desk — toxic flow triage, LR config, order throttle queries; day-to-day ops contact"}
  - {name: "Sadiq", role: "Infinox trading ops — latency, tick-data and spread queries, MT4/MT5 config", confidence: low}
  - {name: "Andreas Lykotrafitis", role: "Infinox trading desk (night shift) — Echo training attendee", confidence: low}
  - {name: "Andreas Kazelas", role: "Infinox trading ops — Heavy/No LR and Toxic XAUUSD requests", confidence: low}
  - {name: "Aditya", role: "Infinox product/strategy head — Mahi bridge-deal advocate; reported leaving for RCX 2026-10", confidence: low}
last_catchup: 2026-12-01T08:12:39Z
status: active
---

## Now
Gold3X had no price from Sunday's open to ~04:40 UTC 10-26 (engine bug in geared session start tied to next week's US clock change; pricers restarted, ZD 23699), and Infinox then reported XAUUSD spikes Shyam could not see in Mahi's pricing; Infinox wants ticks to escalate to its bridge team.
Custom layered XAUUSD symbol (`XAUUSD.l`) was shelved on 11-02 (Clio: settled with the client, no need to proceed); Isaac's gold LR redesign (+$406k/month modelled, sent 10-21) awaits Infinox, and Isaac chased for an answer on 10-27; routine LR / classification support continues in #mahi-infinox.
Commercially: CH's crypto-intro deal is quiet since 10-14; no Slack activity 11-13..11-16. Sadiq asked for Echo access for two more users; Kate says Echo is now in Compass and they need Compass logins.

## Streams

### lr-profile-ops — Routine LR / execution-profile moves
status: open · since: 2026-05-12 · last: 2026-11-30
State: On 11-30 Georgia asked to add MT5_87985214_n/a to Heavy LR and Shyam added it by 06:54 UTC; on 11-27 Trading Ops asked to add MT5_c_b_88007889 and MT5_c_b_88009790 to No LL (Isaac agreed; completion not seen). On 11-25 at 10:04 UTC Trading Ops asked to add Live06_MT4__86058223 and Live06_MT4__86057612 to Heavy LR, then at 10:11 asked to swap them for the plain 86058223 and 86057612 tags; Cameron Hughes actioned both ("Done" 10:12). Earlier on 11-25 Andreas Kazelas asked for MT5_87018814_Centroid_3605629 to go on Heavy LR and Shyam said he will do it (completion not seen). On 11-24 Trading Ops asked to add MT5_plain_b_88009377 and MT5_plain_b_88010717 to No LL and Nathan confirmed it actioned. On 11-23 Sadiq asked about a "provider reject" error on Infinox's bridge logs; Isaac explained rate limit exceeded means one counterparty traded over its per-counterparty throttle, then found the last hour's rejects all came from MT5_plain_b_87954294 on the default 150/1000ms limit; Sadiq said no action needed. On 11-20 Trading Ops asked to add MT5_plain_b_87934952 (under no profile but receiving LR on some trades) to No LR and whether that means no LR ever; William added it and confirmed LR is capped at $0.01/M per the No LR rule. On 11-19 Trading Ops asked (and chased, 17:16-17:21 UTC) to remove MT5_87985214_n/a from any LR profile (thought to be under Toxic Harsher) and Isaac actioned it within ~8 minutes; at 20:58 UTC Andreas Kazelas asked for MT5_87018814_Centroid_2145765152 on Heavy LR and Nathan said he would action it (completion not seen). On 11-18 Andreas Kazelas asked for 14 more MT5_87018814_Centroid_* tags on Heavy LR and Kate confirmed done within ~7 minutes. On 11-02 Georgia asked whether MT5_87018814_Centroid_3623025 received LR; William confirmed it sits on the Heavy LR counterparty profile and earned $81/M of LR on XAUUSD flow (its only flow), and Georgia accepted. On 10-28 Andreas Kazelas asked for three MT5_87018814_Centroid accounts to go on Heavy LR and Kate said she would do it. Near-daily requests from Trading Ops to move counterparties between Heavy, Extra Heavy, Medium, Short LL, No LL and Toxic XAUUSD profiles, normally actioned within an hour or so by Isaac, Kate, Rory, William, Shyam, Nathan or Daria. On 10-21 two Centroid accounts went to Heavy LR and the 16 MT5_87952662_* accounts moved from Heavy to Extra Heavy LR (Isaac confirmed 19:38 BST) after Isaac modelled Harsher at 26 $/M, Heavy at 59 and Extra Heavy at 141 on their 30-day flow; one more Centroid account was added to Toxic XAUUSD on 10-22 (Isaac: will action), and MT5_3001867_VidaMarkets_80001857 went to No LL on 10-22 (William confirmed within 9 minutes). On 10-23 Trading Ops asked whether tags INF_MT5__87964749 / MT5_+_b_87964749 sit under a profile and to keep that client on No LR until further notice, and Andreas asked for MT5_87018814_Centroid_3623025 to go to Heavy LR (Kate: will do). On 10-26 Georgia asked whether MT5_87036249_ServiceCom is under any LR profile; Kate found it in none and unclassified, no action needed. Shyam notified that NZ support is on bank holiday Mon 10-26 (emergency cover; email support@ or phone). Medium-vs-Heavy rule order (10-15): rules apply top-down, Kate recommends exclusions first, then harshest to least harsh. Extra Heavy LR (05-21, CH request) and Gold3X profile exist.
Next: Georgia to review rule order and come back to Kate.
Refs: https://mahifx.slack.com/archives/C022S6NL82D/p1779345609246989 https://mahifx.slack.com/archives/C022S6NL82D/p1795121888831389 https://mahifx.slack.com/archives/C022S6NL82D/p1795208047955039 https://mahifx.slack.com/archives/C022S6NL82D/p1796021671016049

### drop-copy-session — PXM drop copy session schedule
status: open · since: 2026-11-27 · last: 2026-11-27
State: On 11-27 at 17:37 UTC Georgia reported an Infinox alert that the Mahi drop connection was disconnected. Isaac found XC130 and MahiFXMT4Bridge to FX_MT4_PXM_TRADES reconnected by 17:01; the long-standing Friday scheduled downtime is 16:59:55-17:00:05 UTC, probably meant to be New York time, and the sessions are analytics-only. Georgia supplied the PXM config (Fri 17:00:05-16:59:55, America/New_York).
Next: Mahi to amend the Mahi-side session schedule to match PXM.
Refs: https://mahifx.slack.com/archives/C022S6NL82D/p1795801049570519 https://mahifx.slack.com/archives/C022S6NL82D/p1795802105000419

### xau-x3-gearing — XAUUSDx3 / Gold3x pricing and abuse
status: open · since: 2026-07-21 · last: 2026-11-22
State: On 11-22 at 23:07 UTC Andreas Kazelas asked Mahi to check GOLD3X pricing after Sunday's open; Nathan found the same, pricing appeared by 23:11 and he explained XAUUSDx3 is configured to start pricing only at 18:10 NYT, so it does not price for the first 10 minutes of the open; Trading Ops accepted. Gold3x is built on the post-skew XAUUSD client price, amplifying skew 3x; David and Nathan concluded the fix is an unskewed source (buildGearedPricingNode), and riskPath forms its own mid so analytics.riskpath.formOwnMid would need to be per-instrument. A dedicated Gold3X toxic profile exists. On 09-18 Infinox reverted to a clean 3x and will re-add jitter jointly with Mahi. On 10-26 Andreas reported no Gold3X pricing; Shyam (internal) found none from Sunday's open until ~04:40 UTC, caused by an engine bug in the geared session start triggered by next week's US clock change (Sunday open check thought the session had not started, so no start price loaded); restarting pricers fixed it and Andreas asked for the reason (answered internally, ZD 23699). At 08:12 UTC CH escalated that clients still saw Gold3x frozen; Kate checked the FIX logs, found a live moving XAUUSDx3 price streaming to the PXM MT5 session with no gaps (08:15-08:21 UTC) and asked CH to check or re-subscribe the symbol in PXM; no reply seen. The permanent engine fix is not confirmed. The 07-20 Monday first-tick discrepancy was never closed out.
Next: CH to confirm whether Gold3x is unfrozen in PXM; Mahi to ship the engine fix before the US clock change and tell Infinox the cause; unskewed source fix and jitter re-introduction still unconfirmed.
Refs: https://mahifx.slack.com/archives/C022S6NL82D/p1784673730662679 https://mahifx.slack.com/archives/C022S6NL82D/p1793003403134579 https://mahifx.slack.com/archives/C022S6NL82D/p1795388869668559

### oct-value-add-report — October 2026 value-add report and email
status: open · since: 2026-11-17 · last: 2026-11-17
State: On 11-17 Will posted the October value-add report (PDF) and a client email draft in #internal-infinox, asking Kate to reply "signed off" or "hold" with a reason in-thread; no reply yet. Once signed off Kate sends the email herself to the senior contacts on the wiki page in the first week of the month, after the page-2 reviewer notes are removed.
Next: Kate to review and sign off or hold; send the email in the first week of December.
Refs: https://mahifx.slack.com/archives/C01QGUXPKEY/p1794917703589099

### fill-tick-queries — Execution, slippage and raw-tick requests
status: open · since: 2026-07-08 · last: 2026-11-16
State: On 11-16 Andreas Kazelas asked for XAUUSD tick-by-tick history for 08:55-08:57 GMT+2 and Kate delivered a B_CLIENTS tick CSV in-thread within about 20 minutes; he thanked the team (closed out; Kate also offered to look into whatever he is investigating, no answer seen). On 11-02 Georgia reported many XAUUSD spikes over the prior 2 hours; Kate checked 12:40-14:45 Cyprus time, found pricing aligned with the market and asked for spike times, and Georgia replied no further investigation was needed. On 10-28 Trading Ops asked which execution profile suits XAUUSDmini at 0.1-0.2 lots and what the Small Size Fast 10,000 Base Notional means; Isaac explained the rule applies only to orders of USD 10k or less, so 0.1-0.2 lots (~40-80k) hit mid size fast if under 50k, else the catch-all rule, and Trading Ops accepted. William also confirmed Mahi does not execute tag VIDA_MT5__21246122 (no delay). On 10-29 Clio queried a 0.12-lot XAUUSD stop-loss filled out of market (SL 4037, fill 4036.19 vs low 4036.81); Kate found Mahi's bid was 4036.79 and a client sell influx from 14:36:39 UTC depleted B clients liquidity so channel LR applied within its cap, and offered to review channel LR settings; on 10-30 Clio countered that a 0.12-lot order should fill at TOB. Also on 10-30 Trading Ops asked Mahi to verify an EURUSD tick (1.11871, then back to 1.1182) that stopped out a client and which they cannot find in their vantage feed; Nathan is looking. Infinox periodically queries fills and asks for raw ticks (XAUUSD 09-04, 07-15; EURUSD 10-09 on 10-13). On 10-23 Andreas reported an MT5 pricing issue 13:10:12-13:10:28 GMT+3 and Isaac supplied the XAUUSD Price Forensics tick CSV. On 10-26 Andreas reported many XAUUSD spikes (06:23-06:24 GMT+3 and 04:10-04:11 GMT) and asked for ticks; Shyam said Mahi's XAUUSD pricing looked clean at both times and no spikes were visible, ticks were being pulled, and Andreas replied he needs them to escalate to Infinox's bridge team. Rory delivered the EURUSD ticks (full day, then re-cut to 21:00 UTC 10-08..20:59 UTC 10-09) and confirmed bid_price_0/offer_price_0 is TOB. Will Carter noted internally on 10-15 that the reason behind the request is unknown and the team should not be blindsided on pricing; he has discussed it with Rory. Recent explainers: last-look start-vs-end fill rule (09-08), default LR profile burst mechanics for MT5_plain_b_87997401 (10-08).
Next: Kate to answer Clio on why 0.12 lots took channel LR rather than TOB and whether to review channel LR; Nathan to validate the 10-30 EURUSD tick; still unknown why Infinox wanted 10-09 EURUSD ticks (26.4 upgrade impact?).
Refs: https://mahifx.slack.com/archives/C022S6NL82D/p1791886436475979 https://mahifx.slack.com/archives/C022S6NL82D/p1794849543332179 https://mahifx.slack.com/archives/C022S6NL82D/p1794850862771619

### nfp-hero-moment — NFP value-add post to Infinox
status: open · since: 2026-11-06 · last: 2026-11-06
State: Will drafted a client-ready post on the 11-06 US payrolls release on Infinox's gold book (13:30-13:33 UTC) and posted it in #mahi-infinox at 14:51 UTC with Compass Price Forensics and Yield Profiles links, pitching predictive spread modulation with a replay of their own flow. Will's internal 15:48 correction says the first draft overstated volume and LR dollars about 3x (raw yieldprofiles double counted); the corrected figures are $157M of gold, LR ~$20k at $129/M against ~$2/M the hour before, skew ~$13k, ~$34k total. The client post as sent carries $157M, $129/M LR and $28/M skew, so it matches the corrected volume and rates. Open: confirm PXM_GU_CLIENTS is Infinox's own book ($8.6k of the skew), and who owns the predictive spread modulation replay the post promises. Justin confirmed the latest Compass UI was shipped 11-06.
Next: Mahi to name an owner for the spread modulation replay on Infinox flow; confirm the PXM_GU_CLIENTS attribution.
Refs: https://mahifx.slack.com/archives/C01QGUXPKEY/p1793976608090879 https://mahifx.slack.com/archives/C01QGUXPKEY/p1793980095852719 https://mahifx.slack.com/archives/C022S6NL82D/p1793976677123399

### lr-redesign — B_CLIENTS XAUUSD LR redesign proposal
status: watching · since: 2026-10-20 · last: 2026-10-27
State: (Watching: quiet since 10-27, awaiting Infinox answer.) After Trading Ops asked why Toxic XAUUSD Harsher earned little LR, Isaac proposed (10-21) a gold-only channel Burst cut from $8.5M to $2M, a $5/M cap on Default, and Volume Multiplier 5 on Signal Follow, Dynamic Broker, Dynamic Fast Hedge and Centroid, leaving manual profiles untouched. Backtest on 21 Sep-20 Oct says directional flow rises from 2.9 to 10.7 $/M, benign flow falls from 2.5 to 0.15 $/M and total LR goes from $705k to $1,056k a month (+$406k, CI $215k-$566k), matching production on 97-99% of fills; caveats are no client behaviour change and FX/XAG not modelled. Root cause of weak Harsher: the MT5_87952662 flow fans out over ~48 suffixed IDs with per-ID buckets, and small tickets rarely pass the first 100 oz tier. Infinox asked for the full settings, got them in-thread, and said on 10-21 they will review and revert; no reply seen, and Isaac chased in-channel on 10-27 (14:19 UTC) asking for updates on implementing the LR changes.
Next: Infinox Trading Ops to answer Isaac's 10-27 chase and revert; Mahi applies the rebased, schema-validated config only after their go-ahead.
Refs: https://mahifx.slack.com/archives/C022S6NL82D/p1792578729447559 https://mahifx.slack.com/archives/C022S6NL82D/p1793110786085069

### auto-classification — Automated classification exclusions and LR-by-classification
status: watching · since: 2026-07-15 · last: 2026-10-15
State: Infinox repeatedly asks to pull accounts out of automated classifications. Today Georgia asked to remove four accounts (MT5_plain_b_87031851, MT5_CN_.a_b_87946548, MT5_CN_Standard_b_88000123, MT5_CN_.a_b_87953449) from Arbitrageur and "Unclassified Big XAUUSD"; William blacklisted them from Arbitrageur per Tenant profile, then said the Big XAUUSD rule should not hit them since they already carry a classification, and offered to whitelist a fixed classification. Georgia says some trades still executed under Unclassified Big XAUUSD and wants them excluded. Earlier: Centroid_* accounts excluded from Automated Classification (07-15); classifier auto-rehabilitates CPs that are profitable for the book over 24h (10-06); LR rules can use classification criteria (07-23).
Next: (watching, quiet since 10-15) William/Mahi to reconcile why Big XAUUSD fired for classified accounts and reply to Georgia.
Refs: https://mahifx.slack.com/archives/C022S6NL82D/p1784122243791649 https://mahifx.slack.com/archives/C022S6NL82D/p1791239276076609 https://mahifx.slack.com/archives/C022S6NL82D/p1792065605339689

### crypto-intro-deal — CH crypto business for broker intros
status: watching · since: 2026-10-06 · last: 2026-10-14
State: CH offered Mahi Infinox's crypto business, with help towards an Infinox crypto licence, if Mahi introduces 2-3 brokers to take the liquidity. Isaac's view: start with XBT and XET, crypto skew PnL maybe 20k-100k p/m, 24/7 XAU raised but not pursued. On 10-14 Isaac said the plan is to introduce CH to Youssef at GCC; Will thinks the candidates are Amana GCC plus one more, preferring brokers without horrendous flow who are flexible and not too big. Velocity was floated earlier.
Next: (watching, quiet since 10-14) Isaac and Will to settle 1-2 more broker candidates and make the intros.
Refs: https://mahifx.slack.com/archives/C01QGUXPKEY/p1791283923202179 https://mahifx.slack.com/archives/C01QGUXPKEY/p1791994970744929

### compass-26-4-upgrade — 26.3 to 26.4 upgrade and LDN infra move
status: watching · since: 2026-10-08 · last: 2026-10-09
State: Infinox was upgraded from Compass 26.3 to 26.4 over the weekend of 10-09 (approved at RC #7223/#7224, restart at the weekend, monitored over the open); Infinox opted out of the PSM overlays, so no pricing change was intended. A separate infra change moved "infra main" to LDN on 10-09. No post-upgrade fallout reported in channel; the Sadiq EURUSD tick request on 10-13 may be related (see fill-tick-queries).
Refs: https://mahifx.slack.com/archives/C01QGUXPKEY/p1791483335954819 https://mahifx.slack.com/archives/C01QGUXPKEY/p1791558221851879

### pxm-latency — XAUUSD fill latency dispute with PrimeXM
status: watching · since: 2026-10-01 · last: 2026-10-06
State: Infinox says the 2026-09-28 12:04 UTC XAUUSD fill reflects a price about 400ms stale. Mahi (Isaac, Rory): order arrived 12:04:08.138, filled .220 (82ms, within 75-100ms last-look), publishing was normal, Tag 52 is 1-4ms after TransactTime and PXM-to-Mahi sessions average 0.25ms. PrimeXM replied its "received" time is bridge processing time, with delays of up to 381ms across 12:04:07.9-14.5, so the gap sits after Mahi hands off.
Next: Infinox Trading Ops to ask PrimeXM what accounts for the arrival-to-processing delay; they said on 10-06 they would revert. Nothing since; downgraded to watching (quiet >30d).
Refs: https://mahifx.slack.com/archives/C022S6NL82D/p1790862218777389 https://mahifx.slack.com/archives/C022S6NL82D/p1791251845973249

### echo-compass-access — Echo / Compass logins for new Infinox users
status: closed · since: 2026-10-26 · last: 2026-10-28 · closed: 2026-11-30
State: No activity since 10-28; assumed resolved. On 10-28 Trading Ops asked for Compass access for a further user (Andreas Sofocleous); Isaac found a user already exists and Trading Ops asked for a password-reset link by email. Earlier, Sadiq asked for Echo access for Dmitrii Ponomarev and Alain Saad; Kate replied Echo pages are now integrated into Compass, linked the yield profiles and price forensics screens, and noted neither user has a Compass login yet.
Refs: https://mahifx.slack.com/archives/C022S6NL82D/p1792999339513029 https://mahifx.slack.com/archives/C022S6NL82D/p1793197137096099

### index-cfd-spikes — LP-driven spikes on indices and CFDs
status: closed · since: 2026-05-20 · last: 2026-09-18 · closed: 2026-11-18
State: No activity since 09-18; assumed resolved. Recurring client complaints about spikes and wide spreads on US30, NAS100, SPX500, JPN225 and BTCUSD, traced to Vantage and B2Broker feed quality; Mahi mitigates via benchmarking and pricing tweaks, most recently lower-quantity rungs (500/1k/2k/4k) for JPN225, implemented 09-18. Vantage's off-market opening ticks (07-13) led Shyam to offer a ~1s indicative suppression, which Infinox never decided on; the BTCUSD B2B/Vantage identical-feed question (07-02) was left unresolved.
Refs: https://mahifx.slack.com/archives/C022S6NL82D/p1779259961824069 https://mahifx.slack.com/archives/C022S6NL82D/p1789687354550679

### billing-invoices — Unpaid invoices, discounts and volume fee
status: closed · since: 2026-07-02 · last: 2026-09-11 · closed: 2026-11-16
State: After the 07-01 SPX500 feedback-loop incident CH asked for a ~$350k three-bill discount, which Mahi declined (offering a walkthrough and divergence alerting). In August David gave a one-off $40k discount and waived the $25k volume-threshold fee (volume 179/194/191bn May-Jul). Infinox was two invoices behind; on 09-11 their finance asked for patience pending a payment plan, with David expecting settlement the next payment run. Whether the 10% bridge discount still applies is unanswered. No activity since 09-11; assumed resolved.
Refs: https://mahifx.slack.com/archives/C01QGUXPKEY/p1782992001195759 https://mahifx.slack.com/archives/C01QGUXPKEY/p1789118720343269

## Arc
- 2026-05-15 — Lazaros Zografopoulos (trading desk, arb classification oversight) left Infinox
- 2026-05-21 — Extra Heavy LR profile created at CH's request; volume multiplier doubled 05-22
- 2026-06-19 — Infinox Global left #mahi-infinox; staff now use the Infinox Capital Slack account, channel unaffected
- 2026-06-23 — Infinox reported in advanced talks to acquire Admirals
- 2026-07-01 — SPX500/US30 feedback loop via PXM XCore (Mahi price echoed on 7 LP streams); CH claimed 50+ Insti clients hit; formal incident report sent
- 2026-07-02 — CH asked for a ~$350k discount after the incident; declined
- 2026-07 — recurring skew arbs on EURUSD, USDJPY, EURGBP, AUDUSD mitigated by reducing skew and tightening badCheck; no realtime arb detection
- 2026-07-30 — FI PnL flat two weeks after signal dropped from registry in 07-16 release; Shyam re-added it
- 2026-08-24 — $40k one-off discount and $25k volume fee waived
- 2026-09-21 — Infinox rebrand coverage in trade press
- 2026-10-07 — Aditya, Mahi's bridge-deal advocate at Infinox, reported leaving for RCX
- 2026-10-09 — Compass 26.4 upgrade and LDN infra move
- 2026-10-16 — LD hosting network incident; Infinox unaffected, resolved same day
- 2026-10-19 — Infinox requested a custom layered XAUUSD symbol; pricer and channel built 10-20, shelved by Infinox 11-02
- 2026-10-21 — Mahi proposed a gold LR redesign (+$406k/month modelled); Infinox reviewing
