# Terminology Glossary

## Attack Surface
- **Definition:** The sum of all the places where an attacker could try to exploit a system, its organisation, or its users.

### Attack surface
- **Definition:** The sum of all potential vulnerabilities in a system where an attacker could try to subvert its intended purpose. It has a digital part (websites, APIs, open ports, third-party libraries), a physical part (laptops, USB drives, IoT devices, server access) and a human part (phishing, weak passwords, insiders).
- **Context/Example:** An unused web server with an open port adds to the attack surface even if nobody uses it.
- **Related Concepts:** Attack Surface Reduction, Vulnerability, Social Engineering, Software Supply Chain.
- **Source:** Lecture 01: Introduction to Cyber Security.

### Attack Surface Reduction
- **Definition:** Shrinking the number of possible entry points so the system is easier to monitor and defend. This is done by removing unused assets, segmenting networks, applying least privilege, hardening systems and training users.
- **Context/Example:** Closing unneeded network ports and deleting legacy servers.
- **Related Concepts:** Attack Surface, Least Privilege, Network Segmentation, Zero Trust.
- **Source:** Lecture 01: Introduction to Cyber Security.

---

## Malware
- **Definition:** Software designed to harm, disrupt, or gain unauthorised access to systems and data.

### Botnet
- **Definition:** A network of compromised machines controlled remotely by an attacker, often used for DDoS attacks.
- **Context/Example:** The 2016 Mirai botnet took over IoT devices with factory-default credentials and caused outages at major services.
- **Related Concepts:** Command and Control, DDoS, IoT, Mirai.
- **Source:** Lecture 01: Introduction to Cyber Security.

### Ransomware
- **Definition:** Malware that encrypts a victim's data and demands payment to restore access.
- **Context/Example:** The WannaCry attack of 2017 locked files on infected machines and demanded payment.
- **Related Concepts:** Availability, Worm, Backups, WannaCry.
- **Source:** Lecture 01: Introduction to Cyber Security.

### Worm
- **Definition:** Malware that copies itself from machine to machine across networks without user action.
- **Context/Example:** The Morris Worm (1988) spread much faster than its author intended and disabled about 6,000 computers.
- **Related Concepts:** Trojan, Monoculture, Morris Worm, Melissa.
- **Source:** Lecture 01: Introduction to Cyber Security.

---

## Security Goals and Principles
- **Definition:** The properties a system should protect and the design rules that help achieve them.

### CIA triad
- **Definition:** A model of three core security goals: Confidentiality (no unauthorised disclosure), Integrity (no unauthorised modification) and Availability (usable when needed). Most attacks violate at least one.
- **Context/Example:** Ransomware attacks availability, while a data leak attacks confidentiality.
- **Related Concepts:** Authenticity, Non-repudiation, Parkerian Hexad, STRIDE.
- **Source:** Lecture 01: Introduction to Cyber Security.

### Defense in depth
- **Definition:** Layering several security controls so that if one fails, others still protect the system.
- **Context/Example:** A firewall, OS patching, least privilege and user training used together.
- **Related Concepts:** Least Privilege, Fail-Safe Defaults, Network Segmentation.
- **Source:** Lecture 01: Introduction to Cyber Security (covered in full in Lecture 11).

### Least privilege
- **Definition:** Giving each user or process only the access it needs, and only for as long as it needs it.
- **Context/Example:** A regular user account without admin rights cannot install system-wide malware.
- **Related Concepts:** Fail-Safe Defaults, Attack Surface Reduction, Defense in Depth.
- **Source:** Lecture 01: Introduction to Cyber Security.

---

## Vulnerabilities and Databases
- **Definition:** Concepts and resources for identifying, naming and rating security flaws.

### CVE
- **Definition:** Common Vulnerabilities and Exposures: an index of publicly disclosed vulnerabilities. Each record lists the affected product, version and what is broken.
- **Context/Example:** Looking up your installed browser version to see whether any CVEs apply to it.
- **Related Concepts:** CVE ID, CVSS, NVD, Exploit-DB.
- **Source:** Lecture 01: Introduction to Cyber Security; Lab 1: The Armoury Audit.

### CVE ID
- **Definition:** The unique identifier of a CVE record, written as CVE-year-number.
- **Context/Example:** In the Lab 1 report, each finding is listed with its CVE ID, severity and source link.
- **Related Concepts:** CVE, NVD, Vulnerability.
- **Source:** Lab 1: The Armoury Audit.

### CVSS
- **Definition:** Common Vulnerability Scoring System: a 0 to 10 severity rating for a vulnerability. Severity is not the same as your actual risk, which also depends on whether you run the affected version and whether it is exposed.
- **Context/Example:** A critical flaw in software you do not have installed poses no risk to you.
- **Related Concepts:** CVE, NVD, Risk, Severity.
- **Source:** Lecture 01: Introduction to Cyber Security; Lab 1: The Armoury Audit.

### NVD
- **Definition:** The National Vulnerability Database (nvd.nist.gov): an annotated database of CVEs that adds severity scores and affected-version data.
- **Context/Example:** Searching NVD for a product and version to find its high and critical CVEs.
- **Related Concepts:** CVE, CVSS, cve.org, CVE Details.
- **Source:** Lecture 01: Introduction to Cyber Security; Lab 1: The Armoury Audit.

### Vendor security advisory
- **Definition:** An official notice from a software vendor describing a security flaw, which versions are affected, and how to fix it.
- **Context/Example:** Microsoft Security Response Center or Mozilla advisories, cited as sources in the report.
- **Related Concepts:** CVE, Security Patch, Public Disclosure.
- **Source:** Lab 1: The Armoury Audit.

### Zero-day
- **Definition:** A vulnerability unknown to the vendor, so no patch exists yet. Nation states and brokers pay large sums for working zero-day exploits.
- **Context/Example:** Brokers advertise prices of up to $10 million for a full-chain Windows exploit.
- **Related Concepts:** Bug Bounty, Exploit, Vulnerability Broker, Patch.
- **Source:** Lecture 01: Introduction to Cyber Security.

---

## Patch Management
- **Definition:** The ongoing process of finding, testing and installing software updates to keep systems secure.

### Patch management
- **Definition:** The process of tracking installed software, checking for missing updates and applying them in a timely way to close known vulnerabilities.
- **Context/Example:** Running Windows Update, `apt upgrade` or `brew outdated` to find pending updates.
- **Related Concepts:** Security Patch, Software Inventory, Remediation, CVE.
- **Source:** Lab 1: The Armoury Audit.

### Remediation
- **Definition:** Fixing a discovered weakness, usually by patching, updating or reconfiguring the affected software.
- **Context/Example:** After submitting the report, updating the outdated browser you identified.
- **Related Concepts:** Patch Management, Security Patch, Security Posture.
- **Source:** Lab 1: The Armoury Audit.

### Security patch
- **Definition:** A software update that fixes one or more security vulnerabilities.
- **Context/Example:** An OS update marked as a security update, listed among the pending updates.
- **Related Concepts:** Patch Management, CVE, Vendor Security Advisory, Zero-day.
- **Source:** Lab 1: The Armoury Audit.

### Software inventory
- **Definition:** A list of all installed software and its exact versions, including anything installed manually outside a package manager.
- **Context/Example:** Output of `winget list`, `dpkg -l` or `system_profiler SPApplicationsDataType`.
- **Related Concepts:** Package Manager, Patch Management, Attack Surface.
- **Source:** Lab 1: The Armoury Audit.