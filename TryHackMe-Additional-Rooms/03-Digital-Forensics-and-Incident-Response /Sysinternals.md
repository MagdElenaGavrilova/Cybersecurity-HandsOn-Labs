# Sysinternals

# Learn to use the Sysinternals tools to analyze Windows systems or applications.

## 1. Core Breakdown (Task 1)
- **What it is:** A suite of 70+ Windows troubleshooting, diagnostics, and internals utilities originally created in the late 1990s by Mark Russinovich and Bryce Cogswell (Wininternals Software).
- **Acquisition & answer:** Microsoft acquired Wininternals Software in 2006; Mark Russinovich is CTO of Microsoft Azure.
  - **Categories covered:**
    - File and Disk Utilities
    - Networking Utilities
    - Process Utilities
    - Security Utilities
    - System Information
    - Miscellaneous
- **Dual-use reality:** Widely used by IT admins, Blue Teams/DFIR analysts, Red Teams, and threat actors ("living off the land" / LOLBins-adjacent workflows).

## 2. Extra SOC / DFIR Context
- **Historical credibility (rootkit disclosures):** The 2005 Sony BMG CD rootkit and 2006 Symantec findings show why Sysinternals matters in DFIR legitimate vendors can introduce hidden, kernel-level or driver-level risks that standard UI checks miss.
- **Sysinternals lets you inspect runtime behavior** (parent-child processes, unsigned binaries, TCP/UDP sockets, autoruns, registry/file activity) instead of relying solely on static hashes.
- **MITRE ATT&CK framing:** When an analyst notes that adversaries also use Sysinternals, the Tier 1 takeaway is context over tool presence check who launched it, from where (System32 vs Temp/Users\Public), with what arguments, and whether it's signed.

## 3. Lab OpSec & Quick Checklist Before You Start Task 2
- **Lab access:** Start the TryHackMe Lab Machine first, then connect via RDP using `administrator` / `letmein123!` (accept the certificate prompt).
- **Portability tip:** In real engagements or VMs, analysts often run Sysinternals from a controlled/read-only share or baseline image and compare against a known-good snapshot.

### Sysinternals — Task 1 (Introduction)
- Acquired by Microsoft in **2006** (created by Mark Russinovich & Bryce Cogswell; 70+ Windows utilities).
- Dual-use tooling: Blue Team DFIR/triage vs. Red Team/adversary execution (MITRE-tracked).
- Tier 1 rule: validate binary path, digital signature, parent process, and network context.

## 1. Acquisition & Installation Methods
- **Single-tool downloads (Utilities Index):** Pull individual binaries from `https://docs.microsoft.com/en-us/sysinternals/downloads/` when you already know the exact tool name. Everything is alphabetical with short descriptions, not grouped by function.
- **Category-based downloads:** Use category pages such as `https://docs.microsoft.com/en-us/sysinternals/downloads/process-utilities/` to stay focused on one investigation phase (e.g., live process inspection) rather than sifting through the full index.
- **Sysinternals Suite (ZIP archive):** Extract the archive to a dedicated directory, then optionally add that directory to the system PATH so you can invoke tools from any working directory.
- **Sysinternals Live (`https://live.sysinternals.com/`):** Supports both browsing/downloading in an alphabetical index and running tools directly over WebDAV/SMB from the web (covered in the next section).
- **Lab machine note:** The TryHackMe Lab Machine has no Internet access, so you cannot pull from Microsoft/Live inside it; use the pre-staged local copy at `C:\Tools\Sysint` there, and practice online downloads/PowerShell installs on your own system.
- **PowerShell helper command:** Run `Download-SysInternalsTools C:\Tools\Sysint` (from the relevant PowerShell module) to automate downloading and placing the tools into the target folder.

## 2. Exact Commands & PATH Configuration Steps
1. Launch System Properties from an elevated or standard prompt using `sysdm.cpl`.
2. Go to the Advanced tab and click `Environment Variables...`.
3. Under System variables, select `Path`, click `Edit...`, and click `New`.
4. Enter the extracted Sysinternals folder path (for example, `C:\Tools\Sysint`), click OK through the dialogs, and open a new elevated Command Prompt so the updated PATH is loaded.
5. Verify execution from a neutral directory (e.g., `C:\`) by calling a Sysinternals utility without specifying its full path.

## 3. Question Check: Last Tool in the Sysinternals Suite
What is the last tool listed within the Sysinternals Suite?
- **How to verify quickly:** Check the alphabetical rundown on your TryHackMe page (or inspect the ZoomIt / Z-prefixed entries in the official Microsoft Sysinternals Suite listing if that's what's shown in your room).
- **Answer:** `ZoomIt`

<img width="1366" height="952" alt="image" src="https://github.com/user-attachments/assets/51f2904c-39fd-4972-bd4d-f11035fa49b5" />

---

## 4. Extra SOC / DFIR & Interview Value
- **Why PATH matters in incident response:** During live triage or DFIR, typing `autoruns64.exe` or `tcpview.exe` from an elevated prompt saves seconds and existing sessions won't see PATH edits, which is why opening a fresh elevated `cmd.exe` is mandatory.
- **Staging & integrity (OpSec):** On your own workstation, prefer verified Microsoft downloads/hashes and keep a clean, read-only/baseline toolkit folder (`C:\Tools\Sysint`) rather than scattering binaries across Downloads or Desktop.
- **Living-off-the-land awareness:** Because adversaries also stage Sysinternals-style utilities or rename binaries, Tier 1 analysts should watch for unexpected execution paths, command-line arguments, and process ancestry not just the tool name.

### Sysinternals Task 2 (Installation & PATH Setup)
- **Sources:** Utilities Index, category pages (e.g., Process Utilities), full Suite ZIP, and `https://live.sysinternals.com/`.
- **Local Lab Path:** `C:\Tools\Sysint` (TryHackMe lab machine has no Internet access).
- **PowerShell Install:** `Download-SysInternalsTools C:\Tools\Sysint`
- **PATH Setup:** `sysdm.cpl` → Advanced → Environment Variables → System variables → Path → Edit → New → open a **new** elevated Command Prompt.
- **SOC Takeaway:** Always open a new shell after `PATH` changes; verify binary location and context during live triage.

## Task 3: Using Sysinternals Live

### 1. Answer to the Question
- What service needs to be enabled on the local host to interact with `live.sysinternals.com`? `WebClient` (the Windows WebDAV client service).

### 2. Core Concept: What Is Sysinternals Live?
- Sysinternals Live lets you execute Sysinternals tools directly from the web without manually downloading, extracting, or installing them first.
  - **Syntax options:**
    - Browser / Explorer / Run path: `live.sysinternals.com/<toolname>`
    - UNC / Command Prompt path: `\\live.sysinternals.com\tools\<toolname>`
    - Example: `\\live.sysinternals.com\tools\procmon.exe`
- **Why it fails at first:** Calling `\\live.sysinternals.com\tools\procmon.exe` returns "The network path was not found." unless the local host has WebDAV support installed and running, plus Network Discovery enabled.
- **Lab caveat:** The TryHackMe attached VM (Windows Server 2019) has no Internet access, so you can only practice the live web execution on your own internet-connected machine inside the lab VM, keep using `C:\Tools\Sysint`.

### 3. Step-by-Step Setup: Windows 10 Client vs. Windows Server 2019
On Windows 10 Client (WebDAV client is already installed, usually stopped):
1. Open Services (`services.msc`) or PowerShell/CMD as Administrator and start the WebClient service:
   ```dos
   net start WebClient

```

(PowerShell alternative: `Start-Service WebClient`)
2. Verify it is running:

```dos
sc query WebClient

```

3. Open Network and Sharing Center (via `control.exe /name Microsoft.NetworkAndSharingCenter` or `ncpa.cpl` → back), click Change advanced sharing settings, and select Turn on network discovery for your active network profile.

On Windows Server 2019 (WebDAV client is NOT installed by default):

1. Install the WebDAV Redirector feature via Server Manager or PowerShell (requires reboot):
```powershell
Install-WindowsFeature WebDAV-Redirector -Restart

```


2. After reboot, verify the installation:
```powershell
Get-WindowsFeature WebDAV-Redirector | Format-Table -Autosize

```


3. Complete the same two steps as Windows 10:
* Start and verify the WebClient service.
* Turn on Network Discovery in Network and Sharing Center.



### 4. Two Ways to Run Tools from Sysinternals Live

* **Method 1 — Run directly from the Command Prompt / Run box:**
```dos
\\live.sysinternals.com\tools\procmon.exe

```


* **Method 2 Map as a Network Drive and browse/run locally:**
```dos
net use * \\live.sysinternals.com\tools

```


* The asterisk (`*`) automatically assigns an available drive letter (you can replace `*` with a specific letter like `Z:`).
* Once mapped, you can browse `\\live.sysinternals.com\tools` in File Explorer like a normal folder and launch any utility.



### 5. Extra SOC / DFIR

* **Blue Team advantage:** In fast incident response when you don't have a USB or pre-staged toolkit on a compromised Windows endpoint, `\\live.sysinternals.com\tools\` gives you quick access to trusted, Microsoft-signed binaries.
* **Red Team / Attacker abuse (Detection angle!):** Adversaries also abuse WebDAV (WebClient) and Sysinternals Live not only to run `procdump.exe` or `psexec.exe` directly over the network, but also to pull remote payloads over HTTP/HTTPS WebDAV shares.
* **What to hunt for as a Tier 1 SOC Analyst:**
* Unexpected WebClient service startup (Event ID 7036 / 7045 or process `svchost.exe -k LocalService -p -s WebClient`).
* Outbound `net use` commands mounting external WebDAV domains (`\\<external-domain>\...`).
* Process execution originating from `\\live.sysinternals.com\tools\` on workstations that normally shouldn't run admin diagnostics.




* **OpSec rule:** In real-world IR, disable WebClient and Network Discovery again when you're done if the host doesn't need them, and never leave mapped external drives persistent across reboots.

### Sysinternals — Task 3 (Using Sysinternals Live)

* **Purpose:** Run Sysinternals tools directly from the web (`\\live.sysinternals.com\tools\<toolname>`) without local downloads.
* **Required Service:** `WebClient` (WebDAV client) + **Network Discovery** enabled.
* **Windows Server 2019:** WebDAV is not installed by default:
* Install: `Install-WindowsFeature WebDAV-Redirector -Restart`
* Verify: `Get-WindowsFeature WebDAV-Redirector | Format-Table -Autosize`


* **Two Execution Methods:**
* Direct UNC: `\\live.sysinternals.com\tools\procmon.exe`
* Mapped drive: `net use * \\live.sysinternals.com\tools` (`*` auto-assigns a drive letter)


* **SOC / Detection Note:** Monitor unexpected `WebClient` service starts and external `net use` WebDAV mounts—attackers abuse WebDAV to stage/execute tools remotely.

## Task 4: File and Disk Utilities

### 1. Sigcheck (Digital Signatures & VirusTotal Triage)

* **What it does:** A command-line utility that displays a file's version number, timestamp information, and digital signature details (including certificate chains). It can also check a file's reputation on VirusTotal (40+ AV engines) or upload a file for scanning.
* **Key use case (Core Windows Processes):** Legitimate Windows executables reside in `C:\Windows\System32` (except `Explorer.exe`, which resides in `C:\Windows`). Checking for unsigned executables here helps spot masquerading or injected binaries.
* **Exact command:**
```dos
sigcheck -u -e C:\Windows\System32

```


* **Parameter breakdown:**
* `-u`: Shows only unsigned files (or, if VirusTotal checking is enabled, shows files unknown to VirusTotal or with non-zero detections).
* `-e`: Scans executable images only, regardless of their file extension (crucial for catching malware renamed to `.txt`, `.jpg`, or `.dat`).


* **Tip:** If you ever see unexpected unsigned executables in System32, treat them as suspicious and inspect their parent process, hash, and timestamp immediately. (OpSec reminder: never upload sensitive/internal company files to VirusTotal without authorization prefer hash-only lookups.)

**Sigcheck extra explaining:**
Sigcheck is a command-line tool from Sysinternals that checks whether a file (typically an `.exe` or `.dll`) has a valid digital signature (for example, from Microsoft), identifies the certificate issuer, determines when it was compiled, and checks its reputation on VirusTotal. For a Tier 1 SOC analyst, this helps you quickly determine whether a process associated with a suspicious alert is a legitimate system file or a disguise/malware. Step-by-step verification using sigcheck:

1. Open Command Prompt or PowerShell: In the VM containing the Sysinternals suite. Ensure you are in the `C:\Tools\Sysint` folder (where the local copy is stored in the lab). Verification: The prompt opens without errors, and you can enter commands.
2. Check a specific file: Quick triage. Run `sigcheck C:\Windows\System32\svchost.exe` (or the path to the process you are investigating). Verification: The output shows "Verified: Signed," "Publisher: Microsoft Corporation," along with the date and version.
3. Scan for unsigned executables: Similar to Task 4. Run `sigcheck -u -e C:\Windows\System32` to isolate only unsigned executable images (regardless of their file extension). Verification: A list appears containing only files that lack a valid signature (or the output is empty/minimal if everything is clean).
4. Check a suspicious process identified via TCPView: Related to Task 5. If you spot an unusual process in TCPView (e.g., `badr.exe` or `updater.exe`), locate its file path and run `sigcheck <full_path_to_file>`. Verification: If it shows "Unsigned" or an unknown publisher, flag it for further analysis or escalation. What the results typically mean during SOC triage: "Signed + Microsoft Corporation" (in an expected path): Likely legitimate, but...
Watch out for masquerading/injection if the file is located in an unusual path.
Unsigned: This does not automatically mean it is malware (legitimate internal tools may lack a signature), but it requires further investigation (checking the hash, parent process, and network activity).
Invalid signature / modified certificate: A strong indicator of tampering or compromise.
Important OpSec note regarding VirusTotal: The VirusTotal options in sigcheck are only useful on a machine with internet access and only for public/untrusted samples do not upload internal or sensitive work-related files.

### 2. Streams (NTFS Alternate Data Streams ADS)

* **What it does:** NTFS supports Alternate Data Streams (ADS) using the syntax `file:stream`. Every file has a main unnamed data stream (`$DATA`), and ADS lets you attach additional hidden streams of data to the same file.
* **Why it matters:** Windows File Explorer does not natively display ADS.
* **Legitimate use:** When you download a file from the Internet, Windows writes a `Zone.Identifier` stream to mark it as coming from an untrusted zone (the "Mark of the Web" / MotW), which triggers extra security warnings/protections.
* **Malicious use:** Malware authors hide payloads, scripts, configs, or notes inside ADS to evade casual inspection by users and basic triage.



**Answer the questions below**
There is a txt file on the desktop named `file.txt`. Using one of the three discussed tools in this task, what is the text within the ADS?

* **Answer:** `I am hiding in the stream.`

1. How to view ADS on `file.txt` (both Sysinternals & PowerShell):
* **Using Sysinternals `streams.exe`:**
```dos
C:\Tools\Sysint\streams.exe C:\Users\Administrator\Desktop\file.txt

```


(This shows the name of the alternate stream, e.g. `:streamname:$DATA`.)
* **Using PowerShell (native way to list streams AND read the hidden text):**
```powershell
Get-Item -Path "$HOME\Desktop\file.txt" -Stream *

```


Once you see the stream name (replace `<STREAM_NAME>` with the actual name returned), read the text inside it with:
```powershell
Get-Content -Path "$HOME\Desktop\file.txt" -Stream "<STREAM_NAME>"

```


(In `cmd.exe`, you can also read a known stream with `more < file.txt:<STREAM_NAME>` or `notepad file.txt:<STREAM_NAME>`.)
* In Powershell:

<img width="1078" height="857" alt="image" src="https://github.com/user-attachments/assets/a95b52e0-2b90-49a1-a386-b4421e6a5b3b" />

---

* In command prompt:
* Choose one of these commands to run directly in the same CMD window:
* **Using Sysinternals `streams.exe`:**
```dos
C:\Tools\Sysint\streams.exe C:\Users\Administrator\Desktop\file.txt

```


(This shows the name of the alternate stream, e.g., `:streamname:$DATA`.)
* **Fastest method (directly in CMD):**
```dos
more < C:\Users\Administrator\Desktop\file.txt:ads.txt

```


Verification: The hidden text (26 characters) will appear immediately below the command — this is the correct answer for Task 4.
* **Alternative (opening in Notepad):**
```dos
notepad C:\Users\Administrator\Desktop\file.txt:ads.txt

```


Verification: A Notepad window will open containing the hidden text.

<img width="1083" height="472" alt="image" src="https://github.com/user-attachments/assets/0763ea53-0f7a-44fb-a44b-7ca6bd6a4727" />

---

### 3. SDelete (Secure Delete Dual-Use & MITRE ATT&CK)

* **What it does:** A command-line utility that securely deletes files/directories or cleanses free space on a logical disk by overwriting data using the DoD 5220.22-M clearing and sanitizing standard so it cannot be easily recovered with standard forensics tools.
* **MITRE ATT&CK mapping (Adversary abuse):** Software ID: `S0195`
* `T1485` Data Destruction
* `T1070.004` Indicator Removal on Host: File Deletion


* **SOC/DFIR takeaway:** If you see `sdelete.exe` or `sdelete64.exe` running on an endpoint outside an approved IT/decommissioning workflow, investigate immediately attackers use it to wipe logs, tools, or evidence after an intrusion (anti-forensics).

### 4. Extra SOC Notes

* "How would you check if a file on a Windows endpoint is hiding something or pretending to be a system binary?"
"First, I'd use `sigcheck -u -e` to verify the file's digital signature, certificate chain, and whether it's a real executable regardless of extension. Then I'd check for NTFS Alternate Data Streams using Sysinternals `streams.exe` or PowerShell's `Get-Item -Stream *` and `Get-Content -Stream` to inspect hidden data or Mark-of-the-Web (`Zone.Identifier`)."

### Sysinternals Task 4 (File and Disk Utilities)

* **Sigcheck:** Checks version, timestamps, digital signatures/cert chains, and VirusTotal reputation.
* Scan unsigned executables in `System32`: `sigcheck -u -e C:\Windows\System32`
* `-u`: unsigned only (or VT unknown/non-zero) | `-e`: executable images only regardless of extension.


* **Streams (NTFS ADS):** Syntax `file:stream`. Hidden from File Explorer; used legitimately for `Zone.Identifier` (Mark of the Web) and maliciously to hide payloads/data.
* List ADS (Sysinternals): `C:\Tools\Sysint\streams.exe <path>`
* List ADS (PowerShell): `Get-Item -Path <path> -Stream *`
* Read ADS (PowerShell): `Get-Content -Path <path> -Stream "<stream_name>"`


* **SDelete:** Secure deletion implementing DoD 5220.22-M.
* MITRE ATT&CK: `S0195` | `T1485` (Data Destruction) | `T1070.004` (Indicator Removal: File Deletion).



## Task 5: Networking Utilities (TCPView)

### 1. Core Concept: TCPView & Tcpvcon

* **What it does:** A Windows Sysinternals utility that shows detailed listings of all TCP and UDP endpoints on the host, including:
* Owning process name (and PID)
* Protocol (TCPv4, TCPv6, UDPv4, UDPv6)
* Local address & port
* Remote address & port
* Connection state (for TCP)


* **Better than netstat:** It presents a cleaner, real-time GUI equivalent of `netstat -ano` with easy filtering and process identification.
* **CLI version (Tcpvcon):** Included in the TCPView download, offering the same functionality from the Command Prompt (great for scripting or remote shells when you don't want to open a GUI).

### 2. Built-in Windows Alternative: Resource Monitor (resmon)

* **Why it matters:** Even if Sysinternals isn't staged on a Windows endpoint, Windows includes Resource Monitor, which gives you similar live visibility into outbound connections.
* **How to open it:** From the Command Prompt / Run dialog: `resmon`
* Or via Task Manager → Performance tab → Open Resource Monitor (bottom left).


* **Where to look:** Go to the Network tab and expand TCP Connections to inspect the Remote Address for each process making an outbound connection.

### 3. How to Filter Noise in TCPView (Step-by-Step)

1. Launch TCPView from the Command Prompt (`tcpview`) or `C:\Tools\Sysint\tcpview.exe`.
2. **Protocol toggles (top toolbar):** Toggle TCP v4, TCP v6, UDP v4, and UDP v6 on or off depending on what you are hunting.
* For example, turn off UDP v4 and UDP v6 when you only want stateful TCP connections (UDP is connectionless, so it doesn't have TCP states like ESTABLISHED or CLOSE_WAIT).


3. **States Filter (green flag icon):** Click the green flag to open the Connection States filter.
* Uncheck Listen to hide passive listening services and focus on active connections.
* What you'll see: Active outbound/inbound connections such as:
* `ESTABLISHED` an active two-way session is currently open.
* `CLOSE_WAIT` the remote side has closed its end of the connection, and the local application is waiting to close its socket.





### 4. Question Check: WHOIS Lookup for the Remote Address

<img width="900" height="157" alt="image" src="https://github.com/user-attachments/assets/35fa059f-a33c-4b0e-8781-26cef8545b17" />

---

* **How to get the exact answer in 10 seconds:**
1. Look at the Remote Address column in the TCPView screenshot (or Resource Monitor screenshot) in your TryHackMe room.
2. Ignore the port number (everything after `:`) and run a WHOIS lookup on the IP using:
* A web WHOIS tool (e.g., `whois.domaintools.com`, `rdap.arin.net`, or `ipinfo.io/<IP>`), or
* Sysinternals `whois.exe` from your terminal (if online): `whois <REMOTE_IP>`


3. Look at the Organization or OrgName field note


* **Answer:** `Microsoft Corporation`

<img width="1713" height="875" alt="image" src="https://github.com/user-attachments/assets/70af924d-2d78-4c0d-b140-a382e321bd40" />

---

### 5. Extra SOC / DFIR

* **Why Tier 1 analysts live in TCPView / resmon:** When you triage an alert like a suspicious phishing click (or allowed firewall event), checking active TCP connections tells you which exact process is talking to an external IP right now so you can immediately spot unexpected C2 beaconing or data exfiltration.
* **Red flags:**
* A living-off-the-land or unexpected process (`notepad.exe`, `cmd.exe`, `powershell.exe`, `rundll32.exe`, `mshta.exe`) holding an ESTABLISHED connection to a public IP.
* Connections on unusual ports (e.g., 4444, 8080, 9001, or non-browser traffic on 443).
* A binary running from `C:\Users\Public`, `AppData\Local\Temp`, or Downloads making outbound connections.




* **Fast workflow tip:** Right-click any suspicious row in TCPView to quickly check Process Properties or Whois, and pair it with Sigcheck (Task 4) to verify the binary's digital signature.

### Sysinternals Task 5 (Networking Utilities: TCPView)

* **TCPView:** Real-time GUI showing all TCP/UDP endpoints, local/remote addresses, connection states, and owning processes (cleaner subset of `netstat`).
* **Tcpvcon:** Included CLI version of TCPView for scripting/terminal triage.
* **Built-in Alternative:** **Resource Monitor** (`resmon`, or Task Manager → Performance → Open Resource Monitor) → expand **TCP Connections**.
* **Filtering Noise in TCPView:**
* Toggle off **UDP v4 / UDP v6** to focus on stateful TCP (UDP is connectionless).
* Click the **green flag (States Filter)** and uncheck **Listen** to isolate active states like `ESTABLISHED` and `CLOSE_WAIT`.


* **SOC Takeaway:** Pair active `ESTABLISHED` outbound connections with process name, binary path, signature (`sigcheck`), and WHOIS/TI lookup on the remote IP.

## Task 6: Process Utilities

### 1. Autoruns (Persistence Hunting)

* **What it does:** The most comprehensive Windows startup/autostart monitor. It shows everything configured to launch at bootup, login, or when built-in apps start—including Startup folders, Run/RunOnce Registry keys, Explorer shell extensions, toolbars, browser helper objects (BHOs), Winlogon notifications, scheduled tasks, and auto-start services.
* **Why SOC analysts use it:** Finding malicious persistence how malware survives a reboot.
* **Key tabs:**
* **Everything:** Shows all autostart entries at once (usually very noisy).
* **Image Hijacks:** Shows IFEO (Image File Execution Options) and similar hijacks where Windows is tricked into running a different executable (e.g., `C:\Tools\Sysint\procexp.exe`) whenever you try to open a legitimate one (like `taskmgr.exe`).


* **How to answer the Task 6 questions:**
1. Launch Autoruns as Administrator (`C:\Tools\Sysint\autoruns64.exe` or `autoruns`).
2. Click the Image Hijacks tab.
3. Look for the new entry added in the lab compared to the screenshot look for the entry name and for the updated path/value.



**Answer the questions below**
Run Autoruns and inspect what are the new entries in the Image Hijacks tab compared to the screenshots above.

* **What entry was updated?**
* **Correct Answer:** `taskmgr.exe`


* **What is the updated value?**
* **Correct Answer:** `c:\tools\sysint\procexp.exe`

<img width="961" height="865" alt="image" src="https://github.com/user-attachments/assets/896e91f8-1f2c-4471-8374-f984ceddbc07" />

---

### 2. ProcDump (Memory & Crash Dumps)

* **What it does:** A command-line utility built to monitor applications for CPU spikes and capture crash/memory dumps for troubleshooting.
* **GUI alternative:** In Process Explorer, right-click any process → Create Dump → Create Minidump... or Create Full Dump....
* **SOC / DFIR angle (dual-use!):** Adversaries abuse `procdump.exe` to dump `lsass.exe` memory and steal plaintext credentials or NTLM hashes. Watch for `procdump` targeting `lsass.exe` in your SIEM/EDR alerts.

### 3. Process Explorer (procexp)

* **What it does:** A supercharged replacement for Task Manager with two sub-windows:
* **Top window:** Currently active processes, PIDs, owning accounts, and parent-child process tree.
* **Bottom window (2 modes):**
* **Handle mode:** Open files, registry keys, network/WebDAV handles (e.g., `svchost.exe` holding an open handle to a WebDAV folder).
* **DLL mode:** Loaded DLLs and memory-mapped files (great for spotting DLL injection).




* **High-value triage features:**
* Properties → Services tab: Shows which exact Windows service is hosted inside a generic `svchost.exe` (e.g., `WebClient` inside `svchost.exe`).
* Properties → TCP/IP tab: Shows active remote IPs for that specific process pair with Talos Reputation Center (`talosintelligence.com/reputation_center/lookup?search=<IP>`) or WHOIS to verify the owner.
* Options → Verify Image Signatures: Adds a column checking whether each running process is validly digitally signed.
* Useful options: Run at Logon and Replace Task Manager (note: Replace Task Manager actually creates an Image Hijack entry in Autoruns!).
* Color coding: Quickly separates services, own processes, new/terminated processes, and packed/suspended items.

<img width="697" height="386" alt="image" src="https://github.com/user-attachments/assets/5e71b840-d5b7-4d3b-b600-e027affaf170" />

---

### 4. Process Monitor (ProcMon)

* **What it does:** Combines legacy Filemon + Regmon to capture real-time File System, Registry, and Process/Thread activity with non-destructive filtering, session IDs, usernames, and full thread stacks.
* **Critical rule:** ProcMon captures thousands of events per second. You must:
1. Toggle Capture Events on/off as needed so your buffer doesn't explode.
2. Configure a Filter (e.g., `PID is 3888` or `Process Name is notepad.exe` → Include) to isolate only the process you are investigating.


* In dynamic malware analysis, ProcMon tells you the exact files dropped, registry keys written (persistence), and processes spawned within seconds of executing a suspicious binary.

### 5. PsExec (Remote Execution & Lateral Movement)

* **What it does:** A lightweight telnet-replacement that executes processes on remote Windows systems (e.g., launching an interactive command prompt remotely) without manually installing client software.
* **MITRE ATT&CK mapping (Adversary abuse):** Software ID: `S0029`
* `T1570` Lateral Tool Transfer
* `T1021.002` Remote Services: SMB/Windows Admin Shares
* `T1569.002` System Services: Service Execution


* **SOC detection takeaway:** Seeing `psexec.exe` / `PSEXESVC.exe` in Event Logs or on `ADMIN$` shares outside authorized IT administration is a major lateral movement red flag.

### Sysinternals Task 6 (Process Utilities)

* **Autoruns:** Audits all Windows autostart/persistence locations (Run/RunOnce, Startup, Services, Winlogon, Image Hijacks). Check `Image Hijacks` for IFEO redirection.
* **ProcDump:** CLI tool to capture process crash/memory dumps (GUI alternative: Process Explorer → Right-click → Create Dump). *Adversary abuse:* dumping `lsass.exe` for credential theft.
* **Process Explorer (`procexp`):** Two-pane Task Manager upgrade (top: process tree; bottom: Handles or DLLs).
* Check **Services** tab for `svchost.exe` ownership (e.g., `WebClient`).
* Check **TCP/IP** tab + verify remote IPs via Talos Reputation Center.
* Enable **Verify Image Signatures** to spot unsigned running binaries.


* **Process Monitor (`ProcMon`):** Real-time File, Registry, and Process/Thread monitor (Filemon + Regmon). Always toggle capture & use **Filters** (`PID` or `Process Name`) to cut through OS noise.
* **PsExec:** Remote command execution without pre-installed clients.
* MITRE ATT&CK: `S0029` | `T1570` (Lateral Tool Transfer) | `T1021.002` (SMB/Admin Shares)



## Task 7: Security Utilities (Sysmon)

### 1. Core Concept: What Is Sysmon?

* **Official definition:** System Monitor (Sysmon) is a Windows system service and device driver that, once installed, remains resident across system reboots to monitor and log detailed system activity directly to the Windows Event Log.
* **Where the logs go:** Applications and Services Logs → Microsoft → Windows → Sysmon → Operational.
* **What it logs (core focus):**
* Process creations (with full command line, hashes, parent process, and user context)
* Network connections (source/destination IP, port, protocol, and owning process)
* Changes to file creation time (timestomping an anti-forensics technique used by attackers to make malware look old)




* **How SOC teams use it:** Events are collected via Windows Event Collection (WEC) or SIEM agents (like Wazuh, Splunk Universal Forwarder, or Sentinel/AMA) and analyzed centrally to spot malicious or anomalous behavior.

### 2. Why Sysmon Is Essential for SOC (Extra Context)

Default Windows Security Event Logs miss a lot of attacker detail (or are very noisy). Sysmon fills those gaps with high-signal telemetry controlled by an XML configuration file (popular community baselines include SwiftOnSecurity and Olaf Hartong's sysmon-modular).
High-value Sysmon Event IDs to memorize:

* **Event ID 1** Process Create: Shows the exact executable, full command-line arguments, SHA256/MD5/IMPHASH, and ParentImage / ParentCommandLine (e.g., `winword.exe` spawning `powershell.exe`).
* **Event ID 3** Network Connection: Maps an outbound/inbound TCP/UDP connection directly to the process image and destination IP/port.
* **Event ID 2** File Creation Time Changed: Catches timestomping (anti-forensics).
* **Event ID 7** Image Loaded: Shows DLLs loaded by a process (useful for DLL hijacking/sideloading).
* **Event ID 10** Process Access: Critical for catching credential dumping (e.g., a process reading memory from `lsass.exe`).
* **Event ID 11** FileCreate: Tracks newly dropped files (e.g., payloads written to AppData, Temp, or ProgramData).
* **Event ID 12 / 13 / 14** Registry Events: Tracks creation/deletion and value changes in persistence keys (Run, RunOnce, Image File Execution Options).
* **Event ID 22** DNS Query: Records which process resolved which domain great for spotting phishing links or C2 domains.

### 3. Practical Sysmon Commands (Quick Reference)

* **Install with an XML config:**
```dos
sysmon64.exe -accepteula -i sysmonconfig.xml

```


* **Update an already-installed config:**
```dos
sysmon64.exe -c sysmonconfig.xml

```


* **View the active config:**
```dos
sysmon64.exe -c

```


* **Uninstall Sysmon:**
```dos
sysmon64.exe -u

```



### Sysinternals Task 7 (Security Utilities: Sysmon)

* **Sysmon (System Monitor):** Windows service + device driver that persists across reboots and logs high-detail telemetry to the Windows Event Log (`Microsoft-Windows-Sysmon/Operational`).
* **Core Capabilities:** Tracks process creations (hashes, command lines, parent-child), network connections, and file creation time changes (timestomping).
* **SIEM Integration:** Collected via Windows Event Collection (WEC) or SIEM agents for centralized SOC alerting and threat hunting.
* **Key Event IDs for SOC Tier 1:**
* `1`: Process Create | `2`: File Creation Time Changed | `3`: Network Connection
* `7`: Image Loaded (DLLs) | `10`: Process Access (`lsass.exe`) | `11`: FileCreate
* `12/13/14`: Registry Events (persistence) | `22`: DNS Query



```

```

---

## Task 8: System Information (WinObj)

### 1. Core Concept: What Is WinObj?
- **Official definition:** WinObj is a 32-bit Windows NT utility that uses the native Windows NT API (provided by `NTDLL.DLL`) to access and display the NT Object Manager's namespace essentially the internal tree of kernel objects Windows uses to manage devices, sessions, drives, symbolic links, and security boundaries.
- **Why it's useful:** It lets you see how Windows actually organizes sessions, mounted drives (`DosDevices`), and window stations under the hood rather than only what File Explorer or Task Manager shows.
- **How to launch:** Run `winobj` from an elevated Command Prompt (or `C:\Tools\Sysint\winobj.exe`).

### 2. Core Windows Internals: Session 0 vs. Session 1
- **Session 0 (OS / Services Session):** Isolated non-interactive session reserved for the operating system and Windows background services.
- **Session 1 (User Session):** The interactive session created for the first user who logs into the system (additional logged-in users get Session 2, 3, etc.).
- **At least two `csrss.exe` processes:** Because Windows isolates the OS from user desktops, you will always see at least 2 `csrss.exe` (Client/Server Runtime Subsystem) processes running one for Session 0 and one for Session 1.
- **Process ancestry check:** Both `csrss.exe` and `winlogon.exe` are launched by `smss.exe` (Session Manager Subsystem).

### 3. What You Inspect in WinObj
- `Session 0` → `DosDevices`: Displays symbolic links for devices and mapped drives created in that session in the room example, the network drive mounted on the local machine (like `Z:` mapped to `\\live.sysinternals.com\tools` in Task 3) appears here.
- `Session 1` → `Windows` → `WindowStations`: Shows the window stations assigned to the interactive user session (such as `WinSta0`, which hosts the visible desktop).
- **Cross-check with Process Explorer:** Comparing WinObj against `csrss.exe` in Process Explorer confirms how the kernel namespace (Sessions, WindowStations, DosDevices) maps directly to live running processes spawned by `smss.exe`.

### 4. Extra SOC / DFIR & Interview Value
- **Why analysts care about Session 0 vs. Session 1:**
  - **Session 0 Isolation:** Normal user apps run in Session 1+. If you ever see a user-facing binary (like `cmd.exe`, `powershell.exe`, or an unknown `.exe`) running in Session 0 without a clear service reason, it often means it was spawned by a Windows Service, Scheduled Task running as SYSTEM, or PsExec.
  - **Spotting fake `csrss.exe` (Masquerading):** Legitimate `csrss.exe` runs strictly from `C:\Windows\System32\csrss.exe`, is spawned by `smss.exe` (which exits quickly, so its parent may appear empty/non-existent in Process Explorer), and has at least 2 instances (one per active session). A `csrss.exe` running from Temp, Users, or spawned by `explorer.exe` is an immediate red flag.
- **Other useful System Information tools:** Worth exploring later in the same Microsoft category are `PsInfo`, `ListDLLs`, `Handle`, and `Clockres` especially `Handle` and `ListDLLs` for CLI-based DFIR triage.

### Sysinternals — Task 8 (System Information: WinObj)
- **WinObj:** 32-bit utility using the native NT API (`NTDLL.DLL`) to inspect the NT Object Manager namespace.
- **Session 0 vs. Session 1:**
  - **Session 0:** OS & background services (non-interactive).
  - **Session 1:** First logged-in interactive user session.
- **Core Processes:** At least 2 `csrss.exe` instances run (one per session), launched alongside `winlogon.exe` by `smss.exe`.
- **WinObj Inspection Paths:**
  - `Sessions\0\DosDevices`: Mounted drives/symbolic links (e.g., mapped WebDAV drive).
  - `Sessions\1\Windows\WindowStations`: Interactive user window stations.
- **SOC Takeaway:** Validate `csrss.exe` path (`C:\Windows\System32\`), count (≥2), and session

## Task 9: Miscellaneous

### 1. Core Breakdown
- **BgInfo:** Automatically renders system metadata (hostname, IP address, OS/service pack info, uptime) onto the Windows desktop wallpaper. Very common on servers and RDP jump hosts so admins immediately know which machine they are on without losing context.
- **RegJump:** A tiny CLI utility that opens Registry Editor (`regedit.exe`) directly at a target key, accepting both full hives (`HKEY_LOCAL_MACHINE`) and abbreviations (`HKLM`). Saves manual tree-drilling during live investigations.
- **Strings:** Scans binaries for embedded ASCII or Unicode text sequences (default minimum length: 3 characters). Handy for early static triage such as spotting URLs, file paths, command lines, mutexes, or compiler/debug paths before opening a disassembler.

### 2. Solving the Question: `.pdb` Path in `ZoomIt.exe`
On your lab machine (where Sysinternals is staged in `C:\Tools\Sysint`), run strings against `ZoomIt.exe` and filter for `.pdb`:
```dos
C:\Tools\Sysint\strings.exe -accepteula C:\Tools\Sysint\ZoomIt.exe | findstr /i "\.pdb"

```

* If `ZoomIt.exe` isn't inside `C:\Tools\Sysint`: Locate it first with `where /r C:\Tools ZoomIt.exe` or `dir /s /b C:\ZoomIt.exe`.
* Fallback if `strings.exe` isn't in PATH: Use `strings64.exe` explicitly.
* **Verification:** The command prints the full debug symbol path ending in `.pdb` (matching the blank layout in TryHackMe). Note that PDB paths (Program Database files) are left behind by compilers and often reveal internal build usernames, project folders, or developer naming conventions.

**Answer the questions below:**
Run the Strings tool on `ZoomIt.exe`. What is the full path to the `.pdb` file?

* **Answer:** `C:\agent\_work\112\s\Win32\Release\ZoomIt.pdb`

<img width="1361" height="173" alt="image" src="https://github.com/user-attachments/assets/3ecb3cb7-e3f6-4938-8826-e92dbf019124" />

---

### 3. Extra SOC / DFIR

* **Why PDB paths matter in triage & malware analysis:** During initial static analysis, a `.pdb` string can expose build artifacts legitimate Microsoft/Sysinternals builds vs. stolen/recompiled binaries or threat-actor dev environments. Still, treat it as supporting context, never standalone proof (strings can be stripped, spoofed, or absent).
* **Registry hygiene & RegJump in IR:** Combining RegJump with native queries (`reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run`) lets you verify persistence keys quickly while keeping an audit trail in your notes.
* **Wallpaper/context caveats (BgInfo):** Useful on lab/server VMs, though in production environments you should be mindful of what sensitive info (like internal IPs or hostnames) is exposed on shared/RDP screens.
* **PowerShell / Linux parity:** On Linux/macOS or when scripting around Sysinternals, `strings` is a staple and in Windows DFIR you'll pair it with `sigcheck`, hashes, and PE headers rather than relying on raw strings alone.

### Sysinternals Task 9 (Miscellaneous)

* **BgInfo:** Overlays host/network info onto the Windows wallpaper (common on servers/RDP targets).
* **RegJump:** Opens `regedit.exe` directly to a specified key (supports full hives and shortcuts like `HKLM`).
* **Strings:** Extracts ASCII/Unicode strings (default min length 3) from binaries for quick static triage.
* Find PDB path: `C:\Tools\Sysint\strings.exe -accepteula C:\Tools\Sysint\ZoomIt.exe | findstr /i "\.pdb"`


* **SOC Takeaway:** Treat `.pdb` paths and strings as clues to corroborate with signature

## Task 10: Conclusion

### 1. Core Breakdown

* **Beyond troubleshooting:** Sysinternals isn't just for IT/admin fixes it's cross-role DFIR and SOC telemetry used by Desktop Engineers, Systems Analysts, Security Engineers, and Incident Responders.
* **Real-world SOC/agent triage workflow:**
* **Process Explorer (`procexp`):** Inspect the live process, properties, threads, handles, DLLs, and signatures.
* **Process Monitor (`ProcMon`):** Capture filtered file, registry, and process activity to pinpoint why an agent or service failed or behaved strangely.
* **ProcDump:** Capture a memory/crash dump for deeper engineering or vendor analysis (while remembering defenders also watch for `lsass.exe` dumping abuse).


* **Reality:** Hiring managers regularly ask how you validate persistence, signatures, network sockets, and host artifacts knowing when to reach for Sysinternals is a practical differentiator.
* **Dual-use & further study:** Keep in mind that red teamers and threat actors also leverage Sysinternals/LOLBins, and revisit Mark Russinovich's blogs and malware-hunting talks as reference material (checking current OS/EDR nuances since older talks can age).

### 2. Extra SOC notes

"When triaging a suspicious Windows host as a analyst, I combine Sysinternals with SIEM/EDR logs: Autoruns for persistence, TCPView for active endpoints, Sigcheck and Strings for initial binary validation, Process Explorer for handles/DLLs/signatures, and ProcMon with strict filters for live behavior always verifying path, ancestry, and intent before escalating."

# TryHackMe Sysinternals Room Summary Notes:

* **Overview:** 70+ Windows utilities (acquired by Microsoft in 2006); dual-use across IT ops, Blue Team DFIR, Red Team, and adversaries.
* **Setup & Access:** Local lab copy at `C:\Tools\Sysint`; `PATH` via `sysdm.cpl` (open a new elevated shell after edits); Sysinternals Live via `WebClient` + Network Discovery (`\\live.sysinternals.com\tools\<tool>` or `net use * \\live.sysinternals.com\tools`).
* **File & Disk:** `Sigcheck` (`sigcheck -u -e C:\Windows\System32`), `Streams` (NTFS ADS / `Zone.Identifier`), `SDelete` (DoD 5220.22-M; MITRE `S0195`, `T1485`, `T1070.004`).
* **Networking:** `TCPView` / `Tcpvcon` (compare with `resmon`; filter out UDP/Listen to focus on `ESTABLISHED`/`CLOSE_WAIT` + WHOIS/TI).
* **Process Utilities:** `Autoruns` (persistence & `Image Hijacks`), `ProcDump` (dumps; watch `lsass` abuse), `Process Explorer` (handles, DLLs, signatures, Services/TCP/IP), `Process Monitor` (filtered file/registry/process trace), `PsExec` (`S0029`, `T1570`, `T1021.002`, `T1569.002`).
* **Security:** `Sysmon` (service + driver logging to `Microsoft-Windows-Sysmon/Operational` for SIEM/WEC).
* **System Info:** `WinObj` (NT Object Manager, Session 0 vs. Session 1, `csrss.exe` / `smss.exe` / `winlogon.exe`).
* **Misc:** `BgInfo` (host/RDP overlay), `RegJump` (jump straight to registry keys), `Strings`
