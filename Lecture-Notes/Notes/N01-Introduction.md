# 23th November Topic: Introduction to Cyber Security

## Short summary:
This lecture was an introduction about the things that we would learn in this course. This lecture also went over the weights of the grades, The equipment needed. And the GenAI policy. The lecture also gives a warning about running random executables from the internet. This lecture also talked about the history of cyber attacks from 1971 to 2016. This lecture also talked about cyber defense and stuff like CIA triad

### Lab 1 summary:
In this lab we checked each individual software on our computers and checked if there was a vulnerability in some software. We also checked what version the software's where on. And then made a report using LaTex

## Terminology/Concepts:
- [Attack surface](T01-Introduction#attack-surface)
- [Attack Surface Reduction](T01-Introduction#attack-surface-reduction)
- [CIA triad](T01-Introduction#cia-triad)
- [Ransomware](T01-Introduction#ransomware)
- [Botnet](T01-Introduction#botnet)
- [Zero-day](T01-Introduction#zero-day)
- [CVE](T01-Introduction#cve)
- [CVSS](T01-Introduction#cvss)
- [Least privilege](T01-Introduction#least-privilege)
- [Defense in depth](T01-Introduction#defense-in-depth)
- [Worm](T01-Introduction#worm)

- [Patch management](T01-Introduction#patch-management)
- [Software inventory](T01-Introduction#software-inventory)
- [Security patch](T01-Introduction#security-patch)
- [Remediation](T01-Introduction#remediation)
- [CVE ID](T01-Introduction#cve-id)
- [NVD](T01-Introduction#nvd)
- [Vendor security advisory](T01-Introduction#vendor-security-advisory)

# Tools

### General
- cve.org
- NVD (nvd.nist.gov)
- CVE Details
- Exploit-DB
- Vendor security advisories (e.g. MSRC, Mozilla)
- CVSS scores
- LaTeX (report template)

### Windows
- `winget list`
- PowerShell `Get-ItemProperty` (registry uninstall keys)
- Windows Update
- Settings > Apps > Installed apps

### Linux
- `dpkg -l` (Debian/Ubuntu)
- `rpm -qa` (Red Hat/Fedora)
- `pacman -Q` (Arch)
- `apt update && apt upgrade`
- `dnf upgrade`
- `pacman -Syu`

### macOS
- `system_profiler SPApplicationsDataType`
- `brew list --versions`
- `brew list --cask --versions`
- `brew outdated`
- `softwareupdate --list`
- System Settings > General > Software Update
- App Store > Updates

## Further research 

- CIA triad vs. Parkerian Hexad, STRIDE and IAAA
- CVSS scoring: how severity is calculated
- Aurora Generator Test
- Zero-day market and vulnerability brokers
- Why severity is not the same as risk

### Cyber attakcs

- Morris Worm
- Citibank heist
- Melissa email worm
- Operation Olympic Games / Stuxnet 
- Ukrainian power grid hack 
- Mirai botnet
- WannaCry ransomware 
