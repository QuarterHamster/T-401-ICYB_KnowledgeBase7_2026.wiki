# 26th November Topic: Operating System Basics (Lecture 04)


## Short summary:
- The operating system abstracts hardware, allocates resources and isolates applications through its privileged kernel.
- Process scheduling, virtual memory, interrupts and file systems are fundamental OS responsibilities.
- Authentication, authorization, permissions, logging and auditing help enforce and monitor security policy.
- Common vulnerabilities include buffer overflows, race conditions, command injection and privilege escalation; least privilege and defence in depth limit their impact.
- Lab 4 focuses on using File Integrity Monitoring (FIM) to identify simulated malicious processes modifying the file system.

## Terminology/Concepts:

### OS fundamentals:
- [Operating System (OS) and Kernel](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#operating-system-os-and-kernel)
- [Kernel Mode vs. User Mode](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#kernel-mode-vs-user-mode)
- [System Call](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#system-call)
- [Multiplexing and Isolation](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#multiplexing-and-isolation)
- [Process, Context Switch and PCB](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#process-context-switch-and-pcb)
- [Virtual Memory and MMU](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#virtual-memory-and-mmu)
- [Interrupt and ISR](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#interrupt-and-isr)
- [File System](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#file-system)

### OS differences:
- [Linux, macOS and Windows Architecture](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#linux-macos-and-windows-architecture)

### Security:
- [Trusted Computing Base (TCB)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#trusted-computing-base-tcb)
- [Authentication vs. Authorization](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#authentication-vs-authorization)
- [DAC vs. MAC](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#dac-vs-mac)
- [Principle of Least Privilege (OS Context)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#principle-of-least-privilege-os-context)

### Monitoring:
- [System Logs and System Auditing](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#system-logs-and-system-auditing)
- [File Integrity Monitoring (FIM)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#file-integrity-monitoring-fim)

### Vulnerabilities:
- [Buffer Overflow, ASLR and DEP/NX](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#buffer-overflow-aslr-and-depnx)
- [Race Condition and TOCTOU](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#race-condition-and-toctou)
- [Command Injection (OS Context)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#command-injection-os-context)
- [Privilege Escalation and Rootkit](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#privilege-escalation-and-rootkit)
- [Zero-Day and Defence in Depth](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#zero-day-and-defence-in-depth)

### Administration and hardware security:
- [POSIX Permissions and ACL](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#posix-permissions-and-acl)
- [SUID and Administrative Delegation](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#suid-and-administrative-delegation)
- [Cron and Scheduled Jobs](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#cron-and-scheduled-jobs)
- [DMA (Direct Memory Access)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#dma-direct-memory-access)

## Tools:

### System logging:
- [journalctl (Linux/systemd)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C04-OS#journalctl-linuxsystemd)
- [log (macOS)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C04-OS#log-macos)
- [Get-WinEvent (Windows PowerShell)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C04-OS#get-winevent-windows-powershell)

### System auditing:
- [auditctl / ausearch / aureport (Linux)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C04-OS#auditctl--ausearch--aureport-linux)
- [auditpol (Windows)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C04-OS#auditpol-windows)
- [auditreduce / praudit (macOS, legacy BSM)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C04-OS#auditreduce--praudit-macos-legacy-bsm)

### Permissions and administrative delegation:
- [ls / chmod / chown (Unix-like systems)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C04-OS#ls--chmod--chown-unix-like-systems)
- [sudo / passwd (Unix-like systems)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C04-OS#sudo--passwd-unix-like-systems)
- [icacls / Get-Acl (Windows)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C04-OS#icacls--get-acl-windows)

### Processes, services and scheduled jobs:
- [systemctl / ps / top / kill (Linux)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C04-OS#systemctl--ps--top--kill-linux)
- [Get-Process / Get-Service (Windows)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C04-OS#get-process--get-service-windows)
- [crontab / schtasks (Scheduled jobs)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C04-OS#crontab--schtasks-scheduled-jobs)

## Online Resources:
- [systemd — journalctl manual](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/L04-OS#systemd--journalctl-manual)
- [Red Hat — Auditing the system](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/L04-OS#red-hat--auditing-the-system)
- [Apple — Console User Guide](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/L04-OS#apple--console-user-guide)
- [Microsoft Learn — Get-WinEvent](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/L04-OS#microsoft-learn--get-winevent)
- [Microsoft Learn — Kernel DMA Protection](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/L04-OS#microsoft-learn--kernel-dma-protection)

## Further research:
- Why can broadly delegated privileged programs violate least privilege? Consider narrower permissions or read-only log access instead (slide 46).
- How can SUID risks be reduced? Review necessity, ownership, permissions and software updates (46).
- Why can DMA bypass normal CPU-mediated access checks, and how can hardware memory protection reduce that risk? (47).
- Lab 4: understand the difference between detecting a changed file and identifying the process responsible (48).
