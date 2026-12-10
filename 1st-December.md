# 1st December – Networks

**Course:** T-401-ICYB — Introduction to Cyber Security  
**Lecture:** Lecture 7 – Computer Networks  
**Date:** 1 December 2026  

## Short summary

In this lecture, we learned how computer networks work and how devices communicate with each other. We covered IP addresses, routing, TCP, UDP, DNS, DHCP and common network security threats.

We also learned about network protection, firewalls, VPNs and encryption. In Lab 7, we applied these concepts by exploring network services and investigating potential security weaknesses.

## Key concepts and terminology

| Term | Definition |
|---|---|
| IP | Protocol used to address and route packets between devices. |
| IPv4 | Version of IP that uses 32-bit addresses. |
| CIDR | Method of representing network prefixes and address ranges. |
| NAT | Translates network addresses between networks. |
| TCP | Connection-oriented protocol providing reliable and ordered delivery. |
| UDP | Connectionless protocol without guaranteed delivery. |
| DNS | Resolves domain names into network information. |
| DHCP | Automatically provides network configuration to devices. |
| HTTP | Protocol used to transfer web content. |
| HTTPS | HTTP communication protected by TLS. |
| TLS | Provides encryption, integrity and authentication. |
| SSH | Protocol for secure remote access. |
| SMTP | Protocol used to transfer email. |
| FTP | Protocol used to transfer files. |
| SMB | Protocol used for network file and resource sharing. |
| MQTT | Lightweight publish-subscribe messaging protocol. |
| BGP | Exchanges routing information between autonomous systems. |
| RPKI | Helps validate the authorized origins of BGP routes. |
| Firewall | Controls network traffic according to security rules. |
| VPN | Creates a protected connection across a network. |
| Tor | Improves privacy through onion routing. |

See the [Terminology Glossary](Terminology-Glossary) for additional terminology.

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

## Tools and commands

| Tool | Purpose | Usage example |
|---|---|---|
| Nmap | Discovers active devices and network services. | `nmap -sn <NETWORK_RANGE>` |
| curl | Sends requests to web servers. | `curl -I <URL>` |
| Gobuster | Discovers web directories and files. | `gobuster dir -u <URL> -w <WORDLIST>` |
| FTP client | Connects to FTP servers. | `ftp <HOST>` |
| smbclient | Lists and accesses SMB shares. | `smbclient -L <HOST>` |
| mosquitto_sub | Subscribes to MQTT topics. | `mosquitto_sub -h <HOST> -t <TOPIC>` |
| Telnet | Connects to remote text-based services without encryption. | `telnet <HOST> <PORT>` |
| grep | Searches text for matching patterns. | `grep "pattern" <FILE>` |
| ls | Lists files and directories. | `ls -la` |
| SSH | Provides secure remote access. | `ssh <USERNAME>@<HOST>` |

All examples use generic placeholders. Security testing must only be performed on authorized systems.

See the [Tools & Commands Compendium](Tools-n-Commands-Compendium) for additional information.

## Lab 7 – Network Scanning

**Result:** All 10 flags found.

> **Privacy note:** All IP addresses, network ranges, hostnames, usernames, credentials and flag values have been omitted or replaced with generic placeholders.

### Overview

The purpose of this lab was to investigate an internal network, identify active devices and examine the services running on them.

We used Nmap, curl, FTP, SMB, MQTT, Gobuster and Telnet to discover devices, identify open ports and investigate possible security weaknesses.

The network appeared to be a residential smart-home network containing a router, smart TV, security camera, NAS and smart-home hub.

### Network discovery

We first connected to the university jump host using SSH. From there, we scanned the assigned network.

```bash
nmap -sn <NETWORK_RANGE>
```

The `-sn` option performs host discovery without conducting a port scan.

The original scan identified six active hosts.

### Identified devices

| Host identifier | Device | Description |
|---|---|---|
| `HOST_01` | Router | Wireless router |
| `HOST_02` | Smart TV | Smart TV / media device |
| `HOST_03` | Security camera | IP security camera |
| `HOST_04` | NAS | Network storage |
| `HOST_05` | Smart-home hub | Smart-home automation hub |
| `HOST_06` | Jump host | University access machine |

### Conceptual network diagram

```text
        Simulated smart-home network
                     |
    +----------------+----------------+
    |                |                |
  Router          Smart TV         Camera
    |
    +----------------+----------------+
    |                |                |
   NAS          Smart-home hub    Jump host
```

This diagram illustrates the discovered device types and does not represent verified physical connections.

### What we learned

This lab demonstrated how network scanning and service enumeration can reveal information about devices and their security.

We learned how to identify active hosts, scan ports, identify service versions and investigate protocols such as FTP, SMB, MQTT, HTTP, UPnP, RTSP and Telnet.

The most important lesson was that services can expose sensitive information when authentication and access controls are not configured correctly.

By investigating the devices systematically, we identified multiple weaknesses and successfully recovered all 10 flags.

## Further research

### How does DNSSEC protect DNS information?

DNSSEC uses digital signatures to verify the authenticity and integrity of DNS records. It helps prevent forged DNS information but does not encrypt DNS queries.

Source: [RFC 4033](https://www.rfc-editor.org/rfc/rfc4033)

### What is BGP hijacking?

BGP hijacking occurs when unauthorized routing announcements are accepted by other networks. This can redirect traffic, disrupt connectivity or allow traffic interception.

Source: [RFC 4271](https://www.rfc-editor.org/rfc/rfc4271)

### How does RPKI improve routing security?

RPKI helps network operators verify whether an autonomous system is authorized to originate a particular network prefix. It does not validate the entire routing path.

Source: [RFC 6480](https://www.rfc-editor.org/rfc/rfc6480)

### What are common MQTT security weaknesses?

MQTT brokers can expose sensitive information when authentication, encryption or topic permissions are incorrectly configured.

These risks can be reduced by using authentication, TLS and appropriate access controls.

Source: [Mosquitto Documentation](https://mosquitto.org/documentation/)

### Why are FTP and Telnet considered insecure?

Traditional FTP and Telnet do not encrypt communication by default. This means that credentials and transmitted information may be exposed to someone monitoring network traffic.

Encrypted alternatives include SFTP and SSH.

Source: [RFC 4251 – SSH Protocol Architecture](https://www.rfc-editor.org/rfc/rfc4251)

## Key takeaways

- Network scanning helps identify exposed devices and services.
- TCP and UDP provide different communication characteristics.
- Encryption and authentication are important for secure communication.
- Incorrect network configurations can expose sensitive information.
- Network segmentation and access controls can reduce security risks.
- Security testing must only be performed on authorized systems.

## References

| Resource | Description |
|---|---|
| [Nmap Documentation](https://nmap.org/docs.html) | Official network scanning documentation. |
| [Nmap Host Discovery](https://nmap.org/book/man-host-discovery.html) | Explanation of host discovery techniques. |
| [RFC 9293 – TCP](https://www.rfc-editor.org/rfc/rfc9293) | TCP specification. |
| [RFC 768 – UDP](https://www.rfc-editor.org/rfc/rfc768) | UDP specification. |
| [RFC 4632 – CIDR](https://www.rfc-editor.org/rfc/rfc4632) | Network addressing and routing. |
| [RFC 8446 – TLS](https://www.rfc-editor.org/rfc/rfc8446) | TLS 1.3 specification. |
| [RFC 4033 – DNSSEC](https://www.rfc-editor.org/rfc/rfc4033) | DNS security. |
| [RFC 4271 – BGP](https://www.rfc-editor.org/rfc/rfc4271) | Border Gateway Protocol. |
| [RFC 6480 – RPKI](https://www.rfc-editor.org/rfc/rfc6480) | Routing security infrastructure. |
| [RFC 4251 – SSH](https://www.rfc-editor.org/rfc/rfc4251) | Secure Shell architecture. |
| [Mosquitto Documentation](https://mosquitto.org/documentation/) | MQTT broker documentation. |
| [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737) | IP addresses reserved for documentation. |

See the [Online Resources Library](Online-Resources-Library) for additional resources.