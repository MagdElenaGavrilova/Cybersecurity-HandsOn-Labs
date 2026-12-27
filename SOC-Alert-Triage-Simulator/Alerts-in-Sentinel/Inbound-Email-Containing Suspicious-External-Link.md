# Alert 2 

<img width="1869" height="823" alt="image" src="https://github.com/user-attachments/assets/1fc22227-8c2e-43a3-baa5-fee9d3a5b6a9" />

---

## 1. Quick Alert Overview
- **Alert ID:** 8814
- **Severity:** Medium (Phishing)
- **Timestamp:** 12/27/2026 14:53:21.193
- **Subject:** Action Required: Finalize Your Onboarding Profile
- **Sender:** `onboarding@hrconnex.thm`
- **Recipient:** `j.garcia@thetrydaily.thm`
- **Attachment:** None
/j.garcia`
- **Direction:** inbound

## 2. Why Is This Suspicious?
- **Social engineering / urgency:** "Action Required: Finalize Your Onboarding Profile" a classic trick with a new job/onboarding so the victim clicks without thinking.
/j.garcia`) and the phrase "Kindly please click the link below" are common in phishing emails.

## 3. What to Check Immediately in Sentinel (Log Analytics)
Run this KQL command to see if any computer (especially `j.garcia`'s) tried to open the domain `hrconnex.thm` or that URL, and whether the firewall allowed (`allowed`) or blocked (`blocked`) it:
```kql
union *
| where * contains "hrconnex.thm" or * contains "15400654060"
| project TimeGenerated, datasource_s, Action_s, SourceIP, DestinationIP, sender_s, recipient_s, subject_s
| sort by TimeGenerated asc

```

## 4. And One More Check (If You Have Time)

Check whether `onboarding@hrconnex.thm` sent emails to other employees as well, so you know whether it is a mass campaign or a targeted attack:

```kql
union *
| where * contains "hrconnex"
| summarize Count = count() by datasource_s, recipient_s, Action_s

```

<img width="1533" height="930" alt="image" src="https://github.com/user-attachments/assets/1a33c4bf-8069-499f-9fd2-b5e1fd7323b2" />

---

* `h.harris@thetrydaily.thm` → `j.carter@thetrydaily.thm` Subject: `Unable to Receive Onboarding Email from hrconnex.thm`
* `onboarding@hrconnex.thm` → `j.garcia@thetrydaily.thm` Subject: `Action Required: Finalize Your Onboarding Profile` (twice)

1. And there is not a single firewall row (`Action_s` / `SourceIP` are empty) meaning nobody clicked the link (or at least no attempt was recorded in the firewall logs).

What does this mean? (Huge clue!)
The company actually uses `hrconnex.thm` for onboarding (or `h.harris` is specifically asking why they cannot receive the email from `hrconnex.thm`!).
So this alert is not automatically a True Positive it is very likely a **False Positive** (legitimate onboarding email)!

Run one more short KQL command to read the content of that email from `h.harris`:

```kql
union *
| where subject_s contains "Unable to Receive Onboarding Email"
| project TimeGenerated, sender_s, recipient_s, subject_s, content_s

```

<img width="1899" height="957" alt="image" src="https://github.com/user-attachments/assets/bc1d46d8-8178-45da-9038-32a25fa9830a" />

---

This alert (8814) is a **False Positive** (or Benign True Positive essentially not a malicious attack).

In the email from `h.harris` to `j.carter@thetrydaily.thm`, it is confirmed that `hrconnex.thm` is the company's new third-party onboarding provider, and `j.garcia` is supposed to receive a link for their profile and documents. That is why the automated rule for "suspicious external link" triggered the alert without any real phishing.

## TryHackMe Case Report

```text
Alert ID: 8814 - Inbound Email Containing Suspicious External Link
Severity: Medium
Verdict: False Positive (Benign)
Status: Closed

Summary:
/j.garcia](https://hrconnex.thm/onboarding/15400654060An automated rule flagged an inbound email from onboarding@hrconnex.thm to j.garcia@thetrydaily.thm containing the URL [https://hrconnex.thm/onboarding/15400654060An automated rule flagged an inbound email from onboarding@hrconnex.thm to j.garcia@thetrydaily.thm containing the URL [https://hrconnex.thm/onboarding/15400654060/j.garcia](https://hrconnex.thm/onboarding/15400654060An automated rule flagged an inbound email from onboarding@hrconnex.thm to j.g/j.garcia](https://hrconnex.thm/onboarding/15400654060An automated rule flagged an inbound email from onboarding@hrconnex.thm to j.garcia@thetrydaily.thm containing the URL [https://hrconnex.thm/onboarding/15400654060An automated rule flagged an inbound email from/j.garcia](https://hrconnex.thm/onboarding/15400654060An automated rule flagged an inbound email from onboarding@hrconnex.thm to j.garcia@thetrydaily.thm containing the URL [https://hrconnex.thm/onboarding/15400654060An automated rule flagged an in/j.garcia](https://hrconnex.thm/onboarding/15400654060An automated rule flagged an inbound email from onboarding@hrconnex.thm to j.garcia@thetrydaily.thm containing the URL [https://hrconnex.thm/onboarding/15400654060An automated rule flagged an inbound email from onboarding@hrconnex.thm to j.garcia@thetrydaily.thm containing the URL [https://hrconnex.thm/onboarding/15400654060bound email fromonboarding@hrconnex.thm to j.garcia@thetrydaily.thm containing the URL [https://hrconnex.thm/onboarding/15400654060b/j.garcia](https://hrconnex.thm/onboarding/15400654060An automated rule flagged an inbound email from onboarding@hrconnex.thm to j.garcia@thetrydaily.thm containing the URL [https://hrconnex.thm/onboarding/15400654060An automated rule flagged an inbound email from onboarding@hrconnex.thm to j.garcia@thetrydaily.thm containing the URL [https://hrconnex.thm/onboarding/15400654060ound email fromonboarding@hrconnex.thm to j.garcia@thetrydaily.thm containing the URL [https://hrconnex.thm/onboarding/15400654060ound email fromonboarding@hrconnex.thm to j.garcia@thetrydaily.thm containing the URL [https://hrconnex.thm/onboarding/15400654060/j.garcia](https://hrconnex.thm/onboarding/15400654060An automated rule flagged an inbound email from onboarding@hrconnex.thm to j.garcia@thetrydaily.thm containing the URL [https://hrconnex.thm/onboarding/15400654060An automated rule flagged an inbound email from onboarding@hrconnex.thm to j.garcia@thetrydaily.thm containing the URL [https://hrconnex.thm/onboarding/15400654060/j.garcia](https/j.garcia](https://hrconnex.thm/onboarding/15400654060An automated rule flagged an inbound email from onboarding@hrconnex.thm to j.garcia@thetrydail://hrconnex.thm/onboarding/15400654060An automated rule flagged an inbound email from onboarding@hrconnex.thm to j.garcia@thetrydaily.thm containing the URL [https://hrconnex.thm/onboarding/15400654060An automated rule flagged an inbound email from onboarding@hrconnex.thm to j.garcia@thetrydaily.thm containing the URL [https://hrconnex.thm/onboarding/15400654060/j.garcia](https://hrconnex.thm/onboarding/15400654060An automated rule flagged an inbound email from onboarding@hrconnex.thm to j.garcia@thetrydaily.thm containing the URL [https://hrconnex.thm/onboarding/15400654060An automated rule flagged an inbound email from onboarding@hrconnex.thm to j.garcia@thetrydaily.thm containing the URL [https://hrconnex.thm/onboarding/15400654060/j.garcia](https://hrconnex.thm/onboarding/15400654060/j.garcia](https://hrconnex.thm/onboarding/15400654060/j.garcia) (Subject: "Action Required: Finalize Your Onboarding Profile").An automated rule flagged an inbound email from onboarding@hrconnex.thm to j.garcia@thetrydaily.thm containing the URL [https://hrconnex.thm/onboarding/15400654060An automated rule flagged an inbound email from onboarding@hrco/j.garcia](https://hrconnex.thm/onboarding/15400654060/j.garcia](https://hrconnex.thm/onboarding/15400654060/j.garcia) (Subject: "Action Required: Finalize Your Onboarding Profile")./j.garcia](https://hrconnex.thm/onboarding/15400654060An automated rule flagged an inbound email from onboarding@hrconnex.thm to j.garcia@thetrydaily.thm containing the URL [https://hrconnex.thm/onboarding/15400654060An automated rule flagged an inbound email from onboarding@hrconnex.thm to j.garcia@thetrydaily.thm containing the URL [https://hrconnex.thm/onboarding/15400654060An automated rule flagged an inbound email from onboarding@hrconnex.thm to j.garcia@thetrydaily.thm containing the URL [https://hrconnex.thm/onboarding/15400654060An automated rule flagged an inbound email from onboarding@hrconnex.thm to j.garcia@thetrydaily.thm containing the URL [https://hrconnex.thm/onboarding/15400654060/j.garcia](https://hrconnex.thm/onboarding/15400654060/j.garcia) (Subject: "Action Required: Finalize Your Onboarding Profile").

Investigation & Findings:
- KQL correlation in Microsoft Sentinel showed an internal email from h.harris@thetrydaily.thm to j.carter@thetrydaily.thm with the subject "Unable to Receive Onboarding Email from hrconnex.thm".
- The internal email confirms that hrconnex.thm is the company's new legitimate third-party onboarding vendor for new hires.
- No firewall or proxy events were observed for hrconnex.thm or the onboarding URL.

Conclusion & Next Steps:
Classified as a False Positive. No malicious activity or credential compromise detected. Recommend verifying hrconnex.thm with IT/HR and considering allowlisting if approved.

```

## Extra Summary Notes

### SOC Alert Triage Report Alert 8814

| Field | Details |
| --- | --- |
| Alert Name / Rule | Inbound Email Containing Suspicious External Link |
| Ticket / Alert ID | 8814 |
| Date & Time (UTC) | 2026-12-27 14:53:21 |
| Severity | Medium |
| Verdict | False Positive |
| Status | Closed - Benign / Verified |

#### Executive Summary

An automated email rule flagged an inbound message from `onboarding@hrconnex.thm` to `j.garcia@thetrydaily.thm` containing an onboarding URL (`/j.garcia`). Log correlation in Microsoft Sentinel confirmed an internal IT/HR inquiry (`Unable to Receive Onboarding Email from hrconnex.thm`) identifying `hrconnex.thm` as the organization's new third-party onboarding vendor, with no firewall/proxy access events observed. Closing as a False Positive.

#### Key Details (5 Ws)

* **Recipient:** `j.garcia@thetrydaily.thm`
* **Sender:** `onboarding@hrconnex.thm`
* **Subject:** Action Required: Finalize Your Onboarding Profile
* **Attachment / Direction:** None / inbound
* **URL Observed:** `/j.garcia`
* **Firewall / Proxy Activity:** None correlated in logs

#### Timeline (UTC)

* **14:53:21** — Inbound email from `onboarding@hrconnex.thm` to `j.garcia@thetrydaily.thm` triggered alert 8814.
* **Log review** — Correlated internal email from `h.harris` to `j.carter@thetrydaily.thm` confirming `hrconnex.thm` is the new third-party onboarding service.

#### Indicators / Artifacts Reviewed

* **Domain / URL:** `hrconnex.thm` / `/j.garcia`
* **Sender Address:** `onboarding@hrconnex.thm`

#### Investigation & Resolution

* **KQL Queries Used (Microsoft Sentinel / Log Analytics):**
```kql
union *
| where * contains "hrconnex.thm" or * contains "15400654060"
| project TimeGenerated, datasource_s, Action_s, SourceIP, DestinationIP, sender_s, recipient_s, subject_s
| sort by TimeGenerated asc

```


```kql
union *
| where subject_s contains "Unable to Receive Onboarding Email"
| project TimeGenerated, sender_s, recipient_s, subject_s, content_s

```


* **Actions Taken:** Verified internal context via email correlation and confirmed no outbound firewall hits for the link.
* **Recommended Next Steps:** Document `hrconnex.thm` as expected onboarding correspondence after IT/HR validation and tune/suppress noisy rule if appropriate without disabling phishing controls.

```

```
