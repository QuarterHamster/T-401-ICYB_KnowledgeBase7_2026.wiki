
# Networks

**Definition:** Computer networks are interconnected devices that communicate and exchange information using established protocols. Network security focuses on protecting these communications, devices and resources against unauthorized access, manipulation and disruption.

## BGP (Border Gateway Protocol)

- **Definition:** A routing protocol that allows autonomous systems on the Internet to exchange information about available routes.
- **Context/Example:** Internet service providers use BGP to announce which IP address ranges can be reached through their networks.
- **Related Concepts:** Routing, Autonomous Systems, RPKI, BGP Hijacking.
- **Source:** Lecture 07: Computer Networks; [RFC 4271](https://www.rfc-editor.org/rfc/rfc4271).

## BGP Hijacking

- **Definition:** An attack or routing incident where a network announces unauthorized or incorrect routes, potentially redirecting Internet traffic through an unintended network.
- **Context/Example:** Traffic intended for a legitimate organization may be redirected through another network because of an incorrect routing announcement.
- **Related Concepts:** BGP, RPKI, Routing, Network Security.
- **Source:** Lecture 07: Computer Networks.

## CIDR (Classless Inter-Domain Routing)

- **Definition:** A method of describing IP address ranges and how many bits belong to the network portion of an address.
- **Context/Example:** A /24 IPv4 network contains 256 addresses, with the first 24 bits representing the network prefix.
- **Related Concepts:** IP, IPv4, Subnetting, Routing.
- **Source:** Lecture 07: Computer Networks; [RFC 4632](https://www.rfc-editor.org/rfc/rfc4632).

## DHCP (Dynamic Host Configuration Protocol)

- **Definition:** A protocol that automatically assigns IP addresses and other network settings to devices.
- **Context/Example:** When a laptop connects to a wireless network, DHCP can provide its IP address, default gateway and DNS server configuration.
- **Related Concepts:** IP, DNS, Rogue DHCP, Network Configuration.
- **Source:** Lecture 07: Computer Networks.

## DNS (Domain Name System)

- **Definition:** A distributed naming system that translates domain names into network information, including IP addresses that computers use to communicate.
- **Context/Example:** When a user visits google.com, DNS helps determine the IP address associated with the domain name.
- **Related Concepts:** IP, DNSSEC, DNS Cache Poisoning.
- **Source:** Lecture 07: Computer Networks.

## DNS Cache Poisoning

- **Definition:** An attack that inserts false DNS information into a resolver's cache, potentially redirecting users to the wrong address.
- **Context/Example:** A user entering a legitimate website address may be redirected to an unintended server because of forged DNS information.
- **Related Concepts:** DNS, DNSSEC, IP Spoofing, Man-in-the-Middle Attack.
- **Source:** Lecture 07: Computer Networks.

## DNSSEC (Domain Name System Security Extensions)

- **Definition:** Security extensions that use digital signatures to verify that DNS information is authentic and has not been modified.
- **Context/Example:** A validating DNS resolver can detect forged DNS records. DNSSEC provides authentication and integrity but does not encrypt DNS queries.
- **Related Concepts:** DNS, Digital Signatures, Data Integrity, DNS Cache Poisoning.
- **Source:** Lecture 07: Computer Networks; [RFC 4033](https://www.rfc-editor.org/rfc/rfc4033).

## Firewall

- **Definition:** A security system that monitors and controls incoming and outgoing network traffic based on predefined rules.
- **Context/Example:** A firewall can block unauthorized incoming connections while allowing legitimate network services to remain accessible.
- **Related Concepts:** Access Control, Network Security, TCP, UDP.
- **Source:** Lecture 07: Computer Networks.

## FTP (File Transfer Protocol)

- **Definition:** A protocol used to transfer files between computers over a network. Traditional FTP does not encrypt communication by default.
- **Context/Example:** In Lab 7, FTP was one of the network services investigated during service enumeration.
- **Related Concepts:** SFTP, SSH, File Transfer, Authentication.
- **Source:** Lecture 07: Computer Networks; Lab 7: Network Scanning.

## HTTP (Hypertext Transfer Protocol)

- **Definition:** An application-layer protocol used by web browsers and servers to exchange information.
- **Context/Example:** A browser sends an HTTP request to a web server to retrieve a web page.
- **Related Concepts:** HTTPS, TLS, TCP, Web Servers.
- **Source:** Lecture 07: Computer Networks.

## HTTPS (Hypertext Transfer Protocol Secure)

- **Definition:** HTTP communication protected by TLS to provide confidentiality, integrity and authentication.
- **Context/Example:** HTTPS helps protect login credentials and other sensitive information exchanged between a browser and a website.
- **Related Concepts:** HTTP, TLS, Encryption, Digital Certificates.
- **Source:** Lecture 07: Computer Networks.

## IP (Internet Protocol)

- **Definition:** A network-layer protocol that handles addressing and delivery of data packets between devices and networks.
- **Context/Example:** Routers use destination IP addresses to determine where network packets should be forwarded.
- **Related Concepts:** IPv4, CIDR, Routing, NAT.
- **Source:** Lecture 07: Computer Networks.

## IP Spoofing

- **Definition:** A technique where an attacker falsifies the source IP address in a network packet to make it appear to originate from another device.
- **Context/Example:** An attacker may use a forged source address to disguise the origin of network traffic.
- **Related Concepts:** IP, UDP Amplification, Source Address Filtering, Network Security.
- **Source:** Lecture 07: Computer Networks.

## IPv4 (Internet Protocol Version 4)

- **Definition:** A version of the Internet Protocol that uses 32-bit addresses to identify network interfaces.
- **Context/Example:** The address 192.0.2.1 is an IPv4 address reserved for documentation and educational examples.
- **Related Concepts:** IP, CIDR, NAT, Subnetting.
- **Source:** Lecture 07: Computer Networks; [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737).

## Man-in-the-Middle Attack (MITM)

- **Definition:** An attack where someone secretly intercepts or potentially modifies communication between two parties.
- **Context/Example:** An attacker positioned between a client and a server may attempt to observe or manipulate unprotected communication.
- **Related Concepts:** TLS, HTTPS, Encryption, Authentication, Data Integrity.
- **Source:** Lecture 07: Computer Networks.

## MQTT

- **Definition:** A lightweight publish-subscribe messaging protocol commonly used by Internet of Things devices.
- **Context/Example:** A smart-home sensor can publish measurements to an MQTT broker, which distributes the information to subscribed devices.
- **Related Concepts:** MQTT Security, IoT, Publish-Subscribe, Authentication.
- **Source:** Lab 7: Network Scanning; [Mosquitto Documentation](https://mosquitto.org/documentation/).

## MQTT Security

- **Definition:** Security measures for MQTT messaging systems, including authentication, access controls and encrypted communication.
- **Context/Example:** An MQTT broker can require authentication and restrict which topics individual clients are allowed to access.
- **Related Concepts:** MQTT, TLS, Authentication, Access Control, IoT.
- **Source:** Lab 7: Network Scanning; [Mosquitto Documentation](https://mosquitto.org/documentation/).

## NAT (Network Address Translation)

- **Definition:** A mechanism that translates IP addresses between networks. A common form also translates port numbers, allowing multiple private devices to share one public IP address.
- **Context/Example:** A residential router can allow several computers and mobile devices to access the Internet using a shared public IPv4 address.
- **Related Concepts:** IPv4, Private Networks, Routing, Ports.
- **Source:** Lecture 07: Computer Networks.

## Network Scanning

- **Definition:** The process of identifying active hosts, open ports and available network services.
- **Context/Example:** In Lab 7, Nmap was used to discover six active hosts in an authorized simulated network.
- **Related Concepts:** Nmap, Host Discovery, Port Scanning, Service Enumeration.
- **Source:** Lab 7: Network Scanning; [Nmap Documentation](https://nmap.org/docs.html).

## Rogue DHCP

- **Definition:** An unauthorized DHCP server that provides network configuration to devices.
- **Context/Example:** A device may receive an incorrect default gateway or DNS server address from an unauthorized DHCP server.
- **Related Concepts:** DHCP, DNS, Man-in-the-Middle Attack, DHCP Snooping.
- **Source:** Lecture 07: Computer Networks.

## RPKI (Resource Public Key Infrastructure)

- **Definition:** A security infrastructure that uses cryptographic certificates and signed objects to help verify which autonomous systems are authorized to originate specific IP address ranges.
- **Context/Example:** Network operators can use RPKI-based route origin validation to identify unauthorized BGP route announcements. RPKI does not validate the entire routing path.
- **Related Concepts:** BGP, BGP Hijacking, Digital Signatures, Routing.
- **Source:** Lecture 07: Computer Networks; [RFC 6480](https://www.rfc-editor.org/rfc/rfc6480).

## SMB (Server Message Block)

- **Definition:** A network protocol used for sharing files, folders, printers and other resources between devices.
- **Context/Example:** A network-attached storage device can provide shared directories to authorized users through SMB.
- **Related Concepts:** NAS, File Sharing, Authentication, Access Control.
- **Source:** Lecture 07: Computer Networks; Lab 7: Network Scanning.

## SMTP (Simple Mail Transfer Protocol)

- **Definition:** A protocol used to send emails between mail servers and from email clients to mail servers.
- **Context/Example:** An outgoing mail server uses SMTP to transfer an email message to another mail server.
- **Related Concepts:** Email, TCP, TLS, Authentication.
- **Source:** Lecture 07: Computer Networks.

## SSH (Secure Shell)

- **Definition:** A protocol that provides encrypted remote access to another computer over a network.
- **Context/Example:** In Lab 7, SSH was used to connect securely to the university jump host.
- **Related Concepts:** Encryption, Authentication, SFTP, Remote Access.
- **Source:** Lecture 07: Computer Networks; Lab 7: Network Scanning; [RFC 4251](https://www.rfc-editor.org/rfc/rfc4251).

## SYN Flood

- **Definition:** A denial-of-service attack that sends many TCP connection requests without completing the connections, potentially exhausting server resources.
- **Context/Example:** A server handling large numbers of incomplete TCP connections may become unable to accept legitimate connections.
- **Related Concepts:** TCP, Three-Way Handshake, Denial of Service, SYN Cookies.
- **Source:** Lecture 07: Computer Networks.

## TCP (Transmission Control Protocol)

- **Definition:** A connection-oriented transport protocol that provides reliable and ordered delivery of data.
- **Context/Example:** TCP establishes a connection using a three-way handshake and provides mechanisms for retransmitting missing data.
- **Related Concepts:** UDP, SYN Flood, Ports, Three-Way Handshake.
- **Source:** Lecture 07: Computer Networks; [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293).

## TLS (Transport Layer Security)

- **Definition:** A cryptographic protocol that provides confidentiality, integrity and authentication for network communication.
- **Context/Example:** HTTPS uses TLS to protect information exchanged between a browser and a web server.
- **Related Concepts:** HTTPS, Encryption, Digital Certificates, Authentication.
- **Source:** Lecture 07: Computer Networks; [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446).

## Tor

- **Definition:** A privacy network that routes Internet traffic through multiple relays using layered encryption to make it harder to identify the original user.
- **Context/Example:** Tor can help reduce the ability of a single network observer to associate a user's identity with their destination.
- **Related Concepts:** Onion Routing, Privacy, Encryption, VPN.
- **Source:** Lecture 07: Computer Networks.

## UDP (User Datagram Protocol)

- **Definition:** A connectionless transport protocol that does not guarantee that data arrives or arrives in the correct order.
- **Context/Example:** UDP is commonly used in applications where low latency is important, such as real-time voice communication.
- **Related Concepts:** TCP, DNS, Ports, UDP Amplification.
- **Source:** Lecture 07: Computer Networks; [RFC 768](https://www.rfc-editor.org/rfc/rfc768).

## UDP Amplification

- **Definition:** A denial-of-service technique that uses spoofed UDP requests to generate larger responses directed toward a victim.
- **Context/Example:** Network services that generate responses larger than their requests may be abused to increase the volume of unwanted traffic received by a victim.
- **Related Concepts:** UDP, IP Spoofing, Denial of Service, Source Address Filtering.
- **Source:** Lecture 07: Computer Networks.

## VPN (Virtual Private Network)

- **Definition:** A mechanism that creates a protected logical connection across another network, commonly using encryption and authentication.
- **Context/Example:** A student can use a VPN to securely access university network resources from outside the university.
- **Related Concepts:** Encryption, Authentication, Tunnelling, Network Security.
- **Source:** Lecture 07: Computer Networks.

---

[Back to L07 Networks](L07-Networks) | [Back to Home](Home)



## Related pages

| Page | Description |
|---|---|
| [T07 Networks](T07-Networks) | Network concepts, terminology and security threats. |
| [1st December Networks Resources](1st-December--Networks-Resources) | References and further research. |
| [Terminology Glossary](Terminology-Glossary) | General cybersecurity terminology. |
| [Tools & Commands Compendium](Tools-&-Commands-Compendium) | Cybersecurity tools and commands. |
| [Online Resources Library](Online-Resources-Library) | Additional learning resources. |
| [L06 OSINT](L06-OSINT) | Previous lecture. |
| [L08 Web Security](L08-Web-Security) | Next lecture. |

---

[Back to Home](Home)
