# Detecting Web Attacks

Explore web attacks and detection methods through log and network traffic analysis.

## Task 1: Introduction

### 📌 Introduction to the New Room: "Detecting Web Attacks"

We are opening the **Detecting Web Attacks** room, where the focus shifts to practical detection of web attacks through log analysis and network traffic analysis. Web applications are often the first line exposed to the internet, and behind them stand databases and internal infrastructure that make them especially attractive to attackers.

### 🎯 Room Objectives

In this room you will cover the following key areas:

* Learning common client-side and server-side types of web attacks.
* Understanding the advantages and limitations of log-based detection.
* Exploring methods for network traffic–based detection.
* Understanding how and why Web Application Firewalls (WAF) are used.
* Practical recognition of common web attacks by applying the covered methods.

### 🧰 Prerequisites and Environment Preparation

To follow the exercises more easily, it is useful to have a basic understanding of attack types, working with logs, and analyzing packet captures (for example through concepts from **OWASP Top 10**, **Complete Intro to Log Analysis**, and **Wireshark: The Basics**).

Before starting tasks that require working on a machine, start the **Lab Machine** (and if needed the **AttackBox**) so you have the required tools and data at hand.

---

### 💡 Extra: SOC, Pentester, and DFIR Perspective

* **SOC / Blue Team perspective:** In a real shift, detecting a web attack rarely relies on just one source — combining web/application logs, network traffic (`PCAP`/`IDS`/`IPS`), and WAF telemetry helps more easily distinguish ordinary scanning from a real exploitation attempt.
* **Pentester / Red Team perspective:** During testing, attacker payloads leave a trace in HTTP requests, parameters, headers, and server responses; understanding how defensive tools read that traffic helps see which techniques leave the most obvious signature.
* **DFIR perspective:** When investigating an incident, logs from the server and application give the chronology and context of requests, while packet captures and WAF/network records help confirm what exactly was sent and returned at the network level.

---

## Task 2: Client-Side Attacks

### 📌 Introduction to Task 2: What Are Client-Side Attacks?

**Client-side attacks** are attacks that rely on abusing weaknesses in the user's behavior or on the user's device (most often in the web browser). Instead of directly attacking server-side code, they exploit vulnerabilities in the browser or trick the user into performing an unsafe action in order to take over accounts, steal sensitive data, or lose data stored on the device.

As modern web applications become increasingly dynamic and more often integrate third-party plugins, the attack surface in browsers expands, opening up more opportunities for such attacks.

#### Real-World Scenario (Example with a Hidden Window and Session Cookies)

Imagine you are browsing an online store and click on a product image. Without knowing it, an attacker hid an invisible window in the page that loads another location in the background and executes malicious code that steals your login session cookies. On the surface everything looks normal, but the attacker can then impersonate you and access your account.

### ⚠️ SOC Limitations with Client-Side Attacks

For SOC analysts, detecting client-side attacks is often difficult, or even impossible, using only standard tools such as:

* **Server-side logs** (logs from web/application server), and
* **Network traffic captures** (network captures / `PCAP`).

The reason is that these attacks happen inside the user's browser / system — code can execute locally, steal data, or change the environment without generating suspicious HTTP traffic or visible network traces that the SOC sees. Therefore, additional browser-side security controls or endpoint monitoring are needed.

### 🎯 Most Common Client-Side Attacks

* **Cross-Site Scripting (XSS):** The most common client-side attack, where malicious scripts are injected into a trusted website and execute in the user's browser. If a comment field does not filter input, an attacker can post `<script>alert('You have been hacked');</script>` — when visitors load the page, the script executes in their browser, and in a real attack instead of a pop-up it can steal cookies or session data.
* **XSS** = A type of security vulnerability typically found in web applications. It allows attackers to inject malicious scripts into web pages viewed by other users. These scripts can then steal sensitive information, like user's cookies, session tokens, or other sensitive data.


* **Cross-Site Request Forgery (CSRF):** A logged-in user's browser is tricked into sending unauthorized requests on the user's behalf to the application.
* **Cross-site request forgery (also known as CSRF)** = is a web security vulnerability that allows an attacker to induce users to perform actions that they do not intend to perform. It allows an attacker to partly circumvent the same origin policy, which is designed to prevent different websites from interfering with each other.
* Cross-site request forgery (also known as CSRF) is a web security vulnerability that allows an attacker to induce users to perform actions they do not intend to do. This allows the attacker to partially bypass the "same origin policy", which is designed to prevent different websites from interfering with each other.


* **Clickjacking:** Attackers place invisible elements over legitimate content to trick the user into clicking on something completely different from what they think they see.

### ✅ Answers to Questions from Task 2

#### ❓ Question 1

What class of attacks relies on exploiting the user's behavior or device?

* **Answer:** `Client-Side Attacks` (or `Client-side attacks`)

#### ❓ Question 2

What is the most common client-side attack?

* **Answer:** `Cross-Site Scripting` (or `XSS`)

---

### 💡 Extra: Pentester, SOC, and DFIR Perspective

* **SOC / Blue Team perspective:** Because server logs and network traffic often do not show what happens inside the browser's DOM, a combination of EDR/endpoint telemetry, Content Security Policy (`CSP`) reports, `HttpOnly` / `Secure` / `SameSite` cookie attributes, and monitoring for anomalies after session theft (such as a change in IP/User-Agent or unusual actions right after a user is already logged in) is useful.
* **Pentester / Red Team perspective:** When testing for XSS, CSRF, and Clickjacking, checks are made on how the application processes input (whether it is sanitized/encoded), whether state-changing requests have CSRF tokens/protection, and whether responses allow embedding in a frame/iframe (for example via `X-Frame-Options` or `frame-ancestors` in `CSP`).
* **DFIR perspective:** When investigating a compromised account after a client-side attack, the investigator correlates data from multiple sources — logs from the endpoint/browser, logs from the application, and session records — to determine whether the session was hijacked via a stolen cookie or an unauthorized action was performed on the user's behalf.

---

## Task 3: Server-Side Attacks

### 📌 Introduction to Task 3: What Are Server-Side Attacks?

**Server-side attacks** are attacks that exploit vulnerabilities in the web server itself, in the application code, or in the backend system supporting the website or web application. Unlike client-side attacks that manipulate the user and their browser, these attacks directly target systems on the server side.

Through abusing logic flaws, poor configurations, or unsafe handling of input data, attackers can gain unauthorized access, steal sensitive information, or cause damage to active services.

#### Practical Example with Forms and User Input

Most web applications have forms where the user enters data — for example login forms (username and password) or search forms (order minutes, products). If the web application does not properly process input from even one such form, an attacker can gain access to sensitive user or financial data stored in the backend database.

### 🕵️ Advantage for Defense: Traces in Logs and Network Traffic

One big advantage for defenders with server-side attacks is that they leave a trail of evidence if you know where to look:

* Every web request sent to the application is processed by the server and recorded in logs or other monitoring systems.
* The same requests travel across the network, meaning network traffic can reveal suspicious behavior.

In the upcoming tasks of the room you will recognize these attacks both through logs and through network traffic.

### 🎯 Most Common Server-Side Attacks

* **Brute-force attacks:** An attacker repeatedly tries different usernames or passwords to gain unauthorized access to an account. Automated tools are often used to quickly send requests through large lists of credentials and common passwords.
* **Real-world example:** In 2021, T-Mobile faced a breach following a brute-force attack, where attackers accessed personally identifiable information (`PII`) of over 50 million users.


* **SQL Injection (SQLi):** An attack against the database behind the web application. It occurs when the application builds SQL queries via string concatenation instead of using parameterized queries, allowing the attacker to change the intent of the SQL command and read or manipulate data.
* **Real-world example:** In 2023 a SQLi vulnerability in the file transfer software MOVEit was exploited, affecting over 2,700 organizations, including US government agencies, BBC, and British Airways.


* **Command Injection:** An attack where a web application takes user input and passes it to the operating system without proper validation. The attacker can inject system commands for the server to execute with the same privileges the application has.

### ✅ Answers to Questions from Task 3

#### ❓ Question 1

What class of attacks relies on exploiting vulnerabilities within web servers?

* **Answer:** `Server-Side Attacks` (or `Server-side attacks`)

#### ❓ Question 2

Which server-side attack lets attackers abuse forms to dump database contents?

* **Answer:** `SQL Injection` (or `SQLi`)

---

### 💡 Extra: Pentester, SOC, and DFIR Perspective

* **SOC / Blue Team perspective:** Server-side attempts often leave recognizable indicators in web/application logs and on the network: a huge number of `POST` requests to `/login` with different passwords from one or more sources (brute-force), SQL syntax or special characters in parameters/forms (SQLi), or shell metacharacters and system commands in input fields (Command Injection), followed by `500` errors or unusual responses.
* **Pentester / Red Team perspective:** When testing forms and parameters, checks are made on how the application reacts to special characters, logical conditions in SQL queries, or system separators (`;`, `|`, `&&`, `$()`), while during brute-force/auth testing attention is paid to rate limiting, account lockouts, and error tolerance.
* **DFIR perspective:** When investigating a suspicious event on a web server or database, web logs show the exact HTTP route, parameters, and timeline, and additionally database logs, system logs, and host changes are checked to see whether the attacker only probed or actually exfiltrated data or executed system commands.

---

## Task 4: Log-Based Detection

### 📌 Introduction to Task 4: Detecting Web Attacks Through Logs

`Access logs` and `error logs` are one of the most important sources of evidence for discovering web attacks. Every request reaching the web server can leave a trace in the logs, and through careful review of entries analysts can recognize scanning, exploitation attempts, and other attacks.

In a real environment, the vast majority of logs is normal (`benign`) traffic, so it is crucial to develop an eye for spotting abnormal patterns amid everyday activity.

### 📋 Access Log Format and Key Indicators

Although not all web servers use an identical format, a standard entry in an access log most often contains the following fields and potential indicators:

* **Client IP Address:** Known malicious IP address or IP outside the expected geographic range.
* **Timestamp and Requested Page:** Requests sent at unusual hours or repeated many times in a short time period.
* **Status Code:** Repeated `404` responses (requested page does not exist), which often indicates directory and file scanning/fuzzing.
* **Response Size:** Significantly smaller or larger response size compared to usual.
* **Referrer:** Previous page that does not match normal navigation through the site.
* **User-Agent:** Outdated browser versions or known attack tools (for example `sqlmap`, `wpscan`).

### 🔎 How an Attack Looks Across Access Logs (Example Scenario)

In the example from the text a shortened sequence of requests from an attacker is traced (where in this case the SQLi query string is recorded in the logs, so full payloads are seen):

1. **Directory Fuzzing:** The attacker scans for potential directories and forms; HTTP `200` codes show they found valid paths.
2. **Brute-Force on a Login Form:** After finding `login.php`, the attacker sends a large number of `POST` requests in a short time. The status code changing to `302 Found` (for example to `/account`) in this example indicates a successful login.
3. **SQL Injection (SQLi):** After accessing the account, the attacker tries SQLi payloads — such as `' OR '1'='1` and `1' OR 'a'='a` — on the `/search` form. If the application dynamically concatenates strings instead of using parameterised queries, it can extract data from the database.

### ⚠️ Log Limitations

Access logs are very useful, but they do not always record the full content of the request, especially the body of `POST` or `GET` requests. For example:
`10.10.10.100 [12/Aug/2025:14:32:10] "POST /login HTTP/1.1" 200 532 "/home.html" "Mozilla/5.0"`

* In this entry the method (`POST`), page (`/login`), status code (`200`), response size (`532`), referrer (`/home.html`), and User-Agent (`Mozilla/5.0`) are seen, but the entered credentials or data in the `POST` body are not seen.
* For `GET` requests full paths and query strings are sometimes logged, but whether they are recorded depends on the web server and logging configuration.

### 🕵️ Incident Investigation: TryBankMe (`access.log`)

The scenario follows a breach at a small online banking platform (TryBankMe), where attackers broke in and posted sensitive user data on a darknet forum. Your task is to open `access.log` on the Desktop and reconstruct the attacker's steps to answer the three questions:

Answer the questions below:

#### Question 1. What is the attacker's User-Agent while performing the directory fuzz?

1. **User-Agent during directory fuzz:** Look for the block of requests with frequent scans/routes and see which User-Agent tool was used.

* **Answer:** `FFUF v2.1.0`

<img width="1048" height="772" alt="user agent " src="https://github.com/user-attachments/assets/af948626-0b63-45eb-9038-807edbc4606f" />

---

#### Question 2. What is the name of the page on which the attacker performs a brute-force attack?

* **Answer:** `/login.php`

<img width="1383" height="850" alt="login right !!!" src="https://github.com/user-attachments/assets/865955a5-4ab9-4a67-808f-0f0296493610" />

---

#### Question 3. What is the complete, decoded SQLi payload the attacker uses on the /changeusername.php form?

* **Answer:** `%' OR '1'='1`

<img width="1903" height="608" alt="url decode cyberschef" src="https://github.com/user-attachments/assets/3a832fed-02e7-4695-99d1-6791c765c1ff" />


1. **Decoded SQLi payload on `/changeusername.php`:** Find the requests to `/changeusername.php`, extract the URL-encoded parameter/payload, and decode it (for example with a URL decoder in CyberChef) to get the complete decoded expression.

<img width="1397" height="841" alt="url q 3 changeusername" src="https://github.com/user-attachments/assets/fdfd4416-b6b6-4d9e-a5af-8bed735f538b" />

---

### 💡 Extra: SOC, Pentester, and DFIR Perspective

* **SOC / Blue Team perspective:** In real analysis, looking at just a single log line is rarely enough the true picture comes when you connect the patterns: a series of `404`/`200` during scanning → high frequency of `POST` requests → anomalous parameters or changes in status codes/response sizes. That is why it is also important to know what is not seen in an access log (such as the `POST` body), so additional sources are requested.
* **Pentester / Red Team perspective:** During testing, every step (directory enumeration, auth brute-force, parameters in `GET`/`POST`) leaves a trace in web logs. Changing the User-Agent or using URL encoding can affect how the entry looks or whether it draws attention in simple searches, but the chronology and number of requests often remain clearly visible.
* **DFIR perspective:** Reconstructing the attack through `access.log` makes it possible to determine when reconnaissance started, which account or form was abused, and which parameters were sent, and then that timeline is compared with database, application, and system logs to confirm the extent of the compromise.

---

## Task 5: Network-Based Detection

### 📌 Introduction to Task 5: Network-Based Detection (Network Traffic Analysis)

Network traffic analysis allows analysts to inspect the raw data exchanged between the client and the server. By capturing and inspecting packets, you can observe attack behavior at a much deeper level — including transport protocols and the application data itself.

Unlike server logs, packet captures (`PCAP`) are far more detailed and reveal the content behind every request and response:

* Full HTTP headers,
* `POST` bodies,
* Cookies,
* Uploaded and downloaded files.

#### Limitation with Encrypted Traffic

Protocols that use encryption such as HTTPS and SSH limit what can be seen in the packet payload without access to decryption keys. Therefore, in these examples the focus is specifically on HTTP traffic.

### 🔎 Attacks in Network Traffic (Examples from Wireshark)

Repeating the sequence from the previous task, in Wireshark you can use different filters to extract the fields you are interested in (for example filtering by target IP address such as `10.10.20.200` or via `http.user_agent`):

1. Directory fuzz to find valid directories or forms.
2. Brute-force attempt, where in the example packet `13` represents a successful login.
3. SQL injection (SQLi) attempts.

#### Details of Brute-Force and SQLi in Packets

* **Brute-force on the network:** While server logs only showed repeated `POST` requests to `login.php` without the body content, in the packet capture you can see the actual usernames and passwords the attacker tried to log in with. In the example, checking the last request to the form (packet `13`) shows the attacker guessed the valid password `password123` an especially weak choice for an administrator account.
* **SQLi on the network:** By inspecting the HTTP packet from the first SQLi attempt, both the payload and the result of the attack are clearly seen. In the given example, the payload `' OR '1'='1` allowed dumping the `Users` table, displaying the first name and surname in clear text. Also, with Wireshark `MySQL` protocol traffic can be analyzed to see the sent payload and returned result.

### 🕵️ Continuing the Investigation: `traffic.pcap`

Although log analysis uncovered part of the evidence for the attack, there it could not be seen which user was compromised nor which data was actually stolen. With `traffic.pcap` on the Desktop you have a capture of the network traffic at the moment the attack occurred.

### 🛠️ Useful Tips for Analysis in Wireshark

* Use the `http` filter to see only HTTP traffic.
* Right-click on any packet → `Follow` → `HTTP Stream` to reconstruct the entire request and response between client and server.

### Questions to Answer from Task 5

#### Question 1. What password does the attacker successfully identify in the brute-force attack?

1. **Password from the successful brute-force attack:** Look for `POST` requests to the login form in `traffic.pcap`, follow the `302` response for the successful attempt, and extract the valid password.

* **Answer:** `astrongpassword123`

<img width="1388" height="878" alt="astrongpassword123" src="https://github.com/user-attachments/assets/0e58ab32-4b49-4378-9f40-619abbc0a2dd" />

---

#### Question 2. What is the flag the attacker found in the database using SQLi?

1. **Flag found in the database via SQLi:** Look for requests with a SQLi payload to the application/search and in the returned HTTP response (or stream) look for the `THM{...}` format.

* **Answer:** `THM{dumped_the_db}`

<img width="1384" height="875" alt="sqli flag " src="https://github.com/user-attachments/assets/211497ea-0529-4d6f-bd7c-28240a78bdcb" />

---

### 💡 Extra: Pentester, SOC, and DFIR Perspective

* **SOC / Blue Team perspective:** Comparing logs with a packet capture shows why sometimes `access.log` alone is not enough for full triage = when the `POST` body or parameters are key to seeing what got through or what was returned in the response, `PCAP` analysis gives direct confirmation whether it is unsuccessful noise or a successful compromise with data exposure.
* **Pentester / Red Team perspective:** Every unencrypted HTTP payload — credentials in a `POST` body, SQLi strings, headers, and server responses = travels visibly over the wire. That is why in real applications transmission of sensitive data must be protected with HTTPS/TLS, and the application must have strong passwords, brute-force protection, and parameterized queries.
* **DFIR perspective:** During an incident investigation, `traffic.pcap` often fills in what server logs leave out = the exact values sent during login, the exact payload during exploitation, and the exact data the server sent back in the response helping accurately determine the scope of stolen data.

---

## Task 6: Web Application Firewall

### 📌 Introduction to Task 6: What Is a Web Application Firewall (WAF)?

Web Application Firewalls (`WAFs`) are often the first line of defense for websites and web applications. So far in the room we focused on detection and analysis of malicious activity, and now we move to one of the most effective tools for **mitigation**.

A WAF functions as a gatekeeper for your web applications it inspects full request packets, similarly to Wireshark, but with the ability to decrypt TLS traffic and filter it before it reaches the server.

### 📜 Categories of WAF Rules

A WAF checks requests and decides whether to allow or completely block them based on predefined rules:

| Rule Type | Description | Example Use Case |
| --- | --- | --- |
| **Block common attack patterns** | Blocks known malicious payloads and indicators | Blocking malicious User-Agent values: `sqlmap` |
| **Deny known malicious sources** | Uses IP reputation, threat intel, or geo-blocking to stop risky traffic | Blocking IP addresses from recent botnet campaigns |
| **Custom-built rules** | Tailored to the specific needs of the application | Allowing only `GET`/`POST` requests to `/login` |
| **Rate-limiting & abuse prevention** | Limits request frequency to prevent abuse | Limiting login attempts to `5` per minute per IP |

#### Practical Example with `sqlmap`

Imagine you notice repeated `GET` requests to `/changeusername` with User-Agent string `sqlmap/1.9` (a tool for automated SQLi discovery and exploitation), while SQLi payloads are also seen in network traffic. Then you can create a rule:
`If User-Agent contains "sqlmap" then BLOCK`

This is a basic example — modern WAF solutions automatically detect and block many known suspicious User-Agent values, but with custom rules you can precisely block malicious activity without disrupting normal traffic.

### 🧩 Challenge-Response Mechanisms

A WAF does not always have to block suspicious requests immediately. For example, it can present a challenge like a `CAPTCHA` to verify whether the request comes from a real user or a bot. This is especially useful considering that malicious bot traffic makes up `37%` of global web traffic, and such an approach is great when a rule has a higher chance of catching legitimate web traffic too.

As an example of a set of custom rules are listed:

* **Rule 1:** blocking IP address `10.10.10.100`,
* **Rule 2:** blocking User-Agent `Hydra`,
* **Rule 3:** challenge for requests originating outside the US and EU.

### 🌐 Integration with Known Indicators and Threat Intelligence

Many modern WAF solutions have built-in rule sets to mitigate **OWASP Top 10** risks, and also use threat intelligence feeds to automatically block known malicious IP addresses and suspicious User-Agent values. They receive regular updates to handle new threats (including known APT groups and recent CVEs), such as how Cloudflare maintains curated IP lists from sources like botnets, VPNs, anonymizers, and malware.

### ✅ Answers to Questions from Task 6

#### ❓ Question 1

What do WAFs inspect and filter?

* **Answer:** `Web Requests`

#### ❓ Question 2

Create a custom firewall rule to block any User-Agent that matches "BotTHM".

* **Answer:** `If User-Agent contains "BotTHM" then BLOCK`

---

### 💡 Extra: Pentester, SOC, and DFIR Perspective

* **SOC / Blue Team perspective:** When viewing alerts or blocked requests from a WAF, it is very important to distinguish a blocked attempt from something missed/detected only in log mode (for example Detection / Log-only or Challenge instead of Block), and to monitor whether the attacker simply rotates IP addresses or User-Agent strings after hitting a rule.
* **Pentester / Red Team perspective:** When testing behind a WAF, basic signatures (such as standard scanner User-Agent strings or obvious payloads) are easily caught, while evasion often tries via rotating IP/headers, encoding, or a quieter pace but a good WAF combines multiple layers (reputation, OWASP rules, rate-limiting, and anomalies) to make that game harder.
* **DFIR perspective:** WAF logs are a valuable source in an investigation because they show what the attacker tried to send before the server saw it (including TLS-decrypted traffic), helping separate unsuccessful noise from requests that actually reached the application and compromised it.

---

## Task 7: Conclusion

### 📌 Room Summary: From Attack Types to Correlation and WAF Protection

With Task 7 the **Detecting Web Attacks** room wraps up — a practical journey from understanding web attacks themselves, through analyzing traces in logs and network traffic, all the way to active defense and mitigation with a Web Application Firewall (`WAF`).

The key points we wrapped up across this room are:

* **Client-Side vs. Server-Side attacks:** Client-side attacks (such as XSS, CSRF, and Clickjacking) target the user, browser, and device, where visibility from server logs and network captures is often limited; server-side attacks (such as Brute-force, SQLi, and Command Injection) target the web server, application, and database, leaving clearer traces in logs and network traffic.
* **Log-Based Detection:** Reviewing `access.log` helps spot scanning patterns (`404`/`200`), frequent `POST` requests, and suspicious parameters or User-Agent values — with awareness of limitations (such as the absence of the `POST` body in standard access logs).
* **Network-Based Detection:** Packet captures (such as `traffic.pcap` in Wireshark) offer deeper insight into raw data, credentials, payloads, and server responses (for unencrypted HTTP traffic).
* **Web Application Firewall (`WAF`):** Acts as a first line of defense in front of the server — uses rules to block known patterns and malicious sources, rate-limiting, challenge-response mechanisms (such as `CAPTCHA`), and integration with threat intelligence.
* **Correlation of sources:** By connecting data from logs, network traffic, and WAF, instead of looking at only isolated alerts, a much more complete approach to detecting and responding to web attacks is built.

---

### 💡 Extra: Pentester, SOC, and DFIR Perspective

* **SOC / Blue Team perspective:** Real power during triage lies in correlation — when for example WAF shows blocked or suspicious requests, `access.log` gives chronology and status codes, and `PCAP` confirms whether there was a successful login or data exposure.
* **Pentester / Red Team perspective:** Every step of an attack behaves differently in front of controls: some techniques are noisy and easily visible in logs/`PCAP`, while others are hidden in the browser or behind TLS/WAF — so understanding all layers helps both for more realistic simulation and better protection.
* **DFIR perspective:** Combining multiple sources during an investigation enables more accurate reconstruction of the incident — what was tried, what got through, which data was exposed, and in what order everything happened.
