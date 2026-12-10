# Tools & Commands Compendium

[Back to Lecture 04 — Operating System Basics](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/N04-OS)

Commands from lecture slides 22–28 and 37–44. Use administrative commands only on systems you manage. Names, availability and log access vary by OS/version.

## journalctl (Linux/systemd)
Read the binary systemd journal. Example: `journalctl -u ssh --since "1 hour ago" -p err`.
- `-u` selects a service; `--since` selects the starting time; `-p err` includes errors and more severe messages.
- `-b` current boot; `-b -1` previous boot; `-k` kernel messages; `-f` live follow; `-g PATTERN` filter.
- Plain-text logs under `/var/log/` can instead be inspected with `less` and `grep`.

## log (macOS)
Read the unified log: `log show --last 1h`.
- `--predicate 'process == "sshd"'` filters by process; `--info` / `--debug` include additional levels.
- `log stream` follows live events; `log collect` collects a log archive for incident review.
- Text logs may also exist in `/var/log/` and `~/Library/Logs/`.

## Get-WinEvent (Windows PowerShell)
Query Windows event logs (binary `.evtx`); Event Viewer is the GUI.
- `Get-WinEvent -FilterHashtable @{LogName='System'; Level=2; StartTime=(Get-Date).AddHours(-1)}`
- `Level=1` critical, `2` error, `3` warning; `-MaxEvents 50` limits results.
- `wevtutil` is another Windows event-log management utility.

## auditctl / ausearch / aureport (Linux)
Configure audit monitoring and read its records. Example: `sudo auditctl -w /etc/shadow -p wa -k pw-change` (lecture syntax).
- `-w` watches a path; `-p wa` selects writes and attribute changes; `-k` adds a search label.
- `ausearch -k pw-change` searches matching audit records; `aureport` summarizes events.
- Audit logs normally reside at `/var/log/audit/audit.log`; audit configuration requires appropriate privileges.

## auditpol (Windows)
Manage audit policy; `secpol.msc` provides a GUI.
- `auditpol /set /subcategory:"Logon" /success:enable /failure:enable` records both outcomes.
- Inspect events with Event Viewer or `Get-WinEvent`.

## auditreduce / praudit (macOS, legacy BSM)
Filter and print binary audit records on systems with BSM available.
- `auditreduce -d 20261126 -c lo | praudit -l` filters login-class events by date and prints them line by line.
- `sudo audit -s` reloads audit configuration; `/etc/security/audit_control` is the lecture's configuration path.
- Version caveat: confirm local availability; do not assume legacy BSM is enabled on modern macOS.

## ls / chmod / chown (Unix-like systems)
Inspect permissions, change mode bits and manage ownership.
- `ls -l file` displays mode and owner; `chmod 755 file` grants owner rwx, group/others r-x.
- `chown user file` changes ownership (requires appropriate privileges).
- Linux: `getfacl file` reads ACLs; `setfacl` manages ACLs; a `+` in `ls -l` may indicate extra access controls.

## sudo / passwd (Unix-like systems)
Run authorized administrative commands and change passwords.
- `sudo -l` lists the current user's delegated permissions; `sudo command` executes a permitted command.
- `passwd` changes the current user's password; use narrow administrative grants rather than unnecessary root access.

## icacls / Get-Acl (Windows)
Inspect and manage ACLs: `icacls file` or `Get-Acl file`.
- `icacls /grant` and `Set-Acl` manage permissions; `takeown /f file` takes ownership when authorized.
- `Start-Process -Verb RunAs` requests elevation; `Set-LocalUser` manages local accounts.

## systemctl / ps / top / kill (Linux)
Manage services and inspect processes.
- `systemctl start service` / `systemctl stop service`; `systemctl status service` inspects status.
- `ps aux` lists processes; `top` / `htop` monitor resource usage live.
- `kill PID` requests termination; `kill -9 PID` forces termination and should be a last resort.

## Get-Process / Get-Service (Windows)
Manage Windows processes and services through PowerShell.
- `Get-Process` lists processes; `Get-Process | Sort-Object CPU` sorts by CPU time.
- `Get-Service`, `Start-Service`, `Stop-Service` manage services; `Stop-Process -Id PID` terminates a process.

## crontab / schtasks (Scheduled jobs)
Inspect or manage jobs that run automatically.
- `crontab -l` lists your jobs; `crontab -e` edits them. System jobs may be configured in `/etc/crontab` or `/etc/cron.d/`.
- Fields: minute, hour, day of month, month, weekday; system crontabs also contain a user field.
- `30 3 * * *` means every day at 03:30. Windows uses Task Scheduler (`schtasks`); systemd uses timer units.
