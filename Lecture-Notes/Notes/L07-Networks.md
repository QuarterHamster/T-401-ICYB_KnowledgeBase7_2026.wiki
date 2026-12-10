
# L07 – Networks

**Course:** T-401-ICYB — Introduction to Cyber Security  
**Lecture:** Lecture 7 – Computer Networks  
**Date:** 1 December 2026  

## Short summary

In this lecture, we learned how computer networks work and how devices communicate with each other. We covered IP addresses, routing, TCP, UDP, DNS, DHCP and common network security threats.

We also learned about network protection, firewalls, VPNs and encryption. In Lab 7, we applied these concepts by exploring network services and investigating potential security weaknesses.

## Lecture topics

- IP addressing and IPv4
- CIDR and network ranges
- Network Address Translation (NAT)
- TCP and UDP
- DNS and DNSSEC
- DHCP
- Routing and BGP
- Resource Public Key Infrastructure (RPKI)
- TLS and secure communication
- Firewalls, VPNs and Tor
- Network scanning and service enumeration

## Network security threats

| Threat | Explanation | Possible defence |
|---|---|---|
| SYN flood | Exhausts resources using incomplete TCP connections. | SYN cookies and rate limiting. |
| IP spoofing | Falsifies the source IP address of packets. | Source address filtering. |
| DNS cache poisoning | Introduces false information into a DNS cache. | DNSSEC validation. |
| Man-in-the-middle attack | Intercepts or manipulates communication. | TLS and certificate validation. |
| BGP hijacking | Redirects traffic through unauthorized routing announcements. | RPKI and route filtering. |
| Rogue DHCP | Provides unauthorized network configuration. | DHCP snooping. |
| UDP amplification | Uses spoofed requests to generate larger responses toward a victim. | Source address filtering and rate limiting. |

## Lab 7 – Network Scanning

**Result:** All 10 flags found.

The purpose of this lab was to investigate an internal network, identify active devices and examine the services running on them.

We used Nmap, curl, FTP, SMB, MQTT, Gobuster and Telnet to discover devices, identify open ports and investigate potential security weaknesses.

See [1st December Networks](1st-December-Networks) for the complete lab documentation, commands, findings and conceptual network diagram.

## Key takeaways

- Network scanning helps identify exposed devices and services.
- TCP and UDP provide different communication characteristics.
- Encryption and authentication are important for secure communication.
- Incorrect network configurations can expose sensitive information.
- Network segmentation and access controls can reduce security risks.
- Security testing must only be performed on authorized systems.

## Related pages

| Page | Description |
|---|---|
| [1st December](1st-December) | Original lecture notes. |
| [1st December Networks](1st-December-Networks) | Lab 7 documentation and technical details. |
| [1st December Terminology Networks](1st-December-Terminology-Networks) | Network concepts and terminology. |
| [1st December Networks Resources](1st-December-Networks-Resources) | References and further research. |
| [Terminology Glossary](Terminology-Glossary) | General cybersecurity terminology. |
| [Tools & Commands Compendium](Tools-&-Commands-Compendium) | Cybersecurity tools and commands. |
| [Online Resources Library](Online-Resources-Library) | Additional learning resources. |

---

[Back to Home](Home)
