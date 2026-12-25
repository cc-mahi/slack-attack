---
slug: toponetrader
aliases: []
refs:
  vibepulse: ../VibePulse/.claude/clients/toponetrader.yaml
  billing: ../MahiProduct/data/billing/clients.json     # entry: toponetrader
  hosts: ../MahiProduct/data/client-hosts.json          # entry: toponetrader
  wiki: ../MahiProduct/wiki/clients/toponetrader.md
channels:
  internal-toponetrader: C08TG143F4L
  mahi-toponetraders: C08U853T684
contacts:
  - {name: "Matt Morris", role: "CEO, Top One Trader"}
  - {name: "Lars Aerts", role: "Operations / integration lead at TOT"}
  - {name: "Shane Kalichurn", role: "TOT operations; payouts reporting, harsh-execution group requests"}
  - {name: "Daniel", role: "TOT trading/risk contact; raises slippage and fill queries in mahi-toponetraders"}
  - {name: "Priojit", role: "TOT hire working closer with Compass (Jan 2026)", confidence: low}
  - {name: "Todd Hodges", role: "TOT internal contact; Compass product training Jan 2026", confidence: low}
  - {name: "Arjie", role: "MatchTrader operations contact at TOT", confidence: low}
last_catchup: 2026-12-25T08:15:12Z
status: active
---

## Now
Prop firm; Mahi is dealing desk and risk. Payouts were high last week; Cameron Hughes widened spread-table spreads (TOT no longer on Prop Firm Match) as a first step. Cameron Hughes sent TOT the November value-add ($1.09M, $26.90/M) on 11 Dec.
Skew is temporarily cut to 0.1x spread over Christmas (24 Dec, William Denny; revert in the new year).
Open: XAUUSD skew lost about $36.5k through 4 Dec NFP (sizing issue; Will Carter asks for a replay with a release-time cut); Java 25 change goes live at the 2026-12-06 weekend reboots; TOT plans a perps offering in January (Matt says Match would let Mahi manage pricing, TOT to pick a platform (11 Dec: reviewing a Match demo and a CRM Axcera platform due this month); Mahi replied 9 Dec: can price perps over FIX or bridge, own hourly funding early 2027; Match launched its own perps add-on, promo ends 2026-12-05, Mahi assessing FIX route); EURUSD PSM widening was stuck on 13-17 Nov (round-numbers override applied, $/M anomaly under investigation); Matt says TOT is still low on Prop Firm Match spreads (3 Dec); no second price source if Mahi Central eu-west-2 drops (Liam Cordelle weighing options); MatchTrader IP whitelist (Mahi to action); drop-copy volume check with Shane.

## Streams

### xmas-skew-cut — Temporary Christmas skew reduction
status: open · since: 2026-12-24 · last: 2026-12-24
State: William Denny cut skew on TOT for the Christmas period on 2026-12-24: all attractive+defensive skew now 0.1x spread (was 0.5x-1.5x), ceilings lowered per asset class (gold 20 to 5 pips, FX 1 to 0.1, BTC 1,000 to 375, others near 0.5-0.1), floors zeroed and session overrides removed; widening unchanged. 8 rules in `pricing.adjustmentSignalParameters`; pricer1 and pricer2 restarted. Temporary; the original file was attached for revert.
Next: restore original skew settings in the new year (import the attached original-values file, restart pricer1 and pricer2).
Refs: https://mahifx.slack.com/archives/C08TG143F4L/p1798120219731089

### prop-perps — Prop perps request
status: open · since: 2026-09-30 · last: 2026-12-11
State: Matt first asked about prop perps (Vest Markets, MyFundedPerps) in Oct; Cameron Hughes sees a growing area. On 2026-11-24 Matt forwarded that TOT plans to roll out a perps offering in January and asked if Mahi has put energy into perpetuals. Isaac Dann said Mahi should have enough pricing around and asked which instruments; Andrew Morgan asked whether TOT plans to do funding on it. Logged on the wiki Client requests section. On 2026-11-25 Cameron Hughes posted the instrument list Matt hopes to offer (modelled on Tradeify perps): about 40 symbols across crypto (BTC, ETH, SOL, XRP, BNB, HYPE, ZEC), metals and energy (GOLD, SILVER, CL, COPPER, BRENTOIL, NATGAS, PLATINUM), indices (SP500, XYZ100) and US/Asia single-stock perps (NVDA, TSLA, AAPL, COIN, MSTR and others). On 2026-11-27 Cameron Hughes relayed Matt: TOT would model Tradeify perps, Vest and myfundingperpetuals.com, with the same eval to sim-funded or instant sim-funded. Andrew Morgan asked whether TOT plans its own funding on top; still unanswered. On 2026-12-01 Matt asked whether Mahi can manage liquidity on MatchTrader's new perpetuals platform (Cameron Hughes said Mahi is discussing perps and will revert). Andrew Morgan said Mahi would happily provide services into Match's platform if TOT asks Match for FIX APIs on Mahi's behalf; no guarantees or commercials yet, just assessing. Match told TOT it launched Match-Trader Perpetuals (~50 instruments, 24/7, add-on $2,500/month for two months if decided by 2026-12-05); its feed is integrated with Hyperliquid, and Lars asked whether Mahi's feed could price perps. Lars is taking it to the TOT team. On 2026-12-07 Matt told Cameron Hughes Match said they would allow Mahi to manage pricing, but TOT still needs to decide which platform it will use. On 2026-12-09 Cameron Hughes replied to Matt: Mahi can price perps into any platform over FIX or the MT4/MT5 bridge; on Match it is the same FIX feed as the CFDs once Match provides the FIX APIs, which supports a January launch. The platform would handle financing like CFD swaps at launch; Mahi is building its own hourly funding off the book's net client position, targeting early 2027. Pricing would be TOT's own perp price with Binance and Hyperliquid/Pyth as reference inputs, with the same LR and classification as the CFD book. Cameron asked Matt for the platform decision and the launch instrument list. On 2026-12-11 Matt replied (forwarded by Cameron Hughes) that TOT is still figuring it out: Match-Trader has sent a demo he is reviewing, and TOT's CRM Axcera is building a platform expected to be demoable this month, which he prefers since it ties in seamlessly and is free.
Next: Matt to decide platform (Match-Trader demo vs Axcera demo this month) and instruments (Cameron Hughes to post it internally); TOT to ask Match for FIX APIs.
Refs: https://mahifx.slack.com/archives/C08TG143F4L/p1790787110596799 https://mahifx.slack.com/archives/C08TG143F4L/p1795509913481269 https://mahifx.slack.com/archives/C08TG143F4L/p1796659313549759 https://mahifx.slack.com/archives/C08TG143F4L/p1796998829889749

### nfp-skew-sizing — XAUUSD skew lost through 4 Dec NFP
status: open · since: 2026-12-04 · last: 2026-12-04
State: Will Carter's value-add-moments post (lead: Cameron Hughes) shows XAUUSD skew (billing counter) at about -$36.5k (-$867/M) over 13:30-13:33 UTC on 2026-12-04 NFP, the largest loss in the fleet and seen across several clients, with LR +$5.8k and 36% of release fills flagged off-market. His skew-health-check reply calls it a sizing issue, not abuse: the attractive rule (1.5x benchmark spread, 6-20 pip floor/ceiling) balloons when the spread blows out at the print, and has no release-time cut like ROLL/TWILIGHT (0.4x). Skew went against the house on 53-59% of 539 fills from 262 counterparties; the loss is structural, not one arber.
Next: replay 13:25-13:40 with a release-time cut or lower ceiling before any live change; Cameron Hughes to decide. Recurs on NFP, CPI, FOMC until sized.
Refs: https://mahifx.slack.com/archives/C08TG143F4L/p1796395291229849 https://mahifx.slack.com/archives/C08TG143F4L/p1796395692239379

### compass-retry-queue — Signals/risk reporting onto 26.4, bounded retry queue
status: open · since: 2026-12-04 · last: 2026-12-04
State: Liam Cordelle self-approved CHG-2612-STY2 (Compass PR #47, signals and risk reporting onto 26.4 with a bounded retry queue) on 2026-12-04, rescheduled to 14:47-17:30Z; implemented, 6 of 6 verification checks pending; Cameron Hughes informed.
Next: Liam Cordelle to verify by 2026-12-15.
Refs: https://mahifx.slack.com/archives/C08TG143F4L/p1796395259022619 https://mahifx.slack.com/archives/C08TG143F4L/p1796396955337709

### compass-java25 — Compass moves to Java 25 at weekend reboots
status: open · since: 2026-12-03 · last: 2026-12-03
State: Liam Cordelle raised change CHG-2612-FRQ2 (Infra, Servers) on 2026-12-03 to move Compass to Java 25, going live at the weekend reboots in the window Thu 2026-12-03 15:00Z to Sun 2026-12-06 22:00Z; Cameron Hughes informed. Approved 14:08Z and staged, goes live at restart.
Next: Liam Cordelle to verify after the weekend restart.
Refs: https://mahifx.slack.com/archives/C08TG143F4L/p1796305295270419 https://mahifx.slack.com/archives/C08TG143F4L/p1796317776586939

### payout-ratio-levers — Payout ratio, skew and spread levers
status: open · since: 2026-09-30 · last: 2026-12-03
State: Call with Matt and Shane on 2026-09-30: 2-Step Pro payout ratio was 47% over 6 weeks; Mahi raised skew on 1-Step and 2-Step, spreads on majors restored on Prop Firm Match, max loss 9% to 8% the agreed fallback, Shane to flag each new Launchpad group for harsher execution. Re-opened 2026-11-09: Shane told Cameron Hughes TOT payouts were high last week and they want changes in place. TOT no longer uses Prop Firm Match (same as other props), so Cameron Hughes added wider spreads on the spread-table instruments as a first step. On 2026-11-17 Matt told Cameron Hughes TOT is #13 on the Prop Firm Match spreads list and "somehow it reverted back"; William Denny said Mahi will look into it. On 2026-12-03 Matt said TOT is still low on the list; Daria Horton replied Mahi will have a look.
Next: Mahi (Daria Horton / Cameron Hughes) to look into the Prop Firm Match ranking; watch payouts after the wider spreads; further levers (skew, max loss) if still high.
Refs: https://mahifx.slack.com/archives/C08TG143F4L/p1789027773632959 https://mahifx.slack.com/archives/C08TG143F4L/p1794238452068779 https://mahifx.slack.com/archives/C08U853T684/p1796320565524009 https://mahifx.slack.com/archives/C08U853T684/p1796325955485569

### holiday-schedule — TOT asks for Mahi holiday schedule
status: open · since: 2026-11-28 · last: 2026-11-28
State: On 2026-11-28 Daniel forwarded a request from Christy D. (TOT) for Mahi's holiday schedule so she can proceed with something on their side. Noel S acknowledged and will share it once available.
Next: Noel S to send the holiday schedule to Daniel.
Refs: https://mahifx.slack.com/archives/C08U853T684/p1795842493640569 https://mahifx.slack.com/archives/C08U853T684/p1795843476224899

### gold-spike-down — Gold sharp spike down on MT5 accounts
status: open · since: 2026-11-27 · last: 2026-11-27
State: On 2026-11-27 ~03:35 UTC Daniel forwarded a TOT complaint (from David) that gold spiked sharply down to $3513 across several MT5 accounts, with one account (98972042) as reference and a chart. Daria Horton replied that Mahi will look. No root cause yet.
Next: Daria Horton to investigate the XAUUSD price spike and revert to Daniel.
Refs: https://mahifx.slack.com/archives/C08U853T684/p1795750537166289 https://mahifx.slack.com/archives/C08U853T684/p1795752390514109

### psm-w-stop-signal-fix — PSM-W queue overflow crashing stop signals
status: open · since: 2026-11-26 · last: 2026-11-26
State: Liam Cordelle self-approved change CHG-2611-MY3W (Infra, Servers, 2026-11-26 16:45-17:45Z) to stop stop-signals crashing when the PSM-W queue overflows; Cameron Hughes informed. Implemented 17:09Z, 3 of 3 verification checks pending, Liam to verify by 2026-12-07. Likely related to the PSM widening issues on this client.
Next: Liam Cordelle to verify by 2026-12-07.
Refs: https://mahifx.slack.com/archives/C08TG143F4L/p1795711037084959 https://mahifx.slack.com/archives/C08TG143F4L/p1795712946592629

### psm-eurusd-widening — EURUSD PSM widening stuck on
status: watching · since: 2026-11-13 · last: 2026-11-17
State: Daria Horton found PSM widened EURUSD on almost every sample from 2026-11-13 ~15:00 UTC to 2026-11-17 21:20 UTC (~54 trading hours vs a normal 20-30%), caused by the `round-numbers` input to PSM-W giving 1.1000 a 50-pip approach zone while price sat inside it. A client-wide registry override (`maxTiers: 3`, 5-pip zone) went live 2026-11-17 21:20 with the signalProcessFI1 restart (XAUUSD loses its $5 zone around $100 levels); two stale 2025 rules blocking imports were fixed first. Widening stays on until EURUSD moves >5 pips from 1.1000. Widened-period yield averaged 45-53 $/M from 16 Nov vs ~20 before, more than the cap explains, so still under investigation. Daria asked Andrew Morgan to review.
Next: Daria Horton to explain the $/M excess; Andrew Morgan to review. Watching: no follow-up seen since 2026-11-17 (override live).
Refs: https://mahifx.slack.com/archives/C08TG143F4L/p1794951032551019

### nfp-valueadd-post — Cameron Hughes' NFP value-add note to TOT
status: watching · since: 2026-11-09 · last: 2026-11-09
State: Cameron Hughes posted to TOT on 2026-11-09 about Friday's US payrolls: $32M client volume in the 3 minutes from 13:30 UTC, LR about $3.6k ($113/M vs about $5/M the hour before; gold $2.7k on $19M), PSM about $0.7k, about $4.3k total over the release, plus skew about $8.2k ($5/M) across the day. Includes a Compass yield-profile link. No client reply seen; downgraded to watching after 31 days quiet.
Refs: https://mahifx.slack.com/archives/C08U853T684/p1794239357111729

### single-price-source — No second price source if Mahi Central eu-west-2 drops
status: watching · since: 2026-10-30 · last: 2026-10-30
State: Cameron Hughes flagged TOT as the one client with no fallback price source: all FX, CFD and metal reference prices come via the Mahi Central eu-west-2 proxy (XAUUSD and RTYUSD each on a single LP); only a small crypto set would survive. This is by design (TOT was told in 2025 it needed no LP alongside MT5; Match feed dropped Dec 2025; BTC/ETH failover FIX sessions sent Sep 2025 never configured). Options: TOT re-enables a platform-side LP, or Mahi adds a second Mahi Central region to TOT's reference panel. Liam Cordelle said it is on his list to think about.
Next: Liam Cordelle to decide between the two options. Watching: no follow-up seen since 2026-10-30.
Refs: https://mahifx.slack.com/archives/C08TG143F4L/p1793359672712069 https://mahifx.slack.com/archives/C08TG143F4L/p1793359694612209

### matchtrader-ip-allow — MatchTrader asks Mahi to whitelist an IP
status: watching · since: 2026-10-27 · last: 2026-10-27
State: Lars forwarded a MatchTrader IT Support request for Mahi to whitelist 18.132.0.59. Cameron Hughes replied that Mahi will action it on 2026-10-27; no completion message seen since.
Next: Mahi (Cameron Hughes) to whitelist the IP and confirm to Lars. Watching: no follow-up seen since 2026-10-27.
Refs: https://mahifx.slack.com/archives/C08U853T684/p1793098034378779 https://mahifx.slack.com/archives/C08U853T684/p1793098073453029

### prop-network-showcase — Mahi to show TOT its prop-network work
status: closed · since: 2026-10-21 · last: 2026-10-21 · closed: 2026-12-21
State: The 2026-10-21 check-in call was cancelled by Shane (kept in the calendar if needed); Cameron Copland was on leave. Will Carter said Mahi will pull together what it is working on for its prop network and show TOT over the next week. No activity since 2026-10-21; assumed resolved or dropped.
Refs: https://mahifx.slack.com/archives/C08U853T684/p1792585285879989 https://mahifx.slack.com/archives/C08U853T684/p1792585333046689

### drop-copy-volume — Drop-copy volume exceeds expected volume
status: closed · since: 2026-10-15 · last: 2026-10-15 · closed: 2026-12-21
State: Cameron Hughes saw drop copies carrying much more volume than expected. Shane (TOT) thinks the extra accounts are "competition" accounts not sent to Mahi, and is double-checking. No activity since 2026-10-15; assumed resolved.
Refs: https://mahifx.slack.com/archives/C08TG143F4L/p1792053381996649 https://mahifx.slack.com/archives/C08TG143F4L/p1792053398775309

### nov-valueadd-microsite — November value-add microsite for TOT
status: closed · since: 2026-12-02 · last: 2026-12-11 · closed: 2026-12-14
State: Cameron Hughes posted the November 2026 value-add microsite internally on 2026-12-02 (about $1.09M on $40.53bn, $26.90/M; pricing $242.7k, liquidity reduction $847.6k). He sent it to Matt in #mahi-toponetraders on 2026-12-11 with the same headline figures; Matt reacted with a thumbs-up.
Refs: https://mahifx.slack.com/archives/C08TG143F4L/p1796209405770789 https://mahifx.slack.com/archives/C08U853T684/p1796998083062969

### cadchf-slippage — CADCHF second fill 1.3 pips above quoted ask
status: closed · since: 2026-10-14 · last: 2026-10-14 · closed: 2026-12-14
State: Daniel forwarded TOT's analysis: two 3-lot buys at the same price, the second filled 4 ms after the first at 1.3 pips worse than Mahi's published ask. TOT wants Mahi to explain the fill. Shyam Hari acknowledged and said Mahi will check. No activity since 2026-10-14; assumed resolved.
Refs: https://mahifx.slack.com/archives/C08U853T684/p1791943609687779 https://mahifx.slack.com/archives/C08U853T684/p1791943843239269

## Arc
- 2026-01 — Crypto symbols (34) enabled on MatchTrader alongside MT5
- 2026-03 — Brokerage expansion discussion: TOT wants a retail brokerage on its Comoros licence with an outsourced dealing desk
- 2026-07-18 — Compass upgrade completed
- 2026-08 — TOT shut off cTrader
- 2026-09-30 — Payout-ratio call with Matt and Shane; skew increase and spread restoration agreed
