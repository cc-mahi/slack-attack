---
slug: valutrades
aliases: []
refs:
  vibepulse: ../VibePulse/.claude/clients/valutrades.yaml
  billing: ../MahiProduct/data/billing/clients.json     # entry: valutrades
  hosts: ../MahiProduct/data/client-hosts.json          # entry: valutrades
  wiki: ../MahiProduct/wiki/clients/valutrades.md
channels:
  internal-valutrades: CP7A1F8BT
  mahi-valutrades: CSLM3Q8AD
  mahi-valutrades-operations: C09HN93T0G2
contacts:
  - {name: "Graeme Watkins", role: "client senior decision-maker (commercial, algo/bridge strategy)", confidence: low}
  - {name: "Garry Bersnov", role: "client IT/integration — algo UAT, TT/QB, user admin", confidence: low}
  - {name: "Brandon Soo", role: "client infra — OneZero connections, LP feeds, IP whitelisting", confidence: low}
  - {name: "Andri Zamroni", role: "client trading ops — algo settings/limits, yield profiles", confidence: low}
  - {name: "Mohamad Richard", role: "client — Compass/Echo user requests", confidence: low}
  - {name: "Neil Whitehead", role: "client data/tech — backtesting, MySQL/Pulse queries (older lead)", confidence: low}
last_catchup: 2026-12-25T08:15:12Z
status: active
---

## Now
2026-12-25: algo orders cancelled again at the 12-24 early close (RCM-X end-time reject); client taking it to TT. 2026-12-22: Surya may need an extra FIX trade session (TT Algo Straits vs UBS flow), cost check pending. Open from 2026-12-14: NQ algo credit-limit reject loop on TT/OneZero, BOLT 3h duration, Compass 27.1 verification, NYC hazelcastNode OOM at Sunday restarts (heap to 2048 MB). Aurora (CME Chicago) Compass proposal looks good to Graeme; awaiting hosting-venue feedback.
Open with client: revert algo cutoff to prior setting, CME early-close handling, replica-DB move, unexplained "Valutrades" LP on FEED1, Compass/Echo access requests. Moved to Indonesia entity PT Surya Anugrah Mulya (2026-11-01).
Active broker client (LDN + NYC, Beeks-hosted): algo routing via TT and QB through OneZero; bridge quote stalled since 2026-10-12.

## Streams

### algo-close-cutoff — Algo orders to TT expire before NY close; 1-minute cutoff being reverted
status: open · since: 2026-11-23 · last: 2026-12-25
State: Recurred 2026-12-24/25 (Christmas Eve early close): Surya overnight asked why trades (also NQ, Oil) were cancelled; William Denny said TT cancelled them. Garry asked for Mahi-to-TT logs on a GC Feb27 POV order rejected "EXT GW: RCM-X: end time must be before market close"; Nathan Burch posted them 2026-12-25 and Garry will take it to TT. 2026-12-10: Garry asked Liam to revert the cutoff to its previous setting (TT confirmed 1 minute before close is not possible); ScalePOV orders had been rejected 11-20 and 11-24 at a 2-minute cutoff, then 1 minute set via CHG-2611-WYCS (5 checks pending).
Next: Client raises the 2026-12-24 cancel with TT; Liam reverts the algo cutoff (CHG-2611-WYCS) to the previous setting and confirms to Garry; Liam still owes the CHG-2611-WYCS verification.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1795423437925179 https://mahifx.slack.com/archives/CSLM3Q8AD/p1798135159679379 https://mahifx.slack.com/archives/C09HN93T0G2/p1798166477883149


### surya-trade-session — Client may need an extra FIX trade session from Surya hub
status: open · since: 2026-12-22 · last: 2026-12-23
State: On 2026-12-22 Slava (Surya) said an extra trade session from the Surya hub to Mahi may be needed (not confirmed) and asked about cost; it separates TT Algo Straits flow from UBS and can use the existing pricing sessions. Internally (2026-12-23) Daria Horton judged it another TT passthrough gateway, free under the one addendum; Liam Cordelle agreed ("I'd probably just do it", might help the CME deal). Andrew Morgan noted Slava is chasing as if it were a done deal.
Next: Daria tells the client tomorrow (2026-12-24) it is free, if no internal objections.
Refs: https://mahifx.slack.com/archives/CSLM3Q8AD/p1797915379269849 https://mahifx.slack.com/archives/CP7A1F8BT/p1797996747777569


### ab-book-queries — A/B book classification requests from overnight team
status: open · since: 2026-07-08 · last: 2026-12-17
State: Recurring: the client overnight desk posts "please advise Ac <id>" and a Mahi analyst replies A or B book with a chart, usually within minutes (latest 2026-12-17: Nathan Burch told the overnight desk account 86513793 is A-Book (toxic, profitable) in 15 min; 2026-12-03: Graeme asked about 7 SAM-prefixed accounts, Rory King answered all look A book and interconnected in about 13 min; 2026-11-25 one account was B book). Calls are not stored for programmatic pull (Shyam Hari, 2026-11-26). Andri asked how to read the chart; not yet told where to view it.
Next: Mahi tells Andri where the yield profile can be viewed (Echo/Compass).
Refs: https://mahifx.slack.com/archives/CSLM3Q8AD/p1783493649978839 https://mahifx.slack.com/archives/CSLM3Q8AD/p1795784838828099 https://mahifx.slack.com/archives/CSLM3Q8AD/p1797535947418699 https://mahifx.slack.com/archives/CSLM3Q8AD/p1797536891290269


### aurora-colo-quote — Client asks for Compass in CME Aurora Chicago colocation
status: open · since: 2026-12-04 · last: 2026-12-15
State: Graeme Watkins emailed on 2026-12-04 that the AMB hedge fund plans to colocate in CME Aurora (Chicago): vendors by year end, deployment by end of January, March at the latest. He asked for hosting options and costs and a quote for another Compass instance with realtime CME data, fast price interface, Parquet output, execution to CQG/TT/QB and NOP limits. James Furness replied internally that Mahi is integrated directly with CME (multicast market data free, orders need an EPAM license) and that direct execution may suit better than via CQG/TT. On 2026-12-15 Andrew Morgan relayed internally Graeme's reply that the proposal looks good at this stage and he is waiting for feedback from hosting venues before next steps, so a proposal reached the client (the proposal itself is not in the channels read).
Next: client reports back after hosting-venue feedback; Mahi follows up on next steps and the formal quote.
Refs: https://mahifx.slack.com/archives/CP7A1F8BT/p1796384501479229 https://mahifx.slack.com/archives/CP7A1F8BT/p1797346077200589


### tt-nq-credit-retries — NQ algo orders rejected by TT credit limit, retried in bursts
status: open · since: 2026-12-14 · last: 2026-12-14
State: From about 15:05Z on 2026-12-14 NQ (US100) algo orders on the StoneX/Surya TT passthrough were rejected by TT because required credit exceeded the risk group's Span Credit Limit (430142); Liam Cordelle showed the reject is TT's, forwarded by Mahi, but OneZero kept retrying in bursts about once a minute. Graeme Watkins forced a failover by turning off the Mahi connection, then had the Surya-01 taker disconnected from the dashboard; the session logged out at 15:19:44Z and the retries stopped. The desk traded NQ manually and was told to reconnect and align positions.
Next: Brandon checks the StoneX limits and adds them to the Surya hub; Garry chases client IT to get back to IOC.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1797260845962759 https://mahifx.slack.com/archives/C09HN93T0G2/p1797262133474919


### nyc-tmp-fill-incident — Client DB report filled NYC /tmp, fills not delivered
status: open · since: 2026-11-20 · last: 2026-12-14
State: On 2026-11-20 a client markout query (valu.user) filled the NYC master's /tmp, so 39 fills were never reported to the client and 502 HOUSE1PositionHistory rows are missing. Resolved the same day: William Denny booked position adjustments and closed the risk; client agreed and Neil Whitehead said the query will not be run again. Liam Cordelle said client queries move to a replica DB (details posted 2026-11-27); Neil should use yieldprofiles_latest in Pulse. Liam chased again on 2026-12-14 asking the client to switch queries to the replica; Graeme Watkins told Neil to do so and check with Hendra's team. No client confirmation yet.
Next: client moves all valu.user queries to the replica (valutrades-ny-trading-2, port 3306, same credentials) and confirms; Mahi (Maten Rehimi) then removes valu.user access to the primary; Leonardo checks other parties' persistence gaps; longer term move FIX stores / MariaDB tmpdir off the 4.8G /tmp and consider a max_statement_time limit for valu.user.
Refs: https://mahifx.slack.com/archives/CP7A1F8BT/p1795160898098069 https://mahifx.slack.com/archives/C09HN93T0G2/p1797242387407109


### compass-27-1-upgrade — Compass 27.1 release live at weekend restart 2026-12-13
status: open · since: 2026-12-04 · last: 2026-12-13
State: Liam Cordelle told the client 2026-12-11 of the weekend upgrade (CHG-2612-NFNS, Compass 27.1). Implemented; as of 2026-12-13 15:04Z 7 of 8 verification checks were pending. The 26.4 upgrade of 2026-12-06 is folded in. A post-upgrade TLS disconnect on the OneZero PTR session surfaced 2026-12-14 (see ptr-tls-disconnect).
Next: Liam completes CHG-2612-NFNS verification by 2026-12-15.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1796998974779879 https://mahifx.slack.com/archives/CP7A1F8BT/p1797174278946919


### pulse-s3-replication — Client asks to repoint Pulse parquet replication to mfx-pulse-ldn
status: open · since: 2026-12-12 · last: 2026-12-12
State: On 2026-12-12 Neil Whitehead asked Liam Cordelle to change the destination of the client's Pulse parquet S3 replication to the mfx-pulse-ldn bucket, posting the bucket policy he set for the replication role and offering a test file to check permissions. No Mahi reply seen.
Next: Liam changes the replication destination and confirms with Neil.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1797085068787519


### echo-compass-users — Echo/Compass user admin
status: open · since: 2026-09-01 · last: 2026-12-11
State: On 2026-12-11 Mohamad Richard (Surya) asked for Compass and Echo access for another Surya account and Daria Horton said yes; not yet confirmed done. Slava's credentials (2026-11-04) and Garry's email/password reset (2026-10-26) were promised, not confirmed.
Next: Mahi (Daria Horton) creates and sends the new account's Echo/Compass access; Liam adds Garry's email and resets the overnight password; Daria sends Slava's credentials.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1788234307503689 https://mahifx.slack.com/archives/C09HN93T0G2/p1793767610138899 https://mahifx.slack.com/archives/CSLM3Q8AD/p1796968579153649 https://mahifx.slack.com/archives/CSLM3Q8AD/p1796968686227789


### uat-migration — Mahi migrating client UAT environment (us-east-1) to new servers
status: open · since: 2026-11-25 · last: 2026-12-11
State: Maten Rehimi asked the client 2026-11-25 to get OneZero UAT and QB to whitelist Mahi's new UAT IP; on 2026-11-26 Brandon said OneZero was done and asked Mahi to whitelist 108.136.145.119. On 2026-12-11 Maten said the Compass UAT rebuild in Mahi's AWS account is nearly done, pending TT testing on the client side; Andrew Morgan asked him to reassure Neil Whitehead (who was chasing it) 1-1, and Liam Cordelle still owes Neil an email reply.
Next: Maten messages Neil and Liam replies to his email; client completes TT testing on the new UAT; Brandon confirms QB whitelisting.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1795617474509929 https://mahifx.slack.com/archives/CP7A1F8BT/p1796988260306299


### qb-uat-pov-rejects — QB UAT session rejects POV orders, client asks why orders keep coming
status: open · since: 2026-12-10 · last: 2026-12-10
State: On 2026-12-10 Garry asked why Mahi keeps sending new orders after a rejection on the UAT QB connection. Maten Rehimi answered that Mahi is not resending: each is a new order received from OneZero with algo string POV;1;5;5, which the QB UAT connection rejects because it supports only BOLT; the client must ask OneZero/QB why new orders keep arriving. Rory King had said Mahi would look into it and revert.
Next: client raises with OneZero/QB (or sends BOLT only); Mahi (Rory King) confirms back.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1796894330418869 https://mahifx.slack.com/archives/C09HN93T0G2/p1796898517773909


### oz-nano-queue-disc — OneZero Nano queue limit force-disconnected Mahi FIX session
status: open · since: 2026-12-09 · last: 2026-12-09
State: At 19:20Z on 2026-12-09 OneZero force-disconnected the Mahi quote session (Surya_Live_Q to MahiFX_Live_Q) because its Nano message queue hit 16193 against a 16192 limit; the client overnight desk flagged it and later confirmed prices looked good again. Shyam Hari attributed it to back-to-back liquidity refresh profile edits made during the FOMC news event and will raise it with the dev team.
Next: Mahi dev looks at why rapid profile edits flood the quote queue; Shyam reports back.
Refs: https://mahifx.slack.com/archives/CSLM3Q8AD/p1796844286985329


### nyc-hazelcast-oom — NYC hazelcastNode OOM at weekend restart took down signalProxyTx1
status: open · since: 2026-11-15 · last: 2026-12-06
State: After the 2026-12-06 Sunday restart hazelcastNode on the NYC trading-2 server hit OutOfMemoryError (1024 MB heap; most of the fleet runs 2048 MB), and during the cluster change the stream-ID allocation reissued a duplicate ID, so signalProxyTx1 shut down and was down 03:54-05:35Z until Noel S restarted it. Markets were closed, no trading impact. The OOM has hit every Sunday for four weeks (15 Nov to 6 Dec). London is unaffected. Dev: the ID counter went backwards when a member died mid-allocation.
Next: Mahi raises NYC hazelcastNode heap to 2048 MB before next weekend (change record, Infra-Deploy, Hazelcast restart); confirm no recent Compass config edits touched signal feeds; Dev looks at the stream-ID counter.
Refs: https://mahifx.slack.com/archives/CP7A1F8BT/p1796536352959169


### ldn-mdproxy-dead — LDN marketDataProxy points at a server that no longer runs Compass
status: open · since: 2026-12-01 · last: 2026-12-01
State: James Furness found on 2026-12-01 that LDN `marketDataProxy` still targets the old reporting server via a 2020 `always` rule; nothing listens there, so it has received nothing and retries about once a minute. NYC is unaffected. A coming firewall change will turn the refusals into timeouts, no functional change.
Next: Mahi removes the 2020 rule and, if LDN needs no proxying, `marketDataProxy` from LDN config via change-record and infra-deploy.
Refs: https://mahifx.slack.com/archives/CP7A1F8BT/p1796137794341889


### nov-value-add-report — November value-add report held, not sent
status: open · since: 2026-12-01 · last: 2026-12-01
State: Will Carter posted the November report and client email draft 2026-12-01; rory.king replied "hold". October was also held (LR below the fixed fee), to be revisited once the hedger figure is in.
Next: Mahi adds the hedger figure to the report before revisiting sign-off.
Refs: https://mahifx.slack.com/archives/CP7A1F8BT/p1796117464123359 https://mahifx.slack.com/archives/CP7A1F8BT/p1796118013809759


### cme-early-close — CME early closes leave TT algo orders hanging
status: open · since: 2026-11-26 · last: 2026-11-29
State: On the 2026-11-26 CME early close Mahi sent algo orders expiring after the close; TT/CME rejected them, Mahi relayed a cancel to OneZero and OneZero resubmitted 1 ms later, so orders looped. It repeated 2026-11-27 (gold Feb and Nasdaq hanging); Isaac Dann cancelled them and Graeme Watkins disabled the Mahi AMB and Surya connections on the OneZero side so orders chunk while the desk traded manually. No agreed early-closure handling yet.
Next: Mahi and the client agree how early closures are handled (Mahi has no CME holiday calendar); Mahi decides how to re-enable the AMB and Surya connections.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1795714611396679 https://mahifx.slack.com/archives/C09HN93T0G2/p1795771473573759 https://mahifx.slack.com/archives/C09HN93T0G2/p1795996264798789


### stonex-child-execs — Child-order exec reports on StoneX TT connection trigger alerts
status: open · since: 2026-11-25 · last: 2026-11-26
State: Maten Rehimi told the client on 2026-11-25 that child-order exec reports on the StoneX/Surya TT connection trigger Mahi alerting (as on SURYA_RETAIL) and asked them to disable the first two options; Graeme Watkins had Brandon ask StoneX. On 2026-11-26 Brandon asked Mahi to show where the setting is in TT.
Next: Mahi (Maten Rehimi) shows Brandon where the setting is in TT; client asks StoneX to disable it.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1795621196455869 https://mahifx.slack.com/archives/C09HN93T0G2/p1795668338524089


### java25-london — Java 25 upgrade on London servers rolled back
status: open · since: 2026-11-26 · last: 2026-11-26
State: Liam Cordelle's CHG-2611-5FWA (Java 25 on the London servers, first on CentOS 7) failed verification and was rolled back 2026-11-26; no client impact raised.
Next: Liam decides whether to retry.
Refs: https://mahifx.slack.com/archives/CP7A1F8BT/p1795694851341679 https://mahifx.slack.com/archives/CP7A1F8BT/p1795702220729089


### qb-bolt-params — Client to send BOLT algo orders with duration/volume params
status: watching · since: 2026-12-14 · last: 2026-12-17
State: On 2026-12-14 Graeme Watkins asked what string to send to use QB BOLT again (3 hour duration, 6% volume cap, passive mode) and posted the QB FIX spec. Liam Cordelle gave the format `BOLT;<mode>;<percentVolume>;<eventPause>;<liquidityAggressThreshold>;<triggerDuration>;<durationMinutes>`, so `BOLT;-1;0.06;_;_;_;180` (all fields required, `_` for default); Mahi's fallback is 60 minutes with QB defaults. Graeme then asked for a 3-hour duration with the same end-of-day logic as TT, and said test trades start 2026-12-15; on 2026-12-17 he reported a couple of QB test trades executed and looking ok, and Liam Cordelle replied the same day that all looks good. See qb-uat-pov-rejects for the earlier UAT reject.
Next: Liam confirms the 3-hour fallback with TT-style end-of-day logic if the client still wants it.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1797247264378109 https://mahifx.slack.com/archives/C09HN93T0G2/p1797500063557369


### contract-rolls — Futures and CFD rolls announced by client
status: watching · since: 2026-08-18 · last: 2026-12-16
State: Client posts FYIs for rolls (USOIL, US100, gold Dec2026 to Feb2027 for AMB and Surya, latest 2026-12-16: USOil Jan to Feb 2027 and US100 Dec 2026 to Mar 2027 for AMB and Surya, acknowledged by Shyam Hari); Mahi acknowledges. Garry asked on 2026-08-18 whether symbol pricing switches automatically on a roll.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1787042749088329 https://mahifx.slack.com/archives/C09HN93T0G2/p1797403489888019


### efp-gold-quote — Client asks for a derived gold EFP (futures minus spot) quote
status: watching · since: 2026-11-23 · last: 2026-11-23
State: Brandon Soo emailed Bonnie Cassidy on 2026-11-23 with ten questions on whether Mahi can publish a derived gold EFP instrument (futures minus spot; OneZero synthetics cannot subtract symbols). Andrew Morgan said it does not exist but could be built and asked if the client will pay; Liam Cordelle said it is new work and suggested a quant ticket. Bonnie created the ticket and asked Graeme Watkins, who said to quote; she expects he will want it free. No activity since 2026-11-23; downgraded to watching pending client reply.
Next: Bonnie gets Graeme's appetite to pay; quant team scopes via the ticket and answers Brandon's questions; Mahi quotes.
Refs: https://mahifx.slack.com/archives/CP7A1F8BT/p1795426648207919 https://mahifx.slack.com/archives/CP7A1F8BT/p1795446991718259


### feed1-valutrades-lp — Unknown "Valutrades" LP on client FEED1 quote session
status: watching · since: 2026-11-22 · last: 2026-11-23
State: After the 2026-11-22 market open Shyam Hari noticed an LP labelled "Valutrades" on the client's FEED1 quote session (ValuCY_Live_Q) that Mahi has not set up, so its prices are unused; he asked what it is and whether the client wants it used. Garry Bersnov replied 2026-11-23 that the client is still discussing internally. No activity since 2026-11-23; downgraded to watching pending client reply.
Next: client (Garry) decides and tells Mahi whether to use the LP.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1795388473669799 https://mahifx.slack.com/archives/C09HN93T0G2/p1795413133774249


### icdx-pricing-failover — ICDX pricing rules moved off VT connections
status: watching · since: 2026-11-17 · last: 2026-11-17
State: On 2026-11-17 Garry said the client no longer uses VT connections and asked Mahi to update the ICDX pricing rules to a new priority and failover order: ISP_OZNY4_RETAIL_MARGIN_SURYA primary, JUMP_OZNY4_RETAIL_MARGIN_SURYA first failover, VELO_OZNY4_RETAIL_MARGIN_SURYA second failover. Shyam Hari replied that Mahi will get it sorted.
Watching: quiet 34d.
Next: Mahi (Shyam Hari) applies the ICDX pricing-rule change and confirms to Garry.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1794894754394429 https://mahifx.slack.com/archives/C09HN93T0G2/p1794894979002469


### profile-recs-creds — Programmatic access to Mahi profile recommendations
status: watching · since: 2026-10-23 · last: 2026-11-17
State: Brandon asked 2026-10-23 for credentials to pull profile recommendations programmatically. Read-only MySQL access opened for four client IPs via CHG-2611-68EZ and CHG-2611-E19T (Leonardo Borsi); the grant was missing for 13.218.4.162 on 2026-11-16, Neil Whitehead acknowledged 2026-11-17. nyc-tmp-fill-incident now moves these queries to a replica.
Watching: quiet 34d.
Next: CHG-2611-68EZ and CHG-2611-E19T implemented with GRANTS copied and MySQL access confirmed for all four IPs (Mahi, Shyam Hari / Leonardo Borsi); Mahi confirms to Neil.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1792729759993029 https://mahifx.slack.com/archives/C09HN93T0G2/p1794827657406459 https://mahifx.slack.com/archives/CP7A1F8BT/p1794909021865319 https://mahifx.slack.com/archives/C09HN93T0G2/p1794928110365059


### algo-uat-testing — Algo config strings via TT / QB (UAT then prod)
status: watching · since: 2026-08-19 · last: 2026-11-08
State: Watching: no activity since 2026-11-08, when Garry said the client would send algo parameters from its side on 2026-11-09 and asked whether the parameter service is ready in Production; Mahi has not replied. Client sends params in tag 58, Mahi maps to tag 448 (TWAP+, POV, ScalePOV to TT; BOLT to QB); no params means Mahi config is used, malformed params reject. UAT: TT ScalePOV and QB UAT orders unfilled and client chasing both (see qb-uat-pov-rejects for the 2026-12-10 QB reject).
Next: Mahi confirms to Garry whether the algo parameter service is ready in Production (client sends params 2026-11-09); client raises the TT cancel with TT; Liam answers Graeme on a UAT GUI; client answers Liam on disabling the UAT timeout; client chases TT and QB; Mahi supplies FIX logs on request.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1787128423896719 https://mahifx.slack.com/archives/C09HN93T0G2/p1794135431610409


### surya-entity-move — Client moved to Indonesian entity PT Surya Anugrah Mulya
status: watching · since: 2026-11-01 · last: 2026-11-01
State: Nicole Vivian posted on 2026-11-01 that Valutrades has moved to its Indonesia entity, PT Surya Anugrah Mulya, with new commercial and Mahi-system-support contacts on the client side (addresses in the thread). No follow-up on contract party, billing or the Surya TT connection since; no activity since 2026-11-01, downgraded to watching.
Next: Mahi to check whether the contracting/billing party and client-channel contacts need updating.
Refs: https://mahifx.slack.com/archives/CP7A1F8BT/p1793566129040399


### feed-lp-routing — LP feed routing (B2Broker, JT)
status: watching · since: 2026-08-12 · last: 2026-10-28
State: New LPs (JT, GCEX, B2) caused FEED4 disconnections; B2 duplicate resolved 2026-10-05 by moving the selector to FEED1. On 2026-10-28 Garry asked Rory what to do to add JT_OZNY4_RETAIL_MARGIN_VT given another LP shares FEED4 with JT; Shyam Hari said Mahi will check. Downgraded to watching: no activity for 33d; Mahi to answer Garry.
Next: Mahi (Shyam Hari/Rory) answers Garry on how to add the JT market.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1787633651014009 https://mahifx.slack.com/archives/C09HN93T0G2/p1793168593978109


### support-channel-teams — Client asks about Microsoft Teams support channel
status: watching · since: 2026-10-27 · last: 2026-10-27
State: Brandon asked whether Mahi supports Microsoft Teams for support (client compliance). Shyam Hari said no, Slack or email preferred, and asked for the requirement. No client reply yet. Downgraded to watching: no activity for 31d; Brandon to share the compliance detail.
Next: Brandon shares the compliance detail; Mahi decides whether to accommodate.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1793071670570599 https://mahifx.slack.com/archives/C09HN93T0G2/p1793072932042059


### ptr-tls-disconnect — OneZero PTR session rejected Compass TLS after weekend upgrade
status: closed · since: 2026-12-14 · last: 2026-12-14 · closed: 2026-12-14
State: Garry reported 2026-12-14 that the Post Trade reporter adapter to OneZero (VT hub) was disconnected (OneZero stunnel: unsupported protocol, from the 2026-12-13 restart). Daria Horton traced it to the weekend upgrade making Compass offer TLSv1.2; Daria updated Mahi's side (TLSv1) and the session logged on; fix persists.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1797221174600519 https://mahifx.slack.com/archives/C09HN93T0G2/p1797226215363329


### beeks-portal-leftovers — Client's Beeks portal still lists servers Mahi may have retired
status: closed · since: 2026-12-11 · last: 2026-12-11 · closed: 2026-12-14
State: Neil Whitehead asked 2026-12-11 whether leftover Beeks portal items are in Mahi's management; Liam Cordelle replied they have been moved into Mahi's portal.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1796972144807429 https://mahifx.slack.com/archives/C09HN93T0G2/p1796996540582929


### compass-26-4-upgrade — Compass 26.4 release staged for weekend of 2026-12-05
status: closed · since: 2026-12-04 · last: 2026-12-04 · closed: 2026-12-14
State: merged into compass-27-1-upgrade. 26.4 went live at the 2026-12-06 restart with no client issue seen beyond nyc-hazelcast-oom.
Refs: https://mahifx.slack.com/archives/C0C1UHPLZPF/p1796400219100659 https://mahifx.slack.com/archives/CSLM3Q8AD/p1796400659714559


### dashboard-stability — Compass dashboard and admin outages
status: closed · since: 2026-08-17 · last: 2026-11-05 · closed: 2026-12-11
State: closed; no open item.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1789937493122649 https://mahifx.slack.com/archives/CSLM3Q8AD/p1793838767664399 https://mahifx.slack.com/archives/CSLM3Q8AD/p1793858285175349


### overnight-reconnects — Overnight connection fixes
status: closed · since: 2026-08-18 · last: 2026-10-25 · closed: 2026-12-11
State: closed; no open item.
Refs: https://mahifx.slack.com/archives/CSLM3Q8AD/p1787088431402609 https://mahifx.slack.com/archives/CSLM3Q8AD/p1792962970307259


### oz-backup-whitelist — Whitelist OneZero hub backup IPs
status: closed · since: 2026-10-22 · last: 2026-10-23 · closed: 2026-12-23
State: Brandon asked to whitelist the OneZero NY backup IPs towards Mahi maker adapters (traced 2026-10-23); Maten Rehimi asked clarifying questions. Not whitelisted; no activity since 2026-10-23; closed as assumed resolved/abandoned.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1792659558042959 https://mahifx.slack.com/archives/C09HN93T0G2/p1792746206556109


### phillip-tt-removal — Remove deactivated Phillip TT connection
status: closed · since: 2026-10-23 · last: 2026-10-23 · closed: 2026-12-23
State: Client stopped using the Phillip TT connection; Liam Cordelle removed it from Mahi's side 2026-10-23. No activity since; closed as assumed resolved.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1792758756367069 https://mahifx.slack.com/archives/C09HN93T0G2/p1792776666037109


### lr-setting-location — Client cannot find Liquidity Reduction setting in new screen
status: closed · since: 2026-10-22 · last: 2026-10-22 · closed: 2026-12-22
State: Isaac Dann pointed Andri Zamroni to the configure channel / Liquidity Reduction menu on ICDX_MINI; no client reply since 2026-10-22; assumed resolved.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1792651200738679 https://mahifx.slack.com/archives/C09HN93T0G2/p1792658285372589


### stonex-surya-tt — New StoneX/Surya TT connection via OneZero
status: closed · since: 2026-09-15 · last: 2026-10-13 · closed: 2026-12-14
State: StoneX/Surya TT connection built and logged on 2026-10-09; the 2026-10-13 test trade was rejected (no connection_id for BankAlgo) and the client was to check with TT. No activity since 2026-10-13; assumed resolved or folded into later TT threads (stonex-child-execs).
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1789466674694669 https://mahifx.slack.com/archives/C09HN93T0G2/p1791889319503849


### algo-order-limits — Max order size limits on TT sessions
status: closed · since: 2026-10-08 · last: 2026-10-12 · closed: 2026-12-14
State: UAT limits removed 2026-10-12; no activity since; assumed resolved.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1791450035281399 https://mahifx.slack.com/archives/C09HN93T0G2/p1791802948207999


### bridge-commercial — Bridge to production: pricing and scope
status: closed · since: 2026-08-03 · last: 2026-10-12 · closed: 2026-12-14
State: Bridge-to-production quote (up to $5k/month) relayed 2026-10-12; client targeted a 1 Jan launch with sign-off by mid-Nov. No sign-off or reply seen since 2026-10-12; assumed stalled, reopen if the client revives it.
Refs: https://mahifx.slack.com/archives/CP7A1F8BT/p1785744760869439 https://mahifx.slack.com/archives/CP7A1F8BT/p1791798007442899

## Arc
- 2026-05-21 — Both SOWs signed: Scale POV and Quantitative Brokers (QB)
- 2026-07 — QB production session live (early July)
- 2026-07-30 — Client asks to move Compass hosting off Beeks
- 2026-08-26 — GreySpark reference call (Project Redwood): NPS 9/10, very happy to promote
- 2026-09-09 — Press report: Valutrades stops CFD client onboarding globally
- 2026-10-12 — Bridge-to-production quote (~$5k/month) relayed to Graeme; targets 1 Jan launch
- 2026-11-01 — Valutrades moves to Indonesian entity PT Surya Anugrah Mulya; new contact details
