# Detecting Web Shells

Explore web shell detection by analyzing logs, file systems, and network traffic.

## Task 1: Introduction

📌 **Introduction to the Room: "Detecting Web Shells"**
We are opening the Detecting Web Shells room within SOC Level 1 / Web Security Monitoring. Web shells are one of the most common techniques attackers use to establish an initial foothold (Initial Access) and/or maintain access (Persistence) on a compromised web server.

Once a web shell is placed, the attacker gains remote command execution over HTTP/HTTPS requests — most often with the same privileges under which the web server process runs (for example `www-data` or `apache` on Linux, or IIS AppPool on Windows). From there they can browse files, download additional tools, perform reconnaissance on the internal network, or attempt privilege escalation (Privilege Escalation).

🎯 **Learning Objectives**
In this room you will cover the following key areas:
- Understanding what web shells are and how attackers use them across attack phases.
- Detecting web shell activity through log analysis (web/application/system logs), file system analysis (file system artifacts, timestamps, permissions, new or modified scripts), and network traffic analysis (HTTP/HTTPS parameters, POST bodies, unusual connections, or command outputs).
- Getting familiar with common tools and approaches for detecting web shells.

📚 **Room Prerequisites**
For easier following and connecting concepts, it is useful to know the basics from:
- **Web Application Basics:** HTTP methods (GET, POST), parameters, headers, and status codes (200, 403, 404, 500).
- **Intro to Log Analysis:** Standard log formats (for example Common/Combined Log Format), timestamps, IP addresses, User-Agent, and response size.
- **MITRE ATT&CK Tactics:** Especially Initial Access (how the web shell arrives, for example via an insecure file upload or RCE) and Persistence (how it remains accessible as a backdoor through the web server).

💡 **Extra: SOC, Pentester, and DFIR Perspective**
- **SOC / Blue Team perspective:** A web shell is often the bridge between an external web flaw and internal activity on the server. If you see a web server spawning processes like `whoami`, `id`, `uname -a`, `powershell.exe`, `cmd.exe`, `curl`, or `wget`, that is a high signal of possible compromise at the application/web layer.
- **Pentester / Red Team perspective:** During an authorized pentest or red team simulation, a web shell is used to verify RCE/file upload vulnerabilities and for easy access over HTTP without needing complex reverse shell ports that might be blocked by an egress firewall but HTTP/POST patterns and disk changes are exactly what defenders hunt for.
- **DFIR perspective:** Web shells often leave clear artifacts in multiple places: an unusual file in the web root directory (for example `/var/www/html` or `C:\inetpub\wwwroot`), an entry in `access.log` with suspicious parameters and response sizes, as well as a parent-child process chain (`apache2`/`nginx`/`w3wp.exe` → `/bin/sh` or `cmd.exe`).

---

## Task 2: Web Shell Overview

📌 **What Is a Web Shell?**
To effectively detect web shells, it is important to understand what they are, how attackers deploy them, and the vulnerabilities that they exploit.

A web shell is a malicious program uploaded to a target web server, enabling adversaries to execute commands remotely. Web shells often serve as both an initial access method (via file upload vulnerabilities) and a persistence mechanism (long-term access maintenance).

Once access has been gained on a compromised server, attackers can use a web shell to move through the kill chain:
- performing reconnaissance,
- escalating privileges,
- moving laterally, and
- exfiltrating data.

The text notes a simple example of a web shell named `awebshell.php` that can run commands remotely through the web interface. The web shell is located in the `/uploads` directory of the target server `10.10.10.100`, and on the web interface a command line for entering and executing commands is seen, an input field, a run button, and output showing the contents of the current directory.

🧱 **How Web Shells Look and How They Function**
In practice, web shells range from single-line "one-liner" scripts to complex managers with a user interface:
- **Simple (One-liners / Minimal shells):** Short code that reads a command from `$_GET`, `$_POST`, or `$_REQUEST` and executes it via functions such as `system()`, `exec()`, `shell_exec()`, `passthru()`, `proc_open()`, `popen()`, or `eval()`.
- **Advanced web shells (Feature-rich / Obfuscated shells):** Include a file system browser, file upload/download, database, reverse shell modules, passwords or access tokens, and often use obfuscation (`base64_decode`, `gzinflate`, `str_rot13`, dynamic function calls) to make static signatures harder.

🚪 **How Attackers Introduce a Web Shell (Access Vectors)**
A web shell rarely appears on its own — it is most often the result of a prior flaw or compromise:
1. **Unrestricted File Upload:** A form for a profile picture, CV, or document does not properly check extension, MIME type, or content, so the attacker uploads a `.php` or `.aspx` file into a directory executed by the web server.
2. **Remote File Inclusion / Local File Inclusion (RFI / LFI) + Log Poisoning:** The attacker includes a remote script or injects PHP code into logs/files that are then executed via LFI.
3. **Arbitrary File Write / SQLi / RCE:** Through another vulnerability (for example SQL injection with writing a file, deserialization, or a vulnerable plugin/CMS such as WordPress/Joomla/Exchange/MOVEit) the attacker writes a script to disk.
4. **Compromised Credentials:** The attacker enters an admin panel or via stolen credentials/SSH/FTP and directly places a web shell for persistent access.

🔍 **Why They Are Dangerous and Where They Appear**
- **Same privileges as the web server:** Commands execute in the context of the web server service, allowing reading configuration files (often with database credentials or API keys), moving through files, and attempts at local privilege escalation.
- **Typical locations:** Often hidden in upload directories (`uploads/`, `media/`, `tmp/`, `cache/`) or disguised with names resembling legitimate files (`config_bak.php`, `jquery-cache.php`, `thumb.php`) so they are not noticed right away.
- **HTTP timeout limitations:** Because communication goes over HTTP/HTTPS request-response, long or interactive commands can hit a timeout or require multiple consecutive requests, which is why attackers often use the web shell to download and start more persistent access.

🚀 **Web Shell Deployment**
For an attacker to upload and execute a web shell, the following are required:
- a file upload vulnerability,
- a misconfiguration, or
- prior access to the system.

These vulnerabilities arise when an application fails to validate properly:
1. file type,
2. extension,
3. content, or
4. destination.

While web shells are used as an initial access vector, they can also serve as a persistence mechanism if the attacker has already compromised the system and wants to maintain long-term access.

Example from the text (uploading pet photos): Imagine a simple website that allows you to upload your pet photos. The website is intended for storing images. However, if developed insecurely, an attacker may upload a web shell like `shell.php` or `mydog.aspx` and gain command execution on the server.

🌐 **Examples in the Wild**
1. **Hafnium & ProxyLogon**
   - Hafnium, a Chinese-based APT, uploaded `.aspx` web shells to Windows Exchange servers in directories such as `\inetpub\wwwroot\aspnet_client\`.
   - They have also been seen modifying existing `.aspx` files in directories such as `\install_path\FrontEnd\HttpProxy\owa\auth\`.
   - Once the web shell is successfully deployed, Hafnium continues on to execute commands, perform reconnaissance, dump credentials, further establish persistence through new user accounts, move laterally, exfiltrate data, and cover their tracks to evade detection.
2. **Conti Ransomware Attackers**
   - Conti Ransomware threat actors abused a similar vulnerability in Microsoft Exchange, which allowed them to upload an `aspnetclient_log.aspx` file to the same `\aspnet_client\` directory as Hafnium.
   - Within minutes of the initial web shell upload, they uploaded a backup web shell and mapped out the network's computers, domain controllers, and domain administrators.

✅ **Answers to Questions from Task 2**
❓ **Question 1**
Which MITRE ATT&CK Persistence sub-technique are web shells associated with?
- **Answer:** `T1505.003` (Server Software Component: Web Shell — a sub-technique under Persistence where attackers install malicious scripts/web shells on web servers for persistent access over the web).

❓ **Question 2**
What file extension is commonly used for web shells targeting Microsoft Exchange?
- **Answer:** `.aspx` (because Microsoft Exchange uses ASP.NET / IIS infrastructure where `.aspx` files are executed by the web server).

💡 **Extra: SOC, Pentester, and DFIR Perspective**
- **SOC / Blue Team perspective:** When monitoring web servers (especially IIS/Exchange and Linux web servers), watch the locations where scripts are stored or executed (such as `\aspnet_client\`, `owa\auth\`, `/uploads/`), watch for new or modified `.aspx`/`.php` files, and watch for anomalies in HTTP traffic for example unexpected POST or GET requests with command parameters to image/upload directories, or the appearance of backup web shells shortly after the first suspicious access (as in the Conti case).
- **Pentester / Red Team perspective:** To prevent or understand web shell upload, when testing upload functionality checks are made on whether the application validates by allowlist (allowed extensions like `.jpg`, `.png`), checks content/magic bytes, renames files, stores them outside web root, or places them in a directory where script execution is disabled. In real scenarios after initial access attackers often place a backup web shell too so they do not lose access if the first file is deleted or detected.
- **DFIR perspective:** In a forensic investigation of a server like Microsoft Exchange after a web shell incident, it is critical to check all known and potential paths (including `\inetpub\wwwroot\aspnet_client\` and `\FrontEnd\HttpProxy\owa\auth\`), look for backup web shells or modified legitimate `.aspx` files, and immediately check the timeline for rapid steps after installation: network mapping, discovering Domain Controllers and Domain Admins, creating new accounts, and credential dumping.

---

## Task 3: Anatomy of a Web Shell

📌 **Legitimate Function Abuse**
Web shells rely on the abuse of legitimate functions that already exist within programming languages and environments. By themselves, these functions are created for legitimate administrative or system tasks, but when user input is not properly controlled and validated, they become a vector for executing arbitrary commands.

In PHP, common system execution functions that can be abused are:
- `shell_exec()`: Executes a command via shell and returns the complete output as a string.
- `exec()`: Executes an external program/command and optionally writes the output into a variable (array of lines) and returns the last line or status code.
- `system()`: Executes an external command and directly prints the output to standard output (in the HTTP response), returning the last line of output.
- `passthru()`: Executes an external command and passes the raw binary or textual output directly to the output (useful for binary data).

🔍 **Under the Hood: How a Simple PHP Web Shell Works**
The text explains the internal logic of a simple web shell written in PHP, divided into logical steps and user interface:
1. **Checks if the `cmd` parameter is present in the URL:** Checks whether the `cmd` parameter is present in the URL (for example `?cmd=whoami`).
2. **Stores the user supplied command in the variable `$cmd`:** The user-supplied command is stored in a variable, for example `$cmd`.
3. **Executes the command using `shell_exec()`:** The command is executed using an execution function, such as `shell_exec()`.
4. **Displays the output:** The result of the executed command is displayed in the response.
5. **HTML for the user interface:** The HTML part that builds the page.
6. **Command to execute:** Field/form where the command is entered or submitted.
7. **Output:** The part where the result of the executed command is displayed.

Web shells vary in complexity and capabilities. They can range from simple one-liners that execute commands via a URL, to fully-featured interfaces with graphical user interfaces (GUIs), password protection, and built-in file managers.

⚡ **A Web Shell in Action**
A web shell has been deployed on our lab machine at: `http://MACHINE_IP:8080/files/awebshell.php`
It can be accessed directly via browser or by command line, utilizing `curl`.

**Important Rule for URL-Encoding on the Command Line**
Don't forget to URL-encode your commands if accessing the shell via command line so special characters (such as spaces, `&`, `;`, `|`, `/`, `?`) are not misinterpreted by the URL or by the shell:
- **Format:** `/awebshell.php?cmd=<encoded_command>`
- **Example:** `ls -la` becomes `ls%20-la` (because a space in URL encoding is `%20`).
- **Tool:** You can use CyberChef to encode the commands.

🖥️ **Set up your virtual environment**
To successfully complete this room, you'll need to set up your virtual environment. This involves starting the Lab Machine (Start Lab Machine), ensuring you're equipped with the necessary tools and access to tackle the challenges ahead.

✅ **Questions from Task 3**
❓ **Question 1**
Access the shell and determine which account you have access to by running the `whoami` command.
- **How it is performed:**
  - Via browser: open `http://MACHINE_IP:8080/files/awebshell.php?cmd=whoami%20` (or `http://MACHINE_IP:8080/files/awebshell.php?cmd=whoami`, or enter `whoami` in the command field and click Run).
 **Answer:** `www-data`

  - <img width="1381" height="867" alt="whoami url" src="https://github.com/user-attachments/assets/bd5e8d63-fbf8-44e3-90ad-85eb5693fd99" />

---

  - Via terminal (preku terminal) with `curl`: `curl -s "http://MACHINE_IP:8080/files/awebshell.php?cmd=whoami"`
- **What it shows:** The user account under which the web server process runs (`www-data`).

<img width="1298" height="804" alt="terminal whoami curl" src="https://github.com/user-attachments/assets/815d8832-9ade-4c6a-a981-4caabc6f3048" />

---

❓ **Question 2**
List the directory contents and find the flag using the `ls` and `cat` commands.
- **How it is performed:**
  - First check the contents of the current or relevant directory (for example `ls -la`, URL-encoded as `ls%20-la` in `curl`): `curl -s "http://MACHINE_IP:8080/files/awebshell.php?cmd=ls%20-la"`
  - Once you see the name of the file with the flag in the listing, read it with `cat` (for example `cat flag.txt` → `cat%20flag.txt`, or with the corresponding path/filename that appears): `curl -s "http://MACHINE_IP:8080/files/awebshell.php?cmd=cat%20flag.txt"`
  - *(Note: If the command contains special characters such as `/`, space, or special symbols, always check the URL-encoded form to avoid errors during transfer over HTTP.)*
- **Answer:** `THM{W3b_Sh3ll_Usag3}`

<img width="1385" height="341" alt="flag txt " src="https://github.com/user-attachments/assets/7237b2a2-0575-4b22-9514-c6e279bca6f6" />

---

💡 **Extra: SOC, Pentester, and DFIR Perspective**
- **SOC / Blue Team perspective:** In `access.log` and at the WAF/IDS level, web shells often leave characteristic patterns such as repeated requests to unusual scripts in subdirectories (`/files/`, `/uploads/`) with query parameters like `?cmd=...`, `?exec=...`, `?c=...`, followed by varying response sizes depending on whether the command returned short or long output. At the host level, monitoring checks whether the web server process (`apache2`, `nginx`, `php-fpm`) spawns unexpected child processes (`/bin/sh`, `bash`, `whoami`, `ls`, `cat`).
- **Pentester / Red Team perspective:** When testing via a web shell, special characters in commands (`&`, `|`, `;`, `+`, `%`, `=`) can break the query string if not properly URL-encoded, and with `curl` in bash attention must also be paid to quotes (`"..."`) so the local shell does not interpret them before they reach the server. In practice, attackers often use POST instead of GET so commands do not remain in the URL query string, although web server logs still record the requests.
- **DFIR perspective:** During forensic analysis of a web shell like `awebshell.php`, first check when the file was created/modified on the file system, which user/process wrote it, and what its full content is (which PHP functions are used, whether there is obfuscation or additional scripts in the same directory). Then correlate `access.log` entries (source IP address, timestamps, User-Agent, status codes, and response sizes) to reconstruct what exactly was executed through the shell.

---

## Task 4: Log-Based Detection

📌 **Web Server Logs**
Because web shells rely on the abuse of web servers, web server logs are a natural place to start our hunt for evidence. In this task we explore what to look for in popular web servers like Apache and Nginx. Understanding the difference between normal and suspicious behavior can help uncover malicious activity.

While the format of web server logs varies depending on the service, access logs generally follow a similar structure and include the following information:
- The remote log name field (for example `identd`) is typically represented by a hyphen (`-`), as it is a legacy field that is rarely used today, but it still appears in access logs for compatibility.
- Similarly, the authenticated user field is usually shown as a hyphen (`-`) as well, unless the server required prior authentication, in which case it may contain the actual username.

🌐 **Web Indicators**
**Unusual HTTP Methods & Request Patterns**
- Repeated GET requests in quick succession could mean an attacker is probing for a valid place to upload a shell.
- POST requests to valid upload locations following repeated GET requests.
- Repeated GET or POST requests to the same file could indicate web shell interaction.

<img width="1077" height="236" alt="web final general thm !" src="https://github.com/user-attachments/assets/6f0513d5-5a28-4d5b-8e48-3a3ccffcccd4" />

---

**Request Methods To Be Aware Of**

| HTTP Method | Normal Usage | Possible Abuse |
| :--- | :--- | :--- |
| **GET** | Retrieve a resource | Used for recon or interacting with a web shell |
| **POST** | Submit data to the server | Upload or interact with a web shell |
| **PUT** | Upload or replace a file on the server | Upload a web shell |
| **DELETE** | Remove a resource from the server | Cleanup methods |
| **OPTIONS** | Requests methods that are supported | Reconnaissance |
| **HEAD** | Similar to GET but only returns headers | To detect files |

**Potential Web Shell Attack Sequence**
In the text we walk through a potential web shell attack sequence using the indicators discussed so far:
- Note that each request shares the same client IP and user agent, and response codes and timestamps should also be noted.
- Common status codes in such scenarios are `200 OK` (successful access/execution) and `404 Not Found` (non-existent path/file during probing/scanning).

**Suspicious User-Agents & IP Addresses**
The User-Agent identifies the client making requests to the web server and provides information about the browser, device, and operating system:
- **Altered User-Agents:** For example `Mozilla/4.0+(+Windows+NT+5.1)` shortened to `Mozilla/4.0`.
- **Outdated User-Agents:** For example `Mozilla/4.0 (compatible; MSIE 6.0)` — MSIE 6.0 released in 2001.
- **Blacklisted User-Agents:** For example `curl/1.XX.X` or `wget/1.XX.X`.
- **Suspicious IP Addresses:** If a network normally only sees internal traffic, then an outside IP address would be suspicious.

**Query Strings**
A query string is the part of the URL that associates values with a parameter, for example:
`example.php?query=somequery`
- Abnormally long or suspicious query strings, especially containing keywords like `cmd=` or `exec=`.
- Encoded query strings: For example `?query=whoami` becomes `?query=d2hvYW1p` when Base64 encoded. CyberChef is an excellent tool for decoding Base64 and many other forms of encoding and obfuscation.

**Missing Referrer**
The referrer shows the URL the users visited before being linked to the current page:
- A missing referrer can be potentially indicative of web shell activity.
- There are valid reasons why a referrer might be missing (e.g., browsers blocking them for privacy, if a URL is directly accessed).

**Sample Suspicious Web Request**
In the sample are listed the following characteristics:
1. Known malicious or untrusted IP address.
2. Abnormal timestamp. Perhaps outside of normal business hours.
3. POST request with a search query string to a malicious file.
4. No referrer — so this page was accessed directly (not always a valid indicator).
5. A suspicious User-Agent string that is not typically associated with a web browser.

📋 **Auditd on Linux**
Auditd is a native Linux utility that tracks and records events, creating an audit trail. Rules can be created for auditd, which determine what is logged in the `audit.log`. Rules can be highly configured to match specific conditions, such as when certain programs are run or files are modified in a particular directory.

In the example `ausearch` is used to search for any logs matching the `web_shell` rule:


user@tryhackme$ ausearch -k web_shell
time->Wed Jul 23 06:20:36 2025  // A log matching the web_shell rule
"name = /uploads/webshell.php"
"OGID = www-data"



🔗 **Web & Auditd Correlation + Leveraging SIEM Platforms**
**Web & Auditd Correlation**
Detecting web shells effectively requires correlating multiple log sources. Combining web access and error logs with auditd provides more insight and can confirm if a file was created, modified, or executed, and by which user or process:

* A suspicious POST request in web logs can be linked to an audit event that includes a `creat` or `execve` syscall, showing a script wrote a file or ran commands.
* Combining this information helps us build a clearer picture of the attack sequence.

**Leverage SIEM Platforms**
Some benefits of SIEM (Security Information and Event Management) platforms include:

* Centralized log collection and correlation, which is especially useful when dealing with many different log types.
* Targeted queries can be created to uncover signs of malicious activity, including web shells.
* Allows analysts to search and analyze logs more efficiently.

✅ **Answers to Questions from Task 4**
❓ **Question 1**
What is the part of the URL that associates values to parameters and can be a valuable indicator of web shell activity?

* **Answer:** `query string` (or `Query string`)

❓ **Question 2**
What auditd syscall would confirm that a file was written to disk following a suspicious POST request to `/upload.php`?

* **Answer:** `creat`

💡 **Extra: SOC, Pentester, and DFIR Perspective**

* **SOC / Blue Team perspective:** In `access.log`, a POST request to `/upload.php` with status `200 OK` followed by GET/POST requests to the new file in `/uploads/` and varying response sizes is a strong indicator for investigation. When that signal is linked with auditd (`creat` for creating a file and `execve` for executing commands under `www-data`), false positives drop significantly.
* **Pentester / Red Team perspective:** When testing for upload and command execution, using obvious User-Agent strings (`curl`, `sqlmap`), unencoded commands with `cmd=`/`exec=`, or direct accesses without a referrer easily leaves a trace in logs. That is why in real scenarios it is observed how even encoded parameters (Base64, URL encoding) or a changed User-Agent can still be caught via anomalous request frequency, unusual paths, or `execve` events on the host.
* **DFIR perspective:** For full reconstruction of an incident involving a web shell, the investigator compares the timeline from web `access.log` and `error.log` with `/var/log/audit/audit.log` (`ausearch`), checking when exactly the file was written (`creat` / `openat`), when it was first executed (`execve`), and which additional commands or processes were launched from the web server context.

---

## Task 5: Beyond Logs

📌 **File System Analysis**
An attacker's web shell must be stored somewhere. Analyzing web server files is crucial in identifying uploaded web shells or locating files modified to include a web shell payload.

It should be noted that some platforms like WordPress and Django store page content in a database rather than a file system, so malicious code may be injected into posts, themes, or settings and won't appear in normal file system searches.

**Common Web Server Directories Where Web Shells Are Typically Placed**

* **Apache:** `/var/www/html/` — default on most Linux distros.
* **Nginx:** `/usr/share/nginx/html/` — default on many Linux setups.

Even if a custom root path is configured, attackers can guess or scan for common upload directories, like `/uploads/`, `/images/`, or `/admin/` like we saw in Task 3. Temporary directories like `/tmp` can also be abused if file permissions are not configured securely.

**Suspicious or Random File Names**
Can be used by attackers to evade detection. Be on the lookout for names that deviate from standard application files:

* Monitor files with executable extensions like `.php` & `.jsp`.
* Be on the lookout for double extensions to disguise malicious files, for example `image.jpg.php`.

**Helpful Commands: `find` and `grep**`
You can use `find` to search for recently modified scripts. In the example below, it is used to search the `/var/www` directory for `.php` files modified between two specific dates using the `-newerct` option. Another helpful tool, `grep`, can be used to track down suspicious functions like `eval(` within files. In the example below, we use it to search the WordPress directory `wp-content`:

```text
user@tryhackme$ find /var/www -type f -name "*.php" -newerct "2025-07-01" ! -newerct "2025-08-01"
/var/www/html/uploads/awebshell.php          // Web shell created between the dates above.

user@tryhackme$ grep -r "eval(" wp-content/
wp-content/uploads/awebshell2.php :eval(b64_dd($['cmd']));  // Web shell containing eval(

```

🌐 **Network Traffic Analysis**
Network traffic analysis allows analysts to go beyond logs by examining the data exchanged between a client and a server. By inspecting packet payloads, it becomes possible to observe attacker behavior on a more detailed level.

Many of the indicators that analysts need to be on the lookout for in log analysis can be applied to network traffic analysis as well:

* Unusual HTTP Methods & Request Patterns
* Suspicious User-Agents & IP Addresses
* Encoded Payloads
* Malicious Code or Commands in Request Bodies
* Unexpected Protocols or Ports
* Unexpected Resource Usage
* Web Server Processes Spawning Command Line Tools

Packet captures (PCAP) provide important details that can be critical in confirming an attack. For example, in a PCAP showing a `POST /upload.php` request, you might see a PHP web shell (`webshell.php`) being uploaded directly with the shell's source code visible in the payload. This level of detail helps further validate exploitation attempts.

**Some Useful Wireshark HTTP Filters**

* `http.request.method == “METHOD”` — hunting for repeated or unusual requests can be useful.
* `http.request.uri contains “.php”` — can be helpful in finding suspicious or modified files.
* `http.user_agent` — used to locate unusual or outdated User-Agents.

The text also lists a complete list of Wireshark HTTP filters, as well as looking at the same attack chain as Task 3 in Wireshark (attack sequence flow through in Wireshark and a packet showing indicators and the shell payload in Wireshark).

✅ **Answers to Questions from Task 5**
❓ **Question 1**
What command would you use to locate `.php` files in the `/var/www/` directory?

* **Answer:** `find /var/www/ -type f -name "*.php"`

❓ **Question 2**
Which Wireshark filter would you use to search specifically for PUT requests?

* **Answer:** `http.request.method == "PUT"`

### 💡 Extra: SOC, Pentester, and DFIR Perspective

* **SOC / Blue Team perspective:** During combined file system and network traffic analysis, look for matches between `POST` or `PUT` requests to upload paths in traffic and the appearance of new files in `/var/www/html/`, `/usr/share/nginx/html/`, `/uploads/`, or `/tmp` — especially with double extensions (such as `.jpg.php`) or with suspicious calls in the code (`eval(`, `base64_decode`, `system(`, `shell_exec(`).
* **Pentester / Red Team perspective:** When testing for upload/web shells, attackers often try to bypass simple filters through double extensions, storing in upload directories, or obfuscating the payload but deep inspection of the packet payload in PCAP and searching through the file system (`find` and `grep`) often reveal both the content of the uploaded file and the time window when it was created.
* **DFIR perspective:** When performing forensic analysis on a server after suspicious activity, searching with `find` by time window (`newerct`) helps find files created or modified right around the moment of compromise, while `grep` helps for quick scanning for suspicious functions but it should be kept in mind that on CMS platforms like WordPress part of the malicious logic can also be in the database or themes, so the file system and database should be examined together.

---

## Task 6: Investigation

### 📌 Investigation Scenario

In this task you are called to investigate potential signs of compromise on a **WordPress** site. Suspicious activity has been reported, and your goal is to analyze the available logs to identify indicators of web shell usage.

You access the lab machine from **Task 3** via split screen or via **SSH**.

#### Credentials

*(Only needed if you are using your own machine)*

* **Username:** `ubuntu`
* **Password:** `TryHackMe!`
* **IP address:** `10.114.153.208`
* **Connection via:** `SSH`
* **Connection command:** `Bash`
```bash
ssh ubuntu@10.114.153.208

```



### 📄 Log Source and What to Pay Attention To

Apache access logs have been provided at the path:
`/var/log/apache2/access.log`

When reviewing the logs, it is important to watch for:

* repeated or suspicious requests (especially ones to `.php` files),
* strange request patterns (check different status codes / `response codes`),
* unusual `User-Agent` values (for example `curl/0.00.0`).

This is also a great chance to use tools like `grep` to filter the access log file. For example:

```bash
cat /var/log/apache2/access.log | grep "404"

```

can help highlight logs that contain `404` error responses. Once you start building a profile on the attacker, you can further refine your search.

### 🔍 Methodology for Answering Questions in Task 6

*(Since this investigation is carried out live on the lab machine over `/var/log/apache2/access.log` and on the file system where the web shell is located, here is how step by step you arrive at each answer after connecting via SSH to `10.114.153.208`.)*

#### ❓ Question 1: Which IP address likely belongs to the attacker?

* **How to investigate:** Review `/var/log/apache2/access.log` with the command: `cat /var/log/apache2/access.log | grep ...` or by counting requests per IP with `awk '{print $1}' /var/log/apache2/access.log | sort | uniq -c | sort -nr`. Look for an IP address making frequent scans/requests, using an unusual `User-Agent` (such as `curl/0.00.0`), and moving from probing to exploitation.
* **What to write:** The specific IP address of the attacker that you extract from `access.log`.
* **Answer:** `203.0.113.66`

<img width="1290" height="855" alt="fin ip answ attacker" src="https://github.com/user-attachments/assets/6e4f0e6f-51c2-4542-849e-a64fe92acf66" />

---

#### ❓ Question 2: What is the first directory that the attacker successfully identifies?

* **How to investigate:** Once you isolate the attacker's IP address (for example `grep "<ATTACKER_IP>" /var/log/apache2/access.log`), follow the first requests where the attacker requests directories/paths and pay attention to when they first get a successful status code (such as `200` or `301`/`302` instead of `404`), which shows they found an existing directory.
* **What to write:** The first identified directory from the logs (in the format as it appears in the task/path).
* **Answer:** `wordpress`

<img width="1270" height="845" alt="wordpress " src="https://github.com/user-attachments/assets/d08bd3c6-e5b0-40d4-b0e0-a4d1acae053c" />

---

#### ❓ Question 3: What is the name of the .php file the attacker uses to upload the web shell?

* **How to investigate:** In the lines from the attacker in `access.log`, look for requests (especially `POST` or requests to upload logic/script) that include a `.php` file to upload the web shell (for example via a parameter or a request to an upload endpoint).
* **What to write:** The name of the `.php` file the attacker uses to upload the web shell.
* **Answer:** `upload_form.php`

<img width="1277" height="867" alt="upload_form php" src="https://github.com/user-attachments/assets/25d5c825-f26c-480d-81a3-06ceeb04ff0d" />

---

#### ❓ Question 4: What is the first command run by the attacker using the newly uploaded web shell?

* **How to investigate:** Once the web shell is uploaded, follow the next requests from the same IP address to the new web shell file in `access.log`. Check the query string (for example `?cmd=...`) for the first executed command (often URL-encoded, so decode it if there is `%20` or other encoded characters).
* **What to write:** The first command the attacker executes through the newly uploaded web shell.
* **Answer:** `whoami`

<img width="1274" height="852" alt="whoami cmd" src="https://github.com/user-attachments/assets/10024c93-bd66-484f-9c80-d59f8b3a56c1" />

---

#### ❓ Question 5: After gaining access via the web shell, the attacker uses a command to download a second file onto the server. What is the name of this file?

* **How to investigate:** Continue following the subsequent commands in `access.log` to the web shell until you come across a command to download a file (for example with `curl`, `wget`, `python`, `php`, etc.) and extract the name of the second file downloaded onto the server.
* **What to write:** The name of the second file downloaded onto the server.
* **Answer:** `linpeas.sh`

<img width="1285" height="827" alt="linpeas sh" src="https://github.com/user-attachments/assets/a9ec85c3-bb7e-4c05-95b5-3a03caa47682" />

---

#### ❓ Question 6: The attacker has hidden a secret within the web shell. Use cat to investigate the web shell code and find the flag.

* **How to investigate:** Find the path to the web shell file on the server (according to the previous steps from the logs/file system) and read its contents with `cat`, for example: `Bash`
```bash
cat /var/www/html/wordpress/wp-content/uploads/shadyshell.php

```


In the source code of the web shell look for the hidden flag.
* **Answer:** `THM{W3b_Sh3ll_Int3rnals}`

<img width="1270" height="854" alt="shadyshell flag" src="https://github.com/user-attachments/assets/2621c781-f077-4a45-ae87-32587812aeb1" />

---

### 💡 Extra: SOC, Pentester, and DFIR Perspective

* **SOC / Blue Team perspective:** In such an investigation over `access.log`, the fastest way to separate the noise is a combination of filtering by `User-Agent` (such as `curl/0.00.0`), reviewing status codes (`404` when scanning → `200`/`302` on hit or upload), and following the chronology by IP address. When you see consecutive calls to a new `.php` script with parameters, that is a classic indicator of active web shell usage.
* **Pentester / Red Team perspective:** When simulating a compromise of a WordPress environment, the attack sequence usually follows a clear order: reconnaissance and finding directories/paths → abusing upload functionality or a vulnerability to place a `.php` shell → executing an initial command to check access and the environment → downloading an additional tool/file onto the server. Even when the shell contains a hidden note or flag in the code itself, its existence on disk and the calls to it in `access.log` make it visible.
* **DFIR perspective:** Alongside reading `access.log` and inspecting the web shell itself with `cat`, in a real forensic analysis of a WordPress host it would be useful to check `error.log`, the metadata of the web shell and the second downloaded file (hashes, timestamps, permissions), as well as any processes or changes in WordPress directories (`wp-content/uploads`, themes, plugins) to confirm whether there is other persistence.

---

## Task 7: Conclusion

### 📌 Room Summary: Multi-Layered Web Shell Detection

With **Task 7** the **Detecting Web Shells** room wraps up a practical journey from understanding the anatomy of web shells and their role in the attack chain, through log, file system, and network traffic analysis, all the way to correlating indicators in real and simulated scenarios.

The key pillars we covered throughout this room are:

* **What web shells are and how they function:** Malicious scripts (such as PHP or ASPX) that abuse legitimate command execution functions (`system()`, `exec()`, `shell_exec()`, `passthru()`) for initial access or persistence (`MITRE T1505.003`), with capabilities ranging from simple one-liner scripts to multi-feature interfaces and obfuscation.
* **Log-Based Detection:** Reviewing web access and error logs (`Apache`, `Nginx`) for unusual HTTP methods (`GET`, `POST`, `PUT`, `DELETE`, `OPTIONS`, `HEAD`), scanning patterns (`404` → `200`/`301`/`302`), suspicious `User-Agent` values, missing referrer, and encoded or suspicious query strings linked with `auditd` (`ausearch`, `creat`, `execve`) and `SIEM` platforms.
* **File system and network traffic analysis (Beyond Logs):** Searching web directories (`/var/www/html/`, `/usr/share/nginx/html/`, upload paths, `/tmp`) for suspicious/random names or double extensions using `find` and `grep` (with awareness that part of the content on CMS platforms like WordPress can also be in a database), as well as inspecting network traffic and packet captures (`PCAP` / `Wireshark`) for request bodies, uploads, downloads, and processes launched by the web server.
* **Hands-on Investigation:** Reconstructing a full sequence of compromise of a WordPress environment from reconnaissance and identifying a directory, through uploading a web shell and first commands, to downloading an additional file and reading the web shell's code to uncover a hidden artifact.

---

### 💡 Extra: SOC, Pentester, and DFIR Perspective

* **SOC / Blue Team perspective:** The most effective detection of web shells comes when you do not rely on just one artifact combine web logs (for example `POST` to an upload path followed by calls to a new script and parameters), `PCAP`/network telemetry, file system changes, and host processes (`www-data` or `w3wp.exe` spawning a shell/commands or downloading tools).
* **Pentester / Red Team perspective:** Understanding how defenders hunt web shells through log signatures, anomalous parameters, double extensions, `find`/`grep` searches, `auditd` events, and network captures helps see how quickly an insufficiently protected or noisy approach can be detected, while also highlighting key security controls for defense (strict validation of uploaded files, disabling script execution in upload directories, least privilege, and good monitoring).
* **DFIR perspective:** In every web shell incident, a key goal is to preserve and connect evidence before changes are made: the timeline from `access.log`/`error.log`, metadata and content of the web shell and any additionally downloaded files, `auditd`/system logs, and any signs of further movement (`recon`, `credential access`, `lateral movement`, or backup web shells).
