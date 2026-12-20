# Invite Only

# Threat Intelligence Pivoting

Extract insight from a set of flagged artefacts, and distil the information into usable threat intelligence.

### 1. Scenario & Role

* **Organization:** Managed Service/Server Provider TrySecureMe
* **Your Role:** SOC Analyst supporting an L3 analyst during Incident Response (IR) activities.
* **What Happened:** Earlier in the morning, an L1 analyst flagged two suspicious indicators and escalated them:
* Flagged IP: 101[.]99[.]76[.]120 (defanged with [.] so you don't accidentally click or resolve it)
* Flagged SHA-256 Hash: 5d0509f68a9b7c415a726be75a078180e3f02e59866f193b0a99eee8e39c874f


* **Your Mission:** Analyze both indicators inside TryDetectThis2.0, pivot through related artifacts (execution parents, dropped files, related files on the IP), and combine that technical telemetry with open-source threat intelligence (OSINT) from the original public threat report.

### 2. Lab Setup

1. Click Start Lab Machine to boot the VM.
2. Once loaded, double-click the TryDetectThis2.0 launcher on the desktop.

### Step-by-Step Pivoting Workflow (All 10 Questions)

Because this room is a graph-style threat-intel investigation, every answer feeds the next step. Don't skip noting down hashes as you go!

#### Part A: Pivoting on the Flagged SHA-256 Hash

Search 5d0509f68a9b7c415a726be75a078180e3f02e59866f193b0a99eee8e39c874f in TryDetectThis2.0.

1. **What is the name of the file identified with the flagged SHA256 hash?**
* Look at the Basic Properties / Names / Summary header for that hash and copy the primary filename.
* and you can see in powershell commands:
* **Answer:** syshelpers.exe

<img width="1886" height="879" alt="syshelper exe " src="https://github.com/user-attachments/assets/3546bd9b-7eb1-45c4-bc27-f39f5e0d1431" />

---

2. **What is the file type associated with the flagged SHA256 hash?**
* In the same Properties / Metadata section, check the File Type field (e.g., Win32 EXE, PE32 executable, ZIP, MSI, etc. copy the exact wording shown).
* **Answer:** Win32 EXE

<img width="1838" height="799" alt="win 32 exe and file name " src="https://github.com/user-attachments/assets/d0ed271e-4322-430e-8fbf-7d0ad55c2c34" />

---

3. **What are the execution parents of the flagged hash? (List the names chronologically, comma-separated. Note down the hashes for later use!)**
* Open the Relations → Execution Parents section.
* Sort them chronologically (oldest/earliest submission or timestamp first).
* List their filenames separated by commas (Parent1, Parent2).
* Important: Copy the SHA-256 hash of the second execution parent you need it for Question 5!
* **Answer:** 361GJX7J,installer.exe

<img width="1875" height="903" alt="relation parents execution" src="https://github.com/user-attachments/assets/252ec7c7-3772-494e-8180-54420d96a8e3" />

---

4. **What is the name of the file being dropped? (Note down the hash value for later use!)**
* In the Relations → Dropped Files section for the original flagged hash, record the filename of the dropped payload (and save its hash).
* **Answer:** Aclient.exe

<img width="1716" height="471" alt="droped file " src="https://github.com/user-attachments/assets/ac20a979-e7be-4057-85a3-ac6acc34c92a" />

---

5. **Research the second hash in question 3 and list the four malicious dropped files in order (top to bottom), comma-separated.**
* Paste the second execution parent's SHA-256 hash (from Q3) into TryDetectThis2.0.
* Open Relations → Dropped Files.
* Record the 4 malicious dropped filenames strictly from top to bottom, separated by commas.
* **Answer:** searchhost.exe,syshelpers.exe,nat.vbs,runsys.vbs

<img width="1824" height="831" alt="serchhost 1 from droped files" src="https://github.com/user-attachments/assets/ad9ab107-6f16-44a2-b079-365270fded55" />

===

* and after you see the name of the first file write the rest droped files


<img width="1807" height="848" alt="rest of droped files" src="https://github.com/user-attachments/assets/27e2e9de-2138-49c5-ba5b-ad31dbd50aa4" />

---

#### Part B: Pivoting on the Flagged IP

Now search 101[.]99[.]76[.]120 in TryDetectThis2.0.

1. **Analyse the files related to the flagged IP. What is the malware family that links these files?**
* Open the Relations → Communicating Files / Downloaded Files / Related Files section for 101[.]99[.]76[.]120.
* Inspect the threat labels / tags / family classifications shared across those files to identify the malware family linking them together.
* **Answer:** AsyncRAT

<img width="1740" height="775" alt="community family name malware" src="https://github.com/user-attachments/assets/190022ae-78f3-4295-a7a8-61f455f1a268" />

---

#### Part C: Pivoting to the Original Public Threat Report (OSINT)

The room instructs you to use Google to find the original threat-intel report that published these exact indicators (101.99.76.120 and/or 5d0509f68a9b7c415a726be75a078180e3f02e59866f193b0a99eee8e39c874f).

1. **What is the title of the original report where these flagged indicators are mentioned?**
* Search Google for "5d0509f68a9b7c415a726be75a078180e3f02e59866f193b0a99eee8e39c874f" or "101.99.76.120" (put quotes around the indicator so Google matches it verbatim).
* Copy the exact headline/title of the security blog or threat-intel report.
* **Answer:** From Trust to Threat: Hijacked Discord Invites Used for Multi-Stage Malware Delivery

<img width="1784" height="821" alt="title " src="https://github.com/user-attachments/assets/f9d32001-88c8-4d65-b082-11177e6bbecf" />

---

2. **Which tool did the attackers use to steal cookies from the Google Chrome browser?**
* Read the technical analysis / post-exploitation / credential & cookie theft section of that report and note the exact tool name.
* **Answer:** ChromeKatz

<img width="1748" height="869" alt="cookies tool use" src="https://github.com/user-attachments/assets/08c6cec8-4da2-4e34-a56d-f5f2ebf4aaea" />

---

3. **Which phishing technique did the attackers use?**
* Read the Initial Access / Delivery section of the report to identify the exact phishing technique named by the authors.
* **Answer:** ClickFix

<img width="1780" height="854" alt="phishing tool" src="https://github.com/user-attachments/assets/24782962-4f76-46c8-8831-f4034ce2bf75" />

---

4. **What is the name of the platform that was used to redirect a user to malicious servers?**
* Check the Redirector / Delivery Infrastructure section of the report for the abused legitimate platform or redirector service.
* **Answer:** Discord

<img width="1605" height="836" alt="discord server" src="https://github.com/user-attachments/assets/892310b9-153d-4e17-94c7-2f3390459819" />

--- 

### Extra SOC / DFIR & Oral Assessment Notes

* **What "Execution Parents" vs. "Dropped Files" Mean (Quick Mental Model):**
* Execution Parent: The file that launched/spawned your flagged file (looking backward in the attack chain: Who started this?).
* Dropped File: The file that your flagged file created/wrote to disk when it ran (looking forward in the attack chain: What did it bring inside?).


* **Why This Room Matters for Real L1/L2 SOC Work:** In a real incident, you almost never stop at a single hash or IP. You pivot: Hash → Execution Parents → Dropped Files → Communicating IP → Shared Malware Family → Published Threat Report. That turns two isolated alerts into a full kill-chain narrative (initial access, tooling, malware family, C2 infrastructure).
* **Oral Assessment Ready Answer (English):**
> "In the Invite Only lab, I started from a single escalated IP and SHA-256 hash in TryDetectThis2.0 and pivoted through the full relationship graph identifying the file's name and type, tracing its chronological execution parents and dropped files, and pivoting on the flagged IP to uncover the shared malware family. Finally, I correlated those IOCs with the original open-source threat report to extract the attacker's phishing technique, redirector platform, and Chrome cookie-stealing tool."
