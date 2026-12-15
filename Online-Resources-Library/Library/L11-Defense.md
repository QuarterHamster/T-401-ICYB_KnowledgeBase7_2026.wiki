# L11 – Defense

**Related lecture:** [N11 – Principles of Defense](N11-Defense)

## Online Resources

| Resource Name | URL | Brief Description | Relevance to the Course | Keywords/Tags |
|---|---|---|---|---|
| Google — BeyondCorp: A New Approach to Enterprise Security (Ward & Beyer) | [research.google](https://research.google/pubs/pub43231/) | Google's Zero Trust model: users and devices are verified before every access, with no trusted internal network. | Lecture 11 further studies (slide 36); Zero Trust (slide 32). | Zero Trust, Device Trust |
| Saltzer & Schroeder — The Protection of Information in Computer Systems (1975) | [MIT](https://web.mit.edu/Saltzer/www/publications/protection/) | The paper behind the classic design principles: least privilege, fail-safe defaults, economy of mechanism, complete mediation, open design. | Core design principles (slides 10–11). | Design Principles, Least Privilege |
| NIST — Cybersecurity Framework (CSF) | [nist.gov](https://www.nist.gov/cyberframework) | US framework for managing cyber risk: Identify, Protect, Detect, Respond, Recover. | Frameworks and standards (slide 19). | NIST CSF, Framework |
| ISO — ISO/IEC 27001 | [iso.org](https://www.iso.org/standard/27001) | International standard for information security management systems (ISMS). | Frameworks and standards (slide 19). | ISO 27001, ISMS, Governance |
| CIS — CIS Controls | [cisecurity.org](https://www.cisecurity.org/controls) | A prioritised set of security actions, such as inventory, data protection and log management. | Technical frameworks (slide 19). | CIS Controls, Hardening |
| OWASP — Top 10 | [owasp.org](https://owasp.org/www-project-top-ten/) | The standard awareness list of the most critical web application security risks. | Technical frameworks (slide 19); see also L08. | OWASP, Web Security |
| European Commission — NIS2 Directive | [digital-strategy.ec.europa.eu](https://digital-strategy.ec.europa.eu/en/policies/nis2-directive) | Mandatory security measures for essential entities such as energy, transport and health. | EU regulations that apply in Iceland through the EEA (slide 20). | NIS2, Regulation |
| European Commission — Cyber Resilience Act | [digital-strategy.ec.europa.eu](https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act) | Security requirements for products with digital elements, such as software and IoT, sold in the EU. | EU regulations (slide 20). | CRA, Regulation, Developers |
| Council of Europe — The Budapest Convention | [coe.int](https://www.coe.int/en/web/cybercrime/the-budapest-convention) | The foundational international treaty on cybercrime, which Iceland has signed. | Legal context and rules of engagement (slides 29–30). | Cybercrime, Law |
| CERT-IS | [cert.is](https://www.cert.is/) | Iceland's national computer security incident response team; publishes advisories and receives vulnerability reports. | Staying informed and coordinated disclosure (slides 28, 33). | Advisories, Iceland, Disclosure |
| CISA — Cybersecurity Advisories | [cisa.gov](https://www.cisa.gov/news-events/cybersecurity-advisories) | US government advisories on current threats and vulnerabilities. | Staying informed (slide 33). | Advisories, Threat Intelligence |
| Have I Been Pwned | [haveibeenpwned.com](https://haveibeenpwned.com/) | Checks whether your email address appears in known data breaches. | Leak monitoring (slide 33). | Breaches, Leak Monitoring |

---

### Further Research / Study Notes
- **Question / Prompt:** Read Ward & Beyer, BeyondCorp. What makes it trust a device, and on what evidence? Which design principle does the access proxy embody, and which does it violate? What new single point of failure does it create, and how does that affect incident response and recovery? (Lecture 11, slide 36)
- **Key Takeaway:**
  - **Device trust:** only managed devices get access. Each one is listed in a device inventory database and identified by a device certificate. Its trust tier comes from its current state, such as patch level and configuration, and is re-checked over time, not granted once.
  - **Principles:** the access proxy embodies **complete mediation**, since every request is authenticated and authorised, with no trusted internal network. It works against **economy of mechanism**: all access now runs through one large, complex shared system (proxy, inventory, trust inference, access rules).
  - **Single point of failure:** the access proxy and the systems behind it. If they go down, nobody can reach anything, which is an availability incident. If they are compromised, the attacker controls all access.
  - **Incident response and recovery:** the proxy logs every request, giving one audit trail and one place to revoke a user or device. But responders depend on it too, so it needs redundancy and a tested break-glass path, or recovery is blocked by the very system that failed.
- **Sources:** [BeyondCorp (Ward & Beyer)](https://research.google/pubs/pub43231/); Lecture 11, slides 10–11, 32, 36.
