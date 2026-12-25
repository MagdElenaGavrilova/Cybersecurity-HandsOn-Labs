# Learn how to perform memory forensics with Volatility!

## Task 1. Introduction

### 1. What is Volatility and who maintains it?

* Volatility is a free memory forensics tool, developed and maintained by the Volatility Foundation.
* It is often used by malware analysts and SOC analysts within a blue team or as part of their detection and monitoring solutions. A blue team comprises cyber security and technology professionals whose aim is to protect an information system from impending cyber threats by performing and implementing defensive actions.
* It is written in Python and consists of Python plugins and modules designed on a plug-and-play principle for analyzing memory dumps.

### 2. Supported operating systems and sample sources

* It is available for Windows, Linux, and Mac OS, and is written purely in Python.
* This room uses memory dumps from THM rooms and memory samples from the Volatility Foundation.

### 3. Prerequisites and environment preparation

* Recommendation before completing the room: It is recommended to first complete the Core Windows Processes room (for easier understanding of processes, their relationships, and behavior during RAM analysis).
* Where Volatility is run: If you want to use your own machine or AttackBox, download the files attached to this Task (Download Task Files).
* If you plan to use the provided lab machine, you can start/deploy it in Task 3.



## Task 2. Volatility Overview

### 1. Definition from the Volatility Foundation Wiki

According to the Volatility Foundation Wiki, Volatility is the world's most widely used framework for extracting digital artifacts from volatile memory (RAM) samples. The extraction techniques execute completely independently of the system being investigated, yet offer insight into the runtime state of the system. The framework aims to introduce users to the techniques and complexities of extracting artifacts from RAM samples and provide a platform for further research in this area.
RAM = Random-access memory (RAM; /ræm/) is a form of electronic computer memory that can be read and changed in any order, typically used to store working data and machine code.

### 2. Architecture and plugin workflow

* Volatility is built on multiple plugins that work together to extract information from the memory dump.
* First step when analyzing a dump: First you need to identify the image type / memory image, for which there are multiple ways explained in detail in later tasks.
* Once the image type is determined and the remaining plugins are set up, you move on to analyzing the dump using various Volatility plugins that will be covered in more detail later in the room.
* Because Volatility is completely independent of the investigated system, it allows full segmentation (isolation from the host itself), while still giving full insight into the runtime state of the system.

### 3. Volatility 2 vs. Volatility 3 (Python 2 vs. Python 3)

* At the time of writing the text, there are two main repositories for Volatility: one built on Python 2 and another on Python 3.
* For this room, using the Volatility3 version built on Python 3 is recommended:
* Official repository: [https://github.com/volatilityfoundation/volatility3](https://github.com/volatilityfoundation/volatility3)


* Important note on syntax: When reading blogs and articles about Volatility, you may often come across Volatility 2 syntax mentioned or used; in Volatility 3 the entire syntax has changed, and this room uses the latest version of the Volatility plugin syntax.

### 4. Extra notes for SOC, DFIR, and your working environment

* Why memory forensics alongside disk forensics? On disk (as we saw with Windows and Linux files/logs) we have the saved traces, but in RAM there are active processes, loaded modules/DLLs, network sockets at the moment of capture, injected code, or data that was never written to disk.
* Full segmentation and safety: Because you are analyzing an already captured memory dump through Volatility, you do not communicate directly with the compromised live system; there is no risk of changing the target's runtime state, and the analysis is repeatable.
* Watch versions and guides: If you look for help or examples online, always check whether the example is for Volatility 2 (e.g., older commands with profiles like Win10x64_... and pslist without dots/module paths from v3) or for Volatility 3 (windows.pslist, etc.), so you don't mix commands.
* Practical note on hardware: Working with plugins and memory dumps depends on the size of the dump and the complexity of the plugin; on more modest hardware (like an entry-level laptop), dump files can be large, so running targeted plugins is more practical than unnecessarily heavy operations.

## Task 3. Installing Volatility

### 1. Virtual environment setup and access options

To successfully complete this room, you need to prepare the virtual environment, which includes starting the AttackBox (if you are not using VPN) and/or the Lab Machine, so you have the required tools and access to the files.

* AttackBox: If you are using the AttackBox from TryHackMe, Volatility is already present on the machine, so you can skip the installation steps and continue.
* Prepared Ubuntu lab machine: An Ubuntu machine is provided where Volatility and Volatility 3 are already set up in the /opt directory, along with all memory files needed throughout the room:
* View: Opens in a split-screen view; if the machine is not visible, use the blue Show Split View button at the top right of the page.
* IP Address: MACHINE_IP (the real IP address appears when the machine is started)
* Username: thmanalyst
* Password: infected



### 2. Installing Volatility 3 (method selection and dependencies)

Because Volatility is written purely in Python, the installation procedure and dependencies are simple and universal for Windows, Linux, and Mac (starting on Linux is recommended if you have already tried Python on Windows and Mac, although all OSes work the same way).

* Pre-packaged bundle (Windows only): You can choose a pre-packaged executable (.whl / zip from the releases page, for example [https://github.com/volatilityfoundation/volatility3/releases/tag/v1.0.1](https://github.com/volatilityfoundation/volatility3/releases/tag/v1.0.1)), which works the same and does not require manually installing dependencies.
* Running directly from source (Python):
* Mandatory dependencies: Python 3.5.3 or newer and Pefile 2017.8.1 or newer ([https://pypi.org/project/pefile/](https://pypi.org/project/pefile/)).
* Recommended optional dependencies for this room: yara-python 3.8.0 or newer ([https://github.com/VirusTotal/yara-python](https://github.com/VirusTotal/yara-python)) and capstone 3.0.0 or newer ([https://www.capstone-engine.org/download.html](https://www.capstone-engine.org/download.html)).


* Important for Linux and Mac memory files: For any Linux or Mac memory files, it is required to download symbol files from the official Volatility GitHub ([https://github.com/volatilityfoundation/volatility3#symbol-tables](https://github.com/volatilityfoundation/volatility3#symbol-tables)).
* Question in Task 3: Read the above and install Volatility or start the AttackBox or boot the provided machine. → No answer needed.

### 3. Step-by-step installation and verification of Volatility 3

1. Clone the Volatility 3 repository from GitHub:
2. Required: Python 3.5.3+ and pefile 2017.8.1+.
3. Once you have the required dependencies (and optionally yara-python and capstone), clone the project with the command:
```bash
git clone https://github.com/volatilityfoundation/volatility3.git

```


4. Verification: A volatility3 folder is created with vol.py and plugin subdirectories.
5. Check that Volatility 3 works with -h:
6. Installation test.
7. Enter the project directory (or point to the path of vol.py) and run the help command:
```bash
python3 vol.py -h

```


8. Verification: The terminal prints the help manual and the list of available options/plugins for Volatility 3 with no errors about missing modules.

### 4. Extra notes for SOC, DFIR, and practical work

* Use the prepared VM in /opt when practicing: Because on the provided Ubuntu machine you already have Volatility / Volatility 3 in /opt and all memory files for the room, you save time and avoid version or dependency issues while practicing.
* Watch vol.py vs. Volatility 2 (vol.py with older commands): Both Volatility 2 and Volatility 3 have a vol.py script, but the syntax and plugins in Volatility 3 are different; when using Volatility 3, always look at Volatility 3 examples.
* When symbol tables are needed: For Windows memory dumps Volatility can use public/symbol information for Windows versions, whereas for Linux and Mac kernels without appropriate symbol tables (ISF files), plugins cannot properly interpret the structures in RAM.

## Task 4. Memory Extraction

### 1. Extracting memory from a bare-metal machine (physical / direct host)

Extracting a memory dump can be performed in several ways, depending on the investigation requirements. For a bare-metal machine (a physical system running directly on hardware), the text lists the following techniques and tools:

* FTK Imager
* Redline
* DumpIt.exe
* win32dd.exe / win64dd.exe (respectively for 32-bit and 64-bit systems)
* Memoryze
* FastDump

Important details from the text for bare-metal extraction:

* Execution time: When using an extraction tool on a bare-metal host, it can usually take a significant amount of time; this should be taken into account during the investigation if time is a constraint.
* Output format: Most of the above memory extraction tools produce a .raw file, with some exceptions like Redline, which can use its own agent and session structure.

### 2. Collecting memory files on lab / virtual machines (lab machines)

On lab (virtual) machines, collecting a memory file can easily be done by taking the virtual memory file from the host machine's disk. That file can differ depending on the hypervisor used; the text lists:

* VMWare: .vmem
* Hyper-V: .bin
* Parallels: .mem
* VirtualBox: .sav file, with the important note that this is only a partial memory file.

### 3. Caution and question in Task 4

* Caution: Always proceed carefully when attempting to extract or move memory from both bare-metal and lab machines.

### 4. Extra notes for SOC, DFIR, and practical work

* Why .sav in VirtualBox is partial: The standard .sav (saved state) file in VirtualBox is not always a complete raw snapshot of all physical RAM in the same way as a full memory dump or .vmem — which is why other dump methods are often used when analyzing VirtualBox dumps (e.g., via VBoxManage debugvm ... dumpguestcore or tools inside the guest system, depending on the scenario).
* Why .vmem in VMware is practical in labs: When the virtual machine is running or suspended in VMware, .vmem contains the guest system's memory contents, which is very useful when practicing DFIR and Volatility without having to run a heavy agent on the system itself.
* Impact on the system and chain of custody: Any tool run on a live system consumes RAM and CPU and can slightly alter memory (for example creating new processes or pages in RAM), and moving large memory files itself requires enough free space and care not to damage or overwrite the evidence.

## Task 5. Plugins Overview

### 1. What changed after moving to Python 3 (Volatility 3 vs. previous versions)?

With the move to Python 3, the plugin structure in Volatility changed significantly. Key changes from the text:

* OS profiles were removed: In previous versions of Volatility you had to guess/identify a specific OS profile matching the host's OS and build version, which could be hard to find or lead to false positives if used with an unsuitable plugin.
* Automatic identification in Volatility 3: In Volatility 3 profiles are removed, and Volatility automatically identifies the operating system (host) and build version from the memory file.

### 2. New plugin naming convention (operating system prefix)

Plugin naming also changed:

* Previously: The plugin name was just the plugin name and was universal across all OSes and profiles.
* Now (Volatility 3): Before the plugin name you must specify the operating system, for example windows.info vs. linux.info. The reason is that there are no longer profiles to differentiate OSes for plugins, and each OS has drastically different memory structures and operations.
* OS options in plugin syntax listed in the text:
* .windows
* .linux
* .mac





### 3. Available plugins, help menu, and development status

* In addition to built-in plugins in Volatility, there are also third-party plugins, and this room will cover only a small part of what Volatility offers.
* To get familiar with available plugins, use the help menu (for example with python3 vol.py -h).
* Because Volatility 3 is in active development, the list of plugins is still shorter compared to the Python 2 version, but the current list still allows completing all required analysis.
* Question in Task 5: Read the above and review the Volatility help menu. → No answer needed.

### 4. How to inspect the help menu in practice

Run the help command in the directory where you have Volatility 3 (for example in /opt on the lab machine):

```bash
python3 vol.py -h

```

* Verification: In the output you will see the global options (like -f for the memory file) and the list of registered plugins grouped by prefixes like windows.*, linux.*, and mac.*.

### 5. Extra notes for SOC, DFIR, and working with Volatility 3

* Why removing profiles is a big relief in DFIR: A common beginner mistake in Volatility 2 was an incorrectly chosen KDBG / profile (especially across different Windows 10 builds), which yielded empty or wrong results. In Volatility 3, automatic OS and build detection significantly reduces that risk.
* When memory cannot be interpreted automatically in practice: For Linux and Mac dumps, even with Volatility 3, appropriate symbol files must be available for many plugins (as noted in Task 3), because kernel structures change between versions/distributions.
* Practical terminal work: When viewing long lists of plugins in python3 vol.py -h, it is useful to pipe the output to less (python3 vol.py -h | less) or filter it with grep (for example python3 vol.py -h | grep -i "windows.") to find the plugins you need more easily.

## Task 6. Identifying Image Info and Profiles

### 1. Profiles in Volatility and the role of imageinfo (Volatility 2 vs. Volatility 3)

By default, Volatility comes with all existing Windows profiles from Windows XP to Windows 10.

* Why profiles could be hard to determine: Sometimes you don't know the exact version and build of the machine from which the memory dump was extracted, or you receive a memory file with no extra context and must figure out where to start.
* The imageinfo plugin: Takes the given memory dump and assigns it a list of the best possible OS profiles.
* Change in Volatility 3: OS profiles are deprecated (removed) in Volatility 3, so you only need to worry about identifying a profile if you are using Volatility 2, which makes memory dump analysis much easier in Volatility 3.
* Important note on imageinfo: imageinfo is not always accurate and can return different results depending on the dump, so use it with caution and test multiple profiles from the suggested list.

### 2. Identifying the system in Volatility 3 (windows.info, linux.info, mac.info)

If you still want information about what the host from the memory dump is running in Volatility 3, use the three OS-specific plugins:

* windows.info
* linux.info
* mac.info
* These plugins provide information about the host from the memory dump.
* Syntax:
```bash
python3 vol.py -f <file> windows.info

```


(Where  is the path to the memory dump — for example .raw or .vmem.)

### 3. Where practice samples are located and questions in Task 6

* Practice files: To practice the commands in this room, you can use any of the memory files located in the /Scenarios/Investigations/ directory or downloaded from Task 1.
* First question: Read the above and move on to listing processes and connections. → No answer needed.
* Second question: To practice any commands in this room you can utilize either of the memory files present in the /Scenarios/Investigations/ directory or downloaded from Task 1. → No answer needed.

### 4. Practical step-by-step for running windows.info on the machine

1. Locate the memory dump and Volatility 3:
2. Check where the files are.
3. Check what is in /Scenarios/Investigations/ (or in your folder of files downloaded from Task 1) and enter the directory where vol.py is (for example in /opt on the lab machine):
```bash
ls -lh /Scenarios/Investigations/

```


4. Verification: You see the name of the memory dump (for example .raw or .vmem).
5. Run windows.info against the memory dump:
6. Basic host information.
7. Run the command with the real path to the dump file:
```bash
python3 vol.py -f /Scenarios/Investigations/<file_name> windows.info

```


8. Verification: Details about the operating system, version/build, architecture, system time, and other basic characteristics of the dump are printed.

### 5. Extra notes for SOC, DFIR, and working with memory dumps

* Why windows.info is the first step before processes and connections: As the Task 6 question itself says (move on to listing processes and connections), windows.info gives you context about the system (Windows version/build, KernelBase, dump time) before interpreting processes, network sockets, or registries in memory.
* Watch dump size and plugin duration: Sometimes memory dumps range from hundreds of megabytes to several gigabytes, so some plugins can take longer — always start with a quick overview (info, then processes/connections) instead of immediately running heavy searches across all RAM.
* If analyzing a Linux/Mac dump in Volatility 3: Instead of windows.info, you will use linux.info or mac.info, with properly placed symbol tables for that kernel.

## Task 7. Listing Processes and Connections

### 1. The five plugins for listing processes, connections, and DLLs

In Volatility there are five different plugins for extracting processes and network connections, each with its own technique, pros, and cons regarding evasion techniques used by attackers.

1. windows.pslist

* How it works: The most basic way to list processes — reads the doubly-linked list tracking processes in memory, equivalent to the process list in Task Manager.
* What it shows: Includes all current processes, as well as terminated processes with their exit times.
* Syntax:
```bash
python3 vol.py -f <file> windows.pslist

```


* Limitation / Evasion: Some types of malware, typically rootkits, unlink themselves from this list in an attempt to hide their processes. You will no longer see their processes when using pslist.

2. windows.psscan

* How it works: To deal with unlinking, we use psscan — this technique locates processes by scanning memory for data structures matching _EPROCESS.
* Pros and cons: Although it helps as a countermeasure against hidden processes (evasion countermeasures), it can also cause false positives (for example remnants of old or invalid structures in RAM).
* Syntax:
```bash
python3 vol.py -f <file> windows.psscan

```



3. windows.pstree

* How it works: Does not offer a separate evasion-detection technique like the previous two plugins, but lists all processes by their Parent Process ID (PPID), using the same methods as pslist.
* Why it is useful: Helps the analyst get a full picture/story of the processes (who started whom) and what was happening at the time of memory extraction.
* Syntax:
```bash
python3 vol.py -f <file> windows.pstree

```



4. windows.netstat (and the bulk_extractor alternative)

* How it works: Attempts to identify all network connection memory structures present on the host at the time of extraction.
* Syntax:
```bash
python3 vol.py -f <file> windows.netstat

```


* Important note on stability and alternative: This command in the current state of Volatility 3 can be very unstable, especially on older Windows builds. To overcome that, other tools like bulk_extractor can be used to extract a PCAP file from the memory dump — which in some cases is a preferred approach for network connections that cannot be identified through Volatility alone ([https://tools.kali.org/forensics/bulk-extractor](https://tools.kali.org/forensics/bulk-extractor)).

5. windows.dlllist

* How it works: Lists all DLL libraries associated with processes at the time of extraction.
* Why it is useful: Especially useful after you have already done deeper analysis and can filter the output for a specific DLL that might be an indicator of a malware type you suspect is present on the system.
* Syntax:
```bash
python3 vol.py -f <file> windows.dlllist

```



DLL (or .dll as a file extension) is short for Dynamic Link Library in Windows. It is a file containing code, functions, classes, and resources (such as icons, dialogs, or strings) that multiple programs can share and load dynamically while running, instead of each program copying the same functions into its own .exe file.

1. Why it matters and how it works?

* Code reuse and resource savings: Instead of five different programs carrying their own copy of the same routines (for example for network sockets like Ws2_32.dll, GUI, or system APIs), they call the already existing library in system folders (most often C:\Windows\System32 for 64-bit or C:\Windows\SysWOW64 for 32-bit modules).
* Dynamic loading: Loaded into the process's memory space when the program starts or when it needs a specific function, making component updates easier without recompiling the entire program.
* DLL vs. EXE: An .exe is a standalone executable with an entry point to start, whereas a .dll is not launched directly on its own like a normal application, but loaded in the context of a process (or via tools like rundll32.exe during analysis/testing).

2. DLL in forensics, memory (Volatility), and SOC / Blue Team
In memory forensics and incident analysis, DLLs are a key clue:

* Loaded modules (windows.dlllist): Shows which .dll files a given process uses in RAM, for example Ws2_32.dll on a process creating network sockets.
* Hidden / injected DLLs (windows.malfind): Malware often loads or injects its own .dll into a legitimate process (or uses DLL hijacking / DLL side-loading so a process loads a malicious DLL from an unexpected path like Temp or a user folder instead of System32).
* What to look for as an analyst: An unusual DLL path (outside expected system or application folders), unknown or suspicious signature/publisher, or a DLL linked to a process making unexpected network connections or code injection.

3. Where is the equivalent in Linux?
In Linux the same role of shared libraries is played by .so files (Shared Object, for example libc.so.6), and in macOS .dylib (Dynamic Library).

### 2. Quick-reference comparison table

| Plugin | What it reads / How it works | Main advantage | Main disadvantage / Caution |
| --- | --- | --- | --- |
| windows.pslist | Follows the doubly-linked list (ActiveProcessLinks) | Fast, clear overview of active and terminated processes | Does not see processes hidden via DKOM / unlinking |
| windows.psscan | Scans RAM for _EPROCESS structures | Finds hidden (unlinked) processes too | Can produce false positives (old/corrupted structures) |
| windows.pstree | Groups processes by PID and PPID (same as pslist) | Great visualization of parent-child relationships | Same as pslist, does not see unlinked processes |
| windows.netstat | Searches memory for network structures | Shows active sockets/connections and ports | Unstable on older Windows builds (alternative: bulk_extractor) |
| windows.dlllist | Reads loaded DLL modules for processes | Helps find suspicious or malicious DLLs | Very long output; best filtered with --pid or grep |

### 3. Practical step-by-step for practicing on the lab machine

1. Check processes and the process tree:
```bash
python3 vol.py -f /Scenarios/Investigations/<file_name> windows.pstree

```


Look for unusual parent-child combinations (for example winword.exe or explorer.exe starting cmd.exe or powershell.exe, or system processes like svchost.exe with the wrong parent).
2. Compare pslist and psscan (hunting for hidden processes):
You can save both outputs to text files and compare them:
```bash
python3 vol.py -f /Scenarios/Investigations/<file_name> windows.pslist > pslist.txt
python3 vol.py -f /Scenarios/Investigations/<file_name> windows.psscan > psscan.txt

```


If a real process appears in psscan.txt but is missing from pslist.txt, that is a strong indicator that the process tried to hide (process unlinking).
3. Filter DLLs for a specific suspicious PID:
Instead of listing all DLLs for all processes at once, add --pid :
```bash
python3 vol.py -f /Scenarios/Investigations/<file_name> windows.dlllist --pid <PID>

```


4. Extract network traffic if windows.netstat yields no result or crashes:
```bash
bulk_extractor -e net -o output_dir /Scenarios/Investigations/<file_name>

```


In output_dir, packets.pcap will be generated, which you can then open and analyze in Wireshark.

### 4. Extra notes for SOC and DFIR

* Tip for large outputs: Outputs from psscan and dlllist can be very long; always redirect them to a file (> dlls.txt) or use | less and | grep -i "..." so text isn't lost in the terminal.
* Evidence correlation: In practice, we rarely rely on just one plugin — first with pstree and psscan you find a suspicious PID, then with dlllist --pid  you check which paths its modules were loaded from (for example a DLL loaded from Temp or AppData instead of System32), and finally you cross-reference with network connections.

A process is a program that is currently actively executing in the operating system. If an .exe or .dll file on disk is like a "recipe" or "instruction" saved on a hard drive, the process is the cooking itself in progress when the code is loaded into memory (RAM) and assigned system resources by the operating system.

1. What is the role of a process in systems?
When you start an application or system service, the operating system creates a process for it and provides everything it needs to run in a controlled and secure way:

* Code execution (via threads): Every process has at least one thread executing instructions on the processor (CPU).
* Own memory space (RAM): Each process gets its own virtual memory space (code, heap, stack, loaded .dll modules), so one process cannot accidentally overwrite another process's memory.
* Identity and privileges: Has its own PID (Process ID), PPID (Parent Process ID — the process that started it), user context (under which user or system account it runs), and privileges.
* Access to resources (Handles / File descriptors): Through handles in Windows (or file descriptors in Linux) it communicates with files, registries, network sockets, pipes, or mutexes.

2. Why are processes investigated in DFIR, memory forensics, and SOC?
In security analysis and incident investigation, processes are one of the first and most important sources of truth about what is actually happening on the system:

* Malware must become a process (or inject into a process) to do damage: Even if malware arrived via a document, archive, or hidden file, to encrypt files (like @WanaDecryptor@.exe), steal data, perform code injection, or open a reverse shell, its code must execute in memory.
* Process tree (pstree) reveals the story of the attack: Parent-child relationships show how something started — for example it is unusual for winword.exe or explorer.exe to launch powershell.exe or a suspicious binary, or for a system process like svchost.exe to have the wrong parent or an unexpected path.
* Hiding and evasion: Attackers try to hide via process unlinking (which is why we compare pslist with psscan), by injecting code into legitimate processes (malfind), or by masquerading with names similar to system processes.
* Linking to network, files, and artifacts: Via a suspicious process's PID you can see which DLLs it loaded (dlllist), what network connections it makes, and which files or mutexes it uses.

3. Quick comparison: Program (on disk) vs. Process (in memory)

| Aspect | Program / File (on disk) | Process (in RAM) |
| --- | --- | --- |
| State | Static (waiting to be started) | Dynamic (actively executing or in the memory dump) |
| Location | Disk / filesystem (e.g., C:... or /usr/bin/...) | Virtual and physical memory (RAM) |
| Concurrent execution | One .exe file on disk | Can have multiple processes with different PIDs at once |
| Forensic focus | Hash, path, signature, metadata, Prefetch / Amcache | PID, PPID, threads, RWE memory, loaded DLLs, sockets |

---

# Volatility Hunting and Detection Capabilities

## Task 8. Volatility Hunting and Detection Capabilities

### 1. Introduction and prerequisites for threat hunting in memory

Volatility offers a large number of plugins that can be used to strengthen hunting and detection capabilities when searching for malware or other anomalies in system memory.

* Recommendation before this section: It is recommended to have a basic understanding of how attackers use evasion techniques and various malware techniques, as well as how to hunt and detect them before going through this section.
* There are other plugins that can be considered part of Volatility's hunting and detection capabilities, but they will be covered in the next Task.
* Question in Task 8: Read the above and practice your hunting capabilities with Volatility. → No answer needed.

### 2. `windows.malfind`: Hunting for code injection and file-less malware

The first plugin, and one of the most useful when hunting for code injection, is `malfind`.

* What it shows in the output: Attempts to identify injected processes and their PIDs, along with the offset address and Hex, Ascii, and Disassembly views of the infected region.
* How it works: The plugin scans through the heap (process memory regions) and identifies processes that have an executable bit set (RWE Read, Write, Execute or RX Read, Execute) and/or have no memory-mapped file on disk (characteristic of file-less malware).
* How to interpret the output from `malfind`:
* Depending on what `malfind` found, the content of the injected region will differ.
* MZ header: The appearance of an MZ header (in Hex: `4D 5A`, in ASCII: `MZ`) is an indicator of a Windows executable file (PE).
* Shellcode: The injected region can also be aimed at shellcode, which requires further analysis (for example through the disassembly section).


* **Syntax:**
```bash
python3 vol.py -f <file> windows.malfind

```



### 3. `windows.yarascan`: Scanning memory with YARA rules

Volatility also offers the ability to compare the memory file against YARA rules.

* What it does: `yarascan` searches for strings, patterns, and compound rules according to a given rule set.
* Ways to specify rules: You can either use a YARA file as an argument, or specify the rules directly on the command line itself.
* **Syntax:**
```bash
python3 vol.py -f <file> windows.yarascan

```



### 4. Practical step-by-step for practicing on the lab machine

1. Run `windows.malfind` and save the output to a file (since it can be long):
```bash
python3 vol.py -f /Scenarios/Investigations/<file_name> windows.malfind > malfind_out.txt

```


2. Then review it with `less malfind_out.txt` or search for MZ headers:
```bash
grep -B 5 -A 10 "4d 5a" malfind_out.txt

```


(This shows you memory regions with RWE/RX permissions where an entire PE/EXE/DLL file was injected into memory without existing on disk.)
3. Filter `malfind` only for a specific suspicious PID (found with `pslist`/`pstree` in Task 7):
```bash
python3 vol.py -f /Scenarios/Investigations/<file_name> windows.malfind --pid <PID>

```


4. Test `windows.yarascan` with a direct string or a `.yar` file:
* Quick search by string directly from the command line (requires the `yara-python` dependency from Task 3):
```bash
python3 vol.py -f /Scenarios/Investigations/<file_name> windows.yarascan --yara-string "http"

```


* With an existing YARA file:
```bash
python3 vol.py -f /Scenarios/Investigations/<file_name> windows.yarascan --yara-file rules.yar

```





### 5. Extra notes for SOC and DFIR

* Why `PAGE_EXECUTE_READWRITE` (RWE) is such an important indicator: Normal legitimate programs rarely have memory pages that are simultaneously writable (W) and executable (E) without being bound to a specific file on disk; attackers use such allocations (e.g., via `VirtualAllocEx` + `WriteProcessMemory` + `CreateRemoteThread`) to insert a payload or shellcode directly into the memory of a legitimate process like `explorer.exe` or `svchost.exe`.
* Watch for false positives in `malfind`: Some legitimate technologies that use JIT (Just-In-Time) compilation (like web browsers, .NET, or Java) can also have RWE memory regions without a file on disk, so always check which process it is, whether there is an MZ header or suspicious shellcode (e.g., NOP sleds `90 90 90` or characteristic API calls), and whether the process has unusual behavior in `pstree` and `netstat`.
* The power of `yarascan` in incidents: When you receive a threat intelligence report with a YARA rule for new malware, `yarascan` allows you within seconds to scan a memory dump for characteristic strings, configurations, or C2 domains that the malware only decrypted after loading into RAM.

## Task 9. Advanced Memory Forensics

### 1. Introduction to Advanced Memory Forensics

Advanced memory forensics can seem confusing when talking about system objects and how malware interacts directly with the system — especially if you have no prior experience hunting techniques like hooking and driver manipulation.

* When facing a more advanced adversary, you can often encounter malware — most commonly rootkits — that uses very aggressive evasion measures, which is why as an analyst you must dig deeper into drivers, mutexes, and hooked functions.
* There are multiple modules/plugins that help uncover malware hidden in memory.

### 2. The five hooking methods and focus on `windows.ssdt`

The first evasion technique mentioned in this Task is hooking. The text lists five hooking methods used by attackers:

* SSDT Hooks (System Service Descriptor Table hooks)
* IRP Hooks (I/O Request Packet hooks)
* IAT Hooks (Import Address Table hooks)
* EAT Hooks (Export Address Table hooks)
* Inline Hooks

Key details from the text for SSDT and `windows.ssdt`:

* In this section we focus only on hunting SSDT hooking, because it is one of the most common techniques in malware evasion and is the simplest plugin to use with the core Volatility plugins.
* What SSDT is and how SSDT hooking works: SSDT is short for System Service Descriptor Table; the Windows kernel uses this table to find system functions. An attacker can hook this table and modify pointers so they point to a location controlled by the rootkit itself.
* Why it requires careful analysis: Hooking can also be used by legitimate applications (for example antivirus or system tools), so it is up to you as the analyst to recognize what is malicious (evil).
* `ssdt` can output hundreds of entries from the table, so you must then further analyze the output or compare it with a baseline.
* Recommended order: It is suggested to use this plugin after you have investigated the initial compromise and to work based on it as part of your lead investigation.
* **Syntax:**
```bash
python3 vol.py -f <file> windows.ssdt

```



### 3. Hunting drivers and kernel modules (`windows.modules` and `windows.driverscan`)

Attackers often use malicious driver files as part of their evasion strategy. Volatility provides two plugins for listing drivers:

1. `windows.modules`

* What it does: Outputs a list of loaded kernel modules, which can be useful for identifying active malware.
* Limitation: If a malicious file is idly waiting or hidden, this plugin can miss it.
* When to use: Best used after you have already done deeper investigation and found potential indicators that you can use as input for searching and filtering.
* **Syntax:**
```bash
python3 vol.py -f <file> windows.modules

```



2. `windows.driverscan`

* What it does: Scans for drivers present on the system at the time of memory extraction. Helps identify driver files in the kernel that the `modules` plugin may have missed or that were hidden.
* Recommended order: Just like with the previous plugin, it is recommended to first have a prior investigation before moving to this plugin, as well as first checking the `modules` plugin before `driverscan`.
* Expected output: In most cases `driverscan` will produce no output, but if you don't find anything with the `modules` plugin, it can be useful to try `driverscan`.
* **Syntax:**
```bash
python3 vol.py -f <file> windows.driverscan

```



### 4. Additional plugins listed in Task 9

The text also lists other plugins that can be useful when hunting more advanced malware in memory:

* `modscan`: scans for loaded kernel modules in memory (also helps detect modules that may not be in the standard list).
* `driverirp`: checks I/O Request Packet (IRP) function pointers of driver objects (useful for detecting IRP hooks on drivers).
* `callbacks`: lists system callbacks registered in the kernel (for example for processes, threads, registries, or images, often used by rootkits and security tools).
* `idt`: displays the Interrupt Descriptor Table (IDT) and helps spot modified interrupt vectors/hooks.
* `apihooks`: looks for API hooks (for example IAT or inline hooks) in user/process memory spaces.
* `moddump`: used to extract/dump a kernel module from memory to disk for further analysis.
* `handles`: lists open handles of processes (for example to files, registries, processes, or mutexes that malware often uses to prevent double infection or for coordination).
Important note from the text: Some of these plugins are present only in Volatility 2 or are part of third-party plugins. To get the most out of Volatility, you may sometimes need to move to third-party or custom plugins.

### 5. Practical step-by-step for practicing on the lab machine

1. Check loaded modules and scan for drivers:
```bash
python3 vol.py -f /Scenarios/Investigations/<file_name> windows.modules > modules_out.txt
python3 vol.py -f /Scenarios/Investigations/<file_name> windows.driverscan > driverscan_out.txt

```


2. Review them with `less` or check with `wc -l driverscan_out.txt` whether there is anything in `driverscan` at all (as the text says, it is often empty or has few lines).
3. Check the SSDT table output and compare modules/addresses:
```bash
python3 vol.py -f /Scenarios/Investigations/<file_name> windows.ssdt > ssdt_out.txt

```


Since the output can contain hundreds of entries, it is useful to search it with `grep` for a specific module/driver name that caught your eye from the previous investigation of processes or modules.

### 6. Extra notes for SOC and DFIR

* Why `windows.ssdt`, `modules`, and `driverscan` are used after initial triage: If you start blindly reading hundreds of entries from `ssdt` without first having a suspicious process, PID, DLL, or module from initial analysis (`pstree`, `malfind`, etc.), you will easily get lost in the noise of legitimate system and antivirus entries.
* Kernel-mode vs. user-mode: SSDT, IRP, IDT, callbacks, and kernel modules refer to kernel level and require understanding privileged mode in Windows, while IAT/EAT/inline API hooks and handles/mutexes are often analyzed at the level of processes and their objects.

## Task 10. Practical Investigations (Case 001 and Case 002)

### 1. Overview of the two practical investigations (Case 001 and Case 002)

* **Case 001 = BOB! THIS ISN'T A HORSE!**
* Scenario: The SOC team reports that it collected a memory dump from a quarantined endpoint believed to be compromised by a banking trojan masquerading as an Adobe document. Your role is to apply threat intelligence and reverse engineering knowledge for memory forensics on the infected host.
* Initial clues / indicators: Suspicious IP address associated with the file: `41.168.5.140`
* Memory file: `/Scenarios/Investigations/Investigation-1.vmem` (`.vmem` format, characteristic of VMware virtual memory).


* **Case 002 = That Kind of Hurt my Feelings**
* Scenario: The corporation was hit by a chain of ransomware attacking companies internationally. The team has already extracted the decryption key and recovered from the attack, but your task is to perform a post-incident analysis and determine which actors were involved and what happened on the systems.
* Memory file: `/Scenarios/Investigations/Investigation-2.raw` (raw memory dump).



### 2. Detailed analysis of questions and answers — Case 001 (`/Scenarios/Investigations/Investigation-1.vmem`)

* **What is the build version of the host machine in Case 001?** → `2600.xpsp.080413-2111`
Obtained by checking host info from the dump (for example via `windows.info` in Volatility 3 or profile/system info in Volatility 2) — shows it is Windows XP Service Pack 3 (`2600.xpsp.080413-2111`).
* **At what time was the memory file acquired in Case 001?** → `2012-07-22 02:45:08`
The acquisition timestamp of the memory dump is read from the system info of the dump (`windows.info` / system time in the image).
* **What process can be considered suspicious in Case 001?** → `reader_sl.exe`
The scenario points to a banking trojan masquerading as an Adobe document; `reader_sl.exe` (within the processes and their hierarchy in `pslist` / `pstree`) is the key suspicious process to investigate further.
* **What is the parent process of the suspicious process in Case 001?** → `explorer.exe`
With `windows.pstree` (or `windows.pslist`) you see that the parent process of `reader_sl.exe` is `explorer.exe` (Windows shell / desktop session, often seen when a user opens a file or a process starts from user context).
* **What is the PID of the suspicious process in Case 001?** → `1640`
The process ID (PID) of `reader_sl.exe` in the process table is `1640`.
* **What is the parent process PID in Case 001?** → `1484`
The parent process ID (PPID) for `explorer.exe` that started `reader_sl.exe` is `1484`.
* **What user-agent was employed by the adversary in Case 001?** → `Mozilla/5.0 (Windows; U; MSIE 7.0; Windows NT 6.0; en-US)`
The User-Agent string is identified when searching/analyzing network traces or memory contents/strings related to the HTTP communication of the suspicious process and IP address `41.168.5.140`.
* **Was Chase Bank one of the suspicious bank domains found in Case 001? (Y/N)** → `Y`
Since it is a banking trojan, analyzing domains/strings in memory confirms Chase Bank is among the suspicious banking domains linked to the case (`Y`).

### 3. Detailed analysis of questions and answers — Case 002 (`/Scenarios/Investigations/Investigation-2.raw`)

1. **What suspicious process is running at PID 740 in Case 002?** → `@WanaDecryptor@`
In the process list (`pslist` / `psscan` / `pstree`), at PID 740 `@WanaDecryptor@` is running — a characteristic process associated with WannaCry (WanaCrypt0r) ransomware.
2. **What is the full path of the suspicious binary in PID 740 in Case 002?** → `C:\Intel\ivecuqmanpnirkt615\@WanaDecryptor@.exe`
The full path to the executable shows the binary is located in `C:\Intel\ivecuqmanpnirkt615\@WanaDecryptor@.exe` (data extracted from process/module/handle artifacts in memory).
3. **What is the parent process of PID 740 in Case 002?** → `tasksche.exe`
Via the process tree (`windows.pstree`), the parent process of `@WanaDecryptor@.exe` (PID 740) is `tasksche.exe`.
4. **What is the suspicious parent process PID connected to the decryptor in Case 002?** → `1940`
The process ID (PID) of the parent process `tasksche.exe` connected to the decryptor is `1940`.
5. **From our current information, what malware is present on the system in Case 002?** → `WannaCry`
The combination of `@WanaDecryptor@`, `tasksche.exe`, and the global chain of ransomware scenario unambiguously points to WannaCry.
6. **What DLL is loaded by the decryptor used for socket creation in Case 002?** → `Ws2_32.dll`
With `windows.dlllist --pid 740`, the process loads `Ws2_32.dll` — the standard Windows Winsock2 library that applications use to create and manage network sockets.
* When a DLL is truly suspicious (what to watch for in other cases):
In other situations, when analyzing `dlllist`, a real red flag for the DLL itself is usually:
* Unusual path: For example a DLL named like a system library or with a suspicious name, but loaded from `C:\Users\...\AppData\...`, `C:\Temp\...`, `C:\ProgramData\...`, or some strange malware folder (instead of `C:\Windows\System32\`).
* Misleading name / masquerading: Names very similar to system ones, or unusual modules linked to a process doing injection, keylogging, command & control, or ransomware activity.
So here there is no "bug in the DLL file itself" — rather a combination of a suspicious process (`@WanaDecryptor@`) + socket library (`WS2_32.dll`) confirming how the process communicates over the network.




7. **What mutex can be found that is a known indicator of the malware in question in Case 002?** → `MsWinZonesCacheCounterMutexA`
The known mutex indicator associated with WannaCry is `MsWinZonesCacheCounterMutexA`.
In real memory analysis it is checked via handles / objects in memory.
A mutex (mutual exclusion; in Windows objects often appears as `Mutant`) is a synchronization "token" or "reservation" that a process creates in the operating system to ensure only one instance of something runs at a time and two processes do not overlap or overwrite each other's resources.
In Case 002 (where the malware is WannaCry), known mutex indicators associated with this malware are `MsWinZonesCacheCounterMutexA` (or `Global\MsWinZonesCacheCounterMutexA0` depending on the component/variant).
* **What is a mutex with an everyday example:**
Imagine there is only one key to the restroom in an office hallway:
* When the first person enters, they take the key and lock the door — the mutex is "busy" (owned/created).
* If a second person wants to enter, they see the key is missing / the object already exists, so they know someone is already doing that job and do not enter again.
In Windows, programs do the same with named objects (like a mutex):


1. The program tries to create a mutex with a specific name (for example `MsWinZonesCacheCounterMutexA`).
2. If it already exists, the program knows there is already an active instance and can stop or act differently.
3. Even with WannaCry in 2017, researchers used creating the same mutex as one way to stop the malware from continuing parts of its execution.


* **How to search for a mutex in memory forensics (Volatility):**
In Volatility, mutexes are tracked through handles (handles a process holds to system objects, where the type for a mutex often appears as `Mutant`):
1. Start from the suspicious process from Case 002: You already have the clues from previous questions (`@WanaDecryptor@` at PID 740 and related processes like `tasksche.exe`).
* Run the `handles` plugin for that process / dump: In Volatility 3 `windows.handles` is used (for example filtered for the specific PID or searching for the text `Mutant` / mutex name in the output).
* In Volatility 2 `handles -p <PID> -t mutant` was used.


2. Search the output: You can redirect the output to a text file or use `grep` / search for words like `Mutant`, `Mutex`, or `MsWinZonesCacheCounterMutexA`.
(Note: Some mutant/mutex objects can be in paged or cleared/inaccessible parts of the dump, so not every artifact is visible in every image — always look at what is actually present in the Case 002 dump.)


* **How do you know it is an indicator of malware (IoC) and not a normal Windows object?**
The mutex concept itself is 100% legitimate — every normal Windows program and system service uses mutexes. To know a specific mutex is an indicator of malware, look at several things:
* Unusual or specific name: Most legitimate Windows/application mutexes have expected names or prefixes linked to known system/application components. Seeing a specific name like `MsWinZonesCacheCounterMutexA` (or `Global\MsWinZonesCacheCounterMutexA0`) linked to a process like `@WanaDecryptor@` or `tasksche.exe` is a known runtime artifact of WannaCry.
* Threat Intelligence / malware report check: In real SOC/DFIR work, when you find a strange mutex in `handles`, check it against internal threat intel notes, sandbox reports, or public analyses to see if it is linked to a known malware family.
* Correlation with other evidence (most important rule!): Never draw a final conclusion from a single line on its own. In Case 002 the mutex carries weight because it matches the whole story:
* suspicious process `@WanaDecryptor@` (PID 740) started by `tasksche.exe` from an unusual path,
* loaded libraries like `WS2_32.dll` for network sockets,
* and other WannaCry traces in memory.




* With command:
```bash
vol -f Investigation-2.raw windows.handles > /tmp/all_handles.txt

```


then went:
```bash
grep -iE "Zones|Mutex" /tmp/all_handles.txt

```


Answer: `MsWinZonesCacheCounterMutexA`

<img width="1275" height="847" alt="image5" src="https://github.com/user-attachments/assets/cbfd90d1-efb3-43a4-8d5c-3ad2b8878b03" />

---

Why `explorer.exe` and `ctfmon.exe` have others with Zones / Mutex: There you see normal Windows objects like `ZonesCounterMutex`, `ZonesCacheCounterMutex`, `CTF.*Mutex*`. What makes `MsWinZonesCacheCounterMutexA` / `MsWinZonesCacheCounterMutexA0` an indicator of malware in this case is that they are tied to `tasksche.exe` (PID 1940) and are a known WannaCry artifact.
8. **What plugin could be used to identify all files loaded from the malware working directory in Case 002?** → `windows.filescan`
The plugin that scans for file objects in memory and helps identify files linked to the malware's working directory (`C:\Intel\ivecuqmanpnirkt615\`) is `windows.filescan`.
* Go with:
```bash
vol -f Investigation-2.raw windows.filescan > /tmp/filescan_inv2.txt

```


* Then go with `grep` strictly for WannaCry:
```bash
grep -iE "wana|tasksche|wcry|decryptor" /tmp/filescan_inv2.txt

```


* Or for executables (`.exe`), scripts (`.bat`, `.ps1`, `.vbs`), or Desktop / Temp / Users paths:
```bash
grep -iE "\.exe|\.bat|\.vbs|desktop|temp" /tmp/filescan_inv2.txt

```

<img width="1276" height="252" alt="image4" src="https://github.com/user-attachments/assets/ab83efe1-a98d-4450-8197-e2e35e0540ca" />

---

`tasksche.exe` is one of the main executables of the WannaCry ransomware (and not a legitimate Windows file, even though the name is made to resemble Task Scheduler / a system task).
The `filescan` output shows exactly where it sits:
`\Intel\ivecuqmanpnirkt615\tasksche.exe` together with `@WanaDecryptor@.exe` in the same strange folder (`ivecuqmanpnirkt615`) and Prefetch file `@WANADECRYPTOR@.EXE-06F053F5.pf`.
* **What is the role of `tasksche.exe` in WannaCry?**
In WannaCry, the infection is not just one file that immediately pops up a ransom window — it is multiple components working together:
* Coordinator / "engine" in the background: `tasksche.exe` serves as a control/coordination process of the malware in memory (starts and manages other WannaCry modules and activities, including launching `@WanaDecryptor@.exe` which displays the ransom note).
* Holds the logic and mutex: We saw that `tasksche.exe` (PID 1940) holds `MsWinZonesCacheCounterMutexA` and `MsWinZonesCacheCounterMutexA0` another proof that it is the active malware process, not an ordinary system tool.


* **Why is its name deceptive (`tasksche.exe`)?**
Attackers often pick names that sound "familiar" or technical (like `tasksche` from task scheduler), so an administrator or user at a glance thinks it is some normal system task.
In Case 002 three clear signs give it away:
1. The path: `\Intel\ivecuqmanpnirkt615\tasksche.exe` a legitimate Windows system file does not sit in a randomly generated folder under `\Intel\...`.
2. Neighborhood with other artifacts: In the same folder sits `@WanaDecryptor@.exe`, and in Prefetch execution of `@WANADECRYPTOR@.EXE` is recorded.
3. Link to mutexes and processes: Appears directly in the context of WannaCry processes and artifacts in memory.


* **What does the `filescan` output tell you?**
* `0x21f3870` and `0x22d2f28`: Different memory addresses (offsets) where `_FILE_OBJECT` structures referencing `\Intel\ivecuqmanpnirkt615\tasksche.exe` were found in the dump.
* `112`: Number of handles / references to that file object in memory (according to `windows.filescan` columns).




Now that all pieces connect — `tasksche.exe` + `@WanaDecryptor@.exe` + `WS2_32.dll` + `MsWinZonesCacheCounterMutexA` the full picture for Case 002 is much clearer.

### 4. Practical commands on the lab machine to verify findings

On the machine, in the directory where `vol.py` is located (for example `/opt`), you can verify these artifacts against both memory dumps:

* **For Case 001 (`/Scenarios/Investigations/Investigation-1.vmem`):**
```bash
python3 vol.py -f /Scenarios/Investigations/Investigation-1.vmem windows.info
python3 vol.py -f /Scenarios/Investigations/Investigation-1.vmem windows.pstree

```


* **For Case 002 (`/Scenarios/Investigations/Investigation-2.raw`):**
```bash
python3 vol.py -f /Scenarios/Investigations/Investigation-2.raw windows.pstree
python3 vol.py -f /Scenarios/Investigations/Investigation-2.raw windows.dlllist --pid 740 | grep -i "ws2_32"
python3 vol.py -f /Scenarios/Investigations/Investigation-2.raw windows.filescan | grep -i "ivecuqmanpnirkt615"

```



### 5. Extra notes for SOC, DFIR, and Incident Response

* **Process hierarchy during triage (`pstree`):** When you see unusual parent-child relationships (like `tasksche.exe` launching `@WanaDecryptor@.exe`, or `explorer.exe` starting a suspicious binary linked to an opened document/trojan), `pstree` immediately gives you chronological and causal context for the execution chain.
* **Linking DLL, mutex, and `filescan` in post-incident analysis:**
* `windows.dlllist` shows which system or injected libraries the process uses (for example `Ws2_32.dll` for network sockets).
* Mutexes (like `MsWinZonesCacheCounterMutexA`) are used as host-based IoCs (indicators of compromise) to check whether other hosts in the network are infected.
* `windows.filescan` helps find all files in RAM from the malware's working path (scripts, additional binaries, temporary files) that can be important for threat intelligence and complete remediation.



Great here you are already working directly on a practical example in `/tmp` with a process memory dump (`pid.1640.dmp`) on a Linux host (`thmanalyst@ip-10-113-190-241`)!
Let's explain step by step what is happening in your terminal and how to extract the actual readable lines with User-Agent (and other important data from the dump).

What the output shows:

1. `pid.1640.dmp`: This is a memory dump (excerpt of memory / heap / address space) for the process with PID 1640. Most often such dumps are analyzed when investigating an active process, web shell / HTTP client / script / malware, or network activity in memory.
2. `systemd-private-...`: These are private temporary directories that `systemd` creates for certain services (`systemd-logind`, `systemd-resolved`, `systemd-timesyncd`) in `/tmp`. By themselves they are standard for `systemd`, though during incidents it is always good to know what belongs to the system and what is an artifact from the exercise/incident.
* `cat pid.1640.dmp | grep -i "user-agent"` → `Binary file (standard input) matches`: `grep` found a match for `user-agent` (case-insensitive due to `-i`), but because `pid.1640.dmp` is a binary memory dump (contains null bytes `\x00` and non-text characters), `grep` by default only reports that the binary input matches instead of printing the text lines.



Commands for readable extraction of User-Agent and similar artifacts:
To see the specific lines or strings containing User-Agent from `pid.1640.dmp`, you can use several practical approaches:

1. `grep -a` (treat the binary file as text)
```bash
grep -ai "user-agent" pid.1640.dmp

```


* The `-a` (`--text`) option tells `grep` not to stop on binary characters and to show lines where User-Agent appears.
* If the entire dump is on one long binary line, it can look dense, so it is often even cleaner to combine it with `strings`.


2. `strings` + `grep -i` (cleanest for memory dumps)
```bash
strings pid.1640.dmp | grep -i "user-agent"

```


* `strings` extracts only the readable ASCII/text strings (by default 4 or more characters) from the binary memory dump, and then `grep -i "user-agent"` filters only those containing User-Agent.


3. Broader context around User-Agent (with `-C` for context before and after the match)
```bash
strings pid.1640.dmp | grep -i -C 5 "user-agent"

```


* With `-C 5` you see 5 lines before and 5 lines after each match — very useful to see whether an HTTP method (GET/POST), URL/path, Host header, cookies, token, or command sits right next to User-Agent.


4. Searching for other useful HTTP / network / command traces in the same dump
```bash
strings pid.1640.dmp | grep -iE "user-agent|http/|host:|cookie:|authorization:|curl|python|wget|cmd|sh"

```


* With `-E` you use a regular expression to quickly see whether the process in memory has HTTP requests/headers, user agents, or traces of scripts/commands.

---

## Practical Notes for Your Studies and Labs

* **DFIR:** In a process memory dump (`pid.<PID>.dmp`), text you read with `strings` can contain traces that no longer exist in disk logs for example the exact User-Agent of a tool/script that made an HTTP request, parameters, or data processed in memory. Always be careful not to modify the original dump (reading with `strings` and `grep` does not modify the file).
* **SOC / Blue Team:** In triage and incident analysis, if you find an unusual or characteristic User-Agent in the process dump, it can serve as an IoC or hypothesis to search across web server logs, proxy logs, or network logs to see where the request came from and which other hosts or paths were involved.
* **Red Team / Pentester:** During testing (with permission), various scripts, web shell clients, or automated tools often send a specific or custom User-Agent during HTTP communication and because of that it remains visible both in traffic and in the memory space of the process handling the requests.

## How to Find the Answer in the Case 001 Materials and Logs

1. Check all files, notes, and artifacts related to Case 001:
* Look for reports, IoC lists, DNS logs, proxy logs, PCAP / network logs, browser history / bookmarks, memory dumps, or records that are part of the Case 001 task/case.


2. Search directly in logs and files for `chase`:
* In a Linux terminal (if you have text logs or extracted strings from dumps/files):
```bash
grep -rni "chase" /path/to/case_001/

```


* If searching in binary files or memory dumps:
```bash
strings case_001_file | grep -i "chase"

```


* If it is a PCAP or network log in Wireshark / `tshark`:
```bash
tshark -r file.pcap -Y "dns.qry.name contains chase || http.host contains chase"

```




3. Watch the difference between a legitimate domain and a lookalike / suspicious domain:
* Even if the word `chase` appears, check the full domain and context in forensics and phishing / malicious infrastructure analysis, fake or altered domains resembling well-known banks often appear (for example minor letter changes, typos, or a different TLD), or a domain explicitly listed as a suspicious bank domain in the specific Case 001 report.


4. Check the text or list in the question / task itself:
* If there is a list of suspicious banking domains given in the preceding text, table, or note in the task, check whether `chase` (for example `chase.com` or a variant with `chase`) is in that list:
* If listed as a suspicious domain in Case 001 → the answer is `Y`.
* If not part of the suspicious domains in Case 001 → the answer is `N`.





## Practical Notes:

* **DFIR:** In such checks (`Y`/`N`), always rely on the specific evidence or report from the case (Case 001), not on an assumption, and record the exact path/source where you confirmed the finding.
* **SOC / Blue Team:** In triage of phishing or suspicious domains, always look at the full FQDN (domain + subdomain + extension), DNS resolution, traffic context, and whether the domain is truly linked to the incident.
* **Red Team / Pentester:** During simulated tests (with permission), domains imitating well-known brands or banks are often analyzed precisely via DNS requests, HTTP Host headers, and IoC lists.

### Question: What is the full path of the suspicious binary in PID 740 in Case 002?

```bash
vol -f Investigation-2.raw windows.filescan | grep -i -E "740|@WanaDecryptor@"

```

* **Answer:** `C:\Intel\ivecuqmanpnirkt615\@WanaDecryptor@.exe`

<img width="1119" height="412" alt="image3" src="https://github.com/user-attachments/assets/168cebdc-241e-457b-a5d2-f4d20d37d7ef" />

---

### Question: What is the parent process of PID 740 in Case 002?

Command:

```bash
vol -f Investigation-2.raw windows.pslist | grep -E "PID|1940|740"

```

* **Answer:** `tasksche.exe`

<img width="1118" height="234" alt="image 2" src="https://github.com/user-attachments/assets/fc4606be-c640-4288-a0ee-93b6a795a460" />

---

### Question: What DLL is loaded by the decryptor used for socket creation in Case 002?

Command:

```bash
vol -f Investigation-2.raw windows.dlllist --pid 740

```

* **Answer:** `Ws2_32.dll`

<img width="1125" height="818" alt="image 1" src="https://github.com/user-attachments/assets/663a1e55-7c9f-4d19-9b12-d8e3ee6ea9eb" />

---

In Windows (and when analyzing with Volatility), the library that processes use to create and manage network sockets (Windows Sockets / Winsock) is `ws2_32.dll`.

#### 1. Why specifically `ws2_32.dll`?

* `ws2_32.dll` is the main system dynamic library in Windows for the Windows Sockets 2.0 API.
* When any program (including the decryptor `@WanaDecryptor@.exe`) wants to open a socket, make a network connection, or send/receive network traffic, it calls functions from `ws2_32.dll` (such as `WSAStartup`, `socket`, `connect`, `send`, `recv`).

`WS2_32.dll` (`C:\WINDOWS\system32\WS2_32.dll`) is the main module that process 740 (`@WanaDecryptor@`) loaded to work with network sockets, although in the image you also see other related network DLLs like `WS2HELP.dll`, `WININET.dll`, `urlmon.dll`, and `iertutil.dll`.

In the Windows architecture, each library has a precisely defined role, which is why `WS2_32.dll` is the direct choice when asking for a DLL for socket creation:

* **`WS2_32.dll` (Windows Sockets 2.0):** This is the core library for working with network sockets in Windows. When a program wants to create a socket (`socket()`), establish a connection (`connect()`), listen, or send/receive raw TCP/UDP traffic, it uses the functions of `WS2_32.dll`.
* **`WS2HELP.dll`:** Helper library for `WS2_32.dll` (corresponds to Windows Sockets 2 Helper DLL). On its own it is not the main API interface for creating sockets from an application, but helps with system/network helper functions.
* **`WININET.dll`:** Higher-level library for HTTP/HTTPS and FTP protocols (caching, cookies, browser/HTTP sessions). Internally it relies on `WS2_32.dll` for the actual sockets, but it is not the low-level socket-creation library itself.
* **`urlmon.dll` and `iertutil.dll`:** Libraries related to URL lookup, MIME types, and Internet Explorer / MSHTML helper functions, which also sit above `WININET.dll` and `WS2_32.dll` and are not directly for sockets.
* **The remaining ones in the image (`MSVCP60.dll`, `Normaliz.dll`, `IMM32.DLL`, `LPK.DLL`, `USP10.dll`, `RICHED32.DLL`, `RICHED20.dll`, `uxtheme.dll`, `MSCTF.dll`, `msctfime.ime`, `USERENV.dll`, `msls31.dll`):** Serve for C++ runtime, text normalization, keyboard/IME, font/text rendering, visual themes, and user environment they have nothing to do with network sockets.

#### Practical note for analysis

* **DFIR / SOC:** In the output from `windows.dlllist` for PID 740 (`@WanaDecryptor@`), you see a combination of UI/text modules (like `RICHED20.dll`, `usp10.dll`, `uxtheme.dll` matching the graphical ransom window displayed by the decryptor) and network modules (like `WS2_32.dll` and `WININET.dll`). When the question asks for a specific DLL for socket creation, `WS2_32.dll` is the exact system answer.

## Task 11 (Conclusion)

### 1. What is most important to record / notes from Task 11

* **Only surface layer:** So far only an introductory part of memory forensics has been covered the internal architecture of Windows, Linux, and macOS offers much deeper analysis (kernel structures, tables, threads, network structures, etc.).
* **Recommended book for deeper learning:** *The Art of Memory Forensics* a classic and very useful book for understanding how memory forensics and OS internal structures work.
* **Volatility and forensics resources:** The conclusion lists Volatility wikis, a SANS poster/material, and an article on finding advanced malware with Volatility (useful as a reference when you need a more specific plugin or technique).
* **Continuity in SOC Level 1:** Memory forensics does not end here; in further SOC Level 1 rooms you will again encounter challenges related to memory dumps, artifact analysis, and incident triage.

### 2. Short notes :

If you want to make a short conclusion at the end of your notes for this room:

* **Main concepts covered:** processes and threads, memory injection (MZ headers), drivers (`.sys`) and rootkits, hooking techniques (SSDT, IRP, IAT, EAT, Inline), loaded DLLs, handles / mutexes (`Mutant`), and file scanning (`filescan`).
* **Practical lesson from Case 002 (WannaCry):** artifacts are always connected together (`tasksche.exe`, `@WanaDecryptor@.exe`, `WS2_32.dll`, `MsWinZonesCacheCounterMutexA`) instead of looking at just one line in isolation.
* **Next step:** continue with the remaining SOC Level 1 rooms and apply the same documentation habits, path/PID verification, and evidence cross-referencing.
