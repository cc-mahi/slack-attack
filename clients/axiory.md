---
slug: axiory
aliases: []
refs:
  vibepulse: ../VibePulse/.claude/clients/axiory.yaml
  billing: ../MahiProduct/data/billing/clients.json     # entry: axiory
  hosts: ../MahiProduct/data/client-hosts.json          # entry: axiory
  wiki: ../MahiProduct/wiki/clients/axiory.md
channels:
  internal-axiory: C06KQT6EU3W
  mahi-axiory: C06KHNQQYMR
contacts:
  - {name: "Adam Foltyn", role: "client trading ops, LP/pricing escalations", confidence: low}
  - {name: "Roman", role: "Axiory main commercial/relationship contact (no surname confirmed)", confidence: low}
  - {name: "Magda", role: "Axiory, possibly attending Cyprus event alongside Roman", confidence: low}
  - {name: "Jan", role: "Axiory TY office, data/ops requests (surname unknown)", confidence: low}
last_catchup: 2026-12-31T08:11:48Z
status: active
---

## Now
Live Compass client (LDN + TKY, PXM books). Compass 26.4 release (CHG-2612-C6M3) went live at the 12-12/13 weekend restart and is in verification (due 12-16). cTrader Manager API login for Mahi reporting broke after that restart; new password received 12-14 and config updated; reporting recovery unconfirmed.
Kate Stagg restored pre-Christmas skew values (35 rules, LDN+TKY) on 12-29; verified fine 12-30. CFD billing credit ($25k) was agreed internally in Aug; issuance not confirmed.
Client channel was quiet until 11-26, when Axiory asked for XAUJPY to be added with skew; Kate accepted.

## Streams

### ctrader-mgr-api-auth — Mahi reporting login rejected by Axiory cTrader server
status: open · since: 2026-12-13 · last: 2026-12-14
State: Since the 12-12 weekly restart Axiory's cTrader server rejected Mahi's Manager API login with AUTHENTICATION_FAILED (reported by Shyam Hari); trading was unaffected but cTrader trades since Sunday's open were missing from Mahi reporting. On 12-14 Adam Foltyn (Purple) sent new manager passwords via one-time link and Cameron Hughes updated Mahi's config the same morning. No confirmation yet that login works or reporting has caught up.
Next: Mahi to confirm login succeeds and the missing cTrader trades backfill.
Refs: https://mahifx.slack.com/archives/C06KHNQQYMR/p1797203925632459 https://mahifx.slack.com/archives/C06KHNQQYMR/p1797239153911309

### compass-26-4-upgrade — Compass 26.3 to 26.4 upgrade (LDN + TKY)
status: open · since: 2026-10-08 · last: 2026-12-13
State: The 10-09 approval never showed a confirmed restart. A fresh change CHG-2612-C6M3 (Compass 26.4 release) was approved 12-11 by James Furness, staged to go live at the weekly reboot in the window Fri 12-11 14:00Z to Sun 12-13 03:45Z, and Liam told the client on 12-11. By 12-13 it was marked implemented and verifying, with 11 of 15 checks pending. Earlier note: Axiory sets no PSM adjustment parameters, so prices widen/tighten by one increment on PSM-W/PSM-T signals; Liam accepted that.
Next: Liam to complete verification by Wed 12-16; watch the cTrader login issue is unrelated to the upgrade.
Refs: https://mahifx.slack.com/archives/C06KQT6EU3W/p1791483332472299 https://mahifx.slack.com/archives/C06KQT6EU3W/p1797170750953679

### infra-change-notices — Infra and network change windows affecting Axiory
status: open · since: 2026-10-08 · last: 2026-12-03
State: Informational change notices land in the internal channel with Kate Stagg listed as Axiory owner. Latest: Liam Cordelle's self-approved Compass admin-tier update (PR #132, stops configMismatch alert noise) ran 2026-12-03 10:15-11:45Z and was verified and closed the same day. Earlier windows (PrimeXM LD4 port upgrade 10-10, Beeks link move 10-17, AWS LD_SEC takedown 10-22) are past.
Refs: https://mahifx.slack.com/archives/C06KQT6EU3W/p1791494708657249 https://mahifx.slack.com/archives/C06KQT6EU3W/p1796291936685519

### xaujpy-setup — XAUJPY instrument add with skew
status: watching · since: 2026-11-26 · last: 2026-11-26
State: Pauline Cajkova (Purple Technology, on Axiory's side) said they are adding XAUJPY to their offering and asked Mahi to set it up and apply skew to the pricing. Kate Stagg agreed to set it up. No timeline or config details posted yet; no activity since 11-26, downgraded to watching.
Next: Kate to configure XAUJPY and skew; confirm back to client.
Refs: https://mahifx.slack.com/archives/C06KHNQQYMR/p1795691597779439 https://mahifx.slack.com/archives/C06KHNQQYMR/p1795691626303149

### skew-holiday-revert — Skew signal parameters saved for post-holiday revert
status: closed · since: 2026-12-24 · last: 2026-12-30 · closed: 2026-12-31
State: Kate Stagg re-imported the pre-24-Dec values on 12-29 (all 35 rules back in LDN and TKY, pricers restarted). The change-verification routine flagged higher price variation and skew PnL afterwards on 12-30; Kate confirmed it is the same Christmas skew reversal as other clients, variation is below the normal pre-Christmas range, and no further action.
Refs: https://mahifx.slack.com/archives/C06KQT6EU3W/p1798107279752199 https://mahifx.slack.com/archives/C06KQT6EU3W/p1798629902113119

### value-add-report — Monthly value-add report and client email
status: closed · since: 2026-12-01 · last: 2026-12-18 · closed: 2026-12-21
State: November 2026 report was walked through with Roman on 4 Dec and sent to him on Slack by Kate Stagg; recorded in the ledger on 12-18 after Will Carter's overdue reminder. Next month's report restarts the cycle.
Refs: https://mahifx.slack.com/archives/C06KQT6EU3W/p1796117425322599 https://mahifx.slack.com/archives/C06KQT6EU3W/p1797590163873699

## Arc
- 2026-04-27 — LD4 pricing broke at open (LDN dist channel internalisation market overridden to CLIENT_PRICE_TKY via WAN replication, 04-20); restored, `_z` symbols back on MAHI pricing by 05-02
- 2026-05-22 — GBPAUD arb (acct 2040811) on LDN; skew turned off on GBPAUD everywhere, arb detection deployed to riskPath 05-26
- 2026-06-26 — Jan's XAUUSD demo-server price query; Mahi found no drop copies (demo execution is Axiory-side), supplied pricing CSV
- 2026-07-15 — XAUUSD slippage complaint (acct 2045069) traced to PXM side; client confirmed resolved
- 2026-07-22 — CFD billing over-charge found; corrected volumes and $25k credit agreed by 08-03
- 2026-08-28 — Kate's skew-health changes on TKY and LDN
- 2026-10-09 — Compass 26.4 approved for the weekend restart
- 2026-12-13 — Compass 26.4 re-staged (CHG-2612-C6M3), implemented and verifying
