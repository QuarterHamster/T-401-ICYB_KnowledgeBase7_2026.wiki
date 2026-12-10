The Terminology Glossary page

(How should the terms be grouped?)

## Terminology Glossary template:

### Term Name (Template)

- **Definition:** 
- **Context/Example:** 
- **Related Concepts:** 
- **Source:** 

Example of a completed entry below:

### Attack Surface (Template)

- **Definition:** The collection of points through which an attacker could attempt to compromise a system.
- **Context/Example:** A web server's attack surface may include exposed ports, login interfaces, APIs and installed software.
- **Related Concepts:** Vulnerability, Exploit.
- **Source:** Lecture 01: Introduction to Cyber Security.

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


## Cryptography
- **Definition:** The practice and study of techniques for secure communication in the presence of adversarial behavior.
- **Context/Example:** 
- **Related Concepts:** 
- **Source:** 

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
        

