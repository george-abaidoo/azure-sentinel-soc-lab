# 01 – Setting Up the Sentinel Lab

Goal: a Microsoft Sentinel workspace receiving real logs from a Windows VM and
from Entra ID, so your KQL queries have data to run against.

## 0. Before you start — the cost rule

- Use a **new Azure free account** (free credit) or a pay-as-you-go subscription.
- **Microsoft Sentinel has a free trial**; Log Analytics ingestion is free up to a
  small daily amount.
- Put everything in **one resource group** (e.g. `rg-soc-lab`) so you can delete
  the whole lab in one click when you're done.
- **Stop (deallocate) the VM whenever you're not using it.** A running VM is the
  main thing that spends credit.

## 1. Create a Log Analytics workspace

Azure Portal → **Log Analytics workspaces → Create**.
- Resource group: `rg-soc-lab`
- Name: `law-soc-lab`
- Region: one close to you.

## 2. Enable Microsoft Sentinel on it

Portal → **Microsoft Sentinel → Create → select `law-soc-lab`**. Sentinel is the
SIEM layer that sits on top of the Log Analytics workspace.

## 3. Create a Windows VM to generate logs

Portal → **Virtual machines → Create → Windows Server** (a small size such as
B1s/B2s is fine).
- Same resource group and region.
- Allow RDP (3389) **only from your own IP** while you build the lab.

> **If you want real attack data:** some labs deliberately open RDP to the whole
> internet to attract brute-force attempts, which fills your `SecurityEvent`
> table with genuine 4625 events within hours. This works, but the VM is then
> under live attack — keep it isolated in `rg-soc-lab`, never put anything real on
> it, never reuse its password, and delete it when finished. If you'd rather not,
> you can generate your own 4625 events by failing RDP logons on purpose from
> another machine. Both give you data to detect.

## 4. Connect the Windows Security Events

In Sentinel → **Content hub**, install the **Windows Security Events** solution.
Then → **Data connectors → Windows Security Events via AMA → Create data
collection rule**, and add your VM. This installs the **Azure Monitor Agent** and
starts sending Security Events into the `SecurityEvent` table.

Check it's working (Sentinel → **Logs**):

```kql
SecurityEvent
| where TimeGenerated > ago(30m)
| summarize count() by EventID
| sort by count_ desc
```

If you see rows, your pipeline works.

## 5. Connect Entra ID sign-in logs

In Sentinel → **Data connectors → Microsoft Entra ID** → connect, and tick
**SigninLogs** and **AuditLogs**. (This needs the right Entra role; a personal
tenant you own is fine.) Confirm:

```kql
SigninLogs
| where TimeGenerated > ago(24h)
| take 10
```

## 6. Run the detections

Open each file in [`../kql/`](../kql/) in Sentinel → **Logs**, run it, and
confirm it returns rows when you generate the matching activity. Once a query is
right, turn it into an alert — see [02-analytics-rules.md](02-analytics-rules.md).

## 7. Tear down

When finished: Portal → **Resource groups → `rg-soc-lab` → Delete resource
group**. That removes the VM, workspace and Sentinel together so nothing keeps
spending.
