
## Lab 7 – Network Scanning

**Date:** 1 December 2026  
**Result:** All 10 flags found.

> **Privacy note:** All IP addresses, network ranges, hostnames, usernames, credentials and flag values have been omitted or replaced with generic placeholders to prevent the disclosure of sensitive lab information.

### Overview

The purpose of this lab was to investigate an internal network, identify active devices and examine the services running on them.

We used tools such as Nmap, curl, FTP, SMB, MQTT, Gobuster and Telnet to discover devices, identify open ports and investigate possible security weaknesses.

The network appeared to be a residential smart-home network containing a router, smart TV, security camera, NAS and smart-home hub.

**Final result:** All 10 flags were found and accepted by the lab drop point.

### Tools and commands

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

See the [Tools & Commands Compendium](Tools-&-Commands-Compendium) for additional information.

### Network discovery

We first connected to the university jump host using SSH. From there, we scanned the assigned network.

#### Host discovery

Command (anonymized example):

```bash
nmap -sn <NETWORK_RANGE>
```

The `-sn` option performs host discovery without conducting a port scan.

The `<NETWORK_RANGE>` placeholder represents the assigned network in CIDR notation and must be replaced with an authorized network range before running the command.

The original scan identified six active hosts.

#### Identified devices

| Host identifier | Device | Description |
|---|---|---|
| `HOST_01` | Router | Wireless router |
| `HOST_02` | Smart TV | Smart TV / media device |
| `HOST_03` | Security camera | IP security camera |
| `HOST_04` | NAS | Network storage |
| `HOST_05` | Smart-home hub | Smart-home automation hub |
| `HOST_06` | Jump host | University access machine |

#### Conceptual network diagram

```text
             Discovered network devices
                         |
       +-----------------+-----------------+
       |                 |                 |
     Router           Smart TV           Camera
       |
       +-----------------+-----------------+
       |                 |                 |
      NAS          Smart-home hub      Jump host
```

This diagram illustrates the discovered device types and does not represent verified physical connections.

### What we learned

This lab demonstrated how network scanning and service enumeration can reveal information about devices and their security.

We learned how to identify active hosts, scan ports, identify service versions and investigate protocols such as FTP, SMB, MQTT, HTTP, UPnP, RTSP and Telnet.

The most important lesson was that services can expose sensitive information when authentication and access controls are not configured correctly.

By investigating the devices systematically, we identified multiple weaknesses and successfully recovered all 10 flags.

### Lab references

- [Nmap – Host Discovery](https://nmap.org/book/man-host-discovery.html)
- [Nmap – Official Documentation](https://nmap.org/docs.html)
- [RFC 5737 – IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737)



## Related pages

| Page | Description |
|---|---|
| [1st December Terminology Networks](1st-December-Terminology-Networks) | Network concepts and terminology. |
| [1st December Networks Resources](1st-December--Networks-Resources) | References and further research. |
| [Terminology Glossary](Terminology-Glossary) | General cybersecurity terminology. |
| [Tools & Commands Compendium](Tools-&-Commands-Compendium) | Cybersecurity tools and commands. |
| [Online Resources Library](Online-Resources-Library) | Additional learning resources. |
| [L06 OSINT](L06-OSINT) | Previous lecture. |
| [L08 Web Security](L08-Web-Security) | Next lecture. |

---

[Back to Home](Home)
