# Alert Triage With Elastic

Investigate alerts with Elastic by analyzing logs and spotting threats.

## Task 1: Introduction

### 1. Core Role & Scenario

* **Your Goal as a SOC Analyst:** Investigate alerts and escalate incidents with clear, concrete evidence to support your findings.
* **Tooling:** Kibana, the visualization and search interface of the Elastic Stack (Elasticsearch + Logstash/Beats + Kibana).
* **Environment Under Investigation:** Suspicious activity spanning both an IIS web server (Internet Information Services Microsoft's web server) and a Windows server.
* **Methodology:** Perform alert triage and initial investigation by exploring potential Indicators of Compromise (IoCs) and correlating events across multiple log sources to piece together the full attack chain.

### 2. Learning Objectives

* Use Kibana to analyze common security logs (IIS, Windows Security, Sysmon, etc.).
* Identify key Indicators of Compromise (IoCs) (suspicious IPs, URIs, commands, hashes, accounts, scheduled tasks/persistence).
* Correlate events across multiple log sources instead of looking at a single log stream in isolation.
* Uncover the breach step-by-step through a series of SOC alerts.

### 3. Prerequisites

* Investigating with ELK 101 = foundation for working with the Elastic Stack.
* Logs Fundamentals = understanding log structure and formatting.
* Windows Logging for SOC = overview of important Windows Event IDs.
* Sysmon = Sysmon Event IDs used to detect attacker activity.

### 4. Lab Access

* Click Start Lab Machine and allow approximately 5 minutes for Elastic/Kibana to finish booting.
* Access the dashboard via: `https://LAB_WEB_[URL.p.thmlabs.com/](<https://URL.p.thmlabs.com/>)`

### Extra SOC / DFIR & Oral Assessment Notes

* **Splunk vs. Elastic (Kibana) Quick Translation (Great for Interviews!):**
* Search Language: Splunk uses SPL (`index=web-alert 171.251.232.40 | table ...`), while Kibana/Elastic uses KQL (Kibana Query Language) (e.g., `event.code: "4688" and process.name: "cmd.exe"` or `source.ip: "10.10.10.10"`).
* Where Logs Live: Splunk calls them Indexes; Elastic calls them Indices / Data Views.
* Same Triage Workflow: Only the UI and query syntax change the SOC mindset (scope → identify IoCs → correlate across log sources → decide & escalate with evidence) is identical.
* Why Correlating IIS + Windows Logs Matters: IIS logs tell you what came in over HTTP (attacker IP, requested URL, status code, User-Agent, suspicious POST requests).
* Windows / Sysmon logs tell you what actually executed on the server (if `w3wp.exe` the IIS worker process spawns `cmd.exe` or `powershell.exe`, that is a massive red flag for web shell execution or RCE).


* **Oral Assessment Ready Answer (English):**
> "In Alert Triage With Elastic, I use Kibana to triage and investigate alerts across an IIS web server and a Windows server. Rather than relying on a single log source, I identify key IoCs and correlate HTTP telemetry from IIS with endpoint execution logs from Windows and Sysmon to reconstruct the breach and escalate with solid evidence."



## Task 2: Scenario Briefing

### 1. Scenario & Role

* **Your Role:** On-call SOC analyst at a Managed Service Provider (MSP) / MSSP managing servers, applications, and network infrastructure for several small businesses.
* **Client:** SomeCorp
* **Situation:** Suspicious activity inside SomeCorp's infrastructure has triggered multiple alerts.
* **Your Mission:** Use Kibana's logs, dashboards, and tools to:
1. Investigate the activity.
2. Determine whether it is malicious (True Positive vs. False Positive).
3. Reconstruct the attack sequence (the full timeline of how the attacker got in and what they did).



### 2. Setting Up Your Kibana Workspace (3 Steps)

Before hunting through alerts, configure your view properly so you don't miss any logs:

1. **Access Kibana:** Start the VM, wait up to 5 minutes, and open `https://LAB_WEB_[URL.p.thmlabs.com/](<https://URL.p.thmlabs.com/>)`
2. **Select the Data View:** Choose Alert Triage With Elastic.
* Note: In Elastic/Kibana, a Data View (formerly Index Pattern) groups related log indices together. Here, it combines two indices (one of which is `weblogs` for IIS web server logs).


3. **Select the Time Range:** Choose Entire data range (the Elastic equivalent of Splunk's All Time) so you can see all ingested logs.

### 3. Filtering with KQL (`_index:weblogs`)

In Kibana's KQL (Kibana Query Language) search bar, enter:

```kql
_index:weblogs

```

* What it does: Narrows the view down to only the IIS web server logs (`weblogs`), hiding the second index until you need to correlate with it later.
* Pro habit: Before running more queries, inspect the Available Fields list on the left sidebar of Kibana—knowing what fields exist (e.g., `client.ip`, `url.path`, `http.request.method`, `user_agent.original`, `event.code`) makes pivoting much faster.

### How to Answer the 2 Task 2 Questions (Inside Kibana)

1. **How many logs are available for analysis within the entire time range?**
* With the Alert Triage With Elastic Data View selected, the time range set to Entire data range, and the search bar empty, look at the total hits count displayed at the top of the Discover view (right above the histogram chart, e.g., X hits).
* **Answer:** 1467

<img width="1890" height="970" alt="1467 events" src="https://github.com/user-attachments/assets/5b2e5e08-dd18-4212-952c-2c0dcb51cdff" />

---

2. **What is the field value for the `client.ip` in the `weblogs` index?**
* Enter `_index:weblogs` in the KQL search bar and press Enter.
* On the left sidebar under Available fields, click `client.ip`.
* Copy the exact IPv4 address shown in the top values list (you can also expand any log document in the table to read `client.ip`).
* **Answer:** 203.0.113.55

<img width="1903" height="960" alt="client ip " src="https://github.com/user-attachments/assets/bc3a5674-b1cc-451a-8358-42445552b89e" />

---

### Extra SOC / DFIR & Oral Assessment Notes

* **Splunk vs. Elastic Quick Translation:**
* Data View (Elastic) = Index / Sourcetype scope (Splunk)
* Entire data range (Elastic) = All Time (Splunk)
* `_index:weblogs` (KQL) = `index=weblogs` (SPL)
* `client.ip` (Elastic Common Schema / ECS) = `clientip` or `src_ip` (Splunk)


* **Oral Assessment Ready Answer (English):**
> "When starting a triage session in Kibana for SomeCorp, I first select the correct Data View (Alert Triage With Elastic) and set the time range to Entire data range to establish full log visibility and total event count. I then filter by _index:weblogs using KQL to isolate the IIS web server logs and inspect key ECS fields like client.ip on the left sidebar before correlating them with the second log index."



## Task 3: Investigating Web Attacks

### 1. Alert 1: Suspected ProxyLogon Exploitation

* **Trigger:** The external IP `203.0.113.55` sent POST requests to `proxyLogon.ecp`.
* **Why it matters:** Even if you don't memorize every exploit detail, `proxyLogon.ecp` is a Microsoft Exchange endpoint tied to the ProxyLogon vulnerability chain (CVE-2021-26855), which attackers exploit for SSRF and remote code execution often dropping a web shell immediately afterward.
* ProxyLogon is the formally generic name for CVE-2021-26855, a vulnerability on Microsoft Exchange Server that allows an attacker bypassing the authentication and impersonating as the admin. We have also chained this bug with another post-auth arbitrary-file-write vulnerability, CVE-2021-27065, to get code execution. All affected components are vulnerable by default!
* As a result, an unauthenticated attacker can execute arbitrary commands on Microsoft Exchange Server through an only opened 443 port!
* **Kibana Query (Step 1):**
```kql
_index:weblogs and client.ip:203.0.113.55 and http.request.method:POST

```


* **Building a Clean Triage Table:** Click the + icon next to these fields on the left sidebar to turn noisy raw JSON into a readable timeline:
* `client.ip`
* `user.agent`
* `http.request.method`
* `url.path`
* `http.response.status_code`


* **Key Finding:** The combination of an automated `user.agent` and POST requests targeting `proxyLogon.ecp` confirms active exploitation attempts an immediate red flag.

### 2. Alert 2: Confirmed Web Shell (`errorEE.aspx`)

* **Timing:** Fires just 7 minutes after the first alert, from the same IP (`203.0.113.55`).
* **Hallmark Indicator:** The `cmd=` query parameter in the URL (for example, `cmd=id`) allows attackers to pass OS commands directly to the server through a web shell.
* **Kibana Query (Step 2):**
```kql
_index:weblogs and client.ip:203.0.113.55 and http.request.method:GET and errorEE.aspx

```


* **Sorting Tip:** Set the timestamp sort order to Old–New so the earliest commands appear at the top, letting you reconstruct the attacker's actions chronologically.
* **Verdict:** Both alerts are True Positives confirming a breach → Escalate immediately to a senior analyst / Incident Response team.

### How to Answer All 4 Task 3 Questions (Inside Kibana)

1. **How many POST requests did the IP address `203.0.113.55` make to `proxyLogon.ecp`?**
* Run:
```kql
_index:weblogs and client.ip:203.0.113.55 and http.request.method:POST and url.path:*proxyLogon.ecp*

```


* Read the total hits count at the top of the Discover histogram.
* **Answer:** 3

<img width="1908" height="933" alt="3 post proxy " src="https://github.com/user-attachments/assets/c591bef8-9055-46d6-9d98-d6226a55a757" />

---

2. **Which `user.agent` paired with the IP address `203.0.113.55` made the POST requests?**
* With the same query active, look at the `user.agent` column in your table (or click `user.agent` on the left sidebar to see the top value).
* **Answer:** python-requests/2.25.1

<img width="1895" height="892" alt="user agent post " src="https://github.com/user-attachments/assets/b9b952d4-0bfe-4f88-90e0-e3083f27ce83" />


3. **How many logs contain the `cmd=` query parameter in the `url.path` field?**
* Run:
```kql
_index:weblogs and client.ip:203.0.113.55 and http.request.method:GET and url.path:*cmd=*

```


* Read the total hits count displayed above the results
* **Answer:** 20

<img width="1899" height="957" alt="uri path cmd 20" src="https://github.com/user-attachments/assets/1a488855-928f-481c-b4f0-b913ccb7e42b" />

---

4. **Which command was run utilizing `errorEE.aspx` on Jul 20, 2025 @ 04:45:50.000?**
* With your `errorEE.aspx` query sorted Old–New, locate the exact row timestamped Jul 20, 2025 @ 04:45:50.000.
* Read the value directly after `cmd=` inside the `url.path` column (if it is URL-encoded, e.g., `%20` = space, decode it cleanly).
* **Answer:** hostname

<img width="1902" height="892" alt="hostname " src="https://github.com/user-attachments/assets/bb4022b8-7b77-459c-be22-7e605e5b0fd1" />

---

### Extra SOC / DFIR & Oral Assessment Notes

1. **Attack Chain Summary (What Happened So Far):**
* Initial Exploitation (POST → `proxyLogon.ecp`): Automated tool exploits ProxyLogon against Exchange/IIS from `203.0.113.55`.
* Post-Exploitation (GET → `errorEE.aspx?cmd=...`): 7 minutes later, the attacker interacts with a dropped ASPX web shell (`errorEE.aspx`) to run OS commands on the server.



* **Oral Assessment Ready Answer (English):**
> "In Kibana, I correlated two True Positive alerts from 203.0.113.55 inside the weblogs index. First, filtering for POST requests revealed automated ProxyLogon exploitation attempts against proxyLogon.ecp. Seven minutes later, filtering for GET requests to errorEE.aspx and sorting Old–New uncovered active web shell usage via the cmd= parameter proving the attacker achieved remote code execution and requiring immediate escalation to senior IR."



## Task 4: Uncovering Account Activity

### 1. Pivoting from Network (Web) Logs to Host-Based Evidence

* In Task 3, the IIS weblogs proved that `203.0.113.55` exploited ProxyLogon and ran OS commands via the `errorEE.aspx` web shell.
* However, web logs alone do not show the full impact on the server. Now you must pivot to host-based logs (Windows Security + Sysmon) to check if the attacker moved further specifically verifying an after-hours Administrator logon.
* **Core questions to answer:** When, how, and from where did the logon occur?

### 2. Step 1: Confirming the Logon (Windows Security Event ID 4624)

* **Kibana Query:**
```kql
@timestamp >= "2025-07-20T05:11:22" and winlog.event_id:4624 and host.name:winserv2019.some.corp and winlog.event_data.TargetUserName:Administrator

```


* **Recommended Columns to Add to Your Table:**
* `winlog.event_id` = Windows Event ID (4624 = Successful Logon)
* `host.name` = Target hostname (`winserv2019.some.corp`)
* `winlog.event_data.TargetUserName` = Account that logged in (Administrator)
* `winlog.logon.type` = How the user accessed the system (e.g., 10 = RemoteInteractive / RDP, 3 = Network)
* `winlog.event_data.IpAddress` = Source IP address (critical pivot field!)


* **Key Finding:** The Administrator logon occurred at the alerted time from `203.0.113.55` the exact same attacker IP from the ProxyLogon and web shell alerts in Task 3.

### 3. Step 2: Correlating with Sysmon Event ID 1 (Process Creation)

Next, check what processes spawned right after the Administrator logon to verify session initialization and spot any malicious post-logon execution.

* **Kibana Query:**
```kql
@timestamp >= "2025-07-20T05:11:22" and winlog.event_id:1 and user.name:Administrator

```


* **Recommended Columns to Add:**
* `user.name` = User account that launched the process
* `process.parent.name` = Parent executable name
* `process.command_line` = Full command line of the executed process


* **Why we still need more evidence:** Seeing standard Windows session initialization alone is not enough to prove malicious intent (a real admin could theoretically have logged in early). That is why you pivot to the next alert to see what the account actually did.

### 4. Step 3: Checking Account Management Activity (Persistence!)

* **Kibana Query:**
```kql
@timestamp >= "2025-07-20T05:13:10.000" and winlog.channel:Security and winlog.task:User Account Management

```


* **Why `winlog.task` is so useful:** It gives human-readable context about the category of the Windows Security event (here, User Account Management creating, modifying, or deleting user accounts).
* **Recommended Columns to Add (and sort Old–New):**
* `winlog.event_id`
* `winlog.task`
* `message`



### How to Answer All 4 Task 4 Questions (Inside Kibana)

1. **What is the `winlog.record_id` of the Administrator 4624 logon event?**
* With the Step 1 query active (`winlog.event_id:4624 and TargetUserName:Administrator`), click the arrow (`>`) to expand the event document.
* Search inside the expanded document for `winlog.record_id` (or type `record_id` in the document filter bar) and copy the exact numeric value.
* **Answer:** 17166

<img width="1894" height="874" alt="win recorded ip " src="https://github.com/user-attachments/assets/ae1fb20f-aa0d-4e64-bce8-008e5c69a0bb" />

---

2. **What is the `process.pid` of the Sysmon 1 event that occurred on Jul 20, 2025 @ 05:11:27.996?**
* With the Step 2 query active (`winlog.event_id:1 and user.name:Administrator`), locate the exact row timestamped Jul 20, 2025 @ 05:11:27.996.
* Expand that log document (or add `process.pid` as a column) and copy the exact PID number.
* Type this filter:
```kql
@timestamp >= "2025-07-20T05:11:27.996" and winlog.event_id:1 and user.name:Administrator

```


* And make timestamp sort Old–New
* **Answer:** 964

<img width="1904" height="958" alt="process pid " src="https://github.com/user-attachments/assets/edc93c62-760a-4bee-ab8c-c2b7b83876e2" />

---

3. **What is the `winlog.event_id` for the new user account being created?**
* Run the Step 3 query (`winlog.task:User Account Management`, sorted Old–New).
* Look at the `winlog.event_id` column for the row whose message says "A user account was created." (In Windows Security logs, creating a new user account is famously Event ID 4720 verify directly in your Kibana table!)
* **Answer:** 4720

<img width="1905" height="956" alt="4720 user created " src="https://github.com/user-attachments/assets/afe3ff43-83cf-4f44-a23b-22d65f95dc0f" />

---

4. **What is the name of the new user account?**
* In that same 4720 event, read the `message` field (under New Account → Account Name) or expand the document and check `winlog.event_data.TargetUserName`.
* **Answer:** svc_backup

<img width="1904" height="960" alt="created name " src="https://github.com/user-attachments/assets/13c15cfa-58c0-4d5d-b2d9-0d89a41fd143" />

---

### Extra SOC / DFIR & Oral Assessment Notes

1. **Attack Timeline You Have Built So Far (End-to-End):**
* POST → `proxyLogon.ecp` (`203.0.113.55`): Automated ProxyLogon exploit.
* GET → `errorEE.aspx?cmd=...` (`203.0.113.55`): Web shell OS command execution.
* Security Event 4624 (`203.0.113.55` → `winserv2019.some.corp`): After-hours Administrator logon.
* Sysmon Event 1: Session/process creation under Administrator.
* Security Event 4720 (User Account Management): New local user account created for persistence!



* **Oral Assessment Ready Answer (English):**
> "After confirming web exploitation from 203.0.113.55 in IIS logs, I pivoted to host-based evidence in Kibana. Filtering Windows Security Event ID 4624 confirmed an after-hours Administrator logon on winserv2019.some.corp from that exact same IP. I then correlated Sysmon Event ID 1 to trace post-logon process creation and queried winlog.task: User Account Management sorted Old–New, uncovering the creation of a new user account (Event ID 4720) used for persistence."



## Task 5: Exposing Command Execution

### 1. Initial Triage Mindset (4 First Steps for L1 SOC Analysts)

When an alert flags suspicious command-line usage from Administrator:

1. Scope the alert: Identify all child processes launched by `cmd.exe`.
2. Confirm the origin: Find out who launched `cmd.exe` and why.
3. Check for privilege changes: Look for commands like `net` used to add accounts to privileged groups.
4. Correlate across log sources: Combine Sysmon and Windows Security logs to prove malicious intent with high confidence.

### 2. Step 1: Tracing `cmd.exe` Child Processes (Sysmon)

* **Kibana Query:**
```kql
@timestamp >= "2025-07-20T05:13:15" and process.parent.name:cmd.exe and user.name:Administrator

```


* **Recommended Table Columns:**
* `process.command_line`
* `process.name`
* `process.parent.name`


* **What it reveals:** Every command executed under `cmd.exe` by Administrator—specifically showing the attacker creating the backdoor account and adding it to three security groups.

### 3. Step 2: Correlating with Windows Security Event ID 4732

* **What 4732 means:** "A member was added to a security-enabled local group."
* **Kibana Query (Combining Both Log Sources):**
```kql
@timestamp >= "2025-07-20T05:13:15" and (winlog.event_id:4732 or process.parent.name:cmd.exe)

```


* **Why correlating 4732 + Sysmon matters:** Sysmon shows the command typed (e.g., `net localgroup ... /add`), while Windows Security Event 4732 proves the group change actually succeeded on the OS.

### 4. Step 3: Checking PowerShell Script Block Logging (Event ID 4104)

Now you pivot to see if the attacker continued operating after creating the backdoor user.

* **Kibana Query:**
```kql
@timestamp >= "2025-07-20T05:13:15" and event.module:powershell and event.code:4104

```


* **Recommended Setup:**
* Add `powershell.file.script_block_text` as a column to read the plaintext PowerShell commands.
* Sort Old–New to follow the attacker's steps chronologically.


* **Key Finding:** The first commands visible are `whoami` and `whoami /priv` classic discovery commands attackers run to confirm their identity and privileges.

### 5. Step 4: Hunting Unalerted Activity (`Rar.exe` — Data Staging)

* **Critical SOC lesson:** Not every malicious action triggers an alert. Attackers routinely abuse legitimate software already installed on the client's server (like `Rar.exe` for archiving/compression) to blend in.
* **Kibana Query:**
```kql
process.name: "Rar.exe"

```


* **Context Questions to Decide Malicious vs. Benign:**
* Do you have enough evidence to show malicious intent?
* Can you correlate which account ran `Rar.exe`, when, and how?
* Does the timing or parent process point to abuse (e.g., run by the newly created backdoor user right after discovery commands)?



### How to Answer All 4 Task 5 Questions (Inside Kibana)

1. **What command does the attacker use to add the new account to the "Remote Desktop Users" group?**
* With the Step 1 query active (`process.parent.name:cmd.exe and user.name:Administrator`),
* Filter:
```kql
@timestamp >= "2025-07-20T05:13:15" and process.parent.name:cmd.exe and user.name:Administrator

```


* Scan the `process.command_line` column for Remote Desktop Users and copy the exact full command (e.g., `net localgroup "Remote Desktop Users" <username> /add`).
* **Answer:** `net localgroup "Remote Desktop Users" svc_backup /add`

<img width="1903" height="952" alt="edited remote desktop user command " src="https://github.com/user-attachments/assets/4b3f390a-ddee-4535-935d-cf0836d5d982" />

---

2. **What is the `winlog.record_id` of the 4732 Security event when the attacker adds the user to the Administrators group?**
* With the Step 2 query active (`winlog.event_id:4732`), locate the row whose group/message mentions Administrators.
* Filter:
```kql
@timestamp >= "2025-07-20T05:13:15" and (winlog.event_id:4732 or process.parent.name:cmd.exe)

```


* Expand that event document (`>`) and copy the exact numeric `winlog.record_id` value.
* **Answer:** 17254

<img width="1900" height="957" alt="win id add in group" src="https://github.com/user-attachments/assets/5835c219-ee51-470e-ae11-9fe1a5a23ddd" />

---

3. **What PowerShell command did the attacker run on Jul 20, 2025 @ 05:16:14.628?**
* With the Step 3 query active (`event.module:powershell and event.code:4104`, sorted Old–New), locate the exact row timestamped Jul 20, 2025 @ 05:16:14.628.
* Copy the exact command displayed in the `powershell.file.script_block_text` column.
* Filter:
```kql
@timestamp >= "2025-07-20T05:13:15" and event.module:powershell and event.code:4104

```


* **Answer:** `net group "Domain Admins" /domain`

<img width="1895" height="952" alt="powershell command " src="https://github.com/user-attachments/assets/149d3f68-696c-4f56-962c-0b6cbb04400d" />

---

4. **What is the name of the archive that the attacker creates using the `Rar.exe` executable?**
* Run `process.name: "Rar.exe"` and inspect the `process.command_line` column.
* Look for the `.rar` archive filename passed to `Rar.exe` (typically right after the `a` add-to-archive flag, e.g., `rar a <archive_name>.rar ...`).
* Filter:
```kql
@timestamp >= "2025-07-20T05:13:15" and process.name: "Rar.exe"

```


* **Answer:** `finance_it_archive.rar`

<img width="1903" height="991" alt="rar name " src="https://github.com/user-attachments/assets/2cc80efc-f7ed-4819-8f36-5c987be35075" />

---

### Extra SOC / DFIR & Oral Assessment Notes

1. **Complete End-to-End Attack Chain (You Just Reconstructed the Whole Breach!):**
* Initial Access: Automated ProxyLogon exploit (POST → `proxyLogon.ecp` from `203.0.113.55`).
* Execution: ASPX web shell (GET → `errorEE.aspx?cmd=...`).
* Remote Access: After-hours RDP logon as Administrator (Event ID 4624).
* Persistence & Privilege Escalation: Created backdoor account (Event ID 4720) via `cmd.exe` and added it to 3 groups including Administrators and Remote Desktop Users (Event ID 4732).
* Discovery: Ran `whoami`, `whoami /priv`, and further PowerShell commands (Event ID 4104).
* Collection / Staging (No Alert!): Abused legitimate `Rar.exe` to archive data for likely exfiltration.



* **Oral Assessment Ready Answer (English):**
> "In Task 5, I correlated multiple log sources in Kibana to expose the full post-exploitation chain: Sysmon process.parent.name:cmd.exe revealed the exact net commands used to add the backdoor user to local groups, Windows Security Event ID 4732 confirmed those group modifications succeeded, PowerShell Script Block Logging (4104) exposed plaintext discovery commands like whoami /priv, and hunting for Rar.exe uncovered unalerted data staging using legitimate software proving why analysts must look beyond existing alerts."



### Elasticsearch

Elasticsearch is a distributed, scalable, and highly available search and analytics engine built on Apache Lucene. In a SOC/DFIR workflow, it stores, indexes, and queries high-volume telemetry (such as IIS weblogs, Windows Security logs, and Sysmon events) so analysts can pivot and investigate timelines quickly.

#### Key Pillars & How They Work

* **Distributed:** Splits data across multiple nodes and shards rather than relying on a single server, enabling horizontal scaling as log volume grows.
* **Scalable:** Handles surges in ingestion (e.g., bursty auth or web traffic) by adding nodes or adjusting shard/index strategies.
* **Highly Available:** Uses replicas and cluster failover so reads/searches stay online even if a node drops.
* **Stored & Indexed:** Parses raw events into structured, searchable structures (inverted indices + ECS-style fields) so KQL filters (`_index:weblogs`, `winlog.event_id:4624`, `process.parent.name:cmd.exe`) return results rapidly.

#### SOC / DFIR Context (Elastic Stack Mapping)

| Layer | Role in Investigation | Analogy |
| --- | --- | --- |
| Elasticsearch | Storage, indexing, and search engine | The database & query engine |
| Kibana | UI, Discover tables, Data Views, dashboards | The analyst's investigation console |
| Data View | Scopes queries across one or more indices (e.g., `weblogs` + host logs) | Splunk index/sourcetype scope |

#### Oral Assessment Answer (English)

> "Elasticsearch is the distributed, scalable, and highly available search and analytics engine at the core of the Elastic Stack. During triage, it ingests and indexes high-volume logs like IIS web logs, Windows Security events, and Sysmon telemetry so Kibana can filter, pivot, and reconstruct an attack timeline quickly without losing availability under heavy load."

## Task 6: Conclusion & Incident Summary

### Room Overview

In the Alert Triage With Elastic guided-challenge room, I stepped into the role of an on-call Level 1 SOC analyst investigating suspicious activity targeting our client, SomeCorp. Using Kibana, I configured the Data View (Alert Triage With Elastic), scoped the time range, queried both IIS web logs (`weblogs`) and Windows host-based telemetry (Security, Sysmon, and PowerShell), extracted key Indicators of Compromise (IOCs), and correlated events across multiple log sources to reconstruct a complete attack timeline.

### Reconstructed Attack Chain (End-to-End Summary)

1. **Initial Access (ProxyLogon Exploitation):** External IP `203.0.113.55` sent automated POST requests targeting `proxyLogon.ecp`.
2. **Execution (Web Shell):** Seven minutes later, the same IP issued GET requests to `errorEE.aspx` using the `cmd=` parameter to execute OS commands remotely.
3. **Remote Access:** After-hours logon as Administrator on `winserv2019.some.corp` from `203.0.113.55` (Windows Security Event ID 4624), verified with Sysmon Event ID 1.
4. **Persistence & Privilege Escalation:** Created a new local user account (Event ID 4720) via `cmd.exe` and added it to three local security groups including Administrators and Remote Desktop Users confirmed via Windows Security Event ID 4732.
5. **Discovery:** Executed plaintext PowerShell discovery commands such as `whoami` and `whoami /priv` (PowerShell Script Block Logging, Event ID 4104).
6. **Collection / Staging (Unalerted Activity):** Abused the legitimate compression tool `Rar.exe` to archive data demonstrating why analysts must hunt beyond existing alerts.

### SOC Escalation Statement (Ticket Template)

* **Severity:** Critical / High = Confirmed True Positive Breach
* **Client / Host:** SomeCorp = `winserv2019.some.corp`
* **Source IOC:** `203.0.113.55`
* **Summary:** Coordinated intrusion beginning with automated ProxyLogon exploitation (`proxyLogon.ecp`) and ASPX web shell execution (`errorEE.aspx?cmd=...`), followed by an after-hours Administrator logon (4624), creation of a backdoor local account (4720) added to privileged groups (4732), PowerShell discovery (4104), and unalerted data staging via `Rar.exe`.
* **Recommended Action:** Immediate escalation to L2 / Incident Response for containment (block `203.0.113.55`, isolate `winserv2019.some.corp`, disable the newly created account, reset Administrator credentials, and remove `errorEE.aspx` / review staged `.rar` archives).

### Oral Assessment Wrap-Up (English)

> "To conclude the SomeCorp investigation in Elastic, I escalated the case as a confirmed True Positive breach. By correlating IIS web logs with Windows Security, Sysmon, and PowerShell logs inside Kibana, I traced the attacker from initial ProxyLogon exploitation and web shell execution (203.0.113.55) all the way to backdoor account creation (4720), group escalation (4732), discovery (4104), and unalerted Rar.exe staging giving Incident Response the exact timeline and IOCs needed for immediate containment."
