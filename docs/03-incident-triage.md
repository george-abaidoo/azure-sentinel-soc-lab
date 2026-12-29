# 03 – Triaging an Incident in Sentinel

When an analytics rule fires, it creates an **incident**. This is your core Tier 1
loop: pick it up, work out what happened, and either close it or escalate. Do it
the same way every time.

## The Tier 1 loop

**1. Pick it up.** Sentinel → **Incidents**. Open the incident, set **Owner** to
yourself and status to **Active**. Read the title, severity and the entities
(account, IP, host) it already lists.

**2. Understand the alert.** What rule fired, and why? Open the alert and read the
query results. What is the claim — "this IP failed to log on 40 times"?

**3. Investigate the entities.** This is where the real work is. Pivot on each
entity with KQL. For a suspicious IP:

```kql
SecurityEvent
| where IpAddress == "<ip from incident>"
| where TimeGenerated > ago(24h)
| summarize count() by EventID, Account, bin(TimeGenerated, 10m)
| sort by TimeGenerated asc
```

Ask: did the failures stop, or was there a **4624 success** after them? Did that
account then do anything (create a user, get added to a group)? Use the
[Investigation graph](https://learn.microsoft.com/azure/sentinel/investigate-cases)
on the incident to see linked entities visually.

**4. Enrich.** Is the source IP known-bad? Check it against open threat
intelligence (VirusTotal, AbuseIPDB). Is the account real and expected? Is the
timing inside a normal change window?

**5. Decide: true or false positive.**
- **False positive** — a vulnerability scanner, a user who forgot a password, a
  corporate VPN. Close the incident as *False Positive* and write why. Note
  whether the **rule should be tuned** so it doesn't fire on this again.
- **True positive** — real malicious or suspicious activity. Classify and
  escalate.

**6. Write it up and escalate.** Use the template in
[`../reports/TEMPLATE.md`](../reports/TEMPLATE.md). The escalation note is the
hand-off a Tier 2 analyst needs: what happened, what's confirmed, what to check
next. Set the incident's classification and close or reassign it.

## What good triage looks like

Two analysts get the same brute-force incident. The weak one closes it with
"brute force, blocked IP." The strong one notices a **4624 success** 20 minutes
after the failures stopped, sees that account get **added to Administrators**, and
escalates with "confirmed account takeover and privilege escalation on HOST, see
timeline." Same incident, completely different outcome. The difference is **step
3** — actually following the entities instead of trusting the alert title. That
habit is the whole job.
