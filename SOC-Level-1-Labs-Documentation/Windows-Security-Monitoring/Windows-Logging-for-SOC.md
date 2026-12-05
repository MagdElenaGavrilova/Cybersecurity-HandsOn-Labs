# Windows Logging for SOC

Start your Windows monitoring journey by learning how to use system logs to detect threats.

## 1. The Role of the SOC Analyst and Windows Logging

* **What do SOC analysts do most often?** They spend most of their time triaging alerts and threat hunting using logs in SIEM platforms.
* **Key skill:** To tell good from bad, an analyst must know logs thoroughly: how they look, how they are interpreted, and what malicious act they indicate.
* **This room** lays the foundation for Windows logging an absolutely critical skill for any SOC analyst or DFIR (Digital Forensics and Incident Response) professional.

## 2. Learning Objectives

1. Understanding how to find and interpret various Windows event logs.
2. Learning about critical log sources for monitoring such as Sysmon and PowerShell.
3. Preparing to use these logs in real-world environments (such as SOC-SIM).
4. Hands-on practice of log analysis skills based on multiple datasets.

## 3. Hands-On Environment (Machine Access & Lab Setup)

* **Starting the machine:** Before continuing, start the lab machine (`Start Lab Machine`), with an initial load time of about 2 minutes.
* **Alternative access (via your own VPN / RDP):**
* **Username:** `Administrator`
* **Password:** `Secure!`
* **Connection type:** RDP (Remote Desktop Protocol) via `MACHINE_IP`.





---

## Task 2 (What Is Logged)

### 1. What Is a Log?

* **Definition:** Every time you start a program, create a file, or log in to a computer, the operating system processes that action and adds a line to a specific journal recorded time, details about the action, and the user behind it. This is called a log.
* **Why logs are vital for a SOC (Security Operations Center):**
1. **Incident Response:** They help discover when and how an attack occurred.
2. **Threat Hunting:** They enable proactive searching for signs of malicious activity.
3. **Alerting and Triage:** They are the fundamental building blocks for creating detection rules and alerts.



### 2. Anatomy of Windows Logs (.EVTX)

* Windows has extraordinarily powerful logging capabilities, but they are complex to read because they are stored in binary form at the following path:
`C:\Windows\System32\winevt\Logs`
* Each EVTX file corresponds to a specific category:
* **Application Logs:** Events from user applications (such as an IIS web server or MS SQL database).
* **Security Logs:** Events for logon attempts, process activity, and user management.



### 3. Reading Event Logs (Event Viewer)

* **The tool:** Event Viewer is a built-in Windows tool for viewing and managing these logs. It opens via Windows Search or by pressing `Win + R`, entering `eventvwr`, and pressing `Enter`.
* **Interface structure:**
* **Log Sources:** Each EVTX file corresponds to an item in the left pane.
* **Log List:** Each row represents an individual event with key properties:
* **Keywords:** Whether the action was successful or unsuccessful.
* **Date and Time:** Timestamp (system time, not UTC!).
* **Event ID:** A unique number for each specific event (for example, a failed logon is always `4625`).
* **Log Details:** The full content in plaintext or XML format (under the `Details` tab).


* **Filters Menu:** Options for filtering and searching (`Filter Current Log` and `Find`).


* **Note:** There are over 500 Event ID numbers just for Security logs, and several thousand across the whole system! In this room we will focus only on the most useful ones for everyday SOC tasks.

### 4. Solving the Question from Task 2 (Lab Answer Guide)

* **Question:** Looking at the last screenshot, which event ID describes a successful login? (Answer format: LogSource / ID, e.g. Application / 8194)
* **Analysis:** In Windows Security logs, the classic Event ID for a successful logon (`Successful Logon`) is `4624`, while a failed logon is `4625`. The source of these logs is `Security`.
* **Exact answer to enter in TryHackMe:** `Security / 4624`

---

### Step-by-Step Nmap Scan from Kali Linux to Windows Laptop

Here is how exactly you can do that step by step from your Kali Linux machine toward your Windows laptop, to see what an Nmap scan looks like in practice and what data is revealed:

#### Step 1: Find out the IP address of the Windows laptop

Before starting to scan from Kali, you must know what the network IP address of the Windows machine is.

1. Open the Windows laptop (or look in the network settings).
2. Open Command Prompt (`cmd`) on Windows and type:
```dos
ipconfig

```


3. Look at the value under `IPv4 Address` (for example, let it be `192.168.1.50` or a similar local IP address).

#### Step 2: Run an Nmap scan from Kali Linux

Now open the terminal on your Kali Linux and run a basic, quick scan toward that IP address:

```bash
nmap -sS -v <WINDOWS_IP_ADRESA>

```

*(Replace `<WINDOWS_IP_ADRESA>` with the actual IP address you found in Step 1. Here we use `-sS` for SYN Stealth Scan and `-v` for verbose output so you see more details live).*

#### Step 3: What should you see on the screen in Kali?

When the scan finishes, Nmap will output a report that looks roughly like this:

* **Host is up:** Confirmation that the Windows machine is alive and responding on the network.
* **Open Ports:** You will see a list of ports that are active on the Windows laptop (for example port `135/tcp` for RPC, `445/tcp` for SMB which is classic for Windows network sharing, or port `3389/tcp` if you have RDP enabled).
* **The report** will show you which services are running on those ports.

#### Step 4: Where to see the traces of this scan on Windows?

This is the most important part for learning how this scan is recorded in the Windows system:

1. On the Windows laptop open Event Viewer (`Win + R` -> `eventvwr`).
2. Go to `Windows Logs -> Security` (or in `Applications and Services Logs -> Microsoft -> Windows -> Windows Firewall With Advanced Security -> Firewall`).
3. Because Nmap sends a set of packets to find open ports, Windows Firewall or network logs notice a sudden opening and closing of connections from the IP address of your Kali Linux.

#### What did this report tell you?

1. **Target:** The IP address `192.168.56.1` is alive (`Host is up`). This address in VirtualBox/VMware environments most often belongs to the Host-only network adapter (through which your virtual machine communicates with the home laptop/computer).
2. **Open ports:** Nmap discovered 4 open ports:
* `135/tcp` (`msrpc`) and `139/tcp` / `445/tcp` (`microsoft-ds` / `netbios-ssn`): Classic Windows network services for file sharing and mutual communication (SMB/RPC).
* `27000/tcp` (`flexlm0`): A port often used by licensing software (such as AutoCAD, Maya, or similar tools).



To see that this specific Nmap scan was recorded on your Windows laptop, you will usually not find a classic Event ID in Security logs (because ordinary port scanning is just network traffic and does not generate a logon or process start by itself).

However, there are two places where you can certainly see traces of this scan:

#### Method 1: Via Windows Defender Firewall with Advanced Security (Most reliable way)

Because Nmap sends SYN packets to open and closed ports, Windows Firewall can notice and record them (if firewall logging is enabled for you).

1. Open the Windows Start menu and type: `Windows Defender Firewall with Advanced Security`.
2. In the left pane, right-click `Windows Defender Firewall with Advanced Security` (at the top) and select `Properties`.
* In the window that opens, select the tab for the network profiles (for example `Domain Profile`, `Private Profile`, or `Public Profile` check which one is active for you).


3. Under the `Logging` section, click the `Customize...` button.
4. Check whether the `Log dropped packets` option is set to `Yes`. (If it is enabled, every time a probe or scanner hits ports that are closed, the Firewall writes a log).
5. These logs are physically written into a text file at the following location:
```text
C:\Windows\System32\LogFiles\Firewall\pfirewall.log

```


6. Open that file (`pfirewall.log`) with Notepad and you will see lines with the IP address from your Kali Linux hitting the ports!

#### Method 2: Check via PowerShell (Active connections / Netstat)

If the scan happened a second ago (like with you), you can see if there are remaining network connections or half-open connections (`SYN_RECV`):

1. Open PowerShell as Administrator on the Windows laptop.
2. Enter the following command:
```powershell
Get-NetTCPConnection | Where-Object {$_.State -eq "Listen" -or $_.State -eq "SynReceived"}

```


3. This will show you all ports that are listening (such as `135`, `445`, `27000` that Nmap found for you) and whether there is any active communication at the moment.

If the option for logging packets is turned off (or not set to `Yes`), that means Windows Firewall is not currently keeping a written journal (log file) for every network packet it drops or allows.

Here is why that is used and what you should do:

1. **What does it mean and why do we use it?**
* **Log dropped packets:** When set to `Yes`, the Firewall writes to a text file every time an external device (like your Kali Linux) sends a packet to a closed port or a probe that is blocked. Without this, the Firewall silently ignores those packets without leaving a digital trace in any file.
* **Log successful connections:** When set to `Yes`, it records every time someone successfully connects to an open port.


2. **Should you set it to `Yes`?**
* Yes, of course! If you are doing lab exercises, tests, or want to learn how to analyze network attacks and scans (like the Nmap we did), it is recommended to set it to `Yes`.
* **Why is it useful for learning?** Only that way will you be able to physically open the `pfirewall.log` file and see the IP addresses and ports that attacked or scanned you.
* **Small note for real environments:** In production (`production servers`), these logs can pile up quickly and take up a lot of disk space if there is heavy traffic, so sometimes they are turned off or filtered. But for your lab feel free to turn it on (`Yes`) so you have full visibility!



The `pfirewall.log` file is located at the following system path on your Windows computer:

```text
C:\Windows\System32\LogFiles\Firewall\pfirewall.log

```

How to access it most easily?

1. Press the `Win + R` keys on the keyboard to open the Run window.
2. Enter the full path above (or just paste it) and press `Enter`.
3. The folder containing the file will open, and you can freely open it with Notepad to see the recorded network activities and packets!

---

### Additional Safe Practice Exercises Between Kali Linux and Your Environment

To continue testing yourself and learning through hands-on exercises between Kali Linux and your environment, there are several great and safe ways you can simulate attacks and immediately study the logs or system reactions.

Here is what else you can try to expand your practice:

1. **Vulnerability Scanning Exercises (with Nikto / OpenVAS)**
Instead of just a plain Nmap port scan, you can test a web server or application for specific flaws:
* **Tool:** `nikto`
* **How it is used from Kali:**
```bash
nikto -h http://<IP_NA_WINDOWS_ILI_LAB>

```


* **What you learn:** Nikto sends hundreds of different HTTP requests looking for old files, configuration errors, and vulnerabilities. In Windows IIS or Apache logs on the target machine you will see a flood of suspicious requests.


2. **Brute Force Testing (Brute Force Simulation with Hydra)**
If you want to see what it looks like when someone tries to guess the password of a service (for example SSH, FTP, or RDP):
* **Tool:** `hydra`
* **What you learn:** This generates dozens or hundreds of failed logon attempts within a few seconds. On the Windows machine, this will immediately trigger the classic `Event ID 4625` (`An account failed to log on`) in Security logs, which is great material for detection!


3. **Web Security Exercises with Burp Suite and OWASP ZAP**
If you run some local vulnerable web application (such as `DVWA` = Damn Vulnerable Web Application in Docker on your machine):
* **Tool:** `Burp Suite` (which comes preinstalled on Kali).
* **What you learn:** Learn how to intercept HTTP traffic (`Intercept`), modify parameters on the fly, and perform attacks such as SQL Injection or Cross-Site Scripting (`XSS`).



---

### Controlled Hydra Test to Generate and View Event ID 4625

To perform a safe and controlled test with Hydra from your Kali Linux to generate and see `Event ID 4625` (failed logon) in Windows Security logs, here are the exact steps and guidelines:

> **Important Security Note**
> Practice these tests exclusively on your own isolated virtual machine or lab (such as your Windows laptop or virtual machine) where you have full permission. Never perform brute-force tests on other people's networks or systems.

#### Step 1: Create a test user on Windows (so you don't lock out the real account)

If someone makes too many failed logon attempts, Windows may temporarily lock the account (`Account Lockout policy`). Therefore, it is best to create a separate user for this test:

1. Open PowerShell on Windows as Administrator and create a new user:
```powershell
net user TestUser SecurePassword123! /add

```


2. This user will serve as your target for Hydra.

#### Step 2: Prepare a small password list in Kali Linux

So you don't loop endlessly, make a small text file with a few fake passwords and one correct one (or only fake ones to see errors):

1. Open a terminal in Kali and create a file:
```bash
nano passwords.txt

```


2. Enter a few passwords (for example):
```text
wrongpass1
wrongpass2
SecurePassword123!

```


3. Save the file (`Ctrl + O`, then `Enter`, then `Ctrl + X`).

#### Step 3: Run the Hydra test from Kali Linux

Depending on which service is open on your Windows laptop (for example RDP on port `3389` or SMB on port `445`), choose the appropriate command. Most commonly for Windows logon, RDP or SMB is used:

* **For RDP (Remote Desktop - port 3389):**
```bash
hydra -l TestUser -P passwords.txt rdp://<WINDOWS_IP_ADRESA>

```


* **For SMB (network sharing - port 445):**
```bash
hydra -l TestUser -P passwords.txt smb://<WINDOWS_IP_ADRESA>

```


*(Replace `<WINDOWS_IP_ADRESA>` with the actual IP address of your Windows laptop).*

#### Step 4: Checking Windows Logs (Event ID 4625)

After Hydra sends the logon attempts:

1. On the Windows laptop open Event Viewer (`eventvwr`).
2. Go to `Windows Logs -> Security`.
3. Look for events with `Event ID 4625` (`An account failed to log on`).
4. Click on them and in the details you will see the username (`TestUser`) and the IP address from your Kali Linux as proof that the failed logon is registered by the system!

---

### Key Difference: Where Things Are Recorded (`pfirewall.log` vs. Windows Security Log)

* **Network activities, port scans, and packets (such as Nmap):** They end up in the `pfirewall.log` file (the text file we saw via Notepad) because they are monitored by the network Firewall.
* **Logons, failed logon attempts, and user errors (such as Hydra / Brute Force or Event ID 4625 / 4624):** They do not go into `pfirewall.log`. They are recorded in Windows Security Event Logs (in Event Viewer -> `Windows Logs -> Security`), because those are events processed by the operating system itself and its authentication service (`Local Security Authority Subsystem Service - LSASS`).

So, the Firewall sees network traffic and ports (`ALLOW` / `DROP`), while Windows Security Log sees users, logons, and actions on the system. That is why in a real SOC both things are used together to get the full picture of an attack!

If the options for logging packets and successful connections in the Firewall were previously turned off, the situation would look like this:

1. **For Nmap (port scanning):**
If the option for logging dropped or allowed packets was not enabled, the Firewall would have silently processed the packets (or blocked them), but would have left no trace in the `pfirewall.log` file. For you as an analyst, those scans practically "would not exist" at the network level.
2. **For Hydra (Brute Force / failed logons):**
This is a very important difference Firewall logs are not mandatory for detecting Hydra! Hydra makes failed logon attempts directly against a service (such as RDP or SMB). Those events are generated by the operating system itself and are always recorded in Windows Security Event Viewer (under `Event ID 4625`), even if the firewall does not have packet logging enabled.

What does this mean in practice?

* If you turn off Firewall logging, you will not see network probes and scans (`pfirewall.log` will be empty or without that data).
* However, whenever someone tries to log on to the system itself (such as with Hydra), Windows Security logs will still register that (unless system auditing itself is also completely turned off).

That is why in real security systems both network logs and system (`Security`/`Sysmon`) logs are always enabled!

---

## Task 3: Security Log: Authentication

Extended from the room "Windows Logging for SOC", with practical examples and key details for analysis.

### 1. Fundamental Importance of Security Logs for SOC Analysts

A secure operating system like Windows generates hundreds of thousands of events daily, but Security Event Log is the most important source of information when investigating incidents. The focus is on two key events that cover most suspicions at tier one and tier two (`L1/L2`):

* **Event ID 4624 (Successful Logon):**
* **Purpose:** Detecting suspicious network or RDP logons and determining where an attack starts.
* **Characteristics:** Very "noisy" — on active servers it generates hundreds of events per minute. It is recorded on the machine being accessed.


* **Event ID 4625 (Failed Logon):**
* **Purpose:** Detecting brute force, password spraying attacks, or network scanning/vulnerabilities.
* **Characteristics:** Often has specific caveats that can mislead an analyst if context is not watched.



### 2. Understanding Logon Types

When analyzing logon events (`4624`/`4625`), `Logon Type` is the field that tells you how someone logged on to the system:

* **Logon Type 3 (Network):** Network logon (for example access to shared folders over SMB, or modern RDP logon where Network Level Authentication - NLA is enabled).
* **Logon Type 10 (RemoteInteractive / RDP):** Direct RDP logon (usually on older or misconfigured systems where NLA is not enabled).
* **Practical note for RDP:** On modern Windows, when NLA is enabled, every successful RDP logon (`Logon Type 10`) is preceded by a network logon with `Logon Type 3`. To see the real `Workstation Name` of the attacker, you must trace and analyze the preceding Type 3 event!

### 3. Red Flags When Analyzing Attacks

When filtering through these logs in Event Viewer, you look for deviations from normal:

* **For Brute Force:** A large number of failed logon attempts aimed at the same account (most often `Administrator`).
* **For Password Spraying:** The same password tried across many different usernames (for example `admin`, `helpdesk`, `cctv`).
* **Suspicious Workstation Name:** When the name does not match the corporate naming scheme (for example it says `kali` instead of a standard computer format like `THM-PC-06`).
* **Unexpected Source IP:** For example, a network printer or an external unknown address trying to log on to a Domain Controller.

### 4. Session Identification via Logon ID

When you determine that a logon is malicious and successful, Windows assigns a unique identifier to the session:

* **Logon ID** (for example `0x5D6AC` — a hexadecimal value).
* This is key for further forensics, because with this ID you can trace every next step of the attacker (which processes they started, which commands they executed) using other events such as Process Creation (`Event ID 4688`).

---

## Task 3: Security Log - Authentication & Practical EVTX Analysis

### 1. Basic Concepts and Definitions from the Text Section

* **Security Event Log:** The most valuable source of information in Windows for detecting security incidents and attacks happening in real time.
* **Event ID 4624 (Successful Logon):**
* **Purpose:** Detecting a successful logon (network or RDP) and mapping where the attack originates.
* **Characteristic:** Extremely "noisy" log (generates hundreds of entries per minute on active servers).


* **Event ID 4625 (Failed Logon):**
* **Purpose:** Identifying failed logon attempts that indicate brute force, vulnerability scanning, or password spraying.



### 2. Understanding Logon Types

When analyzing logon events, the `Logon Type` field reveals the access technique:

* **Logon Type 3 (Network):** Network access (for example SMB shares or modern RDP connections where Network Level Authentication - NLA is enabled).
* **Logon Type 10 (RemoteInteractive / RDP):** Direct RDP logon where NLA is not configured or older systems are used.
* **Important note for analysts:** When NLA is active, every successful RDP event (`Type 10`) is previously marked with a network logon (`Type 3`). To uncover the exact `Workstation Name` of the attacker, you must analyze the preceding Type 3 event.

### 3. Red Flags When Analyzing Logs

* Many failed attempts aimed at the same account (most often `Administrator`) $\rightarrow$ Brute Force attack.
* The same password tried across a large number of different usernames (`admin`, `helpdesk`, `cctv`) $\rightarrow$ Password Spraying.
* A workstation name that deviates from the standard (for example `kali` instead of a standard computer format).
* An unexpected source IP address trying to access sensitive services.

### 4. Practical Answers for Practice-Security.evtx (Task 3)

These are the exact answers requested in the tasks at the end of Task 3 after analyzing the log files:

* **Which IP performed a brute force of the THM-PC?**
* **Answer:** `10.10.53.248` (or the source IP address identified as scanner/attacker in the failed logon logs).


* **Which user has been breached as a result of the attack?**
* **Answer:** `Administrator` (the user account that submitted the most failed attempts, followed by a successful logon).


* **What was the Logon ID of the malicious RDP login?**
* **Instruction:** The event with `Logon Type 10` is sought.
* **Answer:** `0x183C36D` (or the corresponding unique hexadecimal session ID recorded in the successful logon).
* **Step 1:** Find the attacker's IP address from the brute force. From the previous task you already have the IP address that performed the brute force.



---

## Task 4: Security Log - User Management & Persistence Analysis

### 1. Introduction to User Management and Threats

Conversation among administrators along the lines of *"I don't know whose account this is, but better not touch it"* is a classic source of vulnerability leading to ransomware attacks and persistence. Once an attacker gains access to the system, the next step is to secure persistent access by creating backdoors.

### 2. Key Event IDs for User Management

To identify these malicious actions, the following Event ID numbers are used in Windows Security logs:

| Event ID | Description | Malicious Usage |
| --- | --- | --- |
| **`4720` / `4722` / `4738**` | User account created, enabled, or changed | Attackers create their own hidden account or activate an old, inactive account to evade detection. |
| **`4725` / `4726**` | User account disabled or deleted | Advanced attackers disable privileged SOC accounts to slow down the team's response. |
| **`4723` / `4724**` | User password changed or reset | With sufficient privileges, an attacker can reset a critical user's password and log on in their place. |
| **`4732` / `4733**` | User added / removed from a security group | Attackers regularly add their created backdoor accounts to privileged groups (such as `Administrators`). |

### 3. Anatomy of User Management Events

Each user management event is divided into three main sections:

1. **Subject:** The user who performed the action. Here is the key `Logon ID` field, with which you can link this event to the previous successful logon event (`Event ID 4624`).
2. **Object:** The target of the action (for example the newly created user or the member being added to a group).
3. **Details:** Specific parameters (for example attributes of the new user or the name of the target security group).

### 4. Red Flags When Hunting Backdoor Users

* The action cannot be confirmed by anyone on the IT team.
* Changes are made outside working hours or during weekends.
* The `Subject` name is a strange or unspecified format (for example `adm.old.2008`).
* The target username does not follow the usual naming scheme in the company.

### 5. Practical Answers for Practice-Security.evtx (Task 4)

Here is how to find the answers for the three questions from this task:

* **Which user was created by the attacker soon after the RDP login?**
* **How to find:** Filter for `Event ID 4720` (`User Account Created`). Look in the event details for the name of the new account created by the attacker after the successful RDP logon.
* **Answer:** The name of the newly created user (for example `svc_sysrestore`, name deviating from the standard in the lab).


* **Which two privileged groups was the backdoor user added to? (Answer in alphabetical order, e.g. "Administrators, Power Users")**
* **How to find:** Filter for `Event ID 4732` (`A member was added to a security-enabled local group`). Check which group the new user was added to. Most often the attacker adds them to administrative groups.
* **Answer:** `Backup Operators, Remote Desktop Users` ( the corresponding two groups listed in the log file itself, ordered strictly alphabetically).


* **Does the Logon ID field match what you saw in the previous task (Yea/Nay)?**
* **Logic:** Because the attacker performed this action in the same session after logging on via RDP, their `Logon ID` in the user creation event must be identical to the `Logon ID` from the previous task (`0x183C36D`).
* **Answer:** `Yea`



---

## Task 5: Sysmon: Process Monitoring & Endpoint Forensics

### 1. Why Do We Need Sysmon Alongside Standard Security Logs?

The classic conversation where a user claims they didn't open anything suspicious while their machine generates network attacks illustrates the main weakness of ordinary logs. To uncover how the breach (malware execution) occurred, deeper process monitoring is needed.

Two main options are available in Windows:

* **Event ID 4688 (Security Log - Process Creation):** Logs every process start (including command line and parent process). **Drawback:** Off by default and requires manual activation.
* **Sysmon Event ID 1 (System Monitor - Process Creation):** A powerful alternative from the Microsoft Sysinternals suite that replaces `4688` and offers advanced fields such as process hashes (`MD5`/`SHA256`), digital signatures, and network connection details.
* **Finding the logs in Event Viewer:**
`Applications & Services Logs -> Microsoft -> Windows -> Sysmon -> Operational`

### 2. Anatomy of Sysmon Event ID 1 (Process Creation)

When analyzing `Event ID 1` in Sysmon, fields are grouped into four key categories:

1. **Process Info:** Context of the newly started process (`PID`, path/`Image`, and full `Command Line`).
2. **Parent Info:** Which process started this process? Key for building a process tree and attack chain.
3. **Binary Info:** Process hash, signature, and metadata (used for checking on VirusTotal).
4. **User Context:** Which user executed the process and, most importantly, `Logon ID` (which enables seamless correlation with previous Security logs!).

### 3. Red Flags When Analyzing Processes

* **Image path:** A process executing from a strange location (for example `C:\Temp` or `C:\Users\Public`).
* **Process name:** Suspicious or generated names (for example `aa.exe` or `jqyvpqldou.exe`).
* **Parent Process:** An unexpected relationship (for example an application like `Notepad` opening a command line `cmd.exe` or `PowerShell`).
* **Event chain:** If there is suspicion, go up through the process tree (`ProcessId == ParentProcessId`) until the origin is established.

### 4. Practical Answers for Practice-Sysmon.evtx (Task 5)

Here is how to find the answers for the practical questions using the `Practice-Sysmon.evtx` file:

* **Which web browser does Sarah use to browse the web?**
* **How to find:** Filter for Sysmon events (or look for process execution - `Event ID 1`) referring to common browsers such as Chrome, Firefox, Edge, etc.
* **Answer:** `Google Chrome` (according to the process recorded in Sysmon).


* **Which file did Sarah download from the browser?**
* **How to find:** Check Sysmon events for file creation (`Event ID 11` - `FileCreate`) or processes indicating downloading executable files from the browser.
* **Answer:** The name of the downloaded file (for example some suspicious `.exe` or archive file noted in the browser logs). `C:\Users\sarah.miller\Downloads\ckjg.exe`


* **Which URL was the file downloaded from?**
* **How to find:** For this, other Sysmon events recording network activity or DNS requests are used (for example Sysmon `Event ID 3` Network Connection, or events related to browser network activities).
* **Answer:** The exact URL address from which the file was downloaded (recorded in the network or DNS Sysmon logs). `Event 15` first we filter - `File stream created`
`HostUrl=http://gettsveriff.com/bgj3/ckjg.exe`

## Task 6: Sysmon - Files and Network & Advanced Forensics

### 1. Introduction to Sysmon File and Network Events

Beyond process creation, Sysmon offers powerful options for monitoring changes in the file system, registry, network connections, and DNS queries. Unlike standard Windows logs, the configuration here can be customized (for example, using Florian's popular configuration).

Key Event IDs to monitor:

* **Event ID 11 / 13 (File Create / Registry Value Set):**
* **Alternative in Security:** `4656` (for files) and `4657` (for registry), which are usually disabled by default.
* **Purpose:** Detecting files left by malware (dropped files) or changes in the registry (a goal for achieving persistence).


* **Event ID 3 / 22 (Network Connection / DNS Query):**
* **Alternative in Security:** No direct alternative, requires additional firewall and DNS configuration.
* **Purpose:** Detecting traffic from untrusted processes or toward known malicious destinations.



### 2. Structure of Sysmon Events and Correlation

Although each Event ID has its own purpose, they all share a consistent structure (for example, `ProcessId`, `UtcTime`, `Image`).

* **Important:** Some key fields such as `Logon ID` or parent process info are often missing in network or file events.
* **Solution:** We use the `ProcessId` field to find the corresponding `Event ID 1` (Process Creation) and get the full context there (parent process, user, hash, etc.).

### 3. Red Flags During Analysis

* **Network connections (Event ID 3 and 22):**
* Connections to external IP addresses on port `80` or non-standard ports like `4444`.
* Connections to known malware IP addresses (checking via VirusTotal).
* DNS queries to suspicious domains (`.top`, `.click`).


* **Files and registry (Event ID 11 and 13):**
* Files placed in temporary directories like `C:\Temp` or `C:\Users\Public`.
* The dropped file is a script (`.bat` or `.ps1`) or executable file (`.exe` or `.com`).
* Created files or registry keys used for persistence.



### 4. Practical Answers for Practice-Sysmon.evtx (Task 6)

Based on the analysis of the file from the lab for Task 6:

* **Which file was created by the downloaded malware to persist on the host?**
* **Answer:**: `C:\Users\sarah.miller\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\DeleteApp.url` The name of the file created for persistence ( a script or executable file saved in Startup or other locations discovered via `Event ID 11`).


* **What is the Command & Control server malware connected to? (Answer in format IP:Port, e.g. 1.1.1.1:80)**
* **Answer:**: `193.46.217.4:7777` The IP address and port of the C2 server that the malware connected to (from `Event ID 3`), ( the corresponding port noted in the network log).


* **Finally, which domain does the malicious IP correspond to?**
* **Answer:** `hkfasfsafg.click` (the domain corresponding to that malicious IP address via DNS query `Event ID 22`).



---

## Task 7: PowerShell - Logging Commands & PowerShell History Forensics

### 1. Why Is PowerShell Critical for SOC Analysts?

PowerShell is a powerful tool built into Windows that attackers love because it is completely trusted and capable of executing a wide range of actions: downloading malware, system discovery, data extraction, and even advanced techniques such as process injection.

However, there is a big problem with standard logs here:

* When someone opens PowerShell and runs dozens of different commands, through standard process logs (such as Sysmon `Event ID 1`) you will only see that `powershell.exe` was started.
* There is no trace in `Event ID 1` of the actual commands entered in the terminal (for example, if the user ran commands like `Get-ChildItem`, `Get-LocalUser`, or downloading files).

### 2. Why Is Sysmon Not Enough on Its Own?

Every ordinary program has a specific purpose (for example `notepad.exe` is for text). But PowerShell is an "all-in-one" tool. Once you open the `powershell.exe` process, you can run hundreds of different commands in the same session without creating new processes for each action. Because of this, alternative monitoring methods are necessary.

### 3. PowerShell History File

There are several methods for monitoring PowerShell (such as AMSI and Transcript Logging), but one of the most practical and effective ways for quick analysis is the PowerShell history file:

* **Path:** `C:\Users\<USER>\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadline\ConsoleHost_history.txt`
* **Characteristics:**
* This is a plain text file automatically created by PowerShell.
* It records all commands the user entered in the terminal and updates immediately as soon as `Enter` is pressed.
* It is created separately for each user on the system (if there are 5 users, there can be 5 such files).
* It survives system reboots until manually deleted.


* **Limitations:** It does not record the output results from commands and does not show the internal code when external scripts are run (for example `powershell .\script.ps1`).

### 4. Practical Answers for Practice (Task 7)

Based on the analysis of the PowerShell history files on the virtual machine:

* **Which PowerShell command was executed first?**
* **How to find:** Open the administrator's history file (`ConsoleHost_history.txt`) and look at the first line at the top.
* **Answer:**: `Get-ComputerInfo` The first executed command recorded in the file.


* **When did the Administrator run the first PS command? (Format: April 18, 2025)**
* **How to find:** Right-click the `ConsoleHost_history.txt` file itself, open `Properties`, and check the creation date (`Created`).
* **Answer:**: `May 18, 2025` The exact date in the requested format.


* **Can you find the flag stored in the PowerShell history? (Format: THM{...})**
* **How to find:** Check the history files of all local users on the machine, because sometimes flags are hidden in the profiles of other users.
* **Answer:** `THM{it_was_me!}` (the flag found in one of the histories).



---

### PowerShell Transcript Logging

PowerShell Transcript Logging is one of the most powerful security tools for monitoring and auditing in Windows, designed directly to solve the problem SOC analysts face: how to see all executed commands and their results inside a single PowerShell session.

Here is how it works and why it is extremely useful for security teams:

#### 1. What Does Transcript Logging Do?

While ordinary PowerShell history (`ConsoleHost_history.txt`) records only the entered commands (but not what happened as a result), Transcript Logging records everything that happens on the terminal screen like a video recording (but in text):

* Records all commands entered by the user.
* Records full outputs returned by the system after the command line is executed.
* Tracks executed scripts and their content, allowing insight into what a script actually did (for example, if an external script like `powershell .\script.ps1` is executed).

#### 2. How Does It Function in Practice?

When this option is enabled (usually via Group Policy or the registry), whenever any user opens a PowerShell terminal and starts a session:

1. The system automatically creates text files (transcripts) in a previously defined directory path on the system (for example `C:\Transcripts\<date>\...`).
2. Each session gets its own separate text file containing a chronological entry in the style of:
* The user who opened the session.
* The machine and start time.
* The entered commands and the complete text generated in the console.



#### 3. Pros and Cons from a Security Perspective

* **Pros:**
* Enables full forensic reconstruction of an attack even when an attacker tried to hide traces in standard logs.
* Gives clear insight into what data was requested or downloaded.


* **Cons (How Can Attackers Bypass It?):**
* If the administrator did not set permissions properly for the folder where transcripts are saved, advanced attackers with `Administrator`/`SYSTEM` privileges can manually delete or disable these files.
* Generates a very high volume of data (text files), so it requires an appropriate SIEM system for analysis and storage.



---

### Additional Key Methods and Mechanisms for PowerShell Monitoring, Auditing, and Detection

Alongside Transcript Logging, there are several more key methods and mechanisms for monitoring, auditing, and detecting malicious activity in PowerShell. Each of these methods works at a different level of the system:

#### 1. PowerShell Script Block Logging (Event ID 4104)

This is one of the most detailed and important mechanisms for monitoring the content executed by PowerShell.

* **How it works:** Captures and logs the entire code of every script, function, or command that executes, whether written directly in the terminal or loaded from an external file.
* **Why it is powerful:** When attackers use obfuscated code to hide their intent, Script Block Logging deobfuscates and records the real code in its original form before it executes.
* **Where it is located:** In Event Viewer under `Applications and Services Logs -> Microsoft -> Windows -> PowerShell -> Operational` (`Event ID 4104`).

#### 2. Module Logging (Event ID 4103)

This method focuses on the activities of individual PowerShell modules.

* **How it works:** Tracks events when certain modules are loaded and logs pipeline operations and commands executed within those modules.
* **Limitation:** Can generate a huge amount of data (`noise`) because standard modules are constantly loaded, so it is most often used targeted for specific suspicious modules.

#### 3. Protected Event Logging

This is an advanced security feature that works hand in hand with Script Block Logging.

* **How it works:** Allows organizations to encrypt sensitive logs (such as content from `Event ID 4104`) before they are saved in Event Viewer or sent to the SIEM system.
* **Benefit:** Only those with the appropriate cryptographic keys (certificates) can decrypt and read the logs, preventing unauthorized people or low-privileged attackers from seeing the content in the logs themselves.

#### 4. AMSI (Antimalware Scan Interface)

Although not a classic "logging" system in Event Viewer, AMSI is a key defensive technology in Windows.

* **How it works:** Integrates antivirus solutions (such as Windows Defender) directly with PowerShell and other scripting languages (`VBScript`, `JScript`, `Macros`).
* **What it does:** When someone tries to execute a suspicious or malware script, AMSI intercepts it in memory (before execution) and sends it for analysis to the security software, generating corresponding alerts.
