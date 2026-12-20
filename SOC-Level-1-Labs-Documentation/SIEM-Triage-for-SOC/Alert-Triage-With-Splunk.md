# Alert Triage With Splunk

Use Splunk to triage alerts and investigate malicious activity efficiently.

## Task 1: Introduction

### 1. Core Role & Objective

* In a SOC, alert triage is about separating noise from true positives, identifying which details actually matter across different asset types (Linux hosts, Windows endpoints, web servers), and scoping impact quickly.
* Instead of guessing or reading every raw line, you pivot through structured logs in Splunk using clear hypotheses (Who/What is involved? Where did it land? How did it persist or execute?).

### 2. Learning Objectives

* Investigate alerts properly in a SOC environment (prioritization, scoping, evidence-backed conclusions).
* Investigate brute-force attacks on Linux systems (authentication failures, source IPs, targeted accounts, successful compromises).
* Discover Windows persistence mechanisms (registry run keys, scheduled tasks, services, Sysmon/Event ID correlation).
* Analyse a web shell on a vulnerable web server (HTTP logs, suspicious URIs/parameters, command execution traces).
* Practice three realistic Splunk scenarios end-to-end.

### 3. Prerequisites

* Introduction to SIEM
* Splunk: Basics
* Windows Logging Capabilities
* Log Analysis with SIEM
* Sysmon

### 4. Lab Access & Search Rules

* Start the Lab Machine and allow 4–5 minutes for the Splunk Web Interface (`https://LAB_WEB_URL.p.thmlabs.com`) to boot.
* Always set the Splunk time picker to All Time unless a task specifies a tighter window.
* Use the index specified in each task so you don't miss data or waste search time.

### Extra SOC / DFIR & Oral Assessment Notes

1. **Splunk Triage Mindset (Before Writing Complex SPL):**
* Scope the index & time range (`index=<task_index>`, All Time).
* Anchor on one high-signal field (source IP, username, host, URI, or EventCode).
* Check directionality & outcome (failed vs. succeeded, inbound vs. outbound, parent → child process).
* Correlate across layers (e.g., web access log → process creation → persistence artifact).



* **Oral Assessment Ready Answer (English):**
> "In Alert Triage With Splunk, my goal is to investigate multi-asset alerts efficiently by scoping to the right index and time range, then pivoting across domain-specific signals: authentication patterns and outcomes for Linux brute force, process and registry/Sysmon telemetry for Windows persistence, and HTTP/execution artifacts for web shells."



## Task 2: Initial Access Alert

### 1. Alert Scenario & Initial Triage

* **Alert Name:** Brute Force Activity Detection
* **Time:** 17/09/2025 9:00:21 AM (during regular working hours)
* **Target Host:** `tryhackme-2404` (no asset inventory table available, likely an organizational server)
* **Source IP:** `10.10.242.248` (internal/private IP)
* **Critical Initial Observation:** Because the source IP is local, if this turns out to be a real attack, the adversary is already inside the organization's network (e.g., via a compromised VPN, internal host, or lateral movement).
* **Splunk Index:** `index=linux-alert`

### 2. Step-by-Step SPL Investigation

* **Step 1 = Filter for SSH Authentication Activity**
```spl
index="linux-alert" sourcetype="linux_secure" 10.10.242.248
| search "Accepted password for" OR "Failed password for" OR "Invalid user"
| sort + _time

```


* What it does: Pulls all SSH success, failure, and invalid-user enumeration events from `10.10.242.248` sorted oldest-to-newest (`+ _time`).
* What you see: A high volume of events and multiple attempts against non-existent usernames classic account enumeration before a brute-force attack.


* **Step 2 = Count Login Attempts per Username**
```spl
index="linux-alert" sourcetype="linux_secure" 10.10.242.248
| rex field=_raw "^\d{4}-\d{2}-\d{2}T[^\s]+\s+(?<log_hostname>\S+)"
| rex field=_raw "sshd\[\d+\]:\s*(?<action>Failed|Accepted)\s+\S+\s+for(?: invalid user)? (?<username>\S+) from (?<src_ip>\d{1,3}(?:\.\d{1,3}){3})"
| eval process="sshd"
| stats count values(src_ip) as src_ip values(log_hostname) as hostname values(process) as process by username

```


* What it does: Uses `rex` (regular expressions) to extract `log_hostname`, `action` (`Failed` or `Accepted`), `username`, and `src_ip`, then groups the count by `username`.
* Key finding: Four different usernames were targeted, and `john.smith` shows 503 total attempts a clear indicator of brute-force activity.


* **Step 3 = Check If the Brute Force Succeeded**
```spl
index="linux-alert" sourcetype="linux_secure" 10.10.242.248
| rex field=_raw "^\d{4}-\d{2}-\d{2}T[^\s]+\s+(?<log_hostname>\S+)"
| rex field=_raw "sshd\[\d+\]:\s*(?<action>Failed|Accepted)\s+\S+\s+for(?: invalid user)? (?<username>\S+) from (?<src_ip>\d{1,3}(?:\.\d{1,3}){3})"
| eval process="sshd"
| stats count values(action) values(src_ip) as src_ip values(log_hostname) as hostname values(process) as process by username

```


* What it does: Adds `values(action)` to show whether each user only saw `Failed` or also saw `Accepted`.
* Verdict: Only `john.smith` has an `Accepted` login → True Positive! Immediate escalation to SOC L2 / Incident Response is required.



### How to Answer All 4 Task 2 Questions (With Exact SPL Queries)

1. **How many failed login attempts were made on the user john.smith?**
* Quick logic check:
```spl
index="linux-alert" sourcetype="linux_secure" 10.10.242.248 "Failed password for john.smith"
| stats count

```


* **Answer:** 500

<img width="1900" height="788" alt="500 attempt " src="https://github.com/user-attachments/assets/857f99d0-4abf-4f0c-92f5-39487b07e4d2" />

---

2. **What was the duration of the brute force attack in minutes?**
* Run this query to get the earliest and latest `john.smith` brute-force timestamps and calculate the duration in minutes:
```spl
index="linux-alert" sourcetype="linux_secure" 10.10.242.248 "Failed password for john.smith"
| stats earliest(_time) as start latest(_time) as end
| eval duration_min=round((end-start)/60, 2)
| convert ctime(start) ctime(end)

```

* **Answer:** 5

<img width="1888" height="710" alt="5 sec brute failed " src="https://github.com/user-attachments/assets/ecc360ec-f2e5-4d6a-978b-54f33c56a343" />

---

3. **What username was the attacker able to privilege escalate to?**
* Check `sudo`, `su`, or session logs after `john.smith`'s login:
```spl
index="linux-alert" sourcetype="linux_secure" ("sudo" OR "su" OR "session opened")
| sort + _time

```


* Look for the account switched to (e.g., `root` or another privileged user) via `COMMAND=`, `su`, or `pam_unix(sudo:session): session opened for user <USER>`.
* **Answer:** root

<img width="1863" height="961" alt="user root" src="https://github.com/user-attachments/assets/617b5351-b869-4f8f-9c84-cbe1c2bf0dfd" />

---

4. **What is the name of the user account created by the attacker for persistence?**
* Search for account-creation commands/events in `linux-alert`:
```spl
index="linux-alert" ("useradd" OR "adduser" OR "new user")
| sort + _time

```


* Read the newly created username directly from the `new user: name=<USERNAME>` log line.
* **Answer:** system-utm

<img width="1845" height="941" alt="add new user " src="https://github.com/user-attachments/assets/59144a50-d399-4b0e-9aeb-21a1b7b5aca3" />

---

### Extra SOC / DFIR & Oral Assessment Notes

1. **L1 → L2 Escalation Questions to Include in Your Ticket:**
* Why did the attack come from an internal IP (`10.10.242.248`) compromised VPN, rogue host, or lateral movement?
* How did the attacker obtain valid usernames (`john.smith`)?
* What actions occurred after the successful login (privilege escalation, persistence account creation, lateral movement, data exfiltration)?



* **Oral Assessment Ready Answer (English):**
> "In the Linux brute-force triage scenario, the alert came from an internal IP (10.10.242.248), which immediately suggested the attacker could already be inside the network. Using Splunk (index=linux-alert, sourcetype=linux_secure), I filtered SSH authentication events, parsed action and username with rex, and found 500 total attempts targeting john.smith confirming a True Positive when values(action) showed Accepted alongside Failed. From there, I pivoted into post-exploitation logs to measure the attack duration and check for privilege escalation (sudo/su) and persistence (useradd/new user)."


* `rex` extracts new fields from raw unstructured log text using regular expressions (for example, pulling `action`, `username`, and `src_ip` out of an SSH log line).
* `eval` creates or modifies fields using expressions and calculations (for example, labeling `process="sshd"` or calculating attack duration in minutes).

In Splunk, `rex` and `eval` are two of the most useful commands that you will frequently encounter during SOC investigations. Simply put:
`rex` = "Extract" (pulls data out of raw text).
`eval` = "Calculate or Create" (generates a new field or performs a calculation).

1. **What is `rex`? (Regular Expression Extraction)**
* When a log enters Splunk as a single long string of text (`_raw`), Splunk doesn't always automatically know which part is the username, the IP address, or what actually happened.
* For example, consider this raw Linux log:
`sshd[1234]: Failed password for john.smith from 10.10.242.248`
* Using `rex`, you instruct Splunk: "Find text matching this pattern and place the specific parts into separate columns (fields)":
```spl
| rex field=_raw "sshd\[\d+\]:\s*(?<action>Failed|Accepted)\s+\S+\s+for(?: invalid user)? (?<username>\S+) from (?<src_ip>\d{1,3}(?:\.\d{1,3}){3})"

```


* `(?<action>...)` → extracts "Failed" or "Accepted" and creates an `action` field.
* `(?<username>...)` → extracts "john.smith" and creates a `username` field.
* `(?<src_ip>...)` → extracts "10.10.242.248" and creates an `src_ip` field.


* Once you have extracted these fields using `rex`, you can easily perform counts and groupings using `stats` (as you did in Task 2).


2. **What is `eval`? (Evaluate / Calculate)**
* `eval` is used to create a new field or to perform a mathematical calculation or logical operation on existing fields.
* Two examples taken directly from Task 2:
* Manually adding a new field (label):
```spl
| eval process="sshd"

```


This simply adds a new column named `process` and inserts the value `sshd` in every row.
* Calculation (mathematics):
```spl
| eval duration_min=round((end-start)/60, 2)

```


This calculates the difference between the end time and the start time (`end - start` in seconds), divides it by 60 to obtain the value in minutes, and rounds the result to 2 decimal places, storing it in a new field called `duration_min`.





## Task 3: Persistence Alert

### 1. Alert Scenario & Initial Context (Pause Before Opening the SIEM!)

* **Alert Name:** Potential Task Scheduler Persistence Identified
* **Time:** 30/08/2025 10:06:07 AM
* **Host:** `WIN-H015` (Workstation naming convention WIN/HOST indicates an endpoint/workstation, whereas SRV, WEB, MSQL usually indicate servers)
* **User:** `oliver.thompson` (Role: System Engineer normally, IT/engineers creating scheduled tasks can be benign, so you cannot dismiss it based on role alone; you must inspect what the task actually does!)
* **Task Name:** `AssessmentTaskOne`
* **Splunk Index:** `index=win-alert`

### 2. Step-by-Step Investigation in Splunk

* **Step 1 = Check Event ID 4698 (Scheduled Task Created)**
```spl
index="win-alert" EventCode=4698 AssessmentTaskOne
| table _time EventCode user_name host Task_Name Message

```


* Why we don't filter by host first: Skipping the host filter lets you immediately see whether the attacker created `AssessmentTaskOne` on just one machine or deployed it across multiple hosts (lateral movement / widespread persistence).
* Result: Only a single event appears for `AssessmentTaskOne`.


* **Step 2 = Analyze the Message Field (XML Task Definition)**
Inside the Windows Security Event 4698, the `Message` field breaks down into three key sections:
1. **Triggers:** Shows the task is scheduled to run every day at the same time on a user workstation unusual baseline behavior.
2. **Exec (Actions):** Shows the exact payload/command:
* Uses `certutil` (classic Living-off-the-Land / LotL binary) to download `rv.exe` from the suspicious `tryhotme` domain.
* Saves it into the Temp folder renamed as `DataCollector.exe`.
* Launches it via PowerShell `Start-Process`.


3. **Principals:** Shows it executes under `oliver.thompson`.


* Verdict: True Positive (clear persistence mechanism using LotL techniques to stage and execute a remote binary) → Escalate to SOC L2 and check the `tryhotme` domain in Threat Intelligence platforms.



### How to Answer All 4 Task 3 Questions (With Exact SPL Queries)

1. **What is the ProcessId of the process that created this malicious task?**
* Look at the Sysmon Event ID 1 (Process Creation) or Windows Event ID 4688 for `schtasks.exe` (or check the `ClientProcessId` / `ProcessId` field directly in the 4698 event if logged):
```spl
index="win-alert" (EventCode=1 OR EventCode=4688) "*AssessmentTaskOne*"
| table _time EventCode host Image CommandLine ProcessId ParentImage ParentProcessId

```


* Note: If `AssessmentTaskOne` was created via PowerShell (`Register-ScheduledTask`) or `schtasks.exe`, this single query will show both Q1 (`ProcessId`) and Q2 (`ParentImage` / parent process name).
* **Answer:** 5816

<img width="1895" height="877" alt="process id " src="https://github.com/user-attachments/assets/e7100981-e89e-42db-b7b4-26a01fdfbc89" />

---

2. **What is the name of the parent process for the process that created this malicious task?**
* From the exact same query above, read the `ParentImage` (or `ParentProcessName`) column for example, `cmd.exe`, `powershell.exe`, `wsmprovhost.exe`, or `services.exe`.
* **Answer:** cmd.exe

<img width="1892" height="834" alt="parent process cmd " src="https://github.com/user-attachments/assets/5f876549-0e19-4c8d-af54-95cb90dbfa35" />

---

3. **Which local group did the attacker enumerate during discovery?**
* Search for classic Windows local group discovery commands (`net localgroup`, `net group`, `Get-LocalGroup`, `whoami /groups`):
```spl
index="win-alert" (EventCode=1 OR EventCode=4688) ("net" OR "localgroup" OR "group" OR "Get-LocalGroup")
| table _time host Image CommandLine

```


* Read the group name passed to the command (e.g., `Administrators`, `Remote Desktop Users`, etc.).
* **Answer:** Administrators

<img width="1871" height="923" alt="administrators net" src="https://github.com/user-attachments/assets/11bec499-c707-4633-85fc-97a006e9f8b9" />

---

4. **What is the name of the workstation from which the Threat Actor logged into this host?**
* Search Windows Logon Event ID 4624 (Successful Logon) for `oliver.thompson` on `WIN-H015`:
```spl
index="win-alert" EventCode=4624 "oliver.thompson"
| table _time host TargetUserName LogonType WorkstationName IpAddress

```


* Look at the `WorkstationName` (Source Network/Workstation) column focus on Logon Type 3 (Network) or Logon Type 10 (RemoteInteractive / RDP) coming from an external/different host name.
* First check events and find for workstationname inside the one of them : the right one:
* **Answer:** DEV-QA-SERVER

<img width="1898" height="822" alt="check events and find for workstationname inside the one of them " src="https://github.com/user-attachments/assets/7cadbb6d-5397-4ab3-bc34-862a67c66489" />

---

<img width="1892" height="969" alt="workstation name " src="https://github.com/user-attachments/assets/8484c8be-ffe6-45f7-ac75-83cf1c799eef" />

---

### Extra SOC / DFIR & Oral Assessment Notes

* **Why Checking Context (Host + User) Matters:** "Don't jump straight into Splunk." Always check what kind of asset (`WIN-H015` = workstation vs. server) and who the user is (`oliver.thompson` = System Engineer). An IT role might explain why a tool like `schtasks` or PowerShell was used, so you must inspect what it actually executes (`certutil` downloading from `tryhotme` into Temp is never normal).
* **Key Windows Event IDs to Memorize for Interviews:**
* 4698 = A scheduled task was created (Security Log)
* 4688 = A new process has been created (Security Log)
* 4624 = An account was successfully logged on (Security Log check `LogonType` and `WorkstationName`)
* Sysmon 1 = Process creation (includes full `CommandLine`, `ProcessId`, `ParentImage`, `ParentCommandLine`)


* **Oral Assessment Ready Answer (English):**
> "In the Windows persistence scenario, I first checked host and user contextWIN-H015 is a workstation and oliver.thompson is a System Engineer. Searching index=win-alert for Event ID 4698 without filtering by host confirmed AssessmentTaskOne was isolated to one machine. Inspecting the XML Message revealed a daily trigger running certutil to download rv.exe from tryhotme into Temp\DataCollector.exe and launching it via PowerShell Start-Processa clear True Positive persistence mechanism using a LotL binary. From there, I pivoted to process creation (EventCode=1/4688) to identify the creating ProcessId, parent process, and local group discovery commands, and to Event ID 4624 to trace the threat actor's source workstation."



## Task 4: Web Shell Alert

### 1. Alert Scenario & Initial Context

* **Alert Name:** Potential Web Shell Upload Detected
* **Time:** 14/09/2025 09:31:51 AM
* **Resource:** `[http://web.trywinme.thm](http://web.trywinme.thm)` (organization's web server)
* **Suspicious IP:** `171.251.232.40` (Vietnamese IP address)
* **Threat Intel Check (AbuseIPDB):** Flagged as malicious more than 3,000 times strong prior abuse reputation before even opening the SIEM.
* **Splunk Index:** `index=web-alert` (Note: the prompt mentions `win-web` once by typo, while the actual query uses `index=web-alert`).

### 2. Step-by-Step SPL Investigation

* **Step 1 = Inspect All Activity from the Suspicious IP**
```spl
index=web-alert 171.251.232.40
| table _time clientip useragent uri_path method status
| sort + _time

```


* What you see: A high volume of requests from `171.251.232.40` with `User-Agent: Mozilla/5.0 (Hydra)` targeting `wp-login.php`.
* Meaning: Hydra is a well-known brute-force tool used to guess credentials against login pages (WordPress in this case).


* **Step 2 = Filter Out Hydra Noise to Find What Happened Next**
```spl
index=web-alert 171.251.232.40 useragent!="Mozilla/5.0 (Hydra)"
| table _time clientip useragent uri_path referer referer_domain method status

```


* Why excluding Hydra matters: Brute-force traffic creates hundreds/thousands of noisy lines that hide the real post-compromise activity.
* Key finding: A POST request to `admin-ajax.php` with a referer pointing to `theme-editor.php?file=b374k.php`.
* Normal WordPress theme editing should not reference arbitrary PHP files like `b374k.php`. This is a strong indicator of a web shell.




* **Step 3 = Pivot Specifically on b374k.php**
```spl
index=web-alert 171.251.232.40 b374k.php
| table _time clientip useragent uri_path referer referer_domain method status
| sort + _time

```


* What you see: The attacker successfully accessed `b374k.php` and executed four successful POST requests through it.
* Threat Intel Pivot: Searching "b374k.php web shell" confirms b374k is a well-known, publicly available PHP web shell that attackers frequently deploy without even renaming the file.
* Verdict: True Positive → Escalate immediately to SOC L2 / Incident Response.



### How to Answer All 3 Task 4 Questions (With Exact SPL Queries)

Run these three queries against `index=web-alert` to pull the exact values:

1. **What time did the brute-force activity using Hydra begin? *(Format: YYYY-MM-DD HH:MM:SS)***
```spl
index=web-alert 171.251.232.40 useragent="*Hydra*"
| stats earliest(_time) as first_seen
| eval first_seen=strftime(first_seen, "%Y-%m-%d %H:%M:%S")

```


* This prints the exact timestamp in the required `YYYY-MM-DD HH:MM:SS` format.
* **Answer:** 2025-09-14 21:20:27

<img width="1907" height="774" alt="time begin attack" src="https://github.com/user-attachments/assets/0a785be5-64c9-45fa-b05c-b1774d0b1593" />

---

2. **Which user agent did the attacker use when interacting with the web shell?**
```spl
index=web-alert 171.251.232.40 b374k.php
| stats values(useragent) as web_shell_ua

```


* Copy the exact `useragent` string shown for the `b374k.php` requests.
* **Answer:** Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/138.0.0.0 Safari/537.36

<img width="1894" height="647" alt="webshell useragent" src="https://github.com/user-attachments/assets/925d08f1-810e-47ac-aab8-d91ee6494d8e" />

---

3. **What was the number of requests made by the attacker to the server via the web shell?**
```spl
index=web-alert 171.251.232.40 b374k.php
| stats count

```


* Count the total matching events returned for `b374k.php` (note: check whether the total includes both GET and POST requests, not just the 4 POST requests mentioned in the narrative!).
* **Answer:** 4
* **Attention!** When I checked using this filter, I found 5 requests: 4 POST requests and 1 GET request. The question isn't phrased very clearly there are 5 in total! However, 4 of them are POST requests; if that is what the question is referring to, then 4 is the correct answer!!!

<img width="1895" height="703" alt="5 request " src="https://github.com/user-attachments/assets/dabbaf2a-6267-49a9-ad2d-6d129855679e" />

---

* Open this 5 events and see:

<img width="1906" height="891" alt="1 get req detailed" src="https://github.com/user-attachments/assets/04290ae1-6d28-4b61-b03e-7d9567785c0b" />

---

### Extra SOC / DFIR & Oral Assessment Notes

1. **L1 → L2 Open Questions to Include in Your Escalation Ticket:**
* Was the Hydra brute-force attack against `wp-login.php` successful?
* How was `b374k.php` uploaded (since no upload trace was seen in these web logs)?
* What exact commands/actions did the attacker run through the web shell?



* **Why `useragent!=` Filtering Is a Pro Move:** In real SOC investigations, automated scanners and brute-force tools flood SIEM results. Filtering out known noise (`useragent!="Mozilla/5.0 (Hydra)"`) lets you immediately spot higher-severity activity like `theme-editor.php?file=b374k.php` or `admin-ajax.php` abuse.
* **Oral Assessment Ready Answer (English):**
> "In the web shell triage scenario, I started by checking the suspicious IP (171.251.232.40) on AbuseIPDB, where it had over 3,000 malicious reports. In Splunk (index=web-alert), I spotted Hydra brute-force activity against wp-login.php, then excluded the Hydra user-agent to surface a suspicious POST to admin-ajax.php referencing theme-editor.php?file=b374k.php. Pivoting on b374k.phpa known PHP web shell confirmed active post-compromise interaction, making this a True Positive requiring immediate L2 and IR escalation."



## Task 5: Conclusion

### 1. Core Summary

* Completing this room builds hands-on L1 SOC alert-triage discipline across three distinct environments: Linux, Windows, and Web.
* **Core takeaways covered:**
* Detecting anomalies on Windows and Linux systems: Starting with asset/user/network context, validating authentication or persistence events (`linux_secure` SSH logs, Windows Event ID 4698 scheduled tasks, process creation, and logon telemetry), and confirming True Positives before escalating.
* Analysing web shell activity and identifying its traces: Combining external reputation checks (e.g., AbuseIPDB) with Splunk pivoting (`index=web-alert`), filtering out noisy brute-force User-Agents (such as Hydra), and spotting suspicious referrers/endpoints (like `theme-editor.php?file=b374k.php` and `admin-ajax.php`).



### Extra SOC / DFIR & Oral Assessment Notes

1. **Cross-Scenario Triage Pattern (What Stays Constant):**
* Context first = Source IP (internal vs. external), host role (workstation vs. server), user role, and timing.
* Scoped SPL queries = Right index, right time range, field extraction (`rex`), calculations (`eval`), and aggregations (`stats`).
* Signal vs. noise = Separate enumeration/brute-force volume from post-compromise actions (privilege escalation, persistence accounts, web shells).
* Clean L1 → L2 handoff = Document concrete evidence, verdict (True Positive), and targeted open questions for IR.



* **Oral Assessment Ready Answer (English):**
> "In Alert Triage With Splunk, I practiced end-to-end L1 investigation across Linux, Windows, and web logs: confirming an internal SSH brute-force compromise on john.smith, uncovering LotL-backed scheduled task persistence (AssessmentTaskOne / Event ID 4698) on WIN-H015, and isolating b374k.php web shell activity after filtering out Hydra noise turning raw telemetry into verified True Positives with clear L2 escalation notes."
