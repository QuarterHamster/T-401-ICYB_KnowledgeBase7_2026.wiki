# L07 – Networks

**Related lecture:** [N07 Networks](N07-Networks)

## Networks

**Description:** This section contains lecture material, technical documentation, practical learning resources and further reading related to computer networks and network security.

## Lecture material

| Resource Name | URL | Brief Description | Relevance to the Course | Keywords/Tags |
|---|---|---|---|---|
| <a name="lecture-7"></a>Lecture 7 – Computer Networks | [Lecture Slides](https://reykjavik.instructure.com/courses/10481/files/2828021?wrap=1) | Official lecture slides covering computer networks, protocols and network security. | Primary learning material for Lecture 7. University login may be required. | `Networking`, `Protocols`, `Lecture 7` |

## Recommended reading material

The following resources were recommended in the Lecture 7 course material.

| Resource Name | URL | Brief Description | Relevance to the Course | Keywords/Tags |
|---|---|---|---|---|
| <a name="nmap-network-scanning"></a>Nmap Network Scanning | [Official Nmap Book](https://nmap.org/book/) | Official guide to network discovery, port scanning and service identification. | Supports the network scanning techniques introduced during Lecture 7 and Lab 7. | `Nmap`, `Scanning`, `Enumeration` |
| <a name="hacktricks"></a>HackTricks – Network Services | [HackTricks](https://book.hacktricks.xyz/network-services-pentesting) | Reference material covering network services and common security weaknesses. | Helps explain potential vulnerabilities associated with exposed network services. | `Network Security`, `Pentesting`, `Services` |
| <a name="smbclient"></a>smbclient Manual | [Samba Documentation](https://www.samba.org/samba/docs/current/man-html/smbclient.1.html) | Official documentation for connecting to SMB servers and accessing shared resources. | Supports the investigation of SMB services during Lab 7. | `SMB`, `Samba`, `File Sharing` |
| <a name="enum4linux-ng"></a>enum4linux-ng | [GitHub Repository](https://github.com/cddmp/enum4linux-ng) | A tool for enumerating information from Windows and Samba services. | Provides additional learning material for SMB enumeration and security assessment. | `SMB`, `Enumeration`, `Windows` |
| <a name="tryhackme-nmap"></a>TryHackMe – Nmap Module | [TryHackMe](https://tryhackme.com/module/nmap) | Interactive learning material covering network scanning with Nmap. | Provides practical exercises for developing network scanning skills in authorized environments. | `Nmap`, `Practical Learning`, `Scanning` |
| <a name="gobuster"></a>Gobuster | [GitHub Repository](https://github.com/OJ/gobuster) | A tool for discovering web directories, files and DNS names. | Supports the web resource enumeration techniques used during Lab 7. | `Gobuster`, `DNS`, `Web Enumeration` |

## Network fundamentals and protocols

| Resource Name | URL | Brief Description | Relevance to the Course | Keywords/Tags |
|---|---|---|---|---|
| <a name="rfc-791"></a>Internet Protocol | [RFC 791](https://www.rfc-editor.org/rfc/rfc791) | Describes IPv4 addressing and packet delivery. | Provides background information on IP communication. | `IP`, `IPv4`, `Packets` |
| <a name="rfc-4632"></a>Classless Inter-Domain Routing | [RFC 4632](https://www.rfc-editor.org/rfc/rfc4632) | Explains network prefixes and classless addressing. | Supports understanding of CIDR, network ranges and routing. | `CIDR`, `Subnetting`, `Routing` |
| <a name="rfc-9293"></a>Transmission Control Protocol | [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293) | Defines TCP and reliable transport-layer communication. | Supports understanding of TCP connections and the three-way handshake. | `TCP`, `Transport`, `Reliability` |
| <a name="rfc-768"></a>User Datagram Protocol | [RFC 768](https://www.rfc-editor.org/rfc/rfc768) | Defines connectionless UDP communication. | Supports the comparison between TCP and UDP. | `UDP`, `Transport`, `Datagrams` |
| <a name="rfc-3022"></a>Traditional NAT | [RFC 3022](https://www.rfc-editor.org/rfc/rfc3022) | Explains traditional network address translation. | Supports understanding of NAT and its limitations. | `NAT`, `IPv4`, `Address Translation` |
| <a name="rfc-6886"></a>NAT Port Mapping Protocol | [RFC 6886](https://www.rfc-editor.org/rfc/rfc6886) | Describes automatic NAT port mapping using NAT-PMP. | Supports further research into automatic port mapping mechanisms. | `NAT-PMP`, `NAT`, `Port Forwarding` |
| <a name="rfc-1034"></a>Domain Name System | [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034) | Introduces DNS concepts and architecture. | Explains how domain names are resolved. | `DNS`, `Name Resolution` |
| <a name="rfc-2131"></a>Dynamic Host Configuration Protocol | [RFC 2131](https://www.rfc-editor.org/rfc/rfc2131) | Defines automatic network configuration using DHCP. | Supports understanding of DHCP and rogue DHCP risks. | `DHCP`, `IP`, `Configuration` |
| <a name="rfc-4271"></a>Border Gateway Protocol | [RFC 4271](https://www.rfc-editor.org/rfc/rfc4271) | Defines BGP and routing information exchange. | Supports understanding of Internet routing between autonomous systems. | `BGP`, `Routing`, `Autonomous Systems` |
| <a name="rfc-5737"></a>IPv4 Documentation Addresses | [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737) | Defines IPv4 address ranges reserved for documentation. | Supports the use of safe public examples instead of sensitive lab addresses. | `IPv4`, `Documentation`, `Privacy` |

## Network security

| Resource Name | URL | Brief Description | Relevance to the Course | Keywords/Tags |
|---|---|---|---|---|
| <a name="rfc-8446"></a>Transport Layer Security 1.3 | [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) | Defines TLS 1.3 and protected network communication. | Supports understanding of HTTPS, encryption and TLS handshakes. | `TLS`, `Encryption`, `HTTPS` |
| <a name="rfc-9525"></a>Service Identity in TLS | [RFC 9525](https://www.rfc-editor.org/rfc/rfc9525) | Describes verification of service identities in TLS. | Supports further research into certificate validation and DNS poisoning. | `TLS`, `Certificates`, `Authentication` |
| <a name="rfc-6797"></a>HTTP Strict Transport Security | [RFC 6797](https://www.rfc-editor.org/rfc/rfc6797) | Defines a mechanism for enforcing HTTPS connections. | Explains additional browser protections against insecure connections. | `HSTS`, `HTTPS`, `Web Security` |
| <a name="rfc-4033"></a>DNS Security Extensions | [RFC 4033](https://www.rfc-editor.org/rfc/rfc4033) | Introduces DNSSEC and authenticated DNS information. | Supports further research into DNS poisoning and DNS security. | `DNSSEC`, `DNS`, `Digital Signatures` |
| <a name="rfc-5452"></a>DNS Forgery Resistance | [RFC 5452](https://www.rfc-editor.org/rfc/rfc5452) | Describes measures that improve resistance to forged DNS answers. | Supports understanding of DNS cache poisoning and its prevention. | `DNS`, `Cache Poisoning`, `Security` |
| <a name="rfc-4272"></a>BGP Security Vulnerabilities | [RFC 4272](https://www.rfc-editor.org/rfc/rfc4272) | Discusses security weaknesses associated with BGP. | Supports understanding of BGP hijacking and routing attacks. | `BGP`, `Hijacking`, `Routing Security` |
| <a name="rfc-6480"></a>Resource Public Key Infrastructure | [RFC 6480](https://www.rfc-editor.org/rfc/rfc6480) | Describes the infrastructure used to support secure Internet resource certification. | Supports understanding of RPKI and BGP origin validation. | `RPKI`, `BGP`, `Certificates` |
| <a name="rfc-4987"></a>TCP SYN Flooding | [RFC 4987](https://www.rfc-editor.org/rfc/rfc4987) | Describes TCP SYN flooding and mitigation techniques. | Supports understanding of denial-of-service attacks against TCP. | `TCP`, `SYN Flood`, `DoS` |
| <a name="rfc-2827"></a>Network Ingress Filtering | [RFC 2827](https://www.rfc-editor.org/rfc/rfc2827) | Describes filtering techniques intended to reduce source address spoofing. | Supports understanding of IP spoofing and amplification attack prevention. | `IP Spoofing`, `Filtering`, `BCP38` |
| <a name="rfc-4732"></a>Internet Denial of Service | [RFC 4732](https://www.rfc-editor.org/rfc/rfc4732) | Discusses denial-of-service considerations for Internet protocols. | Provides background information on network flooding and amplification attacks. | `DoS`, `DDoS`, `Amplification` |
| <a name="rfc-3118"></a>DHCP Authentication | [RFC 3118](https://www.rfc-editor.org/rfc/rfc3118) | Describes authentication mechanisms for DHCP messages. | Provides background information on unauthorized DHCP responses. | `DHCP`, `Authentication`, `Rogue DHCP` |
| <a name="nist-firewall"></a>Firewall Guidelines | [NIST SP 800-41 Rev. 1](https://csrc.nist.gov/pubs/sp/800/41/r1/final) | Guidelines for firewall technologies and security policies. | Supports understanding of network filtering and firewall configuration. | `Firewall`, `Access Control`, `Network Security` |
| <a name="nist-vpn"></a>IPsec VPN Guidelines | [NIST SP 800-77 Rev. 1](https://csrc.nist.gov/pubs/sp/800/77/r1/final) | Guidance on securing network communication using IPsec VPNs. | Supports understanding of VPNs and encrypted tunnels. | `VPN`, `IPsec`, `Encryption` |
| <a name="tor"></a>Tor Project | [Official Website](https://www.torproject.org/) | Information about Tor and privacy-preserving network communication. | Supports understanding of onion routing and network privacy. | `Tor`, `Privacy`, `Onion Routing` |

## Application protocols and services

| Resource Name | URL | Brief Description | Relevance to the Course | Keywords/Tags |
|---|---|---|---|---|
| <a name="rfc-9110"></a>HTTP Semantics | [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) | Defines HTTP semantics and communication concepts. | Supports understanding of HTTP and HTTPS services. | `HTTP`, `HTTPS`, `Web` |
| <a name="rfc-4251"></a>Secure Shell Architecture | [RFC 4251](https://www.rfc-editor.org/rfc/rfc4251) | Describes the architecture of the SSH protocol. | Supports understanding of encrypted remote access. | `SSH`, `Encryption`, `Remote Access` |
| <a name="rfc-854"></a>Telnet Protocol | [RFC 854](https://www.rfc-editor.org/rfc/rfc854) | Defines the traditional Telnet protocol. | Helps explain the security limitations of unencrypted remote access. | `Telnet`, `Plaintext`, `Remote Access` |
| <a name="rfc-959"></a>File Transfer Protocol | [RFC 959](https://www.rfc-editor.org/rfc/rfc959) | Defines the traditional FTP protocol. | Supports understanding of file transfer services and their security limitations. | `FTP`, `File Transfer`, `Plaintext` |
| <a name="smb-overview"></a>SMB Overview | [Microsoft Documentation](https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview) | Describes SMB file sharing and related features. | Supports understanding of network shares and NAS devices. | `SMB`, `NAS`, `File Sharing` |
| <a name="mosquitto"></a>Mosquitto Documentation | [Official Documentation](https://mosquitto.org/documentation/) | Documentation for the Mosquitto MQTT broker and clients. | Supports understanding of MQTT communication and security. | `MQTT`, `IoT`, `Mosquitto` |
| <a name="rfc-5321"></a>Simple Mail Transfer Protocol | [RFC 5321](https://www.rfc-editor.org/rfc/rfc5321) | Defines SMTP email transfer. | Supports understanding of email communication protocols. | `SMTP`, `Email`, `TCP` |
| <a name="rfc-7208"></a>Sender Policy Framework | [RFC 7208](https://www.rfc-editor.org/rfc/rfc7208) | Defines SPF authorization of email-sending systems. | Supports understanding of email domain authentication. | `SPF`, `Email`, `Authentication` |
| <a name="rfc-6376"></a>DomainKeys Identified Mail | [RFC 6376](https://www.rfc-editor.org/rfc/rfc6376) | Defines DKIM digital signatures for email messages. | Supports understanding of email integrity and domain authentication. | `DKIM`, `Email`, `Digital Signatures` |
| <a name="rfc-7489"></a>DMARC | [RFC 7489](https://www.rfc-editor.org/rfc/rfc7489) | Describes DMARC email authentication policies and reporting. | Supports understanding of email spoofing prevention. | `DMARC`, `SPF`, `DKIM` |

## Additional tool documentation

| Resource Name | URL | Brief Description | Relevance to the Course | Keywords/Tags |
|---|---|---|---|---|
| <a name="nmap-host-discovery"></a>Nmap Host Discovery | [Official Documentation](https://nmap.org/book/man-host-discovery.html) | Explains host discovery techniques and options. | Supports the initial network discovery stage of Lab 7. | `Nmap`, `Host Discovery`, `Scanning` |
| <a name="nmap-service-detection"></a>Nmap Service Detection | [Official Documentation](https://nmap.org/book/man-version-detection.html) | Explains network service and version detection. | Supports identification of services running on discovered devices. | `Nmap`, `Services`, `Enumeration` |
| <a name="curl"></a>curl Manual | [Official Documentation](https://curl.se/docs/manpage.html) | Reference for sending requests to network services. | Supports the investigation of HTTP and other network services. | `curl`, `HTTP`, `CLI` |
| <a name="wireshark"></a>Wireshark User Guide | [Official Documentation](https://www.wireshark.org/docs/wsug_html_chunked/) | Guide to capturing and analysing network traffic. | Supports understanding of network protocols and packet inspection. | `Wireshark`, `Packets`, `Monitoring` |
| <a name="tcpdump"></a>tcpdump Manual | [Official Documentation](https://www.tcpdump.org/manpages/tcpdump.1.html) | Reference for command-line packet capture and analysis. | Supports network monitoring and troubleshooting. | `tcpdump`, `Packets`, `CLI` |
| <a name="openssh"></a>OpenSSH Manual | [OpenBSD Documentation](https://man.openbsd.org/ssh) | Reference for the SSH client and secure remote connections. | Supports secure remote access and the Lab 7 access procedure. | `SSH`, `Remote Access`, `CLI` |
| <a name="bind9"></a>BIND 9 Documentation | [Official Documentation](https://bind9.readthedocs.io/) | Documentation covering DNS software and DNS utilities. | Supports understanding of DNS queries and diagnostic tools. | `DNS`, `dig`, `Troubleshooting` |

## Responsible use

Network security tools and practical exercises should only be used against systems where explicit authorization has been granted.

All resources listed here are intended for educational purposes. No private lab addresses, credentials, usernames, flag values or sensitive configuration details are included.

## Related pages

| Page | Description |
|---|---|
| [N07 Networks](N07-Networks) | Lecture notes, lab findings and further research. |
| [Terminology Glossary](Terminology-Glossary) | Terminology, definitions and related concepts. |
| [C07 Networks](C07-Networks) | Tools, commands, usage examples and documentation. |

---

[Back to N07 Networks](N07-Networks) | [Back to Home](Home)