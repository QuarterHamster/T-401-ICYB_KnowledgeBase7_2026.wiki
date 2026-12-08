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



## Cryptography
- **Definition:** The practice and study of techniques for secure communication in the presence of adversarial behavior.
- **Context/Example:** 
- **Related Concepts:** 
  - **Symmetric encryption**: The encryption and decryption keys are the same
  - **Asymmetric encryption**: The encryption key is published for anyone to use and encrypt messages. However, only the receiving party has access to the decryption key that enables messages to be read.
- **Source:** 
### Chain of Trust
- **Definition:** A chain of trust is established by validating each component of hardware and software from the end entity up to the root certificate. It is intended to ensure that only trusted software and hardware can be used while still retaining flexibility. 
### Encryption
- **Definition:** The process of transforming information in a way that, ideally, only authorized parties can decode. This process converts the original representation of the information, known as plaintext, into an alternative form known as ciphertext. Encryption does not itself prevent interference but denies the intelligible content to a would-be interceptor.
- **Context/Example:** 
- **Related Concepts:** 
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
        

