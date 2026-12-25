---
slug: 5ers
aliases: []
refs:
  vibepulse: ../VibePulse/.claude/clients/5ers.yaml
  billing: ../MahiProduct/data/billing/clients.json     # entry: 5ers
  hosts: ../MahiProduct/data/client-hosts.json          # entry: 5ers
  wiki: ../MahiProduct/wiki/clients/5ers.md
channels:
  internal-5ers: C079M09MGGP
  mahi-the-five-percenters: C07AQJS4E80
  5ers-mahi-yourbourse: C0AUF6LBZ0Q
contacts:
  - {name: "Andreas Michael", role: "5ers trading ops — main day-to-day contact (YourBourse bridge, spreads, instruments)", confidence: low}
  - {name: "Yaniv Elbaz", role: "5ers senior stakeholder — weekly calls, commercial", confidence: low}
  - {name: "Yaron Farjun", role: "5ers stakeholder — spreads / feed quality", confidence: low}
  - {name: "Linos Astreos", role: "5ers trading ops — MT5/YB bridge issues, instrument feeds", confidence: low}
  - {name: "Constantinos P", role: "5ers trading ops — pricing/execution checks", confidence: low}
  - {name: "Kirill Oleskevic", role: "YourBourse support — shared channel tickets", confidence: low}
  - {name: "Valter Timanov", role: "YourBourse — MT5 filtration / bridge diagnostics", confidence: low}
last_catchup: 2026-12-25T08:12:06Z
status: active
---
## Now
Live: 12-23 Yaron confirmed the rival will test on DOWUSD (B2Broker price plus skew, executed at YB) from mid/late next week; Mahi benchmarks via drop copies but covers only ~65% of funded flow, so Kate asked for a YB drop copy. 12-21 Kate sent 5ers the AWS failover FIX credentials (cTrader and YourBourse) and asked for their IPs to whitelist; YB says the price plan is capped at 5 LPs, so adding the backup needs an upgrade or dropping one. 12-21 the LDN continuity pool was dropped by the EUW2 pool override; Arb rule disabled, fixed. 12-16 pricing/execution outage (15:19-15:41Z) put down to a Beeks fibre fault; client told 12-17, Beeks RCA still owed. 12-18 AWS backup plan changed: Yaniv refused a 4th FIX API, so the backup proxies B2Broker and LPs in via mahi-central; 5ers sign-off on risks and failover credentials/test pending. CHURN RISK: Yaniv said on 2026-10-20 he wants to give 3 months' notice (Beeks incidents, unnamed cheaper rival). On 2026-11-10 Kate's call with him: the rival presented its test results, 5ers plan to go live with it on a group soon, and his priority is now seamless failover (the rival claims no pricing break if a feed drops); 11-17 YourBourse confirmed it can do automatic pricing/execution failover and Kate plans an AWS backup server. Mahi's October funded-gold skew PnL was $461k vs the rival's $240k; Mahi offered a side-by-side on an MT5 group. CPI hero moment posted 11-10 ($44/M vs $16.63/M average); adaptive sized skew is live. Beeks still owes RCAs; CHG-2611-SR0F backup-link rebuild (11-07) result not seen. 57 single stocks loaded but paused (11-19: Yaniv will use B2Broker pricing, volumes tiny). LMAX market-data feed down since 10-31 (ACCESS_DENIED). 12-12: London linked to its AWS backup (backup setup and failover test pending); Echo firehose down since 12-11 so 5ers trades are missing from Echo.

## Streams

### dowusd-test-1223 — Rival skew test on DOWUSD
status: open · since: 2026-12-23 · last: 2026-12-24
State: 2026-12-23 call with Yaron: the rival will test on DOWUSD from mid/late next week (holidays), streaming B2Broker's price with its skew on all evaluation and funded groups and sending it to YB for execution. Mahi keeps running its own DOWUSD price and skew in Compass off MT5 drop copies, to benchmark against B2Broker. Kate told the client (15:12Z) that drop copies cover only ~65% of funded DOWUSD volume (21-22 Dec); the other ~35% looks like TradingView flow, so she proposed a direct YourBourse drop copy covering MT5 and TradingView, and asked how the rival measures skew PnL. No client reply yet. Kate also asked the team (internal) to check Mahi can receive the rival's price via MetaTrader. 2026-12-24 Kate posted a skew config import file named "REVERT-to-24-Dec-values" in #internal-5ers with no explanation, so the reason and whether it was applied are unknown.
Next: 5ers (Yaron) to approve the YB drop copy and explain their skew PnL method; Kate to arrange the drop copy with YB; internal team to check receiving the rival's price from MetaTrader; Kate to review DOWUSD skew performance and reiterate the split pricing/execution arb risk to Yaniv.
Refs: https://mahifx.slack.com/archives/C079M09MGGP/p1798035220941929 https://mahifx.slack.com/archives/C07AQJS4E80/p1798038755319329 https://mahifx.slack.com/archives/C079M09MGGP/p1798107736369509

### liq-violation-1221 — Mahi cancelled one account's GBPUSD orders as LIQUIDITY_VIOLATION
status: open · since: 2026-12-22 · last: 2026-12-23
State: 2026-12-22 Constantinos asked YB why order 653376537 (account 26390256, 12.5K) failed for over an hour. YB support (Arsenii) found that on 2026-12-21 09:46-10:52Z (GBPUSD sell 1.53 lots) and 11:12-11:32Z (0.62 lots) every order from that account reached Mahi and was immediately cancelled with LIQUIDITY_VIOLATION, while other accounts' GBPUSD orders filled and pricing was available. Constantinos acknowledged 12-23; YB will close the ticket absent a reply. No Mahi response or root cause yet; the window overlaps the 12-21 continuity-pool/EUW2 override incident (13:44Z), but that is not confirmed as related.
Next: Mahi (Kate) to say why that account was cancelled (Mid Distance Check / LR rule; compare the continuity-pool incident) and answer in the shared channel.
Refs: https://mahifx.slack.com/archives/C0AUF6LBZ0Q/p1797954816718429 https://mahifx.slack.com/archives/C0AUF6LBZ0Q/p1798010823699499

### failover-ask-1110 — Yaniv's seamless-failover priority
status: open · since: 2026-11-10 · last: 2026-12-21
State: 2026-12-21 Kate posted the backup's FIX credentials for cTrader (client channel) and YourBourse (shared YB channel) in threads and asked both for their IPs to whitelist, then test trades, then a failover test. YB support (Kirill, 19:06Z) replied that adding the backup LP hits 5ers' price-plan cap of 5 LPs: upgrade the plan (cost impact) or remove an existing LP; awaiting 5ers' choice. 2026-12-18 plan change (Kate, #internal-5ers): Yaniv declined a 4th FIX API (B2Broker, old pricing model: too costly; "find another solution or leave it without a backup for now"), so the AWS backup has no direct B2Broker or LP connections. Proposal: proxy markets in from the LDN Beeks servers via mahi-central (e.g. LMAX from Exinity), proxy B2Broker from the 5ers LDN box for CFDs/crypto, and proxy the Bright Funded direct LP via mahi-central so some pricing survives a full Beeks outage. If 5ers LDN fails, FX/metals keep pricing; CFDs/crypto only if normalisation holds its last basis. If all Beeks LD4 fails, only what the Bright Funded LP covers prices and CFDs/crypto stop. Liam wants 5ers to explicitly sign off on the risks; Andrew: stream B2Broker from Beeks to AWS to seed a persisted basis and normalise the rest, rehearsal needed; Liam agreed. 12-18 Kate stopped and is deleting two distribution gateway processes and adding marketDataProxyTx1 (infra to deploy). 12-17 Kate told the client the failover credentials should arrive this week, then a test time to be agreed. 2026-12-14 (Kate, #internal-5ers): infra is deploying the EUW2 server and she is changing pricing and distribution markets from _LDN to _EUW2; Andrew thanked Isaac for the work. 2026-12-12 (Isaac, CHG-2612-GZ0A): London is now linked to its AWS backup, London healthy and primary, config replicates both ways. Backup still needs its own eu-west-2 setup (sessions, notifications, S3 folder, Echo 5ers.EUW2), restAdmin cannot finish starting there (no reference data), security group (mahi-infra #184) and a failover test with 5ers and YourBourse. Earlier: Yaniv says failover is now what matters most: the rival (pricing only) claims no break in pricing if a feed cuts out, and he values no drop-outs over a perfect solution given reputation, compensation and staff-time risk. Kate is unsure execution failover can be seamless through the YB bridge, since 5ers must change execution location manually; if the issue is A-book to B-book switching, she floated Mahi central in eu-west-2 as a failover A-book location, removing the reliance on Beeks. Kate told Yaniv she would check internally. On 2026-11-17 Kate asked YourBourse about automatic failover; YB confirmed both pricing and A-book execution failover are possible: per symbol a primary LP plus up to three ranked backups, triggered when all primaries stop quoting for a configured timeout (default 15s), with automatic failback after a configured stable delay (default 60s). Caveat: failover is driven by loss of pricing only, so a venue that keeps quoting but rejects fills is not auto-switched. Kate's plan is a backup server in AWS; she is tracking progress in a thread in #internal-5ers. On 2026-11-24 Kate told Yaniv the FIX connections are 1:1 so the backup server needs an additional pricing FIX connection; Yaniv speaks to Mert about it on 11-25.
Next: 5ers to send cTrader/YB IPs for whitelisting and tell YB whether to upgrade the plan or drop an LP; Kate to get 5ers' explicit sign-off on the proxy-backup risks; deploy marketDataProxyTx1 and rehearse; finish the backup's eu-west-2 setup and run a failover test with 5ers and YourBourse; Yaniv to get the extra pricing FIX connection for the backup server (Mert, 11-25); Kate/Andrew/Liam to finalise the failover proposal (AWS backup server, YB auto failover config, cTrader price failover) and reply to Yaniv.
Refs: https://mahifx.slack.com/archives/C079M09MGGP/p1794330870581919 https://mahifx.slack.com/archives/C079M09MGGP/p1797249476718999 https://mahifx.slack.com/archives/C0AUF6LBZ0Q/p1797875000546209 https://mahifx.slack.com/archives/C0AUF6LBZ0Q/p1797879991321049


### outage-1216 — 2026-12-16 pricing/execution interruption, RCA owed
status: open · since: 2026-12-16 · last: 2026-12-17
State: 2026-12-16 outage: no pricing or execution 15:19-15:41Z (Andreas flagged 15:36Z; Constantinos confirmed recovery 15:42Z). 2026-12-17 Yaron asked for conclusions and Yaniv asked for an update after Mahi's internal check. Kate (#internal-5ers 12-17) called it sensitive given Yaniv's distrust of Beeks and posted the draft; sent to the client channel 12-17 12:39Z: cause was a network fault at Beeks, who suspect a fibre break between two London data centres; traffic rerouted, normal since; full Beeks RCA requested and to be shared. CHG-2612-K4NZ (feed sender restarts, verify by 12-21) in #internal-5ers is not confirmed as linked.
Next: Kate to share Beeks' full RCA with 5ers when it arrives; verify CHG-2612-K4NZ.
Refs: https://mahifx.slack.com/archives/C07AQJS4E80/p1797435401828419 https://mahifx.slack.com/archives/C07AQJS4E80/p1797511143337319 https://mahifx.slack.com/archives/C079M09MGGP/p1797502023615009

### echo-firehose-1211 — Echo firehose down, 5ers trades missing from Echo
status: open · since: 2026-12-11 · last: 2026-12-12
State: Since Fri 2026-12-11 23:04Z London's connection to the Echo eu-west-2 prod firehose times out, so 5ers trades are missing from Echo. It started before the 12-12 backup-link reboot, so not caused by it. Unknown whether other clients are affected.
Next: Needs an owner Monday 12-14; check whether other clients are affected.
Refs: https://mahifx.slack.com/archives/C079M09MGGP/p1797112024115349


### java25-change-1203 — Compass Java 25 move at weekend reboots
status: open · since: 2026-12-03 · last: 2026-12-03
State: Liam posted CHG-2612-FRQ2 (Infra/Servers): Compass moves to Java 25, going live at the weekend reboots, window Thu 2026-12-03 15:00Z to Sun 12-06 22:00Z; Kate is the informed party. Approved 14:08Z and staged to go live at restart; no client-facing comms seen.
Next: Verify after the weekend reboot that 5ers' processes came up cleanly on Java 25.
Refs: https://mahifx.slack.com/archives/C079M09MGGP/p1796305289663599 https://mahifx.slack.com/archives/C079M09MGGP/p1796317776247849


### churn-risk-1020 — Yaniv's notice threat and retention response
status: open · since: 2026-10-20 · last: 2026-12-01
State: 2026-12-01 (#internal-5ers): Will's November value-add report for 5ers was signed off by Kate, who adjusted the figures to match the Compass pages the client sees (November skew PnL $970.8k on Account Summary; May $353.3k on Flow Predictiveness), dropped the "what we shared this month" section, and planned to send it to Yaniv that afternoon. 2026-11-24 call (Kate, #internal-5ers): the rival's October funded-flow skew PnL was misquoted and is closer to $430k (not $240k) against Mahi's $461k; Kate again said backtests can overstate. Yaniv still wants a side-by-side of the two skews and will say when the rival goes live. 2026-11-10 call (Kate, #internal-5ers): Yaniv said the rival presented its results to 5ers that day and they plan to go live on a group soon; he would not share results until Kate gave Mahi's October funded-XAUUSD skew PnL ($461k vs the rival's $240k; Kate noted backtests can overestimate). Kate offered to consume MT5 market data so skew can be compared side by side on whichever group they pick. He appreciated the value-add reporting but his priority is failover (see failover-ask-1110); no notice given in this call. Earlier: 2026-10-27 plan (Kate, #internal-5ers): adaptive sized skew rolled out that day; single stocks are in the system and Kate will hunt the feed mappings to subscribe overnight; this week a funded pricing model (space being cleared on the box, set up by end of week for Yaniv's return) and weekend gold proxied. Andrew wants progress shared in the main channel as hero moments, asked for fresh value-add moments (Justin deployed a dashboard with value-add Findings and Price Forensics screens 10-27), and wants an MT5 price feed set up to consume the competitor (Kate: not priced at 5ers; Andrew: a manager account can feed it). Earlier: Internal retrospective 10-21 (Andrew, Kate, Will; huddle notes in #internal-5ers): Andrew's read is that 5ers will give 3 months' notice anyway and Mahi must make its case alongside the rival. Retention plan, one answer per negative point: make Mahi single-region rather than only single-server tolerant (Andrew: cover that cost out of our fee, after the Beeks account complaints), set up all asset classes (Kate/Andrew will add single stocks; Will asks to make more of taking on futures for free), set up weekend gold as an evaluation, and show a spike in value-add. Kate is writing a client-facing published version of the review; Andrew has an artifact with the full list and says this is the bar across all clients. Yaniv is away from 10-22 for about a week. Kate: the XC was the main blocker, then the extra demo price ($30k discounted) was; 5ers execute most flow on TOB because of MT depth settings, so they were executing on Mahi's skewed price. Demo flow earned $81.5M skew capture on $16.8tn ($4.86/M) over the same window, so they use our price without executing; Andrew wants to scope that into value-add and says the two-clients-one-pricing-model variation objection needs handling. Andrew will add running fully funded and graduate accounts in the system. Kate reported a bad 2026-10-20 call: a bad 2026-10-20 call: Yaniv is unhappy with Beeks (two issues too many, thousands of tickets and client refunds on 5ers' side; he had thought Beeks only touched the XC, Kate explained they host the trading servers) and wants to give 3 months' notice now so 5ers can trial a competitor inside the notice window and can still reverse. The rival (unnamed) offers skew and LR with "better architecture" at under 50% of our fees; Yaniv will share its test feedback. Kate told him Mahi is disappointed in Beeks and looking at other hosts, and wants a C-level follow-up, which Yaniv accepted for 10-21 13:45 (the weekly-call slot). Internally Andrew asked for an assessment of performance, reports/comms and added functionality since Nov 2025; noted Mahi earns about $6.3/M on gold (43% of XC volume) with room to improve; there is no adaptive sized skew or PSM on 5ers and classification is not used for client experience (Kate: no B-book classified flow, toxic gets harsher execution, catch-all takes the rest), and Kate will update the skew config. Andrew thinks the competitor may be Boltzmann (skew rev-share, no fixed fee) and wants new products and hero moments, though adaptive sized skew is "no point unless we coordinate around messaging". 5ers are still on release 26.3; 26.4 needs a weekend release (Justin), and Andrew asked Justin/Leonardo to deploy the latest dashboard.
Next: Kate to send the client-facing review and publish hero moments to the main channel; Justin/Kate to set up the funded pricing model and weekend-gold proxy before Yaniv returns; Andrew/Kate to set up an MT5 feed for the competitor; Andrew to feed in the funded/graduate point and scope the demo-flow value-add; plan single-region, all-asset-class and weekend-gold evaluation work; Justin to schedule the 26.4 weekend release; consider alternative hosting to Beeks. Outcome of the 10-21 13:45 call not seen in Slack. Kate to get the MT5 group from Yaniv and set up the side-by-side.
Refs: https://mahifx.slack.com/archives/C079M09MGGP/p1792502905672309 https://mahifx.slack.com/archives/C079M09MGGP/p1794330870581919 https://mahifx.slack.com/archives/C079M09MGGP/p1795529366239079 https://mahifx.slack.com/archives/C079M09MGGP/p1796134786184979


### adaptive-skew-rollout — Adaptive sized skew rolled out
status: open · since: 2026-10-27 · last: 2026-11-25
State: Kate rolled out adaptive sized skew in 5ers' environment on 2026-10-27 (skew scales with market speed). First big test was NFP on 2026-11-06: gold skew $16.80/M vs $7.03/M Aug-Oct average, reported to the client. Kate's 2026-11-25 four-week read (funded books): skew $4.26/M before vs $5.31/M since, up every week and best this week; changed instruments +$1.19/M (gold +$1.37, EURUSD +$1.78, USDJPY +$1.62; GBPUSD and NDXUSD flat), unchanged flat; XBTUSD $7.26/M to $24.68/M on small volume.
Next: Kate to keep feeding the impact into value-add.
Refs: https://mahifx.slack.com/archives/C07AQJS4E80/p1793124677300249 https://mahifx.slack.com/archives/C079M09MGGP/p1795605633334949


### lmax-md-down-1031 — LMAX market data feed rejected since 2026-10-31
status: open · since: 2026-11-11 · last: 2026-12-12
State: 2026-12-12 (Isaac): still refused, LMXBLM market data ACCESS_DENIED every 30s since at least 12-09 with no logon all week; asked Kate whether the session should still exist. Earlier: Arun found while on the NIC work that the LMAX FIX market-data session (fixMarketData1 on 5ers-ln-trading-1) has been down since Sat 2026-10-31: LMAX rejects every login from 5ers' account with ACCESS_DENIED, which looks like an account change on LMAX's side. Impact on pricing not stated.
Next: Kate to confirm whether the LMAX session should still exist, then raise with Yaniv / 5ers or retire it.
Refs: https://mahifx.slack.com/archives/C079M09MGGP/p1794390260435229 https://mahifx.slack.com/archives/C079M09MGGP/p1797112024115349


### nic-degradation-0925 — 2026-09-25 stale pricing + cTrader drop, Beeks NIC
status: watching · since: 2026-09-25 · last: 2026-11-04
State: 2026-09-25 5ers saw delayed prices / extreme slippage on MT5 via the XC and cTrader dropped; cause was a degraded optic on 5ers-ln-trading-1's primary NIC (Beeks). Beeks' manual failover to the backup NIC left the box unreachable ~38 min (backup switchport never had VLANs; cTrader has no failover at 5ers). On 2026-09-28 the server rebooted mid-flow while Beeks were on the console: Mahi's logs show a SIGINT (Ctrl-Alt-Del) from a Beeks console session (beeksadmin, tty1) and no Mahi user action, but Beeks deny it and have not yet answered the reboot / why-degradation-wasn't-flagged questions (NOCINT-848378; Gavin's 10-02 reply on NOCINT-847123 was unhelpful and Inald re-asked). That day Mahi briefly sat idle believing it was blocked on Beeks' logical change for the primary; Beeks said the backup is fine to use, so flow resumed on it. 5ers moved funded flow to B-book from 09-25 and returned to Mahi 2026-09-29; incident report sent 09-29, committing only to better latency monitoring and earlier provider detection. Optic replaced 09-26 and clean since; server still on the backup NIC. The switch to primary (Sat 10 Oct, agreed by Andreas 10-05) was rescheduled on 10-09 to "next weekend" (~17 Oct), window TBC (CHG-2610-B5YC). Arun's post-change check script is on the server (links, errors/drops, pings, named sessions up); Beeks to fail back to the backup if it fails; Yaniv wants post-change monitoring.
Update 2026-11-04: Liam posted CHG-2611-SR0F awaiting approval: Beeks rebuild the backup network link (NOCINT-847123) Sat 2026-11-07 21:00-22:00Z, all sessions drop briefly; Kate is the Mahi contact.
Next: Beeks to confirm the new window (tickets NOCINT-847123, 848128, 848378) and answer the reboot/late-detection questions; Kate to re-confirm timing with 5ers; Arun to brief Beeks on the script and record the change via /change-record.
Refs: https://mahifx.slack.com/archives/C07AQJS4E80/p1790343904474559 https://mahifx.slack.com/archives/C07AQJS4E80/p1791206464396519 https://mahifx.slack.com/archives/C079M09MGGP/p1791558129864319 https://mahifx.slack.com/archives/C079M09MGGP/p1793812945757239


### stock-cfd-request — New stock CFD instruments (~57 tickers)
status: watching · since: 2026-09-29 · last: 2026-11-19
State: Andreas asked for ~55 US/EU single stocks and they were part of the retention offer. Isaac loaded all 57 into 5ers Compass as reference data on 2026-10-23 (names-only import; he skipped a change record, Liam flagged it, bounce was clean). Naming convention is still undecided (Liam's Finotive pattern vs Andrew's ticker consistency). Support is limited: no dividend, corporate-action or equity-news feed. B2Broker's 5ers session carries no stocks; Kate chased Andreas for symbol mappings (10-27, 11-04). On 2026-11-19 Kate said Yaniv will just use B2Broker's price for now as volumes are very small, so single stocks are paused on our side. Andrew asked whether an Anthropic stock is set up and noted that skipping stocks misses an attraction for some retail traders.
Next: nothing pending unless 5ers revive the request; Andrew may want a KB/upsell article on stock capacity.
Refs: https://mahifx.slack.com/archives/C07AQJS4E80/p1790672163941279 https://mahifx.slack.com/archives/C07AQJS4E80/p1793808948669859 https://mahifx.slack.com/archives/C079M09MGGP/p1795087873745739


### continuity-pool-1221 — LDN continuity pool dropped by EUW2 pool override
status: closed · since: 2026-12-21 · last: 2026-12-21 · closed: 2026-12-22
State: Closed: fixed 2026-12-21. Isaac disabled the LDN Arb execution rule at 13:44Z because the continuity pool looked removed. Kate's explanation: the liquidity-pool screen cannot set a region (Liam has asked for it), so the EUW2 pools she added 12-15 went in as an override with no region condition; linked instances share one config, so it replaced LDN's default and LDN dropped CONTINUITY_POOL_LDN on restart. Isaac's region split fixed it (13:53Z). On linked clients the region condition is added by hand until the screen supports it. Whether the Arb rule was re-enabled was not stated.
Refs: https://mahifx.slack.com/archives/C079M09MGGP/p1797860661448569 https://mahifx.slack.com/archives/C079M09MGGP/p1797866685121109

### xc-demo-flow — Moving demo/grad flow onto the XC
status: closed · since: 2026-07-29 · last: 2026-10-21 · closed: 2026-12-21
State: Closed: demo flow was the main reason for the XC push, but Yaniv balked at ~$35k extra for it; demo flow already runs on Mahi pricing ($4.86/M skew capture). ROI sim still owed and folded into the retention case (churn-risk-1020).
Closed: no activity since 2026-10-21; ROI sim ask folded into the retention case (churn-risk-1020).
Next: Kate to run the ROI sim and send Yaniv fill ratio / rejections.
Refs: https://mahifx.slack.com/archives/C079M09MGGP/p1785317110665399 https://mahifx.slack.com/archives/C079M09MGGP/p1787663051652619 https://mahifx.slack.com/archives/C079M09MGGP/p1787926196028439 https://mahifx.slack.com/archives/C079M09MGGP/p1792581592949149


### ctrader-rejects-1104 — cTrader rejections, Mid Distance Check
status: closed · since: 2026-11-04 · last: 2026-11-16 · closed: 2026-12-17
State: Closed: no activity since 2026-11-16; fix in place and assumed resolved. Earlier: Andreas asked why account 5054365 is rejected on the cTrader connection and attached a rejections spreadsheet. Rory found the trades were cancelled by Mid Distance Check, loosened the checks, and noted the cancelled trades showed sharp short-horizon yield. Andreas acknowledged. On 2026-11-16 Constantinos re-raised it (account 5054365 rejected for weeks); William replied the fix went in after the 11-04 flag and no further orders from that account have arrived since, so they should now fill; Constantinos will tell the client.
Refs: https://mahifx.slack.com/archives/C07AQJS4E80/p1793804704737239 https://mahifx.slack.com/archives/C07AQJS4E80/p1793806043573839 https://mahifx.slack.com/archives/C07AQJS4E80/p1794818929896019


### cpi-value-add-1110 — CPI 2026-11-10 value-add moment
status: closed · since: 2026-11-10 · last: 2026-11-10 · closed: 2026-12-14
State: Closed: no activity since 2026-11-10; moment delivered to client, assumed resolved. Earlier: Kate posted to 5ers (16:10 GMT) the funded-book gold result for the half hour around CPI: LR and skew ~$8.7k on $197M, $44/M vs $16.63/M Aug-Oct average (LR $14.03/M vs $9.60/M; skew $30.07/M vs $7.03/M, mostly in the first quarter hour), with Compass Yield Profiles and Price Forensics links. Yaniv appreciated the post-news reporting on the call.
Refs: https://mahifx.slack.com/archives/C07AQJS4E80/p1794327049343299


### crypto-sat-break-1107 — Crypto pricing gap during Saturday reboot
status: closed · since: 2026-11-09 · last: 2026-11-09 · closed: 2026-12-14
State: Closed: no activity since 2026-11-09; assumed resolved or 5ers adjusted the break. Earlier: Andreas asked why crypto pricing stopped 22:45-00:00 Cyprus time on Saturday 2026-11-07. Rory: it is Mahi's weekly Saturday reboot (FIX sessions closed 20:50-22:00 UTC, fixed in UTC, same every week); the apparent shift is the clock change. 5ers' server break (23:50-01:00 on GMT+2) is an hour late now, so prices stopped before their break and trading only resumed at 01:00 although Mahi priced from 00:00. Rory asked 5ers to move the Saturday crypto break to 22:50-00:00 GMT+2 for winter and revert in March; daily 23:55-00:05 break is fine. Rory also offered a Mahi backup-server connection if crypto should price through the window.
Next: Andreas to change the break (and remind in March) or take up the backup-server option.
Refs: https://mahifx.slack.com/archives/C07AQJS4E80/p1794231664793559 https://mahifx.slack.com/archives/C07AQJS4E80/p1794248083595669


### nfp-value-add-1106 — NFP 2026-11-06 value-add moment
status: closed · since: 2026-11-06 · last: 2026-11-06 · closed: 2026-12-14
State: Closed: no activity since 2026-11-06; moment delivered to client, assumed resolved. Earlier: Will's automated NFP sweep first read 5ers LR as ~$21k and skew as zero, then corrected for a 4x volume overcount (13:30-13:33 UTC: LR $5.2k on $126M, $41/M; gold $49/M vs ~$4.8/M the hour before; fleet rank 4th of 13 behind Infinox, IC and Alpha Capital). Kate found the skew-zero reading was an artefact: the skew counter updates only every 5-8 minutes, so the window fell between updates; skew is on (+$2,040 at 13:37:58), and Will fixed the skill. Kate challenged the LR dollar figure and published to 5ers (16:20 GMT) the funded-book gold result over the half hour around the number: ~$6k on $157M, $38/M vs a $16.63/M Aug-Oct average (LR $21.50/M, skew $16.80/M vs $7.03/M), with Compass Yield Profiles and Price Forensics links, offering a call. Kate also noted drop copies may not be coming through.
Next: Kate to follow up if 5ers ask for the call; check the drop-copy gap; Will's proposed skew-on replay sim is moot given skew is live (no owner named).
Refs: https://mahifx.slack.com/archives/C079M09MGGP/p1793978272170219 https://mahifx.slack.com/archives/C079M09MGGP/p1793980160428339 https://mahifx.slack.com/archives/C07AQJS4E80/p1793982051354099


### xc-order-cancels — Funded XC limit-order cancels and rejects
status: closed · since: 2026-09-11 · last: 2026-10-13 · closed: 2026-12-14
State: Closed: YB repriced limit orders at the bridge, so Mahi's LR/Mid Distance Check cancelled them as off market (up to half of orders 7-9 Oct). 2026-10-09 YB set SEND_ORIGINAL_REQUEST_PRICE=TRUE (keep it TRUE); fills ~99% afterwards, ~0.5% still cancelled. Market orders agreed 10-13; YB's question on 5ers Trade Server limit flow was left unanswered.
Watching: no activity since 2026-10-13; fills were ~99% after the fix.
Next: Kate/5ers to answer YB's 10-13 question (Trade Server flow to market) and YB to action it; keep SEND_ORIGINAL_REQUEST_PRICE=TRUE meanwhile.
Refs: https://mahifx.slack.com/archives/C0AUF6LBZ0Q/p1789122645463079 https://mahifx.slack.com/archives/C0AUF6LBZ0Q/p1791905136357879 https://mahifx.slack.com/archives/C0AUF6LBZ0Q/p1791892394986009 https://mahifx.slack.com/archives/C079M09MGGP/p1791891409913529

## Arc
- 2026-04 — B2Broker weekend session breaks caused crypto/CFD indicative pricing; crypto and CFD feed enrichment deployed (04-30/05-01)
- 2026-04-28 — T4B to YourBourse demo flow migration complete
- 2026-05-19 — cTrader US-client cutoff from 06-01; 5ers moving to YB with TradingView front-end
- 2026-07-18 — crypto outage during Compass release (B2Broker normalisation reset)
- 2026-07-28 — cross-connect into LD4/LD6 delivered after weeks of YB delay
- 2026-08-11 — YB LON1 DDoS caused stale-FIX episodes (also 06-12, 07-03, 07-31)
- 2026-08-17 — funded flow switched to the XC; fully routed via XC by 08-25
- 2026-08-20 — Yaniv: 5ers have not bought a new broker (only TSG); new senior manager joining
- 2026-09-25 — Beeks NIC degradation incident; 5ers off Mahi pricing/execution until 09-29
- 2026-10-20 — Yaniv signals intent to give 3 months' notice over Beeks incidents and a cheaper rival; C-level call set for 10-21
- 2026-10-27 — adaptive sized skew rolled out at 5ers as part of the retention plan
- 2026-11-06 — NFP: client told gold LR + skew earned $38/M vs $16.63/M average
- 2026-11-10 — Yaniv: rival results presented, 5ers to go live with it on a group soon; failover is his priority
