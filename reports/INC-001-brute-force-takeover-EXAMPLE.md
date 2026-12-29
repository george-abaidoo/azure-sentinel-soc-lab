# Sentinel Incident Triage Report — Brute Force Leading to Account Takeover

> **Worked example** showing the expected level of detail. Replace the bracketed
> values with your own once you have run the lab. IPs, times and names below are
> placeholders.

| Field | Value |
|---|---|
| **Incident ID** | INC-001 |
| **Analyst** | George Abaidoo |
| **Date / time (UTC)** | 2026-01-10 02:14 |
| **Severity (as raised)** | High |
| **Analytics rule** | Success after brute force (4625→4624) |
| **Entities** | Account: `svc-backup` / IP: `185.203.x.x` / Host: `WIN-SOCLAB01` |

## 1. Summary
An external IP failed to log on to `WIN-SOCLAB01` 43 times, then logged on
**successfully** to the `svc-backup` account 18 minutes later. The same account
was then added to the local Administrators group. Confirmed **true positive** —
account takeover with privilege escalation. Escalated to Tier 2.

## 2. What the alert claims
- **Rule / query:** Detection 2, successful 4624 from an IP/account that had ≥10
  prior 4625 failures.
- **Why it fired:** 43 failures then a success from `185.203.x.x` against
  `svc-backup`.

## 3. Investigation
- **KQL pivots run:** filtered `SecurityEvent` on the source IP and on the
  account over 24h.
- **Timeline:**
  - 01:50–02:08 — 43 × EventID 4625 (failed logon), `svc-backup`, from `185.203.x.x`, LogonType 10 (RDP).
  - 02:08 — failures stop.
  - 02:14 — EventID 4624 (success), `svc-backup`, same IP, LogonType 10.
  - 02:21 — EventID 4732, `svc-backup` added to **Administrators** by `svc-backup`.
  - 02:29 — EventID 1102, security log cleared on `WIN-SOCLAB01`.
- **Screenshot:** `screenshots/inc-001-timeline.png`

## 4. Enrichment
- **Source IP reputation:** `185.203.x.x` flagged on AbuseIPDB as a known RDP
  brute-force source (high confidence).
- **Account / host context:** `svc-backup` is a service account that should never
  log on interactively over RDP, never add itself to Administrators, and never
  clear logs. All three happened.

## 5. Assessment
- **Verdict:** True positive.
- **Final severity:** **Critical** (raised from High — privilege escalation and
  anti-forensics followed the logon).
- **MITRE ATT&CK:** T1110 Brute Force → T1078 Valid Accounts → T1098 Account
  Manipulation → T1070.001 Clear Windows Event Logs.
- **Reasoning:** a full attack chain is present: guess, get in, escalate, cover
  tracks. Not a probe.

## 6. Action
- **Tier 1 decision:** Escalate to Tier 2 immediately; begin containment.
- **Escalation note:** "Confirmed account takeover of `svc-backup` on
  `WIN-SOCLAB01` from `185.203.x.x` (AbuseIPDB-flagged) at 02:14 UTC. Account
  self-added to Administrators at 02:21, security log cleared at 02:29. Recommend
  isolating the host, disabling and resetting `svc-backup`, and hunting for
  lateral movement from it."
- **Rule tuning:** n/a — true positive.

## 7. Defensive recommendation
Enforce **account lockout** after a handful of failed logons, and **block RDP
from the internet** (require VPN + MFA). Either would have stopped this at the
brute-force stage. A service account should also be denied interactive logon by
policy.
