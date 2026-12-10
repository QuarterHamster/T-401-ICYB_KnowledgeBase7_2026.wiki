
# G07 – Networks

**Related lecture:** [N07 Networks](N07-Networks)

## Networks

**Definition:** Computer networks are interconnected devices that communicate and exchange information using established protocols. Network security focuses on protecting these communications, devices and resources against unauthorized access, manipulation and disruption.

## Terminology

| Term | Definition | Context/Example | Related Concepts | Source |
|---|---|---|---|---|
| BGP (Border Gateway Protocol) | A routing protocol used to exchange routing information between autonomous systems. | Internet service providers announce reachable IP address ranges. | Routing, Autonomous Systems, RPKI, BGP Hijacking | [RFC 4271](https://www.rfc-editor.org/rfc/rfc4271) |
| BGP Hijacking | An unauthorized or incorrect routing announcement that can redirect Internet traffic. | Traffic intended for a legitimate organization may be redirected through another network. | BGP, RPKI, Routing | [RFC 7908](https://www.rfc-editor.org/rfc/rfc7908), [RFC 4272](https://www.rfc-editor.org/rfc/rfc4272) |
| CIDR (Classless Inter-Domain Routing) | A method of representing IP address ranges using network prefixes. | A `/24` IPv4 network contains 256 addresses. | IP, IPv4, Subnetting, Routing | [RFC 4632](https://www.rfc-editor.org/rfc/rfc4632) |
| DHCP (Dynamic Host Configuration Protocol) | Automatically assigns IP addresses and other network settings to devices. | A laptop receives an IP address, default gateway and DNS configuration when joining a network. | IP, DNS, Rogue DHCP | [RFC 2131](https://www.rfc-editor.org/rfc/rfc2131) |
| DNS (Domain Name System) | A distributed naming system that resolves domain names into network information. | A browser uses DNS to determine the IP address associated with a website. | IP, DNSSEC, DNS Cache Poisoning | [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034) |
| DNS Cache Poisoning | An attack that inserts false DNS information into a resolver's cache. | A legitimate domain name may resolve to an unintended server. | DNS, DNSSEC, IP Spoofing | [RFC 5452](https://www.rfc-editor.org/rfc/rfc5452) |
| DNSSEC (Domain Name System Security Extensions) | Uses digital signatures to verify the authenticity and integrity of DNS information. | A validating resolver can detect forged DNS records. DNSSEC does not encrypt DNS queries. | DNS, Digital Signatures, Data Integrity | [RFC 4033](https://www.rfc-editor.org/rfc/rfc4033) |
| Firewall | A security mechanism that controls network traffic according to predefined rules. | A firewall blocks unauthorized incoming connections while allowing legitimate traffic. | Access Control, TCP, UDP | [NIST SP 800-41 Rev. 1](https://csrc.nist.gov/pubs/sp/800/41/r1/final) |
| FTP (File Transfer Protocol) | A protocol used to transfer files between networked devices. Traditional FTP is not encrypted by default. | FTP was one of the services investigated during Lab 7. | SFTP, SSH, Authentication | [RFC 959](https://www.rfc-editor.org/rfc/rfc959) |
| HTTP (Hypertext Transfer Protocol) | An application-layer protocol used to exchange information between clients and servers. | A browser sends an HTTP request to retrieve a web page. | HTTPS, TLS, Web Servers | [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) |
| HTTPS (Hypertext Transfer Protocol Secure) | HTTP communication protected using TLS. | HTTPS protects credentials and other sensitive information exchanged with a website. | HTTP, TLS, Encryption, Digital Certificates | [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) |
| IP (Internet Protocol) | A network-layer protocol responsible for addressing and delivering packets between networks. | Routers use destination IP addresses to forward packets. | IPv4, CIDR, Routing, NAT | [RFC 791](https://www.rfc-editor.org/rfc/rfc791) |
| IP Spoofing | Falsifying the source IP address of a network packet. | An attacker may use a forged source address to disguise the origin of network traffic. | IP, UDP Amplification, Source Address Filtering | [RFC 2827](https://www.rfc-editor.org/rfc/rfc2827) |
| IPv4 (Internet Protocol Version 4) | A version of IP that uses 32-bit addresses. | `192.0.2.1` is an IPv4 address reserved for documentation. | IP, CIDR, NAT, Subnetting | [RFC 791](https://www.rfc-editor.org/rfc/rfc791), [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737) |
| Man-in-the-Middle Attack (MITM) | An attack that intercepts or potentially modifies communication between two parties. | An attacker may attempt to observe unprotected communication between a client and server. | TLS, HTTPS, Authentication, Data Integrity | [RFC 4949](https://www.rfc-editor.org/rfc/rfc4949) |
| MQTT | A lightweight publish-subscribe messaging protocol commonly used by IoT devices. | A smart-home sensor publishes measurements to an MQTT broker. | MQTT Security, IoT, Publish-Subscribe | [Mosquitto Documentation](https://mosquitto.org/documentation/) |
| MQTT Security | Security measures for MQTT systems, including authentication, access controls and encryption. | A broker can restrict which topics individual clients are allowed to access. | MQTT, TLS, Authentication, Access Control | [Mosquitto Documentation](https://mosquitto.org/documentation/) |
| NAT (Network Address Translation) | Translates IP addresses between networks. A common form also translates port numbers. | Multiple devices on a private network share a public IPv4 address. | IPv4, Routing, Private Networks, Ports | [RFC 3022](https://www.rfc-editor.org/rfc/rfc3022) |
| Network Scanning | The process of identifying active hosts, open ports and available network services. | Nmap was used to discover six active hosts during Lab 7. | Nmap, Host Discovery, Port Scanning, Service Enumeration | [Nmap Documentation](https://nmap.org/docs.html) |
| Rogue DHCP | An unauthorized DHCP server that provides network configuration to devices. | A device may receive an incorrect default gateway or DNS server address. | DHCP, DNS, MITM, DHCP Snooping | [RFC 3118](https://www.rfc-editor.org/rfc/rfc3118) |
| RPKI (Resource Public Key Infrastructure) | Helps verify which autonomous systems are authorized to originate specific IP address prefixes. | Network operators can identify unauthorized BGP route origins. RPKI does not validate the entire routing path. | BGP, BGP Hijacking, Digital Signatures | [RFC 6480](https://www.rfc-editor.org/rfc/rfc6480) |
| SMB (Server Message Block) | A protocol used to share files, folders, printers and other network resources. | A NAS can provide shared directories to authorized users. | NAS, File Sharing, Authentication | [Microsoft SMB Documentation](https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview) |
| SMTP (Simple Mail Transfer Protocol) | An application-layer protocol used to transfer email between mail systems. | A mail server uses SMTP to deliver outgoing email. | Email, TCP, TLS | [RFC 5321](https://www.rfc-editor.org/rfc/rfc5321) |
| SSH (Secure Shell) | A protocol providing encrypted remote access and secure network communication. | SSH was used to connect to the university jump host during Lab 7. | Encryption, Authentication, SFTP | [RFC 4251](https://www.rfc-editor.org/rfc/rfc4251) |
| SYN Flood | A denial-of-service attack that creates large numbers of incomplete TCP connections. | A server may become unable to accept legitimate connections because its resources are exhausted. | TCP, Three-Way Handshake, SYN Cookies | [RFC 4987](https://www.rfc-editor.org/rfc/rfc4987) |
| TCP (Transmission Control Protocol) | A connection-oriented transport protocol providing reliable and ordered data delivery. | TCP establishes connections using a three-way handshake and retransmits missing data. | UDP, SYN Flood, Ports | [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293) |
| TLS (Transport Layer Security) | A cryptographic protocol providing confidentiality, integrity and authentication for network communication. | HTTPS uses TLS to protect information exchanged between browsers and web servers. | HTTPS, Encryption, Digital Certificates | [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) |
| Tor | A privacy network that routes traffic through multiple relays using layered encryption. | Tor helps reduce the ability of individual network observers to associate users with their destinations. | Onion Routing, Privacy, Encryption, VPN | [Tor Project](https://www.torproject.org/) |
| UDP (User Datagram Protocol) | A connectionless transport protocol without guaranteed delivery or ordering. | UDP is commonly used for low-latency applications such as real-time communication. | TCP, DNS, Ports, UDP Amplification | [RFC 768](https://www.rfc-editor.org/rfc/rfc768) |
| UDP Amplification | A denial-of-service technique involving spoofed UDP requests and larger responses directed toward a victim. | A victim receives increased volumes of unwanted network traffic. | UDP, IP Spoofing, Denial of Service | [RFC 4732](https://www.rfc-editor.org/rfc/rfc4732) |
| VPN (Virtual Private Network) | A mechanism that creates a protected logical connection across another network. | A student uses a VPN to securely access university network resources remotely. | Encryption, Authentication, Tunnelling | [NIST SP 800-77 Rev. 1](https://csrc.nist.gov/pubs/sp/800/77/r1/final) |

## Course sources

- [Lecture 07 – Computer Networks](N07-Networks)
- [Lab 7 – Network Scanning](N07-Networks#lab-7--network-scanning)
- [C07 Networks – Tools & Commands](C07-Networks)
- [L07 Networks – Online Resources](L07-Networks)

The terminology is based on Lecture 7, Lab 7 and the external documentation referenced in the table. All examples use public information or anonymized lab descriptions.

---

[Back to N07 Networks](N07-Networks) | [Back to Home](Home)
