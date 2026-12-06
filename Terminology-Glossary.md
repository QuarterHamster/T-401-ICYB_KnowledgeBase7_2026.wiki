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

- **Definition:** A text-based interface that allows users to interact with a computer by entering commands.
- **Context/Example:** Using a Linux terminal to navigate directories, manage files and process data.
- **Related Concepts:** Shell, GUI, Automation.
- **Source:** Lecture 03: Command Line Interface.

### Shell

- **Definition:** A program window that interprets and executes various commands entered by the user.
- **Context/Example:** Bash, Zsh and PowerShell are different types of shells.
- **Related Concepts:** CLI, Shell Scripting, Interpreter.
- **Source:** Lecture 03: Command Line Interface.

### Pipe

- **Definition:** A mechanism that connects the standard output of one command to the standard input of another.
- **Context/Example:** Using cat file.txt | grep "Error" to pass the contents of a file to grep, which displays only the lines containing the word "Error".
- **Related Concepts:** Standard Input, Standard Output, Redirection, Unix Philosophy.
- **Source:** Lecture 03: Command Line Interface.

### Redirection

- **Definition:** A mechanism that controls where a command receives its input and sends its output. Instead of displaying output in the terminal or receiving input from the keyboard, a command can write to or read from a file.
- **Context/Example:** Using ls > output.txt saves the list of files and directories to output.txt instead of displaying it in the terminal. The > operator overwrites existing content, >> appends content, < reads input from a file and 2> redirects error messages to a file.
- **Related Concepts:** Pipe, Standard Input (stdin), Standard Output (stdout), Standard Error (stderr).
- **Source:** Lecture 03: Command Line Interface.

### Regular Expression (Regex)

- **Definition:** A sequence of characters that defines a pattern used to search, match or manipulate text.
- **Context/Example:** Using the extended regular expression [0-9]+ to match one or more consecutive digits.
- **Related Concepts:** Pattern Matching, Globbing, Text Processing.
- **Source:** Lecture 03: Command Line Interface.

### Globbing

- **Definition:** The process of using wildcard patterns that the shell expands into matching file or directory names.
- **Context/Example:** Using *.txt to match filenames ending in .txt.
- **Related Concepts:** Wildcards, Shell Expansion, Regular Expressions, Wildcard Injection.
- **Source:** Lecture 03: Command Line Interface.

### Text Processing

- **Definition:** The process of using wildcard patterns that the shell expands into matching file or directory names.
- **Context/Example:** Using *.txt to match filenames ending in .txt.
- **Related Concepts:** Wildcards, Shell Expansion, Regular Expressions, Wildcard Injection.
- **Source:** Lecture 03: Command Line Interface.

### Shell scripting

- **Definition:** Writing commands and control structures in a script to automate tasks through a shell.
- **Context/Example:** Creating a Bash script containing the commands used to retrieve flags in the scavenger hunt assignment.
- **Related Concepts:** Automation, Shell, Loops, Functions.
- **Source:** Lecture 03: Command Line Interface.

### Command substitution

- **Definition:** A shell mechanism that executes a command and substitutes its output into another command or variable.
- **Context/Example:** Using now=$(date) to store the output of the date command in a variable.
- **Related Concepts:** Shell Expansion, Variables, Shell Scripting.
- **Source:** Lecture 03: Command Line Interface.

### Exit status

- **Definition:** A numerical value returned by a program to indicate the outcome of its execution.
- **Context/Example:** An exit status of 0 generally indicates success, while a non-zero value indicates failure or another outcome.
- **Related Concepts:** Error Handling, Conditional Execution, Shell Scripting.
- **Source:** Lecture 03: Command Line Interface.

### Unix philosophy

- **Definition:** A software design philosophy that emphasizes creating small, specialized programs that can work together to accomplish complex tasks.
- **Context/Example:** Combining multiple command-line utilities through pipes instead of creating one large program.
- **Related Concepts:** Modularity, Pipes, Automation.
- **Source:** Lecture 03: Command Line Interface.

### JSON (JavaScript Object Notation)

- **Definition:** A text-based data format used to store and exchange structured information.
- **Context/Example:** Using jq to filter JSON objects and extract information based on specific properties during the lab 3 scavenger hunt assignment.
- **Related Concepts:** Structured Data, Data Parsing, Text Processing.
- **Source:** Lecture 03: Command Line Interface.




## Cryptography
- **Definition:** 
- **Context/Example:** 
- **Related Concepts:** 
- **Source:** 
### Chain of Trust
- **Definition: A chain of trust is established by validating each component of hardware and software from the end entity up to the root certificate. It is intended to ensure that only trusted software and hardware can be used while still retaining flexibility.** 
### Encryption
- **Definition:** 
- **Context/Example:** 
- **Related Concepts:** 
- **Source:** 
### Random Number Generator
- **Definition:** 
- **Context/Example:** 
- **Related Concepts:** 
- **Source:** 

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
        

