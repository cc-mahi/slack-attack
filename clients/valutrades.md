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
last_catchup: 2026-12-14T08:12:57Z
status: active
---

## Now
Aurora (CME Chicago) Compass instance requested 2026-12-04, deployment by end of January, no quote sent yet. NYC hazelcastNode OOMs at every Sunday restart (4 weeks; 2026-12-06 took signalProxyTx1 down 1h40m): heap raise to 2048 MB needed before next weekend. Compass 27.1 went out at the 2026-12-13 restart (verification due 2026-12-15); a TLS mismatch on the OneZero PTR session was fixed 2026-12-14. 2026-12-10: client asked Liam to revert the algo cutoff (TT cannot do 1 minute); 2026-12-09 OneZero queue limit disconnected the quote session during FOMC profile edits; UAT QB rejects POV (BOLT only).
Moved to its Indonesia entity PT Surya Anugrah Mulya (2026-11-01). CME early closes (2026-11-26/27) left TT algo orders hanging with no early-close calendar at Mahi; client disabled the Mahi AMB/Surya connections and traded manually, handling still to be agreed. Client queries moving to a replica DB after the 2026-11-20 NYC /tmp incident; Mahi UAT moving to new servers.
Unexplained LP labelled "Valutrades" on its FEED1 quote session awaits client decision. 2026-12-11: Surya asked for more Compass/Echo access and queried leftover Beeks portal items.
Active broker client (LDN + NYC, Beeks-hosted): algo routing via TT and QB through OneZero, StoneX/Surya TT, pending bridge-to-production quote (~$5k/month offered 2026-10-12, 1 Jan launch targeted). Very happy per GreySpark call 2026-08-26 but stopped CFD client onboarding globally (2026-09-09).

## Streams

### compass-27-1-upgrade — Compass 27.1 release live at weekend restart 2026-12-13
status: open · since: 2026-12-04 · last: 2026-12-13
State: Liam Cordelle told the client on 2026-12-11 the environment upgrades this weekend (CHG-2612-NFNS, Compass 27.1, window 2026-12-11 16:00Z to 2026-12-13 04:05Z). Implemented; as of 2026-12-13 15:04Z 7 of 8 verification checks were pending, Liam to verify by 2026-12-15. The 26.4 upgrade of 2026-12-06 is folded in. A post-upgrade TLS disconnect on the OneZero PTR session surfaced 2026-12-14 (see ptr-tls-disconnect).
Next: Liam completes CHG-2612-NFNS verification by 2026-12-15.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1796998974779879 https://mahifx.slack.com/archives/CP7A1F8BT/p1797174278946919

### pulse-s3-replication — Client asks to repoint Pulse parquet replication to mfx-pulse-ldn
status: open · since: 2026-12-12 · last: 2026-12-12
State: On 2026-12-12 Neil Whitehead asked Liam Cordelle to change the destination of the client's Pulse parquet S3 replication to the mfx-pulse-ldn bucket, posting the bucket policy he set for the replication role and offering a test file to check permissions. No Mahi reply seen.
Next: Liam changes the replication destination and confirms with Neil.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1797085068787519

### echo-compass-users — Echo/Compass user admin
status: open · since: 2026-09-01 · last: 2026-12-11
State: On 2026-12-11 Mohamad Richard (Surya) asked for Compass and Echo access for another Surya account and Daria Horton said yes; not yet confirmed done. Earlier: Slava's credentials (2026-11-04) and Garry's email/overnight password reset (2026-10-26) were promised, not confirmed. 
Next: Mahi (Daria Horton) creates and sends the new account's Echo/Compass access; Liam adds Garry's email and resets the overnight password; Daria sends Slava's credentials.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1788234307503689 https://mahifx.slack.com/archives/C09HN93T0G2/p1793767610138899 https://mahifx.slack.com/archives/CSLM3Q8AD/p1796968579153649 https://mahifx.slack.com/archives/CSLM3Q8AD/p1796968686227789

### beeks-portal-leftovers — Client's Beeks portal still lists servers Mahi may have retired
status: closed · since: 2026-12-11 · last: 2026-12-11 · closed: 2026-12-14
State: Neil Whitehead asked 2026-12-11 whether leftover Beeks portal items are in Mahi's management; Liam Cordelle replied they have been moved into Mahi's portal.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1796972144807429 https://mahifx.slack.com/archives/C09HN93T0G2/p1796996540582929

### algo-close-cutoff — Algo orders to TT expire before NY close; 1-minute cutoff being reverted
status: open · since: 2026-11-23 · last: 2026-12-10
State: On 2026-12-10 Garry asked Liam to revert the cutoff from 1 minute to its previous configuration because TT confirmed a 1-minute-before-close setting is not possible. History: ScalePOV orders were rejected ("end time must be before market close") on 2026-11-20 and 11-24 with a 2-minute cutoff before the 17:00 NY close; Liam set 1 minute via CHG-2611-WYCS (5 verification checks pending).
Next: Liam reverts the algo cutoff (CHG-2611-WYCS) to the previous setting and confirms to Garry; Liam still owes the CHG-2611-WYCS verification.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1795423437925179 https://mahifx.slack.com/archives/C09HN93T0G2/p1795607210353599 https://mahifx.slack.com/archives/C09HN93T0G2/p1795694335996299 https://mahifx.slack.com/archives/C09HN93T0G2/p1796879257435559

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

### aurora-colo-quote — Client asks for Compass in CME Aurora Chicago colocation
status: open · since: 2026-12-04 · last: 2026-12-07
State: Graeme Watkins emailed on 2026-12-04 that the AMB hedge fund plans to colocate in CME Aurora (Chicago): vendors by year end, deployment by end of January, March at the latest. He asked for hosting options and costs, a quote for another Compass instance with realtime CME data, a fast binary or FIX price interface, Parquet quote output, execution to CQG/TT/TT Algo/QB Algo, and company-wide plus per-session NOP limits. James Furness replied internally that Mahi is integrated directly with CME (multicast market data free, orders need an EPAM license) and that direct execution may suit better than via CQG/TT. Nathan Burch logged the request on the wiki on 2026-12-07. No client-facing reply or quote seen yet.
Next: Mahi answers Graeme and prices the Aurora instance (hosting, Compass, EPAM license) before year end.
Refs: https://mahifx.slack.com/archives/CP7A1F8BT/p1796384501479229 https://mahifx.slack.com/archives/CP7A1F8BT/p1796626165756869

### nyc-hazelcast-oom — NYC hazelcastNode OOM at weekend restart took down signalProxyTx1
status: open · since: 2026-11-15 · last: 2026-12-06
State: After the 2026-12-06 Sunday restart hazelcastNode on the NYC trading-2 server hit OutOfMemoryError (1024 MB heap; most of the fleet runs 2048 MB), and during the cluster change the stream-ID allocation reissued a duplicate ID, so signalProxyTx1 shut down and was down 03:54-05:35Z until Noel S restarted it. Markets were closed, no trading impact. The OOM has happened every Sunday for four weeks (15, 22, 29 Nov, 6 Dec); on 29 Nov signalProxyTx1 also needed a second start. London is unaffected. Dev issue: the ID counter went backwards when a member died mid-allocation.
Next: Mahi raises NYC hazelcastNode heap to 2048 MB before next weekend (change record, Infra-Deploy, Hazelcast restart); confirm no recent Compass config edits touched signal feeds; Dev looks at the stream-ID counter.
Refs: https://mahifx.slack.com/archives/CP7A1F8BT/p1796536352959169

### compass-26-4-upgrade — Compass 26.4 release staged for weekend of 2026-12-05
status: closed · since: 2026-12-04 · last: 2026-12-04 · closed: 2026-12-14
State: merged into compass-27-1-upgrade. 26.4 went live at the 2026-12-06 restart with no client issue seen beyond nyc-hazelcast-oom.
Refs: https://mahifx.slack.com/archives/C0C1UHPLZPF/p1796400219100659 https://mahifx.slack.com/archives/CSLM3Q8AD/p1796400659714559

### ab-book-queries — A/B book classification requests from overnight team
status: open · since: 2026-07-08 · last: 2026-12-03
State: Recurring: the client overnight desk posts "please advise Ac <id>" and a Mahi analyst replies A or B book with a chart, usually within minutes (latest 2026-12-03: Graeme asked about 7 SAM-prefixed accounts, Rory King answered all look A book and interconnected in about 13 min; 2026-11-25 one account was B book). On 2026-11-26 Brandon asked whether the calls are stored for programmatic pull; Shyam Hari said no, each is an analyst's read of markouts and PnL at the time, and Brandon accepted. Andri asked how to read the chart (a house-perspective yield profile); not yet told where the client can view it.
Next: Mahi tells Andri where the yield profile can be viewed (Echo/Compass).
Refs: https://mahifx.slack.com/archives/CSLM3Q8AD/p1783493649978839 https://mahifx.slack.com/archives/CSLM3Q8AD/p1795784838828099 https://mahifx.slack.com/archives/CSLM3Q8AD/p1796312471810429

### ldn-mdproxy-dead — LDN marketDataProxy points at a server that no longer runs Compass
status: open · since: 2026-12-01 · last: 2026-12-01
State: James Furness found on 2026-12-01 that LDN `marketDataProxy` still targets the old reporting server via a 2020 `always` rule; nothing listens there, so it has received nothing and retries about once a minute (129k refused attempts in 90 days). NYC is unaffected. A coming firewall change and DNS retirement will turn the refusals into timeouts, with no functional change.
Next: Mahi removes the 2020 rule and, if LDN needs no proxying, `marketDataProxy` from LDN config via change-record and infra-deploy.
Refs: https://mahifx.slack.com/archives/CP7A1F8BT/p1796137794341889

### nov-value-add-report — November value-add report held, not sent
status: open · since: 2026-12-01 · last: 2026-12-01
State: Will Carter posted the November 2026 value-add report and client email draft for review on 2026-12-01; rory.king replied "hold" within minutes. October was also held because October LR is below the fixed fee, to be revisited once the hedger figure is in the report.
Next: Mahi adds the hedger figure to the report before revisiting sign-off.
Refs: https://mahifx.slack.com/archives/CP7A1F8BT/p1796117464123359 https://mahifx.slack.com/archives/CP7A1F8BT/p1796118013809759

### cme-early-close — CME early closes leave TT algo orders hanging
status: open · since: 2026-11-26 · last: 2026-11-29
State: On the 2026-11-26 CME early close Mahi sent algo orders expiring after the close; TT/CME rejected them, Mahi relayed a cancel to OneZero and OneZero resubmitted 1 ms later, so orders looped. It repeated from 18:00Z on 2026-11-27 (gold Feb and Nasdaq hanging); Isaac Dann cancelled them and found the three TT gateways clean, and Graeme Watkins disabled the Mahi AMB and Surya connections on the OneZero side so orders chunk while the desk traded manually. On 2026-11-29 a cancelled GCG7-FEB27 order was shown to be a client-side cancel confirmed by TT. No agreed early-closure handling yet.
Next: Mahi and the client agree how early closures are handled (Mahi has no CME holiday calendar); Mahi decides how to re-enable the AMB and Surya connections.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1795714611396679 https://mahifx.slack.com/archives/C09HN93T0G2/p1795771473573759 https://mahifx.slack.com/archives/C09HN93T0G2/p1795996264798789

### nyc-tmp-fill-incident — Client DB report filled NYC /tmp, fills not delivered
status: open · since: 2026-11-20 · last: 2026-11-27
State: On 2026-11-20 a client markout query (valu.user) filled the NYC master's /tmp, so 39 fills were never reported to the client and 502 HOUSE1PositionHistory rows are missing. Resolved the same day: William Denny booked position adjustments and closed the risk; client agreed and Neil Whitehead said the query will not be run again. Liam Cordelle said client queries move to a replica DB (details posted 2026-11-27); Neil should use yieldprofiles_latest in Pulse.
Next: client moves all valu.user queries to the replica (valutrades-ny-trading-2, port 3306, same credentials) and confirms; Mahi (Maten Rehimi) then removes valu.user access to the primary; Leonardo checks other parties' persistence gaps; longer term move FIX stores / MariaDB tmpdir off the 4.8G /tmp and consider a max_statement_time limit for valu.user.
Refs: https://mahifx.slack.com/archives/CP7A1F8BT/p1795160898098069 https://mahifx.slack.com/archives/C09HN93T0G2/p1795781646272229

### stonex-child-execs — Child-order exec reports on StoneX TT connection trigger alerts
status: open · since: 2026-11-25 · last: 2026-11-26
State: Maten Rehimi told the client on 2026-11-25 that child-order exec reports on the StoneX/Surya TT connection trigger Mahi alerting (as on SURYA_RETAIL) and asked them to disable the first two options; Graeme Watkins had Brandon ask StoneX. On 2026-11-26 Brandon asked Mahi to show where the setting is in TT.
Next: Mahi (Maten Rehimi) shows Brandon where the setting is in TT; client asks StoneX to disable it.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1795621196455869 https://mahifx.slack.com/archives/C09HN93T0G2/p1795668338524089

### uat-migration — Mahi migrating client UAT environment (us-east-1) to new servers
status: open · since: 2026-11-25 · last: 2026-12-11
State: Maten Rehimi asked the client 2026-11-25 to get OneZero UAT and QB to whitelist Mahi's new UAT IP and say which IPs to whitelist for dashboard access; on 2026-11-26 Brandon said OneZero whitelisting was done and asked Mahi to whitelist 108.136.145.119 first. On 2026-12-11 Maten said the Compass UAT rebuild in Mahi's AWS account is nearly done, pending TT testing on the client side; Andrew Morgan asked him to reassure Neil Whitehead (who was chasing it) 1-1, and Liam Cordelle still owes Neil an email reply.
Next: Maten messages Neil and Liam replies to his email; client completes TT testing on the new UAT; Brandon confirms QB whitelisting.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1795617474509929 https://mahifx.slack.com/archives/CP7A1F8BT/p1796988260306299

### java25-london — Java 25 upgrade on London servers rolled back
status: open · since: 2026-11-26 · last: 2026-11-26
State: Liam Cordelle self-approved change CHG-2611-5FWA (Java 25 on the London servers, the first on CentOS 7, window 12:15-13:30Z on 2026-11-26). Verification failed and the change was rolled back at 14:10Z; no client impact was raised in the channels.
Next: Liam decides whether to retry.
Refs: https://mahifx.slack.com/archives/CP7A1F8BT/p1795694851341679 https://mahifx.slack.com/archives/CP7A1F8BT/p1795702220729089

### efp-gold-quote — Client asks for a derived gold EFP (futures minus spot) quote
status: open · since: 2026-11-23 · last: 2026-11-23
State: Brandon Soo emailed Bonnie Cassidy on 2026-11-23 with ten questions on whether Mahi can publish a derived gold EFP instrument (futures minus spot; OneZero synthetics cannot subtract symbols). Andrew Morgan said it does not exist but could be built and asked if the client will pay; Liam Cordelle said it is new work and suggested a quant ticket. Bonnie created the ticket and asked Graeme Watkins, who said to quote; she expects he will want it free.
Next: Bonnie gets Graeme's appetite to pay; quant team scopes via the ticket and answers Brandon's questions; Mahi quotes.
Refs: https://mahifx.slack.com/archives/CP7A1F8BT/p1795426648207919 https://mahifx.slack.com/archives/CP7A1F8BT/p1795446991718259

### feed1-valutrades-lp — Unknown "Valutrades" LP on client FEED1 quote session
status: open · since: 2026-11-22 · last: 2026-11-23
State: After the 2026-11-22 market open Shyam Hari noticed an LP labelled "Valutrades" on the client's FEED1 quote session (ValuCY_Live_Q) that Mahi has not set up, so its prices are unused; he asked what it is and whether the client wants it used. Garry Bersnov replied 2026-11-23 that the client is still discussing internally.
Next: client (Garry) decides and tells Mahi whether to use the LP.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1795388473669799 https://mahifx.slack.com/archives/C09HN93T0G2/p1795413133774249

### icdx-pricing-failover — ICDX pricing rules moved off VT connections
status: open · since: 2026-11-17 · last: 2026-11-17
State: On 2026-11-17 Garry said the client no longer uses VT connections and asked Mahi to update the ICDX pricing rules to a new priority and failover order: ISP_OZNY4_RETAIL_MARGIN_SURYA primary, JUMP_OZNY4_RETAIL_MARGIN_SURYA first failover, VELO_OZNY4_RETAIL_MARGIN_SURYA second failover. Shyam Hari replied that Mahi will get it sorted.
Next: Mahi (Shyam Hari) applies the ICDX pricing-rule change and confirms to Garry.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1794894754394429 https://mahifx.slack.com/archives/C09HN93T0G2/p1794894979002469

### profile-recs-creds — Programmatic access to Mahi profile recommendations
status: open · since: 2026-10-23 · last: 2026-11-17
State: Brandon asked 2026-10-23 for credentials to pull profile recommendations programmatically. Read-only MySQL access was opened for four client IPs via CHG-2611-68EZ and CHG-2611-E19T (Leonardo Borsi; Liam Cordelle noted GRANTS must be copied too); the grant was missing for 13.218.4.162 on 2026-11-16 and Neil Whitehead acknowledged 2026-11-17. nyc-tmp-fill-incident now moves these queries to a replica.
Next: CHG-2611-68EZ and CHG-2611-E19T implemented with GRANTS copied and MySQL access confirmed for all four IPs (Mahi, Shyam Hari / Leonardo Borsi); Mahi confirms to Neil.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1792729759993029 https://mahifx.slack.com/archives/C09HN93T0G2/p1794827657406459 https://mahifx.slack.com/archives/CP7A1F8BT/p1794909021865319 https://mahifx.slack.com/archives/C09HN93T0G2/p1794928110365059

### contract-rolls — Futures and CFD rolls announced by client
status: watching · since: 2026-08-18 · last: 2026-11-24
State: Client posts FYIs for rolls (USOIL, US100, gold Dec2026 to Feb2027 for AMB and Surya, latest 2026-11-24); Mahi acknowledges. Garry asked on 2026-08-18 whether symbol pricing switches automatically on a roll.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1787042749088329 https://mahifx.slack.com/archives/C09HN93T0G2/p1795540286212189

### algo-uat-testing — Algo config strings via TT / QB (UAT then prod)
status: watching · since: 2026-08-19 · last: 2026-11-08
State: Watching: no activity since 2026-11-08, when Garry said the client would send algo parameters from its side on 2026-11-09 and asked whether the parameter service is ready in Production; Mahi has not replied. Client sends params in tag 58, Mahi maps to tag 448 (TWAP+, POV, ScalePOV to TT; BOLT to QB); production released about 2026-09-18/21; no params means Mahi config is used, malformed params reject. UAT: TT ScalePOV and QB UAT orders unfilled and client chasing both (see qb-uat-pov-rejects for the 2026-12-10 QB reject).
Next: Mahi confirms to Garry whether the algo parameter service is ready in Production (client sends params 2026-11-09); client raises the TT cancel with TT; Liam answers Graeme on a UAT GUI; client answers Liam on disabling the UAT timeout; client chases TT and QB; Mahi supplies FIX logs on request.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1787128423896719 https://mahifx.slack.com/archives/C09HN93T0G2/p1794135431610409

### surya-entity-move — Client moved to Indonesian entity PT Surya Anugrah Mulya
status: watching · since: 2026-11-01 · last: 2026-11-01
State: Nicole Vivian posted on 2026-11-01 that Valutrades has moved to its Indonesia entity, PT Surya Anugrah Mulya, with new commercial and Mahi-system-support contacts on the client side (addresses in the thread). No follow-up on contract party, billing or the Surya TT connection since; no activity since 2026-11-01, downgraded to watching.
Next: Mahi to check whether the contracting/billing party and client-channel contacts need updating.
Refs: https://mahifx.slack.com/archives/CP7A1F8BT/p1793566129040399

### feed-lp-routing — LP feed routing (B2Broker, JT)
status: watching · since: 2026-08-12 · last: 2026-10-28
State: New LPs (JT, GCEX, B2_OZNY4_RETAIL_MARGIN_VT) caused FEED4 disconnections; B2 duplicated on FEED1 and FEED4, resolved 2026-10-05 when Shyam Hari moved the market selector from FEED4 to FEED1. On 2026-10-28 Garry asked Rory what to do to add JT_OZNY4_RETAIL_MARGIN_VT given another LP shares FEED4 with JT; Shyam Hari said Mahi will check. Downgraded to watching: no activity for 33d; Mahi to answer Garry.
Next: Mahi (Shyam Hari/Rory) answers Garry on how to add the JT market.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1787633651014009 https://mahifx.slack.com/archives/C09HN93T0G2/p1793168593978109

### support-channel-teams — Client asks about Microsoft Teams support channel
status: watching · since: 2026-10-27 · last: 2026-10-27
State: Brandon asked whether Mahi supports Microsoft Teams for support because of a client compliance requirement to possibly switch platforms. Shyam Hari replied Mahi does not support Teams and prefers Slack or email, and asked for more detail on the requirement to take back to the team. No client reply yet. Downgraded to watching: no activity for 31d; Brandon to share the compliance detail.
Next: Brandon shares the compliance detail; Mahi decides whether to accommodate.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1793071670570599 https://mahifx.slack.com/archives/C09HN93T0G2/p1793072932042059

### oz-backup-whitelist — Whitelist OneZero hub backup IPs
status: watching · since: 2026-10-22 · last: 2026-10-23
State: Brandon asked Mahi to whitelist the OneZero NY Surya and Valutrades hub backup IPs (147.160.249.36, .37) towards Mahi's maker adapters (ports 9010/9011/9034/9035/9037). Maten Rehimi noted the target 10.72.100.38 is private; Brandon traced it to public 192.81.111.24 on 2026-10-23. Maten asked whether the backup connects only when the primary is down, and for telnet confirmation on all ports. Not whitelisted; watching since 2026-10-23, Brandon to answer.
Next: Brandon answers Maten (backup behaviour, telnet to 192.81.111.24 on all ports); Mahi then whitelists.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1792659558042959 https://mahifx.slack.com/archives/C09HN93T0G2/p1792746206556109

### phillip-tt-removal — Remove deactivated Phillip TT connection
status: watching · since: 2026-10-23 · last: 2026-10-23
State: Graeme said the client stopped using the Phillip TT connection, which Phillip appears to have deactivated, leaving an error on Compass. Liam Cordelle removed it from Mahi's side on 2026-10-23. Andri then flagged another error screenshot and Liam asked if it was that connection; Graeme asked Brandon to remove the same connection on the OneZero side too. Downgraded to watching: no activity for 31d; Brandon to remove on OneZero side.
Next: Brandon removes it on the OneZero side.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1792758756367069 https://mahifx.slack.com/archives/C09HN93T0G2/p1792776666037109

### lr-setting-location — Client cannot find Liquidity Reduction setting in new screen
status: watching · since: 2026-10-22 · last: 2026-10-22
State: Garry also asked whether old-UI Position maps to the new Rate Limit Amount; Isaac Dann confirmed the old refresh quantity and rate are the new rate limit amount and period. Andri Zamroni asked where a setting (screenshot) now lives; Isaac Dann replied that in the new screen, selecting ICDX_MINI shows a configure channel button on the right with a Liquidity Reduction menu. No client confirmation yet. Downgraded to watching: no activity for 32d; client to confirm.
Next: Andri confirms he found it.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1792651200738679 https://mahifx.slack.com/archives/C09HN93T0G2/p1792658285372589

### stonex-surya-tt — New StoneX/Surya TT connection via OneZero
status: closed · since: 2026-09-15 · last: 2026-10-13 · closed: 2026-12-14
State: StoneX/Surya TT connection built and logged on 2026-10-09; the 2026-10-13 test trade was rejected (no connection_id for BankAlgo) and the client was to check with TT. No activity since 2026-10-13; assumed resolved or folded into later TT threads (stonex-child-execs).
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1789466674694669 https://mahifx.slack.com/archives/C09HN93T0G2/p1791889319503849

### algo-order-limits — Max order size limits on TT sessions
status: closed · since: 2026-10-08 · last: 2026-10-12 · closed: 2026-12-14
State: A 3800-lot gold reject came from a Mahi-side per-contract max; UAT limits removed 2026-10-12 and the client was to decide on prod limits. No activity since 2026-10-12; assumed resolved.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1791450035281399 https://mahifx.slack.com/archives/C09HN93T0G2/p1791802948207999

### bridge-commercial — Bridge to production: pricing and scope
status: closed · since: 2026-08-03 · last: 2026-10-12 · closed: 2026-12-14
State: Bridge-to-production quote (up to $5k/month) relayed 2026-10-12; client targeted a 1 Jan launch with sign-off by mid-Nov. No sign-off or reply seen since 2026-10-12; assumed stalled, reopen if the client revives it.
Refs: https://mahifx.slack.com/archives/CP7A1F8BT/p1785744760869439 https://mahifx.slack.com/archives/CP7A1F8BT/p1791798007442899

### ptr-tls-disconnect — OneZero PTR session rejected Compass TLS after weekend upgrade
status: closed · since: 2026-12-14 · last: 2026-12-14 · closed: 2026-12-14
State: Garry reported 2026-12-14 that the Post Trade reporter adapter to OneZero (VT hub) was disconnected (OneZero stunnel: unsupported protocol, from the 2026-12-13 restart). Daria Horton traced it to the weekend upgrade making Compass offer TLSv1.2; Slava confirmed the OneZero session requires TLSv1, Daria updated Mahi's side and the session logged on, and the fix persists through future upgrades.
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1797221174600519 https://mahifx.slack.com/archives/C09HN93T0G2/p1797226215363329

### dashboard-stability — Compass dashboard and admin outages
status: closed · since: 2026-08-17 · last: 2026-11-05 · closed: 2026-12-11
State: closed; no open dashboard issue (last: slow NY admin page 2026-11-05, fixed by refresh).
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1789937493122649 https://mahifx.slack.com/archives/CSLM3Q8AD/p1793838767664399 https://mahifx.slack.com/archives/CSLM3Q8AD/p1793858285175349

### xau-mini-micro-source — Client queries source of XAUUSD mini/micro pricing
status: closed · since: 2026-11-03 · last: 2026-11-03 · closed: 2026-12-04
State: No activity since 2026-11-03; assumed resolved (Daria Horton found no Mahi fault in the XAUUSD mini/micro pricing question).
Refs: https://mahifx.slack.com/archives/C09HN93T0G2/p1793686895184259 https://mahifx.slack.com/archives/C09HN93T0G2/p1793689672004209

### overnight-reconnects — Overnight connection fixes
status: closed · since: 2026-08-18 · last: 2026-10-25 · closed: 2026-12-11
State: closed; routine out-of-hours fixes, no open item (last 2026-10-25, found fine).
Refs: https://mahifx.slack.com/archives/CSLM3Q8AD/p1787088431402609 https://mahifx.slack.com/archives/CSLM3Q8AD/p1792962970307259

### hotspot-pegged — CBOE Hotspot pegged-order integration
status: closed · since: 2026-09-03 · last: 2026-10-05 · closed: 2026-12-07
State: No activity since 2026-10-05; assumed dormant. Graeme asked about CBOE Hotspot (ITCH MD plus FIX); mapping text strings to pegged types on Mahi side est. 1-3 days, Andrew Morgan happy to SOW.
Refs: https://mahifx.slack.com/archives/CP7A1F8BT/p1788444927995509 https://mahifx.slack.com/archives/CP7A1F8BT/p1791206090832099

## Arc
- 2026-05-21 — Both SOWs signed: Scale POV and Quantitative Brokers (QB)
- 2026-07 — QB production session live (early July)
- 2026-07-30 — Client asks to move Compass hosting off Beeks
- 2026-08-26 — GreySpark reference call (Project Redwood): NPS 9/10, very happy to promote
- 2026-09-09 — Press report: Valutrades stops CFD client onboarding globally
- 2026-10-12 — Bridge-to-production quote (~$5k/month) relayed to Graeme; targets 1 Jan launch
- 2026-11-01 — Valutrades moves to Indonesian entity PT Surya Anugrah Mulya; new contact details
