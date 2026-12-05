# 1st December Topic: Lecture 7 - Networks

## Short summary

In this lecture, we learned how computer networks work and how devices communicate with each other. We covered IP addresses, routing, TCP, UDP, DNS, DHCP and common network security threats. We also learned about network protection, firewalls, VPNs and encryption. In today's assignment, we explored network services and investigated devices and information available on a network.

## Terminology/Concepts

- [[DNS (Domain Name System)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#dns-domain-name-system)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#dns-domain-name-system)
- [[IP (Internet Protocol)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#ip-internet-protocol)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#ip-internet-protocol)
- [[IPv4](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#ipv4)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#ipv4)
- [[CIDR (Classless Inter-Domain Routing)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#cidr-classless-inter-domain-routing)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#cidr-classless-inter-domain-routing)
- [[NAT (Network Address Translation)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#nat-network-address-translation)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#nat-network-address-translation)
- [[TCP (Transmission Control Protocol)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#tcp-transmission-control-protocol)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#tcp-transmission-control-protocol)
- [[UDP (User Datagram Protocol)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#udp-user-datagram-protocol)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#udp-user-datagram-protocol)
- [[HTTP (Hypertext Transfer Protocol)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#http-hypertext-transfer-protocol)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#http-hypertext-transfer-protocol)
- [[HTTPS (Hypertext Transfer Protocol Secure)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#https-hypertext-transfer-protocol-secure)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#https-hypertext-transfer-protocol-secure)
- [[TLS (Transport Layer Security)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#tls-transport-layer-security)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#tls-transport-layer-security)
- [[DHCP (Dynamic Host Configuration Protocol)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#dhcp-dynamic-host-configuration-protocol)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#dhcp-dynamic-host-configuration-protocol)
- [[SSH (Secure Shell)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#ssh-secure-shell)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#ssh-secure-shell)
- [[SMTP (Simple Mail Transfer Protocol)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#smtp-simple-mail-transfer-protocol)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#smtp-simple-mail-transfer-protocol)
- [[FTP (File Transfer Protocol)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#ftp-file-transfer-protocol)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#ftp-file-transfer-protocol)
- [[SMB (Server Message Block)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#smb-server-message-block)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#smb-server-message-block)
- [[BGP (Border Gateway Protocol)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#bgp-border-gateway-protocol)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#bgp-border-gateway-protocol)
- [[RPKI (Resource Public Key Infrastructure)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#rpki-resource-public-key-infrastructure)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#rpki-resource-public-key-infrastructure)
- [[Firewall](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#firewall)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#firewall)
- [[VPN (Virtual Private Network)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#vpn-virtual-private-network)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#vpn-virtual-private-network)
- [[Tor](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#tor)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#tor)
- [[SYN Flood](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#syn-flood)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#syn-flood)
- [[IP Spoofing](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#ip-spoofing)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#ip-spoofing)
- [[DNS Cache Poisoning](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#dns-cache-poisoning)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#dns-cache-poisoning)
- [[Man-in-the-Middle Attack (MITM)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#man-in-the-middle-attack-mitm)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/1st-December-%E2%80%93-Terminology:-Networks#man-in-the-middle-attack-mitm)

## Tools:

- **mosquitto_sub:** Subscribes to MQTT messages.
- **gobuster:** Searches for hidden directories and files on web servers.
- **nmap:** Discovers devices, open ports and network services.
- **curl:** Communicates with web servers from the command line.
- **telnet:** Connects to remote network services.
- **ftp:** Connects to FTP servers for file transfers.
- **smbclient:** Lists and accesses SMB network shares.
- **grep:** Searches text for specific words or patterns.
- **ls:** Lists files and directories.

## Further research:

- **DNSSEC:** How digital signatures help protect DNS information against manipulation.
- **BGP Hijacking:** How incorrect routing announcements can redirect Internet traffic.
- **RPKI:** How cryptographic validation helps prevent unauthorized BGP announcements.
- **MQTT Security:** Common security problems with MQTT brokers and exposed services.


