# N12 – Threat Modelling

**Date:** 8th December 2026
**Topic:** Threat Modelling, STRIDE, Control Classification, and Lab 11 Day 2 (The Mending)

## Short summary:
This lecture introduced structured threat modelling as a practical way to evaluate security habits and controls rather than treating them as binary checklists. We defined the core vocabulary (asset, threat, adversary, control, and trust boundary), classified controls by function (preventive, detective, and corrective), and practiced a four-question evaluation framework using STRIDE as a checklist for gaps. In the afternoon, Lab 11 Day 2 (The Mending) focused on hardening our own Hold while preserving graded service availability, keeping a change-by-change war log, testing raider scripts locally, and completing the Cellars audit by 16:00.

## Terminology/Concepts:
* **Core Threat Modelling:**
  * [Asset](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#Asset)
  * [Threat](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#Threat)
  * [Adversary](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#Adversary)
  * [Control](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#Control)
  * [Trust Boundary](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#Trust_Boundary)
  * [Attack Surface](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#Attack_Surface)
* **Control Functions & Checklists:**
  * [Preventive Control](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#Preventive_Control), [Detective Control](Terminology-Glossary#Detective_Control), and [Corrective Control](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#Corrective_Control)
  * [STRIDE](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#STRIDE)

## Key concepts
| Concept | Explanation |
| :--- | :--- |
| **[Asset](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#Asset)** | What you are protecting: money, an account, a file, or a service remaining up. |
| **[Adversary](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#Adversary)** | Who would carry out a threat; a threat with nobody behind it is an accident, not an attack. |
| **Control Functions** | Every control either prevents, notices (detects), or helps you recover afterwards (corrects); a control that only prevents tells you nothing when it fails. |
| **The Four Questions** | (1) What does it protect against and from whom? (2) What does it *not* protect against? (3) What does it cost? (4) Who has to do it and what happens when they don't? |
| **[STRIDE](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#STRIDE)** | Checklist for Question 2: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege. |
| **Worked Example: Auto-Updates** | Protects against already-fixed bugs; does not protect against zero-days, unmaintained software, or a compromised update crossing a trust boundary; costs reboots and untested changes; requires a named owner. |

See the **[Terminology Glossary](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary)** for definitions, examples, and related concepts.

## Tools:
* **[Threat Modelling Frameworks](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C12-Threat-Modelling#Frameworks):** Four-Question Evaluation, STRIDE Checklist, Preventive/Detective/Corrective Classification
* **[Attack Surface Mapping](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C12-Threat-Modelling#AttackSurface):** OWASP ZAP, Cilium Hubble, Kubeshark
* **[Lab 11 Day 2 Mending Workflow](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C12-Threat-Modelling#MendingWorkflow):** War Log, `systemctl status`, `py_compile`, Local Raider Script Testing

## Online Resources:
* [OWASP Attack Surface Analysis Cheat Sheet](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/L12-Threat-Modelling#OWASP_Attack_Surface)
* [OWASP Application Threat Modeling](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/L12-Threat-Modelling#OWASP_Threat_Modeling)
* [OWASP ZAP (Zed Attack Proxy)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/L12-Threat-Modelling#OWASP_ZAP)

## [Further research](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/L12-Threat-Modelling#FurtherL12):
* Apply the four-question threat modelling framework and STRIDE checklist to a security habit or control (identifying what it buys versus what it costs, and which trust boundaries remain).
* Map an application's attack surface (entry/exit points, user privilege levels, and valuable data) and trace how changes to the attack surface trigger a new threat assessment.
* **Lab 11 Day 2:** Mend discovered vulnerabilities without breaking service availability, keep a change-by-change war log, test raider scripts on your own Hold before Day 3, and finalize the Cellars audit by 16:00.
