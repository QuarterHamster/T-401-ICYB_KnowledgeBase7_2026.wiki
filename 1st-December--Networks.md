# Lab 7 – Network Scanning

**Course:** T-401-ICYB — Introduction to Cyber Security  
**Date:** 1 December 2026  
**Lab:** Network Scanning  
**Network:** `192.0.2.0/28` (anonymized)  
**Result:** All 10 flags found

> **Privacy note:** All IP addresses in this report have been replaced with documentation-only IP addresses from the TEST-NET-1 range, as defined in [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737). No actual lab credentials or flag values are included.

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
nmap -sn 192.0.2.0/28
```

The `-sn` option performs host discovery without conducting a port scan.

The original scan identified six active hosts.

### Identified devices

| IP address (anonymized) | Device | Description |
|---|---|---|
| `192.0.2.1` | HomeGate 2000 | Wireless router |
| `192.0.2.10` | LivingRoom-TV | Smart TV / media device |
| `192.0.2.11` | FrontDoor-Cam | IP security camera |
| `192.0.2.12` | Home-NAS | Network storage |
| `192.0.2.13` | Home-Hub | Smart-home automation hub |
| `192.0.2.14` | Jump host | University access machine |

## 3. What we learned

This lab demonstrated how network scanning and service enumeration can reveal information about devices and their security.

We learned how to identify active hosts, scan ports, identify service versions and investigate protocols such as FTP, SMB, MQTT, HTTP, UPnP, RTSP and Telnet.

The most important lesson was that services can expose sensitive information when authentication and access controls are not configured correctly.

By investigating the devices systematically, we identified multiple weaknesses and successfully recovered all 10 flags.

## 4. References

- [Nmap – Host Discovery](https://nmap.org/book/man-host-discovery.html)
- [Nmap – Official Documentation](https://nmap.org/docs.html)
- [RFC 5737 – IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737)
