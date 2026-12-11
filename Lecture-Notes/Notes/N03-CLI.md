# 25th November Topic: CLI (Command line interface)

## Short summary:
The subject of this lecture was how to navigate file systems, process text, combine commands using pipes and automate tasks by creating shell scripts. The lecture also covered command-line vulnerabilities, such as command injection, PATH hijacking and insecure file permissions.
The lab was called: Scavanger hunting. The goal of the lab was to find 15 hidden flags within a randomly generated file tree using various commands on the command line. The assingment helped develop

## Terminology/Concepts:
- [Command Line Interface (CLI)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#command-line-interface-cli)
- [Shell](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#shell)
- [Pipe](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#pipe)
- [Redirection](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#redirection)
- [Regular Expression (Regex)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#regular-expression-regex)
- [Globbing](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#globbing)
- [Text Processing](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#text-processing)
- [Shell Scripting](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#shell-scripting)
- [Command Substitution](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#command-substitution)
- [Exit Status](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#exit-status)
- [Unix Philosophy](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#unix-philosophy)
- [JSON (JavaScript Object Notation)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#json-javascript-object-notation)
- [Log Analysis](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#log-analysis)
- [Hashing](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#hashing)
- [SHA-256](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#sha-256)
- [Command Injection](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#command-injection)
- [Wildcard Injection](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#wildcard-injection)
- [PATH Hijacking](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#path-hijacking)
- [Shell History Leak](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#shell-history-leak)
- [Insecure File Permissions](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#insecure-file-permissions)
- [Principle of Least Privilege (PoLP)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#principle-of-least-privilege-polp)
- [Obfuscation](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#obfuscation)

## Tools:
### Sheels and Environments:
- [Bash](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#bash)
- [Zsh](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#zsh)
- [PowerShell](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#powershell)
- [CMD](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#cmd)
- [WSL](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#wsl)

### File Navigation & Manipulation:
- [pwd](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#pwd)
- [ls](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#ls)
- [cd](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#cd)
- [touch](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#touch)
- [cp](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#cp)
- [mv](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#mv)
- [rm](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#rm)
- [find](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#find)
- [man](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#man)
- [history](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#history)

### Reading and searching:
- [cat](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#cat)
- [less](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#less)
- [head](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#head)
- [tail](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#tail)
- [grep](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#grep)

### Text and data processing:
- [tr](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#tr)
- [cut](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#cut)
- [awk](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#awk)
- [sort](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#sort)
- [uniq](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#uniq)
- [comm](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#comm)
- [rev](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#rev)
- [jq](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#jq)

### Pipes and redirecting (Quotes added around commands due to markdown formatting issues):
- ["\|"](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#pipe-)
- [">"](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#output-redirection-)
- [">>"](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#append-redirection-)
- ["<"](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#input-redirection-)
- ["2>"](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#standard-error-redirection-2)
- ["2>/dev/null"](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#2devnull)
- [tee](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#tee)

### Hashing and encoding:
- [sha256sum](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#sha256sum)
- [echo](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#echo)
- [printf](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#printf)
- [cut](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#cut-hash-extraction)
- [jq@base64d](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#jq-base64d)

### Shell scripting and automation
- [#!/bin/bash](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#binbash)
- [chmod +x file.sh](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#chmod-x-filesh)
- [./file.sh](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#filesh)
- [for ... do ... done](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#for--do--done)
- [if ... then ... fi](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#if--then--fi)
- [$1, $2](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#1-2)
- [$?](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#tool-)
- [$(command)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#tool-command)
- [&&](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#tool--1)
- [\|\|](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#tool--2)

### PowerShell Commands
- [Get-ChildItem](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#get-childitem)
- [Get-Alias](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#get-alias)
- [Where-Object](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#where-object)
- [Select-Object](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#select-object)
- [ForEach-Object](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#foreach-object)

### Text editors
- [nano](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#nano)
- [vim](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#vim)

### Security and permissions
- [sudo](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#sudo)
- [chmod](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#chmod)
- [$PATH](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#path)
- [curl](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#curl)
- ["--"](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#--)
- [.bash_history](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#bash_history)
- [powershell.exe - EncodedCommand](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C03-CLI#powershellexe--encodedcommand)


## Further research:
### Wildcard Injection: How can you prevent wildcard injection attacks,         such as the one with rm * shown in the slides?

- Wildcard Injection answer: You can add "--" to the command like this: rm -- * to make sure that whatever comes after -- is treated as a filename and not as a potentially malicious file that has a name that could.

### The "Curl | Bash" Problem: Find a recent example of a supply-chain attack where a remote script was compromised. If you must install software this way, what specific steps should you take to verify the script's integrity before running it?

- Reviewdog supply-chain attack (March 2025)
On March 11, 2025, attackers compromised the reviewdog/action-setup GitHub Action, which is used to install the Reviewdog code review tool.
Attackers modified its install.sh script to expose sensitive credentials and secrets from automated software development environments.
Developers who trusted the installation process could therefore unknowingly execute malicious code.
The vulnerability was assigned CVE-2025-30154. 
https://www.wiz.io/blog/new-github-action-supply-chain-attack-reviewdog-action-setup

- To verify downloaded scripts, you can: 1. Download the script without executing it: curl -fL https://example.com/install.sh -o install.sh. 2. Inspect the script and try to find if it has malicious code: less install.sh. 3. Check the checksum: sha256sum install.sh. If it doesnt match then dont run it. Verify the digital signiture: gpg --verify install.sh.sig install.sh.

### Principle of Least Privilege: Why is sudo safer than logging in as root directly? Research the concept of the "Audit Trail" in system logs. How does sudo help track who did what?

- Using sudo is safer than using the root directly because it follows the principle of least privilege. Users operate with standard permissions and elevate their privileges only when necessary.

- An audit trail is a chronological record of system activities. The sudo command contributes to the audit trail by recording the original username, the requested command, the target user and the timestamp. This improves accountability and allows administrators to investigate security incidents.



