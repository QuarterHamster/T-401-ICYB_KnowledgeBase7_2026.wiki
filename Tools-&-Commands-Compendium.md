The Tools & Commands Compendium page

# Template:
## Command
short explanation of the command
- flag 1
- flag 2

# Compendium





## ssh
lets you securely log into a remote machine and execute commands over an encrypted network connection. Example `ssh -N -L 14173:127.0.0.1:14173 -l <username> 130.208.246.187`
- -N "Do not execute a remote command" Useful for forwarding ports.
- -L Specifies connection to the given TCP Port or Unix socket on the locacl (client) host. (?? Improve text later) 


Forward routing tunnel.
Forwards TCP packets bound for `127.0.0.1:<LOCAL_PORT>` to `<SERVER_PORT>` on the server.
The packet is sent through SSH and encrypted and then sent locally to the server.
This means the port does not need to be open to the internet on the server.
    `ssh -L <LOCAL_PORT>:<SERVER_IP>:<SERVER_PORT> <USERNAME>@<SERVER_IP>` 




## Nmap
Scan most common TCP ports on the server target server (TCP). (use -sU for UDP requires root)
    `nmap <SERVER_IP>`

Scan ports from `<START_PORT> - <END_PORT>` on the server.
    `nmap -p <START_PORT>-<END_PORT> <SERVER_IP>`

Scan all ports on the server.
    `nmap -p- <SERVER_IP>`

Scan for active hosts on a subnet
    `nmap -sn <SUBNET_IP>/<MASK>` 


# Uncategorized tools from Lecture 3: CLI

## Bash

Bourne Again Shell (Bash) is a Unix shell used to execute commands, manipulate files and automate tasks through shell scripting. It is the default shell on many Linux distributions.

Example: bash some_script.sh

- -c - Executes a supplied command string.
- -i - Starts an interactive shell.
- -n - Checks a script for syntax errors without executing it.
- --version - Displays the installed Bash version.

## Zsh

Z shell (or Zsh) is similar to bash. It is a Unix shell that comes with additional customization. It is the default shell that comes wiht nodern macOS systems.

Example: zsh some_script.sh

- -c - Executes a supplied command string.
- -i - Starts an interactive shell.
- -n - Checks script syntax without executing it.
- --version - Displays the installed Zsh version.

## Powershell

A command-line shell and scripting language developed by Microsoft, primarily used for system administration and automation. Unlike Bash, PowerShell passes structured .NET objects through its pipelines rather than plain text.

Example: Get-ChildItem | Select-Object Name

- Get-Help - Displays documentation for a command.
- Get-Command - Lists or searches for available commands.
- Command - Executes a supplied PowerShell command.
- File - Executes a PowerShell script file.

## CMD

Command Prompt (CMD) is the legacy Windows command-line shell used to execute Windows commands and batch scripts (.bat and .cmd files).

Example: cmd /c dir

- /c - Executes a command and terminates CMD.
- /k - Executes a command and keeps CMD open.
- /? - Displays help information.

## WSL

Windows Subsystem for Linux (WSL) allows users to run a Linux environment, including Linux commands and shells, directly on Windows.

Example: wsl -d Ubuntu

- --install - Installs WSL and a Linux distribution.
- --list or -l - Lists installed Linux distributions.
- --verbose or -v - Displays additional information when listing distributions.

## pwd

Print Working Directory. Displays the absolute path of the directory the user is currently located in.

Example: pwd

- -L - Displays the logical path, preserving symbolic links.
- -P - Displays the physical path, resolving symbolic links.

