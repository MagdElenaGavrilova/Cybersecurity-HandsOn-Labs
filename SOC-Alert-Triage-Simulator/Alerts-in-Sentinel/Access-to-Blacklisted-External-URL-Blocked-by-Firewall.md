# Alert 1

<img width="1875" height="887" alt="image" src="https://github.com/user-attachments/assets/5572fad6-83d8-48cb-80df-996ae493a081" />


## 1. Quick Alert Overview
- **Alert ID:** 8816
- **Rule / Name:** Access to Blacklisted External URL Blocked by Firewall
- **Severity:** High
- **Timestamp:** 12/27/2026 14:57:48.193
- **Action:** blocked (the firewall blocked the connection)
- **Source IP / Port:** 10.20.2.17 (34257)
- **Destination IP / Port:** 67.199.248.11 (80)
- **URL:** `http://bit.ly/3sHkX3da12340`
- **Application / Protocol / Rule:** web-browsing / TCP / Blocked Websites

## 2. Why This Is Suspicious (What to Check)
- `bit.ly/...` is a shortened URL (often used in phishing emails to hide the real malicious domain).
- Since this scenario is Phishing Unfolding, it is very likely that the user on `10.20.2.17` clicked this link directly from a phishing email!

## 3. What to Do Immediately in Sentinel (Log Analytics)
Run these 2 KQL commands to see:
1. Whether this link (`bit.ly/3sHkX3da12340`) came via email (and who sent it / who received it):


```kql
union *
| where * contains "3sHkX3da12340" or * contains "bit.ly"
| take 50
```

2. What else computer `10.20.2.17` did before and after `14:57:48`:

```kql
union *
| where * contains "10.20.2.17"
| sort by TimeGenerated asc
| take 100

```

(In addition, click on TryDetectThis on the left menu or check `http://bit.ly/3sHkX3da12340` / `67.199.248.11` if you want to see reputation and domain.)

<img width="1907" height="882" alt="image" src="https://github.com/user-attachments/assets/270a7f39-78ed-4926-b1aa-b29f42c59688" />

---

In the image we have the two key rows for this triage:

* The first row (`email`): `inbound`, `Attachment_s: None`, `content_s: Dear Customer,\n\nWe were unable to deliver your package...` a classic phishing email with a shortened link (`bit.ly/3sHkX3da12340`).
* The second row (`firewall`): `Action_s: blocked`, `SourceIP: 10.20.2.17` shows that from the internal machine `10.20.2.17` an outbound traffic attempt was made to the same indicator (which in the simulation appears when someone opens/clicks the link, and the firewall blocks it).

## How to Confirm the Recipient and Time in KQL

Run this to see all fields of those two rows:

```kql
union *
| where * contains "3sHkX3da12340" or * contains "bit.ly"
| project TimeGenerated, datasource_s, Action_s, SourceIP, DestinationIP, sender_s, recipient_s, subject_s
| sort by TimeGenerated asc

```

## What to Check for the Final Verdict (True Positive)

1. **Check the recipient of the email:**
From the `project` result above, see which `recipient_s` received `We were unable to deliver your package...` and whether it corresponds to the user on `10.20.2.17`.
*Verification:* You have a specific recipient email address and exact `TimeGenerated` before the blocked traffic.
2. **Check if there are other clicks or hosts:**
Perform a search by `SourceIP == "10.20.2.17"` or by `recipient_s` to see if there are more attempts or allowed connections.
*Verification:* You confirm that `blocked` is the only outcome for `67.199.248.11` and there is no `allowed` row.

<img width="1534" height="887" alt="image" src="https://github.com/user-attachments/assets/1af1eea8-cb3b-4312-9cba-00a1aa1cd19a" />

---

* **Email:**
* **Sender:** `urgents@amazon.biz` (classic spoofed/fake domain; real Amazon does not send from `amazon.biz`)
* **Recipient:** `h.harris@thetrydaily.thm`
* **Content:** "We were unable to deliver your package..." + shortened link `http://bit.ly/3sHkX3da12340`


* **Firewall:**
* **SourceIP:** `10.20.2.17`
* **DestinationIP:** `67.199.248.11:80`
* **Action:** `blocked` (the firewall blocked the connection)



This is a clear **True Positive** (successfully blocked phishing click by the firewall, but still must be checked and reported).

## In the TryHackMe Write Case Report Field

* **Alert ID:** 8816 -> Access to Blacklisted External URL Blocked by Firewall
* **Severity:** High
* **Verdict:** True Positive
* **Status:** Escalated to Tier 2 (Blocked by Firewall)

**Summary:**
Internal host 10.20.2.17 (port 34257) attempted an outbound HTTP connection to a blacklisted shortened URL (`http://bit.ly/3sHkX3da12340`) at 67.199.248.11:80. The connection was successfully blocked by the firewall under the "Blocked Websites" rule.

**Investigation & Findings:**

* KQL correlation in Microsoft Sentinel confirmed that user `h.harris@thetrydaily.thm` received a spoofed phishing email from `urgents@amazon.biz` (Subject: undelivered package lure) containing this exact shortened URL.
* Firewall logs confirmed `Action_s = blocked`, preventing the user from reaching the malicious destination.
* Related to Email Alert 8815.

**Conclusion & Next Steps:**
Confirmed True Positive phishing click attempt, successfully blocked by the firewall. Escalated to Tier 2 to block `urgents@amazon.biz` on the email gateway, purge the email from mailboxes, verify if other users received or clicked the link, and notify `h.harris@thetrydaily.thm`.


---

Extra Summary Notes:

## SOC Alert Triage Report Alert 8816

| Field | Details |
| --- | --- |
| Alert Name / Rule | Access to Blacklisted External URL Blocked by Firewall |
| Ticket / Alert ID | 8816 |
| Date & Time (UTC) | 2026-12-27 14:57:48 |
| Severity | High |
| Verdict | True Positive |
| Status | Escalated to Tier 2 |

### Executive Summary

Internal host 10.20.2.17 attempted an outbound HTTP connection to a blacklisted shortened URL (`http://bit.ly/3sHkX3da12340`), which was successfully blocked by the firewall. Log correlation in Microsoft Sentinel confirmed that user `h.harris@thetrydaily.thm` received a spoofed phishing email from `urgents@amazon.biz` containing this exact link. Escalating to Tier 2 to confirm no other users received or clicked the email and to proceed with phishing containment.

### Key Details (5 Ws)

* **Host / Endpoint:** `10.20.2.17` (Source Port 34257)
* **User Account:** `h.harris@thetrydaily.thm`
* **Sender (Phishing):** `urgents@amazon.biz`
* **Source → Destination:** `10.20.2.17:34257` → `67.199.248.11:80`
* **Protocol / Application:** TCP / web-browsing
* **Firewall Action / Rule:** blocked (Blocked Websites)

### Timeline (UTC)

* **14:55:38** Phishing email ingested (`datasource_s: email`) from `urgents@amazon.biz` to `h.harris@thetrydaily.thm` regarding an undelivered package.
* **14:57:48** Firewall blocked outbound HTTP request from `10.20.2.17` to `http://bit.ly/3sHkX3da12340` (`67.199.248.11:80`).

### Indicators of Compromise (IOCs)

* **URL:** `http://bit.ly/3sHkX3da12340`
* **Destination IP:** `67.199.248.11`
* **Sender Address / Domain:** `urgents@amazon.biz`

### Investigation & Containment

* **KQL Query Used (Microsoft Sentinel / Log Analytics):**

```
union *
| where * contains "3sHkX3da12340" or * contains "bit.ly"
| project TimeGenerated, datasource_s, Action_s, SourceIP, DestinationIP, sender_s, recipient_s, subject_s
| sort by TimeGenerated asc

```
