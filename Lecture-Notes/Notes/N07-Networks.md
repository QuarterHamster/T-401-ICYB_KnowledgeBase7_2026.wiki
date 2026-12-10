# N07 – Networks

**Course:** T-401-ICYB — Introduction to Cyber Security  
**Lecture:** Lecture 7 – Computer Networks  
**Date:** 1 December 2026  

## Short summary

In this lecture, we learned how computer networks work and how devices communicate with each other. We covered IP addresses, routing, TCP, UDP, DNS, DHCP and common network security threats.

We also learned about network protection, firewalls, VPNs and encryption. In Lab 7, we applied these concepts by exploring network services and investigating potential security weaknesses.

## Terminology/Concepts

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
- Link layer, MAC addresses and packet switching
- Longest prefix match and autonomous systems
- Port forwarding, UPnP and carrier-grade NAT
- Application protocols: HTTP, HTTPS, SSH, Telnet, FTP, SMB and email
- TLS handshake, certificates and HTTP cookies
- DNS poisoning, rogue DHCP and email authentication

### Key concepts

| Concept | Explanation |
|---|---|
| IP addressing | Identifies network interfaces and allows packets to be routed between networks. |
| CIDR | Represents network prefixes and IP address ranges. |
| TCP | Provides reliable and ordered data delivery. |
| UDP | Provides connectionless communication without guaranteed delivery. |
| DNS | Resolves domain names into network information. |
| DHCP | Automatically provides network configuration. |
| TLS | Protects network communication through encryption, integrity and authentication. |
| BGP | Exchanges routing information between autonomous systems. |
| RPKI | Helps validate authorized BGP route origins. |

See [G07 Networks](G07-Networks) for the complete terminology glossary, definitions, examples and related concepts.

## How networks communicate

| Layer | Role | Examples |
|---|---|---|
| Link | Transfers frames within a local network. | Ethernet, Wi-Fi, MAC addresses |
| Network | Addresses and forwards packets between networks. | IP, routing |
| Transport | Communicates between application endpoints using ports. | TCP, UDP |
| Application | Defines how applications exchange information. | HTTP, DNS, SSH, MQTT |

IP provides best-effort delivery: it does not guarantee delivery, ordering, latency or confidentiality. IPv4 uses 32-bit addresses. A `/28` prefix contains 16 addresses, normally 14 usable host addresses on a conventional subnet.

Routers forward packets hop by hop and select the most specific matching route (longest prefix match). BGP exchanges reachability between autonomous systems according to routing policy; RPKI-based origin validation helps detect unauthorized origins.

NAT commonly translates both addresses and ports, allowing multiple devices to share an external IPv4 address. It is not a substitute for a firewall. Port forwarding and UPnP can create inbound mappings, while carrier-grade NAT shares public addresses among customers.

Sources: [RFC 791](https://www.rfc-editor.org/rfc/rfc791), [RFC 4632](https://www.rfc-editor.org/rfc/rfc4632), [RFC 3022](https://www.rfc-editor.org/rfc/rfc3022), [RFC 4271](https://www.rfc-editor.org/rfc/rfc4271).

## Application protocols and security

| Protocol | Purpose and security considerations |
|---|---|
| HTTP / HTTPS | HTTP exchanges web requests and responses; HTTPS protects them with TLS. Cookies can maintain session state. A valid certificate does not guarantee a trustworthy website. |
| SSH / Telnet | SSH provides encrypted remote access; Telnet normally transmits data in plaintext. |
| DNS / DHCP | DNS resolves names; DHCP provides network configuration. Both require protections against malicious responses. |
| SMTP / IMAP / POP3 | SMTP transfers mail; IMAP and POP3 retrieve it. SPF, DKIM and DMARC help authenticate sending domains. |
| FTP / SMB | File transfer and sharing; restrict access, avoid plaintext FTP and require appropriate SMB security controls. |
| MQTT | Publish-subscribe messaging; authentication, topic permissions and TLS help protect messages. |

TLS 1.3 negotiates cryptographic parameters and establishes shared keys; certificate validation authenticates the server in ordinary HTTPS. Network metadata such as IP addresses, timing and packet sizes can remain visible.

Firewalls enforce traffic rules; VPNs protect traffic within a tunnel but shift trust to the VPN operator; Tor uses multiple relays to reduce linkability without guaranteeing anonymity.

Sources: [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446), [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110), [RFC 4251](https://www.rfc-editor.org/rfc/rfc4251), [RFC 7489](https://www.rfc-editor.org/rfc/rfc7489), [NIST Firewall Guidelines](https://csrc.nist.gov/pubs/sp/800/41/r1/final).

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

## TCP and UDP comparison

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Reliable delivery | Yes | Not guaranteed |
| Ordered delivery | Yes | Not guaranteed |
| Retransmission | Supported | Not built into the protocol |
| Overhead | Higher | Lower |
| Examples | SSH, SMTP | Real-time communication, many DNS queries |

### TCP three-way handshake

```text
Client                         Server
   |                              |
   |------------ SYN ------------>|
   |<--------- SYN-ACK -----------|
   |------------ ACK ------------>|
   |                              |
   |     Connection established   |
```

Sources: [RFC 9293 – TCP](https://www.rfc-editor.org/rfc/rfc9293) and [RFC 768 – UDP](https://www.rfc-editor.org/rfc/rfc768).

## Connections to earlier lectures

| Earlier lecture | Connection to networking |
|---|---|
| [N02 Virtualization](N02-Virtualization) | Virtual machines provide isolated environments for network security testing. |
| [N03 CLI](N03-CLI) | Command-line utilities allow us to investigate network services and process results. |
| [N04 OS](N04-OS) | Operating systems manage network interfaces, services and access permissions. |
| [N05 Cryptography](N05-Cryptography) | TLS, SSH and DNSSEC apply cryptographic techniques to network security. |
| [N06 OSINT](N06-OSINT) | Public network information can help identify systems and potential security risks. |

---

## Lab 7 – Network Scanning

**Date:** 1 December 2026  
**Lab:** The Inside Job  
**Result:** All 10 flags found.

> **Privacy note:** Sensitive lab IP addresses, network ranges, hostnames, usernames, credentials and flag values have been omitted or replaced with generic placeholders.

### Overview

The purpose of this lab was to investigate an internal network, identify active devices and examine the services running on them.

We used network scanning and service enumeration to discover devices, identify open ports and investigate potential security weaknesses.

The network appeared to be a residential smart-home network containing a router, smart TV, security camera, NAS and smart-home hub.

**Final result:** All 10 flags were found and accepted by the lab drop point.

### Tools

The main tools used during Lab 7 were:

- `ssh`
- `nmap`
- `curl`
- `gobuster`
- `ftp`
- `smbclient`
- `mosquitto_sub`
- `telnet`
- `grep`
- `ls`
- `cat`

See [C07 Networks – Tools & Commands](C07-Networks) for categorized tools, syntax, flags, operating systems and documentation.

### Authorized testing scope

Testing was authorized only within the assigned internal network range, from the designated jump host.

The jump host itself, external infrastructure and other students' sessions were excluded from security testing.

### Network discovery

We first connected to the university jump host using SSH. From there, we scanned the assigned network.

#### Host discovery

Host discovery was performed before port and service enumeration. The command syntax is documented in [C07 Networks](C07-Networks).

The original discovery identified six active hosts, including the jump host. Only the five designated target devices were subject to service enumeration.

#### Identified devices

| Host identifier | Device | Description |
|---|---|---|
| `HOST_01` | Router | Wireless router |
| `HOST_02` | Smart TV | Smart TV / media device |
| `HOST_03` | Security camera | IP security camera |
| `HOST_04` | NAS | Network storage |
| `HOST_05` | Smart-home hub | Smart-home automation hub |
| `HOST_06` | Jump host | University access machine, excluded from security testing |

#### Conceptual network diagram

```text
                  Authorized lab access
                           |
                       Jump host
                           |
                 Internal target network
                           |
       +---------+---------+---------+---------+
       |         |         |         |         |
     Router   Smart TV   Camera     NAS    Smart-home
                                               hub
```

This diagram illustrates the discovered device types and the logical lab access arrangement. It does not represent verified physical connections.

### What we learned

This lab demonstrated how network scanning and service enumeration can reveal information about devices and their security.

We learned how to identify active hosts, scan ports, identify service versions and investigate protocols such as FTP, SMB, MQTT, HTTP, UPnP, RTSP and Telnet.

The most important lesson was that services can expose sensitive information when authentication and access controls are not configured correctly.

By investigating the devices systematically, we identified multiple weaknesses and successfully recovered all 10 flags.

---

## Further research

### Why is NAT not a firewall, and what breaks when UPnP is disabled?

NAT translates addresses and often ports. A missing inbound mapping may prevent unsolicited connections, but this is not a comprehensive security policy.

UPnP can allow local applications to request inbound port mappings. Disabling automatic mappings can affect peer-to-peer applications, multiplayer games and self-hosted services that rely on them. Ordinary outbound browsing usually continues.

Explicit firewall rules and carefully managed forwarding are preferable to relying on NAT alone.

**Sources:**

- [RFC 3022 – Traditional NAT](https://www.rfc-editor.org/rfc/rfc3022)
- [RFC 6886 – NAT-PMP](https://www.rfc-editor.org/rfc/rfc6886) (related automatic mapping mechanism)
- [NIST Firewall Guidelines](https://csrc.nist.gov/pubs/sp/800/41/r1/final)

### How can a corporate firewall inspect HTTPS, and how can this weaken security?

An organization can configure managed clients to trust an inspection proxy's certificate authority.

The proxy terminates the client TLS connection and establishes a separate TLS connection to the destination. It can inspect plaintext between these connections.

```text
Client  <-- TLS -->  Inspection proxy  <-- TLS -->  Web server
                           |
                    Decrypted traffic
                      inspection
```

This changes the end-to-end trust model. Weak certificate validation, insecure TLS settings, compromised proxy keys or excessive logging can expose information.

Inspection should be governed by clear policy and appropriate privacy and security controls.

**Sources:**

- [RFC 8446 – TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- [RFC 9525 – Service Identity in TLS](https://www.rfc-editor.org/rfc/rfc9525)

### Can DNS poisoning expose a bank's HTTPS session, and why is DNSSEC not universal?

A forged DNS answer can redirect a browser to an unintended server, but it does not by itself let that server decrypt a properly authenticated HTTPS session.

The browser checks that the certificate is trusted and matches the requested hostname. Certificate errors trigger warnings or connection failures.

HTTP Strict Transport Security (HSTS) can enforce HTTPS and prevent bypassing certificate errors for known HSTS hosts. Protection can fail if trust is compromised or users bypass warnings where allowed.

DNSSEC authenticates signed DNS records but does not encrypt DNS traffic.

Deployment requires signing, key management, a valid chain of trust and validating resolvers. Operational complexity and incomplete adoption across domains and resolvers limit its coverage.

**Sources:**

- [RFC 4033 – DNSSEC](https://www.rfc-editor.org/rfc/rfc4033)
- [RFC 8446 – TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- [RFC 9525 – Service Identity in TLS](https://www.rfc-editor.org/rfc/rfc9525)
- [RFC 6797 – HSTS](https://www.rfc-editor.org/rfc/rfc6797)

The three questions above are adapted from the lecture's further studies section. The answers are explanatory summaries, not claims of additional lab experiments.

### How does DNSSEC protect DNS information?

DNSSEC uses digital signatures to verify the authenticity and integrity of DNS records. It helps prevent forged DNS information but does not encrypt DNS queries.

**Source:** [RFC 4033](https://www.rfc-editor.org/rfc/rfc4033).

### What is BGP hijacking?

BGP hijacking occurs when unauthorized routing announcements are accepted by other networks. This can redirect traffic, disrupt connectivity or allow traffic interception.

**Source:** [RFC 4272 – BGP Security Vulnerabilities](https://www.rfc-editor.org/rfc/rfc4272).

### How does RPKI improve routing security?

RPKI helps network operators verify whether an autonomous system is authorized to originate a particular network prefix. It does not validate the entire routing path.

**Source:** [RFC 6480](https://www.rfc-editor.org/rfc/rfc6480).

### What are common MQTT security weaknesses?

MQTT brokers can expose sensitive information when authentication, encryption or topic permissions are incorrectly configured.

These risks can be reduced by using authentication, TLS and appropriate access controls.

**Source:** [Mosquitto Documentation](https://mosquitto.org/documentation/).

### Why are FTP and Telnet considered insecure?

Traditional FTP and Telnet do not encrypt communication by default. Credentials and transmitted information may therefore be exposed to someone monitoring network traffic.

Encrypted alternatives include SFTP for file transfers and SSH for remote access.

**Sources:**

- [RFC 959 – FTP](https://www.rfc-editor.org/rfc/rfc959)
- [RFC 854 – Telnet](https://www.rfc-editor.org/rfc/rfc854)
- [RFC 4251 – SSH](https://www.rfc-editor.org/rfc/rfc4251)

## Key takeaways

- Network scanning helps identify exposed devices and services.
- TCP and UDP provide different communication characteristics.
- Encryption and authentication are important for secure communication.
- Incorrect network configurations can expose sensitive information.
- Network segmentation and access controls can reduce security risks.
- NAT should not be treated as a replacement for a firewall.
- DNSSEC and RPKI address different aspects of Internet infrastructure security.
- HTTPS protects communication but does not guarantee that a website is trustworthy.
- Security testing must only be performed on authorized systems.

## Questions for discussion

- Why should internal networks not automatically be considered trustworthy?
- How can network segmentation reduce the risks associated with insecure IoT devices?
- What are the security and performance trade-offs between TCP and UDP?
- Why are encryption and authentication both necessary for secure communication?
- How can organizations balance network monitoring with user privacy?

## References

The lecture notes are based on Lecture 7 – Computer Networks (Part 2), 1 December 2026, and Lab 7 – The Inside Job.

Public technical references are linked in the relevant sections.

See [L07 Networks – Online Resources](L07-Networks) for the complete collection of documentation, learning resources and further reading.

## Related pages

| Page | Description |
|---|---|
| [G07 Networks](G07-Networks) | Terminology, definitions and related concepts. |
| [C07 Networks](C07-Networks) | Tools, commands, usage examples and documentation. |
| [L07 Networks](L07-Networks) | Online resources and further reading. |
| [N06 OSINT](N06-OSINT) | Previous lecture. |
| [N08 Web Security](N08-Web-Security) | Next lecture. |

---

[Back to Home](Home)