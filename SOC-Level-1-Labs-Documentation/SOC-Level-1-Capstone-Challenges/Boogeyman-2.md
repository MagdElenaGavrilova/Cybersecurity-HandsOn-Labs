# Boogeyman 2 👹

The Boogeyman is back. Are you still afraid of the Boogeyman?

## Task 1: Environment Setup & Investigation Playbook

Welcome to Boogeyman 2. After Quick Logistics LLC hardened its perimeter following the first intrusion, the threat actor returns with upgraded TTPs moving us from a Linux/PCAP workflow in Boogeyman 1 into email triage + Office macro analysis + volatile memory (RAM) forensics.

### 1. Shift in Investigation Mindset (Boogeyman 1 → Boogeyman 2)

| Dimension | Boogeyman 1 | Boogeyman 2 | Why It Matters for SOC / DFIR |
| --- | --- | --- | --- |
| Primary Evidence | Mailbox dump, PCAP, JSON logs | Phishing email + RAM dump (.raw/mem) | Memory captures live execution state, injected code, and unencrypted artifacts that disk/network logs miss. |
| Core Tools | Thunderbird, tshark, jq, xxd | Volatility 3 (vol), olevba | Combines initial-access document analysis with process, network, and registry forensics. |
| Analyst Goal | Trace exfiltration & KDBX recovery | Reconstruct TTPs end-to-end from RAM | Proves how the lure executed and what stayed resident in memory. |

### 2. Step-by-Step Setup & Triage Workflow

#### Step 1: Deploy & Verify the Lab Environment

1. Click Start Lab Machine and wait for initialization (typically 3–5 minutes; use Show Split View if needed).
2. Confirm the working directory and inventory all artefacts before running heavy plugins:
```bash
cd /home/ubuntu/Desktop/Artefacts
ls -la
file *
sha256sum * > artefacts_hashes.txt
cat artefacts_hashes.txt

```



* DFIR habit: Record hashes first so you have an integrity baseline before any carving or extraction.

#### Step 2: Inspect the Phishing Email (Initial Access Triage)

Before touching the memory dump, review headers, sender/return-path alignment, URLs, and attachments:

```bash
grep -iE "^(from|to|subject|date|return-path|message-id|reply-to):" *.eml *.msg 2>/dev/null

```

* Check for attachment names, MIME boundaries, and any macro-enabled Office documents (`.doc`, `.docm`, `.xls`, `.xlsm`).
* Keep extracted attachments in a separate subfolder (e.g., `./email_parts/`) so you do not mix them with memory outputs.

#### Step 3: Static Macro Analysis with `olevba`

Run `olevba` on any suspicious Office document to spot auto-execution triggers, obfuscation, and shell/LOLBin calls:

```bash
olevba suspicious_doc.doc

```

* What to look for: `AutoOpen` / `Document_Open`, Base64 or string-concatenation routines, `Shell`/`WScript.Shell`, PowerShell download cradles, or anomalous COM objects.
* Short Summury: Static macro analysis gives hypotheses (expected process chains and IOCs), while Volatility proves whether those branches actually executed in RAM.

#### Step 4: Baseline Volatile Memory Forensics with Volatility 3

Volatility 3 auto-detects profiles in most cases, though parsing large dumps takes time pipe or redirect outputs to files so you can grep cleanly:

```bash
# Inspect available plugins (if needed)
vol -f memorydump.raw -h

# Core process & network triage
vol -f memorydump.raw windows.pslist > pslist.txt
vol -f memorydump.raw windows.pstree > pstree.txt
vol -f memorydump.raw windows.cmdline > cmdline.txt
vol -f memorydump.raw windows.netscan > netscan.txt

```

* Triage order: `pstree` (parent-child anomalies like `WINWORD.EXE` → `powershell.exe`) → `cmdline` (arguments/encodings) → `netscan` (sockets/C2 connections) → targeted DLL/injection/registry plugins.

### 3. Extra SOC / DFIR Tips (Beyond the Room Prompt)

* Log every plugin run with timestamps: Memory analysis is slow; keep a `commands.log` (or script session) so you never re-run a multi-minute plugin by accident.
* Correlate IOCs across layers: Match domains/IPs from the `.eml` and `olevba` output against `windows.netscan` and `windows.dlllist` / `windows.filescan`.
* Watch for LOLBins & masquerading: Compare executable paths in `pslist`/`cmdline` against expected Windows locations (`System32` vs. `Users\Public`, `AppData`, or `Temp`).
* Prepare a crisp oral narrative: Structure answers as Artefact → Command/Plugin → Observation → Security Implication.

## Task 2: Spear Phishing Human Resources (Playbook & Analysis Guide)

### 1. Phase A: Phishing Email & Attachment Triage (Questions 1–5)

Work inside `/home/ubuntu/Desktop/Artefacts` and keep extracted artifacts isolated in a subfolder (e.g., `./extracted/`).

```bash
cd /home/ubuntu/Desktop/Artefacts
ls -la
mkdir -p extracted

```

#### Questions 1–2: Attacker & Victim Email Addresses

* **What email was used to send the phishing email?**
* Open the file `Resume - Application for Junior IT Analyst Role.eml` inside Artefacts folder and you will find answer:
* **Answer:** westaylor23@outlook.com


* **What is the email of the victim employee?**
* **Answer:** maxine.beck@quicklogisticsorg.onmicrosoft.com

<img width="1233" height="907" alt="easy way q 1 2" src="https://github.com/user-attachments/assets/b828c562-87f1-44e0-a08c-3c9d7cb9bdcc" />

---

Advenced way to find answer for Q1 and Q2:

* What to check: `From` (sender/phishing address), `Return-Path`, `Reply-To`, and `To` (Maxine's corporate address).
* **Commands:**
```bash
grep -iE "^(from|to|delivered-to|return-path|reply-to|subject|date):" *.eml *.msg 2>/dev/null

```


* Watch out for: Spoofing or display-name tricks (e.g., applicant name vs. actual SMTP sender).
* **Answer:** westaylor23@outlook.com
* **What is the email of the victim employee?**
* **Answer:** maxine.beck@quicklogisticsorg.onmicrosoft.com

"https://github.com/user-attachments/assets/e59ab618-1983-4783<img width="1237" height="810" alt="victim and target email " src="https://github.com/user-attachments/assets/e59ab618-1983-4783<img width="1237" height="810" alt="victim and target email " src="https://github.com/user-attachments/assets/e59ab618-1983-4783<img width="1237" height="810" alt="victim and target email " src="https://github.com/user-attachments/assets/e59ab618-1983-4783<img width="1237" height="810" alt="victim and target email " src="https://github.com/user-attachments/assets/e59ab618-1983-4783<img width="1237" height="810" alt="victim and target email " src="https://github.com/user-attachments/assets/e59ab618-1983-4783<img width="1237" height="810" alt="victim and target email " src="https://github.com/user-attachments/assets/e59ab618-1983-4783"https://github.com/user-attachments/assets/e59ab618-1983-4783"https://github.com/user-attachments/assets/e59ab618-1983-4783"https://github.com/user-attachments/assets/e59ab618-1983-4783-b1fc-4f98d10a1fe5" />

---

#### Questions 3 & 4: Malicious Attachment Name & MD5 Hash

* **What is the name of the attached malicious document?**
* What to check: Open the eml file and you will see the name of the attachment file
* **Answer:** Resume_WesleyTaylor.doc

<img width="1222" height="931" alt="attaced name doc" src="https://github.com/user-attachments/assets/f43dd7f7-49cb-41d5-812a-c1afb94d4f1a" />


* **What is the MD5 hash of the malicious attachment?**
* Save the attachment file and open terminal type `md5sum Resume_WesleyTaylor.doc`
* **Answer:** 52c4384a0b9e248b95804352ebec6c5b

<img width="1204" height="379" alt="md5sum file attachmend" src="https://github.com/user-attachments/assets/116d6598-7026-4502-83a0-731bd5356654" />

---

Extra Advenced way to find answer:

* **Commands:**
```bash
# Example using ripmime / munpack / python3 to inspect or carve attachments
python3 - <<'EOF'
import email, os
for fname in os.listdir("."):
    if fname.endswith(".eml"):
        with open(fname, "rb") as f:
            msg = email.message_from_binary_file(f)
        for part in msg.walk():
            fn = part.get_filename()
            if fn:
                out = os.path.join("extracted", fn)
                with open(out, "wb") as o:
                    o.write(part.get_payload(decode=True))
                print("Extracted:", out)
EOF

md5sum extracted/*
sha256sum extracted/*

```

<img width="1239" height="446" alt="advenced answr 3 4 " src="https://github.com/user-attachments/assets/c31f81d6-2990-4cbc-9c2b-25962168bf7e" />

---

#### Question 5: Stage 2 Payload URL from the Document Macro

* **What URL is used to download the stage 2 payload based on the document's macro?**
* What to check: Static macro analysis with `olevba` to extract URLs, obfuscated strings, and execution triggers without running the document.
* **Command:**
```bash
olevba <resume_file>

```


* Tip: Look for `AutoOpen` / `Document_Open`, `URLDownloadToFile`, `Invoke-WebRequest`, `mshta`, `certutil`, or Base64-decoded strings pointing to the stage 2 URL.
* **Answer:** **[https://files.boogeymanisback.lol/aa2a9c53cbb80416d3b47d85538d9971/update.png](https://files.boogeymanisback.lol/aa2a9c53cbb80416d3b47d85538d9971/update.png)**

<img width="1246" height="925" alt="payload url in olevba" src="https://github.com/user-attachments/assets/e10356fc-5267-408b-a7e1-0b809cae176c" />

---

* **What is the name of the process that executed the newly downloaded stage 2 payload?**
* **Answer:** wscript.exe

<img width="1246" height="925" alt="process execution exe " src="https://github.com/user-attachments/assets/1606a197-497a-441a-b9cc-2303af5b4a5b" />


---

* **What is the full file path of the malicious stage 2 payload?**
* **Answer:** C:\ProgramData\update.js

<img width="1246" height="925" alt="full path exe payload 2" src="https://github.com/user-attachments/assets/c8085599-c6b2-4fb3-b62c-f31ffd2925b1" />

---

* **What is the PID of the process that executed the stage 2 payload?**
* Run in Terminal:
```bash
vol -f WKSTN-2961.raw windows.pstree

```


Scroll down and find the `wscript.exe` and see the PID!
* **Answer:** 4260

<img width="1222" height="929" alt="pid 4260 " src="https://github.com/user-attachments/assets/15aa866b-0c00-442c-bb2a-4de46ddce1b0" />

---

* **What is the parent PID of the process that executed the stage 2 payload?**
* **Answer:** 1124
* On the same screenshot from previous Question!

---

### 2. Phase B: Process Lineage & Stage 2 Execution in RAM (Questions 6–9)

Extra Advanced way to find answer:
Once you have the stage 2 filename/URL from `olevba`, pivot to the memory dump (`vol`) to prove what actually ran on Maxine's workstation.

```bash
# Generate baseline dumps once (saves re-running slow plugins)
vol -f WKSTN-2961.raw windows.pslist > pslist.txt
vol -f WKSTN-2961.raw windows.pstree > pstree.txt
vol -f WKSTN-2961.raw windows.cmdline > cmdline.txt

```

* What to check: Trace the parent-child chain from the Office app (`WINWORD.EXE` / `EXCEL.EXE`) to the interpreter/LOLBin (e.g., `powershell.exe`, `cmd.exe`, `mshta.exe`, `wscript.exe`) and match the command line against the stage 2 file path.
* **Commands:**
```bash
grep -iE "winword|powershell|cmd|mshta|wscript|cscript|rundll32|stage|resume" pstree.txt -C 3
grep -iE "http|stage|appdata|temp|public|programdata" cmdline.txt

```


* How to verify PID vs. PPID: In `pslist.txt` / `pstree.txt`, confirm PID is the child executing the payload and PPID matches its parent process ID (not just visual indentation).

### 3. Phase C: Stage 2 → C2 Binary, Network & Persistence (Questions 10–15)

* **What URL is used to download the malicious binary executed by the stage 2 payload?**
* Run:
```bash
strings WKSTN-2961.raw | grep "boogeymanisback.lol"

```


* What it does: Scans the raw memory dump for readable strings matching the attacker's domain (`boogeymanisback.lol`) to recover the URL used to fetch the malicious binary.
* **Answer:** **[https://files.boogeymanisback.lol/aa2a9c53cbb80416d3b47d85538d9971/update.exe](https://files.boogeymanisback.lol/aa2a9c53cbb80416d3b47d85538d9971/update.exe)**

<img width="1245" height="926" alt="full url to dwnld payload 2 " src="https://github.com/user-attachments/assets/a957dd36-a8af-46a2-9a5d-8d7ccbd19396" />

---

* **What is the PID of the malicious process used to establish the C2 connection?**
* Run:
```bash
vol -f WKSTN-2961.raw windows.netscan

```

* What it does: Enumerates network sockets and connections in RAM so you can identify the C2 destination (IP:port) and the owning process PID (here 6216).
* **Answer:** 6216

<img width="1231" height="908" alt="PID for updater exe " src="https://github.com/user-attachments/assets/2d4f0015-b087-40e2-82f7-a2eb297bd110" />

---

* **What is the full file path of the malicious process used to establish the C2 connection?**
* Run:
```bash
vol -f WKSTN-2961.raw windows.dlllist --pid 6216

```


but better to make txt file and see more clearly the output from dll
```bash
vol -f WKSTN-2961.raw windows.dlllist --pid 6216 > dll.txt

```


Open the folder Artefacts and double click of `dll.txt` file and you will find the full path the first one in this case!!!
* What it does this command: Lists loaded modules and image details for PID 6216, revealing the full executable path of the process holding the C2 connection.
* **Answer:** C:\Windows\Tasks\updater.exe

<img width="1233" height="905" alt="full path c2 tasks" src="https://github.com/user-attachments/assets/ec92c4b5-dd74-4a51-ae18-3804c34494b7" />

---

* **What is the IP address and port of the C2 connection initiated by the malicious binary? (Format: IP address:port)**
* Run again the command from Question for malicious payload process used to establish the C2 connection:
```bash
vol -f WKSTN-2961.raw windows.netscan

```

* What it does: Enumerates network sockets and connections in RAM so you can identify the C2 destination (IP:port) and the owning process PID.
* **Answer:** 128.199.95.189:8080

<img width="1222" height="918" alt="ip and port" src="https://github.com/user-attachments/assets/dc3a1952-f9ef-45c2-88a0-1344cc315e23" />

---

* **What is the full file path of the malicious email attachment based on the memory dump?**
* Run:
```bash
vol -f WKSTN-2961.raw windows.filescan | grep "Resume_WesleyTaylor"

```


* What it does: Searches kernel file objects (`filescan`) for the resume filename to reconstruct its full on-disk/Outlook cache path.
* **Answer:** C:\Users\maxine.beck\AppData\Local\Microsoft\Windows\INetCache\Content.Outlook\WQHGZCFI\Resume_WesleyTaylor (002).doc

<img width="1239" height="251" alt="email full path " src="https://github.com/user-attachments/assets/e5863679-fb9c-49ea-9d1b-e3339a99864a" />

---

* **The attacker implanted a scheduled task right after establishing the c2 callback. What is the full command used by the attacker to maintain persistent access?**
* Run:
```bash
strings WKSTN-2961.raw | grep "schtasks"

```


* **Answer:**
```text
/Create /F /SC DAILY /ST 09:00 /TN Updater /TR 'C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe -NonI -W hidden -c "IEX ([Text.Encoding]::UNICODE.GetString([Convert]::FromBase64String((gp HKCU:\Software\Microsoft\Windows\CurrentVersion debug).debug)))"'

```

<img width="1226" height="915" alt="schtasks finaly " src="https://github.com/user-attachments/assets/1c7da6cf-365a-46d5-8002-7ed75e41d1a4" />

---
