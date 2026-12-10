# Lecture Notes

**26 November 2026: Operating System Basics** — T-401-ICYB, Lecture 04.

## Short summary: (SHORT 3-6 lines)
- The operating system abstracts hardware, allocates resources and isolates applications through its privileged kernel.
- Process scheduling, virtual memory, interrupts and file systems are fundamental OS responsibilities.
- Authentication, authorization, permissions, logging and auditing help enforce and monitor security policy.
- Common vulnerabilities include buffer overflows, race conditions, command injection and privilege escalation; least privilege and defence in depth limit their impact.
- Lab 4 focuses on using File Integrity Monitoring (FIM) to identify simulated malicious processes modifying the file system.

## Terminology/Concepts:
- **OS fundamentals:** kernel/user mode, system calls, context switching, virtual memory and interrupts (slides 4–12).
- **OS differences:** Linux uses a monolithic kernel; macOS uses Darwin/XNU (Mach + BSD); Windows uses objects/handles and the Registry (14–15).
- **Security:** TCB, authentication vs. authorization, DAC vs. MAC, least privilege and complete mediation (17–20).
- **Monitoring:** system logs record events; auditing records security-relevant actions; FIM detects file changes (21–28).
- **Vulnerabilities:** buffer overflow, TOCTOU, command injection, privilege escalation, rootkits and zero-days (30–35).
- **Administration:** POSIX permissions, ACLs, SUID, sudo delegation and scheduled jobs (37–44).

## Tools:
- **Linux:** `journalctl`, `auditctl`, `ausearch`, `ls`, `chmod`, `sudo`, `systemctl`, `ps`, `crontab`.
- **macOS:** `log`, `auditreduce`, `praudit`, `ls`, `chmod`, `ps`.
- **Windows:** `Get-WinEvent`, `auditpol`, `icacls`, `Get-Process`, `schtasks`.
- See the **Tools & Commands Compendium** below for syntax and flags.

## Further research:
- Why can broadly delegated privileged programs violate least privilege? Consider narrower permissions or read-only log access instead (slide 46).
- How can SUID risks be reduced? Review necessity, ownership, permissions and software updates (46).
- Why can DMA bypass normal CPU-mediated access checks, and how can hardware memory protection reduce that risk? (47).
- Lab 4: understand the difference between detecting a changed file and identifying the process responsible (48).

---

# Terminology Glossary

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

### Principle of Least Privilege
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

### Command Injection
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

---

# Tools & Commands Compendium

Commands from lecture slides 22–28 and 37–44. Use administrative commands only on systems you manage. Names, availability and log access vary by OS/version.

## journalctl (Linux/systemd)
Read the binary systemd journal. Example: `journalctl -u ssh --since "1 hour ago" -p err`.
- `-u` selects a service; `--since` selects the starting time; `-p err` includes errors and more severe messages.
- `-b` current boot; `-b -1` previous boot; `-k` kernel messages; `-f` live follow; `-g PATTERN` filter.
- Plain-text logs under `/var/log/` can instead be inspected with `less` and `grep`.

## log (macOS)
Read the unified log: `log show --last 1h`.
- `--predicate 'process == "sshd"'` filters by process; `--info` / `--debug` include additional levels.
- `log stream` follows live events; `log collect` collects a log archive for incident review.
- Text logs may also exist in `/var/log/` and `~/Library/Logs/`.

## Get-WinEvent (Windows PowerShell)
Query Windows event logs (binary `.evtx`); Event Viewer is the GUI.
- `Get-WinEvent -FilterHashtable @{LogName='System'; Level=2; StartTime=(Get-Date).AddHours(-1)}`
- `Level=1` critical, `2` error, `3` warning; `-MaxEvents 50` limits results.
- `wevtutil` is another Windows event-log management utility.

## auditctl / ausearch / aureport (Linux)
Configure audit monitoring and read its records. Example: `sudo auditctl -w /etc/shadow -p wa -k pw-change` (lecture syntax).
- `-w` watches a path; `-p wa` selects writes and attribute changes; `-k` adds a search label.
- `ausearch -k pw-change` searches matching audit records; `aureport` summarizes events.
- Audit logs normally reside at `/var/log/audit/audit.log`; audit configuration requires appropriate privileges.

## auditpol (Windows)
Manage audit policy; `secpol.msc` provides a GUI.
- `auditpol /set /subcategory:"Logon" /success:enable /failure:enable` records both outcomes.
- Inspect events with Event Viewer or `Get-WinEvent`.

## auditreduce / praudit (macOS, legacy BSM)
Filter and print binary audit records on systems with BSM available.
- `auditreduce -d 20261126 -c lo | praudit -l` filters login-class events by date and prints them line by line.
- `sudo audit -s` reloads audit configuration; `/etc/security/audit_control` is the lecture's configuration path.
- Version caveat: confirm local availability; do not assume legacy BSM is enabled on modern macOS.

## ls / chmod / chown (Unix-like systems)
Inspect permissions, change mode bits and manage ownership.
- `ls -l file` displays mode and owner; `chmod 755 file` grants owner rwx, group/others r-x.
- `chown user file` changes ownership (requires appropriate privileges).
- Linux: `getfacl file` reads ACLs; `setfacl` manages ACLs; a `+` in `ls -l` may indicate extra access controls.

## sudo / passwd (Unix-like systems)
Run authorized administrative commands and change passwords.
- `sudo -l` lists the current user's delegated permissions; `sudo command` executes a permitted command.
- `passwd` changes the current user's password; use narrow administrative grants rather than unnecessary root access.

## icacls / Get-Acl (Windows)
Inspect and manage ACLs: `icacls file` or `Get-Acl file`.
- `icacls /grant` and `Set-Acl` manage permissions; `takeown /f file` takes ownership when authorized.
- `Start-Process -Verb RunAs` requests elevation; `Set-LocalUser` manages local accounts.

## systemctl / ps / top / kill (Linux)
Manage services and inspect processes.
- `systemctl start service` / `systemctl stop service`; `systemctl status service` inspects status.
- `ps aux` lists processes; `top` / `htop` monitor resource usage live.
- `kill PID` requests termination; `kill -9 PID` forces termination and should be a last resort.

## Get-Process / Get-Service (Windows)
Manage Windows processes and services through PowerShell.
- `Get-Process` lists processes; `Get-Process | Sort-Object CPU` sorts by CPU time.
- `Get-Service`, `Start-Service`, `Stop-Service` manage services; `Stop-Process -Id PID` terminates a process.

## crontab / schtasks (Scheduled jobs)
Inspect or manage jobs that run automatically.
- `crontab -l` lists your jobs; `crontab -e` edits them. System jobs may be configured in `/etc/crontab` or `/etc/cron.d/`.
- Fields: minute, hour, day of month, month, weekday; system crontabs also contain a user field.
- `30 3 * * *` means every day at 03:30. Windows uses Task Scheduler (`schtasks`); systemd uses timer units.

---

# Online Resources

Supplementary official documentation (added for this library, not claimed to be assigned lecture readings).

## systemd — journalctl manual
- **URL:** https://www.freedesktop.org/software/systemd/man/latest/journalctl
- **Brief Description:** Reference for viewing and filtering the systemd journal.
- **Relevance to the Course:** Linux system logging and troubleshooting (slide 22).
- **Keywords/Tags:** `Linux`, `journalctl`, `Logging`

## Red Hat — Auditing the system
- **URL:** https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/security_hardening/auditing-the-system_security-hardening
- **Brief Description:** Guide to the Linux Audit system and audit records.
- **Relevance to the Course:** Kernel auditing, file-change investigation and Lab 4 (25, 27, 48).
- **Keywords/Tags:** `auditctl`, `Audit`, `Linux`

## Apple — Console User Guide
- **URL:** https://support.apple.com/guide/console/welcome/mac
- **Brief Description:** Official guide to inspecting macOS log messages.
- **Relevance to the Course:** macOS unified logging and incident investigation (23).
- **Keywords/Tags:** `macOS`, `Console`, `Logs`

## Microsoft Learn — Get-WinEvent
- **URL:** https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent
- **Brief Description:** PowerShell documentation for retrieving Windows events.
- **Relevance to the Course:** Windows event-log filtering and auditing (24, 26).
- **Keywords/Tags:** `Windows`, `PowerShell`, `EventLog`

## Microsoft Learn — Kernel DMA Protection
- **URL:** https://learn.microsoft.com/windows/security/hardware-security/kernel-dma-protection-for-thunderbolt
- **Brief Description:** Overview of hardware-assisted protection against unauthorized peripheral memory access.
- **Relevance to the Course:** Further study of DMA security (47).
- **Keywords/Tags:** `DMA`, `Hardware Security`, `Memory Protection`
