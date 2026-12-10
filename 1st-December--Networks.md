<html>
<body>
<!--StartFragment--><h1><span>Lab 7 – Network Scanning</span></h1><p><strong><span>Course:</span></strong><span> T-401-ICYB — Introduction to Cyber Security</span><br><strong><span>Date:</span></strong><span> 1 December 2026</span><br><strong><span>Lab:</span></strong><span> Network Scanning</span><br><strong><span>Result:</span></strong><span> All 10 flags found</span></p><blockquote><p><strong><span>Privacy note:</span></strong><span> All IP addresses, network ranges, hostnames, usernames, credentials and flag values have been omitted or replaced with generic placeholders to prevent the disclosure of sensitive lab information.</span></p></blockquote><div><hr></div><h2><span>1. Overview</span></h2><p><span>The purpose of this lab was to investigate an internal network, identify active devices and examine the services running on them.</span></p><p><span>We used tools such as Nmap, curl, FTP, SMB, MQTT, Gobuster and Telnet to discover devices, identify open ports and investigate possible security weaknesses.</span></p><p><span>The network appeared to be a residential smart-home network containing a router, smart TV, security camera, NAS and smart-home hub.</span></p><p><strong><span>Final result:</span></strong><span> All 10 flags were found and accepted by the lab drop point.</span></p><h2><span>2. Network discovery</span></h2><p><span>We first connected to the university jump host using SSH. From there, we scanned the assigned network.</span></p><h3><span>Host discovery</span></h3><p><span>Command (anonymized example):</span></p><pre><code><span>nmap -sn &lt;NETWORK_RANGE&gt;</span></code></pre><p><span>The </span><code><span>-sn</span></code><span> option performs host discovery without conducting a port scan. The </span><code><span>&lt;NETWORK_RANGE&gt;</span></code><span> placeholder represents the assigned network in CIDR notation and must be replaced with an authorized network range before running the command.</span></p><p><span>The original scan identified six active hosts.</span></p><h3><span>Identified devices</span></h3>
Host identifier | Device | Description
-- | -- | --
HOST_01 | Router | Wireless router
HOST_02 | Smart TV | Smart TV / media device
HOST_03 | Security camera | IP security camera
HOST_04 | NAS | Network storage
HOST_05 | Smart-home hub | Smart-home automation hub
HOST_06 | Jump host | University access machine

<h2><span>3. What we learned</span></h2><p><span>This lab demonstrated how network scanning and service enumeration can reveal information about devices and their security.</span></p><p><span>We learned how to identify active hosts, scan ports, identify service versions and investigate protocols such as FTP, SMB, MQTT, HTTP, UPnP, RTSP and Telnet.</span></p><p><span>The most important lesson was that services can expose sensitive information when authentication and access controls are not configured correctly.</span></p><p><span>By investigating the devices systematically, we identified multiple weaknesses and successfully recovered all 10 flags.</span></p><h2><span>4. References</span></h2><ul><li><p><a href="https://nmap.org/book/man-host-discovery.html"><span>Nmap – Host Discovery</span></a></p></li><li><p><a href="https://nmap.org/docs.html"><span>Nmap – Official Documentation</span></a></p></li><li><p><a href="https://www.rfc-editor.org/rfc/rfc5737"><span>RFC 5737 – IPv4 Address Blocks Reserved for Documentation</span></a></p></li></ul><!--EndFragment-->
</body>
</html># Lab 7 – Network Scanning

**Course:** T-401-ICYB — Introduction to Cyber Security  
**Date:** 1 December 2026  
**Lab:** Network Scanning  
**Result:** All 10 flags found

> **Privacy note:** All IP addresses, network ranges, hostnames, usernames, credentials and flag values have been omitted or replaced with generic placeholders to prevent the disclosure of sensitive lab information.

---

## 1. Overview

The purpose of this lab was to investigate an internal network, identify active devices and examine the services running on them.

We used tools such as Nmap, curl, FTP, SMB, MQTT, Gobuster and Telnet to discover devices, identify open ports and investigate possible security weaknesses.

The network appeared to be a residential smart-home network containing a router, smart TV, security camera, NAS and smart-home hub.

**Final result:** All 10 flags were found and accepted by the lab drop point.

## 2. Network discovery

We first connected to the university jump host using SSH. From there, we scanned the assigned network.

### Host discovery

Command (anonymized example):

```bash
nmap -sn <NETWORK_RANGE>
```

The `-sn` option performs host discovery without conducting a port scan. The `<NETWORK_RANGE>` placeholder represents the assigned network in CIDR notation and must be replaced with an authorized network range before running the command.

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

## 3. What we learned

This lab demonstrated how network scanning and service enumeration can reveal information about devices and their security.

We learned how to identify active hosts, scan ports, identify service versions and investigate protocols such as FTP, SMB, MQTT, HTTP, UPnP, RTSP and Telnet.

The most important lesson was that services can expose sensitive information when authentication and access controls are not configured correctly.

By investigating the devices systematically, we identified multiple weaknesses and successfully recovered all 10 flags.

## 4. References

- [[Nmap – Host Discovery](https://nmap.org/book/man-host-discovery.html)](https://nmap.org/book/man-host-discovery.html)
- [[Nmap – Official Documentation](https://nmap.org/docs.html)](https://nmap.org/docs.html)
- [[RFC 5737 – IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737)](https://www.rfc-editor.org/rfc/rfc5737)