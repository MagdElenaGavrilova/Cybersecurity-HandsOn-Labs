# Windows Threat Detection 3

Learn how threat actors manage to maintain access to the breached Windows hosts.

## Task 1: Introduction

### 🎯 1. Introduction: What If Attackers Want to Stay and Expand Control?

What if attackers are not satisfied with just breaching the host, but aim to stay, establish control, and use the system as a starting point (`starting point`) for future operations?

This room completes your journey for threat detection on Windows and explores how a single compromised host can become part of a larger attack, focusing on three MITRE tactics:

* **Command and Control (C2)** (command and control),
* **Persistence** (persistence / maintaining access), and
* **Impact** (impact / final strike on the system or data).

### 🎓 2. Learning Objectives

Throughout this room you will master the following key skills:

* Recalling the concept of Command and Control (C2).
* *Command and Control:* `(the operator-side infrastructure and implant code that let an attacker control compromised hosts over a network after initial access.)`


* Learning why and how attackers maintain control over their victims.
* Using Windows event logs to detect different persistence methods (`persistence methods`).
* Seeing how the learned techniques function in a practical lab environment (`hands-on environment`).

### 📋 3. Prerequisites

Before diving deeper, you are expected to have the following foundations:

* Recalling the basics of MITRE tactics and Windows logs.
* Having completed the rooms **Windows Threat Detection 1** and **Windows Threat Detection 2**.
* Being ready to dive deeper into the final phases of attacks on Windows.

### 💻 4. Lab Access

Before continuing further, start the lab machine by clicking the `Start Lab Machine` button:

* The `VM` machine will open in split view and will need about 2 minutes to load completely.
* If the `VM` machine is not visible, you can click the `Show Split View` button at the top of the page.
* To successfully complete the room, you need to set up your virtual environment (`Set up your virtual environment`), start the lab machine, and make sure you have the necessary tools and access for the challenges that follow.
* The current status in the text is shown as `Lab machine Status: Off` before starting.

#### Credentials and Alternative RDP Access

Alternatively, you can access the `VM` machine from your own machine connected to VPN with the following details:

* **Username:** `Administrator`
* **Password:** `Secure!`
* **IP address:** `MACHINE_IP` (appears once the machine is started)
* **Connection via:** `RDP`

---

### 🛠️ 6. How to Set Yourself Up for the Final Room (SOC, Red Team, and DFIR)

* **Useful PowerShell command to check basic log sources once the VM boots up:**
```powershell
Get-WinEvent -ListLog * | Where-Object { $_.LogName -match "Security|System|Sysmon|PowerShell|TaskScheduler" } | Select-Object LogName, IsEnabled, RecordCount | Format-Table -AutoSize

```


*(Verification: the command displays the Security, System, Sysmon, PowerShell, and TaskScheduler logs on the VM machine so you know which channels are active right at the start.)*
* **SOC / Blue Team perspective:** In later phases of an attack, the attacker no longer just *"looks"* or *"collects"*, but wants reliable communication (`C2`), survival after a reboot or new session (`Persistence`), and at the end may also cause a severe disruption or damage (`Impact`). For Blue Team, early detection of persistence mechanisms and unusual C2 communication is key for completely cleaning the system.
* **Red Team / Pentester perspective:** During simulated tests (with permission), maintaining a stable C2 channel and verifying persistence mechanisms allow testing the long-term resilience of the organization, while the `Impact` phase is simulated only within strictly controlled and agreed boundaries.
* **DFIR perspective:** In forensic analysis, if you miss the persistence mechanism (such as a scheduled task, service, run key, or other auto-start), the attacker can easily return even after you isolate the initial process that is why all persistent points of reactivation are always searched for.

---

## Task 2: Command and Control

### 🎯 1. Command and Control (C2)

You have already learned that USB worms and phishing attachments can *"infect"* a machine. But how exactly do they do that? How do threat actors (`threat actors`) send commands and retain control over the victim's host? This task sheds light on this question and explores the **Command and Control (C2)** tactic of MITRE.

### 🖥️ 2. Attacks Without C2

In some cases C2 is not needed at all. For example, attackers can type their commands directly in the RDP session after an RDP breach.

Because this method becomes unavailable as soon as RDP is closed or secured (`secured`), most attackers still choose right after the breach to set up C2. In the example from the text, an attacker is shown breaching a server via RDP, accessing as a normal user, and using GUI tools like `Computer Management` to view system information and continue the attack.

### 🕸️ 3. Simplest C2

For other Initial Access methods, attackers cannot simply use RDP every time they need to execute a command, so they need a process that `connects back` to the attackers and waits for their commands 24/7.

* **Simplest case:** The phishing attachment is that exact process and establishes the Command and Control channel (as in the example with `CobaltStrike C2`).
* **More advanced case:** The attachment will not connect back right away, but will download an additional C2 malware, hide it in a folder like `C:\Temp`, and start it as a new stealthy (`stealthy`) process. This method is useful to continue the attack even if the victim decides to delete the original attachment — such an approach is seen in newer ransomware cases and during the **APT29** phishing campaign.

In the example from the text, an attacker is shown breaching a laptop via a phishing attachment and starting a C2 malware that connects back, enabling remote control over the system.

### 📂 4. Lab File and Guidelines for Questions in Task 2

For this task, access the turned-on VM machine and uncover the C2 setup using the Sysmon logs at the path:
`C:\Users\Administrator\Desktop\Practice\Task 2\Sysmon.evtx`
*(You can open `Sysmon.evtx` directly in Event Viewer via `Open Saved Log...` or analyze it via PowerShell with `Get-WinEvent -Path`.)*

1. **Which suspicious archive did the user download?**
* **Answer:** `URGENT!.zip`

<img width="1258" height="809" alt="download zip " src="https://github.com/user-attachments/assets/7d40ee91-01e9-4010-9bcb-8fc8b73ce5c3" />

---

2. **Where did the attackers hide the C2 malware file?**
* Check the Sysmon `Event ID 11` (`FileCreate`) and `Event ID 1` (`Process Create`) events to find the full path to the hidden C2 malware file matching the given pattern of letters/dots. Review the logs gradually after the zip file is downloaded (`postepeno gi razgleduvaj logovite odkako e simnat zip fajlot.`).
* **Answer:** `C:\Users\Administrator\AppData\Roaming\update.exe`

<img width="1274" height="811" alt="c2 malware hidden " src="https://github.com/user-attachments/assets/9f55ca03-90f7-4066-a5b8-cc4b7e91b851" />

---

3. **What is the domain of the Command and Control server?**
* Look for Sysmon `Event ID 22` (`DNS query`) and `Event ID 3` (`Network connection`) events associated with the C2 process to extract the full domain name of the C2 server.
* **Answer:** `route.m365officesync.workers.dev`

<img width="1271" height="827" alt="dns url " src="https://github.com/user-attachments/assets/ce4b348c-3e6d-4ea9-aed1-85bd6a7e432b" />

---

### 🛠️ 5. PowerShell Analysis of Sysmon.evtx and Notes (SOC, Red Team, and DFIR)

* **Useful PowerShell command to search the saved `Sysmon.evtx` for created files, processes, DNS queries, and network connections:**
```powershell
$evtx = "C:\Users\Administrator\Desktop\Practice\Task 2\Sysmon.evtx"
Get-WinEvent -Path $evtx | Where-Object { $_.Id -in 1,3,11,22 } | ForEach-Object {
  $xml = [xml]$_.ToXml()
  $data = @{}
  foreach ($d in $xml.Event.EventData.Data) { $data[$d.Name] = $d.'#text' }
  [PSCustomObject]@{
    Time            = $_.TimeCreated
    EventID         = $_.Id
    Image           = $data['Image']
    TargetFilename  = $data['TargetFilename']
    CommandLine     = $data['CommandLine']
    QueryName       = $data['QueryName']
    DestinationHost = $data['DestinationHostname']
    DestinationIp   = $data['DestinationIp']
  }
} | Format-Table -AutoSize

```


*(Verification: the command reads events `1` (`Process Create`), `3` (`NetworkConnect`), `11` (`FileCreate`), and `22` (`DnsQuery`) from `Sysmon.evtx` and displays the key fields for quick correlation.)*
* **SOC / Blue Team perspective:** When analyzing C2 in logs, pay special attention to processes starting from atypical directories (such as `AppData`, `Temp`, `Users\Public`) and immediately making DNS or outbound `TCP`/`HTTP`/`HTTPS` connections to new or rarely used domains, especially when there is a link with a previously downloaded archive or phishing attachment.
* **Red Team / Pentester perspective:** In approved engagements, separating the initial dropper/attachment from the persistent C2 implant hidden on disk helps maintain access even if the first file is removed but every write of a new binary file on disk and every new C2 connection leaves Sysmon traces that a good SOC can connect.
* **DFIR perspective:** In forensic reconstruction, the key chain for a C2 incident is: downloaded archive/attachment → created/hidden C2 binary file on disk → process with its `ProcessId`/`ParentProcessId` → DNS query and network connection to the C2 domain.

---

## Task 3: Persistence Overview

### 📌 1. What Is Persistence?

Infections with data-stealing software (`data stealers`) usually have a very short lifespan: they breach the victim, collect the data, exfiltrate it, and shut down — all within a few minutes.

However, for most other attacks, maintaining access to the victim for days or even months after Initial Access is vital. The tactic for maintaining reliable, long-term access to the target that can survive system reboots (`reboots`) and password changes is called **Persistence**.

### 🚪 2. Persisting via RDP

Many intrusions on Windows happen due to an exposed service: RDP with a weak password, a vulnerable mail server, or a misconfigured web application.

In such scenarios, attackers can repeatedly access the machine via the same exposed service until the vulnerability is remediated. However, attackers often immediately implement an additional persistence method, for example:

* creating an additional hidden vulnerability in the breached service (for example, a backdoor or web shell);
> Adversaries may backdoor web servers with web shells to establish persistent access to systems. A Web shell is a Web script that is placed on an openly accessible Web server to allow an adversary to access the Web server as a gateway into a network.


* creating a new user (`T1136`), making them an administrator (`T1098`), and using them for further logons via RDP.

### 🛠️ 3. User Management in Windows (GUI & CLI)

To manage users on Windows there are two basic options:

1. **Graphical tool (`GUI`):** Searching for `Computer Management` or starting `lusrmgr.msc`.
2. **Command line (`CLI - CMD & PowerShell`):**
```dos
# 1. Two methods for creating the user "mr.backd00r"
CMD C:\> net user "mr.backd00r" "p@ssw0rd!" /add
PS  C:\> New-LocalUser "mr.backd00r" -Password [...]

# 2. Two methods for adding the user to the Administrators groups
CMD C:\> net localgroup Administrators "mr.backd00r" /add
PS  C:\> Add-LocalGroupMember "Administrators" -Member "mr.backd00r"

```



### 🔍 4. Detecting Backdoor Users and Security Event IDs

Every user creation event is logged as Security `Event ID 4720`. Because attackers can be creative with account names, you shouldn't rely only on searching for obvious names like `"hacker"`, but rather investigate:

1. Who created the account? Can that person confirm the creation?
2. What is the source IP address and logon time of the creator? Is that expected?
3. What other suspicious events can be seen in the creator's session?

#### Making Users Privileged

A new ordinary user by itself doesn't give the attacker much, because standard user permissions do not allow remote RDP logons or administrative privileges. To overcome this, attackers add the backdoor account to a privileged group an event tracked with Security `Event ID 4732`. Most commonly exploited groups are `Administrators` and `Remote Desktop Users`.

#### Resetting Passwords

In more advanced cases, attackers can simply reset the password of an old or inactive user account and use that one instead of creating a new one. This is detected with Security `Event ID 4724`.

### 📂 5. Lab File and Guidelines for Questions in Task 3

For this task, access the VM machine and analyze the file with Security logs:
`C:\Users\Administrator\Desktop\Practice\Task 3\Security.evtx`
*(Open `Security.evtx` in Event Viewer via `Open Saved Log...` or use PowerShell for quick searching.)*

1. **How many times did the threat actor fail to log in to the Administrator?**
* Search Security `Event ID 4625` (`An account failed to log on`) where `TargetUserName` is `Administrator`. On the right side with `Filter Current Log` you filter `Event ID 4625` (`Od desna strana so Filter Current Log filtrirash Event ID 4625.`). Count how many times this event appears select them all and you will see how many events there are (`selektiraj gi site i ke vides kolku nastani se.`).
* **Answer:** `6`

<img width="1105" height="824" alt="6 failed admin login" src="https://github.com/user-attachments/assets/9e747bb6-eb1f-4025-a880-1ff2a2ea33f4" />

---

2. **After the successful login, which backdoor user did the attacker create?**
* Search Security `Event ID 4720` (`A user account was created`) that occurred right after the successful logon (Security `Event ID 4624`). Read the name of the newly created backdoor user. You can also via `Filter Log` with filtering `Event ID 4720` (`moze i preku filetr log so filtriranje na Event ID 4720`).
* **Answer:** `support`

<img width="1114" height="831" alt="4720 new user created " src="https://github.com/user-attachments/assets/2df57901-b44e-40a0-90bf-9ff28cac0f87" />

---

3. **Which privileged group was the backdoor user added to?**
* Search Security `Event ID 4732` (`A member was added to a security-enabled local group`) to see which privileged local group (for example `Administrators` or `Remote Desktop Users`) the backdoor user is added to.
* **Answer:** `Administrators`

<img width="1120" height="821" alt="4732 Administrators group " src="https://github.com/user-attachments/assets/7eb14610-c17f-413c-b7fa-eca546797d1c" />

---

### 🛠️ 6. PowerShell Analysis of Security.evtx and Notes (SOC, Red Team, and DFIR)

* **Useful PowerShell script for automatic analysis of all four events in `Security.evtx`:**
```powershell
$evtx = "C:\Users\Administrator\Desktop\Practice\Task 3\Security.evtx"

# 1. Failed logins for Administrator (Event ID 4625)
$failedLogins = Get-WinEvent -Path $evtx | Where-Object { $_.Id -eq 4625 } | ForEach-Object {
    $xml = [xml]$_.ToXml()
    $data = @{}
    foreach ($d in $xml.Event.EventData.Data) { $data[$d.Name] = $d.'#text' }
    if ($data['TargetUserName'] -eq 'Administrator') { $data }
}
Write-Host "Failed Administrator Logins Count: $($failedLogins.Count)"

# 2. User creation (Event ID 4720) and adding to groups (Event ID 4732)
Get-WinEvent -Path $evtx | Where-Object { $_.Id -in 4720, 4732, 4724 } | ForEach-Object {
    $xml = [xml]$_.ToXml()
    $data = @{}
    foreach ($d in $xml.Event.EventData.Data) { $data[$d.Name] = $d.'#text' }
    [PSCustomObject]@{
        Time         = $_.TimeCreated
        EventID      = $_.Id
        TargetUser   = $data['TargetUserName']
        MemberName   = $data['MemberName']
        GroupName    = $data['TargetUserName'] # For 4732 TargetUserName is the group name
        SubjectUser  = $data['SubjectUserName']
    }
} | Format-Table -AutoSize

```


*(Verification: the script counts the exact number of failed logins for `Administrator` and extracts all records for user creation `4720`, adding to groups `4732`, and password resets `4724`.)*
* **SOC / Blue Team perspective:** When monitoring accounts in SOC, correlate a successful logon event from an external/unusual IP with subsequent `Event ID 4720` (user created) and `Event ID 4732` (administrative/RDP privileges granted). Any account creation outside working hours or by a non-administrative process is a high-priority alert.
* **Red Team / Pentester perspective:** In simulated exercises (with permission), creating new users via `net user` is noisy and immediately triggers SIEM rules for Security logs so alternative techniques for maintaining access are tested, while this exercise is great for seeing how quickly traditional backdoor accounts are detected.
* **DFIR perspective:** During investigations for RDP compromise, always look for the chronology: `Brute Force (4625) → Successful Logon (4624) → User Creation (4720) → Group Membership Change (4732)`. This sequence precisely defines the moment when the attacker managed to enter and set up their own access.

---

## Task 4: Persistence: Tasks and Services

### 🔄 1. Malware Persistence

Persistence via a backdoor user account works well if you can log on remotely via RDP, but if the attack started via a phishing attack or USB infection, that is not an option.

In such scenarios, threat actors (`threat actors`) need an actively executable malware that maintains the connection with their C2 server even after a system reboot (`system reboot`).

### 🛠️ 2. Services and Tasks

Unfortunately for defenders, there are literally a hundred or more persistence methods on a Windows machine. As a SOC L1 or L2 analyst you don't need to know all of them, but we start with the two most common methods:

| Persistence Method | Attack Example | Logging with Event ID |
| --- | --- | --- |
| **Create a Windows Service** (Executes after OS boot) | `sc create "BadService" binpath= "C:\malware.exe" start= auto` | Starting `sc.exe`: `Sysmon / 1`<br>

<br>Creating service: `Security / 4697` |
| **Create a Scheduled Task** (Executes after OS boot) | `schtasks /create /tn "BadTask" /tr "C:\malware.exe" /sc onstart /ru System` | Starting `schtasks.exe`: `Sysmon / 1`<br>

<br>Creating task: `Security / 4698` |

### 🛡️ 3. Detecting Services

Many critical Windows components, such as `DNS client` or `Security Center`, are services. You can review services by starting `services.msc` or searching for `"Services"`, but to create or modify a service you need administrative privileges and the `sc.exe` command.

Attackers can create their own malicious services that will start the specified program at system boot and do so very often (as described in MITRE examples). In logs, you can detect malicious services in three ways:

1. Detect starting the `sc.exe create` command via Sysmon `Event ID 1`.
2. Detect service creation via Security `Event ID 4697` or System `Event ID 7045`.
3. Detect suspicious processes whose parent process (`parent process`) is `services.exe`.

### ⏰ 4. Detecting Tasks

Scheduled tasks (`Scheduled tasks`) are another Windows functionality used intensively by both the operating system and third-party applications (for example, for checking updates or making a backup every hour). From the GUI you can manage tasks by starting `taskschd.msc` or searching for `"Task Scheduler"`. From the command line you can use the `schtasks.exe` command.

Unlike services, scheduled tasks are very easy to configure and hide, which is why they are the most common persistence method among attackers (such as in **APT28** and **APT41** attacks). Similar to services, you can detect scheduled tasks in three ways:

1. Detect starting the `schtasks.exe /create` command via Sysmon `Event ID 1`.
2. Detect and analyze scheduled task creation events via Security `Event ID 4698`.
3. Detect suspicious processes whose parent process is `svchost.exe [...] -s Schedule`.

### 📂 5. Lab Path and Guidelines for Questions in Task 4

Scenario from the task: Attackers left two backdoors (`two backdoors`) and rebooted the system. Can you discover them all using Security and Sysmon logs in:
`C:\Users\Administrator\Desktop\Practice\Task 4\`

1. **Which Windows service was created to persist the Nessie malware?**
* Look for service creation events (Security `Event ID 4697`, System `Event ID 7045`, or Sysmon `Event ID 1` with `sc.exe` / path to Nessie malware) in the logs from `C:\Users\Administrator\Desktop\Practice\Task 4\` and extract the name of the created Windows service.
* **Answer:** `Data Protection Service`

<img width="1126" height="826" alt="data protection service " src="https://github.com/user-attachments/assets/3a46297c-629b-489f-962e-ed1f43226480" />

---

2. **Which scheduled task was created to persist the Troy malware?**
* Search scheduled task creation events (Security `Event ID 4698` or Sysmon `Event ID 1` with `schtasks.exe` / path related to Troy malware) and find the name of the scheduled task (`scheduled task`).
* **Answer:** `AmazonSync`

<img width="1122" height="832" alt="amazonSync" src="https://github.com/user-attachments/assets/4ae816d2-1e8f-4f5e-af41-219d750e1861" />

---

3. **What flag do you get after finding and running the Troy malware?**
* Once you see the path to the Troy malware binary file from the logs/task, find it on the system and execute it in the lab to get the flag.
* You open the file in the task 4 folder Sysmon (After Reboot) (`Go otvarash fajlot vo papkata task 4 Sysmon (After Reboot)`).
* You go with the `Find` tool on the right side, write `troy`, click until you find `ParentCommandLine` (`Go in right side Find tool write troy click and search in ParnetCommandLine`).
* **Answer:** `THM{c2_is_on_schedule!}`
* We copy `ParentCommandLine` and get the flag! (`go kopirame ParnetCommandLine i go dobivame flagot !`)

<img width="1126" height="829" alt="final flag try parent" src="https://github.com/user-attachments/assets/fb171531-cefb-494d-ae7a-34da9fa39e03" />

---

<img width="1131" height="825" alt="finito try flag " src="https://github.com/user-attachments/assets/25d3031d-52c1-44e6-9d48-60450bf08eac" />

---

### 🛠️ 6. PowerShell Analysis of Logs for Task 4 and Notes (SOC, Red Team, and DFIR)

* **Useful PowerShell script to review `.evtx` logs in `C:\Users\Administrator\Desktop\Practice\Task 4` for services, tasks, and processes:**
```powershell
$task4Path = "C:\Users\Administrator\Desktop\Practice\Task 4"
Get-ChildItem -Path $task4Path -Filter "*.evtx" | ForEach-Object {
    Write-Host "=== Log File: $($_.Name) ===" -ForegroundColor Cyan
    Get-WinEvent -Path $_.FullName -ErrorAction SilentlyContinue |
        Where-Object { $_.Id -in 1, 4697, 4698, 7045 } |
        ForEach-Object {
            [PSCustomObject]@{
                LogFile = $_.LogName
                Time    = $_.TimeCreated
                EventID = $_.Id
                Message = ($_.Message -replace '\s+', ' ').Substring(0, [Math]::Min(280, ($_.Message -replace '\s+', ' ').Length))
            }
        } | Format-Table -AutoSize
}

```


*(Verification: the script iterates through all `.evtx` files in Task 4 and extracts events `1` (`Sysmon Process Create`), `4697` (`Security Service Installed`), `4698` (`Security Scheduled Task Created`), and `7045` (`System Service Installed`) with a shortened preview of the message for quickly finding Nessie and Troy.)*
* **SOC / Blue Team perspective:** In a real SOC shift, an individual service or scheduled task can look harmless if it has an *"innocent"* name (for example, something resembling an update or system tool), so always check the executable path (`ImagePath` / `Task To Run`), execution user/context (`SYSTEM` vs. standard user), and parent process (`services.exe` for services, `svchost.exe -k netsvcs` / `Schedule` for tasks).
* **Red Team / Pentester perspective:** In approved tests, Scheduled Tasks are often preferred over Services due to flexibility in triggers (`onstart`, `logon`, time interval) and the ability to configure different contexts, but Security `Event ID 4698` and Sysmon `Event ID 1` easily catch them if detection policies are not watched.
* **DFIR perspective:** When an attacker rebooted a system after setting up persistence, reviewing `Event ID 4697` / `7045` and `Event ID 4698` together with Sysmon `Event ID 1` immediately after the reboot shows which payloads automatically activated and when exactly their post-reboot activity began.

## Task 5: Persistence: Run Keys and Startup

### 👤 1. Why Run Keys and Startup? (Per-User Persistence)

Services (`Services`) and scheduled tasks (`Scheduled Tasks`) usually start at system boot (`system boot`) and require administrative privileges to configure. But what if a program needs to start only when a specific user logs on?

For such cases, Windows offers several per-user persistence methods that are actively used by both legitimate tools and malware:

| Persistence Method | Attack Example | Logging with Event ID |
| --- | --- | --- |
| **Add malware to Startup Folder** (Executes upon user logon) | `copy C:\malware.exe "%AppData%\Microsoft\Windows\Start Menu\Programs\Startup\malware.exe"` | New item in Startup: `Sysmon Event ID 11` |
| **Add malware to "Run" keys** (Executes upon user logon) | `reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Run" /v BadKey /t REG_SZ /d "C:\malware.exe"` | New value in Registry: `Sysmon Event ID 13` |

### 📂 2. Detecting the Startup Folder

The Startup folder was designed as an easy way for users with less experience to configure programs to start upon logon. You simply open the Startup folder, move the program or shortcut (`shortcut`) there, and it automatically starts during future logons.

The paths to the Startup folder are:

* **For current user:** `C:\Users\<USER>\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\`
* **For all users:** `C:\ProgramData\Microsoft\Windows\Start Menu\Programs\StartUp`

The Startup folder is not a common choice for legitimate programs, so it is usually empty. However, attackers often place their malware there (for example **Lumma Stealer**), and you can detect it by monitoring file creation events (`Sysmon Event ID 11`) in the Startup folder.

> **Important note from the text:** Programs started via Startup will have parent process `explorer.exe`, so it can be harder to distinguish them from legitimate user activity or the attacks you studied in **Windows Threat Detection 1**.

### 🗝️ 3. Detecting Run Keys

Persistence via Run keys is very similar to the Startup folder — they even share the same MITRE technique! The only major difference is the way entries are added: instead of just copying the program into the Startup folder, a new value is created in the Run branch of the Windows Registry and the path to the program is placed there:

* **For current user:** `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run`
* **For all users:** `HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Run`

To review Run entries, you can run `regedit.exe` or search for Registry Editor and navigate to the above path. To detect the malicious entry from the logs, monitor Registry modification events (`Sysmon Event ID 13`) that affect the Run keys.

### 🧪 4. Lab Path and Guidelines for Questions in Task 5

Use all the tools you know to discover the newly learned backdoors in:
`C:\Users\Administrator\Desktop\Practice\Task 5\`

1. **What is the parent process image of the "Odin" malware?**
* Check the Sysmon logs (for example `Event ID 1` for Process Create, `Event ID 11` for file creation in Startup, or `Event ID 13` for Run key) to find the process associated with the Odin malware and look at the `ParentImage` field (the full path to the parent process matching the given format).
* **Answer:** `C:\Windows\explorer.exe`

<img width="1140" height="868" alt="parent image " src="https://github.com/user-attachments/assets/ab2941db-f344-4ebf-a14a-d167572a53f8" />

---

2. **What is the last line that the "Odin" malware outputs?**
* Find the binary file or output of the Odin malware in the lab and run it to see the printout the last line of its output matches the given word pattern. Open the path `C:\Users\Administrator\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup` and there you have the Odin malware; you can read it via right-click through Notepad or by clicking on the malware (`Otvori ja patekata C:\Users\Administrator\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup i tamu go imas Odin malwerot mozes preku desen klik preku notepad da go procitas ili preku klikanje na malwerot.`).
* **Answer:** `Done doing bad stuff!`

<img width="1064" height="754" alt="output done doing bad staff" src="https://github.com/user-attachments/assets/1d27b129-cc37-4a5b-95ac-ecc1c8ef57e2" />

---

3. **What flag do you get after finding and running the "Kitten" malware?**
* Find the path to the Kitten malware (via the Startup folder, Run Registry keys with `Event ID 11` / `13`, or the logs in Task 5), run it in the VM machine, and write down the obtained flag in format `THM{...}`.
* Copy `Computer\HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run` and you will see Basket (`Kopiraj go Computer\HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run i ke go vidis Basket`).
* After we saw where it is located, we open to find `kitten.exe` (`Otkakto vidovme kade e esmesten lokaciski otvarame da go najdeme kitten.exe`).
* `C:\Users\Public\`
* You open `kitten.exe` and write the answer `Basket` (`Go otvaras kitten.exe i go pisuvas odgovorot Basket`).
* **Answer:** `THM{persisting_in_basket!}`

<img width="1115" height="823" alt="basket final" src="https://github.com/user-attachments/assets/1765f0fb-b63e-4597-92a2-d8135331ad25" />

---

* **Flag:** `THM{persisting_in_basket!}`


<img width="1125" height="803" alt="flag kitten" src="https://github.com/user-attachments/assets/9384a02f-4978-4568-a895-a47a40bb5399" />

---

### 🛠️ 5. PowerShell Check for Startup, Run Keys, and Sysmon Logs (SOC, Red Team, and DFIR)

* **Useful PowerShell script to check Startup folders, Run Registry keys, and Sysmon logs (`Event ID 1`, `11`, `13`) in Task 5:**
```powershell
# 1. Checking Startup folders
Get-ChildItem "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup", "C:\ProgramData\Microsoft\Windows\Start Menu\Programs\StartUp" -Force -ErrorAction SilentlyContinue |
  Select-Object FullName, Length, LastWriteTime

# 2. Checking Run Registry keys
Get-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run", "HKLM:\Software\Microsoft\Windows\CurrentVersion\Run" -ErrorAction SilentlyContinue

# 3. Reviewing .evtx logs in Task 5 (Event ID 1, 11, 13)
Get-ChildItem "C:\Users\Administrator\Desktop\Practice\Task 5\*.evtx" -ErrorAction SilentlyContinue | ForEach-Object {
  Get-WinEvent -Path $_.FullName -ErrorAction SilentlyContinue | Where-Object { $_.Id -in 1, 11, 13 } | ForEach-Object {
    $xml = [xml]$_.ToXml()
    $data = @{}
    foreach ($d in $xml.Event.EventData.Data) { $data[$d.Name] = $d.'#text' }
    [PSCustomObject]@{
      LogFile        = $_.Name
      Time           = $_.TimeCreated
      EventID        = $_.Id
      Image          = $data['Image']
      ParentImage    = $data['ParentImage']
      TargetFilename = $data['TargetFilename']
      TargetObject   = $data['TargetObject']
      Details        = $data['Details']
    }
  }
} | Format-Table -AutoSize

```


*(Verification: the script checks user and system Startup folders, reads values from HKCU and HKLM Run keys, and extracts Sysmon events 1, 11, and 13 from .evtx logs in Task 5.)*
* **SOC / Blue Team perspective:** Because Startup and Run mechanisms start upon user logon, watch for new items in the Startup folder (`Event ID 11`) or new entries in `...\CurrentVersion\Run` (`Event ID 13`) pointing to `AppData`, `Temp`, `Users\Public`, or unknown binary files, especially when they appear shortly after a suspicious process or phishing/stealer activity.
* **Red Team / Pentester perspective:** During simulated tests (with permission), Run keys and the Startup folder are simple to set up when the target is user-session persistence, but they leave a clear `Sysmon Event ID 11` / `13` and Registry trace that is checked during almost every host-based review.
* **DFIR perspective:** In forensic analysis of persistence, always check both HKCU and HKLM Run branches (including `Wow6432Node` variants if they exist), as well as Startup directories often these exact locations show which payload activates when a specific user logs on to the machine.

---

## Task 6: Impact and Threat Detection Recap

### 🎯 1. Need for Persistence

In previous tasks you learned how threat actors (`threat actors`) can stay active on systems. But why do they need to? Why don't they simply steal the data and exit the system before detection? Reasons can be multiple, but the main ones are:

1. Adding the host to a botnet and using it for further attacks, such as when **Kraken Botnet** combines crypto miner, data stealer, and C2 capabilities.
2. Spying on the victim as part of a state-sponsored campaign (`state-sponsored campaign`), such as when **Volt Typhoon** remained undetected in the US electric grid for almost a year.
3. Using the victim as an entry point (`entry point`) into the network, whose breach can take months, as in the case where attackers spent 29 days breaching an entire network.

### 🏢 2. Active Directory and Ransomware

Let's look at the third point in more detail. In most cases, a Windows network means a large Active Directory, which brings its own attacks, detections, and threats — with the main threat being ransomware.

Ransomware frightens businesses most. Why? Because it can completely stop companies, as happened at **McLaren** hospitals, affecting 743,000 patients. Just imagine seeing your servers encrypted, data stolen, and ransom notes (`ransom notes`) automatically printed on all office printers.

### 🧠 3. Threat Detection Recap

Active Directory and ransomware are complex topics, but all complex attacks start from a simple, single breach. In the Windows Threat Detection rooms, you explored how intrusions begin, how attackers steal data, and how they remain undetected for years.

Now you are ready to use the acquired knowledge to detect and stop attacks before ransomware causes a disastrous impact (`disastrous Impact`) preferably right after Initial Access.

### ✅ 4. Guidelines for Questions in Task 6

* **What is the biggest threat to most corporate Windows networks?**
* From the text in this section, the main threat associated with Windows / Active Directory networks for businesses is `Ransomware` 
* **Answer:** `Ransomware`


* **At which stage is it best to detect and stop the attack (e.g. Exfiltration)?**
* The text explicitly points out that it is best to detect and stop the attack as early as possible preferably right after `Initial Access` .
* **Answer:** `Initial Access`



---

### 🛠️ 5. Connecting the Entire Attack Chain (SOC, Red Team, and DFIR)

* **SOC / Blue Team perspective:** The closer to Initial Access you catch the attacker (in Execution, early Discovery, or early Persistence/C2 phase), the smaller the damage and the easier it is to prevent escalation toward Active Directory compromise and mass ransomware encryption.
* **Red Team / Pentester perspective:** During simulated tests (with permission), maintaining persistence and C2 across multiple phases shows how a single entry point can grow into a broader network risk and the goal of the debrief is to close precisely those early points of entry and retention.
* **DFIR perspective:** During serious incidents (especially ransomware or long-dwell intrusion), reconstructing the earliest Initial Access and the first Discovery/Persistence/C2 steps is crucial for determining the full scope of affected hosts and guaranteeing that the attacker has no hidden access when systems are brought back up.

---

## Task 7: Conclusion

### 🎯 1. Final Overview of the Room

In this room you explored **Command and Control**, **Persistence**, and **Impact** — three tactics observed during advanced attack campaigns. You learned:

* why attackers establish C2 channels,
* how they maintain long-term access using scheduled tasks (`scheduled tasks`), startup folders (`startup folders`), services (`services`), and run keys (`run keys`), and
* how to detect these actions through Windows event logs.

Now you are better prepared to recognize signs of compromise (`signs of compromise`) and detect complete attack chains in SIEM or directly on the host. With this, the journey through the Windows Threat Detection series comes to a close.

---

### 🗺️ 3. Summary of Entire Progress in Windows Threat Detection 3

* **Task 1 (Introduction):** Introduction to Command and Control, Persistence, and Impact, learning objectives, prerequisites, and starting the lab VM environment.
* **Task 2 (Command and Control):** Attacks without C2 (via RDP), simplest and more advanced C2 channels (hidden payload and connect-back), and analyzing `Sysmon.evtx` for archive, hidden C2 binary file, and C2 domain.
* **Task 3 (Persistence Overview):** Long-term access maintenance, persistence via RDP and backdoor user accounts (`Event ID 4720`, `4732`, `4724`), and analyzing failed logins (`4625`) and user creation/privileging in `Security.evtx`.
* **Task 4 (Persistence: Tasks and Services):** Persistence via Windows services (`Sysmon 1`, `Security 4697`, `System 7045`, parent `services.exe`) and scheduled tasks (`Sysmon 1`, `Security 4698`, parent `svchost.exe ... Schedule`), including backdoors Nessie and Troy.
* **Task 5 (Persistence: Run Keys and Startup):** Per-user persistence via the Startup folder (`Sysmon Event ID 11`, parent `explorer.exe`) and Registry Run keys (`Sysmon Event ID 13`, HKCU and HKLM), as well as analyzing Odin and Kitten.
* **Task 6 (Impact and Threat Detection Recap):** Motives for persistence (botnet, state-sponsored espionage, Active Directory network entry), the threat of ransomware, and the importance of early detection and stopping right after Initial Access.
* **Task 7 (Conclusion):** Final recap of C2, Persistence, and Impact, and applying the learned material in SIEM or directly on the host.

<img width="1851" height="626" alt="everything Summury THM" src="https://github.com/user-attachments/assets/24875e8f-6fd0-491c-a02d-1972ef646745" />

---

### 🛠️ 4. Fitting This Into Further Learning (SOC, Red Team, and DFIR)

* **SOC / Blue Team perspective:** Combine all three Windows Threat Detection rooms into a single operational checklist when analyzing an alert: **Initial Access / Execution** → **Discovery** (commands and process trees) → **Collection / Credential Access** (files, browser profiles, clipboard, archiving) → **Ingress Tool Transfer & C2** (network/DNS connections and new payloads) → **Persistence** (new users/groups, services, scheduled tasks, Startup and Run keys) → **Impact** (encryption/destruction).
* **Red Team / Pentester perspective:** In simulated exercises (with permission), understanding each of these steps from the perspective of logs (`Sysmon`, `Security`, `System`, `PowerShell`) helps evaluate how visibly each technique is captured and why early detection by defenders cuts off the campaign before Impact.
* **DFIR perspective:** In forensic analysis, always keep linked: timestamps (`timestamps`), `ProcessId` / `ParentProcessId` / `CommandLine` / `ParentCommandLine`, disk and Registry changes, and network indicators — that is the fastest and most accurate way to reconstruct the entire attack.
