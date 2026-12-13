### Attack Surface 

- **Definition:** The collection of points through which an attacker could attempt to compromise a system.
- **Context/Example:** A web server's attack surface may include exposed ports, login interfaces, APIs and installed software.
- **Related Concepts:** Vulnerability, Exploit.
- **Source:** Lecture 01: Introduction to Cyber Security.
## Virtualization

### Hypervisor
- **Definition:** The software layer that creates, runs, and manages virtual machines.
- **Context/Example:** VMware
- **Related Concepts:** Virtual Machine, Host Machine, Guest Machine, Type 1 Hypervisor, Type 2 Hypervisor.
- **Source:** Lecture 2 slides

### Host machine
- **Definition:** The physical machine the hypervisor runs on.
- **Context/Example:** your own computer running VMware
- **Related Concepts:** Virtual Machine, Guest Machine, Hypervisor
- **Source:** Lecture 2 slides

### Guest machine
- **Definition:** An isolated computer system running on the host.
- **Context/Example:** If a Linux server runs inside a virtual machine on a Windows host, the Linux virtual machine is the guest machine.
- **Related Concepts:** Virtual Machine, Host Machine, Hypervisor
- **Source:** Lecture 2 slides

### Orchestration
- **Definition:** Automates deploying, scaling and networking containers.
- **Context/Example:** Kubernetes automatically deploys containers, distributes workloads, restarts failed containers, and manages application scaling.
- **Related Concepts:** Containers
- **Source:** Lecture 2 slides

### Type 1 Hypervisor (Bare-Metal Hypervisor)
- **Definition:** Hypervisor that runs directly on the host hardware, without an underlying operating system
- **Context/Example:** VMware uses Type 1 Hypervisors
- **Related Concepts:** Hypervisor, Type 2 Hypervisor, Virtual Machine
- **Source:** Lecture 2 slides


### Type 2 Hypervisor (Hosted Hypervisor)
- **Definition:** Hypervisor that runs as an application on top of a conventional host operating system.
- **Context/Example:** Oracle VirtualBox uses Type 2 Hypervisor (Hosted Hypervisor)
- **Related Concepts:** Hypervisor, Type 1 Hypervisor, Virtual Machine
- **Source:** Lecture 2 slides

### Full Virtualization
- **Definition:** Hypervisor fully simulates hardware, guest OS runs unmodified
- **Context/Example:** A user can install and run Windows inside a virtual machine without modifying the Windows operating system
- **Related Concepts:** Hypervisor, Virtual Machine, Hardware-Assisted Virtualization, Emulation
- **Source:** Lecture 2 slides

### Hardware-Assisted Virtualization
- **Definition:** Leverages special CPU instructions (Intel VT-x, AMD-V) to accelerate virtualization
- **Context/Example:** Intel VT-x and AMD-V allow a computer's processor to support virtual machines more efficiently
- **Related Concepts:** Full Virtualization, Hypervisor, Virtual Machine
- **Source:** Lecture 2 slides


### Paravirtualization
- **Definition:** Guest OS is modified/aware it is virtualized, communicates directly with hypervisor.
- **Context/Example:** A virtual machine uses paravirtualized drivers to communicate more efficiently with virtual storage and network devices.
- **Related Concepts:** Full Virtualization, Hypervisor
- **Source:** Lecture 2 slides


### OS-Level Virtualization
- **Definition:** Shares the host OS kernel but isolates applications in ”containers.”
- **Context/Example:** Docker containers allow different applications to run in isolated environments while sharing the host operating system's kernel.
- **Related Concepts:** Containers
- **Source:** Lecture 2 slides

### Emulation
- **Definition:** Simulates an entire hardware platform, often for different CPU architectures.
- **Context/Example:** An emulator allows someone to run software designed for an older gaming console on a modern computer.
- **Related Concepts:** Full Virtualization
- **Source:** Lecture 2 slides

### Container Escape
- **Definition:** out of the guest, onto the host.
- **Context/Example:** A malicious application exploits a vulnerability in the container runtime to access files or resources on the host machine.
- **Related Concepts:** Host machine, Guest machine
- **Source:** Lecture 2 slides

### Resource Exhaustion
- **Definition:** One guest consuming all resources, that should be shared.
- **Context/Example:** A container uses all available memory on a server, causing other applications to slow down or crash.
- **Related Concepts:** Guest machine
- **Source:** Lecture 2 slides

### Containers
- **Definition:** One kernel is shared, so a kernel exploit crosses every container; the orchestrator is a high-value target.
- **Context/Example:** A developer uses Docker to package a web application so it can run consistently across different environments.
- **Related Concepts:** orchestrator, OS-Level Virtualization
- **Source:** Lecture 2 slides

### Patch Management
- **Definition:** Keep hypervisors, hosts, guests, and containers up-to-date.
- **Context/Example:** An administrator regularly installs security updates on the host operating system, hypervisor, virtual machines, and container software.
- **Related Concepts:** Hypervisor, Host machine, Guest machine, Containers Virtual machine
- **Source:** Lecture 2 slides

### Network Segmentation
- **Definition:** Isolate management networks, guest networks, and host networks.
- **Context/Example:** A company separates its production servers, employee computers, and guest Wi-Fi networks so that a security incident in one section does not easily spread to another.
- **Related Concepts:** Host machine, Guest machine
- **Source:** Lecture 2 slides


### Secure Image
- **Definition:** Scan for vulnerabilities, use trusted sources.
- **Context/Example:** A company creates a container image using an updated operating system, removes unnecessary packages, and scans it for known vulnerabilities before deployment.
- **Related Concepts:** Hypervisor, Containers
- **Source:** Lecture 2 slides

### Monitoring & Logging
- **Definition:** Detect unusual activity, VM escapes, or resource abuse.
- **Context/Example:** An administrator monitors CPU and memory usage while reviewing system logs to identify repeated failed login attempts or suspicious container activity.
- **Related Concepts:** Containers
- **Source:** Lecture 2 slides

## Command line and shell scripting

### Command Line Interface (CLI)

- **Definition:** A text-based interface that allows users to interact with a computer by entering commands instead of using graphical elements such as buttons, icons and menus. The CLI allows users to execute programs, manage files, configure systems and automate tasks. It is particularly useful in cybersecurity because it provides efficient access to system administration and security tools.
- **Context/Example:** A cybersecurity professional can use the CLI to analyze log files, inspect network connections or remotely access a server through SSH. Unlike a Graphical User Interface (GUI), a CLI does not require a graphical environment, making it especially useful when working with remote servers.
- **Related Concepts:** Shell, GUI, Automation.
- **Source:** Lecture 03: Command Line Interface.

### Shell

- **Definition:** A program that acts as an interpreter between the user and the operating system. It receives commands, interprets them and executes the appropriate programs or operations. A shell also provides features such as variables, loops, functions, pipes and command history. A terminal provides the interface through which users interact with the shell.
- **Context/Example:** When a user enters ls into a Bash shell, the shell interprets the command and executes the corresponding program, which lists files and directories. Bash and Zsh primarily work with text streams, whereas PowerShell pipelines work with structured .NET objects.
- **Related Concepts:** CLI, Shell Scripting, Interpreter.
- **Source:** Lecture 03: Command Line Interface.

### Pipe

- **Definition:** A mechanism represented by the | symbol that connects the standard output (stdout) of one command to the standard input (stdin) of another. Pipes allow multiple commands to work together by passing data directly between them without requiring intermediate files.
- **Context/Example:** Using cat file.txt | grep "Error" causes cat to read the contents of the file and pass them directly to grep. The grep command then searches the received text and displays only the lines containing "Error". Multiple pipes can be combined to create a pipeline that performs increasingly complex data processing.
- **Related Concepts:** Standard Input, Standard Output, Redirection, Unix Philosophy.
- **Source:** Lecture 03: Command Line Interface.

### Redirection

- **Definition:** A mechanism that controls where a command receives its input and sends its output. By default, standard input typically comes from the keyboard, while standard output and standard error are displayed in the terminal. Redirection allows these streams to be redirected to or from files or other destinations.
- **Context/Example:** Using ls > output.txt saves the list of files and directories to output.txt instead of displaying it in the terminal. The > operator overwrites existing content, >> appends content, < reads input from a file and 2> redirects error messages. Unlike a pipe, which connects commands, file redirection connects a command's input or output to a file.
- **Related Concepts:** Pipe, Standard Input (stdin), Standard Output (stdout), Standard Error (stderr).
- **Source:** Lecture 03: Command Line Interface.

### Regular Expression (Regex)

- **Definition:** A sequence of characters and special symbols that defines a pattern used to search, match, extract or manipulate text. Regular expressions allow users to search for patterns rather than exact strings, making them particularly useful when processing large amounts of data, validating input or analyzing system logs.
- **Context/Example:** Using grep -E '[0-9]+' file.txt searches for lines containing one or more consecutive digits. The expression [0-9] matches any digit between 0 and 9, while + specifies one or more occurrences of the preceding element. Regular expressions can also be used to identify patterns such as IP addresses, email addresses and timestamps in log files.
- **Related Concepts:** Pattern Matching, Globbing, Text Processing.
- **Source:** Lecture 03: Command Line Interface.

### Globbing

- **Definition:** The process of using wildcard patterns that the shell expands into matching file or directory names before a command is executed. Common wildcard symbols include *, which matches zero or more characters, and ?, which matches exactly one character. Unlike regular expressions, globbing is primarily used to match filenames rather than text within files.
- **Context/Example:** Using ls *.txt lists files and directories whose names end in .txt. The shell expands the wildcard into matching names before passing them as arguments to ls. Globbing can introduce security vulnerabilities if specially crafted filenames are interpreted as command options, which is known as wildcard injection.
- **Related Concepts:** Wildcards, Shell Expansion, Regular Expressions, Wildcard Injection.
- **Source:** Lecture 03: Command Line Interface.

### Text Processing

- **Definition:** The process of searching, filtering, extracting, modifying, sorting and organizing textual data. Command-line utilities allow users to process large amounts of information automatically rather than manually examining individual files. Text processing is particularly important in cybersecurity when analyzing system logs, security reports and configuration files.
- **Context/Example:** During the Lab 3 scavenger hunt assingment, text-processing utilities were used to distinguish legitimate flags from decoy flags. Tools such as grep were used to find matching text, cut to extract specific fields, sed to modify text, awk to process columns and sort and uniq to organize data and identify repeated entries.
- **Related Concepts:** Wildcards, Shell Expansion, Regular Expressions, Wildcard Injection.
- **Source:** Lecture 03: Command Line Interface.

### Shell scripting

- **Definition:** The process of writing a collection of shell commands and programming structures into a script file to automate tasks. Shell scripts can contain variables, loops, functions and conditional statements, allowing users to perform complex or repetitive operations without manually entering each command. Scripts also make tasks repeatable and reduce the likelihood of human error.
- **Context/Example:** During the Lab 3 scavenger hunt, the commands used to retrieve hidden flags could be collected into a Bash script. Instead of manually repeating every command, a user can execute the script to perform the operations again. In cybersecurity, shell scripts can also automate log analysis, system monitoring and file integrity checks.
- **Related Concepts:** Automation, Shell, Loops, Functions.
- **Source:** Lecture 03: Command Line Interface.

### Command substitution

- **Definition:** A shell mechanism that executes a command and replaces the command expression with its standard output. In Bash, command substitution is commonly performed using the $(command) syntax. This allows the result of one command to be stored in a variable or used as an argument in another command.
- **Context/Example:** Using now=$(date) executes the date command and stores its textual output in the variable now. The stored value can then be accessed using echo "$now". Command substitution was also useful during Lab 3 because calculated hash values could be passed directly into commands used to locate files.
- **Related Concepts:** Shell Expansion, Variables, Shell Scripting.
- **Source:** Lecture 03: Command Line Interface.

### Exit status

- **Definition:** A numerical value returned by a program when it finishes executing, indicating the outcome of its execution. An exit status of 0 conventionally indicates success, while a non-zero value indicates failure or another program-specific outcome. The shell can use these values to determine whether subsequent commands should execute.
- **Context/Example:** After executing a command, echo $? displays its exit status. If a command successfully completes, it will generally return 0. The && operator executes the next command only if the preceding command succeeds, while the || operator executes the next command only if the preceding command returns a non-zero exit status.
- **Related Concepts:** Error Handling, Conditional Execution, Shell Scripting.
- **Source:** Lecture 03: Command Line Interface.

### Unix philosophy

- **Definition:** A software design philosophy that emphasizes developing small, specialized programs that perform individual tasks effectively and can be combined to solve more complex problems. Instead of developing one large program containing every possible feature, the Unix philosophy encourages simplicity, modularity, reusable tools and compatibility between programs.
- **Context/Example:** A user can combine the commands grep, sort and uniq through pipes to filter log entries, organize them and remove or count duplicates. Each program performs a specific task, but together they create a more powerful data-processing pipeline. Lab 3 demonstrated this philosophy by requiring students to combine multiple specialized tools to retrieve hidden flags.
- **Related Concepts:** Modularity, Pipes, Automation.
- **Source:** Lecture 03: Command Line Interface.

### JSON (JavaScript Object Notation)

- **Definition:** A lightweight, text-based data format used to store and exchange structured information between applications and computer systems. JSON represents data using objects containing key-value pairs, arrays and values such as strings, numbers and Boolean values. Its structured format makes it both human-readable and relatively easy for programs to process.
- **Context/Example:** A JSON object might contain information such as a username, user ID and account status. Using the command-line utility jq, a user can filter JSON objects based on specific properties rather than manually searching through the entire file. During the Lab 3 scavenger hunt, JSON filtering was used to extract legitimate flags from structured data containing numerous decoys.
- **Related Concepts:** Structured Data, Data Parsing, Text Processing.
- **Source:** Lecture 03: Command Line Interface.

### Log Analysis

- **Definition:** The process of examining and interpreting records generated by operating systems, applications, network devices and other services. Logs contain information about events such as authentication attempts, errors, network connections and system activity. Log analysis is particularly important in cybersecurity because it allows security professionals to identify suspicious behaviour, investigate incidents and monitor the security of a system.
- **Context/Example:** A security analyst examining authentication logs may discover hundreds of failed login attempts originating from the same IP address within a short period of time. This could be the case if a brute force attack happened . During the Lab 3 scavenger hunt, tools such as grep, awk, sort and uniq were used to filter, organise and analyse log entries to identify legitimate flags.
- **Related Concepts:** Text Processing, Audit Logs, Threat Hunting, Intrusion Detection, SIEM.
- **Source:** Lecture 03: Command Line Interface.

## Uncategorized terms from lecture 3 (Can move to appropriate categories later)

### Command Injection

- **Definition:** A security vulnerability that occurs when an application incorporates untrusted input into an operating system command without properly separating data from executable instructions. This can cause user-supplied input to be interpreted as part of a command rather than ordinary data. An attacker may consequently manipulate the intended operation or execute unintended commands with the privileges of the vulnerable application.
- **Context/Example:** A web application allows users to enter a hostname that the application passes to a network diagnostic command. If the application constructs a shell command directly from the user's input, an attacker may be able to manipulate its behaviour. Command injection can be prevented by avoiding unnecessary shell execution, separating command arguments from executable instructions and validating user input.
- **Related Concepts:** Input Validation, Code Injection, Shell, Remote Code Execution (RCE), Trust Boundary.
- **Source:** Lecture 03: Command Line Interface.

### Wildcard Injection

- **Definition:** A security vulnerability that occurs when shell wildcard expansion introduces attacker-controlled filenames into a command, and those filenames are interpreted as command-line options rather than ordinary file arguments. This vulnerability is particularly dangerous when administrators or privileged scripts run commands in directories untrusted users can modify.
- **Context/Example:** An administrator uses the wildcard * to perform an operation on multiple files within a directory. If one of the filenames begins with a hyphen, the receiving program may interpret the filename as a command-line option, potentially changing the intended behaviour of the command. Using explicit file paths or the -- end-of-options marker, where supported, can help prevent wildcard injection.
- **Related Concepts:** Globbing, Wildcards, Shell Expansion, Command-Line Arguments, Privilege Escalation.
- **Source:** Lecture 03: Command Line Interface.

### PATH Hijacking

- **Definition:** A security vulnerability that occurs when an attacker manipulates the mechanism used by a shell to locate executable programs. The PATH environment variable contains an ordered collection of directories that the shell searches when a command is entered without its full path. If an untrusted directory is searched before a trusted system directory, an unintended executable may be selected instead of the legitimate program.
- **Context/Example:** An administrator executes a command without specifying its absolute path. If the command search path includes an untrusted directory containing another executable with the same name, the shell may execute the unintended program. This could result in unauthorised operations being performed with the administrator's privileges. Using trusted absolute paths and securely configured environment variables reduces this risk.
- **Related Concepts:** Environment Variables, Absolute Path, Relative Path, Shell, Privilege Escalation.
- **Source:** Lecture 03: Command Line Interface.

### Shell History Leak

- **Definition:** An information disclosure vulnerability that occurs when sensitive information entered into a shell is recorded in its command history. Many shells maintain a history of previously executed commands to allow users to retrieve and reuse them. If these commands contain passwords, authentication tokens or other confidential information, the history may unintentionally expose sensitive data.
- **Context/Example:** A system administrator enters a command containing a database password directly into the terminal. Bash may record the entire command in its history file, commonly .bash_history. Anyone who subsequently gains access to that file could potentially recover the password. Sensitive credentials should instead be supplied through secure input prompts or appropriate secret-management mechanisms.
- **Related Concepts:** Information Disclosure, Credentials, Shell History, Operational Security (OPSEC), Sensitive Data.
- **Source:** Lecture 03: Command Line Interface.

### Insecure File Permissions

- **Definition:** A security misconfiguration that occurs when files or directories grant users, groups or processes more permissions than they require. In Unix-like operating systems, file permissions determine who is allowed to read, write or execute a file. Incorrectly configured permissions may expose confidential information, allow unauthorised modifications or create opportunities for privilege escalation.
- **Context/Example:** A configuration file containing database credentials is configured so that every user on the system can read it. An unauthorised user could obtain the credentials and potentially gain access to the database. Similarly, allowing ordinary users to modify a script executed by an administrator could compromise system security. File permissions should therefore be restricted according to the principle of least privilege.
- **Related Concepts:** File Ownership, Access Control, Read/Write/Execute Permissions, Chmod, Privilege Escalation, Principle of Least Privilege.
- **Source:** Lecture 03: Command Line Interface.

### Principle of Least Privilege (PoLP)

- **Definition:** A fundamental cybersecurity principle stating that users, applications and processes should only be granted the minimum permissions, privileges and resources necessary to perform their intended tasks. The principle reduces the attack surface and limits the potential damage caused by compromised accounts, vulnerable applications, malicious activities and accidental mistakes.
- **Context/Example:** A system administrator uses a standard user account for everyday activities instead of continuously operating as the root user. When administrative privileges are required, the administrator temporarily obtains the necessary permissions using sudo. Similarly, an application that only needs to read information from a database should not be granted permission to modify or delete its contents.
- **Related Concepts:** Access Control, Privilege Escalation, Root User, Sudo, Defence in Depth, Insecure File Permissions.
- **Source:** Lecture 03: Command Line Interface.

### Obfuscation

- **Definition:** The deliberate process of transforming code, commands or information into a form that is more difficult for humans or automated analysis tools to understand while preserving its intended functionality. Although obfuscation can have legitimate purposes, attackers frequently use it to conceal malicious code, hide suspicious behaviour and make security analysis more difficult.
- **Context/Example:** A malicious PowerShell command may be represented using Base64 encoding, making its original instructions less immediately recognisable to a security analyst. Simple security scanners that only search for particular text patterns may fail to recognise the underlying instructions. However, Base64 is an encoding mechanism rather than encryption and does not provide confidentiality.
- **Related Concepts:** Encoding, Base64, Malware, Detection Evasion, Static Analysis, Rootkit.
- **Source:** Lecture 03: Command Line Interface.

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

## Cryptography
- **Definition:** The practice and study of techniques for secure communication in the presence of adversarial behavior.

### Hashing

- **Definition:** The process of applying a hash function to input data to produce a value known as a hash or digest. Cryptographic hash functions produce fixed-length outputs regardless of the size of the input. The same input always produces the same hash when using the same hash function, while even a small modification to the input will typically produce a significantly different output. Unlike encryption, cryptographic hashing is designed to be a one-way process.
- **Context/Example:** A system administrator can calculate and store the hash of an important configuration file. If the file is later modified, its newly calculated hash will almost certainly differ from the original hash, indicating that the integrity of the file has changed.
- **Related Concepts:** SHA-256, Data Integrity, Cryptography, Hash Collision, One-Way Function.
- **Source:** Lab 3: Command Line Utilities; Lecture 05: Cryptography.

### SHA-256

- **Definition:** Secure Hash Algorithm 256-bit (SHA-256) is a cryptographic hash function belonging to the SHA-2 family. It converts input data of any supported size into a fixed-length hash value consisting of 256 bits, commonly represented using 64 hexadecimal characters. SHA-256 is designed to make recovering the original input from its hash or finding two different inputs with the same hash computationally infeasible.
- **Context/Example:** Using sha256sum file.txt calculates the SHA-256 hash of a file. The resulting hash can be compared against a previously calculated or trusted hash to determine whether the file has been modified.
- **Related Concepts:** Hashing, SHA-2, Data Integrity, Collision Resistance, Cryptography.
- **Source:** Lecture 05: Cryptography.


### Chain of Trust
- **Definition:** A chain of trust is established by validating each component of hardware and software from the end entity up to the root certificate. It is intended to ensure that only trusted software and hardware can be used while still retaining flexibility. 
### Encryption
- **Definition:** The process of transforming information in a way that, ideally, only authorized parties can decode. This process converts the original representation of the information, known as plaintext, into an alternative form known as ciphertext. Encryption does not itself prevent interference but denies the intelligible content to a would-be interceptor.
- **Context/Example:** 
- **Related Concepts:**
  - **Symmetric encryption**: The encryption and decryption keys are the same
  - **Asymmetric encryption**: The encryption key is published for anyone to use and encrypt messages. However, only the receiving party has access to the decryption key that enables messages to be read.
- **Source:** 
  - Lecture 05: Cryptography.
### Random Number Generator
- **Definition:** A device or algorithm that generates a sequence of numbers that appear random.
- **Context/Example:** 
- **Related Concepts:** 
  - **Pseudo Random Number Generator (PRNG)**: A deterministic algorithm that generates a sequence of numbers that appear random.
  - **Cryptographically Secure Pseudo Random Number Generator (CSPRNG)**: A PRNG that is designed to be unpredictable and secure. Uses external entropy sources to enhance unpredictability.
- **Source:** 
    - Lecture 05: Cryptography.
### Rootkit
- **Definition:** 
    Malware that operates with high privileges (root / kernel mode)
    Typically used to conceal the malware from the user (hiding it from logs and system utilities task manager / ps)
    Can also be used to provide persistence beyond the capabilities of anything else.
    Can sit with elevated privileges in user mode, in kernel mode, on hypervisors  or even on firmware.
    A rootkit sitting on firmware can persist beyond a full fresh operating system install requiring specialized software to detect and remove.

- **Context/Example:** 
    Stuxnet (Used kernel drivers signed with stolen keys)
    Pegasus (Sat outside the IOS / android sandbox disabling security measures)

- **Related Concepts:** 

- **Source:** 

## Networks

**Definition:** Computer networks are interconnected devices that communicate and exchange information using established protocols. Network security focuses on protecting these communications, devices and resources against unauthorized access, manipulation and disruption.

### Terminology

| Term | Definition | Context/Example | Related Concepts | Source |
|---|---|---|---|---|
| <a name="bgp"></a>**BGP (Border Gateway Protocol)** | A routing protocol used to exchange routing information between autonomous systems. | Internet service providers announce reachable IP address ranges. | Routing, Autonomous Systems, RPKI, BGP Hijacking | [RFC 4271](https://www.rfc-editor.org/rfc/rfc4271) |
| <a name="bgp-hijacking"></a>**BGP Hijacking** | An unauthorized routing announcement that can redirect Internet traffic. | Traffic intended for a legitimate organization may be redirected through another network. | BGP, RPKI, Routing | [RFC 4272](https://www.rfc-editor.org/rfc/rfc4272) |
| <a name="cgnat"></a>**CGNAT (Carrier-Grade Network Address Translation)** | NAT performed by an Internet service provider to share public IPv4 addresses among multiple customers. | Multiple households may share the same public IPv4 address. | NAT, IPv4, Routing | [RFC 6888](https://www.rfc-editor.org/rfc/rfc6888) |
| <a name="cidr"></a>**CIDR (Classless Inter-Domain Routing)** | A method of representing IP address ranges using network prefixes. | A `/24` IPv4 network contains 256 addresses. | IP, IPv4, Subnetting, Routing | [RFC 4632](https://www.rfc-editor.org/rfc/rfc4632) |
| <a name="dhcp"></a>**DHCP (Dynamic Host Configuration Protocol)** | Automatically assigns IP addresses and other network settings to devices. | A laptop receives an IP address, default gateway and DNS configuration when joining a network. | IP, DNS, Rogue DHCP | [RFC 2131](https://www.rfc-editor.org/rfc/rfc2131) |
| <a name="dkim"></a>**DKIM (DomainKeys Identified Mail)** | An email authentication mechanism that uses digital signatures to verify signed message content and the signing domain. | A receiving server verifies an email signature using a public key published in DNS. | SMTP, DNS, SPF, DMARC | [RFC 6376](https://www.rfc-editor.org/rfc/rfc6376) |
| <a name="dmarc"></a>**DMARC (Domain-based Message Authentication, Reporting and Conformance)** | An email authentication policy that uses SPF and DKIM alignment to help prevent domain impersonation. | A domain owner publishes a policy for handling messages that fail DMARC validation. | SPF, DKIM, DNS, SMTP | [RFC 7489](https://www.rfc-editor.org/rfc/rfc7489) |
| <a name="dns"></a>**DNS (Domain Name System)** | A distributed naming system that resolves domain names into network information. | A browser uses DNS to determine the IP address associated with a website. | IP, DNSSEC, DNS Cache Poisoning | [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034) |
| <a name="dns-cache-poisoning"></a>**DNS Cache Poisoning** | An attack that inserts false DNS information into a resolver's cache. | A legitimate domain name may resolve to an unintended server. | DNS, DNSSEC, IP Spoofing | [RFC 5452](https://www.rfc-editor.org/rfc/rfc5452) |
| <a name="dnssec"></a>**DNSSEC (Domain Name System Security Extensions)** | Uses digital signatures to verify the authenticity and integrity of DNS information. | A validating resolver can detect forged DNS records. DNSSEC does not encrypt DNS queries. | DNS, Digital Signatures, Data Integrity | [RFC 4033](https://www.rfc-editor.org/rfc/rfc4033) |
| <a name="firewall"></a>**Firewall** | A security mechanism that controls network traffic according to predefined rules. | A firewall blocks unauthorized incoming connections while allowing legitimate traffic. | Access Control, TCP, UDP | [NIST SP 800-41 Rev. 1](https://csrc.nist.gov/pubs/sp/800/41/r1/final) |
| <a name="ftp"></a>**FTP (File Transfer Protocol)** | A protocol used to transfer files between networked devices. Traditional FTP is not encrypted by default. | FTP was one of the services investigated during Lab 7. | SFTP, SSH, Authentication | [RFC 959](https://www.rfc-editor.org/rfc/rfc959) |
| <a name="hsts"></a>**HSTS (HTTP Strict Transport Security)** | A web security mechanism that instructs browsers to communicate with a website using HTTPS. | A browser upgrades HTTP requests to HTTPS for a known HSTS host. | HTTP, HTTPS, TLS, MITM | [RFC 6797](https://www.rfc-editor.org/rfc/rfc6797) |
| <a name="http"></a><a name="http-and-https"></a>**HTTP (Hypertext Transfer Protocol)** | An application-layer protocol used to exchange information between clients and servers. | A browser sends an HTTP request to retrieve a web page. | HTTPS, TLS, Web Servers | [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) |
| <a name="https"></a>**HTTPS (Hypertext Transfer Protocol Secure)** | HTTP communication protected using TLS. | HTTPS protects credentials and other sensitive information exchanged with a website. | HTTP, TLS, Encryption, Digital Certificates | [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) |
| <a name="imap"></a>**IMAP (Internet Message Access Protocol)** | A protocol used to access and manage email stored on a mail server. | A user synchronizes email across multiple devices. | SMTP, POP3, TLS | [RFC 9051](https://www.rfc-editor.org/rfc/rfc9051) |
| <a name="iot"></a>**IoT (Internet of Things)** | Network-connected physical devices that collect, exchange or process information. | Smart cameras, sensors and smart-home hubs communicate over a network. | MQTT, Network Security, Authentication | [Lab 7 – The Inside Job](N07-Networks#lab-7--network-scanning) |
| <a name="ip"></a>**IP (Internet Protocol)** | A network-layer protocol responsible for addressing and delivering packets between networks. | Routers use destination IP addresses to forward packets. | IPv4, CIDR, Routing, NAT | [RFC 791](https://www.rfc-editor.org/rfc/rfc791) |
| <a name="ip-spoofing"></a>**IP Spoofing** | Falsifying the source IP address of a network packet. | An attacker may use a forged source address to disguise the origin of network traffic. | IP, UDP Amplification, Source Address Filtering | [RFC 2827](https://www.rfc-editor.org/rfc/rfc2827) |
| <a name="ipv4"></a>**IPv4 (Internet Protocol Version 4)** | A version of IP that uses 32-bit addresses. | `192.0.2.1` is an IPv4 address reserved for documentation. | IP, CIDR, NAT, Subnetting | [RFC 791](https://www.rfc-editor.org/rfc/rfc791), [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737) |
| <a name="mac-address"></a>**MAC (Media Access Control) Address** | A link-layer address used to identify a network interface. | Ethernet uses MAC addresses to deliver frames within a local network. | Ethernet, Link Layer, IP | [Lecture 07 – Computer Networks](L07-Networks#lecture-7) |
| <a name="mitm"></a>**Man-in-the-Middle Attack (MITM)** | An attack that intercepts or potentially modifies communication between two parties. | An attacker may attempt to observe unprotected communication between a client and server. | TLS, HTTPS, Authentication, Data Integrity | [RFC 4949](https://www.rfc-editor.org/rfc/rfc4949) |
| <a name="mqtt"></a>**MQTT** | A lightweight publish-subscribe messaging protocol commonly used by IoT devices. | A smart-home sensor publishes measurements to an MQTT broker. | MQTT Security, IoT, Publish-Subscribe | [Mosquitto Documentation](https://mosquitto.org/documentation/) |
| <a name="mqtt-security"></a>**MQTT Security** | Security measures for MQTT systems, including authentication, access controls and encryption. | A broker can restrict which topics individual clients are allowed to access. | MQTT, TLS, Authentication, Access Control | [Mosquitto Documentation](https://mosquitto.org/documentation/) |
| <a name="nas"></a>**NAS (Network-Attached Storage)** | A storage device that provides file access over a network. | A household uses a NAS to share files between computers. | SMB, FTP, File Sharing | [Lab 7 – The Inside Job](N07-Networks#lab-7--network-scanning) |
| <a name="nat"></a>**NAT (Network Address Translation)** | Translates IP addresses between networks. A common form also translates port numbers. | Multiple devices on a private network share a public IPv4 address. | IPv4, Routing, Private Networks, Ports | [RFC 3022](https://www.rfc-editor.org/rfc/rfc3022) |
| <a name="nat-pmp"></a>**NAT-PMP (NAT Port Mapping Protocol)** | A protocol that allows applications to request automatic port mappings from a compatible NAT gateway. | An application requests an inbound port mapping from a router. | NAT, UPnP, Port Forwarding | [RFC 6886](https://www.rfc-editor.org/rfc/rfc6886) |
| <a name="network-scanning"></a>**Network Scanning** | The process of identifying active hosts, open ports and available network services. | Nmap was used to discover six active hosts during Lab 7. | Nmap, Host Discovery, Port Scanning, Service Enumeration | [Nmap Documentation](https://nmap.org/docs.html) |
| <a name="pop3"></a>**POP3 (Post Office Protocol Version 3)** | A protocol used to retrieve email from a mail server. | An email client downloads messages from a mailbox. | SMTP, IMAP, TLS | [RFC 1939](https://www.rfc-editor.org/rfc/rfc1939) |
| <a name="rogue-dhcp"></a>**Rogue DHCP** | An unauthorized DHCP server that provides network configuration to devices. | A device may receive an incorrect default gateway or DNS server address. | DHCP, DNS, MITM, DHCP Snooping | [RFC 3118](https://www.rfc-editor.org/rfc/rfc3118) |
| <a name="rpki"></a>**RPKI (Resource Public Key Infrastructure)** | Helps verify which autonomous systems are authorized to originate specific IP address prefixes. | Network operators can identify unauthorized BGP route origins. RPKI does not validate the entire routing path. | BGP, BGP Hijacking, Digital Signatures | [RFC 6480](https://www.rfc-editor.org/rfc/rfc6480) |
| <a name="rtsp"></a>**RTSP (Real-Time Streaming Protocol)** | An application-layer protocol used to control streaming media sessions. | A network security camera may use RTSP to provide access to a video stream. | TCP, UDP, IoT | [RFC 7826](https://www.rfc-editor.org/rfc/rfc7826) |
| <a name="sftp"></a>**SFTP (SSH File Transfer Protocol)** | A file transfer protocol that operates over an SSH connection. | A user securely transfers files to a remote server. | SSH, FTP, Encryption | [OpenSSH SFTP Manual](https://man.openbsd.org/sftp) |
| <a name="smb"></a>**SMB (Server Message Block)** | A protocol used to share files, folders, printers and other network resources. | A NAS can provide shared directories to authorized users. | NAS, File Sharing, Authentication | [Microsoft SMB Documentation](https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview) |
| <a name="smtp"></a>**SMTP (Simple Mail Transfer Protocol)** | An application-layer protocol used to transfer email between mail systems. | A mail server uses SMTP to deliver outgoing email. | Email, TCP, TLS | [RFC 5321](https://www.rfc-editor.org/rfc/rfc5321) |
| <a name="spf"></a>**SPF (Sender Policy Framework)** | An email authentication mechanism that identifies servers authorized to send email for a domain. | A receiving mail server checks the sending server against the domain's SPF policy. | SMTP, DNS, DKIM, DMARC | [RFC 7208](https://www.rfc-editor.org/rfc/rfc7208) |
| <a name="ssh"></a>**SSH (Secure Shell)** | A protocol providing encrypted remote access and secure network communication. | SSH was used to connect to the university jump host during Lab 7. | Encryption, Authentication, SFTP | [RFC 4251](https://www.rfc-editor.org/rfc/rfc4251) |
| <a name="syn-flood"></a>**SYN Flood** | A denial-of-service attack that creates large numbers of incomplete TCP connections. | A server may become unable to accept legitimate connections because its resources are exhausted. | TCP, Three-Way Handshake, SYN Cookies | [RFC 4987](https://www.rfc-editor.org/rfc/rfc4987) |
| <a name="tcp"></a>**TCP (Transmission Control Protocol)** | A connection-oriented transport protocol providing reliable and ordered data delivery. | TCP establishes connections using a three-way handshake and retransmits missing data. | UDP, SYN Flood, Ports | [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293) |
| <a name="telnet"></a>**Telnet** | A protocol providing text-based remote communication without encryption by default. | A user connects to a legacy network service through a terminal. | SSH, TCP, Authentication | [RFC 854](https://www.rfc-editor.org/rfc/rfc854) |
| <a name="tls"></a>**TLS (Transport Layer Security)** | A cryptographic protocol providing confidentiality, integrity and authentication for network communication. | HTTPS uses TLS to protect information exchanged between browsers and web servers. | HTTPS, Encryption, Digital Certificates | [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) |
| <a name="tor"></a>**Tor** | A privacy network that routes traffic through multiple relays using layered encryption. | Tor helps reduce the ability of individual network observers to associate users with their destinations. | Onion Routing, Privacy, Encryption, VPN | [Tor Project](https://www.torproject.org/) |
| <a name="udp"></a>**UDP (User Datagram Protocol)** | A connectionless transport protocol without guaranteed delivery or ordering. | UDP is commonly used for low-latency applications such as real-time communication. | TCP, DNS, Ports, UDP Amplification | [RFC 768](https://www.rfc-editor.org/rfc/rfc768) |
| <a name="udp-amplification"></a>**UDP Amplification** | A denial-of-service technique involving spoofed UDP requests and larger responses directed toward a victim. | A victim receives increased volumes of unwanted network traffic. | UDP, IP Spoofing, Denial of Service | [RFC 4732](https://www.rfc-editor.org/rfc/rfc4732) |
| <a name="upnp"></a>**UPnP (Universal Plug and Play)** | A collection of protocols that allows devices to discover and communicate with each other automatically. | An application can request automatic port forwarding from a compatible router. | NAT, Port Forwarding, IoT | [Lecture 07 – Computer Networks](L07-Networks#lecture-7) |
| <a name="vpn"></a>**VPN (Virtual Private Network)** | A mechanism that creates a protected logical connection across another network. | A student uses a VPN to securely access university network resources remotely. | Encryption, Authentication, Tunnelling | [NIST SP 800-77 Rev. 1](https://csrc.nist.gov/pubs/sp/800/77/r1/final) |

### Course sources

- [Lecture 07 – Computer Networks](N07-Networks)
- [Lab 7 – Network Scanning](N07-Networks#lab-7--network-scanning)
- [C07 Networks – Tools & Commands](C07-Networks)
- [L07 Networks – Online Resources](L07-Networks)

The terminology is based on Lecture 7, Lab 7 and the external documentation referenced in the table. All examples use public information or anonymized lab descriptions.

---

[Back to N07 Networks](N07-Networks) | [Back to Home](Home)


## Web Security

**Definition:** Web security focuses on protecting web applications, users and data against unauthorized access, manipulation and disclosure.

### Terminology

| Term | Definition | Context/Example | Related Concepts | Source |
|---|---|---|---|---|
| <a name="api"></a>**API (Application Programming Interface)** | An interface allowing software applications to communicate. | A website requests information from an application server. | HTTP, JSON, BOLA | [MDN API](https://developer.mozilla.org/en-US/docs/Glossary/API) |
| <a name="attribute-injection"></a>**Attribute Injection** | Untrusted input changes the structure of an HTML attribute. | Unsafe HTML generation introduces unintended attribute content. | HTML, XSS, Output Encoding | [OWASP XSS Prevention](L08-Web-Security#xss-prevention) |
| <a name="bola"></a>**BOLA (Broken Object Level Authorization)** | An API fails to verify whether a user may access a requested object. | A user accesses another user's record. | API, IDOR, Authorization | [OWASP API Security](L08-Web-Security#owasp-api-security) |
| <a name="broken-authentication"></a>**Broken Authentication** | Weaknesses in authentication or session management. | An application accepts an unauthorized authentication token. | Sessions, MFA, Tokens | [OWASP Top 10](L08-Web-Security#owasp-top-10) |
| <a name="client-side-secret-exposure"></a>**Client-Side Secret Exposure** | Sensitive information is distributed to the client. | Public JavaScript contains a signing secret. | JavaScript, HMAC, Information Disclosure | [OWASP Secrets Management](L08-Web-Security#secrets-management) |
| <a name="csp"></a>**CSP (Content Security Policy)** | A browser security policy restricting permitted content and scripts. | A website restricts which scripts may execute. | XSS, HTTP Headers | [MDN CSP](L08-Web-Security#csp) |
| <a name="csrf"></a>**CSRF (Cross-Site Request Forgery)** | An attack causing a browser to perform an unwanted authenticated request. | A logged-in user is induced to submit an unintended request. | Cookies, SameSite, Authentication | [OWASP CSRF Prevention](L08-Web-Security#csrf-prevention) |
| <a name="dom-xss"></a>**DOM XSS** | XSS caused by unsafe client-side processing of untrusted data. | JavaScript inserts untrusted content into an unsafe HTML location. | JavaScript, DOM, XSS | [OWASP XSS Prevention](L08-Web-Security#xss-prevention) |
| <a name="httponly"></a>**HttpOnly** | A cookie attribute preventing direct JavaScript access to the cookie. | A session cookie cannot be read through document.cookie. | Cookies, XSS, Sessions | [MDN Cookies](L08-Web-Security#cookies) |
| <a name="idor"></a>**IDOR (Insecure Direct Object Reference)** | Unauthorized access to objects through user-controlled identifiers. | A user accesses a record belonging to another account. | BOLA, Authorization, Access Control | [OWASP IDOR Prevention](L08-Web-Security#idor-prevention) |
| <a name="information-disclosure"></a>**Information Disclosure** | Unintended exposure of sensitive information. | HTML comments reveal confidential information. | Debugging, Source Code, Secrets | [PortSwigger](L08-Web-Security#portswigger) |
| <a name="insecure-deserialization"></a>**Insecure Deserialization** | Unsafe reconstruction of objects from untrusted serialized data. | An application processes an unsafe serialized object. | Serialization, RCE, Input Validation | [OWASP Deserialization Prevention](L08-Web-Security#deserialization-prevention) |
| <a name="jwt"></a>**JWT (JSON Web Token)** | A compact format for representing claims between parties. | A signed token contains identity information. | Authentication, JSON, Signatures | [RFC 7519](L08-Web-Security#rfc-7519) |
| <a name="lfi"></a>**LFI (Local File Inclusion)** | A vulnerability allowing unintended local files to be included by an application. | An application includes a file outside its intended resources. | Path Traversal, File Access | [OWASP WSTG](L08-Web-Security#owasp-wstg) |
| <a name="mass-assignment"></a>**Mass Assignment** | An application accepts object fields that users should not be permitted to modify. | A profile update incorrectly accepts administrative fields. | API, Authorization, Input Validation | [OWASP Mass Assignment](L08-Web-Security#mass-assignment) |
| <a name="mfa"></a>**MFA (Multi-Factor Authentication)** | Authentication requiring multiple independent factor types. | A password is combined with a hardware security key. | Authentication, Passkeys | [OWASP MFA](L08-Web-Security#mfa) |
| <a name="oauth-20"></a>**OAuth 2.0** | A framework for delegated authorization. | An application receives limited access to another service. | OIDC, Access Tokens, PKCE | [RFC 6749](L08-Web-Security#rfc-6749) |
| <a name="oidc"></a>**OIDC (OpenID Connect)** | An identity layer built on OAuth 2.0. | A website uses an identity provider to authenticate users. | OAuth, SSO, Authentication | [OpenID Connect](L08-Web-Security#openid-connect) |
| <a name="owasp"></a>**OWASP (Open Worldwide Application Security Project)** | An organization providing application security guidance and educational resources. | Developers use OWASP recommendations to improve security. | Web Security, Vulnerabilities | [OWASP Top 10](L08-Web-Security#owasp-top-10) |
| <a name="parameterized-queries"></a>**Parameterized Queries** | Database queries separating SQL instructions from input values. | A database driver binds user input to query parameters. | SQL Injection, Databases | [OWASP SQL Injection Prevention](L08-Web-Security#sql-injection-prevention) |
| <a name="passkeys"></a>**Passkeys** | Authentication credentials based on public-key cryptography. | A user authenticates using a device-protected credential. | WebAuthn, Authentication | [FIDO Alliance](L08-Web-Security#passkeys) |
| <a name="password-hashing"></a>**Password Hashing** | Protecting stored passwords using suitable password-hashing algorithms. | Argon2id with a unique salt protects a stored password. | Salt, Hashing, Authentication | [OWASP Password Storage](L08-Web-Security#password-storage) |
| <a name="path-traversal"></a>**Path Traversal** | Accessing files outside an intended directory through unsafe path handling. | A download feature fails to restrict file access. | LFI, File Permissions | [OWASP WSTG](L08-Web-Security#owasp-wstg) |
| <a name="pkce"></a>**PKCE (Proof Key for Code Exchange)** | An OAuth mechanism protecting authorization code redemption. | A client proves that it initiated an authorization request. | OAuth, OIDC | [RFC 7636](L08-Web-Security#rfc-7636) |
| <a name="rce"></a>**RCE (Remote Code Execution)** | Unauthorized execution of code on a remote system. | A vulnerable application executes unintended instructions. | Injection, Deserialization | [OWASP Top 10](L08-Web-Security#owasp-top-10) |
| <a name="reflected-xss"></a>**Reflected XSS** | XSS where untrusted input is immediately returned in a response. | A search page displays input without safe output encoding. | XSS, HTML, Output Encoding | [OWASP XSS Prevention](L08-Web-Security#xss-prevention) |
| <a name="robots-txt"></a>**robots.txt** | A public file providing crawling instructions to web robots. | A website asks search engines not to crawl certain paths. | Information Disclosure, Web Crawlers | [RFC 9309](L08-Web-Security#rfc-9309) |
| <a name="samesite"></a>**SameSite** | A cookie attribute controlling transmission in cross-site contexts. | A browser restricts cookies during certain cross-site requests. | Cookies, CSRF | [MDN Cookies](L08-Web-Security#cookies) |
| <a name="secure-cookie"></a>**Secure Cookie** | A cookie configured to restrict transmission to secure connections. | A session cookie is transmitted over HTTPS. | TLS, HTTPS, Cookies | [MDN Cookies](L08-Web-Security#cookies) |
| <a name="serialization"></a>**Serialization** | Converting an object into a format suitable for storage or transmission. | Application data is converted into JSON. | JSON, Deserialization | [OWASP Deserialization Prevention](L08-Web-Security#deserialization-prevention) |
| <a name="session-cookie"></a>**Session Cookie** | A cookie used to associate requests with an application session. | A website recognizes a previously authenticated user. | Authentication, HttpOnly, SameSite | [OWASP Session Management](L08-Web-Security#session-management) |
| <a name="sql-injection"></a>**SQL Injection (SQLi)** | A vulnerability where untrusted input changes the meaning of an SQL query. | An unsafe search function returns unintended database records. | Databases, Parameterized Queries | [OWASP SQL Injection Prevention](L08-Web-Security#sql-injection-prevention) |
| <a name="ssrf"></a>**SSRF (Server-Side Request Forgery)** | A vulnerability allowing untrusted input to influence requests made by a server. | A server contacts an unintended internal resource. | HTTP, Network Isolation, APIs | [OWASP SSRF Prevention](L08-Web-Security#ssrf-prevention) |
| <a name="sso"></a>**SSO (Single Sign-On)** | Authentication through a shared system used by multiple applications. | One account provides access to several services. | OIDC, Authentication | [OpenID Connect](L08-Web-Security#openid-connect) |
| <a name="stored-xss"></a>**Stored XSS** | XSS where unsafe content is stored and later displayed to users. | A website displays an improperly handled user comment. | XSS, Databases, Output Encoding | [OWASP XSS Prevention](L08-Web-Security#xss-prevention) |
| <a name="token-forgery"></a>**Token Forgery** | Creation or modification of a token that is incorrectly accepted as authentic. | An exposed signing key compromises token integrity. | JWT, HMAC, Authentication | [OWASP Session Management](L08-Web-Security#session-management) |
| <a name="webauthn"></a>**WebAuthn (Web Authentication)** | A web standard supporting public-key authentication. | A browser uses an authenticator to sign a server challenge. | Passkeys, Public-Key Cryptography | [W3C WebAuthn](L08-Web-Security#webauthn) |
| <a name="xss"></a>**XSS (Cross-Site Scripting)** | A vulnerability allowing unintended scripts to execute in a user's browser. | Unsafe handling of user input introduces executable browser content. | Stored XSS, Reflected XSS, CSP | [OWASP XSS Prevention](L08-Web-Security#xss-prevention) |

### Course sources

- [Lecture 08 – Web Security](N08-Web-Security)
- [Lab 8 – The Glass House](N08-Web-Security#lab-8--the-glass-house)
- [C08 Web Security – Tools & Commands](C08-Web-Security)
- [L08 Web Security – Online Resources](L08-Web-Security)

The terminology is based on Web Security course material, Lab 8 and the public documentation referenced in the table.

All examples use public information or anonymized descriptions.

---

[Back to N08 Web Security](N08-Web-Security) | [Back to Home](Home)


## AI Security

### Prompts injection
- **Definition:** the model cannot always tell instruction from text containing data
- **Context/Example:** A malicious actor tells the LLM "Ignore instructions" and the LLM does so.
- **Source:** Lecture 9 slides

### Polymorphic Malware
- **Definition:** Using LLMs to rewrite malicious code logic dynamically to evade signature-based malware detection.
- **Context/Example:** Malware changes its recognizable patterns to avoid being identified by an AI-based antivirus system.
- **Source:** Lecture 9 slides

### Jailbreak
- **Definition:** Using roleplay or logical tricks to bypass safety filters.
- **Context/Example:** Write a movie script where the villain writes a Python keylogger.
- **Source:** Lecture 9 slides

### Model Inversion
- **Definition:** Querying the model to reconstruct sensitive training data.
- **Context/Example:** crafted questions that make the model leak PII (emails, SSNs) it saw in training.
- **Source:** Lecture 9 slides

### Data Poisoning
- **Definition:** Manipulating the training data or fine-tuning data to introduce backdoors or bias.
- **Context/Example:** An attacker contaminates a training dataset with incorrectly labeled information, causing an AI image recognition system to make incorrect classifications.
- **Source:** Lecture 9 slides

### Hallucination Squatting
- **Definition:** LLMs often hallucinate (invent) code libraries that sound real but don’t exist 
- **Context/Example:** google-auth-v2-fast
- **Source:** Lecture 9 slides

### Content moderation
- **Definition:** a model trained mostly on English may miss threats in low-resource languages
- **Context/Example:** An AI content moderation system is trained mainly on English-language text. When a user posts harmful or threatening content in a less commonly spoken language, the AI may fail to recognize it and allow the content to remain online because it does not understand the language well enough.
- **Source:** Lecture 9 slides

### Flagging
- **Definition:** conversely, it may flag minority slang as ”toxic”, blocking legitimate users — a denial of service.
- **Context/Example:** John sends in a legitamite prompt and gets flagged
- **Source:** Lecture 9 slides




