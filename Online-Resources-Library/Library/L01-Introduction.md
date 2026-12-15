|Path|Description|
|----|-----------|
|https://nvd.nist.gov| Provides information about CVSS score and affected version for CVEs. It’s NIST’s annotated vulnerability database.|
|https://www.first.org/cvss/| It’s the CVSS specification. Explains how severity scores from 0 to 10 are generated|
|https://www.cve.org| Official CVE listing. It’s a great resource in order to see content of CVE records and ID format.|
|https://www.cisa.gov/known-exploited-vulnerabilities-catalog| The list of known exploitations. It can be useful for comparing severity with real risk.|
|https://www.wired.com/2016/03/inside-cunning-unprecedented-hack-ukraines-power-grid/| Article about 2015 Ukrainian power grid attack (taken from the slides)|

### Lab 1

|Path|Description|
|----|-----------|
|https://www.exploit-db.com| Database of publicly available exploits. Should be used only for research purpose (as required from the lab).|
|https://learn.microsoft.com/en-us/windows/package-manager/winget/list| Documentation of the command line utility `winget list` for software inventory on Windows|
|https://docs.brew.sh| Documentation of package manager Homebrew. It covers `brew list`and `brew outdated`commands and update of packages|
|https://www.cvedetails.com| Unofficial searchable CVE database. Can be handy for searching vulnerabilities by product and version.|
|https://www.mozilla.org/en-US/security/advisories/| Security advisories from vendor Mozilla (Firefox/Thunderbird). It’s an example of vendors’ source to cite|
|https://msrc.microsoft.com| Official website of Microsoft’s response center. Can be used for vendor advisories.|

---

### Further Research / Study Notes
- **Question / Prompt:** CIA triad vs. Parkerian Hexad, STRIDE and IAAA (N01).
- **Key Takeaway:** The CIA triad (confidentiality, integrity, availability) states what security protects. The Parkerian Hexad adds possession/control, authenticity and utility. STRIDE (spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege) lists threat types, each breaking one property. IAAA (identification, authentication, authorization, accountability) describes how access is controlled.

- **Question / Prompt:** CVSS scoring: how is severity calculated, and why is severity not the same as risk? (N01)
- **Key Takeaway:** CVSS gives a 0–10 base score from how exploitable a flaw is (attack vector, complexity, privileges and user interaction needed) and its impact on confidentiality, integrity and availability. Threat and environmental metrics can adjust it. CVSS measures severity, not risk: risk also depends on whether the system is exposed, what the asset is worth and whether attackers are exploiting the flaw. Source: [FIRST – CVSS](https://www.first.org/cvss/).

- **Question / Prompt:** Aurora Generator Test (N01).
- **Key Takeaway:** A 2007 test at Idaho National Laboratory where a cyber attack destroyed a diesel generator by rapidly opening and closing its circuit breakers out of sync with the grid. It showed that code alone can cause physical damage, years before Stuxnet. Source: [Wikipedia – Aurora Generator Test](https://en.wikipedia.org/wiki/Aurora_Generator_Test).

- **Question / Prompt:** Zero-day market and vulnerability brokers (N01).
- **Key Takeaway:** A zero-day is a flaw the vendor does not know about, so no patch exists. Brokers buy working exploits from researchers and resell them, mostly to governments, while bug bounty programs pay for reporting the flaw to the vendor. When brokers pay more, exploits stay secret instead of being fixed. Source: Lecture 1 (N01).
