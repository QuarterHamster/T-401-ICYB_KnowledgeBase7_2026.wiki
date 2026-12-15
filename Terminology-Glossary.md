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

### Command Injection

- **Definition:** A security vulnerability that occurs when an application incorporates untrusted input into an operating system command without properly separating data from executable instructions. This can cause user-supplied input to be interpreted as part of a command rather than ordinary data. An attacker may consequently manipulate the intended operation or execute unintended commands with the privileges of the vulnerable application.
- **Context/Example:** A web application allows users to enter a hostname that the application passes to a network diagnostic command. If the application constructs a shell command directly from the user's input, an attacker may be able to manipulate its behaviour. Command injection can be prevented by avoiding unnecessary shell execution, separating command arguments from executable instructions and validating user input.
- **Related Concepts:** Input Validation, Code Injection, Shell, Remote Code Execution (RCE), Trust Boundary.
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
  
### Globbing

- **Definition:** The process of using wildcard patterns that the shell expands into matching file or directory names before a command is executed. Common wildcard symbols include *, which matches zero or more characters, and ?, which matches exactly one character. Unlike regular expressions, globbing is primarily used to match filenames rather than text within files.
- **Context/Example:** Using ls *.txt lists files and directories whose names end in .txt. The shell expands the wildcard into matching names before passing them as arguments to ls. Globbing can introduce security vulnerabilities if specially crafted filenames are interpreted as command options, which is known as wildcard injection.
- **Related Concepts:** Wildcards, Shell Expansion, Regular Expressions, Wildcard Injection.
- **Source:** Lecture 03: Command Line Interface.

### Insecure File Permissions

- **Definition:** A security misconfiguration that occurs when files or directories grant users, groups or processes more permissions than they require. In Unix-like operating systems, file permissions determine who is allowed to read, write or execute a file. Incorrectly configured permissions may expose confidential information, allow unauthorised modifications or create opportunities for privilege escalation.
- **Context/Example:** A configuration file containing database credentials is configured so that every user on the system can read it. An unauthorised user could obtain the credentials and potentially gain access to the database. Similarly, allowing ordinary users to modify a script executed by an administrator could compromise system security. File permissions should therefore be restricted according to the principle of least privilege.
- **Related Concepts:** File Ownership, Access Control, Read/Write/Execute Permissions, Chmod, Privilege Escalation, Principle of Least Privilege.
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

### Obfuscation

- **Definition:** The deliberate process of transforming code, commands or information into a form that is more difficult for humans or automated analysis tools to understand while preserving its intended functionality. Although obfuscation can have legitimate purposes, attackers frequently use it to conceal malicious code, hide suspicious behaviour and make security analysis more difficult.
- **Context/Example:** A malicious PowerShell command may be represented using Base64 encoding, making its original instructions less immediately recognisable to a security analyst. Simple security scanners that only search for particular text patterns may fail to recognise the underlying instructions. However, Base64 is an encoding mechanism rather than encryption and does not provide confidentiality.
- **Related Concepts:** Encoding, Base64, Malware, Detection Evasion, Static Analysis, Rootkit.
- **Source:** Lecture 03: Command Line Interface.

### PATH Hijacking

- **Definition:** A security vulnerability that occurs when an attacker manipulates the mechanism used by a shell to locate executable programs. The PATH environment variable contains an ordered collection of directories that the shell searches when a command is entered without its full path. If an untrusted directory is searched before a trusted system directory, an unintended executable may be selected instead of the legitimate program.
- **Context/Example:** An administrator executes a command without specifying its absolute path. If the command search path includes an untrusted directory containing another executable with the same name, the shell may execute the unintended program. This could result in unauthorised operations being performed with the administrator's privileges. Using trusted absolute paths and securely configured environment variables reduces this risk.
- **Related Concepts:** Environment Variables, Absolute Path, Relative Path, Shell, Privilege Escalation.
- **Source:** Lecture 03: Command Line Interface.
  
### Pipe

- **Definition:** A mechanism represented by the | symbol that connects the standard output (stdout) of one command to the standard input (stdin) of another. Pipes allow multiple commands to work together by passing data directly between them without requiring intermediate files.
- **Context/Example:** Using cat file.txt | grep "Error" causes cat to read the contents of the file and pass them directly to grep. The grep command then searches the received text and displays only the lines containing "Error". Multiple pipes can be combined to create a pipeline that performs increasingly complex data processing.
- **Related Concepts:** Standard Input, Standard Output, Redirection, Unix Philosophy.
- **Source:** Lecture 03: Command Line Interface. 

### Principle of Least Privilege (PoLP)

- **Definition:** A fundamental cybersecurity principle stating that users, applications and processes should only be granted the minimum permissions, privileges and resources necessary to perform their intended tasks. The principle reduces the attack surface and limits the potential damage caused by compromised accounts, vulnerable applications, malicious activities and accidental mistakes.
- **Context/Example:** A system administrator uses a standard user account for everyday activities instead of continuously operating as the root user. When administrative privileges are required, the administrator temporarily obtains the necessary permissions using sudo. Similarly, an application that only needs to read information from a database should not be granted permission to modify or delete its contents.
- **Related Concepts:** Access Control, Privilege Escalation, Root User, Sudo, Defence in Depth, Insecure File Permissions.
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
  
### Shell

- **Definition:** A program that acts as an interpreter between the user and the operating system. It receives commands, interprets them and executes the appropriate programs or operations. A shell also provides features such as variables, loops, functions, pipes and command history. A terminal provides the interface through which users interact with the shell.
- **Context/Example:** When a user enters ls into a Bash shell, the shell interprets the command and executes the corresponding program, which lists files and directories. Bash and Zsh primarily work with text streams, whereas PowerShell pipelines work with structured .NET objects.
- **Related Concepts:** CLI, Shell Scripting, Interpreter.
- **Source:** Lecture 03: Command Line Interface.

### Shell History Leak

- **Definition:** An information disclosure vulnerability that occurs when sensitive information entered into a shell is recorded in its command history. Many shells maintain a history of previously executed commands to allow users to retrieve and reuse them. If these commands contain passwords, authentication tokens or other confidential information, the history may unintentionally expose sensitive data.
- **Context/Example:** A system administrator enters a command containing a database password directly into the terminal. Bash may record the entire command in its history file, commonly .bash_history. Anyone who subsequently gains access to that file could potentially recover the password. Sensitive credentials should instead be supplied through secure input prompts or appropriate secret-management mechanisms.
- **Related Concepts:** Information Disclosure, Credentials, Shell History, Operational Security (OPSEC), Sensitive Data.
- **Source:** Lecture 03: Command Line Interface.

### Shell scripting

- **Definition:** The process of writing a collection of shell commands and programming structures into a script file to automate tasks. Shell scripts can contain variables, loops, functions and conditional statements, allowing users to perform complex or repetitive operations without manually entering each command. Scripts also make tasks repeatable and reduce the likelihood of human error.
- **Context/Example:** During the Lab 3 scavenger hunt, the commands used to retrieve hidden flags could be collected into a Bash script. Instead of manually repeating every command, a user can execute the script to perform the operations again. In cybersecurity, shell scripts can also automate log analysis, system monitoring and file integrity checks.
- **Related Concepts:** Automation, Shell, Loops, Functions.
- **Source:** Lecture 03: Command Line Interface.
### Text Processing

- **Definition:** The process of searching, filtering, extracting, modifying, sorting and organizing textual data. Command-line utilities allow users to process large amounts of information automatically rather than manually examining individual files. Text processing is particularly important in cybersecurity when analyzing system logs, security reports and configuration files.
- **Context/Example:** During the Lab 3 scavenger hunt assingment, text-processing utilities were used to distinguish legitimate flags from decoy flags. Tools such as grep were used to find matching text, cut to extract specific fields, sed to modify text, awk to process columns and sort and uniq to organize data and identify repeated entries.
- **Related Concepts:** Wildcards, Shell Expansion, Regular Expressions, Wildcard Injection.
- **Source:** Lecture 03: Command Line Interface.

### Unix philosophy

- **Definition:** A software design philosophy that emphasizes developing small, specialized programs that perform individual tasks effectively and can be combined to solve more complex problems. Instead of developing one large program containing every possible feature, the Unix philosophy encourages simplicity, modularity, reusable tools and compatibility between programs.
- **Context/Example:** A user can combine the commands grep, sort and uniq through pipes to filter log entries, organize them and remove or count duplicates. Each program performs a specific task, but together they create a more powerful data-processing pipeline. Lab 3 demonstrated this philosophy by requiring students to combine multiple specialized tools to retrieve hidden flags.
- **Related Concepts:** Modularity, Pipes, Automation.
- **Source:** Lecture 03: Command Line Interface.

### Wildcard Injection

- **Definition:** A security vulnerability that occurs when shell wildcard expansion introduces attacker-controlled filenames into a command, and those filenames are interpreted as command-line options rather than ordinary file arguments. This vulnerability is particularly dangerous when administrators or privileged scripts run commands in directories untrusted users can modify.
- **Context/Example:** An administrator uses the wildcard * to perform an operation on multiple files within a directory. If one of the filenames begins with a hyphen, the receiving program may interpret the filename as a command-line option, potentially changing the intended behaviour of the command. Using explicit file paths or the -- end-of-options marker, where supported, can help prevent wildcard injection.
- **Related Concepts:** Globbing, Wildcards, Shell Expansion, Command-Line Arguments, Privilege Escalation.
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

### Certificate Authority
- **Definition:** A trusted third party that issues digital certificates to verify the identity of entities in a network.
- **Context/Example:** Certificate Authorities are used in SSL/TLS certificates to establish secure connections between web servers and clients.
- **Related Concepts:** Public Key Infrastructure (PKI), Digital Certificates, Public Key Cryptography.
- **Source:** [Wikipedia](https://en.wikipedia.org/wiki/Certificate_authority)

### Chain of Trust
- **Definition:** A chain of trust is established by validating each component of hardware and software from the end entity up to a trusted root (such as a root certificate authority or hardware root of trust). It is intended to ensure that only trusted software and hardware can be used while still retaining flexibility.
- **Context/Example:** During secure boot or TLS certificate validation, each stage verifies the digital signature of the next component before loading it, ending at a pre-trusted root anchor stored in firmware or a browser trust store.
- **Related Concepts:** Root of Trust, Public Key Infrastructure (PKI), Digital Signature, Certificate Authority, Secure Boot.
- **Source:** Lecture 05: Cryptography / [Let's Encrypt](https://letsencrypt.org/certificates/).

### Cryptographic
- **Definition:** The practice of protecting information by converting it into a form that is unreadable without a specific key or algorithm.
- **Context/Example:** Cryptography is used to secure data transmission over the internet, such as in SSL/TLS protocols.
- **Related Concepts:** Encryption, Decryption, Public Key Cryptography, Symmetric Key Cryptography.
- **Source:** [Wikipedia](https://en.wikipedia.org/wiki/Cryptography)

### Encryption
- **Definition:** The process of transforming information in a way that, ideally, only authorized parties can decode. This process converts the original representation of the information, known as plaintext, into an alternative form known as ciphertext. Encryption does not itself prevent interference but denies the intelligible content to a would-be interceptor.
- **Context/Example:** An HTTPS web session encrypts user credentials and session cookies in transit so an eavesdropper on a public Wi-Fi network sees only ciphertext rather than readable text.
- **Related Concepts:**
  - **Symmetric encryption:** The encryption and decryption keys are the same.
  - **Asymmetric encryption:** The encryption key is published for anyone to use and encrypt messages. However, only the receiving party has access to the decryption key that enables messages to be read.
- **Source:** Lecture 05: Cryptography.

### Hash
- **Definition:** The fixed-length output (also called a message digest) produced by applying a hash function to input data of arbitrary size. A cryptographic hash is deterministic for a given input and algorithm, resists reverse computation, and exhibits the avalanche effect so minor input changes produce a very different digest.
- **Context/Example:** Software maintainers publish a SHA-256 hash alongside a downloadable installer so users can verify the downloaded file was not corrupted or tampered with.
- **Related Concepts:** Hashing, SHA-256, Message Digest, Collision Resistance, Avalanche Effect.
- **Source:** Lecture 05: Cryptography.

### Hashing
- **Definition:** The process of applying a hash function to input data to produce a value known as a hash or digest. Cryptographic hash functions produce fixed-length outputs regardless of the size of the input. The same input always produces the same hash when using the same hash function, while even a small modification to the input will typically produce a significantly different output. Unlike encryption, cryptographic hashing is designed to be a one-way process.
- **Context/Example:** A system administrator can calculate and store the hash of an important configuration file. If the file is later modified, its newly calculated hash will almost certainly differ from the original hash, indicating that the integrity of the file has changed.
- **Related Concepts:** SHA-256, Data Integrity, Cryptography, Hash Collision, One-Way Function.
- **Source:** Lab 3: Command Line Utilities / Lecture 05: Cryptography.

### Man-In-The-Middle Attack
- **Definition:** An active attack in which an adversary secretly intercepts, relays, and potentially alters communications between two parties who believe they are communicating directly with each other.
- **Context/Example:** On an unauthenticated or rogue Wi-Fi access point, an attacker positions themselves between a client and a server to capture session data or downgrade connections if certificate validation is bypassed.
- **Related Concepts:** TLS/SSL, Certificate Authority, Authentication, Spoofing, Replay Attacks.
- **Source:** [IBM, What is a man-in-the-middle (MITM) attack?](https://www.ibm.com/think/topics/man-in-the-middle).

### Message Authentication Code
- **Definition:** A short piece of information (authentication tag) generated using a secret key and input data to verify both data integrity and authenticity for parties that share the secret key. Unlike a plain cryptographic hash, a MAC requires knowledge of the secret key to generate or verify.
- **Context/Example:** An API client and server share a secret key and compute an HMAC (Hash-based Message Authentication Code) over a request payload and timestamp so the receiver can confirm the message was not altered and came from a key holder.
- **Related Concepts:** HMAC, Symmetric Cryptography, Data Integrity, Authentication, Signature.
- **Source:** [NIST SP 800-224](https://csrc.nist.gov/pubs/sp/800/224/ipd)/ [A Graduate Course in Applied Cryptography,page 233](https://toc.cryptobook.us/book.pdf#page=233).

### Nonce
- **Definition:** A "number used once" — an arbitrary or counter-based value included in a cryptographic protocol or authentication exchange so an old message cannot be reused.
- **Context/Example:** A server issues a random nonce during a challenge-response login flow so an attacker who captures the response cannot replay it in a future session.
- **Related Concepts:** Replay Attacks, Initialization Vector (IV), Challenge-Response Authentication, Random Number Generator.
- **Source:** [NIST](https://csrc.nist.gov/glossary/term/nonce)

### Non-repudiation
- **Definition:** A security property providing proof of origin and integrity of data so that a sender cannot credibly deny having sent a message or performed an action, and a recipient cannot deny receiving it.
- **Context/Example:** When a user signs a financial transaction or contract using their private cryptographic key, non-repudiation ensures they cannot later claim they did not authorize it, because only that private key could have produced a valid signature verifiable with the matching public key.
- **Related Concepts:** Signature, Asymmetric Encryption, Public Key Infrastructure (PKI), Accountability, Auditing.
- **Source:** [A Graduate Course in Applied Cryptography,page 544](https://toc.cryptobook.us/book.pdf#page=544) / Lecture 05: Cryptography.

### Pepper
- **Definition:** A secret, system-wide value appended to a password (often alongside a per-user salt) before hashing so that an attacker who compromises only the password database still lacks the pepper stored separately in configuration or a hardware security module.
- **Context/Example:** An application hashes `password + salt + pepper` using Argon2 or bcrypt and stores the pepper in an environment secret or KMS rather than in the user table.
- **Related Concepts:** Salt, Hashing, Password Storage, Key Management.
- **Source:** [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html).

### Privilege Escalation
- **Definition:** A cyberattack technique in which a threat actor alters or elevates their permissions inside a target system after gaining initial access—typically by raising the privileges of a compromised low-level account or taking over a higher-privilege account. IBM categorizes this into **vertical privilege escalation** (privilege elevation from lower to higher permissions, such as basic user to administrator/root) and **horizontal privilege escalation** (lateral movement to another account with a similar permission level to expand reach).
- **Context/Example:** After compromising a lower-privilege account (such as via phishing or stolen credentials), an attacker may exploit software flaws like a buffer overflow, abuse misconfigured permissions or `sudo` rights on Linux, or use techniques such as Windows UAC bypass or DLL hijacking to gain higher-level or root access.
- **Related Concepts:** Principle of Least Privilege, Access Control, Vulnerability Exploitation, Lateral Movement, Multifactor Authentication (MFA).
- **Source:** [IBM, What is privilege escalation?](https://www.ibm.com/think/topics/privilege-escalation)

### Random Number Generator
- **Definition:** A device or algorithm that generates a sequence of numbers that appear random.
- **Context/Example:** Generating session tokens, encryption keys, or nonces requires a CSPRNG seeded with sufficient entropy so attackers cannot guess future or past keys.
- **Related Concepts:**
  - **Pseudo Random Number Generator (PRNG):** A deterministic algorithm that generates a sequence of numbers that appear random.
  - **Cryptographically Secure Pseudo Random Number Generator (CSPRNG):** A PRNG that is designed to be unpredictable and secure. Uses external entropy sources to enhance unpredictability.
- **Source:** Lecture 05: Cryptography.

### Replay Attacks
- **Definition:** A network attack in which an adversary captures valid transmitted data or authentication messages and re-transmits them later to trick the receiver into repeating an action or granting unauthorized access.
- **Context/Example:** An attacker records a valid authentication token or payment request and replays it later; protocols counter this using timestamps, sequence numbers, or single-use nonces.
- **Related Concepts:** Nonce, Timestamp, Man-In-The-Middle Attack, Authentication, Session Security.
- **Source:** Lecture 05: Cryptography.

### Salt
- **Definition:** Random data generated per input (such as per user password) and combined with the input before hashing so identical inputs produce different hashes and precomputed lookup attacks are defeated.
- **Context/Example:** Two users who both choose `Password123` get distinct random salts, resulting in different stored password hashes even if two users share the same password.
- **Related Concepts:** Pepper, Hashing, Password Storage, Random Number Generator.
- **Source:** [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html).

### SHA-256
- **Definition:** Secure Hash Algorithm 256-bit (SHA-256) is a cryptographic hash function belonging to the SHA-2 family. It converts input data of any supported size into a fixed-length hash value consisting of 256 bits, commonly represented using 64 hexadecimal characters. SHA-256 is designed to make recovering the original input from its hash or finding two different inputs with the same hash computationally infeasible.
- **Context/Example:** Using `sha256sum file.txt` calculates the SHA-256 hash of a file. The resulting hash can be compared against a previously calculated or trusted hash to determine whether the file has been modified.
- **Related Concepts:** Hashing, Hash, Data Integrity, Collision Resistance, Cryptographic.
- **Source:** [RFC 6234](https://www.rfc-editor.org/info/rfc6234/#section-4.1)Lecture 05: Cryptography.

### Signature
- **Definition:** In cryptography (a digital signature), a mathematical scheme using asymmetric cryptography where a sender signs data with a private key so any recipient with the corresponding public key can verify authenticity, integrity, and non-repudiation.
- **Context/Example:** A software vendor signs a release package with its private signing key, and the operating system verifies the signature using the vendor's public key before allowing installation.
- **Related Concepts:** Asymmetric Encryption, Public Key Infrastructure (PKI), Non-repudiation, Hash, Certificate Authority.
- **Source:** [A Graduate Course in Applied Cryptography,page 542](https://toc.cryptobook.us/book.pdf#page=542) / Lecture 05: Cryptography.

### Zero-Knowledge Proof
- **Definition:** A cryptographic protocol in which one party (the prover) can convince another party (the verifier) that a statement is true without revealing any information beyond the validity of the statement itself. Zero-knowledge proofs satisfy completeness, soundness, and zero-knowledge properties.
- **Context/Example:** A user proves they know a secret access code or meet an age threshold without revealing the secret value itself to the verifying service.
- **Related Concepts:** Authentication, Privacy, Completeness, Soundness.
- **Source:** Lecture 05: Cryptography.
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

<a name="bgp"></a>
### BGP (Border Gateway Protocol)
- **Definition:** A protocol used to exchange routing information between networks.
- **Context/Example:** Internet providers announce reachable IP address ranges.
- **Related Concepts:** Routing, RPKI, BGP Hijacking.
- **Source:** [RFC 4271](https://www.rfc-editor.org/rfc/rfc4271)

<a name="bgp-hijacking"></a>
### BGP Hijacking
- **Definition:** Unauthorized routing announcements that redirect network traffic.
- **Context/Example:** Traffic is redirected through an unintended network.
- **Related Concepts:** BGP, RPKI, Routing.
- **Source:** [RFC 4272](https://www.rfc-editor.org/rfc/rfc4272)

<a name="cgnat"></a>
### CGNAT (Carrier-Grade Network Address Translation)
- **Definition:** NAT performed by an internet service provider.
- **Context/Example:** Multiple households share one public IPv4 address.
- **Related Concepts:** NAT, IPv4.
- **Source:** [RFC 6888](https://www.rfc-editor.org/rfc/rfc6888)

<a name="cidr"></a>
### CIDR (Classless Inter-Domain Routing)
- **Definition:** A method of representing IP address ranges using network prefixes.
- **Context/Example:** A /24 IPv4 network contains 256 addresses.
- **Related Concepts:** IP, IPv4, Subnetting.
- **Source:** [RFC 4632](https://www.rfc-editor.org/rfc/rfc4632)

<a name="dhcp"></a>
### DHCP (Dynamic Host Configuration Protocol)
- **Definition:** Automatically assigns IP addresses and network settings.
- **Context/Example:** A laptop receives an IP address when connecting to Wi-Fi.
- **Related Concepts:** IP, DNS, Rogue DHCP.
- **Source:** [RFC 2131](https://www.rfc-editor.org/rfc/rfc2131)

<a name="dkim"></a>
### DKIM (DomainKeys Identified Mail)
- **Definition:** Uses digital signatures to verify email content and its signing domain.
- **Context/Example:** A mail server verifies an email signature using DNS.
- **Related Concepts:** SMTP, SPF, DMARC.
- **Source:** [RFC 6376](https://www.rfc-editor.org/rfc/rfc6376)

<a name="dmarc"></a>
### DMARC
- **Definition:** An email authentication policy using SPF and DKIM alignment.
- **Context/Example:** A domain specifies how emails that fail authentication should be handled.
- **Related Concepts:** SPF, DKIM, DNS.
- **Source:** [RFC 7489](https://www.rfc-editor.org/rfc/rfc7489)

<a name="dns"></a>
### DNS (Domain Name System)
- **Definition:** Resolves domain names into IP addresses and other network information.
- **Context/Example:** A browser looks up the IP address of a website.
- **Related Concepts:** IP, DNSSEC, DNS Cache Poisoning.
- **Source:** [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034)

<a name="dns-cache-poisoning"></a>
### DNS Cache Poisoning
- **Definition:** Inserting false DNS information into a resolver's cache.
- **Context/Example:** A legitimate domain resolves to an unintended server.
- **Related Concepts:** DNS, DNSSEC.
- **Source:** [RFC 5452](https://www.rfc-editor.org/rfc/rfc5452)

<a name="dnssec"></a>
### DNSSEC (Domain Name System Security Extensions)
- **Definition:** Uses digital signatures to verify DNS information.
- **Context/Example:** A DNS resolver detects forged records. DNSSEC does not encrypt DNS traffic.
- **Related Concepts:** DNS, Digital Signatures.
- **Source:** [RFC 4033](https://www.rfc-editor.org/rfc/rfc4033)

<a name="firewall"></a>
### Firewall
- **Definition:** Controls network traffic according to security rules.
- **Context/Example:** Blocking unauthorized incoming connections.
- **Related Concepts:** Access Control, TCP, UDP.
- **Source:** [NIST Firewall Guidelines](https://csrc.nist.gov/pubs/sp/800/41/r1/final)

<a name="ftp"></a>
### FTP (File Transfer Protocol)
- **Definition:** A protocol for transferring files over a network without encryption by default.
- **Context/Example:** Downloading files from an FTP server.
- **Related Concepts:** SFTP, SSH.
- **Source:** [RFC 959](https://www.rfc-editor.org/rfc/rfc959)

<a name="hsts"></a>
### HSTS (HTTP Strict Transport Security)
- **Definition:** Instructs browsers to communicate with a website using HTTPS.
- **Context/Example:** A browser automatically upgrades HTTP requests to HTTPS for a known HSTS host.
- **Related Concepts:** HTTP, HTTPS, TLS.
- **Source:** [RFC 6797](https://www.rfc-editor.org/rfc/rfc6797)

<a name="http"></a>
<a name="http-and-https"></a>
### HTTP (Hypertext Transfer Protocol)
- **Definition:** A protocol used to exchange information between web clients and servers.
- **Context/Example:** A browser requests a web page.
- **Related Concepts:** HTTPS, TLS.
- **Source:** [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)

<a name="https"></a>
### HTTPS (Hypertext Transfer Protocol Secure)
- **Definition:** HTTP communication protected by TLS.
- **Context/Example:** Protecting login information sent to a website.
- **Related Concepts:** HTTP, TLS, Encryption.
- **Source:** [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)

<a name="imap"></a>
### IMAP (Internet Message Access Protocol)
- **Definition:** A protocol for accessing and managing email stored on a server.
- **Context/Example:** Synchronizing emails between multiple devices.
- **Related Concepts:** SMTP, POP3.
- **Source:** [RFC 9051](https://www.rfc-editor.org/rfc/rfc9051)

<a name="iot"></a>
### IoT (Internet of Things)
- **Definition:** Physical devices connected to a network that exchange information.
- **Context/Example:** Smart cameras, sensors and smart-home devices.
- **Related Concepts:** MQTT, Network Security.
- **Source:** Lab 7: The Inside Job.

<a name="ip"></a>
### IP (Internet Protocol)
- **Definition:** A protocol used to address and deliver packets between networks.
- **Context/Example:** Routers forward packets using destination IP addresses.
- **Related Concepts:** IPv4, CIDR, NAT.
- **Source:** [RFC 791](https://www.rfc-editor.org/rfc/rfc791)

<a name="ip-spoofing"></a>
### IP Spoofing
- **Definition:** Falsifying the source IP address of a packet.
- **Context/Example:** Network traffic appears to originate from another device.
- **Related Concepts:** IP, UDP Amplification.
- **Source:** [RFC 2827](https://www.rfc-editor.org/rfc/rfc2827)

<a name="ipv4"></a>
### IPv4 (Internet Protocol Version 4)
- **Definition:** A version of IP that uses 32-bit addresses.
- **Context/Example:** 192.0.2.1 is an example address reserved for documentation.
- **Related Concepts:** IP, CIDR, NAT.
- **Source:** [RFC 791](https://www.rfc-editor.org/rfc/rfc791), [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737)

<a name="mac-address"></a>
### MAC Address (Media Access Control Address)
- **Definition:** A link-layer address identifying a network interface.
- **Context/Example:** Ethernet uses MAC addresses to deliver frames locally.
- **Related Concepts:** Ethernet, IP.
- **Source:** [Lecture 07: Computer Networks](L07-Networks#lecture-7)

<a name="mitm"></a>
### MITM (Man-in-the-Middle Attack)
- **Definition:** Intercepting or modifying communication between two parties.
- **Context/Example:** An attacker observes unprotected network communication.
- **Related Concepts:** TLS, HTTPS, Authentication.
- **Source:** [RFC 4949](https://www.rfc-editor.org/rfc/rfc4949)

<a name="mqtt"></a>
### MQTT
- **Definition:** A lightweight publish-subscribe messaging protocol.
- **Context/Example:** A smart-home sensor sends measurements to a broker.
- **Related Concepts:** IoT, MQTT Security.
- **Source:** [Mosquitto Documentation](https://mosquitto.org/documentation/)

<a name="mqtt-security"></a>
### MQTT Security
- **Definition:** Protecting MQTT communication using authentication, permissions and encryption.
- **Context/Example:** Restricting which topics a client can access.
- **Related Concepts:** MQTT, TLS, Access Control.
- **Source:** [Mosquitto Documentation](https://mosquitto.org/documentation/)

<a name="nas"></a>
### NAS (Network-Attached Storage)
- **Definition:** A storage device that provides file access over a network.
- **Context/Example:** Sharing files between computers in a household.
- **Related Concepts:** SMB, FTP.
- **Source:** Lab 7: The Inside Job.

<a name="nat"></a>
### NAT (Network Address Translation)
- **Definition:** Translates IP addresses between networks.
- **Context/Example:** Multiple devices share one public IPv4 address.
- **Related Concepts:** IPv4, CGNAT, Routing.
- **Source:** [RFC 3022](https://www.rfc-editor.org/rfc/rfc3022)

<a name="nat-pmp"></a>
### NAT-PMP (NAT Port Mapping Protocol)
- **Definition:** Allows applications to request automatic port mappings.
- **Context/Example:** An application requests port forwarding from a router.
- **Related Concepts:** NAT, UPnP.
- **Source:** [RFC 6886](https://www.rfc-editor.org/rfc/rfc6886)

<a name="network-scanning"></a>
### Network Scanning
- **Definition:** Identifying active devices, open ports and network services.
- **Context/Example:** Using Nmap to discover devices during Lab 7.
- **Related Concepts:** Nmap, Port Scanning, Host Discovery.
- **Source:** [Nmap Documentation](https://nmap.org/docs.html)

<a name="pop3"></a>
### POP3 (Post Office Protocol Version 3)
- **Definition:** A protocol used to retrieve emails from a server.
- **Context/Example:** Downloading messages to an email client.
- **Related Concepts:** SMTP, IMAP.
- **Source:** [RFC 1939](https://www.rfc-editor.org/rfc/rfc1939)

<a name="rogue-dhcp"></a>
### Rogue DHCP
- **Definition:** An unauthorized DHCP server providing network settings.
- **Context/Example:** A device receives an incorrect gateway or DNS address.
- **Related Concepts:** DHCP, DNS, MITM.
- **Source:** [RFC 3118](https://www.rfc-editor.org/rfc/rfc3118)

<a name="rpki"></a>
### RPKI (Resource Public Key Infrastructure)
- **Definition:** Helps verify which networks are authorized to originate IP address prefixes.
- **Context/Example:** Detecting unauthorized BGP route origins.
- **Related Concepts:** BGP, BGP Hijacking.
- **Source:** [RFC 6480](https://www.rfc-editor.org/rfc/rfc6480)

<a name="rtsp"></a>
### RTSP (Real-Time Streaming Protocol)
- **Definition:** A protocol used to control streaming media sessions.
- **Context/Example:** Controlling a network camera's video stream.
- **Related Concepts:** TCP, UDP, IoT.
- **Source:** [RFC 7826](https://www.rfc-editor.org/rfc/rfc7826)

<a name="sftp"></a>
### SFTP (SSH File Transfer Protocol)
- **Definition:** A file transfer protocol operating over SSH.
- **Context/Example:** Securely transferring files to a remote server.
- **Related Concepts:** SSH, FTP, Encryption.
- **Source:** [OpenSSH SFTP Manual](https://man.openbsd.org/sftp)

<a name="smb"></a>
### SMB (Server Message Block)
- **Definition:** A protocol used to share files, folders and printers over a network.
- **Context/Example:** Accessing a shared network folder.
- **Related Concepts:** NAS, File Sharing.
- **Source:** [Microsoft SMB Documentation](https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview)

<a name="smtp"></a>
### SMTP (Simple Mail Transfer Protocol)
- **Definition:** A protocol used to send and transfer emails.
- **Context/Example:** A mail server delivers outgoing messages.
- **Related Concepts:** IMAP, POP3, TLS.
- **Source:** [RFC 5321](https://www.rfc-editor.org/rfc/rfc5321)

<a name="spf"></a>
### SPF (Sender Policy Framework)
- **Definition:** Identifies servers authorized to send email for a domain.
- **Context/Example:** A receiving mail server checks the sender against an SPF policy.
- **Related Concepts:** SMTP, DKIM, DMARC.
- **Source:** [RFC 7208](https://www.rfc-editor.org/rfc/rfc7208)

<a name="ssh"></a>
### SSH (Secure Shell)
- **Definition:** A protocol providing encrypted remote access and communication.
- **Context/Example:** Securely connecting to a remote server.
- **Related Concepts:** Encryption, Authentication, SFTP.
- **Source:** [RFC 4251](https://www.rfc-editor.org/rfc/rfc4251)

<a name="syn-flood"></a>
### SYN Flood
- **Definition:** A denial-of-service attack using large numbers of incomplete TCP connections.
- **Context/Example:** A server runs out of resources for legitimate connections.
- **Related Concepts:** TCP, SYN Cookies.
- **Source:** [RFC 4987](https://www.rfc-editor.org/rfc/rfc4987)

<a name="tcp"></a>
### TCP (Transmission Control Protocol)
- **Definition:** A connection-oriented protocol providing reliable and ordered data delivery.
- **Context/Example:** TCP establishes connections using a three-way handshake.
- **Related Concepts:** UDP, SYN Flood.
- **Source:** [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293)

<a name="telnet"></a>
### Telnet
- **Definition:** A protocol providing remote text-based communication without encryption by default.
- **Context/Example:** Connecting to a legacy network service.
- **Related Concepts:** SSH, TCP.
- **Source:** [RFC 854](https://www.rfc-editor.org/rfc/rfc854)

<a name="tls"></a>
### TLS (Transport Layer Security)
- **Definition:** Protects network communication using encryption, integrity checks and authentication.
- **Context/Example:** HTTPS uses TLS to protect web traffic.
- **Related Concepts:** HTTPS, Encryption, Certificates.
- **Source:** [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446)

<a name="tor"></a>
### Tor
- **Definition:** A privacy network that routes traffic through multiple relays using layered encryption.
- **Context/Example:** Reducing the ability of network observers to track a user's destination.
- **Related Concepts:** Onion Routing, Privacy, VPN.
- **Source:** [Tor Project](https://www.torproject.org/)

<a name="udp"></a>
### UDP (User Datagram Protocol)
- **Definition:** A connectionless protocol without guaranteed delivery or ordering.
- **Context/Example:** Real-time voice and video communication.
- **Related Concepts:** TCP, DNS, UDP Amplification.
- **Source:** [RFC 768](https://www.rfc-editor.org/rfc/rfc768)

<a name="udp-amplification"></a>
### UDP Amplification
- **Definition:** A denial-of-service attack using spoofed UDP requests that generate larger responses.
- **Context/Example:** A victim receives large amounts of unwanted network traffic.
- **Related Concepts:** UDP, IP Spoofing.
- **Source:** [RFC 4732](https://www.rfc-editor.org/rfc/rfc4732)

<a name="upnp"></a>
### UPnP (Universal Plug and Play)
- **Definition:** Protocols allowing network devices to discover and communicate automatically.
- **Context/Example:** An application automatically requests port forwarding.
- **Related Concepts:** NAT, IoT, NAT-PMP.
- **Source:** [Lecture 07: Computer Networks](L07-Networks#lecture-7)

<a name="vpn"></a>
### VPN (Virtual Private Network)
- **Definition:** Creates a protected logical connection across another network.
- **Context/Example:** Securely accessing university network resources remotely.
- **Related Concepts:** Encryption, Authentication, Tunnelling.
- **Source:** [NIST VPN Guidelines](https://csrc.nist.gov/pubs/sp/800/77/r1/final)

<a name="arp"></a>
### ARP (Address Resolution Protocol)
- **Definition:** Maps IPv4 addresses to MAC addresses on a local network.
- **Context/Example:** A computer discovers the MAC address of its router.
- **Related Concepts:** IP, MAC Address, ARP Poisoning.
- **Source:** Lecture 07: Computer Networks Part 1, slide 19.

<a name="arp-poisoning"></a>
### ARP Poisoning
- **Definition:** Sending false ARP information to redirect local network traffic.
- **Context/Example:** An attacker impersonates the default gateway.
- **Related Concepts:** ARP, MITM, Dynamic ARP Inspection.
- **Source:** Lecture 07: Computer Networks Part 1, slide 20.

<a name="mac-flooding"></a>
### MAC Flooding
- **Definition:** Overloading a switch's MAC address table with fake addresses.
- **Context/Example:** A vulnerable switch may begin flooding traffic to multiple ports.
- **Related Concepts:** Switch, MAC Address, Port Security.
- **Source:** Lecture 07: Computer Networks Part 1, slide 20.

<a name="rogue-access-point"></a>
### Rogue Access Point
- **Definition:** An unauthorized wireless access point.
- **Context/Example:** A fake public Wi-Fi network collects user information.
- **Related Concepts:** Wi-Fi, MITM, Phishing.
- **Source:** Lecture 07: Computer Networks Part 1, slide 22.

<a name="deauthentication"></a>
### Deauthentication
- **Definition:** An attack that disconnects wireless devices from an access point using forged management frames.
- **Context/Example:** A user's Wi-Fi connection is repeatedly interrupted.
- **Related Concepts:** Wi-Fi, DoS, Jamming.
- **Source:** Lecture 07: Computer Networks Part 1, slide 23.

<a name="badusb"></a>
### BadUSB
- **Definition:** A malicious USB device that impersonates another type of device.
- **Context/Example:** A USB drive behaves like a keyboard and enters unwanted commands.
- **Related Concepts:** USB, Physical Security, Device Trust.
- **Source:** Lecture 07: Computer Networks Part 1, slide 24.

<a name="802-1x"></a>
### 802.1X
- **Definition:** A standard for authenticating devices or users before granting network access.
- **Context/Example:** A network switch requires authentication before allowing a connection.
- **Related Concepts:** Authentication, Access Control, Network Security.
- **Source:** Lecture 07: Computer Networks Part 1, slide 25.

<a name="dynamic-arp-inspection"></a>
### Dynamic ARP Inspection
- **Definition:** A switch security feature that validates ARP messages.
- **Context/Example:** A switch rejects fraudulent ARP replies.
- **Related Concepts:** ARP, ARP Poisoning, Switch.
- **Source:** Lecture 07: Computer Networks Part 1, slide 25.

<a name="longest-prefix-match"></a>
### Longest Prefix Match
- **Definition:** A routing rule that selects the most specific matching network prefix.
- **Context/Example:** A matching /24 route is preferred over a /8 route.
- **Related Concepts:** CIDR, Routing, BGP.
- **Source:** Lecture 07: Computer Networks Part 2, slide 16.

<a name="syn-cookies"></a>
### SYN Cookies
- **Definition:** A defence against SYN flooding that avoids storing connection state until the handshake is completed.
- **Context/Example:** A server continues accepting legitimate connections during a SYN flood.
- **Related Concepts:** TCP, SYN Flood, DoS.
- **Source:** Lecture 07: Computer Networks Part 2, slide 22.

## Web Security

<a name="api"></a>
### API (Application Programming Interface)
- **Definition:** An interface allowing software applications to communicate.
- **Context/Example:** A website requests information from a server.
- **Related Concepts:** HTTP, JSON, BOLA.
- **Source:** [MDN API](https://developer.mozilla.org/en-US/docs/Glossary/API)

<a name="attribute-injection"></a>
### Attribute Injection
- **Definition:** Untrusted input changes the structure of an HTML attribute.
- **Context/Example:** Unsafe HTML generation introduces unintended attribute content.
- **Related Concepts:** HTML, XSS, Output Encoding.
- **Source:** [OWASP XSS Prevention](L08-Web-Security#xss-prevention)

<a name="bola"></a>
### BOLA (Broken Object Level Authorization)
- **Definition:** An API fails to check whether a user may access a requested object.
- **Context/Example:** A user accesses another user's record.
- **Related Concepts:** API, IDOR, Authorization.
- **Source:** [OWASP API Security](L08-Web-Security#owasp-api-security)

<a name="broken-authentication"></a>
### Broken Authentication
- **Definition:** Weaknesses in authentication or session management.
- **Context/Example:** An application accepts an unauthorized authentication token.
- **Related Concepts:** Sessions, MFA, Tokens.
- **Source:** [OWASP Top 10](L08-Web-Security#owasp-top-10)

<a name="client-side-secret-exposure"></a>
### Client-Side Secret Exposure
- **Definition:** Sensitive information is exposed through client-side code.
- **Context/Example:** A signing secret is stored in public JavaScript.
- **Related Concepts:** JavaScript, HMAC, Information Disclosure.
- **Source:** [OWASP Secrets Management](L08-Web-Security#secrets-management), Lab 8.

<a name="csp"></a>
### CSP (Content Security Policy)
- **Definition:** A browser security policy restricting permitted content and scripts.
- **Context/Example:** A website restricts which scripts can execute.
- **Related Concepts:** XSS, HTTP Headers.
- **Source:** [MDN CSP](L08-Web-Security#csp)

<a name="csrf"></a>
### CSRF (Cross-Site Request Forgery)
- **Definition:** Tricks a user's browser into performing an unwanted authenticated request.
- **Context/Example:** A logged-in user unknowingly submits an unwanted request.
- **Related Concepts:** Cookies, SameSite, Authentication.
- **Source:** [OWASP CSRF Prevention](L08-Web-Security#csrf-prevention)

<a name="dom-xss"></a>
### DOM XSS
- **Definition:** XSS caused by unsafe processing of input in client-side JavaScript.
- **Context/Example:** JavaScript inserts untrusted content into an unsafe HTML location.
- **Related Concepts:** JavaScript, DOM, XSS.
- **Source:** [OWASP XSS Prevention](L08-Web-Security#xss-prevention)

<a name="httponly"></a>
### HttpOnly
- **Definition:** A cookie attribute preventing direct JavaScript access to a cookie.
- **Context/Example:** JavaScript cannot directly read a protected session cookie.
- **Related Concepts:** Cookies, XSS, Sessions.
- **Source:** [MDN Cookies](L08-Web-Security#cookies)

<a name="idor"></a>
### IDOR (Insecure Direct Object Reference)
- **Definition:** Unauthorized access to objects through user-controlled identifiers.
- **Context/Example:** A user accesses another account's records.
- **Related Concepts:** BOLA, Authorization, Access Control.
- **Source:** [OWASP IDOR Prevention](L08-Web-Security#idor-prevention), Lab 8.

<a name="information-disclosure"></a>
### Information Disclosure
- **Definition:** Unintended exposure of sensitive information.
- **Context/Example:** HTML comments or debug messages reveal confidential information.
- **Related Concepts:** Debugging, Source Code, Secrets.
- **Source:** [PortSwigger](L08-Web-Security#portswigger), Lab 8.

<a name="insecure-deserialization"></a>
### Insecure Deserialization
- **Definition:** Unsafe reconstruction of objects from untrusted serialized data.
- **Context/Example:** An application processes an unsafe serialized object.
- **Related Concepts:** Serialization, RCE, Input Validation.
- **Source:** [OWASP Deserialization Prevention](L08-Web-Security#deserialization-prevention)

<a name="jwt"></a>
### JWT (JSON Web Token)
- **Definition:** A compact format used to represent claims between parties.
- **Context/Example:** A signed token contains a user's identity information.
- **Related Concepts:** Authentication, JSON, Signatures.
- **Source:** [RFC 7519](L08-Web-Security#rfc-7519)

<a name="lfi"></a>
### LFI (Local File Inclusion)
- **Definition:** A vulnerability allowing an application to include unintended local files.
- **Context/Example:** An application includes a file outside its intended resources.
- **Related Concepts:** Path Traversal, File Access.
- **Source:** [OWASP WSTG](L08-Web-Security#owasp-wstg), Lab 8.

<a name="mass-assignment"></a>
### Mass Assignment
- **Definition:** An application accepts fields that users should not be allowed to modify.
- **Context/Example:** A profile update incorrectly accepts administrative fields.
- **Related Concepts:** API, Authorization, Input Validation.
- **Source:** [OWASP Mass Assignment](L08-Web-Security#mass-assignment), Lab 8.

<a name="mfa"></a>
### MFA (Multi-Factor Authentication)
- **Definition:** Authentication using multiple independent factor types.
- **Context/Example:** Using a password and a hardware security key.
- **Related Concepts:** Authentication, Passkeys.
- **Source:** [OWASP MFA](L08-Web-Security#mfa)

<a name="oauth-20"></a>
### OAuth 2.0
- **Definition:** A framework allowing applications to receive delegated access.
- **Context/Example:** An application receives limited access to another service.
- **Related Concepts:** OIDC, Access Tokens, PKCE.
- **Source:** [RFC 6749](L08-Web-Security#rfc-6749)

<a name="oidc"></a>
### OIDC (OpenID Connect)
- **Definition:** An authentication layer built on OAuth 2.0.
- **Context/Example:** Signing into a website using an identity provider.
- **Related Concepts:** OAuth, SSO, Authentication.
- **Source:** [OpenID Connect](L08-Web-Security#openid-connect)

<a name="owasp"></a>
### OWASP (Open Worldwide Application Security Project)
- **Definition:** An organization providing application security guidance and resources.
- **Context/Example:** Developers use the OWASP Top 10 to understand common security risks.
- **Related Concepts:** Web Security, Vulnerabilities.
- **Source:** [OWASP Top 10](L08-Web-Security#owasp-top-10)

<a name="parameterized-queries"></a>
### Parameterized Queries
- **Definition:** Database queries that separate SQL instructions from user input.
- **Context/Example:** A database driver treats user input as data rather than SQL instructions.
- **Related Concepts:** SQL Injection, Databases.
- **Source:** [OWASP SQL Injection Prevention](L08-Web-Security#sql-injection-prevention)

<a name="passkeys"></a>
### Passkeys
- **Definition:** Authentication credentials based on public-key cryptography.
- **Context/Example:** Signing into an account using a device-protected credential.
- **Related Concepts:** WebAuthn, Authentication.
- **Source:** [FIDO Alliance](L08-Web-Security#passkeys)

<a name="password-hashing"></a>
### Password Hashing
- **Definition:** Protecting stored passwords using suitable one-way password-hashing algorithms.
- **Context/Example:** Using Argon2id with a unique salt.
- **Related Concepts:** Salt, Hashing, Authentication.
- **Source:** [OWASP Password Storage](L08-Web-Security#password-storage)

<a name="path-traversal"></a>
### Path Traversal
- **Definition:** Accessing files outside an intended directory through unsafe path handling.
- **Context/Example:** A download feature fails to restrict file access.
- **Related Concepts:** LFI, File Permissions.
- **Source:** [OWASP WSTG](L08-Web-Security#owasp-wstg), Lab 8.

<a name="pkce"></a>
### PKCE (Proof Key for Code Exchange)
- **Definition:** An OAuth mechanism protecting authorization code redemption.
- **Context/Example:** A client proves that it initiated an authorization request.
- **Related Concepts:** OAuth, OIDC.
- **Source:** [RFC 7636](L08-Web-Security#rfc-7636)

<a name="rce"></a>
### RCE (Remote Code Execution)
- **Definition:** Unauthorized execution of code on a remote system.
- **Context/Example:** A vulnerable application executes unintended instructions.
- **Related Concepts:** Injection, Deserialization.
- **Source:** [OWASP Top 10](L08-Web-Security#owasp-top-10)

<a name="reflected-xss"></a>
### Reflected XSS
- **Definition:** XSS where unsafe input is immediately returned in a web response.
- **Context/Example:** A search page displays input without safe output encoding.
- **Related Concepts:** XSS, HTML, Output Encoding.
- **Source:** [OWASP XSS Prevention](L08-Web-Security#xss-prevention), Lab 8.

<a name="robots-txt"></a>
### robots.txt
- **Definition:** A public file containing instructions for web crawlers.
- **Context/Example:** A website asks search engines not to crawl certain pages.
- **Related Concepts:** Information Disclosure, Web Crawlers.
- **Source:** [RFC 9309](L08-Web-Security#rfc-9309), Lab 8.

<a name="samesite"></a>
### SameSite
- **Definition:** A cookie attribute controlling when cookies are sent in cross-site requests.
- **Context/Example:** A browser restricts cookies during certain cross-site requests.
- **Related Concepts:** Cookies, CSRF.
- **Source:** [MDN Cookies](L08-Web-Security#cookies)

<a name="secure-cookie"></a>
### Secure Cookie
- **Definition:** A cookie configured to be transmitted over secure connections.
- **Context/Example:** A session cookie is sent over HTTPS.
- **Related Concepts:** TLS, HTTPS, Cookies.
- **Source:** [MDN Cookies](L08-Web-Security#cookies)

<a name="serialization"></a>
### Serialization
- **Definition:** Converting an object into a format suitable for storage or transmission.
- **Context/Example:** Converting application data into JSON.
- **Related Concepts:** JSON, Deserialization.
- **Source:** [OWASP Deserialization Prevention](L08-Web-Security#deserialization-prevention)

<a name="session-cookie"></a>
### Session Cookie
- **Definition:** A cookie used to associate requests with an application session.
- **Context/Example:** A website remembers that a user is logged in.
- **Related Concepts:** Authentication, HttpOnly, SameSite.
- **Source:** [OWASP Session Management](L08-Web-Security#session-management)

<a name="sql-injection"></a>
### SQL Injection (SQLi)
- **Definition:** A vulnerability where untrusted input changes the meaning of an SQL query.
- **Context/Example:** An unsafe search function returns unintended database records.
- **Related Concepts:** Databases, Parameterized Queries.
- **Source:** [OWASP SQL Injection Prevention](L08-Web-Security#sql-injection-prevention), Lab 8.

<a name="ssrf"></a>
### SSRF (Server-Side Request Forgery)
- **Definition:** A vulnerability allowing untrusted input to influence requests made by a server.
- **Context/Example:** A server contacts an unintended internal resource.
- **Related Concepts:** HTTP, APIs, Network Isolation.
- **Source:** [OWASP SSRF Prevention](L08-Web-Security#ssrf-prevention)

<a name="sso"></a>
### SSO (Single Sign-On)
- **Definition:** Authentication through a shared system used by multiple applications.
- **Context/Example:** Using one account to access several services.
- **Related Concepts:** OIDC, Authentication.
- **Source:** [OpenID Connect](L08-Web-Security#openid-connect)

<a name="stored-xss"></a>
### Stored XSS
- **Definition:** XSS where unsafe content is stored and later displayed to users.
- **Context/Example:** A website displays an improperly handled user comment.
- **Related Concepts:** XSS, Databases, Output Encoding.
- **Source:** [OWASP XSS Prevention](L08-Web-Security#xss-prevention), Lab 8.

<a name="token-forgery"></a>
### Token Forgery
- **Definition:** Creating or modifying a token that is incorrectly accepted as authentic.
- **Context/Example:** An exposed signing key compromises authentication tokens.
- **Related Concepts:** JWT, HMAC, Authentication.
- **Source:** [OWASP Session Management](L08-Web-Security#session-management), Lab 8.

<a name="webauthn"></a>
### WebAuthn (Web Authentication)
- **Definition:** A web standard supporting public-key authentication.
- **Context/Example:** A browser uses an authenticator to sign a server challenge.
- **Related Concepts:** Passkeys, Public-Key Cryptography.
- **Source:** [W3C WebAuthn](L08-Web-Security#webauthn)

<a name="xss"></a>
### XSS (Cross-Site Scripting)
- **Definition:** A vulnerability allowing unintended scripts to execute in a user's browser.
- **Context/Example:** Unsafe handling of user input introduces executable browser content.
- **Related Concepts:** Stored XSS, Reflected XSS, CSP.
- **Source:** [OWASP XSS Prevention](L08-Web-Security#xss-prevention), Lab 8.

<a name="context-aware-encoding"></a>
### Context-Aware Encoding
- **Definition:** Encoding untrusted data according to where it appears in a web page.
- **Context/Example:** HTML special characters are displayed as text instead of executable code.
- **Related Concepts:** XSS, HTML, Output Encoding.
- **Source:** Lecture 08: Web Security, slide 17.

<a name="bearer-token"></a>
### Bearer Token
- **Definition:** A token that grants access to whoever possesses it.
- **Context/Example:** An application uses an access token to request protected API resources.
- **Related Concepts:** OAuth, JWT, Authentication.
- **Source:** Lecture 08: Web Security, slide 23.

<a name="oauth-scope"></a>
### OAuth Scope
- **Definition:** Defines the permissions granted to an application through OAuth.
- **Context/Example:** An application receives permission to read files but not delete them.
- **Related Concepts:** OAuth, Authorization, Least Privilege.
- **Source:** Lecture 08: Web Security, slide 20.

<a name="consent-phishing"></a>
### Consent Phishing
- **Definition:** Tricking a user into granting permissions to a malicious application.
- **Context/Example:** A user approves an application that requests access to their files.
- **Related Concepts:** OAuth, Phishing, Consent.
- **Source:** Lecture 08: Web Security, slide 22.

<a name="sender-constrained-token"></a>
### Sender-Constrained Token
- **Definition:** An access token bound to a particular client or cryptographic key.
- **Context/Example:** A stolen token cannot be used without proving possession of the associated key.
- **Related Concepts:** OAuth, Bearer Token, Cryptography.
- **Source:** Lecture 08: Web Security, slide 23.

<a name="security-by-obscurity"></a>
### Security by Obscurity
- **Definition:** Relying on hiding information instead of implementing proper security controls.
- **Context/Example:** Hiding an administrative URL without requiring authorization.
- **Related Concepts:** Access Control, Attack Surface, robots.txt.
- **Source:** Lecture 08: Web Security, slide 26.

## Artificial Intelligence and Machine Learning

### AI (Artifical intelligence)
- **Definition:** A field in computer science for developing systems that can process input and make decisions based on processing. 
- **Context/Example:** Recognizing images, generating text or making decisions based on collected data.
- **Related Concepts:** Machine Learning, Deep Learning, LLM.
- **Source:** Lecture 13: AI Agents.

### Machine Learning (ML)
- **Definition:** A subset of AI in which computer systems learn patterns from data rather than relying entirely on explicitly programmed rules.
- **Context/Example:** Training a model to classify emails as legitimate or spam.
- **Related Concepts:** AI, Deep Learning, Training Data.
- **Source:** Lecture 13: AI Agents.

### Deep learning (DL)
- **Definition:** A subset of machine learning that uses neural networks with multiple layers to learn complex patterns.
- **Context/Example:** Recognizing objects in photographs or processing natural language.
- **Related Concepts:** Machine Learning, Neural Networks, LLM.
- **Source:** Lecture 13: AI Agents.

### Large Language Model (LLM)
- **Definition:** An AI model trained on large quantities of data to process and generate language by predicting tokens.
- **Context/Example:** ChatGPT generating an explanation of a programming concept.
- **Related Concepts:** Deep Learning, Tokenization, Generative AI.
- **Source:** Lecture 13: AI Agents.

### Reinforcement Learning (RL)
- **Definition:** A machine learning technique where a system learns which actions to perform through rewards and penalties.
- **Context/Example:** Training an AI to play a game by rewarding successful decisions.
- **Related Concepts:** Machine Learning, Feedback Learning, RLHF.
- **Source:** Lecture 13: AI Agents.

## AI Training and Data

### Training Data
- **Definition:** Information used during the training process to teach an AI model patterns and relationships.
- **Context/Example:** Training an LLM using books, websites, source code and public records.
- **Related Concepts:** Machine Learning, Data Annotation, Fine-Tuning.
- **Source:** Lecture 13: AI Agents.

### Data Annotation
- **Definition:** The process of labeling, categorizing or evaluating data to make it useful for AI training.
- **Context/Example:** A language specialist identifying incorrect Icelandic translations produced by an AI model.
- **Related Concepts:** Training Data, HITL, Supervised Learning.
- **Source:** Lecture 13: AI Agents.

### Reinforcement Learning from Human Feedback (RLHF)
- **Definition:** A training technique that uses human feedback to guide an AI model towards preferred behavior.
- **Context/Example:** Human reviewers rank model responses according to their quality and helpfulness.
- **Related Concepts:** Reinforcement Learning, Human in the Loop, AI Alignment.
- **Source:** Lecture 13: AI Agents.

### Human in the Loop (HITL)
- **Definition:** An approach where humans participate in the training, evaluation or operation of an automated system.
- **Context/Example:** A human reviewing an AI-generated decision before it is approved.
- **Related Concepts:** RLHF, Data Annotation, Human Oversight.
- **Source:** Lecture 13: AI Agents.

### A/B Testing
- **Definition:** A method of comparing two versions of a system or response to determine which performs better.
- **Context/Example:** Presenting two AI-generated answers to human reviewers and recording which answer they prefer.
- **Related Concepts:** HITL, Model Evaluation, Feedback Learning.
- **Source:** Lecture 13: AI Agents.

## AI Agents and Automation

### AI Agent
- **Definition:** A system in which an AI model dynamically determines the actions and control flow of an application.
- **Context/Example:** An AI agent selecting appropriate tools to complete a software development task.
- **Related Concepts:** LLM, Agent Loop, Agent Autonomy.
- **Source:** Lecture 13: AI Agents.

### Agent Harness
- **Definition:** The software infrastructure surrounding an AI model that manages its tools, memory, execution and interactions with its environment.
- **Context/Example:** A harness providing a coding agent with controlled access to files and testing tools.
- **Related Concepts:** AI Agent, Agent Loop, MCP.
- **Source:** Lecture 13: AI Agents.

### Agent Autonomy
- **Definition:** The degree to which an AI agent can make decisions and perform tasks independently of human intervention.
- **Context/Example:** A chatbot answering individual questions has less autonomy than an agent independently completing tasks.
- **Related Concepts:** AI Agent, Human Oversight, Automation.
- **Source:** Lecture 13: AI Agents.

#### Level 1: Chatbot
- **Definition:** An AI system that responds to user questions without independently using external tools.
- **Context/Example:** A basic chatbot explaining a cybersecurity concept.
- **Related Concepts:** LLM, Agent Autonomy.
- **Source:** Lecture 13: AI Agents.

#### Level 2: Tool-User
- **Definition:** An AI agent capable of calling external tools when required by a user request.
- **Context/Example:** An AI assistant using a search engine to retrieve information.
- **Related Concepts:** Tool Calling, MCP, Agent Autonomy.
- **Source:** Lecture 13: AI Agents.

#### Level 3: Task Solver
- **Definition:** An AI agent capable of independently completing a predefined task through multiple actions.
- **Context/Example:** A coding agent fixing a programming error and running unit tests.
- **Related Concepts:** Coding Agents, Agent Loop, Automation.
- **Source:** Lecture 13: AI Agents.

#### Level 4: Autonomous Agent
- **Definition:** An AI agent capable of establishing goals and performing tasks proactively with limited human intervention.
- **Context/Example:** An agent periodically checking outstanding tasks and notifying its user when attention is required.
- **Related Concepts:** Agent Autonomy, Agent Loop, Automation.
- **Source:** Lecture 13: AI Agents.

#### Level 5: Self-Improving Agent
- **Definition:** An AI agent designed to improve its own capabilities or behavior over time.
- **Context/Example:** An agent evaluating its previous performance and adjusting its working methods.
- **Related Concepts:** Autonomous Agents, Feedback Learning.
- **Source:** Lecture 13: AI Agents.

### Coding Agents
- **Definition:** AI agents designed to perform software development tasks such as writing, modifying, debugging and testing code.
- **Context/Example:** An agent examining a code repository and proposing a bug fix.
- **Related Concepts:** AI Agent, Agent Harness, Software Development.
- **Source:** Lecture 13: AI Agents.

### Multi-Agent Systems
- **Definition:** Systems containing multiple agents that cooperate or perform specialized tasks towards a shared objective.
- **Context/Example:** One agent plans software changes while another reviews and tests them.
- **Related Concepts:** AI Agent, Agent Harness, Shared State.
- **Source:** Lecture 13: AI Agents.

### Agent Loop
- **Definition:** A repeated execution process where an AI model selects actions, receives results and determines what to do next.
- **Context/Example:** A coding agent repeatedly modifies and tests a program until the assigned task is completed.
- **Related Concepts:** AI Agent, Tool Calling, Agent Harness.
- **Source:** Lecture 13: AI Agents.

## Tokens and Computational Resources

### Tokenization
- **Definition:** The process of dividing text into smaller units called tokens that an AI model can process.
- **Context/Example:** A sentence being divided into words, parts of words and punctuation.
- **Related Concepts:** LLM, Input Tokens, Output Tokens.
- **Source:** Lecture 13: AI Agents.

### Input Tokens
- **Definition:** Tokens representing the information supplied to an AI model for processing.
- **Context/Example:** The tokens representing a user's question and relevant conversation history.
- **Related Concepts:** Tokenization, Context Window, Output Tokens.
- **Source:** Lecture 13: AI Agents.

### Output Tokens
- **Definition:** Tokens generated by an AI model while processing a request and producing a response.
- **Context/Example:** The tokens generated when an AI assistant writes an explanation.
- **Related Concepts:** Tokenization, Input Tokens, LLM.
- **Source:** Lecture 13: AI Agents.

### Token Usage and Computational Costs
- **Definition:** The measurement of tokens processed and generated by an AI model as an approximate indicator of resource consumption.
- **Context/Example:** AI providers using token counts to determine usage costs, monitor demand and detect excessive looping.
- **Related Concepts:** Input Tokens, Output Tokens, GPU, Agent Loop.
- **Source:** Lecture 13: AI Agents.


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


## OSINT, OPSEC & Networks (Part 1)

<a name=802.1X></a>
### 802.1X
* **Definition:** A network access control standard that requires a device to authenticate at a switch port or wireless access point before being granted local network access.
* **Context/Example:** Prevents someone from unplugging a classroom workstation's Ethernet cable, plugging in a personal laptop, and immediately accessing the internal LAN.
* **Related Concepts:** Switch, Port Security, Authentication, Layer 2.
* **Source:** Lecture 06b: Computer Networks (Part 1).

<a name=ARP></a>
### ARP (Address Resolution Protocol)
* **Definition:** A local-link protocol that resolves an IPv4 address to a hardware MAC address by broadcasting a query on the LAN without built-in authentication.
* **Context/Example:** A host asks "Who has 192.168.1.1?" and caches whichever reply arrives.
* **Related Concepts:** MAC Address, ARP Poisoning, Dynamic ARP Inspection (DAI).
* **Source:** Lecture 06b: Computer Networks (Part 1).

<a name=ARP_Poisoning></a>
### ARP Poisoning
* **Definition:** A Layer 2 Man-in-the-Middle attack in which an attacker sends unsolicited ARP replies to associate their MAC address with another host's IP address (such as the default gateway).
* **Context/Example:** Victim traffic intended for the router is redirected through the attacker's machine, enabling interception or modification.
* **Related Concepts:** ARP, MITM, Dynamic ARP Inspection (DAI).
* **Source:** Lecture 06b: Computer Networks (Part 1).

<a name=BadUSB></a>
### BadUSB
* **Definition:** A physical-layer attack in which a USB device disguises itself as a trusted Human Interface Device (such as a keyboard) to inject keystrokes and execute commands automatically when plugged in.
* **Context/Example:** Dropping modified USB flash drives in a company parking lot hoping an employee plugs one into a work computer.
* **Related Concepts:** Physical Layer, Implicit Trust, Least Privilege.
* **Source:** Lecture 06b: Computer Networks (Part 1).

<a name=CT></a>
### Certificate Transparency (CT)
* **Definition:** A public logging framework requiring publicly trusted Certificate Authorities to record every issued TLS certificate in an append-only log.
* **Context/Example:** Searching `%.target.is` on `crt.sh` reveals subdomains and internal or staging hostnames passively without sending packets to the target.
* **Related Concepts:** OSINT, TLS, Certificate Authority, Passive Reconnaissance.
* **Source:** Lecture 06a: Open Source Intelligence (OSINT).

<a name=Deauthentication_Attack></a>
### Deauthentication Attack
* **Definition:** A wireless Layer 2 attack that sends spoofed deauthentication management frames to disconnect clients from a legitimate Wi-Fi access point.
* **Context/Example:** Used to disrupt connectivity, force clients to reconnect so a handshake can be captured, or steer clients toward a rogue access point with the same SSID.
* **Related Concepts:** Rogue Access Point, Wi-Fi (802.11), Denial of Service.
* **Source:** Lecture 06b: Computer Networks (Part 1).

<a name=Doxing></a>
### Doxing
* **Definition:** The practice of aggregating disparate publicly available data points to uncover and publish an individual's real-world identity, address, or private details, typically to intimidate or endanger them.
* **Context/Example:** Combining a username, forum posts, and image EXIF data to locate a target's home address.
* **Related Concepts:** OSINT, OPSEC, Metadata.
* **Source:** Lecture 06a: Open Source Intelligence (OSINT).

<a name=Dynamic_ARP></a>
### Dynamic ARP Inspection (DAI)
* **Definition:** A switch security control that validates ARP packets against a trusted IP-to-MAC binding table and drops forged ARP replies.
* **Context/Example:** Mitigates ARP poisoning on managed enterprise switches.
* **Related Concepts:** ARP, ARP Poisoning, Switch, Port Security.
* **Source:** Lecture 06b: Computer Networks (Part 1).

<a name=EXIF></a>
### EXIF Metadata
* **Definition:** Exchangeable Image File Format metadata embedded inside image files, which can include camera model, timestamps, and GPS coordinates.
* **Context/Example:** Running `exiftool` on an unsanitised photo reveals when and where it was taken.
* **Related Concepts:** OSINT, Metadata, Geolocation, Document Sanitation.
* **Source:** Lecture 06a: Open Source Intelligence (OSINT).

<a name=Google_Dorking></a>
### Google Dorking
* **Definition:** Using advanced search engine operators to filter public search indexes for specific domains, file types, or unintentionally exposed directories.
* **Context/Example:** Querying `site:linkedin.com "project manager"`, `filetype:pdf "confidential"`, or `intitle:"index of"`.
* **Related Concepts:** OSINT, Passive Reconnaissance, Information Disclosure.
* **Source:** Lecture 06a: Open Source Intelligence (OSINT).

<a name=MAC_Flooding></a>
### MAC Flooding
* **Definition:** A Layer 2 attack that overwhelms a switch's MAC address table with forged source MAC addresses, forcing the switch to fail open and broadcast frames to all ports.
* **Context/Example:** Allows an attacker connected to one switch port to sniff traffic intended for other ports on the LAN.
* **Related Concepts:** Switch, Port Security, Fail-Safe Defaults.
* **Source:** Lecture 06b: Computer Networks (Part 1).

<a name=OPSEC></a>
### OPSEC (Operational Security)
* **Definition:** The process of protecting individual pieces of information that, if combined, could reveal an investigator's or organization's identity, location, or intentions.
* **Context/Example:** Using an isolated VM or Tails OS with a dedicated browser and never logging into personal accounts during an investigation.
* **Related Concepts:** OSINT, Reciprocal Surveillance, Sock Puppet, Tails OS.
* **Source:** Lecture 06a: Open Source Intelligence (OSINT).

<a name=OSINT></a>
### OSINT (Open Source Intelligence)
* **Definition:** The practice of collecting, analyzing, and making decisions on information that is publicly available (free or sold) and legally accessible, without hacking or stealing restricted data.
* **Context/Example:** Mapping an organization's mail provider and SaaS suppliers from public DNS `MX` and `TXT/SPF` records.
* **Related Concepts:** OPSEC, Passive Reconnaissance, Grey Literature, Google Dorking.
* **Source:** Lecture 06a: Open Source Intelligence (OSINT).

<a name=Packet_Switching></a>
### Packet Switching
* **Definition:** A network delivery method in which data is broken into packets that may traverse different routes across interconnected networks and are reassembled at the destination.
* **Context/Example:** Packets from the same stream can follow different paths between Autonomous Systems before reaching the receiver.
* **Related Concepts:** Router, Autonomous System, Internet Protocol.
* **Source:** Lecture 06b: Computer Networks (Part 1).

<a name=Port_Security></a>
### Port Security
* **Definition:** A switch feature that restricts the number of MAC addresses a physical port is permitted to learn, preventing MAC table exhaustion.
* **Context/Example:** Mitigates MAC flooding attacks on managed LAN switches.
* **Related Concepts:** Switch, MAC Flooding, 802.1X.
* **Source:** Lecture 06b: Computer Networks (Part 1).

<a name=Reciprocal_Surveillance></a>
### Reciprocal Surveillance
* **Definition:** The risk that a target under investigation monitors its own server logs (IP address, User-Agent, Referrer) and detects who is looking at its systems and from where.
* **Context/Example:** Visiting a target's web server directly from a home IP reveals the investigator's network address in the target's access logs.
* **Related Concepts:** OPSEC, OSINT, Tails OS, VPN.
* **Source:** Lecture 06a: Open Source Intelligence (OSINT).

<a name=Rogue_Access_Point></a>
### Rogue Access Point
* **Definition:** An unauthorized wireless access point—often mimicking a legitimate public or corporate SSID—set up to intercept, monitor, or manipulate client traffic.
* **Context/Example:** Parking near a café and broadcasting a hotspot named `Starbucks-Guest` to capture cleartext credentials or spoof DNS.
* **Related Concepts:** Deauthentication Attack, Evil Twin, VPN.
* **Source:** Lecture 06b: Computer Networks (Part 1).

<a name=Sock_Puppet></a>
### Sock Puppet
* **Definition:** A fabricated online persona (often with an AI-generated photo and isolated browser profile) used during OSINT investigations so target platforms do not notify the target of the investigator's real identity.
* **Context/Example:** Preventing LinkedIn from alerting a target that a real employee viewed their profile (note: sock puppets are prohibited in passive-only Lab 6).
* **Related Concepts:** OPSEC, OSINT, Cross-Contamination.
* **Source:** Lecture 06a: Open Source Intelligence (OSINT).

<a name=Tails_OS>
### Tails OS
* **Definition:** An amnesic live operating system booted from a USB stick that leaves no trace on the host machine and routes all network traffic through Tor.
* **Context/Example:** Used for high-OPSEC investigations where host isolation and IP masking are required.
* **Related Concepts:** OPSEC, Tor, Virtualization.
* **Source:** Lecture 06a: Open Source Intelligence (OSINT).

<a name=Router></a>
### Router
* **Definition:** A Layer 3 network device that forwards packets between different networks using destination IP addresses and a forwarding table.
* **Context/Example:** Looks up the next hop for a packet using longest prefix match rather than storing the entire path across the Internet.
* **Related Concepts:** IP, Routing, Longest Prefix Match, Switch.
* **Source:** Lecture 06b: Computer Networks (Part 1), slide 5.

<a name=HomeRouter></a>
### Home Router
* **Definition:** A consumer networking device that combines a switch, wireless access point (AP), router, NAT, and firewall into a single unit.
* **Context/Example:** Connects a home LAN (laptops, phones, printers) to an ISP and the wider Internet.
* **Related Concepts:** Switch, Router, NAT, Firewall.
* **Source:** Lecture 06b: Computer Networks (Part 1), slide 5.

<a name=Switch></a>
### Switch
* **Definition:** A Layer 2 network device that forwards frames only to the specific physical port associated with the destination MAC address.
* **Context/Example:** Uses a MAC address table to isolate LAN traffic per port unless overwhelmed by a MAC flooding attack, which causes it to fail open and broadcast to all ports.
* **Related Concepts:** MAC Address, MAC Flooding, Port Security, Dynamic ARP Inspection.
* **Source:** Lecture 06b: Computer Networks (Part 1), slide 5.

<a name=Socket></a>
### Socket
* **Definition:** The combination of an IP address and a port number identifying one communication endpoint for an application connection.
* **Context/Example:** A web server listening on `10.137.0.5:80` or `ss -tunlp` displaying active listening sockets on a host.
* **Related Concepts:** IP, Port, TCP, UDP.
* **Source:** Lecture 06b: Computer Networks (Part 1), slide 11.

<a name=TechStack_and_Fingerprint></a>
### Technology Stack Fingerprinting
* **Definition:** Passive OSINT techniques used to identify the software, frameworks, and versions a target runs based on what it publicly serves. * **Context/Example:** Inspecting HTTP response headers (`Server`, `X-Powered-By`, cookie names), HTML (`generator` meta tags, `/wp-content/`, `/static/js/`), `Wappalyzer` output, or job ads (e.g., "expert in AWS").
* **Related Concepts:** OSINT, Passive Reconnaissance, Attack Surface.
* **Source:** Lecture 06a: Open Source Intelligence (OSINT), slide 18.

<a name=AS></a>
### Autonomous System (AS)
* **Definition:** An independently operated network (or collection of IP networks) on the Internet that exchanges routing information with other networks.
* **Context/Example:** Internet Service Providers (ISPs) and large organizations operate as Autonomous Systems interconnected via Internet eXchanges (IXs) and peering/transit links using BGP.
* **Related Concepts:** Internet eXchange (IX), BGP, Routing, Router.
* **Source:** Lecture 06b: Computer Networks (Part 1), slide 6.

<a name=IX></a>
### Internet eXchange (IX)
* **Definition:** A physical interconnection point where multiple Autonomous Systems (AS) and ISPs connect to exchange network traffic directly.
* **Context/Example:** Allows regional networks to route traffic between each other without sending it through distant third-party transit providers.
* **Related Concepts:** Autonomous System (AS), Routing, Packet Switching.
* **Source:** Lecture 06b: Computer Networks (Part 1), slide 6.
### Dual-Use Technology
- **Definition:** Technology that can be used for both beneficial and malicious purposes.
- **Context/Example:** AI security agents being used for authorized security assessments or unauthorized cyberattacks.
- **Related Concepts:** AI Security, AI Agents, Penetration Testing.
- **Source:** Lecture 13: AI Agents.

<a name=OSIModel></a>
### OSI Model (Open Systems Interconnection Model)
* **Definition:** A 7-layer conceptual reference model describing network communication from physical transmission to user applications: (1) Physical, (2) Data Link, (3) Network, (4) Transport, (5) Session, (6) Presentation, and (7) Application.
* **Context/Example:** Used to locate where protocols and attacks operate—for example, ARP poisoning at Layer 2 (Data Link) versus IP routing at Layer 3 (Network).
* **Related Concepts:** TCP/IP Reference Model, Layering, Protocol.
* **Source:** Lecture 06b: Computer Networks (Part 1), slide 7.

<a name=TCP/IP></a>
### TCP/IP Reference Model
* **Definition:** The practical 4-layer networking model used on the Internet, consisting of the Link, Internet, Transport, and Application layers.
* **Context/Example:** Unlike the 7-layer OSI model, the TCP/IP model does not represent Physical, Session, or Presentation as separate layers.
* **Related Concepts:** OSI Model, IP, TCP, UDP.
* **Source:** Lecture 06b: Computer Networks (Part 1), slide 7.


### Backdoor
- **Definition:** A hidden mechanism that allows normal security or authentication controls to be bypassed.
- **Context/Example:** An untrusted software repository containing hidden code that grants unauthorized access to a computer.
- **Related Concepts:** Malware, Supply Chain Attacks, Unauthorized Access.
- **Source:** Lecture 13: AI Agents.

### Natural Language User Interface (NLUI)
- **Definition:** A user interface that allows people to interact with computer systems using ordinary human language instead of predefined commands.
- **Context/Example:** Asking an AI assistant to summarize a document instead of manually navigating application menus.
- **Related Concepts:** LLM, GUI, CLI, AI Agents.
- **Source:** Lecture 13: AI Agents.

## Binary Exploitation

### Double Free
- **Definition:** Freeing the same block of heap memory twice.
- **Context/Example:** The second free corrupts the allocator's free lists, so two later allocations can get the same memory, which can lead to an arbitrary write.
- **Related Concepts:** Use-After-Free (UAF), Memory Safety.
- **Source:** Lecture 10 further study questions (Canvas); MITRE CWE-415.

### Gadget
- **Definition:** A short sequence of instructions already in a program that ends with a ret instruction.
- **Context/Example:** A gadget like pop rdi; ret loads a value from the stack into RDI. ROPgadget lists all gadgets in a binary.
- **Related Concepts:** ROP (Return-Oriented Programming), ROPgadget.
- **Source:** Lecture 10: Binary Exploitation, slides 10, 15.

### RBP
- **Definition:** The x86-64 base pointer register. It marks the base of the current stack frame and is used to access the function's variables.
- **Context/Example:** In a stack overflow, the input passes the saved RBP before it reaches the saved return address.
- **Related Concepts:** RSP, RIP, Stack.
- **Source:** Lecture 10: Binary Exploitation, slides 4–5.

### Ret2Win
- **Definition:** A simple buffer-overflow technique that overwrites the saved return address with the address of another function in the program, the "win" function.
- **Context/Example:** In the lecture, 40 bytes of 'A' filled the buffer and the saved RBP, and the address of reachMe followed. The program then called reachMe, which it never calls on its own. In CTFs the win function prints the flag.
- **Related Concepts:** Stack Smashing, RIP, ROP (Return-Oriented Programming).
- **Source:** Lecture 10: Binary Exploitation, slides 13–15, 25–28.

### RIP
- **Definition:** The x86-64 instruction pointer register. It holds the address of the next instruction the CPU will execute.
- **Context/Example:** Whoever controls the value loaded into RIP controls where the program goes next. Addresses are written in little-endian byte order in the payload.
- **Related Concepts:** RSP, RBP, Ret2Win.
- **Source:** Lecture 10: Binary Exploitation, slides 4, 9.

### ROP (Return-Oriented Programming)
- **Definition:** An exploitation technique that chains gadgets through return addresses on the stack, running the attacker's logic without injecting new code.
- **Context/Example:** Real attackers combine Ret2Win-style control of the return address with ROP to gain code execution. Because ROP only reuses existing code, it gets past NX/DEP.
- **Related Concepts:** Gadget, Ret2Win, Buffer Overflow, ASLR and DEP/NX.
- **Source:** Lecture 10: Binary Exploitation, slide 15.

### RSP
- **Definition:** The x86-64 stack pointer register. It points to the top of the stack, where data is pushed and popped.
- **Context/Example:** In GDB, x/20gx $rsp shows the 20 values at the top of the stack.
- **Related Concepts:** RBP, RIP, Stack.
- **Source:** Lecture 10: Binary Exploitation, slide 4.

### Stack
- **Definition:** The memory region that holds function calls: return addresses, saved registers and local variables. On Linux it grows downwards.
- **Context/Example:** A local buffer sits below the saved RBP and return address, so writing past its end reaches them.
- **Related Concepts:** RSP, RBP, Stack Smashing.
- **Source:** Lecture 10: Binary Exploitation, slides 4, 7.

### Stack Smashing
- **Definition:** Overflowing a buffer on the stack to overwrite data next to it, such as the saved return address.
- **Context/Example:** The lecture's program kept a 32-character buffer but read up to 512 characters, so long input overwrote the return address. Stack canaries detect this and stop the program.
- **Related Concepts:** Buffer Overflow, ASLR and DEP/NX; Ret2Win.
- **Source:** Lecture 10: Binary Exploitation, slides 16–17; MITRE CWE-121.

### Use-After-Free (UAF)
- **Definition:** Using a pointer after the memory it points to has been freed.
- **Context/Example:** The attacker gets controlled data allocated in the freed spot, such as a fake function pointer, and the program then calls it.
- **Related Concepts:** Double Free, Memory Safety.
- **Source:** Lecture 10 further study questions (Canvas); MITRE CWE-416.

## Phishing and AI

### Adversarial Example
- **Definition:** An input deliberately modified so that an ML model makes a wrong decision, while the input still serves its purpose.
- **Context/Example:** A phishing page with a slightly altered PayPal logo that a logo-based detector no longer matches to PayPal, while people still see PayPal.
- **Related Concepts:** Adversarial Machine Learning, Perturbation, Evasion Attack.
- **Source:** Lecture 14: AI and Phishing, slides 39, 59–62.

### Adversarial Logo
- **Definition:** A brand logo altered just enough that a logo discriminator fails to match it to its brand, while people still recognise it.
- **Context/Example:** Lee et al. crafted adversarial logos with generative adversarial perturbations and reached an evasion rate of up to 95%. In two user studies, people could not reliably tell them from the originals.
- **Related Concepts:** Generative Adversarial Perturbation, LogoMorph, Reference-Based Phishing Detector.
- **Source:** Lecture 14: AI and Phishing, slides 39–45; Lee et al., ESORICS 2023.

### Adversarial Machine Learning (AML)
- **Definition:** The study of attacks against ML models and of defences against those attacks.
- **Context/Example:** A typical AML paper proposes an attack, trains its own model on a benchmark dataset and shows the attack breaks it. Real attackers, by contrast, mostly use cheap tactics.
- **Related Concepts:** Adversarial Example, Evasion Attack, Data Poisoning.
- **Source:** Lecture 14: AI and Phishing, slides 59–62; Apruzzese et al., SaTML 2023.

### Blocklist
- **Definition:** A list of known malicious URLs or domains that browsers and filters check to block access.
- **Context/Example:** PhishTank keeps a community-reported list of phishing URLs. A phishing page becomes useless as soon as it is listed, so phishers must keep making new ones.
- **Related Concepts:** Phishing Website Detection, Phishing.
- **Source:** Lecture 14: AI and Phishing, slides 6–9, 25–26.

### Delayed Rendering Attack
- **Definition:** An evasion technique where key page elements, such as the logo, are first shown pixelated or behind a "curtain" and only fully rendered after a visual detector has taken its screenshot.
- **Context/Example:** With pixelation-style perturbations, state-of-the-art visual detectors' detection rate fell from 100% to 0%. About 70% of the adversarial pages were trusted by participants.
- **Related Concepts:** Reference-Based Phishing Detector, Evasion Attack.
- **Source:** Lecture 14: AI and Phishing, slides 76–87; Yuan et al., EuroS&P 2026.

### Diffusion Model
- **Definition:** A generative deep-learning model that creates images by learning to reverse a gradual noising process.
- **Context/Example:** LogoMorph uses an adversarial diffusion model to change image logos while keeping their meaning.
- **Related Concepts:** LogoMorph, Adversarial Logo, Deep Learning (DL).
- **Source:** Lecture 14: AI and Phishing, slide 47; Hao et al., USENIX Security 2024.

### Evasion Attack
- **Definition:** An attack at prediction time that modifies a malicious sample so a trained detector classifies it as benign.
- **Context/Example:** Changing a phishing page's URL from a random string to "legitimate123.weebly.com", or perturbing its HTML, so a feature-based detector lets it through.
- **Related Concepts:** Adversarial Example, Perturbation, Evasion-Space.
- **Source:** Lecture 14: AI and Phishing, slides 30–36; Apruzzese et al., ACSAC 2022.

### Evasion-Space
- **Definition:** Where in the detection pipeline an attacker introduces a perturbation: in the website itself, in the data the detector preprocesses, or directly in the feature vector.
- **Context/Example:** SpacePhish argues that a phisher controls their own website but not the detector, so website changes are the most realistic. Realistic attacks still lowered detector accuracy by about 3–10%.
- **Related Concepts:** Evasion Attack, Feature-Based Phishing Detector, Threat Model.
- **Source:** Lecture 14: AI and Phishing, slides 30–36; Apruzzese et al., ACSAC 2022.

### False Positive
- **Definition:** A benign item wrongly flagged as malicious.
- **Context/Example:** Reference-based detectors treat a page with no brand match as benign to avoid false positives. An adversarial logo that lowers the logo discriminator's confidence makes the detector default to "unknown webpage".
- **Related Concepts:** Reference-Based Phishing Detector, Phishing Website Detection.
- **Source:** Lecture 14: AI and Phishing, slides 16, 38, 40.

### Feature-Based Phishing Detector
- **Definition:** An ML detector that turns a webpage into a set of features (URL, HTML, reputation) and classifies it with a trained model.
- **Context/Example:** Long URLs, many elements hosted on another domain, or a new domain not indexed by Google point to phishing. Random forests, logistic regression and CNNs all perform well on such features.
- **Related Concepts:** Phishing Website Detection, Machine Learning (ML), Evasion-Space.
- **Source:** Lecture 14: AI and Phishing, slides 12–14, 22–23; Apruzzese et al., ACSAC 2022.

### Generative Adversarial Perturbation (GAP)
- **Definition:** A technique where a generator network learns to produce small perturbations that make a target model misclassify an input.
- **Context/Example:** Used to craft adversarial logos automatically, minimally altered yet misleading the logo discriminator.
- **Related Concepts:** Adversarial Logo, Perturbation, Deep Learning (DL).
- **Source:** Lecture 14: AI and Phishing, slides 41–42; Lee et al., ESORICS 2023.

### LogoMorph
- **Definition:** An attack that alters a phishing page's logo while keeping its meaning, using alternate fonts for text logos and an adversarial diffusion model for image logos, so the whole visual detection system judges the page benign.
- **Context/Example:** It bypassed three state-of-the-art visual detectors end-to-end and transferred to Phishpedia. In a user study (N=150), people detected the phishing pages only about 59% of the time.
- **Related Concepts:** Adversarial Logo, Diffusion Model, Transferability.
- **Source:** Lecture 14: AI and Phishing, slides 46–55, 65–74; Hao et al., USENIX Security 2024.

### Perturbation
- **Definition:** A small, deliberate change to an input, made to change a model's output.
- **Context/Example:** Adding elements to a phishing page's HTML, or changing a few pixels of its logo.
- **Related Concepts:** Adversarial Example, Evasion Attack.
- **Source:** Lecture 14: AI and Phishing, slides 32–33, 39.

### Phishing
- **Definition:** A social-engineering attack where the attacker poses as a trusted entity to trick people into giving up credentials or other sensitive data, often through a fake website.
- **Context/Example:** A copy of PayPal's login page hosted on another domain. Landing on the page is not enough; the victim must still submit their credentials.
- **Related Concepts:** Consent Phishing, Phishing Website Detection, Blocklist.
- **Source:** Lecture 14: AI and Phishing, slides 25–28; CISA, "Recognize and Report Phishing".

### Phishing Website Detection (PWD)
- **Definition:** Automatically deciding whether a webpage is phishing or benign, using blocklists or data-driven methods such as ML (ML-PWD).
- **Context/Example:** Popular products and browsers, such as Google Chrome, use ML-based phishing detectors.
- **Related Concepts:** Blocklist, Feature-Based Phishing Detector, Reference-Based Phishing Detector.
- **Source:** Lecture 14: AI and Phishing, slides 10–12.

### Reference-Based Phishing Detector
- **Definition:** A visual detector that checks whether a page looks like a brand in its reference list and, if so, whether it is hosted on that brand's domain. A match on the wrong domain means phishing.
- **Context/Example:** Phishpedia and PhishIntention. They only protect brands in the reference list, such as PayPal, Amazon or Google.
- **Related Concepts:** Phishing Website Detection, False Positive, Adversarial Logo.
- **Source:** Lecture 14: AI and Phishing, slides 15–20, 37.

### Transferability
- **Definition:** When an adversarial example crafted against one model also fools another model it was not built for.
- **Context/Example:** LogoMorph's logos also evaded Phishpedia, which uses a different logic. When attacker and defender use the same model, adversarial logos are about 100% effective.
- **Related Concepts:** Adversarial Example, LogoMorph.
- **Source:** Lecture 14: AI and Phishing, slides 44, 53–55.

## Principles of Defense

### 3-2-1 Backup Rule
- **Definition:** Keep 3 copies of your data, on 2 different media types, with 1 copy offsite and offline.
- **Context/Example:** Ransomware targets backups first, so one copy must be unreachable from the network. Immutable backups cannot be changed or deleted, even by an administrator, for a set period.
- **Related Concepts:** Recovery Point Objective (RPO), Corrective Control, Availability.
- **Source:** Lecture 11: Principles of Defense, slide 25.

### Administrative Layer
- **Definition:** The defense-in-depth layer made of policies and procedures: people, technology management and operations.
- **Context/Example:** MFA, password policies and training; patch management and risk assessment; the principle of least privilege.
- **Related Concepts:** Physical Layer, Technical Layer, Defense in Depth.
- **Source:** Lecture 11: Principles of Defense, slide 13.

### Availability
- **Definition:** Systems work when they are needed. One of the three goals of the CIA triad.
- **Context/Example:** An attacker can take availability away without reading anything, through floods, resource exhaustion or a failing dependency. Rate limits, spare capacity, redundancy and failover keep it up.
- **Related Concepts:** Confidentiality, Integrity, RTO, RPO.
- **Source:** Lecture 11: Principles of Defense, slide 4, 24.

### Bug Bounty
- **Definition:** Crowdsourced security testing where companies pay independent researchers to find and report vulnerabilities; the "gig economy" of security.
- **Context/Example:** You find it, you report it, they reproduce it, they pay. Platforms include HackerOne, Bugcrowd, Intigriti and Defend Iceland. With no programme, use coordinated disclosure: tell the owner (or CERT-IS) first, and publish after a deadline, usually 90 days.
- **Related Concepts:** Rules of Engagement, Capture the Flag (CTF).
- **Source:** Lecture 11: Principles of Defense, slide 28.

### Capture the Flag (CTF)
- **Definition:** A cybersecurity competition where participants solve challenges to find a hidden string of text, the "flag".
- **Context/Example:** Jeopardy style sorts challenges by topic and difficulty and suits beginners. Attack-defense has teams defend their own server while attacking others, as in Lab 11.
- **Related Concepts:** Bug Bounty, Rules of Engagement.
- **Source:** Lecture 11: Principles of Defense, slide 27.

### Chain of Custody
- **Definition:** The documented handling of evidence from collection onwards, so it can be used in legal action.
- **Context/Example:** Don't just reboot a breached server; preserve the evidence first. Logs should leave the host as they are written, to an append-only store.
- **Related Concepts:** Incident Response Plan (IRP), Detective Control.
- **Source:** Lecture 11: Principles of Defense, slide 23.

### Complete Mediation
- **Definition:** Every access must be checked against the access control rules, even inside the internal network, with no blind caching of permissions.
- **Context/Example:** Zero Trust is complete mediation at network scale: every request is checked, not just once at the door.
- **Related Concepts:** Zero Trust, Fail-Safe Defaults.
- **Source:** Lecture 11: Principles of Defense, slide 11, 32.

### Compliance Standards
- **Definition:** Industry-specific standards an organisation must meet when handling certain kinds of data.
- **Context/Example:** PCI-DLecture 11: Principles of Defense, slide for payment cards, HIPAA for US medical data, and SOC 2 audits for service providers such as SaaS and cloud.
- **Related Concepts:** Security Frameworks and Standards, EU Security Regulations.
- **Source:** Lecture 11: Principles of Defense, slide 21.

### Confidentiality
- **Definition:** Only authorized parties can access the data. One of the three goals of the CIA triad.
- **Context/Example:** Hard drive encryption keeps a stolen laptop's data confidential.
- **Related Concepts:** Integrity, Availability.
- **Source:** Lecture 11: Principles of Defense, slide 4, 13.

### Economy of Mechanism
- **Definition:** Keep the security design simple, because complexity hides vulnerabilities.
- **Context/Example:** One of Saltzer and Schroeder's design principles (1975).
- **Related Concepts:** Open Design, Complete Mediation, Fail-Safe Defaults.
- **Source:** Lecture 11: Principles of Defense, slide 11.

### EU Security Regulations (GDPR, NIS2, CRA, DORA)
- **Definition:** EU laws on data protection and cybersecurity, which apply in Iceland through EEA membership.
- **Context/Example:** GDPR: privacy, consent and heavy fines for breaches. NIS2: mandatory security for essential entities such as energy, transport and health. CRA: security requirements for software and IoT products on the EU market. DORA: IT resilience for financial entities and their suppliers.
- **Related Concepts:** Compliance Standards, Security Frameworks and Standards.
- **Source:** Lecture 11: Principles of Defense, slide 20.

### Fail-Safe Defaults
- **Definition:** Access decisions are based on permission rather than exclusion: the default is "deny".
- **Context/Example:** A firewall should block all traffic by default and only allow what is needed.
- **Related Concepts:** Principle of Least Privilege (PoLP), Complete Mediation.
- **Source:** Lecture 11: Principles of Defense, slide 10.

### Incident Response Plan (IRP)
- **Definition:** A prepared plan for what to do when a breach happens: the "fire drill".
- **Context/Example:** It answers who to call and what to turn off. It starts from the assumption that you will be, or already are, breached.
- **Related Concepts:** Chain of Custody, Security Checklist, Corrective Control.
- **Source:** Lecture 11: Principles of Defense, slide 23.

### Integrity
- **Definition:** Data is trustworthy and unaltered. One of the three goals of the CIA triad.
- **Context/Example:** Hashing and append-only logs help show that data or evidence has not been changed.
- **Related Concepts:** Confidentiality, Availability, Hashing.
- **Source:** Lecture 11: Principles of Defense, slide 4.

### Open Design
- **Definition:** Security should not depend on keeping the implementation secret.
- **Context/Example:** Avoid security by obscurity: the design can be public, only keys stay secret.
- **Related Concepts:** Security by Obscurity, Economy of Mechanism.
- **Source:** Lecture 11: Principles of Defense, slide 11.

### Physical Layer
- **Definition:** The defense-in-depth layer that protects the hardware and premises.
- **Context/Example:** Locks, cameras and guards. If a laptop is stolen (physical layer fails), disk encryption in the data layer still protects it.
- **Related Concepts:** Technical Layer, Administrative Layer.
- **Source:** Lecture 11: Principles of Defense, slide 13.

### Psychological Acceptability
- **Definition:** Security measures must be easy enough to use, or users will bypass them.
- **Context/Example:** The most secure computer is unplugged and buried in concrete, and it is useless.
- **Related Concepts:** Economy of Mechanism.
- **Source:** Lecture 11: Principles of Defense, slide 5.

### Recovery Point Objective (RPO)
- **Definition:** How much data the organisation may lose in an outage, which decides how often to back up.
- **Context/Example:** An RPO of one hour means backups at least every hour.
- **Related Concepts:** Recovery Time Objective (RTO), 3-2-1 Backup Rule, Availability.
- **Source:** Lecture 11: Principles of Defense, slide 24.

### Recovery Time Objective (RTO)
- **Definition:** How long a system may be down, which decides how quickly it must be restored.
- **Context/Example:** A short RTO needs failover or fast, tested restores.
- **Related Concepts:** Recovery Point Objective (RPO), Availability.
- **Source:** Lecture 11: Principles of Defense, slide 24.

### Risk Acceptance
- **Definition:** Choosing to live with a risk because the fix costs more than the impact. Management signs off on it.
- **Context/Example:** Leaving a low-impact issue unfixed because fixing it would cost more than it could ever lose.
- **Related Concepts:** Risk Formula, Risk Mitigation, Risk Avoidance, Risk Transfer.
- **Source:** Lecture 11: Principles of Defense, slide 7.

### Risk Avoidance
- **Definition:** Removing a risk by stopping the risky activity.
- **Context/Example:** "We will not store credit card numbers."
- **Related Concepts:** Risk Formula, Risk Mitigation, Risk Acceptance, Risk Transfer.
- **Source:** Lecture 11: Principles of Defense, slide 7.

### Risk Formula
- **Definition:** Risk = Likelihood × Impact, where Likelihood = Threat × Vulnerability.
- **Context/Example:** Threat: who attacks (a script kiddie, a nation state, an insider). Vulnerability: where we are weak (an unpatched bug). Impact: what we lose (data, fines, reputation). Risk is managed, not eliminated.
- **Related Concepts:** Risk Mitigation, Risk Avoidance, Risk Acceptance, Risk Transfer.
- **Source:** Lecture 11: Principles of Defense, slide 6.

### Risk Mitigation
- **Definition:** Reducing a risk's likelihood or impact to an acceptable level.
- **Context/Example:** Patching a vulnerable server lowers likelihood; backups lower impact. Defense costs should not exceed the asset's value.
- **Related Concepts:** Risk Formula, Risk Avoidance, Risk Acceptance, Risk Transfer.
- **Source:** Lecture 11: Principles of Defense, slide 7, 8.

### Risk Transfer
- **Definition:** Moving a risk to a third party.
- **Context/Example:** Buying cyber insurance, or using a cloud provider that takes on part of the risk.
- **Related Concepts:** Risk Formula, Risk Mitigation, Risk Avoidance, Risk Acceptance.
- **Source:** Lecture 11: Principles of Defense, slide 7.

### Rules of Engagement
- **Definition:** The scope and conditions under which security testing is allowed. The difference between hacking and crime is scope.
- **Context/Example:** A bug bounty policy might say "only test *.dev.example.com" and "do not perform DDoS". In Iceland, articles 228 and 257 of the General Penal Code (19/1940) criminalise unauthorised access to and damage of data.
- **Related Concepts:** Bug Bounty, Capture the Flag (CTF).
- **Source:** Lecture 11: Principles of Defense, slide 29, 30.

### Security Checklist
- **Definition:** A written procedure that sets the expected steps and outcome, so they can be audited, trained and improved after mistakes.
- **Context/Example:** Critical in real-time situations such as an incident, where people need to react quickly. Widely used in critical industries.
- **Related Concepts:** Incident Response Plan (IRP), Security Frameworks and Standards.
- **Source:** Lecture 11: Principles of Defense, slide 18.

### Security Frameworks and Standards
- **Definition:** Established blueprints for running and implementing security, so you don't reinvent the wheel.
- **Context/Example:** For organisations: ISO/IEC 27000 (information security management) and NIST CSF (Identify, Protect, Detect, Respond, Recover). For developers and ops: CIS Controls and OWASP.
- **Related Concepts:** Compliance Standards, EU Security Regulations, Security Checklist.
- **Source:** Lecture 11: Principles of Defense, slide 19.

### Technical Layer
- **Definition:** The defense-in-depth layer made of technology controls: network, host, application and data.
- **Context/Example:** Firewalls, DMZ, VPN and intrusion detection; antivirus and monitoring; input validation and secure code; authorization, encryption, hashing and backups.
- **Related Concepts:** Physical Layer, Administrative Layer.
- **Source:** Lecture 11: Principles of Defense, slide 13.

### Zero Trust
- **Definition:** A security model with no trusted "inside" network: never trust, always verify. Every request is authenticated, authorised and encrypted.
- **Context/Example:** It replaces the outdated "castle and moat" model, because of cloud and remote work. It is enforced with short-lived scoped tokens and passkeys instead of passwords.
- **Related Concepts:** Complete Mediation, Principle of Least Privilege (PoLP).
- **Source:** Lecture 11: Principles of Defense, slide 32.

## Threat Modelling

<a name="Asset"></a>
### Asset
* **Definition:** Anything of value that you are trying to protect, such as money, user accounts, sensitive files, or a service remaining available.
* **Context/Example:** In Lab 11, assets include ward banners/flags, user databases, and the uptime of all 11 graded gameplay services.
* **Related Concepts:** Threat, Adversary, Control, CIA Triad.
* **Source:** Lecture 12: Threat Modelling, slide 2.

<a name="Threat"></a>
### Threat
* **Definition:** What could go wrong or happen to an asset (for example, unauthorized disclosure, tampering, or service downtime).
* **Context/Example:** An attacker reading another customer's order export via an IDOR vulnerability or taking a service offline with a DoS attack.
* **Related Concepts:** Asset, Adversary, STRIDE, Risk.
* **Source:** Lecture 12: Threat Modelling, slide 2.

<a name="Adversary"></a>
### Adversary
* **Definition:** The actor who would carry out a threat; a threat with nobody behind it is an accident, not an attack.
* **Context/Example:** Naming whether a control defends against opportunistic Internet scanners, rival CTF teams, or an insider helps evaluate whether the control is proportional.
* **Related Concepts:** Asset, Threat, Control, Threat Model.
* **Source:** Lecture 12: Threat Modelling, slide 2.

<a name="Control"></a>
### Control
* **Definition:** A measure put in place to address a threat; every control performs one of three jobs: it prevents, it notices (detects), or it lets you recover afterwards (corrects).
* **Context/Example:** Automatic updates are a preventive control, access logs are a detective control, and tested backups are a corrective control.
* **Related Concepts:** Preventive Control, Detective Control, Corrective Control, Defense in Depth.
* **Source:** Lecture 12: Threat Modelling, slide 2.

<a name="Trust_Boundary"></a>
### Trust Boundary
* **Definition:** A boundary where data, code, or builds cross from an external or untrusted entity into a trusted system or execution context.
* **Context/Example:** Turning on automatic updates crosses a trust boundary because you trust a vendor's build to arrive unaltered and without malicious changes.
* **Related Concepts:** Threat Modelling, Supply Chain, Complete Mediation.
* **Source:** Lecture 12: Threat Modelling, slide 3.

<a name="Attack_Surface"></a>
### Attack Surface
* **Definition:** The sum of all paths where an attacker can enter a system or extract data, together with the valuable data and the code that protects those paths and data.
* **Context/Example:** Web forms, HTTP headers, cookies, APIs, open network ports, local files, and user roles all form part of an application's attack surface.
* **Related Concepts:** Threat Modelling, Least Privilege, OWASP ZAP.
* **Source:** [OWASP Attack Surface Analysis Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Attack_Surface_Analysis_Cheat_Sheet.html).

<a name="Preventive_Control"></a>
### Preventive Control
* **Definition:** A security control designed to stop an attack or failure from happening in the first place.
* **Context/Example:** Default-deny firewalls, software patches, encryption, parameterized SQL queries, and multi-factor authentication (MFA).
* **Related Concepts:** Control, Detective Control, Corrective Control, Defense in Depth.
* **Source:** Lecture 11: Defense in Depth; Lecture 12: Threat Modelling, slide 5.

<a name="Detective_Control"></a>
### Detective Control
* **Definition:** A security control that notices and records an attack or anomaly while or after it happens.
* **Context/Example:** An Intrusion Detection System (IDS), `auditd` rules, file integrity checks, or application access logs that someone actually reads.
* **Related Concepts:** Control, Preventive Control, Corrective Control, Logging.
* **Source:** Lecture 11: Defense in Depth; Lecture 12: Threat Modelling, slide 5.

<a name="Corrective_Control"></a>
### Corrective Control
* **Definition:** A security control that enables recovery and restoration after a breach or failure has occurred.
* **Context/Example:** Offline backups paired with a tested restore procedure, resetting compromised credentials, or reverting to a clean VM snapshot.
* **Related Concepts:** Control, Preventive Control, Detective Control, Availability.
* **Source:** Lecture 11: Defense in Depth; Lecture 12: Threat Modelling, slide 5.

<a name="STRIDE"></a>
### STRIDE
* **Definition:** A six-category threat modelling checklist—**S**poofing, **T**ampering, **R**epudiation, **I**nformation disclosure, **D**enial of service, and **E**levation of privilege—used to identify what a control does not protect against.
* **Context/Example:** When evaluating a habit such as automatic updates, STRIDE helps check whether each threat category is still exposed.
* **Related Concepts:** Threat Modelling, CIA Triad, Trust Boundary.
* **Source:** Lecture 12: Threat Modelling, slide 5.

