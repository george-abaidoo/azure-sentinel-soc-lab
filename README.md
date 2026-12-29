# Azure Sentinel SOC Lab

A hands-on Security Operations lab in **Microsoft Sentinel** and **Microsoft
Defender**: ingest Windows and Entra ID logs, write **KQL** detection queries,
turn them into analytics rules that raise incidents, and triage those incidents
the way a Tier 1 SOC analyst does.

> This is the tool set this lab was built to practise: Microsoft Sentinel and
> Defender, with KQL as the query language. It takes my Defender-on-my-own-device
> familiarity up to workspace-level detection and investigation.

---

## What this lab demonstrates

| SOC skill | Where it shows up here |
|---|---|
| SIEM log ingestion | Connecting Windows Security Events and Entra ID sign-ins to a Sentinel workspace |
| Detection engineering (KQL) | Seven detection queries in [`kql/`](kql/) |
| Alerting | Turning a KQL query into a scheduled **analytics rule** that creates incidents |
| Alert triage | Investigating incidents and writing them up ([`reports/`](reports/)) |
| Threat framing | Each detection mapped to **MITRE ATT&CK** |

## Architecture

```mermaid
flowchart LR
    W["Windows VM<br/>(Azure Monitor Agent)"] -- "Security Events" --> LA
    E["Entra ID<br/>(Microsoft Entra)"] -- "Sign-in & Audit logs" --> LA
    LA["Log Analytics workspace"] --> S["Microsoft Sentinel"]
    S -- "analytics rules" --> I["Incidents"]
    I --> T["Tier 1 triage<br/>+ escalation"]
```

## Detections in this lab

| # | Detection | Data source | MITRE ATT&CK | File |
|---|---|---|---|---|
| 1 | Logon brute force (many failed logons) | SecurityEvent 4625 | T1110 Brute Force | [kql/01](kql/01-logon-bruteforce.kql) |
| 2 | Successful logon after a brute force | SecurityEvent 4625→4624 | T1110 / T1078 | [kql/02](kql/02-success-after-bruteforce.kql) |
| 3 | New user account created | SecurityEvent 4720 | T1136 Create Account | [kql/03](kql/03-account-created.kql) |
| 4 | User added to a privileged group | SecurityEvent 4728/4732/4756 | T1098 / T1078.003 | [kql/04](kql/04-added-to-privileged-group.kql) |
| 5 | Security audit log cleared | SecurityEvent 1102 | T1070.001 Clear Windows Logs | [kql/05](kql/05-security-log-cleared.kql) |
| 6 | Entra ID failed sign-ins | SigninLogs | T1110 Brute Force | [kql/06](kql/06-entra-failed-signins.kql) |
| 7 | Entra sign-in from multiple countries | SigninLogs | T1078 Valid Accounts | [kql/07](kql/07-entra-impossible-travel.kql) |

## Repository structure

```
├── docs/
│   ├── 01-setup.md              # Azure account, workspace, Sentinel, data connectors
│   ├── 02-analytics-rules.md    # turning a KQL query into an incident-raising rule
│   └── 03-incident-triage.md    # how to investigate an incident in Sentinel
├── kql/                         # the seven detection queries
├── reports/                     # Tier 1 incident triage reports
└── screenshots/                 # your evidence
```

## Cost note

Microsoft Sentinel has a **free trial**, and Azure gives new accounts free
credit. A small Log Analytics workspace with one VM stays within that. **Stop or
delete the VM when you're not using it**, and remove the resource group when the
lab is finished, so you don't spend credit. See [docs/01-setup.md](docs/01-setup.md).

## ⚠️ Safety

Keep lab resources in their own Azure resource group, separate from anything real.
If you expose a VM to the internet to collect real attack data, treat it as
hostile: isolate it, never reuse its credentials, and delete it afterwards.
