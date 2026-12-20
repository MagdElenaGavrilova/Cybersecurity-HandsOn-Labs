# IP and Domain Threat Intel

A look into enriching IP and domain insights with open source threat intelligence.

## Task 1: Introduction

### 1. Core Concept: verify → enrich → decide

* Security Operations (SOC) runbooks revolve around the exact same three-step workflow: verify → enrich → decide.
* IP and domain enrichment is a core skill every L1 SOC analyst must have.
* In this room, you will pivot on:
* Geolocation (country/region of the IP)
* ASNs (Autonomous System Numbers) (who owns and operates the IP block e.g., ISP, cloud provider, bulletproof host)
* Open-service footprints (exposed ports, banners, running services)
* DNS records (A, AAAA, MX, TXT, NS, passive DNS history)


* **Goal:** Decide whether an IP or domain indicator is malicious or not, and gather additional context about the attack.

### 2. Learning Objectives

* Enrich domains with WHOIS age, DNS records, and TLS details.
* Learn the concepts of ASNs and geolocation for SOC triage.
* Spot red-flag services using VirusTotal, Shodan, and Censys.
* Detect VPN, proxy, and Tor exit nodes with IP2Proxy and Spur.
* Correlate signals across sources instead of trusting one single verdict.

### 3. Prerequisites

* Intro to Cyber Threat Intel
* File and Hash Threat Intel

### 4. Practice / Lab Setup

* Before starting, download the archive with the exported threat intel attached to Task 1 (Download Task Files).
* **Why offline files matter:** Live threat intelligence changes daily, so an IP or domain you query today may look different tomorrow using the exported archive guarantees consistent data for the exercises.

### Extra SOC / DFIR & Oral Assessment Notes

* **Why Multi-Source Correlation Beats a Single Verdict:** A clean IP reputation on one tool does not mean it is safe (it could be a freshly spun-up VPS).
* Conversely, a flagged IP might just be a shared cloud/CDN address or a benign VPN exit node.
* Combining WHOIS age + ASN/hosting type + open ports (Shodan/Censys) + DNS/TLS history + anonymization status (IP2Proxy/Spur) gives you high-confidence proof before blocking or escalating.


* **Oral Assessment Ready Answer (English):**
> "IP and domain enrichment sits in the 'enrich' phase of the SOC runbook (verify → enrich → decide). As an L1 analyst, I pivot across geolocation, ASNs, WHOIS age, DNS records, TLS certificates, open-service footprints on Shodan and Censys, and VPN/proxy/Tor checks via IP2Proxy and Spur correlating multiple sources rather than relying on a single verdict to prove whether an indicator is malicious and understand the attack context."



## Task 2: Domain Enrichment

### 1. Resolving DNS Domains

* Every time a user clicks a link or a system resolves a hostname, DNS (Domain Name System) translates human-friendly domain names (like tryhackme.com) into IP addresses that machines understand.
* Common lookup tools: nslookup.io and dnschecker.org.

### 2. Key DNS Records & WHOIS/RDAP

| Record / Tool | What It Shows | What SOC Analysts Look For |
| --- | --- | --- |
| A / AAAA Records | Maps a domain to IPv4 (A) and IPv6 (AAAA) addresses. | Reveals hosting provider (e.g., AWS, Vercel CDN). You then pivot on the resolved IP to check if it ties to known APT infrastructure or an active campaign. |
| TXT Records | Arbitrary text metadata, including mail security (SPF/DKIM) and SaaS/tool verification. | Legitimate domains show expected providers (e.g., Google Workspace, Zapier, valid SPF). Attack infrastructure often has empty TXT records, suspicious SPF rules, or faked DKIM signatures (common in phishing). |
| WHOIS / RDAP | Registrar, registration date, expiry date, and domain age (RDAP is gradually replacing legacy WHOIS). | Age is a top signal: legitimate brands stay registered for years (e.g., ~10 years), while malicious domains are rotated/taken down quickly and often live for only a few days to a few months. |

### 3. Attack Techniques Using DNS

* **CDN Abuse:** Attackers route malicious traffic through legitimate Content Delivery Networks (CDNs) like Cloudflare, Akamai, or Fastly to hide the real origin server.
* If an A record points to a CDN IP range, the IP itself tells you very little because the same IP fronts thousands of legitimate and malicious sites simultaneously.


* **Typosquatting:** Relies on visual similarity to trick users (e.g., tryhakme[.]com, micros0ft[.]net).
* Treat look-alike domains of known brands as high risk though note that companies sometimes register obvious typos of their own domains defensively, so a typosquat resolving to the legitimate brand is not necessarily malicious.


* **IDN (Internationalized Domain Name) / Homograph Attacks:** Abuses non-ASCII characters by substituting Cyrillic or Greek letters that look identical to Latin ones (e.g., tryhаckme[.]com using a Cyrillic а instead of Latin a).
* The domain looks identical to humans, but resolves completely differently.
* Detection tip: Convert the domain to Punycode (xn-- form) using a tool like punycoder.com. If the output starts with xn--, it contains non-ASCII characters and requires immediate scrutiny.



### SOC Practice: purematrixa[.]com (Alert Date: June 1, 2026)

Because live domain intelligence changes over time, use the attached PDF reports from Task 1's archive to answer both questions accurately:

1. **Which CDN does the purematrixa[.]com domain use?**
* Open the DNS / A / NS report PDF for purematrixa[.]com.
* Check the name servers (NS), CNAME, or IP owner/ISP for the resolved A/AAAA records (common CDNs: Cloudflare, Akamai, Fastly, CloudFront, etc.).
* **Answer:** Cloudflare


2. **According to the report, how old was the domain when SIEM raised an alert? (Answer Example: 2 years old)**
* Open the WHOIS / RDAP PDF report for purematrixa[.]com.
* **Answer:** 1 days old

<img width="1124" height="837" alt="1 days old" src="https://github.com/user-attachments/assets/5b2efad7-d860-4d2e-9bf2-83c5ef2701ad" />

---

### Extra SOC / DFIR & Oral Assessment Notes

1. **How to Remember the 3 DNS Evasion Tricks:**
* CDN Abuse → Hides the real origin IP behind Cloudflare/Akamai/Fastly.
* Typosquatting → Visual look-alikes (micros0ft[.]net).
* IDN / Homograph → Non-ASCII character swaps (check for xn-- Punycode).



* **Oral Assessment Ready Answer (English):**
> "When enriching a suspicious domain like purematrixa[.]com, I inspect A/AAAA records to identify hosting or CDN abuse, TXT records for mail-security anomalies (SPF/DKIM), and WHOIS/RDAP to check domain age since malicious domains are often newly registered. I also watch for typosquatting and IDN homograph attacks by checking Punycode for the xn-- prefix."



## Task 3: IP Enrichment

### 1. Why IP Enrichment Matters in the SOC

* Most SIEM and EDR alerts contain at least one IP address.
* Without enrichment, analysts risk two costly mistakes:
* **Overreacting:** Blocking legitimate shared infrastructure (e.g., a CDN edge or a multi-tenant cloud IP).
* **Underreacting:** Ignoring a real Command-and-Control (C2) server.


* **Two Fast L1 Baseline Checks:**
* AbuseIPDB: Shows whether the IP has been reported for port scans, brute-force attacks, or other abuse.
* VirusTotal: Provides overall IP reputation and community comments (often naming specific C2 frameworks, malware families, or campaigns).


* **SOC Rule of Thumb:** If an IP is not inside a CDN range, even 1 detection should be treated as a risky indicator worth investigating.

### 2. Autonomous Systems (AS) & ASNs

* An Autonomous System (AS) is a collection of IP prefixes under a single organization's control, identified by a unique Autonomous System Number (ASN).
* BGP.Tools provides deep visibility into who operates an ASN and its primary purpose.

| ASN Category | Example | SOC Risk & Interpretation |
| --- | --- | --- |
| Residential ASNs | AS124888 (Vodafone) | Alerts may indicate VPN usage or compromised consumer devices (home routers, IoT). |
| Server Hosting | AS215439 (PLAY2GO) | Highest risk role frequently rented by adversaries to host payloads and C2 infrastructure. |
| Cloud / CDN ASNs | AS16509 (Amazon AWS) | Shared by both legitimate businesses and attackers requires deeper analysis (ports, certs, DNS history, behavior). |

### 3. Geolocation (GeoIP)

* Tools like ipinfo.io and iplocation.net complement ASN lookups.
* **Accuracy note:** Country-level geolocation is generally reliable, while city-level accuracy is unreliable.
* **Two Core SOC Use Cases:**
* User logon analysis (Impossible Travel / Anomaly): A US-based employee logging in from the Netherlands signals potential account compromise.
* Network traffic analysis: For a local European company, outbound connections to unexpected regions (e.g., Vietnam) warrant immediate scrutiny.



### SOC Practice: 2[.]58[.]56[.]50 (Suspected C2 Server)

Because IP ownership and hosting change rapidly, use the attached PDF reports from Task 1's archive to answer all four questions:

1. **What country does the malicious IP resolve to?**
* Check the GeoIP / Country field in the attached VirusTotal or IP info PDF report for 2[.]58[.]56[.]50.
* **Answer:** Netherlands


2. **Looking at VirusTotal comments, what C2 server is hosted behind the IP?**
* Open the Community / Comments section of the attached VirusTotal PDF report for 2[.]58[.]56[.]50 and note the exact C2 framework/server named there.
* **Answer:** Remcos

<img width="1089" height="802" alt="remcos community c2" src="https://github.com/user-attachments/assets/1f9b7fbe-a4ee-499a-804f-99527042f71a" />

---

3. **What Autonomous System does the IP belong to? (Full name)**
* Check the ASN / AS Owner line in the attached BGP.Tools or VirusTotal PDF report and enter the full organization/AS name.
* **Answer:** 1337 Services GmbH

<img width="1824" height="879" alt="autonamous system " src="https://github.com/user-attachments/assets/979e236f-fd8f-4a5a-9c21-2a897f170392" />

---

4. **What two tags does BGP.Tools attribute to the ASN? (Tag1, Tag2)**
* Open the attached BGP.Tools PDF report for that ASN and copy the two classification tags displayed (comma-separated, matching the exact order/wording in the report).
* **Answer:** Server Hosting, Tor Services

<img width="577" height="328" alt="server hosting top services " src="https://github.com/user-attachments/assets/81e8c513-680c-47f0-8048-73316c6fee2c" />

---

### Extra SOC / DFIR & Oral Assessment Notes

* **How to Combine IP Enrichment Signals in a Ticket:** Never block or escalate on GeoIP alone. Pair Reputation (AbuseIPDB + VirusTotal detections/comments) + Infrastructure Role (Residential vs. Hosting vs. Cloud/CDN ASN via BGP.Tools) + Geographic Context (does this company normally talk to that country?).
* **Oral Assessment Ready Answer (English):**
> "When triaging a suspicious IP like 2[.]58[.]56[.]50, I follow verify → enrich → decide: first I check AbuseIPDB and VirusTotal (including community comments) for reputation and known C2 attribution noting that even one detection outside a CDN range is a red flag. Then I look up the ASN on BGP.Tools to see whether it is a residential ISP, a high-risk server host, or a shared cloud/CDN, and pair that with country-level GeoIP to assess whether the traffic fits the organization's normal baseline."



## Task 4: Service Exposure

### 1. Why Exposed Services Matter (Two SOC Angles)

When you check what ports and services are open on an IP, you use that information from two different perspectives:

* **Victim's Public IP:** Helps you figure out how the attacker got in (for example, if SSH is exposed to the internet, that is a likely initial entry point).
* **Attacker's IP:** Helps you understand the IP's role. If it runs outdated services or exposes RDP, the host itself was likely compromised and is being used by attackers as a jump point (pivot/staging server).

### 2. Shodan Reconnaissance

* **What it is:** A search engine that indexes internet-connected devices and services, showing open ports, running services, and configurations.
* **How to use it:** Paste the IP address (e.g., 69[.]197[.]185[.]26, defanged when documented in reports) into the Shodan search bar.
* **Two key things to extract:**
* Open Ports: The first fingerprint of exposure (e.g., Nginx, Rsync—both can be targeted by threat actors).
* Service Banners: Text headers returned by the service that hint at exact software versions. Old version = usually a vulnerable version.



### 3. Censys Search (censys.io)

* **What it is:** A strong alternative/complement to Shodan for Blue Teams.
* **Why analysts love it:** It often discovers exposed services on non-standard ports (for example, 56003/SSH instead of the default port 22) and offers advanced search capabilities (some features require an account).

### 4. TLS Certificates (Gold Mine for Enrichment)

Any IP exposing HTTPS presents a TLS certificate.

* **Tools:** crt.sh (often overloaded/unavailable), Censys, or SSL Shopper.
* **Three key certificate fields to inspect:**

| Field | What to Look For | Red Flag / SOC Meaning |
| --- | --- | --- |
| Issuer | Who signed the certificate? | A self-signed certificate (issuer = subject) is a strong indicator worth investigating immediately. |
| Validity | When was it created and when does it expire? | Newly-created or unusually long-lived certificates (e.g., multi-year/10-year certs) often indicate malware/C2 infrastructure. |
| Subject | Who/what is the certificate issued to? | On self-signed certificates, the Subject can literally leak the software/framework behind HTTPS (e.g., pfSense, or a known C2 server default). |

### SOC Practice: 64[.]89[.]160[.]44

Because Shodan and Censys only retain historical snapshots for a few weeks, use the attached screenshots from Task 1's downloadable archive to answer all four questions:

1. **What remote access service is exposed?**
* Look at the open ports/services list in the Shodan / Censys screenshot for 64[.]89[.]160[.]44. Common remote access services are SSH (port 22 or a non-standard port), RDP (port 3389), VNC (port 5900), or Telnet (port 23).
* **Answer:** RDP

<img width="822" height="221" alt="rdp" src="https://github.com/user-attachments/assets/b6ca93a4-b433-4b04-a238-7dab7efe9042" />

---

2. **How many ports have been identified as open on the server?**
* Count the total number of open ports shown in the screenshot (or read the port summary count at the top of the Shodan/Censys view). In the previous screenshoot you can see 9 ports are open
* **Answer:** 9

3. **One of the exposed services leaks an active C2 server! What is the name of that C2? (E.g., Cobalt Strike)**
* Check the service banner, HTTP/HTTPS header, or TLS certificate Subject/Issuer field in the screenshot for the C2 framework name (e.g., Cobalt Strike, Sliver, Havoc, Mythic, Brute Ratel, Metasploit, etc. copy the exact name shown).
* **Answer:** AsyncRAT

<img width="596" height="385" alt="asyncrat" src="https://github.com/user-attachments/assets/1528fccf-d836-471f-9ba2-437ea36564b7" />

---

4. **For how many days is the C2 server's certificate valid?**
* Look at the TLS certificate Validity dates (Not Before and Not After) in the screenshot and calculate the exact number of days between them.
* **Answer:** 3935

<img width="633" height="561" alt="days valid" src="https://github.com/user-attachments/assets/08d674be-4e79-4784-8727-f42a871a3bc3" />

---

### Extra SOC / DFIR & Oral Assessment Notes

* **Simple Analogy (so Shodan, Censys, and TLS click easily):** Shodan & Censys are like walking around the outside of a building and checking which doors and windows are unlocked (open ports) and reading the nameplate on each door (service banners).
* A TLS certificate is like the building's ID badge if it is homemade (self-signed), printed yesterday (newly created), or literally has the hacker's tool name written on it (Subject), you have high-confidence proof of C2 infrastructure.


* **Oral Assessment Ready Answer (English):**
> "When assessing service exposure on a flagged IP like 64[.]89[.]160[.]44, I use Shodan and Censys to identify open ports (including non-standard ports), service banners, and outdated software which tell me how a victim was breached or whether an attacker's host is a compromised jump point. For HTTPS services, I inspect the TLS certificate's Issuer (watching for self-signed certs), Validity period (newly created or unusually long-lived), and Subject, which frequently leaks the underlying software or active C2 framework."



## Task 5: VPN Detection

### 1. Why VPN Detection Matters in the SOC

* Attackers routinely use commercial VPNs (like ProtonVPN, NordVPN, Mullvad) to mask their real location and spoof the victim's country, city, and even user-agent.
* If you see an off-hours Microsoft 365 login from the "same city and same user-agent," closing it immediately as a False Positive is a classic trap.
* **The SOC's core question:** Is this actually the real user, or someone hiding behind a VPN/proxy/Tor exit node?

### 2. Key Tools: IP2Proxy and Spur

* IP2Proxy and Spur are two essential threat-intel resources for labeling:
* VPN exit nodes
* Proxies (residential/commercial)
* Tor exit nodes


* Both offer a free tier for personal use, though in a production SOC you ideally integrate a paid subscription directly into the SIEM so every authentication alert is automatically enriched.
* **Rule of thumb:** Once an IP is flagged as a VPN node, you cannot trust its geolocation an attacker in another country can trivially appear to be in London, Frankfurt, or New York.

### 3. Complete L1 SOC Analyst Workflow (Domain + IP)

This is the room's master checklist for triaging indicators (note that steps can be skipped or reordered depending on the alert):

* **Investigate the Domain:**
* Does it look legit? Any signs of typosquatting or IDN look-alikes?
* What is its reputation? Is it a known malicious domain?
* When was it registered? Newly registered domains are suspicious.
* Resolve the domain to an IP and pivot into the IP workflow below.


* **Investigate the IP:**
* Is it a CDN range? If yes, don't waste time blocking/chasing the shared CDN IP alone.
* What is its reputation? Check VirusTotal, AbuseIPDB, etc.
* Where is it located and is it a VPN node? Does it match the alert? (e.g., a US-based user logging in from Asia is anomalous.)
* What AS type does it belong to? Does it match the alert? (e.g., employees are not expected to log in from cloud/VPS hosting.)



### Task 5 Questions & Exact Answers

* **A London-based user logs in from a London IP address. You can confirm the IP belongs to a Mullvad VPN provider. Would you raise the alarm and prioritize the alert (Yea/Nay)?**
* **Answer:** Yea
* **Justification:** Even though the GeoIP matches the user's normal city (London), Mullvad is a known privacy VPN provider. Because you cannot trust geolocation behind a VPN, an attacker anywhere in the world could be spoofing a London exit node to bypass impossible-travel detections. This warrants prioritization and verification (e.g., contacting the user or checking MFA/session anomalies).


* **Same scenario, but the IP doesn't match any VPN providers. Would you close the alert as a False Positive then? (Yea/Nay)**
* **Answer:** Nay
* **Justification:** Just because an IP is not flagged by IP2Proxy/Spur does not prove it is legitimate. You should never close an alert solely because it isn't a known VPN:
* It could be a newly spun-up or unlisted VPN/proxy, a residential proxy, or a compromised home router in the same city.
* The user's credentials could be compromised by an attacker actually located in London.
* You still need to correlate additional context: check the ASN type (is it a cloud host instead of a residential ISP?), check VirusTotal/AbuseIPDB reputation, review login time/MFA logs, and examine post-login activity (inbox rules, mass downloads, unusual apps).





### Extra SOC / DFIR & Oral Assessment Notes

* **How to Explain This Simply in an Oral Exam:** "Commercial VPNs like Mullvad or ProtonVPN let attackers spoof a victim's exact city, defeating basic GeoIP checks. I use IP2Proxy and Spur to flag VPN, proxy, and Tor exit nodes if it matches a VPN provider, I prioritize the alert because the geolocation can't be trusted. Even if it doesn't match a known VPN, I never automatically close it as a false positive; I still check the ASN type, IP reputation, login timing, and user behavior because it could be an unlisted proxy, a compromised local device, or an attacker in the same region."

## Task 6: Challenge = Investigation Breakdown

### 1. Scenario & Target

* **Situation:** An APT group has struck your company, and the Incident Response (IR) team is investigating. As an L1 analyst, you are enriching the malicious domain raytracingengine[.]com to map out the attacker's underlying infrastructure.
* **Why You Should Check the Attached Incident Report:** Attacker infrastructure is short-lived and often taken down within days. Even if online tools (nslookup.io, whois.domaintools.com, VirusTotal, Shodan, Censys) return empty or changed data, the attached incident report (from Task 1's downloadable archive) contains the exported snapshot from the time of the attack.

### Step-by-Step Guide to Answering All 5 Questions

1. **What IP does the domain resolve to?**
* Where to look: Check the DNS A record section of the incident report (or VirusTotal Relations → Resolved IPs).
* **Answer:** 35.188.105.97

<img width="967" height="817" alt="ip challenge who is" src="https://github.com/user-attachments/assets/205f1560-0a81-4fe8-8a9c-3636d36e1568" />

---

2. **What cloud provider did the attacker use? (E.g., Amazon Cloud)**
* Where to look: Pivot on the resolved IP and check the ASN / AS Owner / ISP / Hosting Provider field in the BGP.Tools, ipinfo.io, or VirusTotal section of the incident report.
* Match the example style (two words like Amazon Cloud, Google Cloud, Digital Ocean, etc., matching the exact name in the report).
* **Answer:** Google Cloud

<img width="1117" height="578" alt="virus total provider" src="https://github.com/user-attachments/assets/0f69f9a3-6456-40a8-b8e7-cb23c3ab2a33" />

---

3. **What country is the malicious server located in? (E.g., France)**
* Where to look: Check the GeoIP / Country field in the IP enrichment section of the incident report.
* Enter the full country name (e.g., Germany, Netherlands, United States), not the two-letter ISO code.
* **Answer:** United States

<img width="1859" height="891" alt="united states challenge" src="https://github.com/user-attachments/assets/ee541dd7-91b0-48d4-80bc-3716d50c42ce" />

---

4. **When was the malicious domain name created? (E.g., 24.05.2026)**
* Where to look: Open the WHOIS / RDAP section for raytracingengine[.]com and find the Creation Date / Registered On timestamp.
* **Answer:** 21.02.2026

<img width="1365" height="620" alt="date registered" src="https://github.com/user-attachments/assets/a9ff452c-a525-4783-adc0-f656776f9589" />

---

5. **According to the exposed service, what is the attack server's OS?**
* Where to look: Check the Shodan / Censys section for the resolved IP specifically the service banner (for example, an SSH or HTTP banner often leaks the OS distribution directly, such as Ubuntu or Debian, or Windows).
* **Answer:** Linux

<img width="1877" height="925" alt="censys OS Linux" src="https://github.com/user-attachments/assets/9360b989-ea92-4a35-8b68-086f60105f4f" />

---

### Question-by-Question Checklist

| # | Question | Evidence Source (Incident Report) | Format Reminder |
| --- | --- | --- | --- |
| 1 | Resolved IP | DNS A record / Passive DNS | Check normal vs. defanged ([.]) |
| 2 | Cloud provider | ASN / AS Owner / ISP | e.g., Amazon Cloud |
| 3 | Server country | GeoIP (ipinfo.io / VT / Shodan) | Full country name (e.g., France) |
| 4 | Domain creation date | WHOIS / RDAP Creation Date | DD.MM.YYYY (e.g., 24.05.2026) |
| 5 | Attack server OS | Shodan / Censys service banner | OS name shown in banner (e.g., Ubuntu) |

### Extra SOC / DFIR & Oral Assessment Notes

* **How to Present a Challenge Like This in an Interview / Oral Review:** "When enriching an APT-linked domain like raytracingengine[.]com, I follow the verify → enrich → decide workflow: I first resolve the domain to its IP via DNS A records and check WHOIS/RDAP for domain age to confirm whether it's newly registered infrastructure. Then I pivot onto the resolved IP to identify the cloud/hosting provider (ASN), country-level GeoIP, and exposed services/banners via Shodan or Censys to fingerprint the server's OS and role. Because attacker infrastructure is rotated quickly, I rely on archived/passive intel when live lookups go dark."

## Task 7: Conclusion

### 1. Core Summary

* This room taught you how to turn a raw IP address or domain into actionable threat intelligence that an L1 SOC analyst can actually act on during alert triage.
* **Core enrichment pillars covered:**
* WHOIS / RDAP: Ownership, registrar, and domain age (newly registered domains are a major red flag).
* ASN Lookups (BGP.Tools): Identifying who owns the network block (residential ISP, high-risk server host, or shared cloud/CDN) and what else lives there.
* DNS Records (A/AAAA, TXT): Resolving hosting/CDN infrastructure, checking mail-security records (SPF/DKIM), and spotting typosquatting or IDN homograph (xn--) attacks.
* Service Exposure & TLS Certificates (Shodan, Censys, crt.sh): Checking open ports, service banners (outdated software, OS), and certificate fields (Issuer, Validity, Subject) to uncover hidden services or active C2 frameworks.
* Anonymization Checks (IP2Proxy, Spur): Detecting VPN, proxy, and Tor exit nodes so you don't blindly trust spoofed GeoIP locations.


### Extra SOC / DFIR & Oral Assessment Notes

1. **Complete End-to-End Recap (verify → enrich → decide):**
* Domain: Check visual legitimacy (typosquatting / xn-- Punycode), registration age (WHOIS/RDAP), DNS records (A/AAAA/TXT), and resolve to IP.
* IP Reputation & Network: Check if it's a CDN, review VirusTotal & AbuseIPDB (including comments), inspect ASN type on BGP.Tools, and verify country-level GeoIP.
* Exposure & Anonymization: Check open ports, banners, and TLS certificates on Shodan/Censys, and verify VPN/proxy/Tor status via IP2Proxy/Spur.
* Correlate & Decide: Never close or escalate an alert on a single verdict—combine all signals to decide whether to escalate, contain, or keep investigating.

* **Oral Assessment Ready Answer (English):**
> "In the IP and Domain Threat Intel room, I learned how to turn raw IPs and domains into actionable SOC context using the verify → enrich → decide workflow. I combine WHOIS/RDAP domain age, DNS records, ASN ownership, GeoIP, Shodan/Censys service exposure, TLS certificate details, and VPN/proxy detection (IP2Proxy/Spur) so my triage decisions are backed by correlated evidence rather than a single lookup."
