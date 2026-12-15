# Online Resources
Supplementary reference material and notes addressing Lecture 12 Threat Modelling frameworks, attack surface analysis, and Lab 11 Day 2 further study topics.

<a name=OWASP_Attack_Surface></a>
### OWASP — Attack Surface Analysis Cheat Sheet
* **URL:** https://cheatsheetseries.owasp.org/cheatsheets/Attack_Surface_Analysis_Cheat_Sheet.html
* **Brief Description:** Practical guide to defining, identifying, mapping, measuring, and reducing an application's attack surface across entry/exit points, user privilege levels, and valuable data.
* **Relevance to the Course:** Supports Lecture 12 threat modelling by showing how changes to an application's attack surface trigger threat assessment and where defense-in-depth controls are most needed.
* **Keywords/Tags:** Attack Surface, Threat Modelling, Defense in Depth, OWASP

<a name=OWASP_Threat_Modeling></a>
### OWASP — Application Threat Modeling
* **URL:** https://owasp.org/www-community/Application_Threat_Modeling
* **Brief Description:** Community documentation on structured application threat modelling, analyzing data flows, trust boundaries, and potential attacker paths.
* **Relevance to the Course:** Complements Lecture 12's four-question framework and STRIDE checklist by connecting system architecture and trust boundaries to concrete mitigations.
* **Keywords/Tags:** Threat Modelling, STRIDE, Trust Boundary, OWASP

<a name=OWASP_ZAP></a>
### OWASP ZAP (Zed Attack Proxy)
* **URL:** https://www.zaproxy.org/
* **Brief Description:** An open-source web application security scanner that crawls web applications to map accessible endpoints, parameters, and entry points.
* **Relevance to the Course:** Referenced in the OWASP Attack Surface Analysis Cheat Sheet as a dynamic testing tool for building a baseline map of a web application's reachable attack surface.
* **Keywords/Tags:** Attack Surface, Dynamic Testing, Web Security, Reconnaissance

<a name=FurtherL12></a>
## Further Research / Study Notes

### Worked Example: Evaluating "Turn On Automatic Updates"
* **Question / Prompt:** How do the four threat modelling questions and STRIDE evaluate a common security habit such as automatic updates?
* **Key Takeaway:**
  1. **Protects against (and from whom):** Already-fixed bugs and opportunistic attackers scanning for known vulnerable versions.
  2. **Does not protect against:** Unpatched zero-days, unmaintained software, forgotten machines, or a compromised update itself—which crosses a **trust boundary** by assuming a vendor's build arrives unaltered.
  3. **Costs:** Reboots at inconvenient times and untested changes breaking production (patching is a process, not a switch).
  4. **Who does it:** You once, then the system owner; any machine without an owner stays unpatched.
  * **Classification:** Host and administrative layer, **preventive only** (a risk decision that cheaply reduces likelihood, not a complete design principle).

### Lab 11 Day 2: The Mending Rules & Priorities
* **Question / Prompt:** What operational constraints govern threat-model-driven hardening during Lab 11 Day 2?
* **Key Takeaway:** **Availability is graded** (a mend that takes a ward down is not a fix), **no resets** (maintain a change-by-change war log so broken mends can be reversed), **test raider scripts on your own Hold on Day 2** before the Day 3 melee opens, **complete the Cellars audit before 16:00**, and **update the team playbook** with what was found and fixed.
