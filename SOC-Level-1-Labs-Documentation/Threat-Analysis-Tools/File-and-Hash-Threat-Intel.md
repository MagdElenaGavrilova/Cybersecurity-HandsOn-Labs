# File and Hash Threat Intel

This room seeks to teach on enriching file and hash artefacts using threat intelligence.

## Task 1: Introduction

### 1. Core Concept: Verify → Enrich → Decide

* Security Operations (SOC) teams live inside alert queues and triage workflows.
* Every alert follows three essential steps:
1. Verify (confirm the alert and artefact are real).
2. Enrich (add context from threat intelligence sources).
3. Decide (determine if it is benign, suspicious/bait, or malicious and take action).


* File and Hash Threat Intelligence sits directly in the enrich phase: it transforms a lone file path or hash value into contextual knowledge about potential malicious artefacts inside your organisation.

### 2. Learning Objectives

By completing this room, you will be able to:

* Interpret suspicious filepaths and filenames using heuristics.
* Leverage VirusTotal and MalwareBazaar to enrich newly observed binaries.
* Extract behaviour from sandbox telemetry and map it to MITRE ATT&CK.

### 3. Prerequisites

* Familiarity with basic Windows and Linux shell utilities.
* Completion of Intro to Cyber Threat Intelligence.

### 4. Scenario

* **Setting:** A Monday in April. Try Daily is preparing a significant release.
* **Trigger:** The EDR tool flags multiple binaries across various workstations during a routine alert sweep.
* **Your Role:** L1 analyst (shadowing your L2 mentor), receiving a curated triage package containing those samples.
* **Goal & SLA:** Within 60 minutes, provide evidence showing whether each file is bait, benign, or malicious.

### 5. Lab Access & Environment

* Click Start Lab Machine and wait about 2 minutes for the VM to boot (click Show Split View at the top if it is not visible).
* Once loaded, you will find:
* Case files: Located on the Desktop, ready for analysis.
* TryDetectThis: Accessible via the Desktop shortcut on the lab VM.


* **Important Note:** Because live threat intelligence changes over time, all required data is mirrored in the offline tool TryDetectThis. Use TryDetectThis whenever VirusTotal is unavailable or if live data does not match the room's answer format.

### Extra SOC / DFIR & Oral Assessment Notes

* **Why Hashes Alone Aren't Enough (Oral Exam Tip):** A cryptographic hash (SHA-256, MD5, SHA-1) uniquely identifies an exact file changing even one byte produces a completely different hash.
* That is why analysts combine hash enrichment (VirusTotal / MalwareBazaar) with file-path heuristics, static attributes, and sandbox behaviour mapped to MITRE ATT&CK.


* **Oral Assessment Ready Answer (English):**
> "SOC triage follows three core steps: verify, enrich, and decide. File and hash threat intelligence sits in the enrich phase, turning a standalone file path or hash into actionable context. In this room, we use filepath heuristics, platforms like VirusTotal and MalwareBazaar (plus the offline TryDetectThis mirror), and sandbox telemetry mapped to MITRE ATT&CK to prove whether flagged binaries are bait, benign, or malicious."



## Task 2: Filenames and Paths

### 1. Why Filepaths and Filenames Matter

* When you encounter a suspicious file (such as Setup.exe), you need to gather as much context as possible.
* Human-readable strings like filepaths and filenames are the earliest heuristics available to a SOC analyst.
* Alone, they do not prove a file is malicious but viewed with skepticism, they reveal attacker tradecraft patterns.

### 2. Filepath Analysis (Common Disk Locations)

Attackers choose specific disk locations to hide their activity, enable execution, or reduce visibility:

* C:\ (System drive root): Common target for persistence mechanisms.
* C:\Users\Public: Enables cross-user access for detonated adversary tools.
* C:\Users\Public\Public Downloads: High-traffic directory that often evades strict monitoring.
* C:\Windows\Temp: Temporary directory used for ephemeral (short-lived) payloads.
* C:\ProgramData: Writable system path used for stealth persistence.

### 3. Filename Heuristic Indicators

Attackers modify filenames to evade detection and trick users:

| Indicator | Example | How It Works / Why Attackers Use It |
| --- | --- | --- |
| Double extensions | invoice.pdf.exe | Abuses Windows' default setting that hides known file extensions (.exe), making an executable look like a document. |
| System binary impersonation | scvhost.exe | Mimics a core Windows process (svchost.exe). Defenders should allowlist legitimate full paths (e.g., C:\Windows\System32\svchost.exe), not standalone filenames. |
| High-entropy strings | jh8F21.exe | Looks random, suggesting automated packing or polymorphic generation, common in high-churn phishing campaigns. |
| Masquerading | backup-2300.exe | Blends in with routine system/admin files to lower suspicion. Single-character substitutions also bypass simple detection rules while looking legitimate to employees. |

### Answer the Task 2 Question

**Question:**
One of the files included in the CTI Files folder on the Desktop shows one of the indicators mentioned. Can you identify the file and the indicator? (Answer: file, property)

1. Open the CTI Files folder on the Desktop (or list it in PowerShell):
```powershell
Get-ChildItem "$env:USERPROFILE\Desktop\CTI Files"

```


* Verification: You will see the list of sample files included in the triage package.


2. Compare every filename against the four heuristic indicators from the table above:
* Look for a double extension (like *.pdf.exe, *.docx.exe, *.txt.exe)
* Look for system binary impersonation (a typo of svchost.exe, explorer.exe, lsass.exe, csrss.exe, etc.)
* Look for a high-entropy string (random mix of letters/numbers like a9K2x7.exe)
* Look for masquerading (looks like a routine backup/update/service name with a slight substitution)


3. **Answer:** payroll.pdf, Double Extension

<img width="981" height="793" alt="double extension payroll" src="https://github.com/user-attachments/assets/ab0e2dd1-2144-4578-adf5-1c8b2dacaf26" />

---

### Extra SOC / DFIR & Oral Assessment Notes

* **Path vs. Name Rule (Classic Blue Team Defense):** Never trust a filename alone always check the full path and digital signature. For example, svchost.exe running from C:\Windows\System32\ with a valid Microsoft signature is normal; svchost.exe (or scvhost.exe) running from C:\Users\Public\ or C:\ProgramData\ is an immediate high-priority alert.
* **Oral Assessment Ready Answer (English):**
> "Filepaths and filenames are the earliest heuristics in triage. Attackers stage payloads in writable or high-traffic paths like C:\Users\Public, C:\Windows\Temp, and C:\ProgramData, and use filename tricks including double extensions (invoice.pdf.exe), system binary impersonation (scvhost.exe), high-entropy random strings (jh8F21.exe), and masquerading (backup-2300.exe). Because filenames can be spoofed, defenders should allowlist legitimate full file paths rather than standalone names."



## Task 3: File Hash Lookup

### 1. Why Hashes Matter in Triage

* Attackers routinely rename binaries and repackage payloads, so filenames alone are unreliable.
* Cryptographic hashes (especially SHA-256 and MD5) uniquely fingerprint a file; even a single-byte change alters the digest.
* **Analyst hygiene rules:**
* Always work inside an isolated environment.
* Keep hashes in lowercase and attach context (host, path, timestamp).
* When dealing with archives, hash both the container (e.g., .zip) and the extracted binary.



### 2. Generating Hashes Locally

* **Windows CMD:** certutil -hashfile bl0gger.exe SHA256
* **PowerShell:** Get-FileHash -Algorithm SHA256 bl0gger.exe
* **Linux:** sha256sum bl0gger.exe

### 3. Enriching with VirusTotal & MalwareBazaar

* **VirusTotal review pillars:**
* Detection score & threat labels: Look for consensus across reputable engines, watch out for fresh/low-detection samples, and note family or capability tags.
* Upload time: Track initial submission and sudden detection spikes (engines often take 48–72 hours to mature).
* Signatures & properties: Check certificate validity/issuer, compile timestamps, and high entropy (e.g., > 7.5 in non-media sections, noting packers like UPX).
* Relations & behavior: Inspect linked IPs/domains (including DGA-like names or CDNs), dropped files, registry changes, and process injection.


* **MalwareBazaar cross-referencing:** Useful for family tags (e.g., #IcedID), campaign tags (e.g., #TA551), YARA rules, and sample pivoting typically queried via sha256:<file_hash>.

### Answering the Task 3 Questions via TryDetectThis

Because live external lookups are not required (and the offline mirror holds the room's expected values), pull every answer directly from the TryDetectThis entries for bl0gger and Morse-Code-Analyzer:

* **Question 1:** What is the SHA256 hash of the file bl0gger?
* **Answer:** 2672b6688d7b32a90f9153d2ff607d6801e6cbde61f509ed36d0450745998d58

<img width="1266" height="809" alt="hash blogger " src="https://github.com/user-attachments/assets/5ee1cfef-9ea9-4eb2-9c41-a6e457b4e8d1" />

---

* **Question 2:** What is the threat classification label used to identify the malicious file?
1. SHA-256 hash of bl0gger: Copy the full 64-character lowercase SHA-256 digest shown for bl0gger in TryDetectThis.
2. Threat classification label: Record the malware family/classification label listed on the bl0gger record.


* **Answer:** trojan.graftor/flystudio

<img width="1240" height="786" alt="trojan clasification " src="https://github.com/user-attachments/assets/d96245fd-28cc-4fbd-acce-8ac098f7486e" />

---

* **Question 3:** When was the file first submitted for analysis?
1. First submission timestamp

* **Answer:** 2025-05-15 12:03:49

<img width="1226" height="767" alt="first time submitted" src="https://github.com/user-attachments/assets/64f23d7d-27e8-4dec-a1e8-7f56e4ef85c4" />

---

* **Question 4:** Which vendor classified the Morse-Code-Analyzer file as non-malicious?
First open powershell type:
```powershell
Get-Filehash -Algorithm SHA256 .\Morse-Code-Analyzer.exe

```
<img width="1213" height="330" alt="sha256 for morse code analyzer" src="https://github.com/user-attachments/assets/2fec6f77-e645-46a6-a31f-d54e7b4b9d30" />

---

Vendor classifying Morse-Code-Analyzer as non-malicious: Scan the engine/vendor breakdown table for the single vendor marking it clean/benign.
* **Answer:** CyberFortress

<img width="1237" height="737" alt="non malicious  vendor" src="https://github.com/user-attachments/assets/46954270-98b9-45ca-9499-31dd920af586" />

---

* **Question 5:** What MITRE technique has been flagged for persistence and privilege escalation for the Morse-Code-Analyzer file?
MITRE technique for persistence and privilege escalation (Morse-Code-Analyzer): Check the mapped ATT&CK ID in the sandbox/behavior section verify against the exact ID shown in the lab.
* **Answer:** DLL Side-Loading

<img width="1211" height="419" alt="technique dll side loading" src="https://github.com/user-attachments/assets/483065bc-6812-4b7a-b619-fc2ae09654c7" />

---

### Extra SOC / Oral Exam Notes

* **How to frame a low-detection hash in an oral review:** "A low VirusTotal ratio does not clear a binary especially for newly compiled tools or loaders. I corroborate the hash with MalwareBazaar tags, signer/entropy anomalies, and sandbox behaviors mapped to ATT&CK before deciding on containment."

## Task 4: Sandbox Analysis

### 1. Why Dynamic Analysis (Sandboxing) Matters for the SOC

* Static analysis (hashes, strings, PE sections) tells you a file's identity.
* Dynamic analysis tells you its impact by executing the sample safely inside a disposable, instrumented VM that records every process, registry write, and network packet.
* Security analysts use sandboxes to accomplish three core goals:
1. Confirm execution: If nothing happens when executed, the alert might be a decoy.
2. Extract runtime IOCs: Capture domains, mutexes, and dropped payloads to feed threat hunts and detections.
3. Map to MITRE ATT&CK: Most sandboxes automatically label observed behaviors with ATT&CK technique IDs, fast-tracking incident reports.


* **L1 vs. Senior Analysts:** As an L1 analyst, you primarily use sandbox lookup features (searching by hash) to quickly gather context. Senior analysts handle deeper tasks such as custom detonation and reverse engineering.

### 2. Sandboxing Tools: Hybrid Analysis vs. Joe Sandbox

| Tool | Primary Strength | Best Used For |
| --- | --- | --- |
| Hybrid Analysis (HA) | Clean behavior trees and a MITRE ATT&CK heatmap | Fast executive summaries and quick L1 triage |
| Joe Sandbox (JS) | Deep visibility into system calls, strings, and memory dumps | Reverse engineers and detection engineers |

### 3. Analysing a Hybrid Analysis Report

When searching a file hash in Hybrid Analysis (or viewing the mirrored data in TryDetectThis), focus on:

* Threat Score & Verdict: Example shown in the room: 100/100 (malicious).
* Risk Behaviour & MITRE ATT&CK Techniques: Shows exactly what tactics and techniques the attacker used.
* File & Runtime Metadata: File compositions, imports, spawned processes (process tree), and network connections all essential for internal and external threat reporting.

### 4. The 4 Critical Sandboxing Limitations

Blindly trusting sandbox verdicts can cause false negatives, missed detections, or wrong conclusions:

* **Sandbox Evasion Techniques:** Environment Awareness Checks: Malware checks if it is running inside a VM/sandbox.
* Anti-Debugging & Anti-Sandboxing Tricks: Malware detects debuggers and checks unique hardware IDs.


* **Limited Execution Time & Coverage:** Most sandboxes stop after 2–5 minutes, so multi-stage or time-delayed malware may not finish executing requiring cross-referencing with other threat intel sources.
* **Encrypted & Obfuscated Traffic:** Many sandboxes cannot decrypt SSL/TLS, creating blind spots where HTTPS C2 traffic shows no payload visibility, or where attackers hide data via DNS tunnelling.
* **Fileless & Living-off-the-Land (LotL) Malware:** Threats that never touch disk (e.g., PowerShell attacks and WMI persistence) bypass traditional file-based sandbox workflows.

### Answer the 6 Task 4 Questions (Using TryDetectThis)

Because the room mirrors the exact Hybrid Analysis data inside TryDetectThis on your lab VM, pull each answer directly from those two entries:

#### Part A: bl0gger.exe

1. **What tags are used to identify the bl0gger.exe malicious file on Hybrid Analysis? (Tag1, Tag2, Tag3)**
* Open the bl0gger.exe report in TryDetectThis and copy the 3 classification/tag labels listed in the Hybrid Analysis summary (comma-separated).
* **Answer:** BlackMoon, Discovery, windows-server-utility

<img width="1203" height="386" alt="tags hybrid analysis" src="https://github.com/user-attachments/assets/6e6a7189-1e1b-44dd-a72f-7ff7eb2ad28c" />

---

2. **What was the stealth command line executed from the file?**
* Check the Process Tree / Command Line section for the exact command (look for hidden/stealth flags such as -W Hidden, /hidden, or background execution arguments).
* **Answer:** regsvr32 %WINDIR%\Media\ActiveX.ocx /s

<img width="1186" height="435" alt="steal command hidden " src="https://github.com/user-attachments/assets/b753b0ec-5ae0-457a-9afe-68f2b15c0b90" />

---

3. **Which other process was spawned according to the process tree?**
* Inspect the child process listed directly beneath bl0gger.exe in the Process Tree view.
* **Answer:** werfault.exe

<img width="1168" height="411" alt="another processs" src="https://github.com/user-attachments/assets/15026084-08a7-4305-9b49-5d0a4e83f840" />

---

#### Part B: payroll.pdf (in the CTI Files folder)

1. **Which known Windows file is payroll.pdf masquerading as?**
* Search the hash/name of payroll.pdf in TryDetectThis (or inspect its file properties/PE metadata/original filename) to see the legitimate Windows binary it impersonates.
* First Open powershell and type:
```powershell
Get-Filehash -Algorithm SHA256 .\payroll.pdf.exe

```

<img width="1229" height="242" alt="hash for payroll" src="https://github.com/user-attachments/assets/444dd9c2-2800-46b7-bb07-24dafd97154c" />

---

* **Answer:** svchost.dll

<img width="1201" height="376" alt="impersonate svchost" src="https://github.com/user-attachments/assets/50f4b249-644c-4749-ba60-08d034a93d55" />

---

2. **What associated URL is linked to the file?**
* Check the Network Contacted URLs section of the payroll.pdf report in TryDetectThis.
* **Answer:** hxxp://121.182.174.27:3000/server.exe

<img width="1191" height="399" alt="network indicator URL" src="https://github.com/user-attachments/assets/cb1a89b3-ec6d-4d2a-b789-73060b9d2016" />

---

3. **How many extracted strings were identified from the sandbox analysis of the file?**
* Look at the Strings / Static & Sandbox Summary counter on the payroll.pdf report for the exact numeric count.
* **Answer:** 454

<img width="1172" height="290" alt="extracted strings" src="https://github.com/user-attachments/assets/f4f0b914-762d-4d16-a31e-7db1d6f3d6ad" />

---

### Extra SOC / DFIR & Oral Assessment Notes

1. **How to Remember the 4 Sandbox Limitations (Quick Mnemonic):**
* Evasion (VM checks, anti-debugging)
* Time (2–5 min cutoff misses sleep/multi-stage payloads)
* Encryption (TLS blind spots, DNS tunnelling)
* Fileless / LotL (PowerShell, WMI nothing written to disk)



* **Oral Assessment Ready Answer (English):**
> "Dynamic analysis in a sandbox complements static analysis by executing a suspicious file inside a disposable VM to confirm execution, extract runtime IOCs like domains, mutexes, and dropped payloads, and map behaviors to MITRE ATT&CK. Hybrid Analysis is ideal for fast behavior trees and ATT&CK heatmaps, while Joe Sandbox goes deeper into system calls and memory dumps. However, analysts must account for four sandbox limitations: evasion checks, short 2–5 minute execution windows, encrypted/DNS-tunnelled traffic blind spots, and fileless or Living-off-the-Land attacks."



## Task 5: Threat Intelligence Challenge

### 1. Challenge Target & Scope

* **Suspected Sample:** Challenge.bin.sample
* **Primary Tool:** TryDetectThis (the room's offline/mirrored intelligence lookup tool).
* **Core Goal:** Link static file attributes (hash, family labels, submission timestamp) with dynamic/behavioral telemetry (dropped artifacts, executed PowerShell command, and MITRE ATT&CK mapping) into a single coherent triage story.

### 2. Step-by-Step Investigation Workflow in TryDetectThis

* **Question 1:** Locate Challenge.bin.sample and record its SHA-256 hash
* Open TryDetectThis on the VM and search for Challenge.bin.sample (or cross-check the sample entry against your case files).
* Verification: You see a 64-character lowercase hexadecimal SHA-256 digest matching the 64-blank answer slot.
* Local fallback (if verifying offline in your notes):
* PowerShell: Get-FileHash -Algorithm SHA256 .\Challenge.bin.sample.exe
* Linux: sha256sum Challenge.bin.sample


* **Answer:** 43B0AC119FF957BB209D86EC206EA1EC3C51DD87BEBF7B4A649C7E6C7F3756E7

<img width="1233" height="187" alt="challenge hash" src="https://github.com/user-attachments/assets/91bb52c7-9cd3-4d30-abc5-59bd54499d9f" />

---

* **Question 2:** What family labels are assigned to the file?
1. Extract family labels
* Check the Detections / Labels / Metadata panel for the two malware family labels

* **Answer:** akira, filecryptor

<img width="1213" height="730" alt="family clasification " src="https://github.com/user-attachments/assets/205e409a-bb63-4967-a025-64d1879a1771" />

---

* **Question 3:** When was the file submitted to TryDetectThis?
* Answer Format: YYYY-MM-DD HH:MM:SS
* Record the first/submission timestamp
* **Answer:** 2023-07-10 08:22:15

<img width="1205" height="564" alt="submited challenge" src="https://github.com/user-attachments/assets/c0421e88-8f3c-4fc3-a406-a51df448a913" />

---

* **Question 4:** Name the text file dropped during the execution of the malicious file.
1. Identify the dropped text file
* Pivot to the Dropped Files / Artifacts / Relations tab in the sandbox report for Challenge.bin.sample.
* Look for a .txt artifact written during execution.
* Verification: Confirm the filename and its drop path/context before logging it as a host IOC.

* **Answer:** akira_readme.txt

<img width="1245" height="760" alt="dropped txt file " src="https://github.com/user-attachments/assets/be86780e-3cd7-4b64-8ca4-4dd0cae6eab0" />

---

* **Question 5:**
1. Capture the executed PowerShell command & ATT&CK ID
* Open the Process Tree / Execution Behavior section to inspect the exact PowerShell invocation

* **Answer:** Get-WmiObject Win32_Shadowcopy | Remove-WmiObject

<img width="1184" height="357" alt="executed command challenge" src="https://github.com/user-attachments/assets/d96d5582-c596-4f85-9786-faaa0f694808" />

---

* **Question 6:** What MITRE ATT&CK ID is associated with the actions of the command?
* Note the associated MITRE ATT&CK technique ID the exact ID shown in TryDetectThis ).
* **Answer:** T1490

<img width="1181" height="410" alt="t1490 id mittre" src="https://github.com/user-attachments/assets/7bd3ca57-1c2a-49b7-8ab8-2fca53ca419d" />

---

### Extra SOC / DFIR & Oral Assessment Notes

* **How to Connect Static & Dynamic IOCs in a Ticket:** Always write the narrative in cause-and-effect order sample hash + family tags → submission context → process/PowerShell execution (T1059.001 when PowerShell scripting is involved) → dropped .txt staging/output artifact → containment & hunting next steps.
* **Oral Assessment Ready Answer (English):**
> "For Challenge.bin.sample, I correlate static identity its SHA-256 hash, family labels, and TryDetectThis submission timestamp with dynamic execution telemetry, specifically the spawned PowerShell command, its MITRE ATT&CK technique mapping, and any dropped .txt artifacts. Linking those indicators together proves whether a sample is actively staging or executing payloads rather than acting as a decoy."



## Task 6: Conclusion

### 1. Core Summary

* Threat intelligence is an integral part of a SOC workflow because it enriches unknown binaries encountered in threat alerts turning standalone files and hashes into evidence-backed decisions.

### 2. Key Takeaways

* Validate evidence before analysis: Confirm you have the exact binaries and hashes before drawing any conclusions.
* Analyse filepaths and filenames for quick context: Unusual storage locations (such as C:\Users\Public, C:\Windows\Temp, C:\ProgramData), trusted software directories, and naming tricks (double extensions, impersonation, high-entropy strings, masquerading) flag items that need deeper review.
* Generate hashes early: Use cryptographic hashes (SHA-256, MD5) to pivot quickly into external or internal knowledge bases (VirusTotal, MalwareBazaar, or offline tools like TryDetectThis).
* Observe runtime behaviour in a controlled environment: Use sandboxes to confirm intent, extract network and persistence indicators, and map observed activity to recognised attack techniques (MITRE ATT&CK).
* Translate findings into a clear brief: List indicators by type, summarise observed behaviour, and provide proportionate recommendations supported by evidence.

### Extra SOC / DFIR & Oral Assessment Notes

1. **End-to-End File & Hash Triage Flow:**
* Verify = Confirm exact file, path, and hash.
* Heuristics = Check suspicious paths and filenames.
* Hash Lookup = Enrich via VirusTotal / MalwareBazaar (tags, labels, submission age, signatures, YARA rules).
* Sandbox Analysis = Review process trees, dropped files, network IOCs, and ATT&CK mappings while keeping sandbox limitations in mind.
* Report = Deliver a concise brief with typed IOCs, behavior summary, and evidence-based next actions.



* **Oral Assessment Ready Answer (English):**
> "In this room, I practiced the complete file and hash threat intelligence workflow: validating evidence first, spotting suspicious filepath and filename heuristics, generating SHA-256 hashes early to pivot into VirusTotal and MalwareBazaar, reviewing sandbox behavior to extract runtime IOCs and map activity to MITRE ATT&CK, and translating all findings into a structured brief with evidence-backed, proportionate recommendations."
