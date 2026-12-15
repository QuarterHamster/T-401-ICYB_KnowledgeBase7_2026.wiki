# 7th December Topic: Principles of Defense

## Short summary:
The lecture touched on many defense related topics, including: economics of defense (risk break down, strategies), defense design principles, defense in depth, standards (and EU/EEA regulations), defense frameworks, checklist, incident response and recovery, CTFs and Bug Bounties. 
The recurring theme is that we as defenders should not only wear belts, but suspenders as well. Defenders need to be right 100% of the time to succeed, while attackers only need to be right once. That is why we need to have good measures in place, at least one for each of the three attack timeline category: preventive, detective and corrective. The Layered approach is defined in three layers: physical, technical and administrative.
Following the lecture, the day's task was the second day of Lab 11, where we were tasked with putting up defenses in our "hold" in preparation of the attacks/war the following day.


## Terminology/Concepts:
- [Confidentiality](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#confidentiality)
- [Integrity](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#integrity)
- [Availability](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#availability)
- [Psychological Acceptability](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#psychological-acceptability)
- [Principle of least privilege](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#principle-of-least-privilege-polp)
- [Fail-Safe Defaults](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#fail-safe-defaults)
- [Economy of Mechanism](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#economy-of-mechanism)
- [Complete Mediation](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#complete-mediation)
- [Open Design](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#open-design)
- [Physical layer](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#physical-layer)
- [Technical layer](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#technical-layer)
- [Administrative layer](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#administrative-layer)
- [Preventive controls](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#preventive-control)
- [Detective Controls](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#detective-control)
- [Corrective controls](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#corrective-control)
- [Checklists in Defense](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#security-checklist)
- [Key technical regulatory frameworks](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#eu-security-regulations-gdpr-nis2-cra-dora)
- [Key technical framework standards](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#security-frameworks-and-standards)
- [Key technically relevant compliance standards](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#compliance-standards)
- [IRP (Incident Response Plan)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#incident-response-plan-irp)
- [Chain of Custody](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#chain-of-custody)
- [RPO (Recovery Point Objective)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#recovery-point-objective-rpo)
- [RTO (Recovery Time Objective)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#recovery-time-objective-rto)
- [The 3-2-1 Rule](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#3-2-1-backup-rule)
- [CTF (Capture the Flag)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#capture-the-flag-ctf)
- [Bug Bounties/Gig Economy of Security](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#bug-bounty)
- [Rules of Engagement in Security/legality](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#rules-of-engagement)
- [Zero Trust (never trust, always verify)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#zero-trust)
- [Risk formula](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#risk-formula)
- [Risk likelihood formula](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#risk-formula)
- [Risk mitigation/reduction](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#risk-mitigation)
- [Risk avoidance](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#risk-avoidance)
- [Risk acceptance](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#risk-acceptance)
- [Risk transfer](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#risk-transfer)


## Tools:
Specific tools were not discussed in this lecture, rather concepts and contexts within which tools could be used. This then applies to all tools in bash. The tools we learned in this course can be found directly in the Tools & Commands Compendium.

## Information channels in security - to stay informed:
| Advisories and news | Tool specific watch | Leak monitors
| --- | --- | --- |
| cert.is | cve.org | haveibeenpwned.com |
| cisa.gov/news-events/cybersecurity-advisories | nvd.nist.gov | some VPN services |
| thehackernews.com | opencve.io | breach alerts via password manager |
| krebsonsecurity.com | msrc.microsoft.com/update-guide |  |
|  | ubuntu.com/security/notices |  |

## Further research:
- [BeyondCorp: A New Approach to Enterprise Security — Ward & Beyer](https://research.google/pubs/pub43231/)
(Basically Google's implementation of Zero Trust, verifying both users and devices before granting access.)

#### What makes BeyondCorp trust a device? On what evidence?
- A unique device identity, verified through a device certificate.
- Information collected through a central device inventory.
- Device security posture, including OS version, installed patches and security configuration.
- Devices are assigned trust levels based on this evidence, determining which resources they may access.

#### Which principle does the proxy embody, and which does it violate?
- **Complete Mediation:** Every access request must pass through an authorization check.
- **Least Common Mechanism:** The shared proxy introduces a common dependency across otherwise independent services, increasing the potential impact of failure or compromise.

#### What new single point of failure does this create?
- The access proxy and its supporting authentication and authorization infrastructure become critical dependencies.
- If unavailable, legitimate users may lose access to corporate resources.
- If compromised, access controls across multiple services may be affected.

#### How does this affect incident response and recovery?
- **Incident response:** Centralized logging simplifies investigation, while centralized access control enables rapid revocation of compromised users and devices.
- **Recovery:** Redundant proxies, failover mechanisms and independent administrative access are needed to restore services without relying entirely on the affected infrastructure.