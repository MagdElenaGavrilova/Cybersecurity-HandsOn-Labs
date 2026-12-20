# SIEM Log Analysis

Learn how SIEM solutions can be used to detect and analyse malicious behaviour.

## Task 1: Introduction (Introduction to Log Analysis with SIEM)

### 1. What is the goal of this room?

Previously we learned about EDR and Wazuh, but in the real world analysts work every day with central log collection platforms (such as Splunk). This room helps us master the following:

* Understanding Data Sources: Knowing which logs come from where (Windows, Linux, Web servers, network devices) and how each of them helps piece together the entire attack chain.
* Data Correlation: Connecting scattered pieces of information from different places to see the full picture of the incident.
* Practical Analysis: Searching and triaging malicious behaviour directly through the Splunk web interface.

### 2. Key rules for working in the lab:

* Tool: We work with the Splunk Web Interface.
* Time Range: When searching data in the practical exercises, always use the "All Time" range unless stated otherwise, so you don't miss an older event.
* Indexes: Logs in Splunk are stored in separate "indexes" for each practical exercise.

💡 Extra Pro-Tip: Why is Splunk so valued worldwide?

* Splunk is a giant in the SIEM and Log Management industry. It uses a powerful search language called SPL (Search Processing Language).
* Once you learn how to filter, join, and visualise logs in Splunk, you can find any type of attack in millions of rows of data in just a few seconds. It is a core tool for every serious SOC Level 2 analyst!

## Task 2: Benefits of SIEM for Analysts (Why is SIEM essential in a SOC?)

The text shows the difference between an analyst who has a SIEM (like Ted) and an analyst who has to manually collect data from every device separately (like Emily). The key benefits are:

### 1. Centralisation

* What it represents: Collecting all logs from different sources (network devices, cloud services, identity providers, endpoints) into one single place.
* Why it is important: It saves the analyst's most precious time. Instead of logging into five different platforms (IPS, EDR, Firewall, Active Directory), the analyst sees everything in one view and grasps the full picture much faster.

### 2. Correlation

* What it represents: Connecting scattered pieces of information from different systems to form a logical whole (like putting together a puzzle).
* Example from the text: You get an alert from the network IDS for network scanning, but you only have an IP address. Through correlation with Windows Event Logs or Sysmon, you find out which exact user is behind that IP address, which process executed it, and which tool they used.

### 3. Historical Events

* What it represents: The ability to go back in time and analyse old logs.
* Why it is important: If a suspicious login from a foreign country appears now, the analyst can check historical logs to see whether that user previously logged in from that location, which helps determine whether it is a false positive or a real attack.

💡 Extra Pro-Tip: The power of "Time Range" in SIEM

* When investigating in Splunk or another SIEM, the time range is your best friend.
* Attackers often hide in the network for weeks before carrying out the main damage (Dwell Time). The SIEM system's ability to retain logs for months (or even years) allows the analyst to go back in time and find the moment of the hacker's Initial Access into the network!

### 1. Answers to Task 2 questions:

* First question: What is the process of linking data from multiple sources to identify relationships between individual events called? Answer: Correlation (or Data Correlation).
* Second question: What is the process of collecting and storing log data from multiple systems and sources into a single, unified location for easier analysis called? Answer: Centralisation (or Centralization).

## Task 3: Log Sources Overview (Overview of Log Sources, Time, and Normalisation)

The text uses the tree metaphor to show that the organisation is a whole, and the "roots" are the different systems feeding it with logs. The key categories are:

### 1. Types of Log Sources

* Host-Based Log Sources: Come from workstations and servers (web, SQL, DNS).
* Why they are important: Almost every attack eventually involves some activity on hosts (e.g., malware execution, user creation, suspicious processes).


* Network-Based Log Sources: Come from network devices such as Firewalls, routers, IDS, and IPS.
* Why they are important: They give us insight into how devices communicate with each other over the network (who connects to whom, where traffic breaches occur).


* Web-Based Log Sources: Logs from the company's web applications.
* Why they are important: Attackers very often gain initial access through vulnerabilities in web applications, so monitoring them is a daily duty of a SOC analyst.


* (In addition to these, there are cloud platforms like AWS/Azure, identity providers like Entra ID, etc.)

### 2. Time Pitfalls in SIEM

* The time problem: Different devices in the network use different time zones. Some are in UTC, others in local time, and some have no time zone defined at all.
* Why this matters for the analyst: If you work in one time zone (e.g., UTC-2), and Splunk displays the logs normalised to another (e.g., UTC+2), it can look as if events happened several hours earlier or later.
* Rule: Always be aware of which time zone you are working in and which time zone the logs in the SIEM system are recorded in, so you don't make a mistake in the attack timeline!

### 3. Logs Normalisation

* What it is: The process of converting different log formats (JSON, XML, plain text) into one standardised format with the same field names.
* Why it is revolutionary: Every piece of software logs in its own way. Without normalisation, an analyst would have to learn a separate "language" for every application. With normalisation, fields are unified (e.g., the user field is always `user` or `username` regardless of whether it comes from Linux or Windows), making searching and filtering extremely easy.

💡 Extra Pro-Tip: Why is normalisation a "lifesaver" on SOC night shifts?

* Imagine investigating an incident at 3:00 AM and having to manually translate what some weird XML format from a Firewall means, then a completely different text from a Linux server.
* Thanks to normalisation in a SIEM (like Splunk or Wazuh), all that raw data is flattened into readable tables. That lets the analyst connect which user from which IP address performed an action in seconds, without losing their mind in technical syntax!

### 1. Answers to Task 3 questions:

* First question: What is the process of converting logs from different formats into a single format for easier analysis in a SIEM? Answer: Normalisation (or Log Normalisation).
* Second question: Which log source type can be used to detect the execution of a malicious script? Answer: Host-Based (or Host-Based Log Sources / Host).
* Explanation: Script execution (such as PowerShell, Bash, or malware) happens on the endpoints themselves (servers and workstations), meaning those events are recorded in host-based logs (such as Windows Event Logs, Sysmon, or Linux auth/syslog).

## Task 4: Windows Logs (Sysmon and WinEventLogs in Practice)

The text shows how combining Sysmon and Windows Event Logs gives us a complete picture of what the attacker is doing on the compromised machine.

### 1. Sysmon (System Monitor)

Sysmon is a tool from Microsoft (Sysinternals) that provides extremely deep telemetry for the system, going beyond standard Windows logs. In the text we saw several key Event Code numbers that every SOC analyst must know by heart:

* EventCode 1 (Process Creation): Logs every time a new process is created.
* Splunk search example:
```spl
index=winenv EventCode=1 *powershell* AND *EncodedCommand* | table _time ComputerName ParentUser ParentImage ParentCommandLine Image CommandLine

```

<img width="1207" height="429" alt="event code 1 general" src="https://github.com/user-attachments/assets/ef0c91a5-03a4-4be4-9b25-9231270651b5" />

---

* What we uncover: Whether someone executed a script with hidden/encoded commands (e.g., obfuscated PowerShell invoking a malicious file from `C:\Users\Public`).


* EventCode 3 (Network Connection): Logs network connections created by processes.
* Splunk search example:
```spl
index=winenv EventCode=3 ComputerName=WINHOST05 | table _time ComputerName Image SourceIp SourcePort DestinationIp DestinationPort Protocol

```

<img width="1194" height="429" alt="event code 3" src="https://github.com/user-attachments/assets/7c302b4f-e3d3-4041-9ba8-3e6487e9cb27" />

---

* What we uncover: Which process made a connection to a suspicious IP address and an unusual port (e.g., port 9999).



### 2. Windows Event Logs (Standard Windows Logs)

Windows has over 200 different log channels, but two are the most critical for security:

* Windows Security Logs:
* Track logons, user creation, privilege changes.
* Key Event Codes: 4720 (A user account was created) and 4722 (A user account was enabled). Attackers use these to establish persistence (a backdoor for re-access later).


```spl
index=winenv EventCode=4720 OR EventCode=4722
| table _time EventCode ComputerName Subject_Account_Name Target_Account_Name New_Account_Account_Name Keywords

```

<img width="1214" height="441" alt="win security log general" src="https://github.com/user-attachments/assets/818ee22d-6974-4119-8bb7-e1f766647d51" />

---

* Windows System Logs:
* Record events from the operating system and services.
* Key Event Codes: 7045 (A new service was installed) and 7036 (Service entered the stopped/running state). Attackers often create new malicious services running under SYSTEM privileges to achieve Privilege Escalation.


```spl
index=winenv EventCode=7045 OR EventCode=7036 ComputerName=WINHOST05
| table _time EventCode ComputerName Service_Name Service_Account Service_File_Name Message

```

<img width="1207" height="500" alt="system log general" src="https://github.com/user-attachments/assets/f8d1ff80-2e6f-4e9e-88a2-571cda0ab109" />

---

### Hands-On Investigation

* Assignment: You are an SOC L1 analyst on shift. You have an alert for a suspicious network connection on port 5678 on host `WIN-105`. The logs are in Splunk index `task4`.
* Basic Splunk search to start: `index=task4`

Let's solve the 4 questions from the practical part step by step:

1. Which IP address was the connection established with?
* How to find it in Splunk: In index `task4`, filter by network events (e.g., using Sysmon EventCode 3 or looking at destination IP addresses where port 5678 appears). Look for the destination IP address field (`DestinationIp` or `dest_ip`).
* Answer: Enter the IP address the host connected to (the external IP shown in the lab).
* `index=4 5678` is how I wrote it
* Answer: 10.10.114.80


2. Which process initiated this suspicious connection?
* How to find it in Splunk: In the same event or by correlating with the process that opened that connection (EventCode 1 and EventCode 3 correlation), look at the executable/process name (`Image` or `process_name`).
* Answer: Enter the name of the malicious executable (e.g., an `.exe` file observed in the lab).
* Answer: SharePoInt.exe


3. What is the MD5 hash of the malicious process from the previous question?
* How to find it in Splunk: In the process details (EventCode 1 or the Sysmon log for the process), look for the hash values field (`Hashes` or specifically `md5`). Splunk automatically extracts this data if recorded by Sysmon.
* Answer: Enter the exact MD5 hash string (a 32-character combination of letters and numbers) for that process.
 ```spl
index=task4 EventCode=1 SharePoInt.exe
| table _time Image CommandLine Hashes

```


* Answer: `770D14FFA142F09730B415506249E7D1`


4. What is the name of the scheduled task that was created on the system?
* How to find it in Splunk: Change the search in Splunk to look for events related to creating scheduled tasks (Scheduled Tasks, which in Windows Security logs use specific Event IDs like 4698, or Sysmon EventCode for Task Scheduler). For example, run `index=task4 *task*` or inspect events with `TaskName`.
* Answer: Enter the name of the Scheduled Task that the attacker created for persistence.
* `index=task4 task`
* Answer: Office365 Install



💡 Extra Pro-Tip: How do Event ID 1 and Event ID 3 correlate in Sysmon?

* When investigating a network connection (EventCode 3), always keep in mind that the connection was opened by a specific process with its own Process ID (PID).
* In Splunk, when you see a suspicious destination IP address or port (like port 5678), take the PID or process name and search backward in time (EventCode 1) to see who started that process, which folder it was launched from (e.g., Temp or Downloads), and with what arguments! This is the main step in every professional incident analysis.

## Task 5: Linux Logs (Analysing Linux Systems in SIEM)

When working with Linux in a SIEM, the two most important log files are:

1. `auth.log` (Authentication): Tracks every login, failed login attempts, use of `sudo` and `su`. Crucial for detecting Brute-force attacks and unauthorised Privilege Escalation.
```spl
index=linux source="auth.log" ubuntu process=sshd
| search "Accepted password" OR "Failed password"

```

<img width="1207" height="500" alt="edited jpg system log g" src="https://github.com/user-attachments/assets/fd89860b-ae07-4b77-93e9-26b405ae98ea" />

---

Privilege Escalation Behavior:
```spl
index=linux source="auth.log" su
| sort + _time

```

<img width="1193" height="331" alt="privilige escalation general" src="https://github.com/user-attachments/assets/892ddbac-e595-49af-851e-a0b12d603406" />

---

2. `syslog` (System Logs): Records general system events, service restarts, background processes, and cron jobs (scheduled tasks in Linux). Very often used to detect Persistence mechanisms.
```spl
index=linux sourcetype=syslog ("CRON" OR "cron")
| search ("python" OR "perl" OR "ruby" OR ".sh" OR "bash" OR "nc")

```

<img width="1205" height="539" alt="sys log cron general linux " src="https://github.com/user-attachments/assets/9b5ea87f-0dc2-44eb-b8a2-eaf01ee498f6" />

---

### Hands-On Investigation in `index=task5`

* Assignment: You have an alert for possible persistence via creation of a new user named `remote-ssh` on an Ubuntu server. The logs are in index `task5`.

Let's solve the 5 questions step by step using Splunk:

1. What was the timestamp of the `remote-ssh` account creation?
* How to find it in Splunk: Search the index for new users or specifically for `remote-ssh`:
```spl
index=task5 remote-ssh

```


* What to look for: Find the event where the user is added (in `auth.log` there are usually commands like `useradd` or `adduser` for `remote-ssh`). Look at the time (`_time`).
* Input format: `YYYY-MM-DD HH:MM:SS` (e.g., `2025-01-15 12:30:45` per the lab example).
* Answer: 2025-08-12 09:52:57


2. Which user successfully escalated their privileges to root prior to the action from the first question?
* How to find it in Splunk: Check logons and transitions to the root user (`su root` or `sudo su`) before the moment the user was created. Search for `su` or `sudo` in `auth.log`:
```spl
index=task5 su OR sudo

```


* What to look for: Which regular user successfully switched to root (for example, a user like `ubuntu`, `admin`, or similar).
* Answer: jack-brown


3. From which IP address did the user from the previous question successfully log in to the system?
* How to find it in Splunk: Once you know the user from the previous question, search their logs for successful SSH login (`Accepted password`):
```spl
index=task5 sshd "Accepted password"

```


* What to look for: Look at the IP address from which that user connected to the system over SSH (`src_ip` or `from`).
* Answer: 10.14.94.82


4. How many failed login attempts occurred prior to this successful login?
* How to find it in Splunk: Before that successful login occurred, there were certainly attempts that ended in failure (`Failed password`). Search for the failed attempts before the exact login time:
```spl
index=task5 "Failed password"

```


* What to look for: Count how many times the failed attempt appeared for that user (this indicates a brute-force attack before the attacker guessed the right password).
* Answer: 4


5. Which port is the persistence mechanism configured to connect to?
* How to find it in Splunk: Check the system logs or cron jobs to see what scripting language or network tool (like `nc` / netcat, or some script) is set to run automatically:
```spl
index=task5 cron OR nc OR bash OR python

```


* What to look for: Find the cron job definition and see which destination port the reverse shell or server is trying to connect to.
* Answer: 7654



💡 Extra Pro-Tip: How to comb through Linux Auth logs like a pro?

* When analysing `auth.log` in Splunk, key words for quick filtering are `Accepted` (for successful logins) and `Failed` (for failed attempts).
* If you see dozens of "Failed password for invalid user root" followed by a single "Accepted password for [username]", that is a classic signature of a successful SSH Brute-force attack after which the attacker gained access and immediately began creating their own users for persistence!

What is `cron` in Linux, really?
Imagine `cron` as an automatic alarm clock or task organiser constantly running in the background on every Linux system.
Normally, when you want to execute something on Linux, you have to manually type the command in the terminal. But what if you want a task to run automatically every day at 3:00 AM, or every 5 minutes, without anyone touching the mouse or keyboard? That's where `cron` comes in.

* Administrators use it for useful things (e.g., automatic backups every night).

Why do hackers (and SOC analysts) love `cron`?
When an attacker manages to breach a system and get root privileges (as we saw in the previous task), their biggest fear is what happens if the server reboots or the administrator changes the password. Then they lose access.
To prevent that, attackers use `cron` to create a Persistence mechanism:

1. The attacker creates a script (e.g., some suspicious file in the `/tmp` folder).
2. Then they tell `cron`: "Please run this little script automatically every 5 minutes, no matter who is logged in."
3. Every time 5 minutes pass, `cron` automatically runs that script, which in turn opens a network connection (reverse shell) back to the hacker. That way, the hacker always stays in the system.

Why did we look for it in Task 5?
In the fifth task, the analyst's job was to discover how the attacker stayed in the system (persistence) after logging in.
When we opened system logs (`syslog`), searching for the word `cron` showed us all scheduled automatic tasks in the system. Through them we saw there was a suspicious script set to run automatically and connect to an external port.

One-sentence summary:
Cron is a system clock for automated tasks in Linux; hackers use it to set up "backdoors" that run on their own, and SOC analysts search for it in logs to uncover those hidden dangers!

In Windows, the equivalent of Linux `cron` is called Task Scheduler.
Here is how both things work:

Windows Task Scheduler vs. Linux Cron

* In Linux: You use `cron` (and files called `crontab`) to tell the system: "Execute this script every day at 2:00."
* In Windows: You use Task Scheduler (either through the GUI, or via the `schtasks` command in PowerShell/CMD) for the exact same purpose—to set up automatic startup of programs, scripts, or services at a certain time or when a certain event happens (e.g., when the computer turns on).

Why does this matter for cybersecurity?
Just as hackers use `cron` on Linux to stay in the system (persistence), on Windows they use Task Scheduler.
In Task 4 we asked what task was created on the system? That exact thing was Windows Task Scheduler—the attacker had set up a hidden task to automatically launch the malicious process (`SharePoInt.exe`) so they wouldn't lose access to the machine.
So:

* Linux = cron
* Windows = Task Scheduler (with command-line tool `schtasks`)

## Task 6: Web Application Logs (Analysing Web Logs in SIEM)

When a company has a website, servers (like Nginx or Apache) generate access logs and error logs. Web logs are among the most important sources because attackers most often try to gain initial access precisely through web applications.

The three main web activities we examine in this task:

1. Brute-Force attack on web login:
* How it is recognised: Very frequent attempts (e.g., more than 25 requests in 5 minutes) to login pages like `/wp-login.php` using the POST method.
* Tool example: Often an automated password-cracking tool like Hydra or Burp Suite appears in the User-Agent field.


```spl
index= method=POST uri_path="/wp-login.php"*
| bin _time span=5m
| stats values(referer_domain) as referer_domain values(status) as status values(useragent) as UserAgent values(uri_path) as uri_path count by clientip _time
| where count > 25
| table referer_domain clientip UserAgent uri_path count status

```

<img width="1193" height="370" alt="web login brute general" src="https://github.com/user-attachments/assets/bc07d900-ccef-4d46-adc2-21c311e5cb3f" />

---

2. Web Shell detection:
* How it is recognised: Requests to scripts or executables (like `.php`, `.asp`, `.jsp`) that return a successful status (`status=200`) and execute in large numbers in a short time. This indicates someone uploaded a "backdoor" (web shell, e.g., some suspicious file like `505.php`) onto the server.


```spl
index=*
| search status=200 AND uri_path IN(*.php, *.phtm, *.asp, *.aspx, .jsp, .exe) AND (method=POST AND method=GET)
| stats values(status) as status values(useragent) as UserAgent values(method) as method
values(uri) as uri values(clientip) as clientip count by referer_domain
| where count > 2
| table referer_domain count method status clientip UserAgent uri

```

<img width="1207" height="444" alt="web shell general" src="https://github.com/user-attachments/assets/8600a829-b167-4574-9b0b-7c51d16f491f" />

---

3. DDoS attack (Distributed Denial of Service):
* How it is recognised: The server goes down under pressure and returns HTTP status 503 (Service Unavailable). We see an astronomical number of requests from certain IP addresses (e.g., over 100,000 requests in 10 minutes) aimed at overloading the resource.


```spl
index= status=503*
| bin _time span=10m
| stats values(referer_domain) as referer_domain values(status) as status values(useragent) as UserAgent values(uri_path) as uri_path count by clientip _time
| where count > 100000
| table _time referer_domain clientip UserAgent uri_path count status

```

<img width="1194" height="423" alt="DDoS general" src="https://github.com/user-attachments/assets/1b0a791e-b48a-4a2d-8005-967d39b55b45" />

---

### Hands-On Investigation in `index=task6`

* Assignment: You have an alert for a spike in web server activity. The logs are in Splunk index `task6`.
* Basic Splunk search to start: `index=task6`

Let's solve the 4 questions using quick Splunk searches:

1. Which URI path had the highest number of requests?
* How to find it in Splunk: To see which path (URL path) has the most requests, use the `stats count` command grouped by `uri_path`:
```spl
index=task6 | stats count by uri_path | sort - count

```


* What to look for: The first result at the top of the list is the URI path with the highest number of requests.
* Answer: Enter that path (e.g., `/login.php`, `/xmlrpc.php`, `/wp-login.php`, or similar).
* Answer: /wp-login.php


2. Which IP address was the source of the activity?
* How to find it in Splunk: Group requests by IP address (`clientip` or `src_ip`) to see who generated the most traffic:
```spl
index=task6 | stats count by clientip | sort - count

```


* Answer: Enter the IP address that is the main source of that traffic.
* Answer: 10.10.243.134


3. How can this activity be classified?
* How to determine it: Based on the number of requests and the path we saw in the first two questions (whether they repeat tens of thousands of times against the same login form or similar), this matches one of the three attack types we examined above.
* Answer: Brute-Force


4. Which tool did the threat actor use?
* How to find it in Splunk: Check the User-Agent field for that IP address to see which software/tool identifies itself in the requests:
```spl
index=task6 clientip="Your_found_IP" | stats count by useragent

```


* What to look for: In the `useragent` field the name of the tool the attacker used will appear (as we saw in theory, for example Hydra or a similar pentesting tool).
* Answer: WPScan



💡 Extra Pro-Tip: Why is the User-Agent field gold for an analyst?

* The User-Agent field tells the web server which browser or tool is sending the request (e.g., Mozilla Firefox, Chrome, iPhone, etc.).
* Automated tools like Hydra, sqlmap, or custom Python scripts often leave a signature in this field (or have no User-Agent at all, or explicitly write the tool's name). When you see `hydra` or `python-requests` in a production website log, you immediately know it isn't a normal user but an automated attack!

DDoS is short for Distributed Denial of Service.
Let's explain this through a simple everyday analogy, because that's the easiest way to understand it!

Analogy: The small café and the persistent guests
Imagine you have a new café in the city centre that has only one door and one waiter taking orders. The café can normally serve, say, 20 people at the same time.
Now, what happens if suddenly 10,000 people arrive in the same second and all start crowding the door, coming inside, and asking for coffee?

1. The door gets blocked.
2. The waiter panics and cannot serve a single normal guest.
3. The café practically "goes down" and stops working.
4. That is the goal of a DDoS attack in the digital world!

How does it work in the digital world (on the Internet)?
Every website (for example, a bank's site, a government institution, or a game) sits on a server that has a certain capacity—it can handle a certain number of visitors per second.
When someone runs a DDoS attack:

1. The attacker uses a network of thousands (or millions) of infected computers around the world (such a network is called a Botnet or "zombie network").
2. All those computers at the exact same moment start sending millions of fake requests to the victim's website.
3. The website's server gets overloaded, uses up all its capacity (memory, bandwidth, CPU), and simply crashes.
4. At that moment, normal users cannot open the site at all (the site is "unavailable", which is why we saw status 503 Service Unavailable in the logs).

Why is it called Distributed?

* If the attack comes from one single computer (Denial of Service - DoS), the server can easily block it (put that IP address on a blacklist).
* But when the attack is distributed (DDoS), the traffic comes from hundreds of thousands of different IP addresses around the world at the same time. It is very hard for the server to tell who is a real guest and who is part of the attack, because they all look like real users.

Why do hackers do it?
Most often the motives are:

* Extortion (threats like: "Pay us Bitcoin or we'll take your site down during your biggest sale").
* Competition (taking down a rival company's site).
* Political protests or cyber warfare (when hacker groups attack government institutions).

What is WPScan?
The name comes from WP (WordPress) + Scan.
WPScan is a specialised, free open-source tool (written in the Ruby programming language) designed for security testing of WordPress websites.
Think of it as a "digital detective" that in just a few seconds can comb through an entire WordPress site and discover:

1. Which version of WordPress the site uses.
2. Which plugins and themes are installed (and whether any of them have known vulnerabilities or security holes).
3. Usernames: It can uncover the names of people who log into the site (such as the username admin, ubuntu, or an author's name).

How do hackers (and ethical hackers) use it?
When a penetration tester (or hacker) comes across a website built on WordPress, the first thing they do is run WPScan with a command like this: `wpscan --url [https://example.com](https://example.com)`
The tool automatically starts sending hundreds of requests to the web server to "scan" every folder and every plugin.

Why did it appear in the Splunk logs?
In our scenario from Task 6, when we checked web activity, the attacker didn't hide which tool they were using. The User-Agent field of the HTTP requests contained the tool's name (e.g., WPScan v3.8.x). That allowed the SOC analyst to immediately recognise that someone wasn't browsing with a regular Google Chrome, but someone was deliberately scanning the site for vulnerabilities with WPScan!
So, WPScan is a standard tool for reconnaissance and finding weak points specifically on WordPress sites.

When people talk about websites, they often think every site is programmed from scratch with code (like HTML, CSS, JavaScript). But in reality, about 40% to 43% of all websites on the entire internet are built with WordPress.
Let's explain what it is and how it differs from a "regular" site.

What is WordPress?
WordPress is a CMS (Content Management System).
Think of it like "Lego bricks" for building websites. Instead of writing thousands of lines of code to make a blog, online store, or company presentation, WordPress gives you a ready-made platform where you just click, install designs, and add text and images.

What is the difference between a "regular" website and a WordPress site?

* "Regular" (Custom) website: Built manually by developers from start to finish.
* Every part of the code is unique and written for the specific client.
* Downside: More expensive and harder to change if you want to add news or products yourself (you need a developer for every little thing).


* WordPress website: Has a ready-made "engine" (backed by a database) already running in the background.
* Uses Themes for appearance (you can change the design of the entire site with one click).
* Uses Plugins for extra features (e.g., a contact form add-on, card payment add-on, security add-on).



Why do hackers (and security analysts) talk about WordPress so often?
Because WordPress is so popular and anyone can install it, it is a favourite target of attackers:

* Many "holes" in plugins: People install various free add-ons (plugins) that often have software bugs (vulnerabilities). If the owner forgets to update them, hackers can easily exploit those holes.
* Standard folders: Every WordPress site has the same "skeleton" (for example, the login page is always at wp-login.php, and plugins are in /wp-content/plugins/). This makes it easier for tools like WPScan to automatically scan the site and find what is old and vulnerable in seconds.
* So, when we saw a WordPress attack in the previous task, that meant the target was precisely a site built on this popular platform!

What is a URI Path?
If you imagine the entire web address (URL) as the full address of a house, then the URI path is the specific room or door inside that house.
Let's take a real example:

Imagine this web address:
https://www.example.com/wp-login.php

* https://www.example.com is the main address (the domain / the building itself).
* /wp-login.php is the URI path (the path or specific room you want to reach—in this case, the login page).

Another example:

If you open https://myshop.com/products/shoes/item123, then:

* The URI path is /products/shoes/item123—the exact path in the catalogue showing which part of the website access is being requested.

Why is this important for SOC analysts?
When we look at web logs in Splunk, analysts always track this column (uri_path) because it reveals what the user (or attacker) is actually doing on the site:

* If you see a path like /wp-login.php, you know someone opened the login page.
* If you see a suspicious path like /uploads/shell.php or some strange script file, an alarm immediately goes off that someone is trying to trigger malicious code.
* If you see millions of the same paths in a few seconds, you know someone is running a DDoS attack or automated scanning.
* So, URI path is simply the path after the domain showing which exact page, file, or function on the web server the request was sent to!
