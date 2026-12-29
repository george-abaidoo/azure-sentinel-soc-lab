# Sentinel Incident Triage Report — [Incident name]

| Field | Value |
|---|---|
| **Incident ID** | |
| **Analyst** | George Abaidoo |
| **Date / time (UTC)** | |
| **Severity (as raised)** | |
| **Analytics rule** | |
| **Entities** | Account: / IP: / Host: |

## 1. Summary
*One or two sentences: what fired, against what, and your verdict.*

## 2. What the alert claims
- **Rule / query:** 
- **Why it fired:** *the activity the query matched.*

## 3. Investigation
- **KQL pivots run:** *the queries you ran on the entities, and what they showed.*
- **Timeline:** *ordered list of the relevant events with times.*
- **Screenshot(s):** `screenshots/[file].png`

## 4. Enrichment
- **Source IP reputation:** *VirusTotal / AbuseIPDB result.*
- **Account / host context:** *is this account, host and timing expected?*

## 5. Assessment
- **True positive / False positive / Benign:** 
- **Final severity:** 
- **MITRE ATT&CK:** 
- **Reasoning:** 

## 6. Action
- **Tier 1 decision:** *close with classification, or escalate to Tier 2.*
- **Escalation note (if escalating):** *what happened, what's confirmed, what Tier 2 should check next.*
- **Rule tuning (if false positive):** *the change that stops this firing again.*

## 7. Defensive recommendation
*The one control that would have prevented or caught this earlier (MFA, account lockout, conditional access, least privilege, patching).*
