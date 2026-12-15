# N06 – OSINT/OPSEC & Computer Networks (Part 1)

**Date:** 30th November 2026
**Topic:** Open Source Intelligence (OSINT), Operational Security (OPSEC), and Computer Networks (Part 1: Layers 1–2)

## Short summary:
The first half of the lecture introduced Open Source Intelligence (OSINT), collecting and analyzing publicly available, legally accessible information. Alongside Operational Security (OPSEC) to avoid reciprocal surveillance and cross-contamination. The second half introduced computer networking fundamentals, covering LAN/Internet components, the OSI and TCP/IP models, packet switching, addressing, and Layer 1–2 vulnerabilities such as ARP poisoning, MAC flooding, rogue access points, Bluetooth flaws, and BadUSB. In Lab 6, we selected an Icelandic target organization and conducted strictly passive, legal OSINT reconnaissance using at least three documented methods and proper BibTeX citations to plan (but not execute) an attack.

## Terminology/Concepts:
* **OSINT & OPSEC:**
  * [OSINT (Open Source Intelligence)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#OSINT)
  * [OPSEC (Operational Security)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#OPSEC)
  * [Reciprocal Surveillance](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#Reciprocal_Surveillance)
  * [Google Dorking](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#Google_Dorking)
  * [Doxing](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#Doxing)
  * [Certificate Transparency (CT)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#CT)
  * [EXIF Metadata](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#EXIF)
  * [Technology Stack Fingerprinting](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#TechStack_and_Fingerprint)
  * [Sock Puppet](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#Sock_Puppet) * [Tails OS](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#Tails_OS)
* **Networks (Part 1 — Layers 1 & 2):**
  * [Switch](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#Switch), [Router](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#Router), and [Home Router](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#HomeRouter)
  * [Autonomous System (AS)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#AS) and [Internet eXchange (IX)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#IX)
  * [Packet Switching](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#Packet_Switching)
  * [OSI Model](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#OSIModel) vs. [TCP/IP Reference Model](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#TCP/IP)
  * [MAC Address](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#mac-address), [IP](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#ip) Address, and [Socket](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#Socket)
  * [ARP (Address Resolution Protocol)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#ARP) and [ARP Poisoning](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#ARP_Poisoning)
  * [MAC Flooding](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#MAC_Flooding) and [Port Security](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#Port_Security)
  * [Dynamic ARP Inspection (DAI)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#Dynamic_ARP) and [802.1X](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#802.1X)
  * [Rogue Access Point](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#Rogue_Access_Point) and [Deauthentication Attack](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#Deauthentication_Attack)
  * [BadUSB](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#BadUSB)
  
  ## Key concepts
  | Concept | Explanation |
  | :--- | :--- |
  | **[OSINT](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#OSINT)** | Collecting, analyzing, and acting on publicly available and legally accessible information without hacking. |
  | **[OPSEC](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#OPSEC)** | Protecting individual data points that could be aggregated to reveal an investigator's identity, location, or intent. |
  | **[Certificate Transparency (CT)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#CT)** | Public logs of issued TLS certificates that enable passive subdomain discovery without contacting the target. |
  | **[Packet Switching](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#Packet_Switching)** | Splitting data into packets that may take independent paths and are reassembled at the receiver. |
  | **Layer 2 Trust Gap** | Ethernet, Wi-Fi, ARP, and USB lack built-in authentication; effective controls sit in the switch (Port Security, DAI, 802.1X). |
  
  See the **[Terminology Glossary](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary)** for definitions, examples, and related concepts.
  
  ## Tools:
  * **[Search & Web Recon](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C06-OSINT#SearchEngine):** Google Dorks (`site:`, `filetype:`, `intitle:`), DuckDuckGo, Bing, Yandex, The Wayback Machine, Wappalyzer
  * **[DNS & Certificates](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C06-OSINT#DNS_and_crt):** `dig`, `whois`, `crt.sh`, DNSDumpster
  * **[Metadata & Imagery](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C06-OSINT#Metadata):** `pdfinfo`, `exiftool`, Sherlock, Epieos, Yandex Images, Google Lens, TinEye, Google Earth, SunCalc
  * **[OPSEC & Citations](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C06-OSINT#Opsectools):** Virtual Machines (VMs), Tails OS, VPN, Tor, Zotero (BibTeX)
  * **Networking (Part 1):** `nmap` (covered in detail in [C07-Networks](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C07-Networks))
  
  ## Online Resources:
  * [OSINT Framework](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/L06-OSINT#OSINT_Framework)
  * [DNSDumpster](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/L06-OSINT#DNSDumpster)
  * [crt.sh (Certificate Search)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/L06-OSINT#crt.sh)
  * [Bellingcat's Online Investigation Toolkit](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/L06-OSINT#Bellingcat)
  * [OWASP WSTG – Information Gathering (Passive)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/L06-OSINT#OWASP)
  
  ## [Further research](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/L06-OSINT#FurtherL6):
  * Look at two or three of the Bluetooth attacks named on the slide (**BlueBorne**, **BleedingTooth**, **BIAS**, **KNOB**) and explain how they worked and which Bluetooth design decisions made each attack possible.
  * Research what the best protection is against Bluetooth attacks.
  * Explain how to prevent or defend against attacks that use rogue access points, distinguishing between what you as an individual can do and what organizations can do.