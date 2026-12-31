# Windows Internals

### Learn and understand the fundamentals of how Windows operates at its core.

## 1. Core Breakdown Tasks 1 & 2
- **Room Lab Credentials:** `THM-Attacker` / `Tryhackme!` (via split-screen browser or RDP).
- **What a Process Is:** An isolated execution container holding the resources needed to run a program private virtual address space, executable code, open handles, security context (access token), PID, environment variables, priority class, working set, and at least one thread.
  - **High-Level Process Characteristics:**
    - Private Virtual Address Space: Virtual memory ranges allocated to the process.
    - Executable Program: Code and data mapped into that address space.
    - Open Handles: References to OS objects (files, registry keys, mutexes, events).
    - Security Context: Access token defining user, groups, privileges, and integrity level.
    - PID: Unique numeric identifier for the lifetime of the process.
    - Threads: Schedulable execution units inside the process.
- **Inside Virtual Memory (Lower Level):** Code, global variables, Process Heap (dynamic allocations), process resources, and the Process Environment Block (PEB) metadata structure.
- **Core Triage Tools:** Task Manager, Process Explorer, Process Hacker 2 (System Informer), and ProcMon.

## 2. Inspecting Logfile.PML in ProcMon (Task 2 Answers)
Because `Logfile.PML` is a capture inside your Lab Machine (and not attached here), pull the three values directly in ProcMon:
1. Open `Logfile.PML` in Process Monitor:
   Load capture.
   Launch ProcMon inside the VM, go to `File > Open`, and select `Logfile.PML`.
   Verification: Events populate in the main table and the bottom status bar shows the total event count.
2. Filter for `notepad.exe`:
   Isolate process.
   Press `Ctrl + L` (or `Filter > Filter...`), set `Process Name is notepad.exe`, click Add, and click OK.
   Verification: Only `notepad.exe` rows remain visible.
3. Open Process Properties for PID and Parent PID:
   - Question 1: What is the process ID of "notepad.exe"?
     **Correct Answer:** `5984`
   - Read PID & PPID.
     Double-click any `notepad.exe` event (or go to `Tools > Process Activity Summary`), then open the Process tab. Record PID and Parent PID.
     Verification: You have both numeric IDs for the `notepad.exe` instance in the capture.
   - What is the parent process ID of the previous process?
     **Correct Answer:** `3412`

<img width="1293" height="885" alt="image" src="https://github.com/user-attachments/assets/cde758af-44fd-43c7-8d78-779a04cfbc07" />

---

4. Check the Integrity level:
   - What is the integrity level of the process?
     **Correct Answer:** `High`
   - Read integrity.
     In the same Process tab (or by adding the Integrity column via `Options > Select Columns`), record the integrity level (for example, Medium, High, or System).
     Verification: All three Task 2 fields ID, Parent PID, and Integrity are noted.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e663d925-eda8-40cf-b7e7-041abf934cec" />

---

## 3. Extra SOC / DFIR & Interview Context
- **Accuracy check on the room's bullet list:** In Task 2, the room briefly labels `wininit` as (keyboard and mouse) in real Windows internals, `wininit.exe` initializes core background services (`services.exe`, `lsass.exe`), while input/session UI belongs to `csrss.exe` / `winlogon.exe` / `dwm.exe`. Good catch to keep accurate for Ironhack oral reviews and SOC interviews.
  - **Why Parent PID + Integrity Level matter in Tier 1 triage:**
    - A normal `notepad.exe` spawned by a user has Medium integrity and `explorer.exe` as its parent.
    - If `notepad.exe` has `powershell.exe`, `cmd.exe`, or `wmiprvse.exe` as its parent or runs at High/System integrity treat it as a strong indicator of Process Injection / Hollowing (`T1055` / `T1055.012`) or an anomalous spawn chain.
- **Why `Logfile.PML` is great for DFIR:** Unlike Task Manager (which only shows live state), a `.PML` capture preserves short-lived child processes and exact creation metadata even after a process exits.

## Windows Internals

### Tasks 1 & 2 Processes & ProcMon Triage (`Logfile.PML`)
- **Process Anatomy:** Private virtual address space, executable image, open handles, access token (security context), PID, threads; in memory: code, globals, heap, resources, and PEB.
- **Targeted MITRE ATT&CK Vectors:** Process Injection (`T1055`), Process Hollowing (`T1055.012`), Process Masquerading (`T1055.013`).
- **ProcMon `.PML` Triage Workflow:**
  1. `Ctrl+L` → filter `Process Name is notepad.exe`.
  2. Inspect **PID**, **Parent PID**, and **Integrity** level (via Event Properties → **Process** tab or **Tools → Process Activity Summary**).
- **Accuracy Note:** `lsass.exe` handles credentials/authentication; `wininit.exe` starts core system services (not keyboard/mouse input).

## Task 3: Threads

### 1. Core Breakdown
- **What a thread is:** The actual execution unit scheduled by the Windows kernel. If a process is the kitchen (resources, memory, handles), threads are the cooks actually carrying out instructions.
- **Shared vs. private state:** Threads inside the same process share the parent's code, global variables, heap, and handles which is why multi-threading is fast, and why a single buggy or malicious thread can compromise the whole process.
- **What each thread owns uniquely:**

| Component | Purpose |
| :--- | :--- |
| Stack | Thread-specific call frames, return addresses, local variables, and exception records |
| Thread Local Storage (TLS) | Slots/pointers for per-thread private data (and remember from `x32dbg` that TLS Callbacks can run before the main Entry Point) |
| Stack Argument | A unique argument/parameter passed when the thread starts (often a pointer to a start routine or context data) |
| Context Structure | Kernel-maintained snapshot of CPU registers and flags (`EIP`/`RIP`, `RSP`, `ZF`, etc.) swapped in and out during context switches |

### 2. Inspecting Logfile.PML in ProcMon (Task 3 Answers)
1. Keep the `notepad.exe` filter active in ProcMon (`Ctrl + L` → `Process Name is notepad.exe`).
   - **Question:** What is the thread ID of the first thread created by `notepad.exe`?
     **Correct Answer:** `5908`
     Look at the earliest Thread Create event for `notepad.exe`'s PID from Task 2.
     Press `Ctrl + L` (or `Filter → Filter...`).
     Add a second filter: `Operation | is | Thread Create` → click Add → OK.
     The main list will now show only the Thread Create events for `notepad.exe`.
     Read the Thread ID (TID): Check the TID column (or event details) for the first thread created by `notepad.exe`.

<img width="1308" height="683" alt="image" src="https://github.com/user-attachments/assets/9d113daf-f070-4aa2-9ad1-6305540b1a85" />

---

   - **Question:** What is the stack argument of the previous thread?
     **Answer:** `6584`

     Double-click the first row (the earliest one in terms of time) in the Event tab, in the bottom section, you will see both the Thread ID and the Stack Argument (`0x...`).

<img width="1271" height="811" alt="image" src="https://github.com/user-attachments/assets/9e8ef58e-45dc-44af-ae4e-053d0ddbd343" />

--
     - Stack Argument: Unique parameter/pointer passed to a thread upon creation.
     - Lab note: In ProcMon's Thread Create event for `notepad.exe`, the room accepts `6584` (the creator Thread value in Event Properties) as the answer.
     A stack argument is a value (most commonly a pointer or an address) that is passed to a thread at the moment of its creation, so that the thread knows what it is working with.
     ProcMon shows you which thread a given item was created by (TID and Creator Thread).
     `x32dbg`/`x64dbg` or API Monitor show you exactly what was passed as a parameter/argument.
     In a debugger (`x32dbg` / `x64dbg` / `WinDbg`):
     The most precise location: When you set a breakpoint on `CreateThread` / `NtCreateThreadEx` (or at the very beginning of the new thread), the argument can be seen directly here:
     - 32-bit (`x32dbg`): In the Stack panel (bottom right) this is where the parameters pushed onto the stack before the call instruction are located.
     - 64-bit (`x64dbg`): In the Registers panel the first parameter (`lpParameter` / thread argument) is found in the `RCX` register (if viewed at the entry point of the thread function).
     In the Call Stack tab (also in `x32dbg` / `x64dbg`), you can see which functions initiated the call, along with their respective addresses.
     In Process Explorer / System Informer (Process Hacker 2):
     It does not always display the name or content of the argument; instead, it shows the "Start Address" (the address where the thread began) under `Properties → Threads`.
     In API Monitor:
     If you monitor the process in real-time and enable the category for `CreateThread` / `CreateRemoteThread`, you will see the exact `lpParameter` argument (an address or value) that was passed to the function.

### 3. Extra SOC / DFIR & Interview Context
- **Thread abuse in offensive/defensive triage:** Attackers don't always need to spawn a brand-new child process to execute code. Common thread-level abuse includes:
  - Remote Thread Creation (`CreateRemoteThread` / `NtCreateThreadEx`) starting a thread inside another process's address space.
  - Thread Hijacking (`SuspendThread` → `SetThreadContext` → `ResumeThread`) redirecting an existing thread's instruction pointer (`EIP`/`RIP`) to shellcode.
  - APC Injection (`QueueUserAPC`) queuing work to an alertable thread.
- **Why Context Structure connects directly to `x32dbg`:** Every time Windows pauses a thread at a breakpoint or switches threads, the kernel saves/restores its Context Structure. That's why flipping `ZF` or changing `EIP` in the debugger actually alters execution.

### Task 3: Threads (`Logfile.PML`)
- **Role:** Schedulable execution units inside a process; share code/globals/handles with the process while keeping private state.
- **Per-Thread Structures:** **Stack**, **Thread Local Storage (TLS)**, **Stack Argument**, and **Context Structure** (kernel-saved CPU registers).
- **ProcMon Triage:** Filter `Process Name is notepad.exe` and inspect `Thread Create` events for the initial **TID** and **Stack Argument**.
- **Abuse Vectors:** Remote thread creation, thread hijacking (`SetThreadContext`), and APC injection.

## Task 4: Virtual Memory

### 1. Core Breakdown
- **What Virtual Memory Does:** Gives each process an isolated private virtual address space so programs don't collide or overwrite each other's physical RAM directly. The Memory Manager translates virtual addresses to physical addresses and uses paging (moving less-active pages to disk, e.g., `pagefile.sys`) when RAM is tight.
  - **32-bit (x86) Address Space Layout (4 GB max):**
    - Lower half (`0x00000000` - `0x7FFFFFFF`): User-mode process space (2 GB by default).
    - Upper half (`0x80000000` - `0xFFFFFFFF`): Kernel/OS space (2 GB by default).
    - Adjustments: Boot/memory configuration flags such as `increaseUserVA` or APIs like AWE (Address Windowing Extensions) were historically used to adjust user-mode allocation.
  - **64-bit (x64) Address Space Layout:** Much larger virtual space (referenced in this room as 256 TB theoretical maximum; note that real Windows x64 client/server SKUs also enforce architectural user-mode limits such as 128 TB on modern 5-level paging / 48-bit canonical ranges, so keep the room's figure for the quiz and mention OS/CPU limits in interviews).

### 2. Task 4 Answers & Logfile.PML Lookup
1. What is the total theoretical maximum virtual address space of a 32-bit x86 system?
   **Answer:** `4 GB`
2. What default setting flag can be used to reallocate user process address space?
   **Answer:** `increaseUserVA`
3. What is the base address of "notepad.exe"?
   Pull it directly from your capture in the VM:
   **Answer:** `0x7ff652ec0000`
   - Load `Logfile.PML` and open Process Activity Summary:
     Open module list.
     Open `Logfile.PML` in ProcMon (if not already open), then click `Tools > Process Activity Summary` (or `Tools > DLLs` / Process Explorer if you also have the VM's process view open).
     Verification: The summary/module list loads and shows `notepad.exe`.
   - Check the Image Base / Base Address for `notepad.exe`:
     Locate image base.
     Select `notepad.exe` and inspect its module/image base address (formatted in hex, typically starting with `0x...`, e.g., `0x...0000` aligned to a 64 KB allocation boundary). Copy the exact value requested by the 14-character blank field (with or without `0x` depending on how the room formats it).
     Verification: The address matches the `notepad.exe` module entry from your capture.

<img width="1266" height="863" alt="image" src="https://github.com/user-attachments/assets/828dfd4c-2aed-4fbc-b329-0cfa8565ebfc" />

---

### 3. Extra SOC / DFIR & Interview Context
- **Why Base Address matters for DFIR & Malware Analysis:**
  - ASLR (Address Space Layout Randomization): Modern Windows randomizes where `notepad.exe` and its DLLs load on every reboot so exploits can't hardcode return addresses.
  - Rebasing & Hollowing: If a binary can't load at its preferred base address, the loader rebases it. In Process Hollowing, malware unmaps or replaces the image inside a legitimate process's memory so comparing the expected base address, PEB image base, and VAD/Memory Map is a classic detection check.
- **Paging vs. RAM in forensics:** When an analyst dumps only live RAM, parts of a process might be paged out to disk (`pagefile.sys` / hibernation file), which is why full memory/disk triage matters during incident response.

### Task 4: Virtual Memory
- **Purpose:** Isolates each process in a private virtual address space; the Memory Manager translates virtual-to-physical addresses and pages inactive data to disk.
- **x86 (32-bit) Layout:** `4 GB` max (`0x00000000–0x7FFFFFFF` user, `0x80000000–0xFFFFFFFF` kernel); tunable via `increaseUserVA` / AWE.
- **x64 Layout:** Vastly expanded virtual space (`256 TB` per room notes; actual Windows limits vary by CPU/paging generation).
- **DFIR Relevance:** ASLR shifts base addresses across reboots; tracking `notepad.exe`'s base address helps spot rebasing, injection, or hollowing.

## Task 5: Dynamic Link Libraries (DLLs)

### 1. Core Breakdown
- **What a DLL is:** A shared library containing code, data, and exported functions that multiple processes can load simultaneously saving RAM and disk space and keeping code modular.
- **Entry point:** `DllMain` runs when a DLL is loaded/unloaded or when threads attach/detach (and note that malware often hides execution inside `DllMain` or exported functions).
  - **Two ways a program loads a DLL:**
    1. Load-Time Dynamic Linking (Implicit): Dependencies are recorded in the PE's Import Address Table (IAT) and resolved automatically by the Windows loader using `.h` headers and `.lib` import libraries.
    2. Run-Time Dynamic Linking (Explicit): The binary calls `LoadLibrary` / `LoadLibraryEx` to map the DLL on the fly, `GetProcAddress` to find the function address, and `FreeLibrary` when done.
- **Why attackers favor Run-Time Dynamic Linking:** It keeps suspicious imports out of the static IAT, allows loading from memory/unusual paths, and makes staging/transferring a payload cleaner.

#### Core MITRE ATT&CK DLL Abuse Techniques
- DLL Hijacking (`T1574.001`): Placing a malicious DLL with the same name in a search-order location checked before the legitimate folder.
- DLL Side-Loading (`T1574.002`): Abusing a legitimate, signed executable (often via a vulnerable/hijackable search path) to load a malicious DLL alongside it.
- DLL Injection (`T1055.001`): Forcing another running process to load a malicious DLL (e.g., `VirtualAllocEx` + `WriteProcessMemory` + `CreateRemoteThread` calling `LoadLibrary`).

### 2. Pulling the Task 5 Answers from Logfile.PML (ProcMon)
Use the same `notepad.exe` Event Properties → Process tab you already opened for the base address (`0x7ff652ec0000` in your earlier capture):
1. What is the base address of "ntdll.dll" loaded from "notepad.exe"?
   Base address of `ntdll.dll`: Look inside the Modules list at the bottom of the Process tab for the `ntdll.dll` row and copy its Address (`0x...`).
   **Answer:** `0x7ffd0be20000`

<img width="1297" height="911" alt="image" src="https://github.com/user-attachments/assets/0974f98b-4c9b-403f-8f73-367045957bf8" />



3. What is the size of "ntdll.dll" loaded from "notepad.exe"?
   Size of `ntdll.dll`: In that same `ntdll.dll` row, copy the Size column (`0x...`).
   **Answer:** `0x1ec000`
4. Number of DLLs loaded by `notepad.exe`:
   **Answer:** `51`
   - First, you filtered by `Process Name is notepad.exe` (Include), which isolated all events generated by `notepad.exe`.
   - When you right-clicked the Operation column and clicked Include 'Operation' (or similar column-level option), nothing changed because that didn't match the specific value Load Image inside the row.

<img width="1309" height="884" alt="image" src="https://github.com/user-attachments/assets/fea10215-d2c6-4f4e-afd0-91c0460b7218" />

---

   - And one more time right click on the event with operation Load Image and
   - Once you right-clicked directly on the Load Image value inside one of the events and selected Include 'Load Image', ProcMon automatically created the exact rule `Operation is Load Image → Include`, cleanly showing all 53 image-load events for `notepad.exe` (Showing 53 of 1,176,740 events).
   
<img width="1293" height="854" alt="image" src="https://github.com/user-attachments/assets/245477ba-f8e1-4c34-ae17-f6c31e7f0bde" />

---
   
   - Look at the list the very first row is `C:\Windows\System32\notepad.exe` (not a `.dll`), and further down there is also `winspool.drv` (a `.drv` driver file). That's why the answer is `51` !!!

<img width="1296" height="896" alt="image" src="https://github.com/user-attachments/assets/477bb065-0ab1-4bb0-b013-6a5d1d4470ba" />

---

<img width="1300" height="888" alt="image" src="https://github.com/user-attachments/assets/f49063dd-05b9-433b-862c-a53d2ea0760c" />

---

### 3. Extra SOC / DFIR & Interview Context
- **What defenders check in SOC/DFIR alerts for DLL abuse:**
  - Path mismatches: `ntdll.dll` or `kernel32.dll` should only come from `System32` (64-bit) or `SysWOW64` (32-bit on x64). A DLL loaded from AppData, Temp, Downloads, or the app's own folder when it shouldn't be is a major red flag.
  - Signature & signer checks: Pair module inventory with signature verification (just like `-VerifyDigitalSignature` in AutoRuns).
  - Unbacked / RWX executable regions: Fileless or reflective DLL loading doesn't always show a clean disk path in standard module lists memory/EDR telemetry catches those gaps.
- "Load-time linking shows up in static imports, whereas run-time linking via `LoadLibrary` and `GetProcAddress` hides intent statically which is why EDRs monitor both Load Image telemetry and cross-process injection APIs."

### Task 5: Dynamic Link Libraries (DLLs)
- **Purpose:** Shared code/data modules enabling reuse, modularity, and lower memory/disk footprint; initialized via `DllMain`.
- **Loading Methods:**
  - **Load-Time (Implicit):** Resolved at startup via `.h`/`.lib` and the PE import table.
  - **Run-Time (Explicit):** Loaded dynamically via `LoadLibrary`/`LoadLibraryEx` + `GetProcAddress` (common in malware to evade static import analysis).
- **Key MITRE ATT&CK Techniques:** DLL Hijacking (`T1574.001`), DLL Side-Loading (`T1574.002`), DLL Injection (`T1055.001`).
- **ProcMon Check (`Logfile.PML`):** Event Properties → **Process** tab → **Modules** for `ntdll.dll` base address, size, and total loaded DLL count (cross-check `Load Image` events).

## Task 6: Portable Executable (PE) Format

### 1. Core Breakdown
The PE (Portable Executable) format (combining PE and COFF structures) tells the Windows loader how to parse, map, and execute `.exe`, `.dll`, and `.sys` files.
- **DOS Header (`MZ` / `4D 5A`):** Marks the file as an MS-DOS executable and stores `e_lfanew` (the file offset pointing to the PE signature, `PE\0\0` / `50 45 00 00`).
- **DOS Stub:** A tiny compatibility program that prints "This program cannot be run in DOS mode" if executed outside Windows.
- **PE File Header (COFF Header):** Stores architecture/machine type (e.g., x86 vs. x64), `NumberOfSections`, timestamp, and characteristics.
- **Image Optional Header & Data Directories:** Defines entry point RVA, image base, section/file alignment, subsystem, and pointers to tables like Import, Export, Resource, and Relocation directories.
- **Section Table & Sections:** Maps disk layout to virtual memory:
  - `.text` Executable code and entry point.
  - `.data` Initialized read/write data (globals, mutable variables).
  - `.rdata` / `.idata` Read-only data, import/export tables, Windows APIs.
  - `.reloc` Base relocation entries for ASLR/rebasing.
  - `.rsrc` Icons, version info, dialogs, embedded resources.
  - `.debug` Debug symbols/metadata when present.

### 2. Task 6 Answers & Detect It Easy (DiE) Workflow
1. What PE component prints the message "This program cannot be run in DOS mode"?
   **Answer:** `DOS Stub`
2. Inspecting `notepad.exe` in Detect It Easy (DiE) (you already saw `die_win64_portable_3.03` on the Desktop in your PowerShell listing earlier):
   - Entry Point: Open `notepad.exe` in DiE and check the Info / PE summary view for the entry point address.
   - The notepad file is located in: `C:\Users\THM-Attacker\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Accessories`
   - What is the entry point reported by DiE?
     **Answer:** `000000014001acd0`

<img width="1306" height="864" alt="image" src="https://github.com/user-attachments/assets/7d01796e-619f-4e43-8886-ca5a3f551594" />

-

    - What is the value of "NumberOfSections"?
     **Answer:** `0006`
     NumberOfSections: Open the PE section (Header / File Header / Sections view) and read the section count (`NumberOfSections`).
   
<img width="1293" height="823" alt="image" src="https://github.com/user-attachments/assets/53570af0-96bd-4154-bdeb-f6521d57f03a" />


---
   
   - What is the virtual address of ".data"?
     **Answer:** `00024000`
     Virtual Address of `.data`: In the Sections table, locate `.data` and copy its Virtual Address (hex).

<img width="1298" height="895" alt="image" src="https://github.com/user-attachments/assets/c93b3df6-2b48-463f-ab13-8b512a90e2d1" />

---
   
   - What string is located at the offset "0001f99c"?
     **Correct Answer:** `Microsoft.Notepad`

<img width="1272" height="858" alt="image" src="https://github.com/user-attachments/assets/3767b1f3-7639-4bac-8d4e-00e6d1b4e5ea" />

---

### 3. Extra SOC / DFIR & Interview Context
- **Header vs. Disk Mismatches (Malware Triage):**
  - Overlay data: Bytes appended past the end of the last PE section (often installers, archives, or encrypted payloads).
  - Section anomalies: High entropy in `.rsrc`/`.text`, RWX (`PAGE_EXECUTE_READWRITE`) section flags, or mismatched `SizeOfRawData` vs. `VirtualSize` (common in packers/crypters).
  - Spoofed/corrupted headers: Packers or custom loaders may shrink or overwrite DOS headers/stubs while keeping just enough structure for the Windows loader or for in-memory reflective loaders to map without `LoadLibrary`.
- **Summary:** "When triaging an unknown binary, I check PE headers and section permissions first an executable with packed entropy, RWX sections, or mismatched import/export metadata tells me to move straight to sandboxed dynamic analysis or FLARE VM/x64dbg."

### Task 6: Portable Executable (PE) Format
- **Structure:** DOS Header (`MZ`) → DOS Stub (`"This program cannot be run in DOS mode"`) → PE File Header (COFF) → Optional Header & Data Directories → Section Table → Sections.
- **Key Sections:** `.text` (code/entry point), `.data` (initialized mutable data), `.rdata`/`.idata` (imports/constants), `.reloc` (relocations), `.rsrc` (resources).
- **DiE Triage (`notepad.exe`):** Capture entry point, `NumberOfSections`, `.data` virtual address, and inspect he

## Task 7: Interacting with Windows Internals

### 1. Core Breakdown
- **Windows API & Switching Point:** Programs rarely talk to hardware directly; they call Win32/Win64 APIs (and managed runtimes like C#/.NET go through the CLR first), crossing the switching point into kernel mode when a syscall is required.
- **User Mode vs. Kernel Mode:**
  - User Mode: Isolated private virtual address space per process, restricted to owned memory, no direct hardware access.
  - Kernel Mode: Shared virtual address space, broad access to physical memory/OS structures, direct hardware interaction.

<img width="849" height="866" alt="image" src="https://github.com/user-attachments/assets/e6222625-7cc5-4739-bb2c-4cd69229db3d" />

---

- **Classic Memory-Injection API Chain (PoC):**
  1. `OpenProcess` Obtains a handle to the target process (`PROCESS_ALL_ACCESS` in the snippet).
  2. `VirtualAllocEx` Reserves and commits memory in the target process (here with `PAGE_EXECUTE_READWRITE` / RWX).
  3. `WriteProcessMemory` Copies the payload buffer into the allocated region.
  4. `CreateRemoteThread` Starts a thread pointing to the allocated buffer to execute the payload.

### 2. Running `inject-poc.exe` for the Flag
1. In your earlier PowerShell listing on Desktop, you had a Process Injection POC folder (`C:\Users\THM-Attacker\Desktop\Process Injection POC`). Open a Command Prompt (or PowerShell) inside that folder.
2. Check the files (`dir` / `ls`) and run `inject-poc.exe`. If it prints usage instructions expecting a PID (since the snippet references `argv[1]`), pass a safe target PID such as a newly launched `notepad.exe` PID or run it with no args first if the lab binary is self-contained.
3. Capture the flag displayed in the console or pop-up message box and enter it into TryHackMe.

Enter the flag obtained from the executable below.

**Answer:** `THM{1Nj3c7_4lL_7H3_7h1NG2}`

<img width="1282" height="850" alt="image" src="https://github.com/user-attachments/assets/30691e96-3d33-4dfc-8bc5-fa954a0b924f" />

---

### 3. Extra SOC / DFIR & Interview Context
- **High-signal EDR/SOC detections for this exact chain:**
  - `OpenProcess` with `PROCESS_ALL_ACCESS` or `PROCESS_VM_WRITE` / `PROCESS_VM_OPERATION` from an unusual parent (e.g., Office, script host, browser, or unsigned binary in AppData/Temp).
  - `VirtualAllocEx` / `NtAllocateVirtualMemory` + `PAGE_EXECUTE_READWRITE` (RWX): Executable + writable memory is one of the strongest indicators of shellcode staging or reflective loading.
  - `WriteProcessMemory` + `CreateRemoteThread` (or `NtCreateThreadEx`): Cross-process thread creation whose start address falls outside a legitimate disk-backed module (Unbacked / `MEM_PRIVATE`).
- **Defender nuance:** Attackers often swap `CreateRemoteThread` for APC queuing (`QueueUserAPC`), thread hijacking, or indirect syscalls to bypass user-mode API hooks—so correlate telemetry across process, memory, and thread events rather than relying on one API.
- **Strong interview line:** "That four-API sequence is textbook process injection, and the biggest red flags in a SOC are RWX allocations paired with cross-process writes and threads starting in unbacked memory."

### Task 7: Interacting with Windows Internals
- **Modes & Switching Point:** User mode uses private virtual address spaces with restricted access; kernel mode shares OS/hardware access, bridged via APIs/syscalls.
- **Injection API Chain:** `OpenProcess` → `VirtualAllocEx` (`PAGE_EXECUTE_READWRITE`) → `WriteProcessMemory` → `CreateRemoteThread`.
- **DFIR/SOC Triage:** Watch for cross-process handles, RWX allocations, and threads starting in unbacked

## Task 8 Conclusion

### 1. Core Takeaway

* **Why internals persist:** Core Windows subsystems processes, threads, virtual memory, DLL loading, PE structures, and user/kernel mode transitions cannot be swapped out without breaking OS stability.
* **Dual-use reality:** The same APIs and structures that let legitimate software run efficiently (`LoadLibrary`, `VirtualAllocEx`, `CreateRemoteThread`, PE headers) are reused by attackers for evasion, persistence, and injection.
* **Transferable mental model:** Even though exact APIs and file formats differ on Unix/Linux, the underlying concepts carry over:
* Processes & Threads: `fork`/`exec`/`clone` and `pthread` equivalents.
* Virtual Memory & Paging: Private address spaces, `mmap`, copy-on-write, and swap space.
* Shared Libraries: `.so` / `dylib` (`dlopen`/`dlsym`) vs. `.dll` (`LoadLibrary`/`GetProcAddress`).
* Binary Formats: ELF / Mach-O vs. PE/COFF.



### 2. Extra SOC / DFIR & Interview Context

* **What interviewers actually test after "Windows Internals":** Can you connect telemetry across layers? For example: Process Start → Load Image (path/signer) → Thread Create (unbacked start address) → memory allocation/write (RWX) → persistence (Run keys, Userinit, services).
* **Next logical step:** Moving into Abusing Windows Internals (or deeper Sysinternals/ETW/SIEM triage) builds directly on what you just captured in `Logfile.PML` and `inject-poc.exe` (`THM{1Nj3c7_4lL_7H3_7h1NG2}`).

## Windows Internals: Room Summary

* **Processes & Threads:** Tracked PIDs, parent PIDs, integrity levels, and thread creation (`Logfile.PML` in ProcMon; `notepad.exe` PID `5984`, base `0x7ff652ec0000`).
* **Virtual Memory:** Private virtual address spaces, paging, x86 `4 GB` limit (`increaseUserVA`), and ASLR/rebasing awareness.
* **DLLs:** Implicit (IAT) vs. explicit (`LoadLibrary`/`GetProcAddress`); MITRE `T1574.001`, `T1574.002`, `T1055.001`; filtered `Load Image` events in ProcMon (`Showing 53` total events for `notepad.exe`, `ntdll.dll` base `0x7ffd0be20000`, size `0x1ec000`).
* **PE Format:** `MZ` DOS header, DOS stub, COFF/PE headers, optional header/data directories, and sections (`.text`, `.data`, `.rdata`/`.idata`, `.reloc`, `.rsrc`).
* **API & Injection:** User/kernel switching point and classic memory-injection chain (`OpenProcess` → `VirtualAllocEx` → `WriteProcessMemory` → `CreateRemoteThread`); verified PoC execution (`shellcode length: 282`).
* **Conclusion:** Core OS primitives stay constant across releases and map conceptually to Unix/Linux counterparts requiring both red and blue teams to correlate multi-layer telemetry.

```

```
