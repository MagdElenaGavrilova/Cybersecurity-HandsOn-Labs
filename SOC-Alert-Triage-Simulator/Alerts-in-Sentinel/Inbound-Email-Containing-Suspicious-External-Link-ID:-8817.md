# Alert 4

<img width="1874" height="878" alt="image" src="https://github.com/user-attachments/assets/b14164be-aa20-45a4-8c19-5acb97014605" />

---

This is classic phishing (typosquatting / lookalike domain)! Look at the domain immediately: `m1crosoftsupport.co` (with the number `1` instead of the letter `i` and `.co` instead of `.com`).

## 1. Quick Alert Overview
- **Alert ID:** 8817
- **Rule / Name:** Inbound Email Containing Suspicious External Link
- **Severity:** Medium (Phishing)
- **Timestamp:** 12/27/2026 14:58:52.193
- **Subject:** Unusual Sign-In Activity on Your Microsoft Account
- **Sender:** `no-reply@m1crosoftsupport.co` (fake domain — typosquatting)
- **Recipient:** `c.allen@thetrydaily.thm`
- **Attachment / Direction:** None / inbound
- **URL in email:** `https://m1crosoftsupport.co/login`

## 2. What to Check Immediately in Sentinel (Log Analytics)
Run this KQL command to see if `c.allen` (or someone else) clicked the link and whether the firewall allowed (`allowed`) or blocked (`blocked`) it:
```kql
union *
| where * contains "m1crosoftsupport.co"
| project TimeGenerated, datasource_s, Action_s, SourceIP, DestinationIP, sender_s, recipient_s, subject_s
| sort by TimeGenerated asc

```

## 3. Second Check (Scope of the Attack)

To see if this same sender sent an email to other employees as well:

```kql
union *
| where sender_s contains "m1crosoftsupport"
| summarize Count = count() by datasource_s, recipient_s, Action_s

```

<img width="1888" height="872" alt="image" src="https://github.com/user-attachments/assets/385f571f-873a-4980-8304-ddf354ef1798" />

---

This is a critical **True Positive** incident with a confirmed `allowed` click (unlike 8816 where the firewall blocked it)!

What the correlation in Sentinel shows:

* **Email:** `no-reply@m1crosoftsupport.co` → `c.allen@thetrydaily.thm` (Unusual Sign-In Activity on Your Microsoft Account, with fake link `https://m1crosoftsupport.co/login`).
* **Firewall:** `Action_s: allowed`, `SourceIP: 10.20.2.25` — the internal host established an allowed connection to the domain.

## Immediate Steps (Tier 1 → Tier 2 Escalation)

1. Escalate immediately to Tier 2 / Incident Response there is potential credential harvesting / account compromise for `c.allen@thetrydaily.thm`.
2. Account containment: forced password reset, revocation of active sessions/tokens, and audit of MFA/sign-in logs for `c.allen`.
3. Host and network: check `10.20.2.25` for additional traffic (especially DestinationIP and port 443) and block `m1crosoftsupport.co` on proxy/firewall and email gateway.
4. Campaign scope: check if any other user received the same email or had connections to `m1crosoftsupport.co`.

<img width="1891" height="907" alt="image" src="https://github.com/user-attachments/assets/c6688750-dda3-469d-a52d-9bb54b0471b4" />

---

It is confirmed that only `c.allen@thetrydaily.thm` received the email (`Count: 1`), which means this is targeted phishing (not a mass campaign to all employees).

**Blast Radius:** 1 user (`c.allen@thetrydaily.thm`), 1 host (`10.20.2.25`).

Because `Action_s` is `allowed`, it is still high priority for escalation (Tier 2: password reset, session revocation, MFA check, blocking `m1crosoftsupport.co`).

## TryHackMe Case Report

```text
Alert ID: 8817 - Inbound Email Containing Suspicious External Link
Severity: Medium (Escalated as High/Critical Impact)
Verdict: True Positive
Status: Escalated to Tier 2 / Incident Response

Summary:
An inbound phishing email from the typosquatted domain no-reply@m1crosoftsupport.co was delivered to c.allen@thetrydaily.thm ("Unusual Sign-In Activity on Your Microsoft Account") containing [https://m1crosoftsupport.co/login](https://m1crosoftsupport.co/login). KQL correlation in Microsoft Sentinel revealed a firewall log with Action_s: allowed from internal SourceIP 10.20.2.25, indicating the user likely clicked/accessed the malicious link.

Investigation & Findings:
- Sender domain m1crosoftsupport.co is a lookalike/typosquatting domain impersonating Microsoft support.
- Sentinel correlation confirmed outbound/matched firewall activity with Action_s = allowed for SourceIP 10.20.2.25.
Scope check confirmed only 1 user (c.allen@thetrydaily.thm) received the phishing email from m1crosoftsupport.co (targeted attempt, no wider campaign detected).

Conclusion & Next Steps:
Confirmed True Positive with potential credential compromise. Escalated to Tier 2 for immediate password reset, session/token revocation, MFA audit, endpoint check on 10.20.2.25, blocking m1crosoftsupport.co, and mailbox sweep across the organization.

```

## Extra Notes Summary

# SOC Alert Triage Report — Alert 8817

| Field | Details |
| --- | --- |
| **Alert Name / Rule** | Inbound Email Containing Suspicious External Link |
| **Ticket / Alert ID** | `8817` |
| **Date & Time (UTC)** | `2026-12-27 14:58:52` |
| **Severity** | `Medium` (Escalated) |
| **Verdict** | `True Positive` |
| **Status** | `Escalated to Tier 2` |

---

## 1. Executive Summary

> A typosquatted phishing email (`no-reply@m1crosoftsupport.co`) targeting `c.allen@thetrydaily.thm` contained a credential-harvesting link (`https://m1crosoftsupport.co/login`). Log correlation in Microsoft Sentinel identified a firewall entry with `Action_s: allowed` for internal host `10.20.2.25`, indicating potential user interaction and credential exposure. Escalating immediately to Tier 2 for containment.

---

## 2. Key Details (5 Ws)

* **Recipient:** `c.allen@thetrydaily.thm`
* **Source IP (Firewall):** `10.20.2.25`
* **Sender (Typosquatting):** `no-reply@m1crosoftsupport.co`
* **Subject:** `Unusual Sign-In Activity on Your Microsoft Account`
* **Attachment / Direction:** `None` / `inbound`
* **URL Observed:** `https://m1crosoftsupport.co/login`
* **Firewall Action:** `allowed`

---

## 3. Indicators of Compromise (IOCs)

* **Domain / URL:** `m1crosoftsupport.co` / `https://m1crosoftsupport.co/login`
* **Sender Address:** `no-reply@m1crosoftsupport.co`
* **Internal Host:** `10.20.2.25`

---

## 4. Investigation & Containment

* **KQL Query Used (Microsoft Sentinel / Log Analytics):**
```kql
union *
| where * contains "m1crosoftsupport.co"
| project TimeGenerated, datasource_s, Action_s, SourceIP, DestinationIP, sender_s, recipient_s, subject_s
| sort by TimeGenerated asc

```


* **Actions Taken:** Correlated email and firewall logs, confirmed allowed action on `10.20.2.25`, and escalated to Tier 2.
* **Recommended Next Steps:**
* Reset password, revoke active sessions/tokens, and audit MFA/sign-in logs for `c.allen@thetrydaily.thm`.
* Block `m1crosoftsupport.co` and `no-reply@m1crosoftsupport.co` across email gateway, proxy, and firewall.
* Sweep mailboxes and firewall/proxy logs for additional affected users or destination IPs.



```

```
