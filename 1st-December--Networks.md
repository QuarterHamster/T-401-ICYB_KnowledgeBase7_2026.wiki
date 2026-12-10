<html>
<body>
<!--StartFragment--><h1><span>Lab 7 – Network Scanning</span></h1><p><strong><span>Course:</span></strong><span> T-401-ICYB — Introduction to Cyber Security</span><br><strong><span>Date:</span></strong><span> 1 December 2026</span><br><strong><span>Lab:</span></strong><span> Network Scanning</span><br><strong><span>Network:</span></strong><span> </span><code><span>10.137.0.0/28</span></code><br><strong><span>Result:</span></strong><span> All 10 flags found</span></p><div><hr></div><h2><span>1. Overview</span></h2><p><span>The purpose of this lab was to investigate an internal network, identify active devices and examine the services running on them.</span></p><p><span>We used tools such as Nmap, curl, FTP, SMB, MQTT, Gobuster and Telnet to discover devices, identify open ports and investigate possible security weaknesses.</span></p><p><span>The network appeared to be a residential smart-home network containing a router, smart TV, security camera, NAS and smart-home hub.</span></p><p><strong><span>Final result:</span></strong><span> All 10 flags were found and accepted by the lab drop point.</span></p><h2><span>2. Network discovery</span></h2><p><span>We first connected to the university jump host using SSH. From there, we scanned the assigned network.</span></p><h3><span>Host discovery</span></h3><p><span>Command:</span></p><pre><code><span>nmap -sn 10.137.0.0/28</span></code></pre><p><span>This scan identified six active hosts.</span></p><h3><span>Identified devices</span></h3>
IP address | Device | Description
-- | -- | --
10.137.0.1 | HomeGate 2000 | Wireless router
10.137.0.10 | LivingRoom-TV | Smart TV / media device
10.137.0.11 | FrontDoor-Cam | IP security camera
10.137.0.12 | Home-NAS | Network storage
10.137.0.13 | Home-Hub | Smart-home automation hub
10.137.0.14 | Jump host | University access machine

<h2><span>17. What we learned</span></h2><p><span>This lab demonstrated how network scanning and service enumeration can reveal information about devices and their security.</span></p><p><span>We learned how to identify active hosts, scan ports, identify service versions and investigate protocols such as FTP, SMB, MQTT, HTTP, UPnP, RTSP and Telnet.</span></p><p><span>The most important lesson was that services can expose sensitive information when authentication and access controls are not configured correctly.</span></p><p><span>By investigating the devices systematically, we identified multiple weaknesses and successfully recovered all 10 flags.</span></p><!--EndFragment-->
</body>
</html>