# C06 – OSINT/OPSEC & Networks (Part 1)

**Related lecture:** N06 OSINT

## OSINT & OPSEC
**Description:** Passive OSINT tools and CLI utilities are used to gather publicly available intelligence (DNS records, Certificate Transparency logs, document metadata, and technology stack details) while maintaining Operational Security (OPSEC) so the investigator is not exposed in target logs. All Lab 6 reconnaissance must remain strictly passive and legal.

<a name=SearchEngine></a>
### Search Engine Dorking (Google Dorks)
| Command / Operator | Purpose | Basic Syntax / Usage Example | Flags / Options | Operating System(s) | Documentation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `filetype:` | Restricts search results to a specific file extension. | `filetype:pdf "confidential"` | Combine with quoted terms or `site:`. | Web Browser | Google Hacking Database |
| `intitle:` | Searches for pages with specific text in the HTML title. | `intitle:"index of"` | Useful for finding exposed directory listings. | Web Browser | Google Hacking Database |
| `site:` | Restricts search results to a specific domain or subdomain. | `site:linkedin.com "project manager"` | Can target subdomains or TLDs (e.g. `.is`). | Web Browser | Google Hacking Database |

<a name=DNS_and_crt></a>
### DNS & Certificate Reconnaissance (Passive)
| Command / Tool | Purpose | Basic Syntax / Usage Example | Flags / Options | Operating System(s) | Documentation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `crt.sh` | Searches Certificate Transparency logs passively for subdomains and hostnames. | `%.target.is` | Web query or JSON output (`&output=json`). | Web / `curl` | crt.sh |
| `dig` | Queries public DNS records (`MX`, `TXT` for SPF/DMARC, `NS`, `A`, `AAAA`, `CNAME`). | `dig target.is MX` | `MX`, `TXT`, `NS`, `+short` for concise output. | Linux, macOS, Windows (BIND/WSL) | BIND 9 Documentation |
| `DNSDumpster` | Discovers visible hosts, DNS records, and hidden subdomains passively. | Enter domain on `dnsdumpster.com` | Web interface. | Web Browser | DNSDumpster |
| `whois` | Queries domain registration details (owner and registration dates). | `whois target.is` | `-H` hides legal disclaimers (implementation-dependent). | Linux, macOS, Windows | IANA / OS man page |

<a name=Metadata></a>
### Metadata & Document Inspection
| Command / Tool | Purpose | Basic Syntax / Usage Example | Flags / Options | Operating System(s) | Documentation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `exiftool` | Reads embedded metadata from images (EXIF: camera, timestamp, GPS) and PDFs. | `exiftool report.pdf` | `-a` allow duplicates; `-G` show group names. | Linux, macOS, Windows | ExifTool Documentation |
| `git log` | Inspects repository commit history (author names and commit dates). | `git log --stat` | `--oneline`, `--author`, `--stat`. | Linux, macOS, Windows | Git Documentation |
| `pdfinfo` | Extracts PDF metadata (author, producing software/version, dates). | `pdfinfo file.pdf` | `-meta` displays XML metadata if present. | Linux, macOS, Windows | Poppler `pdfinfo` |

<a name=Accounts></a>
### Accounts, Imagery, Geolocation & Tech Stack
| Command / Tool | Purpose | Basic Syntax / Usage Example | Flags / Options | Operating System(s) | Documentation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Google Earth` / `SunCalc` | Verifies historical satellite imagery and shadow angles for time/place checks. | Web / desktop lookup by coordinates and date. | Timeline slider (Google Earth); date/time sun azimuth (SunCalc). | Web / Desktop | Bellingcat Toolkit |
| `OSINT Framework` | Categorized directory of free OSINT tools and public data sources. | Browse categories on `osintframework.com`. | Markers: `(T)` local tool, `(D)` dork, `(R)` registration, `(M)` manual URL. | Web Browser | OSINT Framework |
| `Sherlock` / `Epieos` | Looks up public accounts by username or email address. | `sherlock <username>` | | `--timeout`, `--print-found`. | Linux, macOS, Windows / Web | Bellingcat Toolkit |
| `Wappalyzer` | Fingerprints web technology stack and visible software versions. | Browser extension on target site. | Inspects headers (`Server`, `X-Powered-By`), cookies, HTML meta tags. | Web Browser | OWASP WSTG |
| `Wayback Machine` | Retrieves archived, older, or deleted versions of web pages. | Query target URL on `web.archive.org`. | Filter by snapshot date/timestamp. | Web Browser | Bellingcat Toolkit |

<a name=Opsectools></a>
### OPSEC & Citation Workflow
| Command / Tool | Purpose | Basic Syntax / Usage Example | Flags / Options | Operating System(s) | Documentation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Tails OS` | Amnesic live OS that leaves no local trace and routes all traffic over Tor. | Boot from live USB stick. | Persistent storage disabled by default for maximum amnesia. | Live USB (x86_64) | Tails Documentation |
| `Zotero` | Citation manager used to record and export BibTeX references for Lab 6. | Export collection as `.bib` (BibTeX). | Pair every OSINT finding with its method (`Whois`, `MX`, `CT log`, `metadata`). | Linux, macOS, Windows | Zotero Documentation |