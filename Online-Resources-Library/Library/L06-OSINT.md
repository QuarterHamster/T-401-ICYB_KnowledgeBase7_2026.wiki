# Online Resources
Supplementary reference material and notes addressing the Lecture 6 OSINT/OPSEC tools and Computer Networks (Part 1) further research topics.

<a name=OSINT_Framework></a>
### OSINT Framework
* **URL:** https://osintframework.com
* **Brief Description:** A categorized directory of free OSINT tools and public data sources organized by target type (usernames, emails, domains, IPs, social media, and metadata).
* **Relevance to the Course:** Referenced in Lecture 6a (slide 14) as a starting index for selecting passive reconnaissance tools during Lab 6.
* **Keywords/Tags:** OSINT, Reconnaissance, Tools Directory

<a name=DNSDumpster></a>
### DNSDumpster — Domain Research & DNS Recon
* **URL:** https://dnsdumpster.com
* **Brief Description:** A free passive domain research tool that discovers visible hosts, DNS records (`MX`, `TXT`, `NS`), and hidden subdomains associated with a domain.
* **Relevance to the Course:** Supports passive infrastructure mapping in Lecture 6a (slides 14–15) and Lab 6 without actively brute-forcing the target's DNS.
* **Keywords/Tags:** OSINT, DNS, Subdomains, Attack Surface

<a name=crt.sh></a>
### Sectigo — crt.sh Certificate Search
* **URL:** https://crt.sh
* **Brief Description:** A public Certificate Transparency (CT) log search engine for querying issued TLS certificates by domain, organization, or fingerprint.
* **Relevance to the Course:** Covered in Lecture 6a (slide 16) for passive discovery of subdomains, internal/staging hostnames, and first-seen dates (`%.target.is`) without sending packets to the target.
* **Keywords/Tags:** Certificate Transparency, OSINT, Subdomains, Passive Recon

<a name=Bellingcat></a>
### Bellingcat — Online Investigation Toolkit
* **URL:** https://bellingcat.gitbook.io/toolkit
* **Brief Description:** A curated toolkit of open-source investigation resources for geolocation, satellite imagery, image/video verification, archiving, and social media research.
* **Relevance to the Course:** Supports the OSINT imagery, geolocation, and verification techniques (reverse image search, Google Earth timeline, SunCalc) introduced in Lecture 6a.
* **Keywords/Tags:** OSINT, Geolocation, Verification, Archiving

<a name=OWASP></a>
### OWASP — Web Security Testing Guide (WSTG): Information Gathering
* **URL:** https://owasp.org/latest/05-Information_Gathering/
* **Brief Description:** Standardized testing methodology covering search engine reconnaissance, webserver metafile review, framework fingerprinting, and attack surface identification.
* **Relevance to the Course:** Connects Lecture 6a's Google Dorking, technology stack fingerprinting (`Server`, `X-Powered-By`, `/wp-content/`), and passive recon directly to structured security testing.
* **Keywords/Tags:** OWASP, WSTG, Fingerprinting, Information Gathering

<a name=FurtherL6></a>
## Further Research / Study Notes

### Bluetooth Design Flaws & Attacks (BlueBorne, BleedingTooth, BIAS, KNOB)
* **Question / Prompt:** Which Bluetooth design decisions enabled attacks such as BlueBorne, BleedingTooth, BIAS, and KNOB, and what is the best protection?
* **Key Takeaway:** Bluetooth violates **Complete Mediation** (trust is decided once at pairing rather than per action), **Fail-Safe Defaults** (security is negotiated rather than required, allowing "Just Works" fallback), and **Least Privilege** (trust is granted to a device rather than a capability, so a paired speaker can claim to be a keyboard). Even when specific implementation bugs are patched, the underlying design weakness persists; the best protection is keeping Bluetooth **turned off unless needed**, keeping firmware updated, and avoiding use in crowded public spaces.

### Defending Against Rogue Access Points (Individual vs. Organizational)
* **Question / Prompt:** How do you defend against rogue access points as an individual versus as an organization?
* **Key Takeaway:** Because anyone can broadcast a hotspot with a cloned SSID (and force clients off legitimate APs via spoofed deauthentication frames), **individuals** should avoid untrusted public Wi-Fi (preferring mobile data) or route all traffic through an encrypted VPN/HTTPS. **Organizations** cannot easily prevent nearby rogue APs physically, so they rely on employee security awareness training alongside end-to-end encryption and 802.1X network access control on corporate ports.