# ItsyBitsy

Put your ELK knowledge together and investigate an incident.

## Task 1: Introduction & Lab Setup

* **Objective:** Investigate an IDS alert regarding potential Command & Control (C2) communication using ELK Stack (Kibana).
1. **Credentials & Access:** Start the Lab Machine (wait 3–5 minutes for Elasticsearch/Kibana to initialize).
2. Open the web interface at `http://<MACHINE_IP>` and log in with:
* Username: `Admin`
* Password: `elastic123`


3. Navigate to the Discover tab and select the `connection_logs` index.



## Task 2: Scenario — Investigate a Potential C2 Communication Alert

* **Analyst:** John (SOC monitoring)
* **Suspected User:** Browne (HR department)
* **Alert Trigger:** An IDS detected potential C2 communication and access to a suspicious file matching the pattern `THM:{ ________ }`.
* **Available Data:** Due to limited resources, only week-long HTTP connection logs were pulled and ingested into the `connection_logs` index in Kibana.
* **Mission:** Inspect the HTTP connection logs, identify the compromised IP, find the URL and downloaded file content, and answer all 7 questions.

### Step-by-Step Investigation & Exact Answers

1. **How many events were returned for the month of March 2022?**
* **Answer:** 1482
* How to find it: In Kibana Discover (with `connection_logs` selected), click the date/time picker → choose Absolute → set the range from March 1, 2022 to March 31, 2022 → read the total hits count at the top.
* SOC habit: Always confirm your total dataset count before applying filters so you know you are looking at the right time window.

<img width="1907" height="960" alt="1482 events mart 2022" src="https://github.com/user-attachments/assets/d4ba8992-3f94-4b2d-8462-45042372a69f" />

---

2. **What is the IP associated with the suspected user in the logs?**
* **Answer:** 192.166.65.54
* How to find it: Click the `source_ip` field on the left sidebar. You will see two IPs:
* `192.166.65.52` (~99.6% of traffic = normal Mozilla browser traffic)
* `192.166.65.54` (~0.4% of traffic = anomalous low-volume traffic)

* Why this matters: In real SOC triage, malware beacons and C2 downloads are often low-volume needles in a haystack never assume the "noisiest" IP is the attacker without checking the `user_agent` and destination!

<img width="1908" height="957" alt="malicious ip " src="https://github.com/user-attachments/assets/838aff51-09f9-4d9e-ab25-1fd30d99d1f4" />

---

3. **The user’s machine used a legit Windows binary to download a file from the C2 server. What is the name of the binary?**
* **Answer:** bitsadmin
* How to find it: Filter on `source_ip: 192.166.65.54` and inspect the `user_agent` field (it shows `bitsadmin`).
* Extra context (LotL / Living off the Land): BITSAdmin (`bitsadmin.exe`) is a legitimate Microsoft Windows command-line tool for creating, downloading, or uploading background file-transfer jobs. Threat actors abuse it because it is signed/trusted by Windows and blends into normal OS activity to bypass basic controls.

<img width="1902" height="951" alt="bitsadmin " src="https://github.com/user-attachments/assets/af6d3dff-9c89-4656-b908-3b4d95e48930" />

---

4. **The infected machine connected with a famous filesharing site in this period, which also acts as a C2 server used by the malware authors to communicate. What is the name of the filesharing site?**
* **Answer:** pastebin.com
* How to find it: With `source_ip: 192.166.65.54` filtered, check the `host` field in the event details (`pastebin.com`).
* Extra context: Threat actors frequently abuse legitimate services like Pastebin (Dead Drop Resolver / lightweight C2) to host stage-2 payloads, C2 commands, PowerShell scripts, or malware configs without spinning up a suspicious brand-new domain.

<img width="1897" height="942" alt="host connected C2" src="https://github.com/user-attachments/assets/e0337556-d3fa-4ad8-9ea0-8c4611221246" />

---

5. **What is the full URL of the C2 to which the infected host is connected?**
* **Answer:** https://pastebin.com/yTg0Ah6a
* How to find it: Combine the `host` field (`pastebin.com`) and the URI field (`/yTg0Ah6a`).
* SOC tip: Notice the HTTP method is `HEAD` and the status is `200 OK` confirming the host successfully reached the remote resource.

<img width="1903" height="927" alt="full path uri " src="https://github.com/user-attachments/assets/7bbd6b02-814a-40ee-82fc-a4661441d2d9" />

---

6. **A file was accessed on the filesharing site. What is the name of the file accessed?**
* **Answer:** secret.txt
* How to find it: Visit `https://pastebin.com/yTg0Ah6a` in your browser (or inspect the paste content in a safe environment) to see the referenced file name and its contents.

<img width="1891" height="779" alt="secret txt and code " src="https://github.com/user-attachments/assets/c596381d-8dcd-4590-8293-cf1954360133" />

---

7. **The file contains a secret code with the format `THM{_____}`.**
* **Answer:** THM{SECRET__CODE}
* How to find it: Read the secret code directly inside the `secret.txt` entry on the Pastebin page.

<img width="1891" height="779" alt="secret txt and code " src="https://github.com/user-attachments/assets/ceffcab5-c60c-4dd0-a7df-71d67627bb4b" />

---

### Extra SOC / DFIR & Oral Assessment Notes

#### Complete Attack Flow (Short Summary)

```text
IDS Alert → Kibana (connection_logs, Mar 2022 = 1482 events)
  → Filter outlier source_ip (192.166.65.54, 0.4% of traffic)
  → Suspicious user_agent (bitsadmin — LotL binary)
  → External host / C2 (pastebin.com/yTg0Ah6a)
  → Referenced file (secret.txt) → Flag: THM{SECRET__CODE}

```

#### Quick Anchor

* **Triage logic:** When you have 99.6% normal Mozilla traffic and 0.4% `bitsadmin`, the anomaly always lies within the small percentage (rare `user_agent` strings + legitimate tools misused for C2 / Dead Drop).

#### Oral Assessment Ready Answer (English)

> "In the ItsyBitsy investigation, I scoped the connection_logs index in Kibana to March 2022 (1,482 events) and pivoted on source_ip and user_agent. Rather than focusing on the highest-volume IP (99.6% normal Mozilla traffic), I isolated the anomalous 0.4% traffic from 192.166.65.54, which used the legitimate Windows binary bitsadmin (a Living off the Land technique) to connect to [pastebin.com/yTg0Ah6a](https://pastebin.com/yTg0Ah6a). That paste served as a lightweight C2 dead drop referencing secret.txt and containing THM{SECRET__CODE}."
