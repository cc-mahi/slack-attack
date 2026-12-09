---
slug: velocity
aliases: []
refs:
  vibepulse: ../VibePulse/.claude/clients/velocity.yaml
  billing: ../MahiProduct/data/billing/clients.json     # entry: velocity
  hosts: ../MahiProduct/data/client-hosts.json          # entry: velocity
  wiki: ../MahiProduct/wiki/clients/velocity.md
channels:
  internal-velocity: CPDS0M2KF
  mahi-velocity: C05NB72AGR2
contacts:
  - {name: "Dan Beale", role: "Velocity client ops: feeds, spreads, KAU/crosses, LP hedging, yield profiles; daily counterpart"}
  - {name: "Jackson March", role: "Velocity (Singapore hours): API creds/hedge accounts, whitelists, LP testing"}
  - {name: "Richard Holman", role: "Velocity principal: pricing/hedging policy, commercial terms, prospect flow"}
  - {name: "Russell Hewson", role: "Velocity: sim data requests, Echo login"}
  - {name: "Liv Mottershead", role: "Velocity, joined Richard's team 2026-07", confidence: low}
last_catchup: 2026-12-09T08:13:48Z
status: active
---
## Now
12-09 Dan asked to move tag 911 from A to Prem; Celer FX tags 1067 Prem / 1068 A, USDCHF/USDJPY to follow.
12-01 Mahi asked Dan for data on a new FX hedging client; Velocity says most wanted FX SI tags are internal/hedge tags and cannot be added. November value-add report in review: Will C and Denny settling on net book PnL plus a volume counterfactual. Fractional XAU on Mahi A still needs a client adapter fix (UAT).
11-18/19 1034 off Prem and gold book healthier (client flow +$21/M at 1s, up $43/M since Monday); Mahi proposed a phased FX rollout to Richard (Celer tags on A feed, GBPJPY wants client details) and answered client 122's Prem-width complaint with network benchmarks. KAMA added to the Prem roll benchmark to stop 60-95c gold widening at 21:00 UTC; a 861 sale on 11-19 cost ~$600 when hedge orders to KAMA cancelled.
11-16 1034 moved off Prem to A (13 exemptions remain, Will C wants them off), auto broker/arb classification and defensive LR live-ish; FX SI on 25 tags waiting on Richard.

## Streams

### flow-onboarding — Prospect datasets, new tags and tob size requests
status: open · since: 2026-08-21 · last: 2026-12-09
State: 12-09 08:06 UTC Dan asked to upgrade tag 911 (on feed A, 3 weeks of good flow, client wants tighter pricing) to Prem; unanswered. 12-08 Celer flow: Dan asked if it is only EURUSD/AUDUSD/GBPUSD; Denny asked if live on those, Dan said they were switched on last week then reverted to original pricing after something went wrong; Denny proposed letting EURUSD/AUDUSD/GBPUSD flow build, then adding USDCHF and USDJPY (yield profiles look ok); tags confirmed 1068 A / 1067 PREM. 11-18 Celer select clients switched on the A feed (FX only; Prem tag 1067, A tag 1068, expect 1068; Zendesk 23854); Denny asked for FX majors only, Dan's subscriptions trimmed to 9 pairs after one tag traded USDZAR to the street. Live yield profiles to be compared with the simulation. 11-16 Will C: Mahi will score each dataset at tradable spread net of hedge, check tag turnover, re-check at one and two weeks live, and give a Prem, A or not-yet call. 11-11 prospect dataset re-run: Denny +$85.15/M vs Dan's $125.85; unanswered. 11-03 Dan posted six contra tags for the A feed; no reply seen. 10-26 TF Global dataset lacks UTC timestamps and trade ID. Hantec asked for 500oz TOB (09-16); decision not yet communicated.
Next: Denny: compare Celer live yield profiles vs sim. Mahi: answer Dan on $125.85 vs $85.15. Client: which dataset maps to which tag, whether 1034/371/372/367/1090 gave data. Mahi: assess the six contra tags for A feed. Client: re-send TF Global export with UTC timestamps. Mahi: reply on the 500oz TOB request; run SB1 FX sim.
Refs: https://mahifx.slack.com/archives/C05NB72AGR2/p1787309743078989 https://mahifx.slack.com/archives/C05NB72AGR2/p1792062011672689 https://mahifx.slack.com/archives/C05NB72AGR2/p1794299892652179 https://mahifx.slack.com/archives/C05NB72AGR2/p1796803600318689

### tag-1107-sng — 1107Z5B99B3A0: hourly SNG reversal flow, winning more of it
status: open · since: 2026-11-27 · last: 2026-12-02
State: 12-02 11:30 UTC Will C posted the Compass yield profiles for 1107Z5B99B3A0 noting its PnL comes from high LR on the tag. 11-27 07:12 UTC Daria (internal) analysed 1107Z5B99B3A0, the account behind the recent gold gains: it trades in SNG on its active days, roughly hourly (not precisely), reversing direction each time. Mahi has taken 18% of its flow since it started, large orders split across a pool; most flow is one large order, so responding faster after the first order changes nothing for 80% of trades. SNG and SNGLDN are 50% wider than LDN/NY; bringing them in line or tighter would have won ~3.7k oz more over 10 days, $6.7k yield at 4 min, for about -$700 spread, at the cost of holding more risk at once in the SI book. 1107 tags were already on the 11-11 review list of losing tags.
Next: Mahi (Will C/Denny): decide whether to tighten SNG and SNGLDN gold spreads toward LDN/NY and accept more SI-book risk.
Refs: https://mahifx.slack.com/archives/CPDS0M2KF/p1795763532887959 https://mahifx.slack.com/archives/CPDS0M2KF/p1796211048117409

### fx-si-sims — FX systematic internalisation to offset gold
status: open · since: 2026-11-11 · last: 2026-12-01
State: 12-01 Dan raised a new FX opportunity (a new hedging client, FX pairs unspecified; asked whether the A feed is still EURUSD/GBPUSD/AUDUSD focus); Denny (09:56 UTC) asked what FX and for trade data, then raw data and context on the flow (10:43). Dan: most of the tags Denny wanted from the 11-1x list are internal or Mahi hedge tags and cannot be added, pricing into two of them now; VELS IDs per the table still under discussion, VELS27 not possible; Richard (10:43) said they have added every tag they can. Dan is filtering the new client's markout data to the pairs already running and will send it. 11-25 Jackson chased GBPJPY (12:28 UTC); Denny replied with follow-up questions needed to set it up, pointing at Jackson's earlier request. 11-19 Richard sent the FX tag overview: of 16 tags 8 are possible (50587, 811, 50528, 573, 1032, 361, 772) and 8 are not (deliverable clients, internal accounts, and a couple of Mahi hedging accounts); Dan then enabled 1032 and 573. 11-18 Will C/Denny proposed to Richard a phased FX rollout with sign-off per step (target spreads per instrument, agree tags and simulated yield profiles, then compare live to sim); phase one is EURUSD, AUDUSD, GBPUSD plus the 13 Nov SI tags (only one on so far; Dan: most are internal accounts, some Sydney being asked). A_CLIENTS FX feed is used for SI FX with MWMS and BMSL overnight (Denny). Richard asked for GBPJPY on Prem; 11-17 Denny moved B-book classified EURUSD, GBPUSD and AUDUSD flow into a 5 minute SI. 11-11/16 FX SI on picked tags (25 proposed, 32 soft tags under CHG-2611-RJV7) is meant to offset the loss-leading 9c Prem feed.
Next: Client (Dan): send the filtered markouts and raw data/context for the new client. Client (Jackson/Richard): answer Denny's GBPJPY set-up questions; target spreads per FX instrument. Client (Dan): list which tags cannot switch and which are being set up. Mahi: re-verify that list. Client (Richard): say when to switch the tags on, confirm tag format. Mahi (Kate): set risk splitting to 100% on go-ahead. Denny: FX SI sim results on chosen tags and instruments; watch the 32-tag SI after the change.
Refs: https://mahifx.slack.com/archives/CPDS0M2KF/p1794410361294419 https://mahifx.slack.com/archives/C05NB72AGR2/p1794907664664659 https://mahifx.slack.com/archives/C05NB72AGR2/p1796121835839989

### xau-fractional-qty — Fractional XAU on Mahi A and new contra tag 1116Z
status: open · since: 2026-11-24 · last: 2026-12-01
State: 12-01 13:23 UTC Jackson: the adapter on the client side has decimal quantity disabled, so Xenfin (new client on 1116Z) must test on UAT to see whether the override suffices; the Mahi-side increment is already applied. 11-25 Isaac confirmed to Jackson (09:51 UTC) the fractional increment was applied overnight. 11-24 Jackson tested 1.2oz on Mahi A and only 1oz filled (XAUUSD runs the default 1oz increment). Will C: increments are configurable on both maker and taker side with an overnight restart; Jackson wants it on the Mahi A stream for a new client on tag 1116Z. Denny will apply it at the EOD restart and Jackson agreed to Mahi sitting on fractional residual below $150 VaR; it applies to the whole gateway, so Prem feed clients can also send 0.1oz trades, accepted on the same terms (15:34). Denny (internal): contra tag 2461 (Bullion House, prod tag 1116Z60D786C8) goes live on the A feed with an internalise-only execution rule, last look max 90ms (client needs execution under 95ms, so no brokering); its dataset yield decays less than current A_CLIENTS XAUUSD flow; Zendesk 23816.
Next: Client (Xenfin/Jackson): UAT test of decimal qty override. Denny: monitor live fills on 1116Z60D786C8.
Refs: https://mahifx.slack.com/archives/C05NB72AGR2/p1795520282612289 https://mahifx.slack.com/archives/C05NB72AGR2/p1796131389454659

### value-add-nov — November value-add report: net book PnL framing
status: open · since: 2026-12-01 · last: 2026-12-01
State: 12-01 Will C posted the November Velocity value-add report and email draft for Denny's sign-off (held in October until the addendum takes Velocity off PnL share, so as not to reopen the INV-1039 dispute). Will C (10:06 UTC): the story can only be net book PnL as trading revenue, no good skew to show; wants headline total PnL in the Compass book plus the SI total book, then the value breakdown. Denny (14:58): value is tight-priced market making on Mahi tech, classified hedging and SI on soft flow; proposes a counterfactual of Velocity doing STP on a wider price at a fraction of the volume (PnL = markup x volume) and wants a volume value-add.
Next: Denny: sign off or hold, rework with the volume counterfactual; send email in the first week of the month after removing the page 2 reviewer notes.
Refs: https://mahifx.slack.com/archives/CPDS0M2KF/p1796117466950419 https://mahifx.slack.com/archives/CPDS0M2KF/p1796137088728989

### fx-hedger-tuning — FX hedging rules, arb hedger and SI clearance
status: open · since: 2026-11-23 · last: 2026-11-26
State: 11-25 23:31 UTC Daria turned arbHedgerSI1 on; 11-26 02:29 arb spread +$6/M so far that day on easy flow, SI book up $9k in a few hours. 11-24 Daria dropped max VaR on the arb hedger to match the hybrid, set hedging.arb.orderQuantityThrottleLimit.riskDecreasing to 1m/s for FX (it was picking up metals limits, capping GBPUSD at 100 GBP and EURUSD at 10k EUR; expect 50k-250k orders), and loosened arb thresholds (min inception return percentile 97, min inception $/M -5, -3 for EURUSD) to make it more active in FX; Will C (07:38): 80% of the hedging done, arb "woke it up". 11-23 hybrid1 bounced with G8 FX rules shaped like XAUUSD; VELOCITY_PASSIVE removed as execution market; Denny cleared a $1k EURUSD SI position and limited the SI total hedger's illiquid clearance to Roll/Twilight/SNGMON. Isaac saw $8.1k held, mostly FX; Will C: arb hedger can be freed in FX for now.
Next: Denny: watch the larger FX arb orders and the SI arb hedger. Mahi: revisit max VaR after the clear-out.
Refs: https://mahifx.slack.com/archives/CPDS0M2KF/p1795438153961849 https://mahifx.slack.com/archives/CPDS0M2KF/p1795552031052579 https://mahifx.slack.com/archives/CPDS0M2KF/p1795660167173389

### hedging-pnl-turnaround — PnL bleed, hedge speed and spreads
status: open · since: 2026-08-24 · last: 2026-11-20
State: 11-20 09:34 UTC Will C: gold $185/M since the roll, asked if the week could finish positive. 11-20 Nathan on the 11-19 CP 861 loss (~$600): KAMA showed best bid so hedge orders went back to KAMA six times, all rejected, then DELAYED-VARCLEARANCE held off selling on the pull-away signal and filled at the bottom; he proposes a post-signal stand-down plus a hold-off cap, backtested first. 11-18 Will C: gold book up $43/M since Monday and 1034 off gives hold times 147s median (was 49s), hedged share 65% (was 97%), hedge cost $15/M vs $17/M; Denny asked to add KAMA to the benchmarkSpreadMarkets of the XAUUSD CLIENT_PRICE_LDN roll rule, as Prem gold widens from 9c to ~62c at 21:00 UTC because the benchmark omits KAMA (sim: 67c to 41c published); tightens only, no change record; the 23:00 roll was not simmed, and the 21:00 UTC start and 2.5x multiplier are open. 11-13 XAU hybrid hedging reworked (fast rules wait for a hold, BACKSTOP only above 5x max VaR, softest flow to the SI book). 11-11 Will C: 57% of hybrid hedges lose (about -$47k on 640k oz); clients trade with momentum (tags 1133, 911, 1107, 1120). Bleed began late Aug; dynamicOrderSpeedScaling 1.0 to 0.1 on 10-12 stabilised PnL.
Next: Denny: verify tonight's roll spread at ~40c. Nathan: dig into the 861 hedge failure Monday, backtest a post-signal stand-down and a hold-off cap, and look at rerouting rejected KAMA hedges to other LPs. Will C: hedge cost and held-risk PnL read-out to the client after the week; tiering talk with Richard. Will C/Denny: sim momentum lean on the price for 1133, 1034Z58D791CF, 911, 1107, 1120. Mahi: monitor the 2 minute SI and the 5-rule XAU hedging, NZ watch overnight book, size a higher-risk backstop (~300oz). Will D: PnL-by-price analysis for the interest feed.
Refs: https://mahifx.slack.com/archives/CPDS0M2KF/p1787575981397189 https://mahifx.slack.com/archives/C05NB72AGR2/p1792421041345839 https://mahifx.slack.com/archives/CPDS0M2KF/p1795147464771659 https://mahifx.slack.com/archives/CPDS0M2KF/p1795167258460979

### prem-spread-bench — Client 122 says Prem is wider than its other LPs
status: open · since: 2026-11-18 · last: 2026-11-20
State: 11-20 Denny followed up on 122: Prem gold averages (9-19 Nov) 9c London/NY, 12c Asia, 59c at 21:00-22:00 UTC and 74c at 23:00-00:00 UTC; pricing around the break is being tightened (sim: 33c TOB from 60-70c); Dan will relay to the client via sales. 11-18 Dan asked for average spreads by timezone because Prem client 122 (FX and XAU) says Mahi is much wider than its other LPs (brokers, unnamed). Denny shared the spread-analysis view; Will C replied: Prem gold median 9.3c London/NY, 12.8c Asia; EURUSD/GBPUSD/USDCAD 0.1 pip London/NY, 0.7-1.1 pips Asia; tighter than the network median and bottom quartile, 122 gold pays ~$10/M at fill and is -$80/M a minute later, so Asia is the area to tidy. Dan does not want LD/NY changed.
Next: Mahi: tidy Asia Prem spreads. Dan: have 122 name instrument, session and size compared.
Refs: https://mahifx.slack.com/archives/C05NB72AGR2/p1794992741084519 https://mahifx.slack.com/archives/C05NB72AGR2/p1795183871098839

### tag-exec-routing — Turn off worst 1034 tags, EXEC channel for toxic flow
status: open · since: 2026-10-15 · last: 2026-11-18
State: 11-18 Will C: since turning off 1034 PnL is up $3.1k, and classified counterparty LR will now apply to signal-follow and broker flow (Denny, 11:33). 11-17 Will C (internal) is pushing Richard to turn 1034 off completely: Richard asked whether A can cope, Will said yes with classification-based execution (worse execution, then complaints); Will: about 80 hours of Mahi time on 1034 since September, flow unprofitable at any setting. Richard (08:54) said Mahi can enable auto-classification for 1034 on A and tell him once live. Dan added 1032 to the A feed for EURUSD and GBPUSD (09:27). 11-16 1034 came off Prem: Will C called it systematic tag-rotating flow (relentless, worst week yet); Dan blacklisted all 1034 tags except 13 (Denny, 11:43), then moved 1034 to the A feed (13:33). Will C told Dan the 13 exemptions should also come off Prem (about 45 new gold tags a week, 12 new tags tried Prem in 30 minutes) and is taking a client-safe version to Richard (flying; call requested). 1034 on A is -$31/M at 30s and -$26/M at 1m since 12 Oct, and the client confirmed (15:23) auto-classification may go live for 1034 on A. Denny's plan: tags classified every 5-18 min; a tag failing the broker bad check is broker/arb classified and rejected permanently; defensive counterparty LR promoted above XAU-All. Will C flagged 1009Z tags on gold A (churn like 1034, toxicity unproven, $48M in 6 days), re-check at ~$200M. 11-09/10 1120 (Prem) rejected, client not told. 10-20/21 plan: route signal-follow/broker flow to a prem EXEC channel at a worse price (not live).
Next: Will C: Richard call on removing the 13 Prem exemptions; tell Dan when 1034 auto-classification is live on A; re-check 1009Z at ~$200M. Denny: answer Dan on rejected-flow what-if markouts; verify 1034 blacklist and the new reject rules work; alerts and pre-warning to clients. Will C/Dan: settle whether 1120 stays rejected and what is told to that client. Mahi: enable the premium EXEC list and verify routing; split 1107 tags out like 1034*. Client: tag removal up the broker chain, review the tag spreadsheet, confirm XAUUSD sends subtags.
Refs: https://mahifx.slack.com/archives/CPDS0M2KF/p1792407215108419 https://mahifx.slack.com/archives/C05NB72AGR2/p1794841400895339 https://mahifx.slack.com/archives/CPDS0M2KF/p1794906861410419 https://mahifx.slack.com/archives/CPDS0M2KF/p1794994624050549

### client-tooling — Access, reports and self-serve requests
status: open · since: 2026-08-19 · last: 2026-11-17
State: 11-17 Liam asked whether the Velocity dashboard is working better, to close Zendesk 23803; Denny: config now loads in a few seconds, a definite improvement. 11-16 CHG-2611-T123: correct outage-damaged yield profiles in Pulse/Athena. 11-13 Beeks faulty LD4 link switched off (CHG-2611-TCZ4, NOCINT-860378), one path left. 11-12 Dan asked for automated hourly PnL emails. 11-10 Dan asked for more classification lookbacks and a ClientId column in yield profiles. 11-07 admin server replacement done (CHG-2611-JBJV); MySQL replica rebuild and S3 allowlist removal remain. 11-06 Dan's second markouts set and sub tag column request unanswered.
Next: Liam: close Zendesk 23803 if dashboard stays fine. Denny: classification lookback options and ClientId column; answer on hourly PnL email. Mahi: average LP spreads by timezone for Dan; answer on sub-tag column and Dan's second markouts set. Inald: Beeks reclaim of old admin box.
Refs: https://mahifx.slack.com/archives/C05NB72AGR2/p1787118553763069 https://mahifx.slack.com/archives/C05NB72AGR2/p1792064490877339 https://mahifx.slack.com/archives/CPDS0M2KF/p1794816834091839 https://mahifx.slack.com/archives/CPDS0M2KF/p1794913394258619

### metals-break-firm — Gold firm in the metals break off ZZ alone
status: open · since: 2026-11-08 · last: 2026-11-09
State: 11-08 22:31 UTC CP 460 sold 71 oz XAUUSD at 4070.49 into a firm price during the metals break: ZZ streamed firm ticks while every other gold LP was indicative, so the price was firm off ZZ alone; hedges to ZZ did not fill and CLIENTS_NET held 71 oz until the 23:00 reopen (~$400 loss). ZZ does this in every weekday break. Fix: force indicative timetable on metals over 17:00-18:00 NY; /price-availability-health extended to flag client prices firm while the market is closed (trial 2-8 Nov found this plus gaps at other clients). Client was told in mahi-velocity 11-08 23:46; no reply yet.
Next: Shyam: follow up the other-client gaps found by the trial run.
Refs: https://mahifx.slack.com/archives/C05NB72AGR2/p1794181586979739 https://mahifx.slack.com/archives/CPDS0M2KF/p1794187744710969

### premium-skew-lean — Skew on big premium tickets (slicers)
status: watching · since: 2026-10-22 · last: 2026-11-05
State: 11-05 Will C reviewing Premium yield profiles ('this flow is shite'), floated an SI on Premium and a 2 minute hold. 11-04 Will C: FM-BIG-100k-30s had the best backtest returns; Denny bounced pricerB1/2 and pricer1/2 to add FM-BIG-100k-30s on LDN, LDNNYC, NYC, SNG, SNGLDN timezones (not SNGMON, ROLL, TWILIGHT) after first starting an FM-BIG-100k-120s signal with 2c skew on A_CLIENTS (B_LDN) and holding off. Isaac to check whether FM-T-0-* signals are missing from the arb exclusion. Premium flow comes in streaks, mostly one client slicing (1034 tags); LR cannot capture it (97% limit IoC).
Next: Will C: watch FM-BIG-100k-30s live, decide on SI for Premium. Isaac: check the FM-T-0-* arb exclusion.
Refs: https://mahifx.slack.com/archives/CPDS0M2KF/p1792656425258739 https://mahifx.slack.com/archives/CPDS0M2KF/p1793794830996489 https://mahifx.slack.com/archives/CPDS0M2KF/p1793865227704789

### kau-kilo-gold — XAU/Kilogram (KAUUSD) pricing and hedge
status: watching · since: 2026-08-25 · last: 2026-11-05
State: 11-05 after the client call Denny moved KAU into a separate book with its own hedger (to keep it out of the SI book), bounced the reporting/risk processes to pick up the new books, and Dan's KAU test trade passed (13:34 UTC). Priced at fixed 32.15 x XAU; 3kg TOB on A feed; hedge lands 32.14 (client accepted). Ops signed off 09-18.
Next: Client: spread protections for KAU; Mahi confirm 32.15 hedge behaviour on the new book.
Refs: https://mahifx.slack.com/archives/C05NB72AGR2/p1787642723388769 https://mahifx.slack.com/archives/C05NB72AGR2/p1790778810519969 https://mahifx.slack.com/archives/C05NB72AGR2/p1793885687336439

### prem-a-feed — Prem and A feed spreads, fills, LR
status: watching · since: 2026-08-26 · last: 2026-11-04
State: 11-04 Dan chased the XAG PREM request; Denny asked why TOB should go 1000 to 5000, Dan said most LPs quote 5k TOB (about $250k notional); Denny will sim PnL first as most XAG volume hits the 4k second tier, whose width is in line with LPs. 11-03 Dan asked to amend XAGUSD core on PREM (drop the 1k layer, 5k to 0.0012); Rory said Mahi will look. 11-02 Daria turned off price-increment validation (CHG-2611-MRV4) so off-step limit orders stop rejecting. 10-28 Richard called gold exceptionally wide and the config overly defensive; Prem's twilight/roll minimum follows the tightest benchmark LP (LMAX's TOB cut dropped it); agreed a multiple of 9c (Kama added to benchmark 11-18, see hedging-pnl-turnaround). Richard holds Prem at 9c base.
Next: Denny: sim the XAGUSD PREM TOB/layer change and answer. Isaac: add Kama to Prem benchmark and set twilight multiple (client may raise LMAX TOB change with LMAX). Mahi: decide on dropping Kama from A's twilight/roll MWMS benchmark; client to say how tight Prem should be. Will D: check the temporary volatility widening and bring prem back to 9c. (3dp item resolved 11-02: see State.)
Refs: https://mahifx.slack.com/archives/C05NB72AGR2/p1787744856529959 https://mahifx.slack.com/archives/C05NB72AGR2/p1793134646597689 https://mahifx.slack.com/archives/C05NB72AGR2/p1793179982245099 https://mahifx.slack.com/archives/C05NB72AGR2/p1793787152502249

### commercial-terms — Move from PnL share to volume-banded fee
status: watching · since: 2026-09-09 · last: 2026-11-03
State: 11-02 Will C said Tim (client CFO) is finally back and asked Nicole to draft the contract for the new terms; 11-03 Nicole posted a draft Compass Services Agreement, noting the options make it a little complicated. 10-01 meeting: agreed to drop PnL share for a volume-banded long-term deal; 10-06 Richard accepted terms: 12-month $15k + $2.00/$1.50/$1.25 per M tiers, $20k minimum (3-month rolling $17.5k + higher tiers).
Next: Will C to review Nicole's draft, then send to client CFO (Tim) for sign-off and new 12-month contracts; client wants consultation before Asia widening (SLAs).
Refs: https://mahifx.slack.com/archives/CPDS0M2KF/p1788953874786009 https://mahifx.slack.com/archives/CPDS0M2KF/p1790847451087629 https://mahifx.slack.com/archives/CPDS0M2KF/p1791298648881549 https://mahifx.slack.com/archives/CPDS0M2KF/p1793614039432379

### aud-dkk-synthetic — Synthetic AUDDKK cross as a favour
status: watching · since: 2026-10-28 · last: 2026-11-02
State: Downgraded to watching 2026-12-03 (no activity since 11-02; AUDDKK post-restart confirmation not seen). 11-02 client (Jackson) saw no AUD/DKK on A or Prem; Daria found AUDDKK was produced in the model but missing from the distribution market, added it, restart scheduled for EOD. 10-28/29 Richard asked for a synthetic AUD/DKK as a favour (no flow expected); triangulated in the model, Denny bounced pricer1/2 for AUDDKK and USDDKK.
Next: Mahi: confirm AUDDKK prices after the EOD restart. Client: subscribe and say if the price needs adjusting.
Refs: https://mahifx.slack.com/archives/C05NB72AGR2/p1793199398168089 https://mahifx.slack.com/archives/C05NB72AGR2/p1793298225682449 https://mahifx.slack.com/archives/C05NB72AGR2/p1793596439286539

### cfd-expansion — CFD / index instruments (J40, Z40, new CFD list)
status: watching · since: 2026-08-19 · last: 2026-10-30
State: Downgraded to watching 2026-12-01 (no activity since 10-30). 10-30 Cameron H forwarded a broker (Bryan Seegers) asking for feedback on Velocity's indices liquidity, saying its fair values are often off market; Cameron suggested using it to win Velocity more business and tell them Mahi helped; Will C will pick it up (delicate). Client supplied a 28-instrument CFD list; 21 of 28 have drop copies; yield profiles generate (10-15).
Next: Will C: handle the indices fair-value feedback request. Drop copies missing for AEXEUR, DJFUSD, DXFEUR, JPUUSD, NDFUSD, S30SGD, SPFUSD.
Refs: https://mahifx.slack.com/archives/C05NB72AGR2/p1787147771318879 https://mahifx.slack.com/archives/CPDS0M2KF/p1790947414363299 https://mahifx.slack.com/archives/C05NB72AGR2/p1792574647919929 https://mahifx.slack.com/archives/CPDS0M2KF/p1793355961117979

### gold-depth-ladder — Tight gold TOB, charge for size, per-session skew
status: watching · since: 2026-10-23 · last: 2026-10-23
State: Downgraded to watching 2026-11-23 (no activity since last). Andrew M proposes (internal only) keeping the tight XAUUSD TOB for the first clip and laddering depth so bigger tickets fill wider on VWAP, instead of widening the Prem TOB; Will C's 20 Oct analysis has the 9c Prem channel below hedge cost, with losses in identifiable tags. Jul-Sep half-spread paid on 20-100oz equals the network median, >100oz well above it; about $330k a quarter per +10 $/M on the 20-100oz band if flow stays. FinPrime prospect figures stay internal; any Velocity-facing version uses network bands only. Second lever is a per-counterparty/FIX-session flow-momentum skew variant being built in the SkewValueAdd sim, with Velocity a live candidate.
Next: Mahi: size a depth ladder on Velocity's own flow in sim; score per-session skew once built.
Refs: https://mahifx.slack.com/archives/CPDS0M2KF/p1792771031124009

### db-pro — Deutsche Bank Limit Pro passive hedging via Reactive
status: watching · since: 2026-08-18 · last: 2026-10-22
State: Downgraded to watching 2026-11-23 (no activity since last). 10-22 DB cancels for subceeding minimum notional forced the hedge minimum order up to $100k (Richard: DB Pro minimum is 10oz); the cancels tripped the Reactive switch again and LimitPro not-permissioned rejects returned; Denny re-enabled DB_PRO and awaits Reactive. On-charge question to Nicole 08-18 unanswered.
Next: Reactive: re-enable LimitPro permission; Mahi: re-enable DB_PRO and confirm passive trades; Nicole: on-charge/addendum answer.
Refs: https://mahifx.slack.com/archives/C05NB72AGR2/p1787049402059669 https://mahifx.slack.com/archives/C05NB72AGR2/p1790081928596799 https://mahifx.slack.com/archives/C05NB72AGR2/p1792494641397569 https://mahifx.slack.com/archives/C05NB72AGR2/p1792668512445189

### interest-feed — Interest-only (risk-reducing) C feed
status: watching · since: 2026-08-18 · last: 2026-10-20
State: Downgraded to watching 2026-11-20 (no activity since 10-20). 10-20 Will C wants to check whether the fills are actually risk-decreasing; Denny posted an analysis artifact. Live 08-18 with riskAdjustedFirmQty. Fill rate rose ~15% to ~92% (09-22). Mahi analysis (09-29): 97.7% of fills reduce risk but are -$30/M at 1m; counterparty 1100 machine-guns 1-10ms bursts and is 99% of added risk; exec rule split, channel LR and cap added, still ~12oz/day risk-increasing fills and the hedger races the feed. Will C wants it off; base spread widened 20 to 30, now no fills. Client wants it kept but priced correctly.
Next: Will D: data-backed PnL effect at different price levels; fix hedger-vs-interest race.
Refs: https://mahifx.slack.com/archives/CPDS0M2KF/p1787071381197089 https://mahifx.slack.com/archives/CPDS0M2KF/p1790693863681659 https://mahifx.slack.com/archives/CPDS0M2KF/p1792060203147839 https://mahifx.slack.com/archives/CPDS0M2KF/p1792480630454159

### hedge-lps — Hedging LP set (Argamon, Virtu, ZZ, Kama, others)
status: watching · since: 2026-08-26 · last: 2026-10-15
State: Downgraded to watching 2026-11-16 (no activity since 10-15). Argamon, ZZ, SGX/Edgewater in hedging; Virtu (to replace Kama) still being configured by the client. Kama routes to its institutional channel since 10-02; Argamon and Kama widened to 20-24c TOB 10-06. 10-15 client asked to cut ~16 price layers on hedge LP sessions; Will D agreed to cut to 5.
Next: Mahi: apply 5-layer cut on hedge sessions. Client: Virtu ready-to-test notice; decision on VELBINT099HS (left live). Mahi: move hedge weight off Kama where possible.
Refs: https://mahifx.slack.com/archives/C05NB72AGR2/p1787725457576859 https://mahifx.slack.com/archives/C05NB72AGR2/p1789653498837279 https://mahifx.slack.com/archives/C05NB72AGR2/p1792079679596159

### last-look-slack — Last-look retry and passing client slack back
status: closed · since: 2026-10-26 · last: 2026-10-29 · closed: 2026-12-01
State: Closed: no activity since 10-29; assumed resolved. Last look cancels only sharp flow (1133 fill rate ~67%).
Refs: https://mahifx.slack.com/archives/C05NB72AGR2/p1793032599037739 https://mahifx.slack.com/archives/C05NB72AGR2/p1793033048353429 https://mahifx.slack.com/archives/C05NB72AGR2/p1793290667230129

### hedger-reliability — Hedger switched off or crashing
status: closed · since: 2026-09-04 · last: 2026-10-01 · closed: 2026-12-01
State: Closed: no activity since 10-01; assumed resolved. Hybrid hedger off (09-04), crashed 09-11 and 10-01.
Refs: https://mahifx.slack.com/archives/CPDS0M2KF/p1788525147002129 https://mahifx.slack.com/archives/CPDS0M2KF/p1790871377514399

## Arc
- 2026-01-06 — Contract signed (re-papered 12 Jan), Compass + Echo pilot, $20k minimum plus 50% PnL share
- 2026-02-26 — Go-live
- 2026-04-29 — Premium channel rolled out for first tags, repeated tuning
- 2026-06-09 — Prem feed fill-rate crisis (45%)
- 2026-06-25 — CFD contract-change intent confirmed
- 2026-08-18 — Interest-only C feed live
- 2026-09-18 — KAUUSD signed off by client ops
- 2026-10-06 — Client accepts volume-banded terms replacing PnL share
