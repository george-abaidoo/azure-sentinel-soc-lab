# 02 – Turning a KQL Query into an Analytics Rule

A KQL query you run by hand finds things *when you look*. An **analytics rule**
runs that query on a schedule and raises an **incident** when it returns results,
so the SOC is told without anyone watching. Turning a good query into a good rule
is the detection-engineering half of the job.

## Creating the rule

Sentinel → **Analytics → Create → Scheduled query rule**.

**1. General**
- Name: match the detection, e.g. `Logon brute force (4625)`.
- Severity: set it by impact. Brute force = Medium; successful logon after brute
  force = High; audit log cleared = High.
- MITRE ATT&CK: tag the technique from the query's header (e.g. T1110).

**2. Set rule logic**
- Paste the query from [`../kql/`](../kql/).
- **Entity mapping** — map columns to entities so the incident is investigable:
  - `Account` → Account
  - `IpAddress` / `IPAddress` → IP
  - `Computer` → Host
  Entity mapping is what lets you pivot from an incident to everything else that
  account or IP did.
- **Query scheduling:** run every 1 hour, look back 1 hour (match the window in
  the query).
- **Alert threshold:** generate an alert when results > 0.

**3. Incident settings**
- Turn **Create incidents** on.
- **Group related alerts into one incident** (e.g. by Account or IP) so ten
  alerts from one attacker become one incident, not ten.

**4. Review and create.**

## Suggested settings for each detection in this lab

| Detection | Severity | Schedule | Group incidents by |
|---|---|---|---|
| 01 Logon brute force | Medium | 1h / 1h | IpAddress |
| 02 Success after brute force | **High** | 1h / 6h | Account |
| 03 Account created | Medium | 1h / 24h | Computer |
| 04 Added to privileged group | **High** | 1h / 24h | Account |
| 05 Audit log cleared | **High** | 1h / 24h | Computer |
| 06 Entra failed sign-ins | Medium | 1h / 24h | IPAddress |
| 07 Entra multiple countries | Medium | 3h / 12h | UserPrincipalName |

## Why severity and grouping matter

A SOC drowns if every rule is High and every alert is its own incident. Setting
severity by real impact, and grouping alerts into one incident per attacker, is
how a SOC stays able to respond. Showing in an interview that you think about
alert *volume*, not just detection, is a sign of maturity most juniors don't have.
