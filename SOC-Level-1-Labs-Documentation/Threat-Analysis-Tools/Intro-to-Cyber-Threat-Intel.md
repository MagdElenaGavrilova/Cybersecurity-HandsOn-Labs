# Intro to Cyber Threat Intel

Introducing cyber threat intelligence and related topics, such as relevant standards and frameworks.

## Task 1: Introduction

### 1. Core Purpose of the Room

* Cyber Threat Intelligence (CTI) can sometimes feel abstract, so this room translates it into everyday SOC tasks:
* Enriching indicators (adding reputation, ownership, ASN, malware family, or campaign context).
* Triaging alerts (separating noise from real threats faster).
* Turning raw data into stories that matter (building evidence-backed incident narratives).


* **Shift in Mindset:** Move from "I recognise an IP address" to "I recognise why this IP address spells trouble and I can prove it."

### 2. Learning Objectives

* Understand what threat intelligence is and why it matters to SOC analysts.
* Know the threat intelligence lifecycle and the indicators to look for.
* Familiarise yourself with intelligence sharing using feeds and platforms.

### 3. Prerequisites

* Recommended path before starting: Cyber Security 101.

### Extra SOC / DFIR & Oral Assessment Notes

* **Data vs. Information vs. Intelligence (Classic CTI Pyramid):**
* **Data:** Raw, uncontexted observations (e.g., 185.220.101.4 appeared in a firewall log).
* **Information:** Processed/structured data (e.g., that IP is a known Tor exit node or appeared on 12 hosts).
* **Intelligence:** Actionable, analyzed context that informs decisions (e.g., an intrusion set is using that infrastructure for C2 against a specific sector, so you block, hunt, and prioritize containment).


* **Why "I Can Prove It" Matters in Triage & Interviews:** A single external blocklist hit is weak proof on its own. Strong CTI correlation ties an indicator to behavioral evidence (process trees, command lines, DNS/proxy timing, prior campaigns, or TTPs).
* **Oral Assessment Ready Answer (English):**
> "Cyber Threat Intelligence turns raw security observations into actionable, evidence-backed context for SOC analysts. Rather than stopping at recognizing an IP hash or domain, CTI helps you enrich indicators, prioritize alert triage, understand the intelligence lifecycle, and leverage feeds and sharing platforms to prove why an indicator is malicious and how to respond."



## Task 2: Cyber Threat Intelligence

### 1. Why CTI Matters to SOC Analysts (The 3 Core Questions)

When an L1 analyst starts a shift with 200+ alerts from benign scans to a suspicious PowerShell beacon CTI provides the context needed to make fast, confident decisions instead of guessing. In concrete terms, CTI answers three essential questions:

1. Who, or what, is on the other end of this alert indicator?
2. What was their behaviour in the past?
3. How does my organisation respond, and what should I do about it right now?

Answering these quickly (within minutes) buys crucial downstream time for the Incident Response (IR) team.

### 2. From Raw Data to Usable Intelligence

Information security distinguishes three layers that analysts move through via enrichment (rapid, methodical lookups across public, commercial, and internal sources):

| Layer | Definition | Alert-Queue Example | SOC L1 Action |
| --- | --- | --- | --- |
| Data | An unprocessed observable | 45.155.205.3 :443 | Capture the artefact. |
| Information | Data plus factual annotation | IP registered to Hetzner, first seen 2023-07-14 | Record attributes. |
| Intelligence | Analysed information that answers "so what?" | IP belongs to the current BumbleBee C2; block immediately | Escalate or suppress. |

Along this progression, three core labels are essential:

* **Indicator of Compromise (IOC):** Evidence that a breach has occurred (e.g., a C2 address in logs).
* **Indicator of Attack (IOA):** Evidence that a malicious action is currently underway (e.g., PowerShell launching an unknown service).
* **Tactics, Techniques, and Procedures (TTP):** An adversary's detailed methodologies, mapped to MITRE ATT&CK IDs and descriptions.

### 3. Indicator Types Essential to First-Line Triage

| Indicator Type | Example | First Resources for Enrichment | Associated IOA or TTP Example |
| --- | --- | --- | --- |
| IPv4 / IPv6 | 45.155.205.3 | WHOIS (ASN, allocation date), VirusTotal Relations, Shodan banner scan | IOA: Repeated SSH failures · TTP: T1110.003 (Password Guessing) |
| Domain / FQDN | malicious-updates[.]net | WHOIS age, RiskIQ or SecurityTrails passive-DNS, urlscan.io | IOA: Surge of DNS queries to a 24-hour-old domain |
| URL | hxxp://malicious-updates[.]net/login | URLhaus reputation, urlscan.io behaviour graph, Any.Run dynamic run (network off) | IOA: Browser POST to /gateway.php with payload |
| File Hash | e99a18c428cb38d5… | VirusTotal static & dynamic, Hybrid-Analysis, MalShare corpus | TTP: T1055 (Process Injection into regsvr32.exe) |
| E-mail Address | billing@evil-corp.com | MXToolbox header analysis, Have I Been Pwned | IOA: SPF failure plus recent domain registration |
| Local Artefact | HKCU\Software\Run\updater.exe | Sigma rules, EDR prevalence query, vendor knowledge base | TTP: T1060.001 (Registry Run Keys) |

**Actionable Tip:** Keep a browser bookmark folder or SIEM launcher panel that opens your favorite lookup tools with the highlighted indicator pre-populated saving ~30 seconds per alert compounds into hours saved every month.

<img width="1577" height="701" alt="general CTI examples " src="https://github.com/user-attachments/assets/677c4265-9d1f-4e9e-a0ed-772223b48bfd" />

---

### 4. Feeds vs. Platforms

Most SOCs ingest external intelligence rather than building everything in-house:

* **Feed:** A scheduled stream of indicators (in formats like CSV, JSON, STIX, or delivered via TAXII). Over-ingesting uncurated feeds causes alert fatigue and false positives.
* **Platform:** A structured repository that stores indicators, tracks enrichment, maps relationships, and enforces sharing permissions. Leading open-source examples are MISP and OpenCTI.
* **Best Practice:** Introduce feeds gradually, verify alignment with the organisation's threat model, and promote them into the platform only after measuring actionability so the platform remains the single source of truth.

### 5. The Four Sources of Cyber Threat Intelligence

Knowing an indicator's origin establishes credibility and supports legal review if blocking causes business disruption:

* **Internal telemetry:** SIEM logs, EDR detections, phishing-mailbox submissions (highest immediate relevance).
* **Commercial services:** Vendor premium feeds, paid sandboxes, closed-source analytics (high fidelity, may have licensing/sharing limits).
* **Open-source intelligence (OSINT):** AbuseIPDB, URLhaus, public blogs with IOCs, academic research (must be cross-confirmed before applying).
* **Communities & ISACs:** Sector-specific sharing lists with rich context (e.g., FS-ISAC for financial services).

### 6. The Four Threat Intelligence Classifications

* **Strategic intel:** High-level view of the threat landscape, trends, patterns, and emerging threats that impact business decisions (e.g., an annual ransomware report predicting data-wiping extortion in healthcare).
* **Tactical intel:** Assessments of adversary behaviours through TTPs (e.g., advisory notes detailing new T1059.005 Visual Basic abuse in malspam).
* **Operational intel:** Campaign-specific details about adversary motives, intent, and targeted critical assets (people, processes, technologies).
* **Technical intel:** Atomic indicators and artefacts such as IP addresses, domains, URLs, and file hashes related to an attack.

(In practice, L1 analysts escalate many Technical IOCs, document Tactical IOAs, and spot patterns that feed Operational reporting.)

### Task 2 Questions & Exact Answers

* **What does CTI stand for?**
* **Answer:** Cyber Threat Intelligence
* **Justification:** Defined directly in Task 1 and Task 2 as the core discipline translating raw security data into actionable context.


* **IP addresses, Hashes and other threat artefacts would be found under which Threat Intelligence classification?**
* **Answer:** *Technical intel*
* **Justification:** The text explicitly states: "Technical intel: Atomic indicators and artefacts such as IPs and hashes related to an attack."



### Extra SOC / DFIR & Oral Assessment Notes

1. **How to Remember the 4 Intel Types (Easy Mental Anchor):**
* Strategic → Executive / Board (Big picture, budgets, yearly trends).
* Operational → SOC Manager / IR Lead (Active campaigns, attacker motives, who is targeting us).
* Tactical → Detection Engineer / Threat Hunter (TTPs, MITRE ATT&CK, how they operate).
* Technical → L1 SOC Analyst / Firewall / EDR (IPs, hashes, domains, URLs atomic IOCs).



* **Oral Assessment Ready Answer (English):**
> "CTI moves raw observables from Data to Information to actionable Intelligence by enriching indicators like IPs, domains, URLs, hashes, emails, and registry artefacts. We distinguish between IOCs (evidence of compromise), IOAs (malicious behavior underway), and TTPs (adversary methodologies in MITRE ATT&CK). Threat intel is ingested via feeds into platforms like MISP or OpenCTI, sourced from internal telemetry, commercial vendors, OSINT, and ISACs, and classified into Strategic, Operational, Tactical, and Technical intelligence."



## Task 3: CTI Lifecycle

Cyber Threat Intelligence follows a six-phase intelligence lifecycle that transforms raw data into contextualised and action-oriented insights geared towards triaging security incidents.

<img width="813" height="771" alt="lifcycle CTI general" src="https://github.com/user-attachments/assets/a7e51afa-ce1b-4f1f-a640-cc0ddb49c61e" />

---

### 1. Traffic Light Protocol (TLP) Proper Sharing

Defined by FIRST.org, TLP is a four-colour labelling scheme that governs how widely threat intelligence may be shared:

| TLP Label | Sharing Boundary | Typical SOC L1 Behaviour |
| --- | --- | --- |
| TLP: CLEAR | No restriction | Post to the internal wiki or platform. |
| TLP: GREEN | Share with peer community, not publicly | Upload to MISP/Slack workspace restricted to partner SOCs. |
| TLP: AMBER | Organisation-wide; external sharing only with need-to-know clients | Keep within the company CTI platform; reference, do not copy, in tickets. |
| TLP: RED | Named recipients only | Store in an encrypted note; do not post to the ticketing system without clearance. |

**Key Rule:** The TLP label must always travel with the indicator into any platform or triage note. Violating a label can breach contractual obligations and erode trust with intelligence partners.

### 2. Intel Formats

* **STIX (Structured Threat Information Expression):** A JSON schema designed to describe and specify threat indicators, relationships, and context in a machine-readable format so analysts and tools can share and update findings consistently.

### 3. Scenario Premise

* **Asset:** Sensitive customer data stored in a PostgreSQL production database inside a segmented subnet.
* **Controls:** Fronted by a Next-Generation Firewall (NGFW) and monitored on-host by an EDR agent.
* **Goal:** Morning-shift L1 analyst Alex operationalises the 6-phase CTI lifecycle so controls react rapidly to emerging threats.

### 4. The Six Phases of the CTI Lifecycle

#### Step 1: Direction Defining the Mission

Alex meets with the CTI lead and database administrator to translate management's request into concrete intelligence requirements:

* **Primary asset:** PostgreSQL production database.
* **Business risk:** GDPR data-breach fines and loss of customer trust.
* **Available controls:** NGFW (IP/domain blocking) and EDR (hash-based file quarantine).
* **Initial CTI goal:** Block/alert on suspicious IPs at the firewall and detect known malicious file hashes at the EDR layer.
* **Measurable Questions (Success Criteria):**
* Q1: Which external IP addresses and domains are currently used to exploit PostgreSQL services or exfiltrate database records?
* Q2: Which malware families targeting PostgreSQL drivers or credentials are active this week, and what are their file hashes?



#### Step 2: Collection Assembling the Raw Material

Guided by Q1 and Q2, Alex gathers raw data from four sources and archives dated copies in STIX or CSV inside an S3 bucket (raw-intel) for reproducibility:

| Source | Rationale | Example Artefacts Collected |
| --- | --- | --- |
| Commercial feed (NGFW vendor) | Tailored to the same firewall models; high fidelity | 37 IPv4 addresses flagged as database-exfil C2 in the last 24 h |
| AbuseIPDB (OSINT) | Rapid, community-driven updates (tag: PostgreSQL-brute-force) | 15 IP addresses, 4 domains |
| Internal MISP | Historical view of past incidents | 2 SHA-256 hashes of PgSQL credential stealers |
| Vendor threat report (weekly) | Strategic insight distilled into technical IOCs | 1 new malware hash, 3 C2 domains |

#### Step 3: Processing Normalising and Correlating the Data

Raw feeds arrive in mixed formats, so Alex runs scheduled Python scripts to:

1. Normalise indicator syntax (compress IPv6, lowercase domains, strip subnet masks).
2. Correlate and deduplicate against the platform's existing indicator table (and spot contradictions such as old benign tags vs. new malicious labels).
3. Tag each entry with source, date, and TLP label.
4. Convert the final dataset into action-ready outputs:
* `firewall_blocklist.csv` (indicator, action, comments)
* `edr_hash_rules.yar` (YARA rule file for EDR hash blocking)



* **TLP Collision Rule:** If one IP appears as TLP: AMBER (NGFW feed) and TLP: CLEAR (AbuseIPDB), the stricter TLP (TLP: AMBER) always wins to prevent accidental disclosure.

#### Step 4: Analysis Turning Information into Judgement

To avoid false positives, Alex evaluates relevance and matching against the live environment:

* **Firewall indicators (Q1):** A 30-day Splunk cross-check shows one NGFW IP attempting (and failing) to open TCP 5432 (PostgreSQL) against the production subnet → applicability validated.
* **Hash indicators (Q2):** OpenCTI links the new hash to the PgSteal malware family; Any.Run confirms credential-dumping behaviour. Because the organisation uses the exact targeted ODBC driver, relevance is confirmed and priority is set high.
* **Confidence Grading:**

| Confidence | Source Agreement | Local Sightings | Action |
| --- | --- | --- | --- |
| High | Same IOC in ≥2 sources | ≥1 local attempt | Immediate block |
| Medium | Single trusted source | No local hits | Alert-only |
| Low | OSINT only | No context | Monitor for 14 days |

**Result:** 7 IP addresses and 1 hash meet High; the rest are queued as Medium for monitoring.

#### Step 5: Dissemination Getting Intelligence to the Right Consumers

Unused intelligence becomes shelfware, so Alex tailors outputs to each audience:

| Stakeholder | Format | Purpose |
| --- | --- | --- |
| Firewall team | CSV upload + change-ticket | Apply block rules; document risk and TLP |
| Endpoint team | YARA rule set in EDR console | Load rules into EDR policy |
| CTI platform | Indicator objects with full tags | Preserve history, support correlation, honour TLP |
| Management | 200-word summary in weekly cyber-risk memo | Show ROI of the CTI process |

#### Step 6: Feedback Measuring and Refining the Cycle

Two weeks later, Alex measures KPIs against baseline:

| KPI | Baseline | After First Cycle |
| --- | --- | --- |
| Median dwell time of PgSQL brute-force IPs | 48 h | 0 h (pre-emptive block) |
| False-positive rate on new blocks | — | 0% (none revoked) |

Because the outcome meets the Direction objectives, management approves expanding the next sprint (e.g., adding DNS tunnelling IOCs for the same asset group). Alex updates the Direction document, closing the loop.

### Task 3 Questions & Exact Answers

* **At which phase of the CTI lifecycle is data converted into usable formats through sorting, organising, correlation and presentation?**
* **Answer:** Processing
* **Justification:** In Step 3: Processing, raw feeds are normalised, correlated, deduplicated, tagged, and converted into usable action files (`firewall_blocklist.csv`, `edr_hash_rules.yar`).


* **During which phase do security analysts get the chance to define the questions to investigate incidents?**
* **Answer:** Direction
* **Justification:** In Step 1: Direction, analysts define the mission, intelligence requirements, and measurable questions (Q1 and Q2) that steer collection and analysis.



### Extra SOC / DFIR & Oral Assessment Notes

1. **Easy Mnemonic for the 6 CTI Lifecycle Phases (D-C-P-A-D-F):**
* Direction = Ask the right questions
* Collection = Gather raw data
* Processing = Normalise, deduplicate, correlate, convert formats
* Analysis = Validate relevance, grade confidence, turn info into judgement
* Dissemination = Deliver tailored intel to each stakeholder
* Feedback = Measure KPIs and refine the next cycle



* **Oral Assessment Ready Answer (English):**
> "The CTI lifecycle follows six continuous phases: Direction (defining assets, risks, and measurable questions), Collection (gathering feeds and internal telemetry), Processing (normalising, correlating, deduplicating, resolving TLP collisions where the stricter label wins and converting into formats like STIX, CSV, or YARA), Analysis (cross-checking against internal logs like Splunk and grading confidence), Dissemination (delivering tailored outputs to firewall, EDR, platform, and management teams), and Feedback (measuring KPIs like dwell time and false-positive rate to improve the next cycle)."



## Task 4: CTI Standards & Frameworks

### 1. Why Standards & Frameworks Matter

* Standards and frameworks provide structure to rationalise the distribution and use of threat intelligence across industries.
* They establish common terminology, making collaboration and communication faster and clearer between analysts, vendors, teams, and auditors.

### 2. MITRE ATT&CK

* Acts as a common label / "Rosetta Stone" for adversarial behaviour every technique gets a standardized ID (e.g., T1059.001 PowerShell, T1048.003 DNS tunnel, T1071.001 web-based C2).

1. **How an L1 Analyst Uses It in 3 Steps:**
* Match the behaviour observed in the alert to a tactic/technique pair.
* Write the ID in the triage note (e.g., "Observed T1071.001 (web-based C2) against FINANCE-TRYHATME-00").
* Hand the note to Level 2 or Incident Response so they immediately know which mitigations and threat-actor profiles apply.



### 3. MITRE D3FEND

* While ATT&CK catalogues how adversaries attack, D3FEND catalogues how defenders respond (mapping to defensive tactics such as Credential Hardening or Data Obfuscation).

1. **Practical L1 Example:**
* Your proxy triggers a T1048.003 DNS tunnel alert.
* You look up the matching defensive technique in D3FEND: D3-NTDN (DNS request analysis).
* You add a practical control from D3FEND such as blocking extensive TXT records and alerting on uncommon query entropy to your ticket's "next actions" field (supplying a mitigation, not just a diagnosis).



### 4. Cyber Kill Chain (Lockheed Martin)

Breaks an adversary's attack into 7 sequential phases so analysts can identify at which stage an activity occurred:

| Phase | Purpose | Examples |
| --- | --- | --- |
| Reconnaissance | Obtain information about the victim and plan tactics | Harvesting emails, OSINT, social media, network scans |
| Weaponisation | Engineer malware based on the attack's needs and intent | Exploit paired with a backdoor, malicious Office document |
| Delivery | Transmit the malware to the victim's system | Email, web links, USB |
| Exploitation | Exploit vulnerabilities to execute code or create scheduled jobs for persistence | EternalBlue, Zerologon |
| Installation | Install malware and tools to maintain access | Password dumping, backdoors, remote access trojans (RATs) |
| Command & Control (C2) | Remotely control the host, deliver more malware, move laterally, elevate privileges | Empire, Cobalt Strike |
| Actions on Objectives | Fulfil the attacker's intended goals: financial gain, espionage, data exfiltration | Data encryption, ransomware, public defacement |

Over time, the Cyber Kill Chain has been expanded alongside frameworks like ATT&CK into the Unified Kill Chain.

<img width="1498" height="811" alt="Cyber Kill Chain" src="https://github.com/user-attachments/assets/7b9fed70-8ae1-4089-ba82-c43385574cef" />

---

### 5. CVEs, CVSS, and the NVD

SOC queues contain nearly as many vulnerability notifications as malware alerts. Three core standards help organise them:

* **CVE (Common Vulnerabilities and Exposures):** Provides a unique catalogue number for each discovered vulnerability (e.g., CVE-2023-4863).
* **CVSS (Common Vulnerability Scoring System):** A 0–10 severity scale with temporal and environmental modifiers.
* **NVD (National Vulnerability Database):** The canonical repository that links CVE numbers to CVSS scores, exploits, and affected products.

### 6. Sharing and Processing Intel: STIX & TAXII

* **STIX (Structured Threat Information Expression):** The structured JSON schema for describing threat information, indicators, and relationships.
* **TAXII (Trusted Automated eXchange of Indicator Information):** A set of secure APIs used to exchange threat intelligence in near real-time for detection, prevention, and mitigation.
* Supports two sharing models:
1. **Collection:** Threat intel is collected and hosted by a producer (consumers pull from it).
2. **Channel:** Threat intel is published to users from a central server (publish/subscribe model).


* **Benefits vs. Risks of Sharing:**
* **Benefits:** Near-real-time feeds shorten the gap between another organisation's incident and your own defenses, while community contributions build reciprocal trust.
* **Risks / Limits:** Privacy laws, customer NDAs, or internal competitive data may forbid disclosure—and sharing certain IOCs too early can tip off adversaries that their campaign has been detected.





### Task 4 Questions & Exact Answers

* **What sharing models are supported by TAXII?**
* **Answer:** Collection and Channel
* **Justification:** The text states directly: "It supports two sharing models: Collection, which ensures threat intel is collected and hosted by a producer, and Channel, which publishes threat intel to users from a central server."


* **When an adversary has obtained access to a network and is extracting data, what phase of the kill chain are they on?**
* **Answer:** Actions on Objectives
* **Justification:** In the Cyber Kill Chain table, Actions on Objectives is explicitly defined as fulfilling the attacker's intended goals: "financial gain, corporate espionage, and data exfiltration."



### Extra SOC / DFIR & Oral Assessment Notes

* **Quick Contrast to Remember for Oral Exams:**
* ATT&CK = What the attacker does (Offense / TTPs).
* D3FEND = How the defender counters it (Defense / Mitigations).
* STIX = The language/format (JSON schema).
* TAXII = The transport/delivery (APIs using Collection or Channel models).
* CVE = The ID · CVSS = The 0–10 score · NVD = The database linking them.


* **Oral Assessment Ready Answer (English):**
> "CTI standards give defenders a shared vocabulary. MITRE ATT&CK labels adversary TTPs (like T1048.003), while D3FEND maps those techniques to concrete mitigations (like D3-NTDN DNS request analysis). Lockheed Martin's Cyber Kill Chain breaks attacks into seven stages from Reconnaissance to Actions on Objectives where data exfiltration occurs. For vulnerabilities, CVE identifies the flaw, CVSS scores its severity from 0 to 10, and the NVD links them together. Finally, threat intelligence is formatted in STIX (JSON) and exchanged via TAXII APIs using Collection and Channel sharing models, while respecting legal, NDA, and operational-security limits."



## Task 5: Practical Analysis

### 1. Published Threat Reports (Dissemination Phase)

* As part of the Dissemination phase of the CTI lifecycle, threat intelligence is distributed to organisations through published threat reports.
* These reports are created by technology and security companies researching emerging and actively used threat vectors, consolidating information for all suitable stakeholders (from executives to L1 SOC analysts).
* Notable examples mentioned in the room: Mandiant and Palo Alto Unit42.

### 2. Lab Objective & Setup

1. Click the green View Site button inside Task 5 to open the Static Site Lab.
2. On the right panel, navigate through the security monitoring tool (logs/alerts).
3. Extract the threat details from the alerts/events and use them to build the threat profile in the interactive interface.

### Step-by-Step Practical Workflow

1. **What was the source email address?**
* Look through the email / phishing or security monitoring logs for the sender email address that initiated the attack.
* **Answer:** vipivillain@badbank.com

<img width="1219" height="845" alt="email " src="https://github.com/user-attachments/assets/1c1c22c0-8128-4250-a9fb-19068371b444" />

---

2. **What was the name of the file downloaded?**
* Look on downloaded file name inside the message alert.
* **Answer:** flbpfuh.exe

<img width="1219" height="845" alt="file download" src="https://github.com/user-attachments/assets/00747eaf-b830-4a28-a592-58fa3ceafb52" />

---

3. **Build the Threat Profile & Retrieve the Flag**
* Fill in all required threat-profile fields in the static site (combining the indicators, email, file, and adversary behaviour you observed in the monitoring tool).
* Threat Actor Extraction IP Address? → 91.185.23.222
* Threat Actor Email Address? → vipivillain@badbank.com
* Malware Tool? → flbpfuh.exe
* User Victim Logged Account? → Administrator since the Jun 13 11:48 log shows the attacker logging on as Administrator right after John Doe logged off)
* Victim Email Recipient? → John Doe
* **Answer:** THM{NOW_I_CAN_CTI}



### Extra SOC / DFIR & Oral Assessment Notes

* **How This Connects the Whole CTI Room:** In this simplified engagement, you walk through Collection (reading monitoring logs), Analysis (extracting the source email and downloaded file and mapping the adversary), and Dissemination (filling out the structured threat profile just like a mini Mandiant/Unit42 report).
* **Oral Assessment Ready Answer (English):**
> "In the Dissemination phase, security vendors like Mandiant and Palo Alto Unit42 publish threat reports that consolidate emerging threat vectors for stakeholders. In Task 5's practical lab, we simulate this by reviewing security monitoring logs to extract the initial source email address and downloaded payload filename, then assembling them into a structured threat profile."
