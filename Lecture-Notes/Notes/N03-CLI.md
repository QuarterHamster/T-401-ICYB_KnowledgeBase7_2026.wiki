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
- [PowerShell]()
- [CMD]()
- [WSL]()

### File Navigation & Manipulation:
- [pwd]
- [ls]
- [cd]
- [touch]
- [cp]
- [mv]
- [rm]
- [find]
- [man]
- [history]

### Reading and searching:
- [cat]
- [less]
- [head]
- [tail]
- [grep]

### Text and data processing:
- [tr]
- [sed]
- [cut]
- [awk]
- [sort]
- [uniq]
- [comm]
- [rev]
- [jq]

### Pipes and redirecting (Quotes added around commands due to markdown formatting issues):
- ["\|"]
- [">"]
- [">>"]
- ["<"]
- ["2>"]
- ["2>/dev/null"]
- [tee]

### Hashing and encoding:
- [sha256sum]
- [echo]
- [printf]
- [cut]
- [jq@base64d]

### Shell scripting and automation
- [#!/bin/bash]
- [chmod +x file.sh]
- [./file.sh]
- [for ... do ... done]
- [if ... then ... fi]
- [$1, $2]
- [$?]
- [$(command)]
- [&&]
- [\|\|]

### PowerShell Commands
- [Get-ChildItem]
- [Get-Alias]
- [Where-Object]
- [Select-Object]
- [ForEach-Object]

### Text editors
- [nano]
- [vim]

### Security and permissions
- [sudo]
- [chmod]
- [$PATH]
- [curl]
- ["--"]
- [.bash_history]
- [powershell.exe - EncodedCommand]


## Further research:
- Wildcard Injection: How can you prevent wildcard injection attacks,         such as the one with rm * shown in the slides?
- The "Curl | Bash" Problem: Find a recent example of a supply-chain attack where a remote script was compromised. If you must install software this way, what specific steps should you take to verify the script's integrity before running it?
- Principle of Least Privilege: Why is sudo safer than logging in as root directly? Research the concept of the "Audit Trail" in system logs. How does sudo help track who did what?



