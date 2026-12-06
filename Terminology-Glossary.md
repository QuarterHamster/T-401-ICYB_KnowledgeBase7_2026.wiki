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

# Terminology Glossary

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
        

