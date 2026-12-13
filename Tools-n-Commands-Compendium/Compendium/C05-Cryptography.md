# Commands
## less
Terminal pager used to view text files or piped command output one screen at a time with forward and backward scrolling and search.
- `-R`: Render raw ANSI color escape sequences (useful when viewing colored enumeration output from LinPEAS).
- `-i`: Perform case-insensitive searches by default unless uppercase characters are used.
- `-N`: Display line numbers at the start of each line.

# Tools
## cron
Background scheduling daemon that runs recurring tasks at specified times or intervals.
- `-f` / `-n`: Run in the foreground instead of detaching as a background daemon.
- `-s`: Send job output to syslog rather than mailing it.
**How to install**
Pre-installed on most Linux distributions, or install via your distribution package manager (such as `cron` or `cronie`).
**Source:**
- [cron(8) Linux Manual Page](https://www.man7.org/linux/man-pages/man8/cron.8.html)

## gtfobins
Reference catalog of Unix/Linux binaries and how misconfigured permissions or execution contexts can affect system security.
**Source:**
- [GTFOBins](https://gtfobins.github.io/)

## LinPEAS
Enumeration script that inspects Linux/Unix systems for configuration weaknesses, permission issues, and security exposure paths.
- `-a`: Run thorough/all enumeration checks.
- `-n`: Disable third-party online lookups.
**How to install**
Download the script from the PEASS-ng repository releases and make it executable (`chmod +x linpeas.sh`).
**Source:**
- [PEASS-ng / linPEAS README](https://github.com/peass-ng/PEASS-ng/blob/master/linPEAS/README.md)