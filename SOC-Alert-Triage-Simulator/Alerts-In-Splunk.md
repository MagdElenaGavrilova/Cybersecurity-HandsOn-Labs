# TryHackMe SOC Simulator Splunk Alert Triage Summary

| **Alert ID** | **Title** | **Severity** | **Verdict** | **Action / Escalation** |
| :--- | :--- | :--- | :--- | :--- |
| **8816** | Access to Blacklisted External URL Blocked by Firewall | High | **True Positive** | Mitigated (`blocked`) Escalate to Tier 2 for org-wide hunt |
| **8814** | Inbound Email Containing Suspicious External Link | Medium | **False Positive** | Closed Verified legitimate HR vendor |
| **8815** | Inbound Email Containing Suspicious External Link | Medium | **True Positive** | Correlated with Alert 8816 Quarantine & block sender |
| **8818** | Inbound Email Containing Suspicious External Link | Medium | **False Positive** | Closed Duplicate/resent email from verified HR vendor |
| **8817** | Inbound Email Containing Suspicious External Link | Medium | **True Positive** | **Escalate to Tier 2 Immediately** (`allowed` connection) |

## Alert 8816: Access to Blacklisted External URL Blocked by Firewall

<img width="1866" height="910" alt="image" src="https://github.com/user-attachments/assets/1d36197f-25d6-45e1-8892-ce04d042511b" />

---

### Splunk Investigation Queries (SPL)

Splunk SPL

```spl
index=* "10.20.2.17"
index=* "3sHkX3da12340" OR "amazon.biz" OR "bit.ly"
index=* "67.199.248.11"

```

<img width="1878" height="935" alt="image" src="https://github.com/user-attachments/assets/6be85d21-d688-49bc-8c6c-3b03454a84e7" />

---

`index=* "3sHkX3da12340" OR "amazon.biz" OR "bit.ly"`

<img width="1904" height="960" alt="image" src="https://github.com/user-attachments/assets/e073e3fb-fc51-419a-9d0c-3342b388fc00" />

---

### Write Case Report

```markdown
**Alert ID:** 8816 Access to Blacklisted External URL Blocked by Firewall
**Severity:** High
**Verdict:** True Positive Escalate to Tier 2 (Contained / Blocked at Perimeter)

**Summary:**
On 2026-12-28 at 16:13:06.419, internal host `10.20.2.17` attempted to access the blacklisted shortened URL `[http://bit.ly/3sHkX3da12340](http://bit.ly/3sHkX3da12340)` (`67.199.248.11:80`, TCP / `web-browsing`). The firewall successfully **blocked** the outbound request under the rule `Blocked Websites`.

**Timeline & Log Correlation:**
- `2026-12-28 16:10:44.419`: Legitimate `allowed` HTTPS traffic from `10.20.2.17:57321` to `142.250.64.78:443` (`[https://www.google.com/search?q=how+to+set+up+payroll+system+for+small+business](https://www.google.com/search?q=how+to+set+up+payroll+system+for+small+business)`, rule `Allow-Internet`) benign user activity.
- `2026-12-28 16:11:52.419`: Inbound phishing email from `urgents@amazon.biz` to `h.harris@thetrydaily.thm` (Subject: `"Your Amazon Package Couldn't Be Delivered - Action Required"`, Attachment: `None`) containing `[http://bit.ly/3sHkX3da12340](http://bit.ly/3sHkX3da12340)`.
- `2026-12-28 16:13:06.419`: Outbound HTTP request from `10.20.2.17:34257` to `67.199.248.11:80` (`[http://bit.ly/3sHkX3da12340](http://bit.ly/3sHkX3da12340)`) was **blocked** by firewall rule `Blocked Websites`.

**Indicators of Compromise (IoCs):**
- Sender: `urgents@amazon.biz`
- Recipient: `h.harris@thetrydaily.thm`
- URL: `hxxp://bit[.]ly/3sHkX3da12340`
- Destination IP: `67[.]199[.]248[.]11` (Port 80)

**Recommended Actions / Tier 2 Handoff:**
1. Search mail, proxy, and DNS logs organization-wide for `urgents@amazon.biz`, `bit.ly/3sHkX3da12340`, and `67.199.248.11` to rule out additional recipients or post-block `allowed` traffic.
2. Quarantine the phishing email and block `amazon.biz` / `67.199.248.11`.
3. Provide brief phishing awareness follow-up to `h.harris@thetrydaily.thm`.

```

## Alert 8814: Inbound Email Containing Suspicious External Link

<img width="1896" height="888" alt="image" src="https://github.com/user-attachments/assets/6b897693-f6e2-4c86-a793-5bdcb70ae048" />

---

### Splunk Investigation Queries (SPL)

Splunk SPL

```spl
index=* "hrconnex" OR "hrconnex.thm"
index=* "j.garcia" OR "15400654060"

```

<img width="1883" height="919" alt="image" src="https://github.com/user-attachments/assets/c41b36b0-e657-439b-9412-d434172c9c85" />

---

### Write Case Report

```markdown
**Alert ID:** 8814 Inbound Email Containing Suspicious External Link
**Severity:** Medium
**Verdict:** False Positive (Legitimate Third-Party Vendor)

**Summary:**
On 2026-12-28 at 16:08:39.419, an inbound onboarding email from `onboarding@hrconnex.thm` to `j.garcia@thetrydaily.thm` (Subject: `"Action Required: Finalize Your Onboarding Profile"`) containing the link `[https://hrconnex.thm/onboardingOn](https://hrconnex.thm/onboardingOn) 2026-12-28 at 16:08:39.419, an inbound onboarding email from `onboarding@hrconnex.thm` to `j.garcia@thetrydaily.thm` (Subject: `"Action Required: Finalize Your Onboarding Profile"`) containing the link `[https://hrconnex.thm/onboarding/j.garcia)` triggered a phishing alert. No attachments were included.

**Investigation & Evidence:**
- `2026-12-28 16:10:12.419`: An internal email from `h.harris@thetrydaily.thm` to `j.carter@thetrydaily.thm` (IT Team, Subject: `"Unable to Receive Onboarding Email from hrconnex.thm"`) confirmed that `hrconnex.thm` is TheTryDaily's legitimate new third-party HR partner handling account setup and onboarding paperwork for J. Garcia.
- `2026-12-28 16:14:38.419`: Follow-up/resent onboarding email delivered to `j.garcia@thetrydaily.thm` with no attachments.

**Resolution & Recommended Actions:**
1. Close the alert as a **False Positive** no escalation required.
2. Consider adding `hrconnex.thm` to the email gateway / SIEM safe-sender allowlist (with standard monitoring) to reduce future alert fatigue.

```

## Alert 8815: Inbound Email Containing Suspicious External Link

<img width="1908" height="831" alt="image" src="https://github.com/user-attachments/assets/8b4750dc-b545-4d8d-93ab-e01782e4c6f2" />

---

### Splunk Investigation Queries (SPL)

Splunk SPL

```spl
index=* "3sHkX3da12340" OR "urgents@amazon.biz" OR "h.harris@thetrydaily.thm"
index=* "67.199.248.11"

```

### Write Case Report

```markdown
**Alert ID:** 8815 Inbound Email Containing Suspicious External Link
**Severity:** Medium
**Verdict:** True Positive (Correlated with Alert 8816 Blocked at Firewall)

**Summary:**
At `2026-12-28 16:11:52.419`, an inbound phishing email impersonating Amazon (`urgents@amazon.biz`) was delivered to `h.harris@thetrydaily.thm` with the subject `"Your Amazon Package Couldn't Be Delivered - Action Required"` and a shortened URL (`[http://bit.ly/3sHkX3da12340](http://bit.ly/3sHkX3da12340)`). No attachments were present.

**Correlation & Firewall Check (Cross-Reference Alert 8816):**
- At `2026-12-28 16:13:06.419`, internal host `10.20.2.17:34257` attempted an outbound HTTP request to `67.199.248.11:80` for `[http://bit.ly/3sHkX3da12340](http://bit.ly/3sHkX3da12340)`.
- The firewall successfully **blocked** the request under rule `Blocked Websites`.

**Indicators of Compromise (IoCs):**
- Sender: `urgents@amazon.biz`
- Recipient: `h.harris@thetrydaily.thm`
- URL: `hxxp://bit[.]ly/3sHkX3da12340`
- Destination IP: `67[.]199[.]248[.]11` (Port 80)

**Recommended Actions:**
1. Quarantine and delete the phishing email from `h.harris@thetrydaily.thm` and search org-wide mailboxes for any additional emails from `urgents@amazon.biz`.
2. Block sender domain `amazon.biz` and confirm `67.199.248.11` / `bit.ly/3sHkX3da12340` remain blocked.
3. Link this ticket to **Alert 8816** and conduct phishing awareness follow-up with the user.

```

## Alert 8818: Inbound Email Containing Suspicious External Link

<img width="1869" height="879" alt="image" src="https://github.com/user-attachments/assets/f02dc7b1-75a0-4397-9a45-d308fac96ffc" />

---

### Splunk Investigation Queries (SPL)

Splunk SPL

```spl
index=* "hrconnex.thm" OR "15400654060"

```

### Write Case Report

```markdown
**Alert ID:** 8818 Inbound Email Containing Suspicious External Link
**Verdict:** False Positive (Legitimate Third-Party Vendor Correlated with Alert 8814)

**Summary:**
At `2026-12-28 16:14:38`, an inbound onboarding email from `onboarding@hrconnex.thm` to `j.garcia@thetrydaily.thm` ("Action Required: Finalize Your Onboarding Profile") containing `[https://hrconnex.thm/onboarding/15400654060At `2026-12-28 16:14:38`, an inbound onboarding email from `onboarding@hrconnex.thm` to `j.garcia@thetrydaily.thm` ("Action Required: Finalize Your Onboarding Profile") containing `[https://hrconnex.thm/onboarding/15400654060At `2026-12-28 16:14:38`, an inbound onboarding email from `onboarding@hrconnex.thm` to `j.garcia@thetrydaily.thm` ("Action Required: Finalize Your Onboarding Profile") containing `[https://hrconnex.thm/onboarding/15400654060At `2026-12-28 16:14:38`, an inbound onboarding email from `onboarding@hrconnex.thm` to `j.garcia@thetrydaily.thm` ("Action Required: Finalize Your Onboarding Profile") containing `[https://hrconnex.thm/onboarding/15400654060boarding@hrconnex.thm` to `j.garcia@thetrydaily.thm` ("Action Required: Finalize Your Onboarding Profile") containing `[https://hrconnex.thm/onboarding/15400654060At `2026-12-28 16:14:38`, an inbound onboarding email from `onboarding@hrconnex.thm` to `j.garcia@thetrydaily.thm` ("Action Required: Finalize Your Onboarding Profile") containing `[https://hrconnex.thm/onboarding/15400654060s://hrconnex.thm/onboarding/15400654060At `2026-12-28 16:14:38`, an inbound onboarding email from `onboarding@hrconnex.thm` to `j.garcia@thetrydaily.thm` ("Action Required: Finalize Your Onboarding Profile") containing `[https://hrconnex.thm/onboar/j.garcia)` triggered a phishing alert. No attachments were included.

**Investigation & Evidence:**
- This is the follow-up/resent onboarding email matching the earlier event in **Alert 8814** (`16:08:39`).
- Cross-referencing Splunk email logs confirms an internal message at `2026-12-28 16:10:12` from `h.harris@thetrydaily.thm` to `j.carter@thetrydaily.thm` ("Unable to Receive Onboarding Email from hrconnex.thm") verifying that `hrconnex.thm` is TheTryDaily's legitimate third-party HR onboarding partner for J. Garcia.

**Resolution & Recommended Actions:**
1. Close the alert as a **False Positive** — no escalation required.
2. Reference **Alert 8814** in the ticket notes.
3. Recommend allowlisting `hrconnex.thm` on the email gateway/SIEM (with standard monitoring)

```

## Alert 8817: Inbound Email Containing Suspicious External Link

<img width="1890" height="874" alt="image" src="https://github.com/user-attachments/assets/8803e1c0-6894-4738-8c38-0b4c238ef974" />

---

### Splunk Investigation Queries (SPL)

Splunk SPL

```spl
index=* "m1crosoftsupport" OR "102.89.222.143" OR "c.allen"
index=* "45.148.10.131" OR "10.20.2.25"

```

### Write Case Report

```markdown
**Alert ID:** 8817 Inbound Email Containing Suspicious External Link
**Severity:** Medium (Escalated to High / Critical due to `allowed` outbound connection)
**Verdict:** True Positive — Escalate to Tier 2 Immediately

**Summary:**
At `2026-12-28 16:14:10.419`, an inbound credential-harvesting phishing email impersonating Microsoft (`no-reply@m1crosoftsupport.co`) was delivered to `c.allen@thetrydaily.thm` with the subject `"Unusual Sign-In Activity on Your Microsoft Account"`. The email used a fear/urgency lure (alleged login from Lagos, Nigeria, IP `102.89.222.143`) directing the user to a typosquatted link (`[https://m1crosoftsupport.co/login](https://m1crosoftsupport.co/login)`). Just over one minute later, at `16:15:19.419`, internal host `10.20.2.25` successfully connected to the phishing site (`45.148.10.131:443`), and the firewall **allowed** the traffic under rule `Allow-Internet`.

**Timeline & Evidence:**
- `2026-12-28 16:14:10.419`: Inbound phishing email delivered from `no-reply@m1crosoftsupport.co` to `c.allen@thetrydaily.thm` (Attachment: `None`).
- `2026-12-28 16:15:19.419`: Firewall event shows `Action: allowed` for `10.20.2.25:32653` → `45.148.10.131:443` (`[https://m1crosoftsupport.co/login](https://m1crosoftsupport.co/login)`, TCP / `web-browsing`, rule `Allow-Internet`).

**Indicators of Compromise (IoCs):**
- Sender: `no-reply@m1crosoftsupport.co`
- Recipient: `c.allen@thetrydaily.thm`
- Affected Host (Source IP): `10.20.2.25`
- Phishing URL: `hxxps://m1crosoftsupport[.]co/login`
- Destination IP: `45[.]148[.]10[.]131` (Port 443)
- Referenced IP in email body: `102[.]89[.]222[.]143`

**Immediate Actions / Tier 2 Escalation:**
1. **Escalate to Tier 2 immediately** as a confirmed phishing click with an `allowed` outbound connection.
2. Contact `c.allen@thetrydaily.thm` to confirm whether credentials were submitted; **reset the user's password**, **revoke active sessions/tokens**, and verify/enforce **MFA**.
3. Block `m1crosoftsupport.co` and `45.148.10.131` on the firewall, proxy, and email gateway.
4. Quarantine/delete the email across all mailboxes in `@thetrydaily.thm` and inspect host `10.20.2.25` for any follow-on malicious activity.

```

