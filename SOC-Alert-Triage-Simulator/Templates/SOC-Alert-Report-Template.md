# SOC Alert Triage Report

| Field | Details |
| :--- | :--- |
| **Alert Name / Rule** | |
| **Ticket / Alert ID** | |
| **Date & Time (UTC)** | `YYYY-MM-DD HH:MM` |
| **Severity** | `Low / Medium / High / Critical` |
| **Verdict** | `True Positive / False Positive / Benign True Positive` |
| **Status** | `Closed / Escalated to Tier 2` |

---

## 1. Executive Summary
> Briefly explain in 2–3 sentences what happened, which host/user was involved, whether it is malicious or benign, and what action was taken.

---

## 2. Key Details (5 Ws)
- **Host / Endpoint:** `Hostname / Internal IP`
- **User Account:** `Username (Standard / Admin)`
- **Parent → Child Process:** `e.g., WINWORD.EXE → powershell.exe`
- **Source → Destination:** `Source IP → Destination IP / Domain`

---

## 3. Timeline (UTC)
- `HH:MM:SS` -> Initial event or delivery
- `HH:MM:SS` -> Execution or follow-up activity
- `HH:MM:SS` -> Alert triggered / analyst action

---

## 4. Indicators of Compromise (IOCs)
- **IPs / Domains / URLs:** 
- **File Name & Path:** 
- **File Hash (SHA-256):** 

---

## 5. Investigation & Containment
- **Actions Taken:** (e.g., checked VirusTotal, reviewed process tree, correlated SIEM logs)
- **Recommended Next Steps:** (e.g., isolate host, block IP/domain, reset password, escalate to Tier 2)
