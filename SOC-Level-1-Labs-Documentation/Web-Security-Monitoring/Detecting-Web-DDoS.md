# Detecting Web DDoS

Explore denial-of-service attacks, detection techniques, and strategies for protection.

## Task 1: Introduction

### 📌 Introduction to the New Room: "Detecting Web DDoS"

We are moving into the **Web Security Monitoring** module on the **SOC Level 1** path and opening the **Detecting Web DDoS** room. The main goal of **Denial-of-Service (DoS)** and **Distributed Denial-of-Service (DDoS)** attacks is to disrupt or completely block access to a website or web service.

In this room, the focus is on the **application layer** how these attacks work, what techniques they use, and how defenders can detect and mitigate them.

### 🎯 Room Objectives

Throughout this room you will focus on the following points:

* Understanding how denial-of-service attacks work.
* Recognizing attackers' motives behind destructive/disruptive attacks.
* Using web logs to uncover signs of web DoS and DDoS.
* Hands-on analysis of denial-of-service attacks through log analysis.
* Getting familiar with detection and mitigation techniques used by defenders.

### 🧰 Prerequisites and Environment Setup

To master the tasks more easily, it is useful to already have a foundation in:

* **CIA triad** (especially **Availability** of the service),
* **HTTP methods and status codes**,
* **Web infrastructure**,
* **Splunk searches** (for reviewing and analyzing logs).

When you reach the practical exercises, don't forget to start the **Lab Machine** (and **AttackBox** if needed) so you have access to the necessary logs and tools.

> Denial-of-Service (DoS) attacks can take many forms, but their ultimate aim is to disrupt or completely block access to a website or web service. In this room, you will explore how DoS and DDoS attacks target the application layer
> Distributed Denial of Service (DDoS) attacks the target's availability. It is "distributed" because it is launched from many sources, usually a botnet.

---

### 💡 Extra: SOC, Pentester, and DFIR Perspective

* **SOC / Blue Team perspective:** With web DoS/DDoS, the challenge is often distinguishing a legitimate traffic spike (for example a promotion, launch, or campaign) from a coordinated attack exhausting server resources so analysts look at volume, request rate, routes, status codes, and source IP behavior in web logs.
* **Pentester / Red Team perspective:** In security assessments and stress tests, DoS/DDoS simulations require strict authorization and scope, and the focus is usually on understanding bottlenecks in the application, database, or web server as well as the effectiveness of rate-limiting controls and availability protections.
* **DFIR perspective:** After an incident involving web service unavailability, logs and metrics help determine when the outage began, which routes or services were most heavily loaded, and whether an attack, resource exhaustion, or technical defect is behind the lack of access.

---

## Task 2: DoS and DDoS Attacks

### 🎯 1. The Essence of DoS Attacks and Focus on Layer 7

Basically, **Denial-of-Service (DoS)** attacks aim to overwhelm a website or application so users cannot use it. When this happens:

* Users cannot log in, buy, or access services.
* Businesses lose money and trust.

In practice, you may notice a favorite site loading endlessly or repeatedly pushing you to CAPTCHA challenges that is often a sign of a denial-of-service attack, where attackers flood it with excessive traffic and force defensive teams to fight to maintain **availability**.

Although DoS attacks can be carried out against different layers of a system, in this module the focus is on the **Application Layer (Layer 7)** of the OSI model, where websites and web applications are most commonly targeted.

### 🎯 2. Targeted Denial-of-Service (DoS)

Any DoS attack whether small or large in volume is considered successful if it prevents the web service from functioning as intended.

**Example with a search form (e-commerce for bicycle parts):**

* Imagine a popular store for bicycle parts with a search form that takes user input, runs a query against the database, and returns results.
* If the application does not validate or handle input properly, an attacker can send unexpected or malformed data that will cause the application to hang or crash while processing the request.
* An attacker can also flood the same form with a large number of requests or even with a single, huge request to cause a DoS outage if there is no proper filtering and validation.

### 🌐 3. Distributed Denial-of-Service (DDoS) and Botnets

The main limit of a basic DoS attack is that it relies on one machine and one internet connection. Although one computer can generate many requests, its impact is limited by its CPU, memory (`RAM`), bandwidth, and network.

To scale up the volume, attackers use **Distributed Denial-of-Service (DDoS)** attacks and **botnets** a network/army of compromised devices under their control:

* Computers, IoT devices, and even servers are often infected with malware and secretly controlled by the attacker.
* When given a command, the bots flood the target website or web application with traffic, much more effectively than one machine can.

In the example with the bicycle parts site: the site may handle steady everyday traffic well, but it is not designed to withstand millions of requests in a short time. When the attacker activates the botnet, the sudden surge of traffic quickly exhausts resources and takes the site down.

### 📋 4. Types of Denial-of-Service Attacks (Layer 7 / Application and Related Approaches)

These attacks can be carried out by a single attacker (**DoS**) or distributed via a **botnet** (**DDoS**):

| DoS Attack Type | Description |
| --- | --- |
| **Slowloris** | Sending many partial HTTP requests to tie up/hold server resources |
| **HTTP Flood** | Sending a high volume of HTTP requests to overwhelm the server |
| **Cache Bypass** | Bypassing CDN edge servers and forcing the origin server to respond |
| **Oversized Query** | Forcing the server to process large requests that consume many resources |
| **Login/Form Abuse** | Overwhelming authentication logic with login or password reset attempts |
| **Faulty Input Validation Abuse** | Exploiting poorly designed handling of user input |

### ✅ Answers to Questions from Task 2

#### ❓ Question 1

What class of attack relies on disrupting the availability of a web service?

* **Answer:** `Denial-of-Service`

#### ❓ Question 2

What do we call the network of compromised machines that attackers use to launch DDoS attacks?

* **Answer:** `botnet`

---

### 💡 Extra: SOC, Pentester, and DFIR Perspective

* **SOC / Blue Team perspective:** At Layer 7, an analyst often sees sharp spikes in HTTP requests, a high volume of requests to expensive routes (such as search, login, or password reset), many incomplete/slow connections (as in Slowloris), or cache bypass so WAF rules, rate limiting, CDN/bot mitigation, and CAPTCHA/challenge mechanisms are the first line of defense for the application.
* **Pentester / Red Team perspective:** When testing stability and resilience (strictly within permitted scope and with written approval), checks are made on whether rate limiting exists on forms/authentication, how heavy searches/queries behave, and whether the origin server can be hit directly if CDN/WAF is bypassed.
* **DFIR perspective:** During an incident involving a drop in availability or degraded operation of a web service, web server and reverse proxy/WAF logs, CPU/RAM/connection metrics, and network logs are analyzed to distinguish whether it is a malicious DoS/DDoS attack, poorly optimized code/database, or a natural peak of legitimate traffic.

---

## Task 3: Attack Motives

### 💡 1. Why Do Attackers Carry Out DoS and DDoS Attacks?

Now that we've seen how DoS and DDoS attacks are carried out, it's logical to ask why attackers do it. At first glance, a brief interruption of a web service might seem minor, but for organizations that depend on constant availability, the consequences can be serious:

* **Lost income** (`lost income`).
* **Frustrated users** (`frustrated users`).
* **Reputational damage** (`reputational damage`).

The text also emphasizes that the list of motives is **not an exhaustive list** depending on resources and goal, attackers can combine multiple motives at once or pursue other objectives.

### 📋 2. Possible Attack Motives

| Motive | Description | Example Scenario |
| --- | --- | --- |
| **Financial Loss** | Disrupting services to stop or reduce sales and revenue | Flooding an e-commerce site during peak holiday sales |
| **Extortion** | Demanding payment to stop an ongoing attack | Threatening a bank with a ransom DDoS |
| **Hacktivism** | Disrupting operations due to social or political protest | Attacking government websites during election season |
| **Distraction** | Diverting defensive teams' attention while other attacks are carried out | Launching a DDoS while attacking other infrastructure |
| **Competition** | Disrupting a competitor's service to increase their costs or gain market share | A competitor launches a DDoS during a new product launch |
| **Denial of Wallet** | Forcing the victim to rack up high cloud/service usage costs | Attackers repeatedly access data on AWS S3, generating per-request charges |
| **Reputational Damage** | Causing users to lose trust in the company | Taking down game servers on launch day |

### 🌍 3. Examples in the Wild

* **BBC (New Year's Eve 2015):** The BBC website was hit by a DDoS attack that took it offline. Readers could not access articles for hours as requests timed out or returned internal error messages. The group that claimed responsibility, **New World Hacking**, stated they carried out the DDoS attack simply as a test of their own capabilities.
* **Microsoft (2023):** Microsoft faced a major Layer 7 DDoS attack that caused outages on **Azure**, **OneDrive**, and **Outlook**. Responsibility was claimed by the hacktivist group **Anonymous Sudan**. Attackers used techniques such as **HTTP flooding** and **Slowloris** to overwhelm web servers, causing major disruptions for Microsoft users worldwide.

### ✅ Answers to Questions from Task 3

#### ❓ Question 1

Which attacker motive aims to make customers lose confidence in a company?

* **Answer:** `Reputational Damage`

#### ❓ Question 2

Which motive most likely drove the 2023 DDoS attack against Microsoft?

* **Answer:** `Hacktivism` (since responsibility was claimed by the hacktivist group Anonymous Sudan)

---

### 💡 Extra: SOC, Pentester, and DFIR Perspective

* **SOC / Blue Team perspective:** When you see a Layer 7 DDoS (such as HTTP Flood or Slowloris) against key services, it is important that the team does not look only at traffic — the **Distraction** motive means there could be a parallel attempt to compromise another account, application, or infrastructure while all eyes are on availability. With **Denial of Wallet**, defensive measures must also include billing alerts, rate limiting, and budget/architectural protections, not just classic uptime monitoring.
* **Pentester / Red Team perspective:** In risk analysis and **threat modeling**, understanding the motive helps assess who might attack, why, and how persistent they are for example a financially motivated actor or ransom/extortion scenario has a different profile than testing capabilities or a coordinated hacktivist campaign.
* **DFIR perspective:** During an incident with lack of availability or parallel anomalies, forensic investigation helps determine whether DDoS was only the main attack or a **distraction** for a more serious intrusion, as well as documenting the timeframe and impact on affected services.

---

## Task 4: Log Analysis

### 📄 1. The Role of Web Server Logs

**Web server logs** are a valuable source of evidence when investigating denial-of-service attacks. Every major web service whether **Apache**, **NGINX**, or **Microsoft IIS** — records web requests in a relatively standardized log format.

By reviewing these logs, analysts and response teams can uncover patterns that help distinguish normal user traffic from malicious activity. From previous tasks we already know that denial-of-service attacks often rely on sending a flood of HTTP requests to the target, but they can also use single, **specially crafted** web requests to stop the service.

### 🔎 2. Key Indicators of a Potential DoS or DDoS Attack

The text lists six main indicators with examples and descriptions:

| Indicator | Example | Description |
| --- | --- | --- |
| **High Request Rate** | `10.10.10.100 → 1000 GET /login` | A resource-heavy page like `/login` is flooded with requests to overwhelm authentication processes. Login pages are common targets because each request can trigger password checks and database queries. |
| **Odd User-Agents** | `curl/7.6.88 → /index repeatedly` | Attackers spoof outdated or unusual User-Agent values to blend in or bypass filters. Seeing traffic with tools like `curl` or `Python-urllib/3.x`, for example, can be a red flag for automated attacks. |
| **Geographic Anomalies** | IP address origins dotted around the world | Legitimate traffic usually comes from a few regions where real users are located. A globally distributed botnet can use IP addresses from different parts of the world. |
| **Burst Timestamps** | `50 requests in 1 second → /search` | A sudden spike of requests packed into the same second creates an unnatural traffic pattern indicating automation. |
| **Server Errors (5xx)** | A significant spike of `503 Service Unavailable` errors | A sudden rise in server errors (`500–511`) shows that resources are maxed out and the service is struggling under attack traffic. |
| **Logic Abuse** | `GET /products?limit=999999` | Attackers craft requests that overload the server, forcing it to load a huge amount of information and slowing it down for everyone. |

#### Multiple, Layered Signals and Watchlist

* Analysts should look for **multiple, layered signals** that build a broader picture of a DDoS attempt.
* For example, with an attacker using a global botnet aimed at one site, you may see requests from a wide range of IP addresses across different geographic regions, targeting multiple resource-intensive endpoints with the same User-Agent or with varied values to look more realistic.
* Maintaining a list of common indicators (**watchlist**) is a very useful tool in every analyst's toolkit.

### 🎯 3. Most Commonly Targeted Resources

If an attacker wants to disrupt a web service, they will likely focus on endpoints that consume the most server resources per request or are most critical to maintaining site functionality. Pages like `/login` or search forms are prime targets because each request makes the server query the database, validate input, and return results — which is much more expensive to process than static content like product pages or images.

* **`/login`** = involves **authentication processes**.
* **`/search`** = requires **complex database queries**.
* **`/api` endpoints** = critical for **dynamic content delivery**.
* **`/register` or `/signup**` = require **database writes and validation**.
* **`/contact` or `/feedback**` = require **database entries and email notifications**.
* **`/cart` or `/checkout**` = involve **session management, inventory checks, payment processing**.

### 📜 4. Log Sample and Hands On

In the condensed **Log Sample**, the typical flow of an event is seen:

1. **Normal User Traffic:** Every few seconds a user requests a page and receives an expected response.
2. **DoS Attack:** Starting from `10:01:10`, the IP address `203.0.113.55` begins sending repeated `GET` requests to `/login.php`.
3. **Web Server Down:** Users request pages and receive `503` responses showing the service is unavailable.

In the **Hands On** section:

* The bicycle parts site suffered a denial-of-service attack, and the task is to open the `access.log` file on the `Desktop` where normal user traffic and attacker traffic are mixed, looking for repeated requests to the same page and the indicators from the task.

### ✅ Answers to Questions from Task 4

#### ❓ Question 1

What is the attacker’s IP address?

* **Answer (from the given Log Sample in the text):** `203.12.23.195` (in the actual `access.log` on the virtual machine you confirm the specific IP address sending repeated requests to the targeted page).

<img width="1179" height="821" alt="attack IP dos" src="https://github.com/user-attachments/assets/28268c57-0091-48cb-940f-9f27f536859d" />

---

#### ❓ Question 2

Which page is repeatedly targeted by the attacker’s requests?

* **Answer:** `/login` (in `access.log` on the machine you check the exact path/page repeating in the attacker's requests).

<img width="1213" height="854" alt="login page dos" src="https://github.com/user-attachments/assets/cf4ec93d-9758-45c3-9507-af7f389f03f9" />

---

#### ❓ Question 3

After the attack, what error code do legitimate users receive?

* **Answer (from the given Log Sample in the text):** `503` (in `access.log` on the machine you confirm the HTTP status code users receive after the server is overloaded).

<img width="1199" height="712" alt="503 error dos" src="https://github.com/user-attachments/assets/647e33ee-7012-49ba-8da8-b2193f79b290" />

---

### 💡 Extra: Practical Commands, SOC, Pentester, and DFIR Perspective

* **Quick `access.log` analysis in terminal (local / lab VM):**
* Top IP addresses in the log:
```bash
awk '{print $1}' ~/Desktop/access.log | sort | uniq -c | sort -nr | head

```


* Most frequently requested paths/pages (for example 7th field in standard Combined Log Format, or line review):
```bash
awk '{print $7}' ~/Desktop/access.log | sort | uniq -c | sort -nr | head

```


* Overview of HTTP status codes (for example `503` or `5xx`):
```bash
awk '{print $9}' ~/Desktop/access.log | sort | uniq -c | sort -nr

```


* Filtering only for a specific IP address (example):
```bash
grep "203.12.23.195" ~/Desktop/access.log | head -n 20

```




* **SOC / Blue Team perspective and log limitations:** Logs are key for forensic and post-incident analysis and path aggregation, but on their own they have limitations an attacker can change User-Agent strings, use a wide range of IP addresses from a botnet, or use Slowloris connections that can exhaust connections before finishing/logging. That is why logs work best combined with WAF/CDN telemetry, rate limiting, and server resource metrics.
* **Pentester / Red Team perspective:** Attackers and test scripts often leave a clear footprint in access logs (unusual User-Agent, high request rate, or specific parameters like large values for `limit`) which is why in simulations and detection engineering exercises checks are made on whether these patterns are detected.
* **DFIR perspective:** When investigating a Layer 7 disruption, `access.log` helps establish the exact timestamps of the start and escalation of the attack, the source IP address or range, the targeted endpoint, and the moment server resources began returning `5xx` (such as `503`) errors.

---

## Task 5: Leveraging SIEMs

### ⚙️ 1. Why SIEM Platforms Make Log Analysis Much More Efficient

> Security Information and Event Management system that is used to aggregate security information in the form of logs, alerts, artifacts and events into a centralized platform that would allow security analysts to perform near real-time analysis during security monitoring.

**Security Information and Event Management (SIEM)** platforms make log analysis far more efficient because they allow:

* Combining **multiple log sources** in one place.
* Searching and inspecting useful **extracted fields** instead of manually scrolling through endless raw lines in a log file.
* Filtering and sorting logs by fields such as IP address, User-Agent, or response code.

This capability makes uncovering **patterns** in traffic much easier.

### 📈 2. Time Analysis and Extracted Fields in Splunk

> Splunk is a platform for collecting, storing, and analysing machine data. It provides various tools for analysing data, including search, correlation, and visualisation. It is a powerful tool that organisations of all sizes can use to improve their IT operations and security posture.

The text describes an example of a `timechart` created in **Splunk** based on all requests to the server over a ten-minute period:

* **Normal User Requests:** A few requests to different pages every minute.
* **DoS Attack:** `1,000` requests to `/login.php` within a one-minute time window.
* **Requested Pages:** Overview of requested pages.

When you examine the same requests with filtering or grouping by User-Agent (`useragent`) and IP address (`clientip`), you get more details on where the requests originate and what client/automation is sending them.

### 🧪 3. Hands On Part in Splunk

In this part, your website faced a suspected DDoS attack, and **Splunk** is used for the investigation:

1. Open the Splunk instance via the shortcut on the `Desktop` or directly at `[http://10.112.145.91:8000](http://10.112.145.91:8000)`.
2. Open the **Search & Reporting** app in Splunk.
3. Run a search in the main index:
```spl
index="main"

```


4. On the left side of the user interface (**GUI**) you will see the **extracted fields** from the log file — for example `uri`, `clientip`, `useragent`, `status`, and similar fields (depending on sourcetype and field extraction).

### ✅ 4. Questions in Task 5 and How to Find the Exact Values in Splunk

In the text of Task 5 itself, only a description and an example for `timechart` (`1,000` requests to `/login.php` in one minute) are given, while the specific values for this lab log set are found in `index="main"` in Splunk. Here are all 6 questions and the exact Splunk searches with which you get them:

#### ❓ Question 1

What was the most frequently requested uri?

* **How to find it in Splunk:**
```spl
index="main" | top uri

```


(or click the `uri` field in the left panel to see the most common values and their count).
* **Answer:** `/search`

<img width="1332" height="854" alt="search uri " src="https://github.com/user-attachments/assets/72cd03f5-5e62-4d6d-a87d-2e7cb0dfb062" />

---

#### ❓ Question 2

Which clientip made the most requests to the target uri?

* **How to find it in Splunk:**
```spl
index="main" | top clientip

```


* **Answer:** `203.0.113.7`

<img width="1345" height="897" alt="clientip " src="https://github.com/user-attachments/assets/5928bfe0-80b8-464c-b614-505841bbfe14" />

---

#### ❓ Question 3

How many IP addresses were part of the botnet that attacked your website?

* **How to find it in Splunk:**
```spl
index="main" uri="/search"

```


where you see the `clientip` values and request rates/behavior toward the targeted `uri` or during the attack.
* **Answer:** `60`

<img width="1340" height="843" alt="60 ip botnet" src="https://github.com/user-attachments/assets/a6cc9545-dc89-45e9-bb99-a455c6955239" />

---

#### ❓ Question 4

Which useragent was most commonly used by the attacking traffic?

* **How to find it in Splunk:**
```spl
index="main" | top useragent

```


* **Answer:** `Java/1.8.0_181`

<img width="1337" height="856" alt="useragent java " src="https://github.com/user-attachments/assets/1289372b-bbca-46f1-ae5c-93b03a0308c9" />

---

#### ❓ Question 5

Use the timechart command to visualize the requests. What is the peak number of requests made per second during the attack?

* **How to find it in Splunk:**
```spl
index="main" uri=/search | timechart span=1s count by requests

```


* **Answer:** `207`

<img width="1349" height="851" alt="peak num 207" src="https://github.com/user-attachments/assets/b6424c53-f776-4d81-a937-5c86b164d427" />

---

#### ❓ Question 6

Which legitimate (non-attacking) clientip received the first 503 response status post-attack?

* **How to find it in Splunk:**
```spl
index="main" status=503 clientip!=203 | sort +_time | table _time clientip uri useragent

```


* **Answer:** `10.10.0.27`

<img width="1347" height="853" alt="another filter 503 " src="https://github.com/user-attachments/assets/dd87fa01-8725-49ac-b617-a6ae8290b086" />

---

### 💡 Extra: SPL Tips, SOC, Pentester, and DFIR Perspective

* **Useful SPL commands for checking the time window and statuses:**
* Overview of HTTP status codes:
```spl
index="main" | stats count by status | sort -count

```


* Number of requests per minute to locate the exact attack window:
```spl
index="main" | timechart span=1m count by uri

```


* Comparing `clientip` and `useragent` in attacking traffic:
```spl
index="main" uri="<target_uri>" | stats count dc(clientip) as unique_ips by useragent | sort -count

```




* **SOC / Blue Team perspective:** In a real SOC environment, SIEM is where you no longer read just one `access.log` from one machine, but correlate web logs with WAF, CDN/Load Balancer, firewall, and endpoint logs. With `timechart`, `top`, and `stats`, normal traffic is distinguished very quickly from automated burst traffic or botnet activity.
* **Pentester / Red Team perspective:** During testing and adversary simulation, User-Agent strings, request frequency, and application behavior under load directly affect how quickly requests are detected and blocked — for example whether rate limiting, WAF blocking, or `503` service degradation occurs.
* **DFIR perspective:** During forensic reconstruction of an incident, SIEM helps establish the exact timeline (`_time`), which IP addresses and User-Agent strings were involved, which endpoint was overwhelmed, and when exactly the service outage (`503`) occurred.

---

## Task 6: Defense

### 💻 1. Application Level Defense

#### Secure Development Practices

A secure website starts with secure code. Search fields and forms must validate input so they cannot be abused.

* **Analogy with a librarian:** Imagine a search form as a librarian looking up books on request. If the librarian has clear rules for example *"search only titles under 50 characters"* — they can answer quickly. Without such rules, someone might ask for an overly long or strange title with special characters, slowing them down and delaying everyone else's requests.
* In the same way, web applications need **input validation** to prevent attackers from sending specialized queries aimed at overloading the system.

#### Challenges

One way to stop automated traffic is to require a **challenge** before granting access:

* **CAPTCHA:** The user solves a puzzle, for example clicking images or checking a box. For humans it is a small step, but for bots it can block or slow down the attack.
* **JavaScript challenges:** Runs quietly in the background to verify whether the visitor is a real user or automated traffic. Legitimate users usually don't notice them, but automated tools and botnets often fail them, making them an effective filter against malicious traffic.

### 🌐 2. Network and Infrastructure Defenses

#### Content Delivery Network (CDN)

**CDN**s help manage server load by **caching** and delivering content from **edge servers** closest to users. That reduces latency and allows the **origin server** to serve only a small fraction of requests, while the CDN serves the majority. As a result, CDNs take on most of the burden of **mitigating** DDoS attacks. They also offer **load-balancing** to distribute traffic across multiple servers, ensuring no single server is overloaded and rerouting requests if a server becomes unavailable.

In the example with a `16 TB` DDoS attack shown on the **Cloudflare** CDN dashboard, three key elements are highlighted:

* **Total bandwidth over a 30-day period:** Shows the entire traffic volume over the last 30 days. If a site normally has a few hundred gigabytes per month, a sudden `16 TB` shows something is unusual.
* **Total cached bandwidth by CDN edge servers:** Represents how much of the traffic was successfully served from the CDN's edge servers. Almost completely cached bandwidth shows Cloudflare absorbed the attack traffic before it overwhelmed the backend.
* **Traffic spike from DDoS attack:** The spike in the graph is the **signature** of the DDoS attack. Without a CDN, the flood of requests would have hit the origin server.

Beyond absorbing traffic, CDNs give analysts strong **visibility**, including useful visualizations and web traffic diagnostics that allow quick breakdown of requests by geographic location, volume, and source patterns to more easily distinguish malicious traffic from legitimate users.

#### Web Application Firewall (WAF)

CDNs commonly integrate a **WAF** to further protect their users' servers. A WAF inspects incoming traffic and **allows**, **challenges**, or **blocks** requests. It operates based on rules that include known attack indicators and threat intelligence. Modern WAF solutions are already very good at mitigating DoS and DDoS attacks because they know what to look for, and **custom rules** can also be developed to protect against targeted threats.

* **Example of a rate-limiting rule:** Limiting requests to `/login.php` to five per minute. If the source IP address requests the page more than five times, it will be temporarily blocked from future requests or given a **challenge** to prove the request is from a human.

### 🚀 3. Large-Scale Mitigation and Bypassing Security Measures

#### Large-Scale Mitigation

Modern defensive solutions can block denial-of-service attacks and leverage their vast distributed infrastructure to absorb and balance large amounts of traffic:

* In `2023`, **Google** mitigated a major DDoS attack peaking at `398 million` requests per second.
* **Cloudflare** claims to have mitigated the largest DDoS attack recorded up to that point, peaking at `11.5 Tbps` and lasting just `35` seconds.

These examples show how providers use global networks and traffic filtering to keep critical services online even during the largest attacks.

#### Bypassing Security Measures

Although CDNs, caching, and WAFs offer strong protection, attackers often try to bypass these defenses:

* **Adding random query parameters:** If a CDN caches a URL like `/products`, an attacker can add a random string like `/products?a=abcd` — then the CDN cannot serve the cached page and the origin server is forced to respond.
* **Changing User-Agent, spoofing referrer pages, or attacking from different geographic regions:** Can help attackers evade WAF filtering rules.

### ✅ Answers to Questions from Task 6

#### ❓ Question 1

What type of security challenge blocks bots by asking users to solve a simple puzzle?

* **Answer:** `CAPTCHA`

#### ❓ Question 2

Which CDN feature spreads traffic across multiple servers to prevent overload?

* **Answer:** `load-balancing`

---

### 💡 Extra: SOC, Pentester, and DFIR Perspective

* **SOC / Blue Team perspective:** When you notice a spike in requests to origin or a shift in the ratio between cached and uncached traffic, check whether the attacker is using random query parameters for cache bypass, rotating User-Agent / geographic locations, or making rate-limit attempts to `/login.php`. Well-tuned rate limits, WAF rules, and bot/JS challenges reduce noise before it reaches the application.
* **Pentester / Red Team perspective:** During simulation and testing of defensive controls (within permitted scope), observations are made on how the application and perimeter react to invalid/long inputs, multiple requests on login/form, or cache-busting parameters — showing where gaps exist in validation or rate-limiting policies.
* **DFIR perspective:** During an incident, comparing CDN/WAF logs with origin web server logs helps determine whether traffic was absorbed at the network edge or hit the origin server directly (for example via cache bypass or direct IP/origin route), which is key for accurately reconstructing impact.

---

* ## Task 7: Conclusion

### 📌 1. Room Summary

In this module, you covered the following key areas:

* **Types of DoS Attacks and How They Function:** Reviewed various types of Denial-of-Service attacks (with a focus on the Application Layer / Layer 7), how single-source attacks can disrupt availability, and how botnets enable distributed DDoS attacks.
* **Motives and Real-World Examples:** Analyzed the motives behind attacks (Financial Loss, Extortion, Hacktivism, Distraction, Competition, Denial of Wallet, Reputational Damage) supported by real-world case studies.
* **Web Server Log Analysis:** Practiced recognizing DoS and DDoS activity in web logs using indicators such as High Request Rate, Odd User-Agents, Geographic Anomalies, Burst Timestamps, Server Errors (5xx), and Logic Abuse, as well as targeted endpoints.
* **Leveraging SIEM Platforms:** Learned how SIEM solutions (such as Splunk) help analysts investigate and manage large volumes of traffic, fields, and time-based analyses.
* **Practical Investigation in Splunk:** Searched logs in Splunk to hunt for evidence of a DDoS attack.
* **Defense with CDN and WAF:** Explored how Content Delivery Networks (CDNs) with caching, load-balancing, and visibility, as well as Web Application Firewalls (WAFs) with rules, rate limiting, and challenges, help protect websites and applications, including how attackers attempt to bypass them.

---

### 🧩 3. Quick Checklist for Your Notes (SOC, Red Team, and DFIR)

#### Key Concepts to Keep Handy

* **DoS vs. DDoS:** Single source vs. botnet with multiple coordinated sources.
* **Layer 7 Targets:** `/login`, `/search`, `/api`, `/register`, `/contact`, `/cart`, `/checkout` — and why they are "expensive" for the server to process.
* **Log Indicators:** High Request Rate, Odd User-Agents, Geographic Anomalies, Burst Timestamps, 5xx errors, Logic Abuse, and the limitations of raw logs.
* **Splunk Queries:** `index="main"`, `top`, `stats`, `timechart`, `sort`, `table` for rapid triage and time correlation.
* **Defenses:** Input validation, CAPTCHA / JS challenges, CDN caching & load-balancing, WAF & rate limiting, and bypass attempts (such as cache-busting query parameters).

#### SOC / Blue Team Perspective

When correlating Layer 7 attacks with other telemetry, always check whether the attack is merely an attempt to take down the service or a distraction mechanism for another malicious activity, and verify that the origin server is protected from cache bypass and direct requests.

#### Red Team / Pentester Perspective

When assessing application resilience (with authorization), always evaluate whether critical endpoints implement input validation, rate limiting, and resistance to heavy queries or cache bypass techniques.

#### DFIR Perspective

When documenting an incident of this type, the most critical artifacts are the exact timestamps (`_time`), source IP addresses and User-Agent strings, targeted routes, and the exact moment users began receiving 503-type service errors.
