# Linux Logging for SOC

Explore key Linux log sources and learn how to use them in your SOC triage.

### 1. Why Are Linux Logs Crucial for a SOC Analyst?

* **What the text says:** Linux has long been a leader on servers and embedded systems (`embedded systems`), and today its use is even more massive due to the rise of cloud technologies and containers (such as Docker/Kubernetes).
* **Extra explanation from me:** In the real world, the vast majority of server infrastructure, web applications, and cloud services (AWS, Azure, GCP) run on Linux. As a SOC analyst, when a system gets compromised, the attacker leaves traces in the system. Those traces are recorded in the form of logs (`logs`). If you don't know where to look for them and how to read those logs, you're like someone blind in the dark.

### 2. Learning Objectives in This Room

* **Exploring authentication, runtime, and system logs:** You will learn where this data is written (for example, who logged into the system, when, and with what privileges).
* **Commands and pitfalls:** Working with logs on Linux requires knowing specific commands (`grep`, `awk`, `sed`, `journalctl`) and avoiding common mistakes when searching large files.
* **The `auditd` tool:** You will get acquainted with the Linux Audit Framework (`auditd`), which is a key system-level tool that monitors all occurrences, system calls (`system calls`), and file changes in real time.
* **Practical exercise:** You will experience all of this on a real virtual machine (`VM`) attached to the room.

### 3. Prerequisites (Recommended Rooms)

The text recommends previously going through:

1. **Linux Fundamentals** (Linux Fundamentals).
2. **Linux Shells** (Working with terminal and shells).
3. **Logs Fundamentals** (Logs Fundamentals).

* **Extra explanation:** Since we already work in a Kali Linux terminal and have already mastered the basic commands (`cat`, `grep`, redirections with `>`), we already cover these prerequisites in practice through our daily exercises!

### 4. Lab Access (Lab Machine & Credentials)

* **Starting the machine:** You can start the machine directly in the platform (`Split View`) or connect via `SSH` with the following details listed in the text:
* **Username:** `ubuntu`
* **Password:** `Secure!`
* **Switching to `root`:** Often for analyzing system logs you will need administrative privileges, so you use `sudo su` to switch to the `root` user.



---

## Task 2 (Working With Text Logs)

### 1. Characteristics of Linux Logs

* **Myth about security:** Contrary to popular belief, Linux-based systems are not immune to malicious software, and attacks targeting Linux are on a constant rise.
* **Server focus (No GUI):** The room and analytics focus exclusively on Linux servers without a graphical interface (such as Ubuntu, Debian, CentOS, RHEL), which means all work is executed via terminal.
* **File format (Plain Text):** Unlike Windows where logs are in closed binary files (`EVTX`) that require special tools (`Event Viewer`), Linux stores logs in plain text files.
* **Structure:** Standard Linux logs are less structured, which means they don't have fixed event codes (strict Windows Event ID rules).
* **Main storage location:** The vast majority of Linux logs are located in the system directory `/var/log/`.

### 2. The Main System Log: `/var/log/syslog`

* **What it represents:** This is the main *"river"* or aggregated stream where various system events from multiple services flow simultaneously.
* **Command to view the beginning:**
```bash
cat /var/log/syslog | head

```


*(The `head` command displays only the first few lines so it doesn't flood the screen.)*

### 3. Filtering Logs (How to Find the Right Information)

Since system files contain thousands of lines, using filters is mandatory:

* **Filtering with `grep` (for a specific word or service):**
```bash
cat /var/log/syslog | grep CRON

```


*(This displays only the lines related to automatic CRON tasks.)*
* **Excluding a specific word with `-v` (Invert match):**
```bash
cat /var/log/syslog | grep -v CRON

```


*(Displays all events except those related to CRON.)*

### 4. Discovering Other Logs in the System (`/var/log` folder)

If you are looking for specific events (for example, logons), and you don't know exactly in which file they are written:

* **Viewing the contents in the directory:**
```bash
ls -l /var/log

```


* **Key files that appear:**
* `auth.log` — Logs for authentication and user logons.
* `dpkg.log` — Records for installed packages and updates.
* `kern.log` — Kernel logs and hardware messages.
* `syslog` — General system log stream.


* **Recursive search across all logs for keywords:**
```bash
grep -R -E "auth|login|session" /var/log

```


*(Searches the entire folder and all subfolders at once to locate relevant traces.)*

### 5. Important Notes and Warnings (Logging Caveats)

* **Differences between distributions:** Unlike strictly standardized Windows, Linux allows easy modification of the format, verbosity, and storage location of logs.
* **Each of the hundreds of Linux distributions can customize logging on its own**, so logs in different environments may look completely different or not exist in the same place at all.

### 6. Lab Answers Check

Commands used to answer the questions from the task directly on the virtual machine:

1. **For the time server (Time server domain):**
```bash
grep -i "timesyncd" /var/log/syslog

```


2. **For the kernel message from Yama:**
```bash
grep -i "yama" /var/log/syslog

```



### 🎯 Solving the Questions from Task 2

Now, to answer the two questions posed in the task, we will use the commands directly on the virtual machine (or look for them in the `syslog` file).

**First question:** Which time server domain did the VM contact to sync its time?

* **How to find it:** In the text above we saw part of the logs where it said: `systemd-timesyncd[268]: Initial clock synchronization....` To find out the exact domain of the time server with which the system synchronized, we will open the `syslog` file and filter for `timesyncd` or `time`:
```bash
grep -i "timesyncd" /var/log/syslog

```


or
```bash
grep -i "synced" /var/log/syslog

```
**Answer:** `ntp.ubuntu.com`


* As soon as you run this command on the machine, the name of the time server will appear in the output (for example `ntp.ubuntu.com` or similar).

**Second question:** What is the kernel message from Yama in `/var/log/syslog`?

* **How to find it:** Kernel messages come from security modules like `Yama` (a module that manages `ptrace` restrictions and prevents one process from reading memory from another). To find that exact message in `syslog`:
```bash
grep -i "yama" /var/log/syslog

```


* This command will output the specific line from the kernel where Yama is mentioned (for example something related to `ptrace` scope).

---

**Answer:** `Becoming mindful.`

## Notes: Linux Logging for SOC Task 3 (Authentication Logs)

### 1. What Does `/var/log/auth.log` Represent?

* **Basic purpose:** This is the first and most often most useful file monitored in a SOC for authentication. On RedHat-based systems (such as CentOS or RHEL), the equivalent file is `/var/log/secure`.
* **Wide range of events:** Although the name suggests it contains only logon events, it also records:
* User management events (creation, deletion).
* Commands executed via `sudo`.
* Sessions from Cron tasks and SSH connections.



### 2. Tracking Login and Logout Events

Users can log into Linux in several ways: locally (on the keyboard), via SSH, using `sudo`/`su`, or automatically via background tasks (`cron jobs`).

* **Filtering opened and closed sessions:**
```bash
cat /var/log/auth.log | grep -E 'session opened|session closed'

```


* **Practical examples recorded in logs:**
* **Local logons:** When a user physically logs into the machine (for example, user `bob`).
* **Relevant SSH / SMB sessions:** Remote logons (for example, user `alice` via SSH or Samba).
* **Cron and Sudo sessions:** Automatic processes running in the background as `root`, or users switching to administrative mode via `sudo su` (for example, user `carol`).



### 3. SSH-Specific Events

The SSH daemon (`sshd`) keeps its own records of successful and failed login attempts that flow into the same `auth.log` file, but with a special format.

* **Command to filter SSH successes and failures:**
```bash
cat /var/log/auth.log | grep "sshd" | grep -E 'Accepted|Failed'

```


* **Record format:** `<is-successful> <auth-method> for <user> from <ip>`
* **What we look for as analysts:** Brute-force attacks (many failed `Failed password` attempts from one same IP address for different users) or suspicious successful logons (`Accepted publickey` or `Accepted password`).

### 4. User Management Events

Using basic commands for user manipulation, we can easily search the logs for unauthorized user creations (which attackers often do to secure persistent access / `persistence`).

* **Command to search user modifications:**
```bash
cat /var/log/auth.log | grep -E '(passwd|useradd|usermod|userdel)\['

```


* **What the key tools mean:**
* `passwd`: Changing a password.
* `userdel`: Deleting a user (for example, deleting old backdoor profiles).
* `useradd`: Creating a new user (we track parameter for name, UID, shell).
* `usermod`: Adding a user to certain groups (for example, adding a new user to the privileged `sudo` group).



### 5. Tracking Sudo Commands (Commands Run With Sudo)

Depending on configuration, logs can record the exact commands users executed with administrative privileges (`sudo`), which is key for determining malicious actions.

* **Command to filter `sudo` executions:**
```bash
cat /var/log/auth.log | grep -E 'COMMAND='

```


* **Incident example:** Seeing when a user tries to turn off security software (for example `systemctl stop edr`), checks the firewall status (`ufw status numbered`), or switches completely to `root` (`/usr/bin/su`).

### 6. Solving the Questions from Task 3 (Lab Answers Guide)

To find the exact answers to the tasks on the virtual machine, we use the following commands on `/var/log/auth.log`:

**First question:** Which IP address failed to log in on multiple users via SSH?

* **How to find it:** We filter the file for failed SSH logons to see which IP address bombarded multiple different usernames:
```bash
cat /var/log/auth.log | grep "sshd" | grep "Failed"

```


* Looking at the lines in the log, you will notice the same IP address trying to log into users like `root`, `admin`, and so on. That IP address is the exact answer.

**Answer:** `10.14.94.82`

**Second question:** Which user was created and added to the "sudo" group?

* **How to find it:** We search the file for user creation and adding to the `sudo` group:
```bash
cat /var/log/auth.log | grep -E 'useradd|usermod'

```


* In the output you will see the exact name of the newly created user who was then added to the `sudo` group (in the examples above from the text, such an example is the user `backdoor`). Check the exact name in your lab file and enter it.

**Answer:**`xerxes`

---

## Task 4 (Common Linux Logs)

### 1. Generic System Logs

Besides the main `syslog` and `auth.log`, Linux stores numerous other events throughout the `/var/log` directory. Their format varies depending on the distribution:

* `/var/log/kern.log`: Contains kernel messages and hardware errors (extremely useful for advanced DFIR investigations).
* `/var/log/syslog` (or `/var/log/messages`): Consolidated stream with various system events.
* `/var/log/dpkg.log` (or `/var/log/apt`): Logs from the package manager on Debian-based systems (for installing, updating, and deleting software).
* `/var/log/dnf.log` (or `/var/log/yum.log`): Logs from the package manager on RHEL-based systems.
* **Note for SOC:** Although valuable in forensic investigations (`DFIR`), these logs are rarely used in the daily routine of a SOC because they are too *"noisy"* and hard to parse.

### 2. App-Specific Logs

In SOC work, logs from specific programs are often monitored to detect anomalies:

* **Database logs:** To check which executed SQL queries were launched.
* **Mail logs:** For investigating phishing attacks.
* **Container logs:** For catching anomalies in Docker/Kubernetes.
* **Web server logs:** For knowing which pages were opened, when, and by which client.
* **Example from Nginx Web Access Log (`/var/log/nginx/access.log`):**
Each line corresponds to one web request and contains IP address, timestamp, HTTP method, path, status code (for example `200 OK`, `403 Forbidden`, `302 Redirect`), and response size:
```text
10.0.1.12 - - [11/08/2025:14:32:10 +0000] "GET / HTTP/1.1" 200 3022
10.0.5.21 - - [11/08/2025:17:56:23 +0000] "GET /admin HTTP/1.1" 403 104

```



### 3. Terminal History (Bash History)

Bash history (`Bash history`) is a feature that records all commands you type after pressing Enter.

* **How it works:** Commands are first stored in memory during the active session, and then written to the hidden file `~/.bash_history` in the user's home directory when they log out (`logout`).
* **Viewing:** You can open the file directly with `cat ~/.bash_history` or use the built-in command `history` to see commands from the current and past sessions.

#### Limitations of Bash History (Why SOC Rarely Relies on It?)

It is rarely used in daily SOC monitoring due to three key weaknesses that attackers use to hide their traces:

1. **Space trick:** If an attacker puts a space at the beginning of the command, it will not be written to history at all:
```bash
ubuntu@thm-vm:~$  echo "You will never see me in logs!"

```


2. **Execution via scripts:** Attackers can paste commands into a script and execute it through it (`nano legit.sh && ./legit.sh`), avoiding direct typing in terminal history.
3. **Using other shells (`Shells`):** Switching to alternative shells like `/bin/sh` which do not store history the same way as Bash:
```bash
sh
$ echo "I am no longer tracked by Bash!"

```



### 4. Solving the Questions from Task 4 (Lab Answers Guide)

To find the exact answers to the tasks on the virtual machine, we use the following procedures:

**First question:** According to the VM's package manager logs, which version of unzip was installed on the system?

* **How to find it:** The package manager on Debian-based systems keeps these records in `/var/log/dpkg.log`. To see when and which version of `unzip` is installed, we filter the file:
```bash
cat /var/log/dpkg.log | grep unzip

```


* In the output you will see the exact version of the `unzip` package installed on the system (for example something like `unzip:amd64` and the exact version number).

**Answer:**`6.0-28ubuntu4.1`

**Second question:** What is the flag you see in one of the users' bash history?

* **How to find it:** Since there are multiple users on the system, their history files with commands are located in their home directories (`/home/` folder). We can recursively search all `.bash_history` files to find the standard format of the present flag `THM{...}`:
```bash
grep -r "THM{" /home/

```


or review the history files of users (such as `ubuntu` or other users created on the lab). As soon as you run this command, it will immediately print the hidden flag on the screen!

It is normal sometimes not to give it on the first try with plain `grep` if the history file is locked or if it is with another user, or if the flag is somewhere else in the system.
Let's check several alternative places where the flag is most often hidden in this room:

1. **Check the history of the current user manually**
Try first with the standard history command of the user you are logged in with:
```bash
history

```


Or open the history file directly:
```bash
cat ~/.bash_history

```


2. **Check the home directories of all users**
Maybe the flag is saved in the history of another user on the machine (for example `root` or someone else). Check all `.bash_history` files on the system with the following command:
```bash
sudo cat /home/*/.bash_history

```


or if you are already as `root`:
```bash
cat /root/.bash_history

```


3. **Search the entire system for the word `THM{**`
If the flag is not in history at all but is written in some other text or file left by the room creator, we can find it with the following powerful search across the entire system:
```bash
grep -rnw '/' -e 'THM{' 2>/dev/null

```


*(This command launches a recursive search across the entire disk for the text `THM{`, and the part `2>/dev/null` hides errors for files you don't have access to.)*

The question asks for a flag that is located right in the `.bash_history` file of one of the users on the machine.
Since there may be multiple users on the system (such as `ubuntu`, `root`, or some other users created for the needs of the lab), their history files are always placed in their home directories.
To check all `.bash_history` files at once and find the exact flag with the users, run this command in the terminal (it may ask you for `sudo` to have access to all users):

```bash
sudo cat /home/*/.bash_history /root/.bash_history 2>/dev/null | grep "THM{"

```

What does this command do?

1. `sudo cat /home/*/.bash_history /root/.bash_history` — opens the history files of all regular users in the `/home/` folder, as well as the history of the superuser (`root`).
2. `2>/dev/null` — hides all errors (for example, if some user doesn't have a `.bash_history` file).
3. `| grep "THM{"` — filters the output and displays only the line where the flag is hidden.

These are flags (`flags` or options) added to the `grep` command to tell the tool how exactly to execute the search: `-E`, `-r`, `-rnw`.
Here is what each of them means individually:

* **`-E` (Extended Regular Expressions):** Enables `grep` to use advanced regular expressions. For example, it allows you to use characters like `|` (which means logical *"or"*, for example to search for `session opened` or `session closed` in one command) without having to use complicated filters.
* **`-r` or `-R` (Recursive):** Means recursively. Tells `grep` not to search only in one file, but automatically enter every subfolder and search all files inside the given directory.
* **`-n` (Line Number):** Instructs `grep` to print alongside the text the line number in which the result was found, so you know exactly where in the file it is located.
* **`-w` (Word Match):** Tells `grep` to search for a whole word (`whole word`). For example, if you search for `root`, it won't show you words like `roots` or `boot`, but exclusively the exact word `root`.

What does it mean when they are joined together (for example `-rnw`)?
When you see options stuck together like `-rnw`, that is just a practical shortcut so you don't type them separately (`-r -n -w`). In combination they mean:

1. Search across all files in the folder and subfolders (`r`)
2. Show me on which line it is located (`n`)
3. Search for an exact such word (`w`)

**Answer:**`THM{note_to_remember}`

---

## Task 5 (Runtime Monitoring)

### 1. What Is Runtime Monitoring and Why Is It Needed?

* **Limitation of standard logs:** So far we have covered system, authentication, and application logs, but none of them can reliably answer questions like: *"Which programs did the user run today?"* or *"Who deleted my home folder and when?"*.
* **What runtime events are:** By default, Linux does not record process creation, file changes, or network events.
* **Parallel with Windows:** Just as with Windows logs we had to use an additional tool like `Sysmon` to monitor these things, with Linux we also use a special approach and tools.

### 2. What Are System Calls (`System Calls`)?

To understand monitoring tools, it is key to understand how the kernel works:

* **Definition:** Whenever a program needs to open a file, create a process, access a camera, or request any service call from the operating system, it makes a system call (`system call`).
* In Linux there are over `300` system calls.
* **How EDR and logging tools work:** All modern EDR solutions and monitoring tools rely precisely on system calls they monitor the main system calls and record the details in a readable format.
* **Why they are reliable for detection:** Practically there is no way for an attacker to bypass system calls (because every action must pass through the kernel), so security analysts simply choose which system calls they want to monitor.

### 3. Solving the Questions from Task 5 (Lab Answers Guide)

To answer the questions from this task, we rely directly on the text and theoretical concepts we explained above:

**First question:** Which Linux system call is commonly used to execute a program?

* **Answer:** `execve`
* **Explanation:** As stated in the text, `execve` is the primary system call in Linux used to execute a new program.

**Second question:** Can a typical program open a file or create a process bypassing system calls? (Yea/Nay)

* **Answer:** `Nay`
* **Explanation:** No program can open a file or create a process without passing through the kernel, which means system calls are a mandatory and inevitable step.

---

## Task 6 (Using Auditd)

### 1. What Is Auditd (`Audit Daemon`)?

* **Basic purpose:** Built-in solution in Linux for real-time event monitoring (`runtime monitoring`), often used by SOC teams.
* **Where rules are stored:** Instructions on which system calls to monitor and which filters to apply are located at `/etc/audit/rules.d/`.
* **Why rules are used:** Monitoring every possible process, file, and network event generates gigabytes of traffic daily. That is why SOC teams create balanced rules aimed only at high-risk events, instead of getting lost in *"noise"*.

### 2. Using `ausearch` to View Logs

Although raw logs are written to `/var/log/audit/audit.log`, for analysts it is much easier to use the `ausearch` tool, because it automatically formats the output for better readability and supports advanced filters.

* **Example 1: Searching for processes executed via `wget` (with key `proc_wget`):**
```bash
ausearch -i -k proc_wget

```


What the key fields in the output mean:
* `proctITLE`: The full command that was executed.
* `cwd`: The working directory from where the command was run.
* `pid` / `ppid`: Process ID and Parent Process ID (used to link events into a process tree).
* `auid`: Audit user (the original user who logged into the system via keyboard or SSH).
* `uid`: The user who actually executed the command (may differ from `auid` if `sudo` was used).
* `tty`: Session identifier (helps distinguish events when multiple users work simultaneously).
* `exe`: The full path to the executable binary file.
* `key`: Optional tag defined by an engineer in the `auditd` rules.


* **Example 2: Tracking changes in critical files (for example SSH configuration with key `file_sshconf`):**
```bash
ausearch -i -k file_sshconf

```


SOC teams set such rules to know who and when tampered with sensitive files (such as `/etc/ssh/sshd_config`, cron tasks, or system settings).

### 3. Alternatives to Auditd in the Industry

Since the standard output from `auditd` can be bulky and hard to parse in SIEM systems, modern SOC teams often use alternatives:

* **Sysmon for Linux:** Perfect choice if you already work with Sysmon and like XML formats.
* **Falco:** Modern, open-source solution ideal for monitoring containerized systems (Kubernetes/Docker).
* **Osquery:** A tool that enables *"questions"* (`SQL queries`) toward the operating system for security purposes.
* **Modern EDR solutions:** Most commercial EDR agents work on the same principle they monitor the kernel and system calls.

### 4. Solving the Questions from Task 6 (Lab Answers Guide)

To find the answers on the virtual machine, we use the `ausearch` commands with the corresponding keys or filters:

**First question:** When was the secret.thm file opened for the first time? (MM/DD/YY HH:MM:SS)

* **Note from the lab:** Access to this file is recorded with the key `"file_thmsecret"`.
* **Command to find:**
```bash
ausearch -i -k file_thmsecret

```


* Look at the `msg=audit(...)` part in the result and take the exact time of opening in format `MM/DD/YY HH:MM:SS`.

**Answer:** `08/13/25 18:36:54`

**Second question:** What is the original file name downloaded from GitHub via wget?

* **Note from the lab:** Creation of the `wget` process is recorded with the key `"proc_wget"`.
* **Command to find:**
```bash
ausearch -i -k proc_wget

```


* In the output you will see which file was downloaded via `wget` (for example in the `proctitle` or `argc`/`a1` field), and write the name of the original file.

**Answer:** `naabu_2.3.5_linux_amd64.zip`

**Third question:** Which network range was scanned using the downloaded tool?

* **Note from the lab:** There is no dedicated key for this event, but it is saved in the `auditd` logs (for example the command executed by the downloaded scanning tool).
* **Command to find:** We can search all executed commands or filter the logs for network scans (such as using tools like `nmap` or similar tools that were run after downloading):
```bash
ausearch -i -c nmap

```


or with a general search across audit logs for IP ranges:
```bash
grep -r "EXECVE" /var/log/audit/audit.log

```


* As soon as you see the command executed by the attacker with the downloaded tool, in its arguments you will find the network range (`IP range` / `subnet`) that they scanned.

With this log line from `auditd` we got very useful information about what exactly the attacker did.

**Answer:** `192.168.50.0/24`

Let's break down the data and see how it helps you for the answers from Task 6:

#### Log Analysis (What Do We Discover Here?)

* **Name of the original file downloaded from GitHub (`proctitle` / `EXECVE`):** In the line we see exactly what was downloaded:
`wget [https://github.com/projectdiscovery/naabu/releases/download/v2.3.5/naabu_2.3.5_linux_amd64.zip](https://github.com/projectdiscovery/naabu/releases/download/v2.3.5/naabu_2.3.5_linux_amd64.zip) -O /tmp/naabu.zip`
* Original file name: `naabu_2.3.5_linux_amd64.zip` (this is the answer to the second question of the task).
* The tool downloading it is **Naabu** (a popular fast port scanner / `port scanner` intended for network reconnaissance).


* **Additional important details from the log:**
* `pid=1500`, `ppid=1499`: Identifiers of the process and parent process.
* `auid=ubuntu`: The user who initially logged into the system (original session).
* `uid=root`: The user who executed the command (in this case with `root` privileges).
* `exe=/usr/bin/wget`: The executable program that was used.
* `key=proc_wget`: The key with which we filtered this event.



#### What Remains for You in Task 6?

Now that we know this, for the third question (*"Which network range was scanned using the downloaded tool?"*):

1. Unpack it or see what the user did with `naabu` in the following commands (or search the audit logs for executing `naabu` with a command like `ausearch -i -c naabu` or `ausearch -i -k file_thmpass` / similar keys).
2. In the arguments of the executed `naabu` command you will see the destination or network range (for example an IP subnet like `10.x.x.x/24` or similar) that they scanned.

#### 1. What Does `execve` Indicate?

* **What it is:** `execve` is a system call (`system call`) in the Linux kernel.
* **Why it is used:** Whenever you want to start, execute, or run some program in Linux (whether it is `wget`, `bash`, `nano`, `naabu`, or anything else), the operating system calls this exact system call to load the program into memory and execute it. That is why all security tools (like `auditd`, `EDR`, `Falco`) monitor `execve` to know when any user tries to run some program.

#### 2. What Do Those Designations `a0`, `a1`, `a2`, `a3` in the Log Mean?

When the system registers a system call like `execve`, it records the arguments (parameters) with which the command was run, separated by positions:

* `a0` = The first part of the command (the name of the program being run, for example `wget` or `naabu`).
* `a1` = The second part (the first argument, for example the link from where the file is downloaded).
* `a2` = The third part (for example for `wget` that is `O`, which means *"output"* / save under a new name).
* `a3` = The fourth part (for example the path where it will be saved, `/tmp/naabu.zip`).

When it comes to **Naabu** (the scanning tool the attacker downloaded), when they ran it in the terminal, the arguments looked roughly like this:

* `a0` = `naabu` (the program)
* `a1` = `-host` or similar option
* `a2` or the subsequent parameters contain the IP address or network range (`subnet`) that the attacker decided to scan to see which ports are open.

#### 3. What Does That IP Address or Network Range (`subnet`) That You Found Mean?

* **What a `subnet` (network range) is:** It is a group of IP addresses (for example `10.x.x.x/24` or some specific network) toward which the attacker pointed the `naabu` tool.
* **Why they did that:** Because the attacker has already gained access to one machine (our lab machine), they want to discover which other machines are in the same local network or which services are active around. By scanning that network range via `naabu`, they practically *"scan the surroundings"* to find new victims.

That exact network range (`subnet`) that you see in the arguments of the `naabu` command is the exact answer to the third question in Task 6 (*"Which network range was scanned using the downloaded tool?"*)!

**Naabu** is a fast open-source port scanning tool (`port scanner`) written in Go, which both pentesters and attackers often use for quickly discovering which services and ports are open on some target machine or network.

Because standard Linux scanning tools (such as classic `nmap`) are sometimes too slow or not installed on the server, the attacker downloaded a ready-made precompiled binary file from GitHub (`naabu`) to execute directly on the machine and scan the local network.

When working with the `ausearch` tool to search through `auditd` logs, these flags (`flags`) are key to making our work easier and understanding the chaos of data.
Here is what each of them means individually:

1. **The `-i` flag (`Interpreted` / Interpreted)**
* **What it does:** This is one of the most useful flags. It automatically converts raw numbers and machine codes into understandable human language.
* **Example:** Without `-i`, the log would show you only numbers, for example `uid=0` or `syscall=59`. With `-i`, the tool itself translates those numbers into readable values, so you will see `uid=root` or the name of the system call (`execve`). This saves you from searching through tables of codes yourself.


2. **The `-k` flag (`Key` / Key or Tag)**
* **What it does:** Filters the output only for those events that are *"marked"* with a certain key that system engineers (or you) defined in the `auditd` rules.
* **Example:** When you type `ausearch -i -k proc_wget`, you tell the system: *"Filter all logs and show me only those events tied to the key `proc_wget`"*. This way you don't have to search manually among thousands of other lines, but get only those that interest you.



#### How to Check If It Succeeded?

If the command returns neatly formatted texts where usernames are clearly visible (and not just numbers) and where only the events from the searched key are displayed you know that `-i` and `-k` did their job successfully!

---

## Task 7 (Conclusion)

### 1. Key Takeaways

* **Chaotic, yet useful:** Linux logs can be unstructured and chaotic, but often contain enough details for successful detection and tracking of threats.
* **Location and format:** By default they are stored in the `/var/log/` directory and are most often written in plain text (`plain text`), which allows easy viewing with standard tools.
* **The three main sources for SOC:** The most important log sources that every SOC analyst must monitor are:
1. `auth.log` (for authentication and user sessions).
2. Application logs (`App-specific logs`, for example Nginx, databases).
3. Runtime logs (`Runtime logs`, such as `auditd` for monitoring system calls and processes).


* **Limitations of Bash history:** Terminal history is immediate and easily bypassable for SOC needs (attackers can use a leading space or scripts); therefore for serious monitoring tools like `auditd` or modern alternatives (`Sysmon`, `Falco`, `Osquery`) are used.
