# Terminology Glossary

[Back to Lecture 04 — Operating System Basics](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/N04-OS)

## Operating System Basics

### Operating System (OS) and Kernel
- **Definition:** The OS manages hardware and provides services to applications. The kernel is the privileged core.
- **Context/Example:** The kernel schedules CPU time and controls access to memory and devices.
- **Related Concepts:** User space, abstraction, resource management.
- **Source:** Lecture 04, slides 4–6.

### Kernel Mode vs. User Mode
- **Definition:** CPU privilege levels separate unrestricted kernel operations from restricted application execution (Ring 0 vs. Ring 3 on x86).
- **Context/Example:** A forbidden privileged instruction causes a hardware exception handled by the OS. Root is an account privilege, not a CPU mode.
- **Related Concepts:** Isolation, system calls, traps.
- **Source:** Lecture 04, slides 4, 12.

### System Call
- **Definition:** A controlled interface for a program to request a kernel service.
- **Context/Example:** A library function such as `fopen()` can invoke a system call to open a file.
- **Related Concepts:** API, abstraction, kernel mode.
- **Source:** Lecture 04, slides 5.

### Multiplexing and Isolation
- **Definition:** Sharing resources over time or dividing them in space while limiting interference between processes.
- **Context/Example:** Time multiplexing schedules CPU execution; space multiplexing divides RAM or storage.
- **Related Concepts:** Scheduling, resource management.
- **Source:** Lecture 04, slides 6.

### Process, Context Switch and PCB
- **Definition:** A process is a running program; a context switch saves its execution state and restores another process’s state. A Process Control Block (PCB) holds process information.
- **Context/Example:** On one core, switching among processes creates apparent simultaneous execution.
- **Related Concepts:** Registers, program counter, stack pointer.
- **Source:** Lecture 04, slides 8.

### Virtual Memory and MMU
- **Definition:** The Memory Management Unit (MMU), with OS-managed mappings, translates virtual addresses to physical memory and enforces access restrictions.
- **Context/Example:** An invalid or prohibited access may cause a segmentation fault; process address spaces provide isolation.
- **Related Concepts:** RAM, memory pages, address space.
- **Source:** Lecture 04, slides 9.

### Interrupt and ISR
- **Definition:** An interrupt signals an event to the CPU; an Interrupt Service Routine (ISR) handles it.
- **Context/Example:** I/O request → process waits → device signals completion → ISR handles event → process becomes ready.
- **Related Concepts:** I/O, scheduling, waiting/ready states.
- **Source:** Lecture 04, slides 10.

### File System
- **Definition:** An abstraction organizing storage blocks into named files and directories, with associated metadata.
- **Context/Example:** Permissions and timestamps are metadata; journaling helps maintain consistency after a crash.
- **Related Concepts:** Storage, paths, journaling.
- **Source:** Lecture 04, slides 11.

### Linux, macOS and Windows Architecture
- **Definition:** Linux uses a monolithic kernel; macOS uses Darwin/XNU (Mach + BSD); Windows uses objects/handles and the Registry.
- **Source:** Lecture 04, slides 14–15.

### Trusted Computing Base (TCB)
- **Definition:** Hardware, firmware and software mechanisms relied upon to enforce the security policy.
- **Context/Example:** The OS mediates access by subjects (users/processes) to objects (files/devices).
- **Related Concepts:** Complete mediation: check each access; authorization.
- **Source:** Lecture 04, slides 17.

### Authentication vs. Authorization
- **Definition:** Authentication verifies identity; authorization determines which actions that identity may perform.
- **Context/Example:** A username claims an identity; a password or key verifies it. Password verification uses stored hashes rather than plaintext passwords.
- **Related Concepts:** Identification, hashing, UID.
- **Source:** Lecture 04, slides 17–19.

### DAC vs. MAC
- **Definition:** Discretionary Access Control (DAC) lets owners set permissions; Mandatory Access Control (MAC) imposes system policy.
- **Context/Example:** Linux file modes are DAC; SELinux can restrict a service even when ordinary permissions would permit access.
- **Related Concepts:** Access control, ACL, least privilege.
- **Source:** Lecture 04, slides 19.

### Principle of Least Privilege (OS Context)
- **Definition:** Grant only the rights needed to perform a task.
- **Context/Example:** A calculator does not need unrestricted access to system memory or network devices.
- **Related Concepts:** Blast radius, isolation, delegation.
- **Source:** Lecture 04, slides 20.

### System Logs and System Auditing
- **Definition:** Logs record events; auditing captures selected security-relevant actions, including kernel-level events.
- **Context/Example:** Record failed logins or denied file access. Remote log storage reduces reliance on potentially modified local evidence.
- **Related Concepts:** Forensics, journal, audit policy.
- **Source:** Lecture 04, slides 21–28.

### File Integrity Monitoring (FIM)
- **Definition:** Detects changes to monitored files, for example by comparing their hashes with a trusted baseline.
- **Context/Example:** An unexpected change to a critical executable should prompt investigation; correlate with audit records to identify the responsible process.
- **Related Concepts:** Checksums, baseline, auditing.
- **Source:** Lecture 04, slides 25, 48.

### Buffer Overflow, ASLR and DEP/NX
- **Definition:** A buffer overflow writes outside allocated bounds. ASLR randomizes memory layout; DEP/NX restricts execution from data pages.
- **Context/Example:** Unsafe memory writes may corrupt data or control flow. Mitigations reduce exploitability but do not fix the underlying bug.
- **Related Concepts:** Memory safety, stack, C/C++.
- **Source:** Lecture 04, slides 30.

### Race Condition and TOCTOU
- **Definition:** A race condition depends on operation timing; Time-of-Check to Time-of-Use (TOCTOU) is a gap between validation and use.
- **Context/Example:** A resource may change after a permission check. Secure designs avoid relying on stale checks.
- **Related Concepts:** Concurrency, complete mediation.
- **Source:** Lecture 04, slides 31.

### Command Injection (OS Context)
- **Definition:** Untrusted input is interpreted as part of an unintended system command.
- **Context/Example:** Avoid constructing shell commands from raw input; prefer structured APIs and validate inputs.
- **Related Concepts:** Input validation, shell, least privilege.
- **Source:** Lecture 04, slides 32.

### Privilege Escalation and Rootkit
- **Definition:** Privilege escalation obtains wider rights than intended; a rootkit conceals its presence to maintain control.
- **Context/Example:** Overbroad delegation and vulnerable privileged software increase escalation risk; compromised tools may give misleading results.
- **Related Concepts:** Kernel exploits, SUID, trusted evidence.
- **Source:** Lecture 04, slides 33–34.

### Zero-Day and Defence in Depth
- **Definition:** A zero-day is a vulnerability for which defenders may lack an available fix; defence in depth uses overlapping controls.
- **Context/Example:** Access restrictions, firewalls and monitoring can limit damage while awaiting a fix.
- **Related Concepts:** Patch management, isolation.
- **Source:** Lecture 04, slides 35.

### POSIX Permissions and ACL
- **Definition:** POSIX mode bits describe read/write/execute for owner, group and others. Access Control Lists (ACLs) provide more granular rights.
- **Context/Example:** `755` = `rwxr-xr-x` (4 = read, 2 = write, 1 = execute); Windows uses ACLs with inheritance.
- **Related Concepts:** DAC, ownership, chmod.
- **Source:** Lecture 04, slides 37–38.

### SUID and Administrative Delegation
- **Definition:** Set User ID (SUID) can run an executable with the file owner’s effective UID; sudo delegates selected administrative actions.
- **Context/Example:** A privileged password-changing program can update protected records. Excessive delegation or vulnerable privileged programs are security risks.
- **Related Concepts:** Effective UID, root, least privilege.
- **Source:** Lecture 04, slides 39–42.

### Cron and Scheduled Jobs
- **Definition:** Execute tasks on a timetable under a configured account.
- **Context/Example:** System jobs can run as root; their scripts and configuration must be protected from unauthorized changes.
- **Related Concepts:** crontab, systemd timers, Task Scheduler.
- **Source:** Lecture 04, slides 44.

### DMA (Direct Memory Access)
- **Definition:** Allows a device to transfer data to or from memory without the CPU mediating every transfer.
- **Context/Example:** The lecture identifies DMA as a security boundary concern outside normal OS permission checks.
- **Related Concepts:** Hardware isolation, memory protection, Thunderbolt.
- **Source:** Lecture 04, slides 47.
