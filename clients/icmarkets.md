---
slug: icmarkets
aliases: [icmarkets-crypto]
refs:
  vibepulse: ../VibePulse/.claude/clients/icmarkets.yaml
  billing: ../MahiProduct/data/billing/clients.json     # entry: icmarkets-crypto
  hosts: ../MahiProduct/data/client-hosts.json          # entry: icmarkets
  wiki: ../MahiProduct/wiki/clients/icmarkets-crypto.md
channels:
  internal-ic-markets: C07TZ00FK1Q
  mahi-ic-markets: C07UBJNUWG1
contacts:
  - {name: "Pavlos Elpidorou", role: "IC Markets Head of Market Risk (Compass/Echo user); approves LR/spread/hedging changes"}
  - {name: "Karam Abo Qoura", role: "IC Markets risk/analytics; defensive-tag requests, LR/last-look asks, news-event latency complaints"}
  - {name: "Harry Politis", role: "IC Markets; asks for per-account execution/LR reviews", confidence: low}
  - {name: "Nouri Dalati", role: "IC technical/infra contact; FIX routing, China crypto connection, in-house account checks"}
  - {name: "Chi-Loong Ho", role: "IC technical; connection audits, price failover (maker pool)", confidence: low}
  - {name: "Andreas Charalampous", role: "IC; reports BTCUSD/MT5 server incidents, joined 2026-08-13", confidence: low}
  - {name: "Savvas Savva", role: "IC; reported BTCUSD rejections 2026-09-07", confidence: low}
  - {name: "Xenofon Neokleous", role: "IC; spread/slippage queries (XBTUSD), joined 2026-08-13", confidence: low}
  - {name: "Elbekjon Kh", role: "IC; slippage query 2026-08-31", confidence: low}
  - {name: "Angus", role: "IC senior decision-maker above Pavlos on commercial sign-off; surname not seen", confidence: low}
  - {name: "Kyriakos Hatzikyriakos", role: "IC; requested toxic account list and Compass/Echo access; on 24 Nov asked for monthly BTCUSD skew PnL Jan-Oct to brief IC management", confidence: low}
  - {name: "Vasilis", role: "IC; sat between Pavlos and Angus on commercial sign-off; left IC 2026-11-19 (per LinkedIn) to join Oanda and FTMO Group as CRO; surname not seen", confidence: low}
  - {name: "Joanna Theophanous", role: "IC ops/client-side contact", confidence: low}
  - {name: "Dimitrios Lambrou", role: "IC; joined 2026-05-18, role unknown", confidence: low}
  - {name: "Konstantinos Haitas", role: "IC; Compass/Echo access via Kyriakos, role unknown", confidence: low}
  - {name: "Neophytos Poullou", role: "IC; joined 2026-06-11, role unknown", confidence: low}
  - {name: "Andreas Xenofontos", role: "IC; joined 2026-07-02, role unknown", confidence: low}
  - {name: "Kok Hou Chan", role: "IC; joined 2026-08-03, role unknown", confidence: low}
  - {name: "Marios Christofidis", role: "IC; joined 2026-09-14, role unknown", confidence: low}
  - {name: "Harries Hingco", role: "IC; joined 2026-09-01, role unknown", confidence: low}
  - {name: "Joshua Yiap", role: "IC; joined 2026-08-24, role unknown", confidence: low}
last_catchup: 2026-12-04T08:13:23Z
status: active
---

## Now
IC's crypto (XBTUSD) B-book is Mahi's live product; renegotiation is tense (contract to 27 May, downgrade refused 9 Nov, Angus silent, Vasilis left IC 19 Nov), so every reply carries value-add. On 24 Nov Kyriakos asked for monthly BTC skew PnL Jan-Oct for IC management; Will sent a value-add page and Kyriakos called it very helpful.
Aug-Nov value-add report signed off by Isaac 1 Dec; email due first week of Dec. On 2 Dec Kyriakos asked for a monthly one-pager; November ($3.77M, $74.02/M, PSM held back) went to the shared channel. The Pepperstone-style XBTUSD skew retune went live on IC NYC 3 Dec (replay +40%); 1h and 6h reads are well ahead, verdict at day 7. Internal plan: admit the April skew-ceiling cut (conservative arb settings) and step it back up with replays. Isaac Dann is primary quant lead.
Open: weekend BTCUSD cancels RCA (skew hit -$110.9K), the 23 Nov cancel flurry (APN price drop), CNH secondary-hub restart unconfirmed, Toa retirement WAN cutover unconfirmed.

## Streams

### xbtusd-skew-retune — Retune IC XBTUSD skew sizing on the Pepperstone pattern
status: open · since: 2026-12-01 · last: 2026-12-03
State: Live on IC NYC since 3 Dec 09:09Z (pricer1/pricer2 XBTUSD only; base-spread lean 0.45 to 0, price-move weights doubled, cap $11 to $20, top-of-book limit $20 to $100). The change-verification routine flagged that the ap-east-1 export showed the same rule edit; Isaac replied ap-east-1 does not price from it, so NYC carries the verdict. Reads on the billing counter: 1h XBTUSD $8.34/M to $28.58/M, 6h $11.34/M to $21.00/M while control stayed flat; nothing near the revert condition (7d read below prior week with control holding, or a negative 1d read on normal volume). Rollback import ready. Pre-launch evidence: full-week engine replay (16-20 Nov) shows skew PnL $43/M to $60/M (about +$116k, +40%), ahead every day, matching the fixed-flow backtest (+$106k); time the quote sits through the reference book (the arb exposure measure) falls from 72% to 60% (replays hold client flow fixed). Follows the plan to step the skew ceiling back up (btc-skew-value-add-page).
Next: 1d read Fri 4 Dec 09:09Z, verdict at day 7 (10 Dec); revert if the condition trips.
Refs: https://mahifx.slack.com/archives/C07TZ00FK1Q/p1796140614440689 https://mahifx.slack.com/archives/C07TZ00FK1Q/p1796312263577579

### commercial-renegotiation — Renegotiation phase and decision-maker mapping
status: open · since: 2026-08-17 · last: 2026-12-03
State: IC is under renegotiation (Will, Oct 15) and every communication should show value-add. Angus stays "at 30,000 feet" and defers XAU detail to Pavlos, whom Nicola reads as influencer rather than decision-maker. Crypto full licence is live (12 months from May); XAU 24/7 and weekend pricing are the open levers. On 5 Nov Will posted an email for Angus ("before anything gets switched off", suggesting IC may be weighing termination): Aug-Oct crypto value-add $7.07M on $166.91bn ($42.37/M; $4.97M LR, $2.10M skew), with asks for a PSM replay, passive hedge or internalising the scaled counterparty, and a weekend gold and EA flow cut. Cooney had already gone back to Angus. On 6 Nov Will posted an NFP client note offering a call and PSM replay; corrected figures cut Dave's Angus note from ~$35k to ~$22k. On 9 Nov Cooney politely refused IC's request to downgrade the contract (valid to 27 May) and committed to keep making IC money. On 17 Nov Will posted the Aug-Oct report and email draft for Isaac to mark "signed off" or "hold"; on signing, Isaac emails IC's senior contacts in the first week of the month. On 18 Nov Cooney reported silence from Angus since her push-back and suggested helping the IC people who engage on the channel. On 19 Nov Will saw on LinkedIn (unconfirmed by IC) that Vasilis, between Pavlos and Angus on sign-off, left IC for Oanda and FTMO Group as CRO, so the sign-off chain needs re-mapping. On 1 Dec Will posted the Aug-Nov report and email draft (replacing the unsigned Aug-Oct one) and Isaac replied "Signed off" the same day. On 3 Dec Will asked Kyriakos whether he got the email; Kyriakos confirmed he and Pavlos did (in seminars all day, hence the delay), so the report reached IC working level; Angus response still unseen.
Next: Angus to respond to the 5 Nov email and the Aug-Nov report; re-map the IC decision chain; Dave to correct ~$35k to ~$22k; watch for incidents IC could use to exit; walkthrough call offered, no date.
Refs: https://mahifx.slack.com/archives/C07TZ00FK1Q/p1786983558369939 https://mahifx.slack.com/archives/C07TZ00FK1Q/p1794991094746389 https://mahifx.slack.com/archives/C07TZ00FK1Q/p1795099084092659 https://mahifx.slack.com/archives/C07TZ00FK1Q/p1796303948658079

### si-book-risk-origin — Unexpected SI Book risk on IC, origin being confirmed
status: open · since: 2026-11-26 · last: 2026-11-26
State: On 26 Nov Will spotted SI Book risk on IC ("something strange"); Andrew thought it had been there a while. Will's working read is that it is just B-book risk, so once its origin is confirmed it can move back to the B Book. Andrew noted skew rose from $27/M to $41/M this week.
Next: Will to confirm the origin of the SI Book risk, then move it back to B Book.
Refs: https://mahifx.slack.com/archives/C07TZ00FK1Q/p1795696791593839 https://mahifx.slack.com/archives/C07TZ00FK1Q/p1795697067211149

### btc-skew-value-add-page — Monthly BTC skew PnL page for IC management (Kyriakos)
status: open · since: 2026-11-24 · last: 2026-12-03
State: On 2 Dec Kyriakos said he had shown IC the extra PnL from the Mahi site and they were fine with it, and asked for a simple monthly one-pager for management; Will agreed (cc Angus) and posted the November page: $3.77M on $50.95bn, $74.02/M (pricing $1.52M, liquidity reduction $2.25M), the new monthly format sent on the 1st with per-recipient links. PSM was pulled from the page after Isaac found the risk-reporting counter unusable for November (misses drift widening before the 23 Nov config fix, then counts gateway copies at ~5x fills; fill-based $509k, $9.95/M); it returns once the reporting fix is deployed and PSM Explorer is client visible. Will asked which deploy carries that fix. Will posted the figure in #mahi-ic-markets and Kyriakos thanked him; on 3 Dec Kyriakos confirmed he and Pavlos received the email. Earlier: on 24 Nov Kyriakos asked for monthly BTCUSD skew PnL Jan-Oct for IC management; Will built a value-add page (skew $9.01M, $20.55/M on $438bn; LR $9.61M; just under $19M total) after an internal review (Andrew, Isaac, Cameron Hughes), and Kyriakos called it very helpful. Review found skew's share of edge fell after the XBTUSD skew ceiling was cut 10,000 to 2,000 on 13 Apr (reason unrecorded) and cut again on 14 Aug; Pepperstone runs 2-3x the skew share. Plan is to own it as conservative arb settings and step the ceiling back up with replays (see xbtusd-skew-retune).
Next: Isaac to say which deploy carries the reporting fix, then PSM goes back on the page; November email delivered (confirmed 3 Dec); Isaac to confirm what triggered the 13 Apr and 14 Aug cuts, then replay ceiling steps on IC fills; check IC can open Compass links; confirm Beta PSM is quoting.
Refs: https://mahifx.slack.com/archives/C07TZ00FK1Q/p1795518208291779 https://mahifx.slack.com/archives/C07TZ00FK1Q/p1795695878192099 https://mahifx.slack.com/archives/C07TZ00FK1Q/p1796303948658079 https://mahifx.slack.com/archives/C07UBJNUWG1/p1796220199093139

### toa-to-mahi-central — Move IC pricer feed from Toa to Mahi Central Tokyo
status: open · since: 2026-10-28 · last: 2026-11-25
State: The Tokyo reference feed moved from Toa to Mahi Central (MC) Tokyo in the Thu 29 Oct 16:00-16:30Z window (CHG-2610-NGD1, approved by Liam 16:10Z; scope grew and it completed, band red, recorded after the fact). MC Tokyo now prices all 16 instruments IC used from Toa, and IC's NYC and HK receivers read it (HK over MC's public IP, firewall opened for IC HK only). MC TKY now counts as live production. Wintermute is already primary, so the feed is for normalisation basis only. James still plans the Sat 31 Oct 10:00-11:00Z WAN cutover (CHG-2610-HSJB) and to stop the Toa box once IC is off it; a Toa backup route can be re-added after (up to ~60 min downtime). Follow-up (29 Oct): OKX sits in APNE1, so MC needs a local OKX feed or it is a TK-HK-TK round trip (James). Liam thinks IC's Asia box may need rebuilding or be unnecessary if Mahi does no risk management for IC again, and failover needs discussing with IC, though the commercial position is unclear.
Next: James to confirm the Sat 31 Oct WAN window ran (no Slack signal seen) and, on 25 Nov, asked internally whether the Toa Tokyo box (`toa-apnortheast1-prod-pri-1`) can be killed now that pricing cut over to the new TKY box (no reply seen by 26 Nov); local OKX feed for MC TKY; decision on IC's Asia box and failover (Liam, Isaac, no owner or date seen).
Refs: https://mahifx.slack.com/archives/C07TZ00FK1Q/p1793201975033619 https://mahifx.slack.com/archives/C07TZ00FK1Q/p1795616201746279

### account-reviews — Per-account execution/LR reviews and defensive tags
status: open · since: 2026-08-19 · last: 2026-11-24
State: IC regularly asks (latest: on 24 Nov Karam asked to add tag 8153947 to the sharper depletion profile; Rory actioned it, noting $52.9M XBTUSD since 9 Nov, depletion earning $115/M but flow running $508/M against the book over 8 minutes, a risk question, and pitched the classifier and a hedging profile (replay first); before that Karam asked on 6 Nov to switch tag 8009966 to a sharper defensive feed with LR last look; Cameron Hughes agreed and reported done) Mahi to review specific accounts or add tags to the defensive profile (Aug batches actioned). Harry's 2026-10-02 request on 8120817 was answered the same morning (Rory: LR stepped up with volume, markouts steady for 30s) and Harry will keep monitoring. For cTrader account 6165669 (2026-09-09) Nathan found clean fills ($21.67m over 159 orders, ~$1.41k extra LR, $65/M), a pattern that looks like VWAP avoidance, and offered a custom counterparty LR profile. Savvas's 2026-09-07 BTCUSD rejections were an auto-flagged arbitrageur account, manually rehabilitated by Isaac; Elbekjon's 2026-08-31 slippage was a Dynamic Arbitrageurs continuity-pool fill plus markup. Sep 10 drop-copy trades for MT4S27_270073080 were an in-house group with no live trading (Nouri). An account Cooney found exploiting the over-skew was not auto-classified as an arber (logged on the wiki 2026-09-14).
Next: Karam to answer Rory on hold-risk vs hedge for 8153947 and a Compass walkthrough this week. Re-opened 2026-11-09 on Karam's 6 Nov tag request. Harry to say whether 6165669 should get a custom counterparty LR profile (offered 2026-09-10, no reply seen).
Refs: https://mahifx.slack.com/archives/C07UBJNUWG1/p1789037279787749 https://mahifx.slack.com/archives/C07UBJNUWG1/p1790932086942509 https://mahifx.slack.com/archives/C07UBJNUWG1/p1793997657478949 https://mahifx.slack.com/archives/C07UBJNUWG1/p1795521009116759

### hero-moments-value-add — Value-add evidence for IC (hero moments, Price Forensics)
status: open · since: 2026-10-08 · last: 2026-11-23
State: Andrew Morgan's value-add-moments scan found 10 positive moments (nine LR, one skew) and six learning windows (report 2026-10-08); Client sharing is gated on attribution and IP-filtered evidence. Andrew is adding sentiment scoring and a daily hero-moments routine. On 6 Nov the first live example went out in #mahi-ic-markets: Will's NFP note with Price Forensics and Yield Profiles links (skew $400/M and LR $185/M over the print), earlier NFPs read skew $23-89/M. On 20 Nov Isaac posted a weekly value-add summary to IC ($935k on $12.8B, 73 $/M: LR $528k, FI $389k, PSM $18k; BTC $893k), crediting the weekend BTC sell-off for IC's two biggest days of November, and pitched full PSM to quote a tighter headline spread. On 23 Nov Isaac corrected that weekly note (signal widening alone added $139.1k, earned on 10.7% of BTC flow while the spread was widened 1.5% of the time) and fixed the PSM counter: the LP-DRIFT-MIN widening rule was conditioned on the pricers only, so risk reporting fell back to a code default and understated PSM (13-20 Nov XBTUSD B_CLIENTS_NYC house-side: counter $16k, 1.3 $/M vs $139k, 11.0 $/M from fills); condition widened and risk reporting bounced ~11:05Z, no pricing change. A second hero note followed after a BTC move: over ~3.5 minutes LR added ~$8k (~$180/M), skew flat, PSM $3.2k on $43.7M (73 $/M).
Next: Andrew to sanity-check findings before client delivery; Isaac to propose Slack-plus-dashboard delivery; Isaac to send a call time next week on the full-PSM backtest of this week's flow.
Refs: https://mahifx.slack.com/archives/C07TZ00FK1Q/p1791453279474879 https://mahifx.slack.com/archives/C07UBJNUWG1/p1793974562043839 https://mahifx.slack.com/archives/C07UBJNUWG1/p1795194037190189 https://mahifx.slack.com/archives/C07TZ00FK1Q/p1795446082588189

### apn-arber-cancels — Cancel flurry on BTC move, APN price dropped
status: open · since: 2026-11-23 · last: 2026-11-23
State: During the 23 Nov BTC move Will saw a flurry of cancels (looks like retries) on XBTUSD, with a Price Forensics view. Isaac's read: arber cancels because the APN price dropped and there was no continuity price; he is reviewing. Resembles the 31 Oct weekend continuity-pool failure; unconfirmed.
Next: Isaac to finish the review and say whether the continuity pool needs another source.
Refs: https://mahifx.slack.com/archives/C07TZ00FK1Q/p1795445766874359 https://mahifx.slack.com/archives/C07TZ00FK1Q/p1795446702508219

### cnh-secondary-hub — IC secondary crypto hub connecting to the wrong CNH sessions
status: open · since: 2026-11-07 · last: 2026-11-16
State: On Sat 7 Nov Xenofon (IC) asked about a Mahi_Crypto_CNH adapter that would not connect on IC's secondary hub. Justin found its settings were copied from the primary (primary CompIDs, refused), then duplicate-login and sequence errors followed because two makers shared the same secondary CompIDs; Isaac's review (9 Nov): the secondary hub already existed and the primary was never changed; he issued dedicated secondary CNH sessions (live after a Mahi restart, window left to IC). On 10-11 Nov Aliki asked for two IPs to be whitelisted; Isaac said none needed (same routing as NY secondary) and IC agreed to a weekend restart. On 16 Nov Aliki asked whether the CNH connection was enabled on the secondary; Shyam said he will check, so the restart is unconfirmed.
Next: Shyam/Isaac to confirm the CNH secondary connection is enabled and whether the weekend restart ran; connection test afterwards.
Refs: https://mahifx.slack.com/archives/C07UBJNUWG1/p1794036051196599 https://mahifx.slack.com/archives/C07TZ00FK1Q/p1794209089617619 https://mahifx.slack.com/archives/C07UBJNUWG1/p1794384389095309 https://mahifx.slack.com/archives/C07UBJNUWG1/p1794812329672739

### connectivity-incidents — Outages and MT5/BTCUSD incident queries
status: open · since: 2026-09-01 · last: 2026-11-13
State: Beeks BGP outage 2026-09-01. On 2026-09-21 a TK-NY link failed (AWS maintenance, single-redundancy); IC failed over to HK, resolved ~15:07; dual-redundancy with Beeks (~GBP 500/month) and AWS notice alerting have no named owner. ap-east-1 pricers have prioritisePrimaryMarkets disabled via a NYC override as LP1 is not proxied there. IC (Andreas) reported client complaints on 2026-09-19; William Denny found no Mahi-side gap and suspected an MT5 Server 3 / OneZero hub outage, asking IC for journals and hub logs on Sep 23. The 26.4 release on 2026-10-09 overran to 21:51 UTC and signalProcessFXFI1 on ny-trading-2 then hit the 150k node cap, raised to 200k (ZD-23625). Tokyo-NY failover tests ran 6 Nov (CHG-2611-VPWA, rolled back 22:11Z) and 13 Nov (CHG-2611-DHA8, closed 14 Nov) with no impact reported.
Next: IC (Andreas) to supply MT5 S3 journal and OneZero hub logs (no reply seen); Beeks dual-redundancy decision not seen; Analytics to explain FXFI1 graph growth (ZD-23625).
Refs: https://mahifx.slack.com/archives/C07UBJNUWG1/p1789999684236149 https://mahifx.slack.com/archives/C07TZ00FK1Q/p1790579141187729 https://mahifx.slack.com/archives/C07TZ00FK1Q/p1793966067405519 https://mahifx.slack.com/archives/C07TZ00FK1Q/p1794587471601919

### arb-classification-rehab — IC XBTUSD price complaint, arb tier and rehabilitation changes
status: open · since: 2026-11-09 · last: 2026-11-23
State: On 9 Nov Xenofon (IC) complained of many XBTUSD execution-price complaints (example trade 012dswyjkbj, CP 7418227, ~$15 below mid vs IC's quotebook). Isaac found the CP had been classified as an arbitrageur after a weekend (31 Oct-1 Nov) in which its market IOCs were rejected by last look at -$915/M 1m markout (14,656 rejects, $16.4M); he corrected Will's draft view that this was a ~$15k book loss (it is markout on rejects, fills ~flat). Isaac blacklisted the CP from the classification, cut the arb markup, lowered the volume minimum for rehabilitation, and manually rehabilitated 39 logins (list posted); 230032135 was auto-rehabilitated, 7310462 was never in the pool. Xenofon thanked him, then on 10 Nov asked whether 6069775 was among the automatically rehabilitated accounts (no reply seen). Will's caution: check Price Forensics before describing weekend markouts externally (wide weekend spreads may explain other complaints). On 23 Nov Xenofon queried another XBTUSD fill (order 012dsw10disg) outside the quotebook; Isaac explained the OneZero quote book is the snapshot at order send (03:35:51.635) while the market order filled at Mahi's top of book after the last-look window (03:35:51.744), ~$13 higher, so the 57,319.85 fill was at the touch, and offered a Compass login. Xenofon thanked him.
Next: answer Xenofon on 6069775; Price Forensics check on 31 Oct weekend; monitor classifications after the automation change; ask IC for other trade IDs.
Refs: https://mahifx.slack.com/archives/C07UBJNUWG1/p1794214730684879 https://mahifx.slack.com/archives/C07TZ00FK1Q/p1794220460375399 https://mahifx.slack.com/archives/C07UBJNUWG1/p1794314898314499 https://mahifx.slack.com/archives/C07UBJNUWG1/p1795444168351329

### arb-limit-rejects — Account 6137863 sell-limit rejections explained as arb classification
status: open · since: 2026-11-05 · last: 2026-11-06
State: Andreas (IC) asked why a client's sell limit was not filled. Will traced order 229896377 (account 6137863, sell 0.08 BTCUSD limit 77,700, 3 Nov): the account is classified arbitrage flow, so it fills against a protected price below the limit; the rejection volume is the client's own resend every 150-200ms (330 on 3 Nov, over 1,000 on 2 Nov). Will's 6 Nov reply argues the classification pays for itself (fills -$135/M at 5s and -$359/M at 1m for 6-31 Oct, versus +$99/M at 5s since 1 Nov on over ten times the volume), recommends keeping it, and offers a call. Internally Will is checking ER logic: the 77,700 limit looks like a stop and open/close execution rules would have let the house fill.
Next: Andreas to answer whether the account should stay classified; Will checking ER logic.
Refs: https://mahifx.slack.com/archives/C07UBJNUWG1/p1793865136368359 https://mahifx.slack.com/archives/C07UBJNUWG1/p1793866407775849 https://mahifx.slack.com/archives/C07TZ00FK1Q/p1793866685849379 https://mahifx.slack.com/archives/C07UBJNUWG1/p1793974562043839

### weekend-btcusd-cancels — BTCUSD arb-profile cancels and rejects over the 31 Oct weekend
status: open · since: 2026-10-31 · last: 2026-11-06
State: After the 29 Oct Tokyo feed move, the XBTUSD continuity pool's only source sat on mahi-central Tokyo pricers on the default WEEKEND schedule. They went indicative at Fri 30 Oct 21:00Z, so every Dynamic Arbitrageurs BTCUSD order cancelled (155 accounts) until the fix at Sun 1 Nov 09:28Z (global empty `reference.tradingDisabledTimezones`, pricer restarts). IC reported rejections from Sat 31 Oct (Elbekjon, Andrew Chan, Joanna on 1 Nov); James adjusted config for the toxic/arbitrageur tags; Andreas confirmed fills fine at 10:39Z 1 Nov. James's RCA (P2, Will agreed the actions) said no P&L impact, but on 2 Nov Shyam showed the freeze also hit skew PnL: TOA_BENCHMARK_APN is XBTUSD's skew PnL reference, so FI was measured against a frozen price, netting -$110.9K over the window. Skew PnL also accepted the indicative price the pool refused, which a second pool source would not cover. The wiki has the correction flagged. Will's 6 Nov check of a negative mid-diff PnL at the start of the week was explained by Isaac as the reference mid dropping over the weekend for skew, already fixed by James, and not affecting the NFP figures.
Next: James: second XBTUSD pool source, page on cancel-ratio EMERGENCYs (fired from Fri 22:09Z unseen), check ADAUSD and other Tokyo-sourced coins before next weekend; amend the "no P&L impact" line in the RCA; client post-mortem draft awaits AM sign-off.
Refs: https://mahifx.slack.com/archives/C07UBJNUWG1/p1793462410747149 https://mahifx.slack.com/archives/C07TZ00FK1Q/p1793527085905049 https://mahifx.slack.com/archives/C07TZ00FK1Q/p1793603002074319 https://mahifx.slack.com/archives/C07TZ00FK1Q/p1793979896327999

### tag-8093117-review — Review of IC tag 8093117 and B-book vs risk-managed option
status: watching · since: 2026-10-21 · last: 2026-10-21
State: Karam asked Mahi to check tag 8093117 for anything unusual, citing sharp markouts on short-duration trades. Rory found it on the standard catch-all execution profile, up ~$63k on $151M of XBTUSD since Oct 9 and 30 BTC short; Mahi's value add (LR $6.8k, last look $6.7k, FI $1.7k) took ~$15.2k (~19%) off its PnL. It builds positions in ~5 BTC steps against the move and closes on reversion (~9 in 10 round trips win), so harsher last look would not help much. Volume rose from ~50 BTC/day to 700+ BTC on Oct 20. Rory put two options to IC: keep it B-booked and review if it keeps scaling, or move it to a risk-managed book with Passive Hedging with or without SI, keeping the spread. Karam said he will get back.
Next: Karam to respond on the options; Mahi offered a call. Downgraded to watching 2026-11-23: no reply seen in 33 days.
Refs: https://mahifx.slack.com/archives/C07UBJNUWG1/p1792591256487489 https://mahifx.slack.com/archives/C07UBJNUWG1/p1792600008676349

### cpi-news-latency — CPI news-event latency complaint and last-look change
status: watching · since: 2026-10-15 · last: 2026-10-15
State: Karam says accounts (240069580 plus 250040598, 330025738, 330029906 per his 10:51 BST follow-up) traded ~1s after the Oct 14 12:30 UTC CPI print and suspects price latency. Mahi replied the published price reacted within 65ms (inside the default 100ms last look) and LR plus FI added ~316 $/M over the 4-minute window. Internally Isaac found the real cause: FallbackToSecondaryPricingNode dropped MAHI_CRYPTO_LP_1 (Wintermute) as primary for 60s because LP1's 1 BTC spread (~$700) exceeded 20x base (`fallbackSpreadTooWideRatioOfBase`=20), and the fallback markets were slower. Karam then asked for 150-200ms last look on high-impact news; Isaac actioned `newsAdditionalLastLookDelay` (+50ms for >50 weighted news, +100ms for >100), applying at the next scheduled restart.
Next: Downgraded to watching 2026-11-16 (no stream-specific Slack since Oct 15). Isaac to raise `fallbackSpreadTooWideRatioOfBase` and decide whether to disclose the fallback cause to IC; Mahi to send the full reply on the 5 accounts.
Refs: https://mahifx.slack.com/archives/C07UBJNUWG1/p1792056629435349 https://mahifx.slack.com/archives/C07TZ00FK1Q/p1792059917658369 https://mahifx.slack.com/archives/C07UBJNUWG1/p1792068166287969

### xau-247-gold — Weekend/24-7 gold and FX/Metals product
status: watching · since: 2026-07-13 · last: 2026-10-15
State: XAU pilot expired 2026-06-30; FX/Metals B volume went to zero around 2026-08-04 as IC stopped routing XAU to Mahi. IC (Pavlos) wanted a Pyth 24/7 Gold index with PAXG as divergence guard; in Aug Isaac mapped XAU-adjacent feeds in the IC env (XAUTUSD, PAXGUSD, XAUUSD-PERP) and Binance perp basis. On Oct 8 the team agreed to repackage PAXG as "XAU 24/7", show it in Beta only, and keep the pitch crypto-only; IC is also seeing EURUSD/USDJPY/GBPUSD fills that Andrew has added to the upsell playbook and enabled in signals (Oct 14) but not yet sized; on Oct 15 Andrew began tracking the G4 FX group on the simple-skew view and said adaptive sized skew looks wrong there.
Next: Downgraded to watching 2026-11-16 (no stream-specific Slack since Oct 15). Andrew to optimise weekend gold in Beta and look into the G4 adaptive sized skew; no IC commitment seen.
Refs: https://mahifx.slack.com/archives/C07TZ00FK1Q/p1783938383718259 https://mahifx.slack.com/archives/C07TZ00FK1Q/p1791453279474879 https://mahifx.slack.com/archives/C07TZ00FK1Q/p1792072276976639

### xbtusd-pricing-psm — XBTUSD pricing model, TOA lag, PSM in Beta
status: watching · since: 2026-08-19 · last: 2026-10-09
State: After IC cut TOB spread to $1 (mid-Aug) a coordinated cohort picked off stale prices in the 25 Aug rally; CLIENT_PRICE_NYC lagged LP1/Wintermute by ~250ms via the Tokyo-to-NYC TOA path (publish throttle reset to 25ms on Aug 26). Mahi raised last look, added signal widening (Aug 26) and from Aug 27 priced off WM/LP1 normalised to the TOA basis; spreads compressed and volumes rose by Sep 1. Skew tuning caused XBTUSD's first negative FI day on 2026-09-08 (-$13.1k) and was walked back. PSM went live on the Beta stream on 2026-10-09 (base $3.50, floor $1, widening up to +$4, target average ~$4 vs $5 in production); simulation-only ablations show PSM-W moves the quote materially and combined tightening hits the $1 floor more often; the funding-period extension is a quote effect only. The Aug 24-28 signal-performance drop was a flow-regime artefact.
Next: Watching since 2026-11-09 (no stream-specific Slack since Oct 9; PSM previewed to IC as the next lever). Isaac to watch Beta 24-48h, adjust base, then use for the Price Forensics demo; PSM-W/PSM-T rollout and a CME feed (Databento; licensing/fees unchecked) unscheduled; two side tickets from Cameron Hughes (remove four never-ticking NYC feed subscriptions behind a permanent WARN; gate FI signals for squeeze regimes before enabling FI skew on XBT) have no owner seen.
Refs: https://mahifx.slack.com/archives/C07TZ00FK1Q/p1787651304260879 https://mahifx.slack.com/archives/C07UBJNUWG1/p1787652712657649 https://mahifx.slack.com/archives/C07TZ00FK1Q/p1791548828363299 https://mahifx.slack.com/archives/C07TZ00FK1Q/p1791562343910779

## Arc
- 2026-05-11 — Crypto full licence contract confirmed signed, 12-month term
- 2026-06-05 — Compass upgrade deployed cleanly in IC maintenance window
- 2026-06-30 — XAU pilot expired (extended once from 2026-05-29); no formal terms announced
- 2026-07-14 — IC begins routing China crypto flow through the new Mahi_CNH connection
- 2026-08-04 — FX/Metals B volume goes to ~zero as IC stops routing XAU
- 2026-08-16 — WSS distribution bug fixed for IC crypto
- 2026-08-27 — Pricing switched to Wintermute/LP1 normalised to TOA basis after rally pickoff
- 2026-09-21 — TK-NY link outage (AWS maintenance); resolved same day
- 2026-10-08 — Isaac Dann named primary quant lead for IC
- 2026-10-09 — Compass 26.3 to 26.4 release; PSM live on Beta XBTUSD
- 2026-10-15 — Renegotiation phase flagged; CPI latency complaint answered with value-add framing
- 2026-10-29 — Tokyo reference feed moved from Toa to Mahi Central
- 2026-11-01 — Weekend BTCUSD arb-profile cancels (from Fri 21:00Z) traced to the new Tokyo pool source; fixed 09:28Z
- 2026-11-09 — IC asks to downgrade contract; Mahi refuses (valid to 27 May)
- 2026-11-19 — Vasilis (IC commercial sign-off chain) reported to have left IC for Oanda/FTMO
