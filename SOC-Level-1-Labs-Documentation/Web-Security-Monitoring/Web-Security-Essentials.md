# Web Security Essentials 

Learn how the web works, common website security risks, and protections for a safer internet.

## Task 1: Introduction

### 🌐 1️⃣ Introduction to the Importance of Web Applications

* **Why the internet is ubiquitous:** Today, the internet stands behind almost every aspect of modern life from banking and online shopping, all the way to social media and everyday communication.
* **Why they are a target for attackers:** As a direct consequence of their huge presence, websites and web applications are among the most complete and most frequently targeted assets by cybercriminals.
* **Why we need the knowledge:** Whether you are defending a company's website as part of a Blue Team or investigating a security incident as a corresponding analyst, understanding how the web works and how to protect it is an essential skill.

### 🎯 2️⃣ Learning Objectives

In this section and throughout the room we will focus on the following key points:

1. **Understanding the evolution:** The transition and shift from traditional desktop applications to modern web applications.
2. **Threat analysis:** Why web applications represent such attractive and frequent targets for attackers.
3. **Exploring the infrastructure:** Getting familiar with web infrastructure and the tools we use to protect the web.
4. **Practical application:** Practicing and applying security measures in order to harden a new web application.

### 📚 3️⃣ Prerequisites

For complete and smooth understanding of the material, it is desirable to have previously completed the following rooms:

* **Web Application Basics:** Provides a great overview of web application fundamentals.
* **HTTP In Detail:** Serves as a refresher and deepens knowledge of web requests, response codes, and all other details related to the HTTP protocol.

### 💡 Extra Context

* **The Shift to Web:** In the past, software was installed locally on every computer (desktop-based). Today, everything moves to the cloud and through the browser (SaaS — Software as a Service). This means applications are accessible from anywhere, but also their attack surface is publicly available over the internet 24/7.
* **Security Hardening:** Hardening an application doesn't mean only setting passwords, but also configuring security headers, proper validation of user input (input sanitization) to prevent vulnerabilities like SQL Injection or XSS, and regularly updating dependencies.

---

## Task 2: Why Web?

### 📌 Introduction to Task 2: The Evolution from Desktop to Web Applications

For decades, businesses and users dominantly relied on desktop applications. Because of limited network speed and technology in the 1990s, software had to be installed locally on the computer itself.

However, the evolution of web technologies changed the world:

* **1990s:** Dominance of local desktop applications (speed and network limitations).
* **2000s:** Rise of dynamic web applications for email, social networks, and banking.
* **2010s:** Massive expansion of Cloud Computing and SaaS (Software as a Service).
* **Software as a Service (SaaS):** Is a method of providing software to users. This software/application will run in the cloud and users will pay to use it via subscription (as a service) rather than buying it.
* **Today:** Almost everything from editing images/videos, online stores, games, all the way to spinning up virtual machines (like on TryHackMe) runs directly through a browser.

### ⚖️ Advantages vs. Security Risks

Although the shift to web applications brought huge accessibility, better performance for the user, and faster updates, it also created a larger Attack Surface. Web applications are always online (24/7), accessible to anyone in the world, and directly connected to back-end systems (Back-end databases, cloud infrastructure).

#### Risk Comparison (Owner vs. User)

| As a Web App Owner | As a Web App User |
| --- | --- |
| Your application is always online and must be protected 24/7. | Your data is stored in the application (potentially insecurely). |
| Anyone from anywhere in the world can access the application at any time. | If the browser is compromised, all your accounts are at risk. |
| The challenge is keeping up with all new threats and vulnerabilities that emerge. | A breach can lead to identity theft or financial losses. |
| You have responsibility for securing your users' data. | Your privacy can be permanently compromised. |

### 💥 Real-World Examples of Critical Breaches in Practice

* **Equifax (2017):**
* **Problem:** Unpatched Apache vulnerability in a web application.
* **Consequence:** Attackers gained access to internal databases and sensitive personal data of nearly 150 million Americans was compromised.


* **Capital One (2019):**
* **Problem:** Misconfigured Web Application Firewall (WAF).
* **Consequence:** The misconfiguration enabled internal access to cloud infrastructure and databases, exposing personal and financial data of over 100 million users.



### ✅ Answers to Questions from Task 2

#### ❓ Question 1

Have applications shifted from desktop to web over the past couple of decades (Yea/Nay)?

* **Answer:** `Yea`

#### ❓ Question 2

Who is ultimately responsible for ensuring the security of users' data within a web application?

* **Answer:** `Web App Owner`

---

### 🔥 Extra: Pentester, SOC, and DFIR Perspective

* **Pentester / Red Team perspective:** Web applications are the primary entry point (Initial Access) in every real attack. Because they must be publicly accessible (Port `80`/`443`), pentesters scan them for favorite vectors like SQL Injection, Broken Access Control, Command Injection, or misconfigured WAF rules in order to pivot from the web layer to the internal network.
* **SOC / Blue Team perspective:** Because web applications are exposed 24/7, SOC analysts must continuously monitor WAF alerts, web server log files (Nginx, Apache, IIS), and react to unusual HTTP methods or unusual payloads in URL/Request Body to prevent compromise in time.
* **DFIR perspective:** During digital forensics after a web breach, the investigator analyzes Access Logs and Error Logs to identify the exact timestamp, source IP address, User-Agent, and the exploit the attacker used to get into the database or server.

---

## Task 3: Web Infrastructure

### 📌 Introduction to Task 3: Web Infrastructure and the Request-Response Cycle

Whenever you visit a website, your browser starts communication with a web server through the so-called Request-Response cycle:

1. **Request:** The browser sends an HTTP/HTTPS request to the web server.
2. **Processing:** The server processes the request, checks access permissions, and retrieves the needed data.
3. **Response:** The server returns a response to the user (HTML webpage, image, JSON data from search, or user profile).

This cycle is the foundation of the entire functioning of the web. Attackers abuse this cycle to:

* Flood the server with requests (DoS/DDoS attacks),
* Bypass access control (Access Control Bypass),
* Trick the server into executing malicious commands (Command Injection / SSRF).

### 🧱 Three Core Components of Every Web Service

For any web service (for example, `tryhackme.com`) to function, it relies on three core layers:

* **Application:** The source code, images, styles (CSS), and icons that dictate the look and functionality of the website.
* **Web Server:** The component that hosts the application. It continuously listens for incoming requests on network ports (most commonly `80` for HTTP and `443` for HTTPS) and returns a response.
* **Host Machine:** The underlying operating system (Linux or Windows) and hardware/virtual system that runs the web server and application.

### 🖥️ Most Common Web Servers in Practice

Because web servers are publicly exposed and process all incoming requests, they are a primary target for attackers. The following three web servers are most widespread:

* **Apache:** Most popular web server for hosting simple websites and blogs, most commonly in combination with WordPress.
* **Nginx:** Industry standard for high-performance web applications. Used by giants like Netflix, Airbnb, and GitHub (often also as a Reverse Proxy / Load Balancer).
* **Internet Information Services (IIS):** Web server developed by Microsoft, most commonly used in enterprise Windows environments.

### ✅ Answers to Questions from Task 3

#### ❓ Question 1

What does your web browser send to a server to receive a web page?

* **Answer:** `request`

#### ❓ Question 2

What web server is most commonly used to host WordPress websites?

* **Answer:** `Apache`

#### ❓ Question 3

What do we call the OS and environment that runs the web server and application?

* **Answer:** `Host Machine`

---

### 🔥 Extra: Pentester, SOC, and DFIR Perspective

* **Pentester / Red Team perspective:** Scanning web infrastructure starts with Banner Grabbing and via the `Server` HTTP header to identify the exact version of the web server (for example `Apache/2.4.41` or `nginx/1.18.0`). The difference between Host Machine (Linux vs Windows) dictates the type of paths (`/var/www/html` vs `C:\inetpub\wwwroot`) and exploitation commands when seeking RCE (Remote Code Execution).
* **SOC / Blue Team perspective:** Analysts must distinguish detection across the three layers: a broken rule in the application generates `500 Internal Server Error`, flooding the web server is seen in HTTP `429` / `503` logs, while an issue with the host machine manifests through high CPU/Memory resource exhaustion in OS metrics.
* **DFIR perspective:** In forensics, log structure depends on the web server: Apache stores logs in `/var/log/apache2/access.log`, Nginx in `/var/log/nginx/access.log`, and Windows IIS writes them in `C:\inetpub\logs\LogFiles\W3SVC1\`. The investigator looks for specific responses in the Request-Response cycle such as changes in HTTP status code from `403 Forbidden` to `200 OK` during access bypass.

---

## Task 4: Protecting the Web

### 📌 Introduction to Task 4: Protecting Web Services (Visibility vs. Mitigation)

When securing websites and web applications, we use a combination of security controls. Some solutions offer **Visibility** helping you see what is happening in the system (for example logs and monitoring) while others actively stop or limit the attack, a process known as **Mitigation**.

Building on the three key layers from Task 3 (Application, Web Server, and Host Machine), below are examined the specific measures for each of them, as well as general measures that apply to all three.

### 🧱 Security Measures by Component

#### 1. Protecting the Application

* **Secure Coding:** Avoiding insecure functions, proper error handling (without leaking sensitive information in error messages), and removing sensitive data from code/responses.
* **Input Validation & Sanitization:** Checking and cleaning user input to prevent injection attacks (such as SQL Injection, XSS, or Command Injection).
* **Access Control:** Restricting access to features and data based on user roles and privileges.

#### 2. Protecting the Web Server

* **Logging:** Keeping detailed records of all web requests via access logs.
* **Web Application Firewall (WAF):** Filtering and blocking malicious traffic based on defined rules and signatures/behavior.
* **Content Delivery Network (CDN):** Reduces direct exposure of the origin server and often includes an integrated WAF and protection against traffic overloads.

#### 3. Protecting the Host Machine

* **Least Privilege:** Services run under user accounts with minimal required rights, so a potential breach cannot immediately gain full administrative control.
* **System Hardening:** Disabling unnecessary services and closing unused network ports.
* **Antivirus:** Endpoint protection that blocks known malware threats.

#### 4. Security Tips for All Three Components

* **Strong Authentication:** Do not allow easy or unprotected access to source code, administrative panels, or the host machine itself (strong passwords, MFA, etc.).
* **Patch Management:** Regularly updating application dependencies, the web server, and the host machine's operating system to close known vulnerabilities.

### 📄 Analyzing Access Logs and HTTP Methods (GET vs. POST)

Web servers write a log for every received request in access logs. They are extremely valuable for security because they contain:

* **Client IP address**,
* **Timestamp**,
* **Requested page / resource**,
* **Response status** (HTTP status response from the server),
* **User-Agent** (information about the browser/client).

Key HTTP methods in the example:

* **`GET`:** Used for retrieving/reading a resource from the server (for example a webpage).
* **`POST`:** Used for sending data to the server (for example login data / credentials in a form).

Example of a normal (benign) sequence of events from `10.10.10.100`:

1. The user with IP `10.10.10.100` visits the home page `/index.html` (`GET`).
2. Continues to the login page `/login.html` (`GET`).
3. Enters credentials and submits the form (`POST`).
4. Accesses their user page `/myaccount.html` (`GET`).

Although this flow is completely normal, the detail of such logs allows analysts and incident response teams to reconstruct a potential attack (for example if immediately after a `POST` to `/login.html` there is unusual access to sensitive paths or anomalies in IP/User-Agent).

### ✅ Answers to Questions from Task 4

#### ❓ Question 1

What cyber security concept involves stopping or limiting damage from threats?

* **Answer:** `mitigation`

#### ❓ Question 2

What security control involves ensuring all software and components are up to date?

* **Answer:** `patch management`

---

### 🔥 Extra: Pentester, SOC, and DFIR Perspective

* **Pentester / Red Team perspective:** During testing, you see where the defense is placed: if direct access to the server is blocked and goes through a CDN/WAF, certain payloads may be stopped at the edge level. If good input validation or proper access control at the application level is missing, space opens up for injection or unauthorized access to resources.
* **SOC / Blue Team perspective:** Aggregating access logs in a SIEM or central log system enables fast detection of brute-force attempts (many failed `POST` requests to `/login.html`), directory scanning, or a sharp spike in `401`/`403`/`404`/`500` responses. In addition, tracking whether critical applications and servers are patched on time (`patch management`) is the foundation for prevention.
* **DFIR perspective:** Access logs are one of the first pieces of evidence an investigator reviews during a web incident to build a timeline from initial reconnaissance or `GET` request, through possible session/login compromise (`POST`), to access to sensitive resources. Patch management data helps determine whether an attacker exploited an already published vulnerability for which a patch existed.

---

## Task 5: Defense Systems

### 📌 Introduction to Task 5: Defense Systems for Web Applications and Infrastructure

In Task 5 three key defense systems working together to protect web applications, the network, and host machines are examined: Content Delivery Network (CDN), Web Application Firewall (WAF), and Antivirus (AV). These systems are not replacements for one another, but part of a layered defense approach (**Defense-in-Depth**), where each protects a different aspect of traffic and infrastructure.

### 🌍 Content Delivery Network (CDN)

A CDN stores and delivers cached content from edge servers that are geographically closer to the user, reducing latency and increasing speed. Besides performance, a CDN also serves as a protective layer (buffer) between the user and the main (`origin`) server.

#### Security Benefits of a CDN

* **IP Masking:** Hides the real IP address of the origin server, making it harder for attackers to directly target it.
* **DDoS Protection:** Can absorb a large volume of traffic, making DoS/DDoS attacks less effective.
* **Enforced HTTPS:** Most CDN services enforce encrypted communication via TLS by default.
* **Integrated WAF:** Many CDN providers (such as Cloudflare CDN, Amazon CloudFront, and Azure Front Door) offer an integrated Web Application Firewall.

### 🔥 Web Application Firewall (WAF)

A WAF analyzes incoming HTTP traffic and blocks or logs potentially harmful requests based on security rules. A useful analogy is a bouncer outside a club: every visitor (HTTP request) is checked before entering, and anything not meeting the rules is rejected.

#### Types of WAF

* **Cloud-based (Reverse Proxy):** Sits in front of the web server; easy to deploy and offers high scalability.
* **Host-based:** Software installed directly on the system itself where the application / web server runs, allowing control for each application separately.
* **Network-based:** Physical or virtual appliance placed at the network perimeter, more suitable for larger enterprise environments.

#### Detection Methods in a WAF

| Characteristic / Method | How It Works | Example of Blocked Request |
| --- | --- | --- |
| **Signature-Based Detection** | Compares requests against known attack patterns or malicious payloads. | A request with a User-Agent matching a known tool, e.g., `sqlmap/1.8.1`. |
| **Heuristic-Based Detection** | Analyzes the context and behavior of requests. | A long query string with special characters, e.g., `search?q=%3Cscript%20(1)`. |
| **Anomaly & Behavioral Analysis** | Detects deviations from normal traffic behavior. | One IP address making repeated login attempts in a short time. |
| **Location & IP Reputation Filtering** | Uses geolocation and threat intelligence to block IP addresses. | A request from an IP address outside the usual region/business area. |

Rules can be further tailored (`custom rules`) according to the specific needs of the web application owner, and in the security panel (for example on Cloudflare) all requests and blocked attempts can be monitored in real time (for example over the past 24 hours).

### 🛡️ Antivirus (AV)

Antivirus (AV) is primarily intended to protect endpoints (desktops, laptops, and servers) from known malicious files and programs. It most commonly uses signature-based detection, comparing files against a database of known malware signatures.

Although web attacks most often target the application layer rather than the host machine directly, AV plays an important role in protecting the host for example when detecting malicious uploaded files such as web shells, post-exploitation tools, and other malware. That is why it is always combined with other controls within defense-in-depth.

### ✅ Answers to Questions from Task 5

#### ❓ Question 1

Which type of Web Application Firewall operates by running on the same system as the application itself?

* **Answer:** `Host-based`

#### ❓ Question 2

Which common WAF detection technique works by matching incoming requests against known malicious patterns?

* **Answer:** `Signature-Based Detection`

---

### 💡 Extra: Pentester, SOC, and DFIR Perspective

* **SOC / Blue Team perspective:** When you see blocked requests in WAF/CDN (for example `sqlmap` in User-Agent or a series of failed logins), that is a signal of active reconnaissance or an exploitation attempt. At the same time, if a web shell is uploaded to the server via the application, AV on the host machine can catch it as a second layer of defense when the file reaches disk.
* **Pentester / Red Team perspective:** When a web application is behind a CDN and WAF, direct scanning of the origin IP is often hindered or blocked, and known User-Agent strings or obvious payloads in query parameters are easily detected. Therefore, during testing attention is paid to WAF behavior, while any post-exploitation files downloaded or uploaded to the host can easily be caught by endpoint AV.
* **DFIR perspective:** During an incident investigation, logs from CDN/WAF show what reached the perimeter and what was blocked, while logs from the web server and AV/EDR on the host machine show whether anything still got through, executed, or left a trace (such as a web shell or post-exploitation tool) on the system itself.

---

## Task 6: Practice Scenario

### 📌 Introduction to Task 6: Practice Scenario with "Secure-A-Site"

In Task 6 you apply all the theories and security controls you learned in the previous tasks to a practical scenario before launching the website **Secure-A-Site**. The goal is for the system to be maximally protected before going into production, by working across the three key layers of the architecture:

* **Web Application** (the application layer = code, input data, access control),
* **Web Server** (the web server layer = logging, WAF, CDN),
* **Host Machine** (the operating system and host = privileges, hardening, endpoint protection).

Once you complete the security configurations/measures in each of these three parts in the simulation (`View Site`), for each layer you will get a separate flag to enter into the corresponding question below.

### 🛠️ Step-by-Step Approach for Working Across the Three Layers

1. **Open "Secure-A-Site":** Click `View Site` to open the interactive exercise.
2. **Question 1. Secure the Web Application layer:** Apply the application-level practices (secure coding, input validation and sanitization, role-based access control, strong authentication, and up-to-date dependencies), then retrieve the first flag.

#### 🔍 Breakdown of the Three Questions for the Web Application Layer

1. **Web App Security 1/3**
*"Your app leaks detailed errors when it crashes. What should developers do early in development to secure it?"*
* **Control:** `Secure Coding`
* **Explanation:** When an application crashes and displays detailed error messages (stack traces, paths, versions, database or code details), attackers gain useful information about the internal architecture. With `Secure Coding` early in development, proper error handling is built (generic messages for the user, detailed logging in a secure place) and insecure functions and leaking sensitive data are avoided.


2. **Web App Security 2/3**
*"An employee can see the admin dashboard. What security measure helps stop this?"*
* **Control:** `Access Control`
* **Explanation:** A regular employee should not have access to the administrative panel if their role does not provide for it. `Access Control` restricts access to pages, functions, and data based on user roles and privileges (for example the difference between a standard user / employee and an administrator).


3. **Web App Security 3/3**
*"Attackers can inject code into your login form. How do you block it?"*
* **Control:** `Input Validation & Sanitization` (often accompanied by safe input handling / `Secure Coding`)
* **Explanation:** When user input in the login form (or any field) is not checked and cleaned, an attacker can inject malicious code or a payload (for example SQL/script/command injection). `Input Validation & Sanitization` checks the format/expected input and neutralizes or removes dangerous characters/strings before they are processed or executed.



#### 🚩 First Claimed Flag

* **Web Application Flag:** `THM{web_app_secured!}`

#### 💡 Extra: Pentester, SOC, and DFIR Perspective

* **SOC / Blue Team perspective:** If you see regular user accounts accessing `/admin` or `403` followed by unusual characters in `POST` parameters on `/login`, that indicates an attempt at Broken Access Control or Injection. Properly set `Access Control` and `Input Validation & Sanitization` significantly reduce the number of successful such attempts.
* **Pentester / Red Team perspective:** When testing a web application, the first checks are precisely for IDOR / Privilege Escalation / Forced Browsing to admin routes (test of `Access Control`), for Injection in forms and parameters (test of `Input Validation & Sanitization`), as well as for verbose errors revealing more than they should (test of `Secure Coding`).
* **DFIR perspective:** Clear `Access Control` and clean error/access logs make it easier during an investigation to determine which user truly had legitimate access and who tried to access outside their role or push an injection payload through the login form.

---

3. **Question 2. Secure the Web Server layer:** Apply the measures for the web server (enabling/checking access logs, activating and tuning WAF/CDN protection, updating the web server), then retrieve the second flag.

#### 🔍 Breakdown of the Three Questions for the Web Server Layer

1. **Web Server Security 1/3**
*"How can you reduce your servers' exposure while also speeding up content delivery?"*
* **Control:** `Content Delivery Network (CDN)`
* **Explanation:** A CDN serves cached content through edge servers closer to users, speeding up delivery and reducing latency, while acting as a buffer between users and the main (`origin`) server — hiding its IP address (`IP Masking`), helping with DDoS loads, and often including an integrated WAF.


2. **Web Server Security 2/3**
*"When configuring your web server, what should you enable so unusual traffic patterns can be investigated later?"*
* **Control:** `Logging` (specifically web server access logs)
* **Explanation:** When access logs are enabled, the web server records information for every request (client IP address, timestamp, requested resource, status code, User-Agent). That allows you later to investigate unusual traffic patterns, such as reconnaissance, brute-force attempts, or anomalous routes.


3. **Web Server Security 3/3**
*"Which security measure helps ensure malicious requests never reach your server?"*
* **Control:** `Web Application Firewall (WAF)` (or integrated WAF via CDN)
* **Explanation:** A WAF analyzes incoming HTTP traffic according to defined rules and methods (such as signature-based, heuristic, behavioral, or IP/reputation filtering) and blocks suspicious or malicious requests before they even reach the web server and application.



#### 🚩 Second Claimed Flag

* **Web Server Flag:** `THM{server_security_expert!}`

#### 💡 Extra: Pentester, SOC, and DFIR Perspective

* **SOC / Blue Team perspective:** The combination of `CDN` + `WAF` + enabled access logs provides both perimeter protection and a historical trail for triage. If the WAF blocks harmful requests, and access logs keep details for all requests, the analyst more easily distinguishes noise/scanning from a serious attempt requiring further check.
* **Pentester / Red Team perspective:** When the target is behind a CDN and WAF, directly hitting the origin server is often blocked, and specific signatures (like known User-Agent strings or obvious payloads) are quickly detected. Therefore, during testing response behavior and whether traffic anomalies are logged are watched.
* **DFIR perspective:** During an incident investigation, access logs and WAF logs together help determine what was stopped before the server, what got through, which IP addresses and user agents participated, and within what time window the activity occurred.

---

4. **Question 3. Secure the Host Machine layer:** Apply the measures on the host machine (`Least Privilege`, `System Hardening` — disabling unnecessary services and closing unnecessary ports, `Antivirus` protection, and `Patch Management`), then retrieve the third flag.

#### 🔍 Breakdown of the Three Questions for the Host Machine Layer

1. **Host Machine Security 1/3**
*"Unused ports are open and outdated services are still running. How do you reduce the risk?"*
* **Control:** `System Hardening`
* **Explanation:** When unused ports remain open and outdated services active on the operating system, the attack surface increases. With `System Hardening` unnecessary ports are closed and unnecessary or outdated services are disabled/removed to reduce the risk of exploitation.


2. **Host Machine Security 2/3**
*"Your web server runs with admin rights. What safer setup should you use?"*
* **Control:** `Least Privilege`
* **Explanation:** If the web server (or any service) runs under administrative privileges, any breach of the web layer immediately gives the attacker high control over the system. With `Least Privilege` the service runs under a user with minimal required rights, limiting damage during a potential intrusion.


3. **Host Machine Security 3/3**
*"How can you protect your endpoint from harmful or unauthorized software?"*
* **Control:** `Antivirus` (endpoint protection)
* **Explanation:** On endpoints and servers, `Antivirus` helps detect and block malicious or unauthorized files and programs (such as malware, web shells, or post-exploitation tools) as another protective layer on the host.



#### 🚩 Overview of All Three Claimed Flags from Task 6

* **Web Application:** `THM{web_app_secured!}`
* **Web Server:** `THM{server_security_expert!}`
* **Host Machine:** `THM{the_final_security_layer!}`

#### 💡 Extra: Pentester, SOC, and DFIR Perspective

* **SOC / Blue Team perspective:** Hardening the host (closed unused ports, disabled unnecessary services), running with least privilege, and active antivirus drastically reduce the number of successful post-exploitation steps and make triage easier because any anomalous activity from a service or user with restricted rights stands out faster.
* **Pentester / Red Team perspective:** After successful access or finding a vulnerability on an application/server, one of the first goals is `Privilege Escalation` and movement on the host. When the service does not run under admin/root and unnecessary services/ports are closed, the path for escalation and maintaining access (`persistence`) is significantly harder.
* **DFIR perspective:** When analyzing a compromised host, clear separation of privileges (`Least Privilege`) and logs from endpoint protection (`Antivirus`) help see exactly which process started, with what rights it ran, and whether a harmful file was blocked or executed.

---

### 💡 Extra: Pentester, SOC, and DFIR Perspective

* **SOC / Blue Team perspective:** This exercise simulates precisely what is done during pre-production hardening / security review before putting a new service live: if all three layers are not covered (for example if the application is secure, but the host has open unnecessary ports or high-privilege services), open attack paths remain.
* **Pentester / Red Team perspective:** Attackers rarely limit themselves to just one layer — if they find a flaw in the web application or a weakness in the web server, their goal is to escalate to the host machine; conversely, weak system hardening or poor host privileges can make full system takeover easier.
* **DFIR perspective:** A well-prepared system before launch (with enabled access logs, clear roles and access control, updated software, and endpoint protection) means much higher-quality evidence and faster event reconstruction if a security incident happens later.

## Task 7: Conclusion

### 📌 Room Summary: From Desktop to Web and Layered Defense

With Task 7 the foundation for Web Application Security wraps up — from the historical shift from desktop applications to modern web solutions, through how web infrastructure works, all the way to practical security controls across all layers.

The main pillars we went through across the room are:

* **Why web applications are a target:** Constant availability (24/7), accessibility from anywhere, connection to databases and cloud infrastructure, and storage of sensitive data make them a frequent starting point for attacks, with serious consequences for both owners and users.
* **How web services work:** Communication takes place through the Request–Response cycle across three core layers: `Application`, `Web Server` (such as Apache, Nginx, and IIS), and `Host Machine` (OS and environment).
* **Protection and Mitigation:** Security requires a combination of visibility and active defense — `Secure Coding`, `Input Validation & Sanitization`, `Access Control`, `Logging` (access logs), `CDN`, `WAF`, `System Hardening`, `Least Privilege`, `Antivirus`, strong authentication, and regular `Patch Management`.
* **Practical application (`Secure-A-Site`):** Through the exercise we applied the measures across all three layers and collected the three completion flags:
* **Web Application:** `THM{web_app_secured!}`
* **Web Server:** `THM{server_security_expert!}`
* **Host Machine:** `THM{the_final_security_layer!}`



---

### 💡 Extra: Pentester, SOC, and DFIR Perspective

* **SOC / Blue Team perspective:** Understanding web architecture and layered controls helps quickly assess how serious a given event is — whether it is a blocked attempt on WAF/CDN, an anomaly in access logs, or activity that could compromise the host itself.
* **Pentester / Red Team perspective:** Real attacks rarely stop at a single flaw; they build from a weak spot in the application or misconfiguration on the server toward deeper access and escalation on the host machine.
* **DFIR perspective:** Well-configured logging, separation of roles and privileges, and a hardened system are the foundation for a clean timeline and accurate reconstruction of every web incident.
