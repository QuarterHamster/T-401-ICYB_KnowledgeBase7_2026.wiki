# N07 – Networks

**Course:** T-401-ICYB — Introduction to Cyber Security  
**Lecture:** Lecture 7 – Computer Networks  
**Date:** 1 December 2026  

## Short summary

In this lecture, we learned how computer networks work and how devices communicate with each other. We covered IP addresses, routing, TCP, UDP, DNS, DHCP and common network security threats.

We also learned about network protection, firewalls, VPNs and encryption. In Lab 7, we applied these concepts by exploring network services and investigating potential security weaknesses.

## Terminology/Concepts

- [IP](Terminology-Glossary#ip) addressing and [IPv4](Terminology-Glossary#ipv4)
- [CIDR](Terminology-Glossary#cidr) and network ranges
- [Network Address Translation (NAT)](Terminology-Glossary#nat)
- [TCP](Terminology-Glossary#tcp) and [UDP](Terminology-Glossary#udp)
- [DNS](Terminology-Glossary#dns) and [DNSSEC](Terminology-Glossary#dnssec)
- [DHCP](Terminology-Glossary#dhcp)
- Routing and [BGP](Terminology-Glossary#bgp)
- [Resource Public Key Infrastructure (RPKI)](Terminology-Glossary#rpki)
- [TLS](Terminology-Glossary#tls) and secure communication
- [Firewalls](Terminology-Glossary#firewall), [VPNs](Terminology-Glossary#vpn) and [Tor](Terminology-Glossary#tor)
- [Network scanning](Terminology-Glossary#network-scanning) and service enumeration
- Link layer, MAC addresses and packet switching
- Longest prefix match and autonomous systems
- Port forwarding, UPnP and carrier-grade NAT
- Application protocols: [HTTP and HTTPS](Terminology-Glossary#http-and-https), [SSH](Terminology-Glossary#ssh), Telnet, [FTP](Terminology-Glossary#ftp), [SMB](Terminology-Glossary#smb) and email
- TLS handshake, certificates and HTTP cookies
- [DNS poisoning](Terminology-Glossary#dns-cache-poisoning), [rogue DHCP](Terminology-Glossary#rogue-dhcp) and email authentication
- [MQTT](Terminology-Glossary#mqtt)
- [SMTP](Terminology-Glossary#smtp)

### Key concepts

| Concept | Explanation |
|---|---|
| [IP addressing](Terminology-Glossary#ip) | Identifies network interfaces and allows packets to be routed between networks. |
| [CIDR](Terminology-Glossary#cidr) | Represents network prefixes and IP address ranges. |
| [TCP](Terminology-Glossary#tcp) | Provides reliable and ordered data delivery. |
| [UDP](Terminology-Glossary#udp) | Provides connectionless communication without guaranteed delivery. |
| [DNS](Terminology-Glossary#dns) | Resolves domain names into network information. |
| [DHCP](Terminology-Glossary#dhcp) | Automatically provides network configuration. |
| [TLS](Terminology-Glossary#tls) | Protects network communication through encryption, integrity and authentication. |
| [BGP](Terminology-Glossary#bgp) | Exchanges routing information between autonomous systems. |
| [RPKI](Terminology-Glossary#rpki) | Helps validate authorized BGP route origins. |

See the [Terminology Glossary](Terminology-Glossary) for definitions, examples and related concepts.

## How networks communicate

| Layer | Role | Examples |
|---|---|---|
| Link | Transfers frames within a local network. | Ethernet, Wi-Fi, MAC addresses |
| Network | Addresses and forwards packets between networks. | [IP](Terminology-Glossary#ip), routing |
| Transport | Communicates between application endpoints using ports. | [TCP](Terminology-Glossary#tcp), [UDP](Terminology-Glossary#udp) |
| Application | Defines how applications exchange information. | [HTTP](Terminology-Glossary#http-and-https), [DNS](Terminology-Glossary#dns), [SSH](Terminology-Glossary#ssh), [MQTT](Terminology-Glossary#mqtt) |

[IP](Terminology-Glossary#ip) provides best-effort delivery: it does not guarantee delivery, ordering, latency or confidentiality. [IPv4](Terminology-Glossary#ipv4) uses 32-bit addresses. A `/28` prefix contains 16 addresses, normally 14 usable host addresses on a conventional subnet.

Routers forward packets hop by hop and select the most specific matching route (longest prefix match). [BGP](Terminology-Glossary#bgp) exchanges reachability between autonomous systems according to routing policy; [RPKI](Terminology-Glossary#rpki)-based origin validation helps detect unauthorized origins.

[NAT](Terminology-Glossary#nat) commonly translates both addresses and ports, allowing multiple devices to share an external IPv4 address. It is not a substitute for a [firewall](Terminology-Glossary#firewall). Port forwarding and UPnP can create inbound mappings, while carrier-grade NAT shares public addresses among customers.

**Sources:**

- [RFC 791 – Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) ([Library](L07-Networks#rfc-791))
- [RFC 4632 – CIDR](https://www.rfc-editor.org/rfc/rfc4632) ([Library](L07-Networks#rfc-4632))
- [RFC 3022 – Traditional NAT](https://www.rfc-editor.org/rfc/rfc3022) ([Library](L07-Networks#rfc-3022))
- [RFC 4271 – BGP](https://www.rfc-editor.org/rfc/rfc4271) ([Library](L07-Networks#rfc-4271))

## Application protocols and security

| Protocol | Purpose and security considerations |
|---|---|
| [HTTP / HTTPS](Terminology-Glossary#http-and-https) | HTTP exchanges web requests and responses; HTTPS protects them with TLS. Cookies can maintain session state. A valid certificate does not guarantee a trustworthy website. |
| [SSH](Terminology-Glossary#ssh) / Telnet | SSH provides encrypted remote access; Telnet normally transmits data in plaintext. |
| [DNS](Terminology-Glossary#dns) / [DHCP](Terminology-Glossary#dhcp) | DNS resolves names; DHCP provides network configuration. Both require protections against malicious responses. |
| [SMTP](Terminology-Glossary#smtp) / IMAP / POP3 | SMTP transfers mail; IMAP and POP3 retrieve it. SPF, DKIM and DMARC help authenticate sending domains. |
| [FTP](Terminology-Glossary#ftp) / [SMB](Terminology-Glossary#smb) | File transfer and sharing; restrict access, avoid plaintext FTP and require appropriate SMB security controls. |
| [MQTT](Terminology-Glossary#mqtt) | Publish-subscribe messaging; authentication, topic permissions and TLS help protect messages. |

[TLS](Terminology-Glossary#tls) 1.3 negotiates cryptographic parameters and establishes shared keys; certificate validation authenticates the server in ordinary HTTPS. Network metadata such as IP addresses, timing and packet sizes can remain visible.

[Firewalls](Terminology-Glossary#firewall) enforce traffic rules; [VPNs](Terminology-Glossary#vpn) protect traffic within a tunnel but shift trust to the VPN operator; [Tor](Terminology-Glossary#tor) uses multiple relays to reduce linkability without guaranteeing anonymity.

**Sources:**

- [RFC 8446 – TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446) ([Library](L07-Networks#rfc-8446))
- [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) ([Library](L07-Networks#rfc-9110))
- [RFC 4251 – SSH](https://www.rfc-editor.org/rfc/rfc4251) ([Library](L07-Networks#rfc-4251))
- [RFC 7489 – DMARC](https://www.rfc-editor.org/rfc/rfc7489) ([Library](L07-Networks#rfc-7489))
- [NIST Firewall Guidelines](https://csrc.nist.gov/pubs/sp/800/41/r1/final) ([Library](L07-Networks#nist-firewall))

## Network security threats

| Threat | Explanation | Possible defence |
|---|---|---|
| [SYN flood](Terminology-Glossary#syn-flood) | Exhausts resources using incomplete TCP connections. | SYN cookies and rate limiting. |
| [IP spoofing](Terminology-Glossary#ip-spoofing) | Falsifies the source IP address of packets. | Source address filtering. |
| [DNS cache poisoning](Terminology-Glossary#dns-cache-poisoning) | Introduces false information into a DNS cache. | DNSSEC validation. |
| [Man-in-the-middle attack](Terminology-Glossary#mitm) | Intercepts or manipulates communication. | TLS and certificate validation. |
| [BGP hijacking](Terminology-Glossary#bgp-hijacking) | Redirects traffic through unauthorized routing announcements. | RPKI and route filtering. |
| [Rogue DHCP](Terminology-Glossary#rogue-dhcp) | Provides unauthorized network configuration. | DHCP snooping. |
| [UDP amplification](Terminology-Glossary#udp-amplification) | Uses spoofed requests to generate larger responses toward a victim. | Source address filtering and rate limiting. |

## TCP and UDP comparison

| Feature | [TCP](Terminology-Glossary#tcp) | [UDP](Terminology-Glossary#udp) |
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

**Sources:**

- [RFC 9293 – TCP](https://www.rfc-editor.org/rfc/rfc9293) ([Library](L07-Networks#rfc-9293))
- [RFC 768 – UDP](https://www.rfc-editor.org/rfc/rfc768) ([Library](L07-Networks#rfc-768))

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

We used [network scanning](Terminology-Glossary#network-scanning) and service enumeration to discover devices, identify open ports and investigate potential security weaknesses.

The network appeared to be a residential smart-home network containing a router, smart TV, security camera, NAS and smart-home hub.

**Final result:** All 10 flags were found and accepted by the lab drop point.

### Tools

The main tools used during Lab 7 were:

| Tool | Purpose |
|---|---|
| [`ssh`](C07-Networks#ssh) | Secure remote access to the designated jump host. |
| [`nmap`](C07-Networks#nmap) | Host discovery, port scanning and service identification. |
| [`curl`](C07-Networks#curl) | Sending requests to network services. |
| [`gobuster`](C07-Networks#gobuster) | Discovering web directories and files. |
| [`ftp`](C07-Networks#ftp) | Investigating FTP file transfer services. |
| [`smbclient`](C07-Networks#smbclient) | Investigating SMB network shares. |
| [`mosquitto_sub`](C07-Networks#mosquitto_sub) | Subscribing to MQTT topics. |
| [`telnet`](C07-Networks#telnet) | Connecting to text-based network services. |
| [`grep`](C07-Networks#grep) | Searching text and command output. |
| [`ls`](C07-Networks#ls) | Listing files and directories. |
| [`cat`](C07-Networks#cat) | Reading text files. |

See [C07 Networks – Tools & Commands](C07-Networks) for categorized tools, syntax, flags, operating systems and documentation.

### Authorized testing scope

Testing was authorized only within the assigned internal network range, from the designated jump host.

The jump host itself, external infrastructure and other students' sessions were excluded from security testing.

### Network discovery

We first connected to the university jump host using [`ssh`](C07-Networks#ssh). From there, we scanned the assigned network using [`nmap`](C07-Networks#nmap).

#### Host discovery

Host discovery was performed before port and service enumeration. The command syntax is documented in the [`nmap`](C07-Networks#nmap) entry of the Tools & Commands Compendium.

Further information about host discovery and service identification is available in:

- [Nmap Host Discovery](L07-Networks#nmap-host-discovery)
- [Nmap Service Detection](L07-Networks#nmap-service-detection)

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

We learned how to identify active hosts, scan ports, identify service versions and investigate protocols such as [FTP](Terminology-Glossary#ftp), [SMB](Terminology-Glossary#smb), [MQTT](Terminology-Glossary#mqtt), [HTTP](Terminology-Glossary#http-and-https), UPnP, RTSP and Telnet.

The most important lesson was that services can expose sensitive information when authentication and access controls are not configured correctly.

By investigating the devices systematically, we identified multiple weaknesses and successfully recovered all 10 flags.

---

## Further research

### Why is NAT not a firewall, and what breaks when UPnP is disabled?

[NAT](Terminology-Glossary#nat) translates addresses and often ports. A missing inbound mapping may prevent unsolicited connections, but this is not a comprehensive security policy.

UPnP can allow local applications to request inbound port mappings. Disabling automatic mappings can affect peer-to-peer applications, multiplayer games and self-hosted services that rely on them. Ordinary outbound browsing usually continues.

Explicit [firewall](Terminology-Glossary#firewall) rules and carefully managed forwarding are preferable to relying on NAT alone.

**Sources:**

- [RFC 3022 – Traditional NAT](https://www.rfc-editor.org/rfc/rfc3022) ([Library](L07-Networks#rfc-3022))
- [RFC 6886 – NAT-PMP](https://www.rfc-editor.org/rfc/rfc6886) (related automatic mapping mechanism) ([Library](L07-Networks#rfc-6886))
- [NIST Firewall Guidelines](https://csrc.nist.gov/pubs/sp/800/41/r1/final) ([Library](L07-Networks#nist-firewall))

### How can a corporate firewall inspect HTTPS, and how can this weaken security?

An organization can configure managed clients to trust an inspection proxy's certificate authority.

The proxy terminates the client [TLS](Terminology-Glossary#tls) connection and establishes a separate TLS connection to the destination. It can inspect plaintext between these connections.

```text
Client  <-- TLS -->  Inspection proxy  <-- TLS -->  Web server
                           |
                    Decrypted traffic
                      inspection
```

This changes the end-to-end trust model. Weak certificate validation, insecure TLS settings, compromised proxy keys or excessive logging can expose information.

Inspection should be governed by clear policy and appropriate privacy and security controls.

**Sources:**

- [RFC 8446 – TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446) ([Library](L07-Networks#rfc-8446))
- [RFC 9525 – Service Identity in TLS](https://www.rfc-editor.org/rfc/rfc9525) ([Library](L07-Networks#rfc-9525))

### Can DNS poisoning expose a bank's HTTPS session, and why is DNSSEC not universal?

A forged [DNS](Terminology-Glossary#dns) answer can redirect a browser to an unintended server, but it does not by itself let that server decrypt a properly authenticated [HTTPS](Terminology-Glossary#http-and-https) session.

The browser checks that the certificate is trusted and matches the requested hostname. Certificate errors trigger warnings or connection failures.

HTTP Strict Transport Security (HSTS) can enforce HTTPS and prevent bypassing certificate errors for known HSTS hosts. Protection can fail if trust is compromised or users bypass warnings where allowed.

[DNSSEC](Terminology-Glossary#dnssec) authenticates signed DNS records but does not encrypt DNS traffic.

Deployment requires signing, key management, a valid chain of trust and validating resolvers. Operational complexity and incomplete adoption across domains and resolvers limit its coverage.

**Sources:**

- [RFC 4033 – DNSSEC](https://www.rfc-editor.org/rfc/rfc4033) ([Library](L07-Networks#rfc-4033))
- [RFC 8446 – TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446) ([Library](L07-Networks#rfc-8446))
- [RFC 9525 – Service Identity in TLS](https://www.rfc-editor.org/rfc/rfc9525) ([Library](L07-Networks#rfc-9525))
- [RFC 6797 – HSTS](https://www.rfc-editor.org/rfc/rfc6797) ([Library](L07-Networks#rfc-6797))

The three questions above are adapted from the lecture's further studies section. The answers are explanatory summaries, not claims of additional lab experiments.

### How does DNSSEC protect DNS information?

[DNSSEC](Terminology-Glossary#dnssec) uses digital signatures to verify the authenticity and integrity of DNS records. It helps prevent forged DNS information but does not encrypt DNS queries.

**Source:** [RFC 4033](https://www.rfc-editor.org/rfc/rfc4033) ([Library](L07-Networks#rfc-4033)).

### What is BGP hijacking?

[BGP hijacking](Terminology-Glossary#bgp-hijacking) occurs when unauthorized routing announcements are accepted by other networks. This can redirect traffic, disrupt connectivity or allow traffic interception.

**Source:** [RFC 4272 – BGP Security Vulnerabilities](https://www.rfc-editor.org/rfc/rfc4272) ([Library](L07-Networks#rfc-4272)).

### How does RPKI improve routing security?

[RPKI](Terminology-Glossary#rpki) helps network operators verify whether an autonomous system is authorized to originate a particular network prefix. It does not validate the entire routing path.

**Source:** [RFC 6480](https://www.rfc-editor.org/rfc/rfc6480) ([Library](L07-Networks#rfc-6480)).

### What are common MQTT security weaknesses?

[MQTT](Terminology-Glossary#mqtt) brokers can expose sensitive information when authentication, encryption or topic permissions are incorrectly configured.

These risks can be reduced by using authentication, [TLS](Terminology-Glossary#tls) and appropriate access controls.

**Source:** [Mosquitto Documentation](https://mosquitto.org/documentation/) ([Library](L07-Networks#mosquitto)).

### Why are FTP and Telnet considered insecure?

Traditional [FTP](Terminology-Glossary#ftp) and Telnet do not encrypt communication by default. Credentials and transmitted information may therefore be exposed to someone monitoring network traffic.

Encrypted alternatives include SFTP for file transfers and [SSH](Terminology-Glossary#ssh) for remote access.

**Sources:**

- [RFC 959 – FTP](https://www.rfc-editor.org/rfc/rfc959) ([Library](L07-Networks#rfc-959))
- [RFC 854 – Telnet](https://www.rfc-editor.org/rfc/rfc854) ([Library](L07-Networks#rfc-854))
- [RFC 4251 – SSH](https://www.rfc-editor.org/rfc/rfc4251) ([Library](L07-Networks#rfc-4251))

## Key takeaways

- [Network scanning](Terminology-Glossary#network-scanning) helps identify exposed devices and services.
- [TCP](Terminology-Glossary#tcp) and [UDP](Terminology-Glossary#udp) provide different communication characteristics.
- Encryption and authentication are important for secure communication.
- Incorrect network configurations can expose sensitive information.
- Network segmentation and access controls can reduce security risks.
- [NAT](Terminology-Glossary#nat) should not be treated as a replacement for a [firewall](Terminology-Glossary#firewall).
- [DNSSEC](Terminology-Glossary#dnssec) and [RPKI](Terminology-Glossary#rpki) address different aspects of Internet infrastructure security.
- [HTTPS](Terminology-Glossary#http-and-https) protects communication but does not guarantee that a website is trustworthy.
- Security testing must only be performed on authorized systems.

## Questions for discussion

- Why should internal networks not automatically be considered trustworthy?
- How can network segmentation reduce the risks associated with insecure IoT devices?
- What are the security and performance trade-offs between TCP and UDP?
- Why are encryption and authentication both necessary for secure communication?
- How can organizations balance network monitoring with user privacy?

## References

The lecture notes are based on [Lecture 7 – Computer Networks (Part 2)](L07-Networks#lecture-7), 1 December 2026, and Lab 7 – The Inside Job.

### Recommended reading material

| Resource | Relevance |
|---|---|
| [Lecture 7 – Computer Networks](L07-Networks#lecture-7) | Official lecture material. |
| [Nmap Network Scanning](L07-Networks#nmap-network-scanning) | Network discovery and scanning. |
| [HackTricks – Network Services](L07-Networks#hacktricks) | Network services and common security weaknesses. |
| [smbclient Manual](L07-Networks#smbclient) | SMB connections and file sharing. |
| [enum4linux-ng](L07-Networks#enum4linux-ng) | Windows and Samba enumeration. |
| [TryHackMe – Nmap Module](L07-Networks#tryhackme-nmap) | Practical network scanning exercises. |
| [Gobuster](L07-Networks#gobuster) | Web directory and file discovery. |

### Technical references

| Resource | Topic |
|---|---|
| [RFC 791](L07-Networks#rfc-791) | Internet Protocol |
| [RFC 4632](L07-Networks#rfc-4632) | CIDR |
| [RFC 9293](L07-Networks#rfc-9293) | TCP |
| [RFC 768](L07-Networks#rfc-768) | UDP |
| [RFC 3022](L07-Networks#rfc-3022) | NAT |
| [RFC 6886](L07-Networks#rfc-6886) | NAT-PMP |
| [RFC 1034](L07-Networks#rfc-1034) | DNS |
| [RFC 2131](L07-Networks#rfc-2131) | DHCP |
| [RFC 4271](L07-Networks#rfc-4271) | BGP |
| [RFC 8446](L07-Networks#rfc-8446) | TLS 1.3 |
| [RFC 9525](L07-Networks#rfc-9525) | Service identity in TLS |
| [RFC 6797](L07-Networks#rfc-6797) | HSTS |
| [RFC 4033](L07-Networks#rfc-4033) | DNSSEC |
| [RFC 5452](L07-Networks#rfc-5452) | DNS forgery resistance |
| [RFC 4272](L07-Networks#rfc-4272) | BGP security vulnerabilities |
| [RFC 6480](L07-Networks#rfc-6480) | RPKI |
| [RFC 4987](L07-Networks#rfc-4987) | TCP SYN flooding |
| [RFC 2827](L07-Networks#rfc-2827) | Network ingress filtering |
| [RFC 4732](L07-Networks#rfc-4732) | Internet denial of service |
| [RFC 3118](L07-Networks#rfc-3118) | DHCP authentication |
| [RFC 9110](L07-Networks#rfc-9110) | HTTP |
| [RFC 4251](L07-Networks#rfc-4251) | SSH |
| [RFC 854](L07-Networks#rfc-854) | Telnet |
| [RFC 959](L07-Networks#rfc-959) | FTP |
| [RFC 5321](L07-Networks#rfc-5321) | SMTP |
| [RFC 7208](L07-Networks#rfc-7208) | SPF |
| [RFC 6376](L07-Networks#rfc-6376) | DKIM |
| [RFC 7489](L07-Networks#rfc-7489) | DMARC |
| [NIST Firewall Guidelines](L07-Networks#nist-firewall) | Firewalls and security policies |
| [NIST IPsec VPN Guidelines](L07-Networks#nist-vpn) | VPNs and encrypted tunnels |
| [Mosquitto Documentation](L07-Networks#mosquitto) | MQTT communication and security |

Public technical references are also linked directly in the relevant sections.

See [L07 Networks – Online Resources](L07-Networks) for the complete collection of documentation, learning resources and further reading.

## Related pages

| Page | Description |
|---|---|
| [Terminology Glossary](Terminology-Glossary) | Terminology, definitions and related concepts. |
| [C07 Networks](C07-Networks) | Tools, commands, usage examples and documentation. |
| [L07 Networks](L07-Networks) | Online resources and further reading. |
| [N06 OSINT](N06-OSINT) | Previous lecture. |
| [N08 Web Security](N08-Web-Security) | Next lecture. |

---

[Back to Home](Home)