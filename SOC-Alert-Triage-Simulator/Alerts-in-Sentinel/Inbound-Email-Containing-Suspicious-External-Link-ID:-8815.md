# Alert 3 

<img width="1889" height="732" alt="image" src="https://github.com/user-attachments/assets/47628815-2dbc-42fe-b86b-fd8945b812c2" />

---

# 1. Quick Alert Overview

- **Alert ID:** 8815
- **Rule / Name:** Inbound Email Containing Suspicious External Link
- **Severity:** Medium (Phishing)
- **Timestamp:** 12/27/2026 14:56:34.193
- **Subject:** Your Amazon Package Couldn't Be Delivered – Action Required
- **Sender:** `urgents@amazon.biz` (fake/spoofed domain)
- **Recipient:** `h.harris@thetrydaily.thm`
- **Attachment / Direction:** None / inbound
- **URL in email:** `http://bit.ly/3sHkX3da12340`

When you open alert 8815 (`Inbound Email Containing Suspicious External Link`), you take the key indicators (IOCs) directly from it and run these 3 steps in Sentinel:

1. **First filter: By the link / URL (most important!)**
   You want to know immediately: "Did anyone click the link and did the firewall block or allow it?"
   ```kql
   union *
   | where * contains "bit.ly/3sHkX3da12340" or * contains "3sHkX3da12340"
   | project TimeGenerated, datasource_s, Action_s, SourceIP, DestinationIP, sender_s, recipient_s
   | sort by TimeGenerated asc

    ```

This immediately pulls both the email and the firewall log for `10.20.2.17`.

2. **Second filter: By the sender / domain (`sender_s`)**
You want to know: "Is this a mass phishing campaign? How many other employees received the same email?"
```kql
union *
| where sender_s contains "amazon.biz"
| project TimeGenerated, sender_s, recipient_s, subject_s, direction_s
| sort by TimeGenerated asc

```


(You can also search only by `amazon.biz` with `where * contains "amazon.biz"`, if you are not sure what the column is exactly called.)
3. **Third filter: By the recipient (`recipient_s`) and time window**
You want to know: "Did `h.harris` do anything strange shortly before or after this email?"
```kql
union *
| where recipient_s == "h.harris@thetrydaily.thm"
| project TimeGenerated, datasource_s, sender_s, subject_s, content_s
| sort by TimeGenerated desc

```



When investigating a phishing email, you always filter by these 3 things:

1. URL / Domain → to see in Firewall / Proxy logs whether there is a click (`allowed` vs `blocked`).
2. Sender → to see how big the scope is (how many other users received it).
3. Recipient / SourceIP → to check the activity of that user/computer around that time.

<img width="1905" height="906" alt="image" src="https://github.com/user-attachments/assets/f9bf1c2a-db08-471b-a061-f0c5d2b7f731" />

---

* **Firewall:** `Action_s: blocked`, `SourceIP: 10.20.2.17`
* **Email:** `sender_s: urgents@amazon.biz` → `recipient_s: h.harris@thetrydaily.thm`

# 2. Correlation with Alert 8816

This is the same phishing email we linked with firewall alert 8816:

* User `h.harris@thetrydaily.thm` received the email with the shortened link `http://bit.ly/3sHkX3da12340`.
* Shortly after, from machine `10.20.2.17` an attempt was made to open the link (`67.199.248.11:80`), but the firewall blocked it (`Action: blocked`).

**Verdict:** True Positive (and linked to the incident from Alert 8816).

## Ready Text for TryHackMe Case Report (Direct Copy-Paste)

```text
Alert ID: 8815 - Inbound Email Containing Suspicious External Link
Severity: Medium
Verdict: True Positive
Status: Escalated to Tier 2 (Correlated with Alert 8816)

Summary:
An inbound phishing email from the spoofed domain urgents@amazon.biz was sent to h.harris@thetrydaily.thm with the subject "Your Amazon Package Couldn't Be Delivered – Action Required", urging the user to click a shortened URL ([http://bit.ly/3sHkX3da12340](http://bit.ly/3sHkX3da12340)) within 48 hours.

Investigation & Findings:
- Sender urgents@amazon.biz is impersonating Amazon using a suspicious .biz domain and classic urgency tactics.
- Correlated with Firewall Alert 8816: internal host 10.20.2.17 attempted to access [http://bit.ly/3sHkX3da12340](http://bit.ly/3sHkX3da12340) (67.199.248.11:80), which was successfully blocked by the firewall.

Conclusion & Next Steps:
Confirmed True Positive phishing attempt linked to Alert 8816. Recommend blocking urgents@amazon.biz on the email gateway, purging the email from all mailboxes, checking if other users received it, and notifying h.harris@thetrydaily.thm.

```

# Extra Notes Summary:

# SOC Alert Triage Report — Alert 8815

| Field | Details |
| --- | --- |
| **Alert Name / Rule** | Inbound Email Containing Suspicious External Link |
| **Ticket / Alert ID** | `8815` |
| **Date & Time (UTC)** | `2026-12-27 14:56:34` |
| **Severity** | `Medium` |
| **Verdict** | `True Positive` |
| **Status** | `Escalated to Tier 2` |
| **Related Alert** | `8816` (Firewall Blocked URL) |

---

## 1. Executive Summary

> An inbound phishing email from `urgents@amazon.biz` impersonating Amazon Delivery was delivered to `h.harris@thetrydaily.thm`. The email contained a shortened malicious URL (`http://bit.ly/3sHkX3da12340`) using a 48-hour urgency lure. Correlation with Alert `8816` confirmed that host `10.20.2.17` attempted to access the link, which was blocked by the firewall. Classified as a True Positive.

---

## 2. Key Details (5 Ws)

* **Recipient:** `h.harris@thetrydaily.thm`
* **Sender (Spoofed):** `urgents@amazon.biz`
* **Subject:** `Your Amazon Package Couldn’t Be Delivered – Action Required`
* **Attachment / Direction:** `None` / `inbound`
* **URL Observed:** `http://bit.ly/3sHkX3da12340`
* **Related Endpoint / Action:** `10.20.2.17` → `67.199.248.11:80` (`blocked`, Alert `8816`)

---

## 3. Indicators of Compromise (IOCs)

* **Sender Address / Domain:** `urgents@amazon.biz`
* **URL:** `http://bit.ly/3sHkX3da12340`
* **Destination IP:** `67.199.248.11`

---

## 4. Investigation & Containment

* **Correlation:** Verified in Microsoft Sentinel / Log Analytics alongside Alert `8816` using KQL filtering on `3sHkX3da12340` and `bit.ly`.
* **Recommended Next Steps:**
* Block `urgents@amazon.biz` / `amazon.biz` on the email gateway.
* Purge the email from `h.harris@thetrydaily.thm` and sweep for any other recipients.
* Notify the user about the phishing attempt.

