# 10th December Topic: Phishing and AI

## Short summary:
Guest lecture by Giovanni Apruzzese: "The many faces of AI in the Phishing-website Landscape". Machine-learning phishing website detectors, which analyse a page's URL, HTML or appearance, work well but can be evaded. Real attackers use cheap tricks such as changing the URL or the HTML, while researchers use ML itself to evade ML (adversarial logos, LogoMorph, delayed rendering). User studies show that people, the real target of phishing, are often fooled by the same evasive pages.
The day's assignment was Quiz 14 – Phishing and AI, which tested the lecture's content.

## Terminology/Concepts:
- [Phishing](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#phishing)
- [PWD (Phishing Website Detection)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#phishing-website-detection-pwd)
- [Blocklist](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#blocklist)
- [Feature-Based Phishing Detector](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#feature-based-phishing-detector)
- [Reference-Based Phishing Detector](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#reference-based-phishing-detector)
- [False Positive](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#false-positive)
- [ML (Machine Learning)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#machine-learning-ml)
- [DL (Deep Learning)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#deep-learning-dl)
- [AML (Adversarial Machine Learning)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#adversarial-machine-learning-aml)
- [Adversarial Example](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#adversarial-example)
- [Evasion Attack](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#evasion-attack)
- [Evasion-Space](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#evasion-space)
- [Perturbation](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#perturbation)
- [Adversarial Logo](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#adversarial-logo)
- [GAP (Generative Adversarial Perturbation)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#generative-adversarial-perturbation-gap)
- [Diffusion Model](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#diffusion-model)
- [LogoMorph](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#logomorph)
- [Transferability](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#transferability)
- [Delayed Rendering Attack](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#delayed-rendering-attack)

## Tools:
- [PhishIntention](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C14-Phishing#phishintention)
- [Phishpedia](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C14-Phishing#phishpedia)
- [PhishTank](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C14-Phishing#phishtank)
- [SpacePhish artifact](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C14-Phishing#spacephish)

## Key takeaways:
- ML-based phishing website detectors are far from perfect, but they are the best we have. Most detection still relies on blocklists (slides 6–11, 89).
- Feature-based (URL/HTML) and reference-based (logo/visual) detectors both perform well in tests. Reference-based detectors only protect brands in their reference list (slides 13–20).
- Evading the detector is only half the attack. The page must also fool a person into submitting their credentials (slides 27–28).
- Real attackers favour cheap tactics, and these often work, e.g. renaming the URL or perturbing the HTML (slides 29–36, 89).
- ML can be used to evade ML. Adversarial logos (ESORICS'23) and LogoMorph (USENIX Sec'24) fool logo discriminators and whole detection systems, and transfer to other detectors (slides 37–55).
- Visual detectors depend on when the screenshot is taken. Delayed rendering (pixelation, curtain effects) defeats them, and about 70% of such pages were still trusted by participants (slides 76–87).
- Humans are the ultimate target: attackers want to phish people, not evade systems (slides 89–93).

## Questions for discussion:
- How are blocklists such as PhishTank kept up to date? (slide 9)
- Detectors are tuned to keep false positives low. How many phishing pages does that let through?
- If real attackers don't compute gradients, how should researchers test their defences?
- Should a visual detector take several screenshots over time to beat delayed rendering, and what would that cost?
- Why did only 23% of participants who spotted a LogoMorph page mention the logo? (slide 74)

## Connections to earlier lectures:
- [N07 – Networks](N07-Networks): SPF, DKIM and DMARC deal with the phishing email that usually leads to the page.
- [N08 – Web Security](N08-Web-Security): URLs and HTML are what feature-based detectors analyse. MFA and passkeys limit what stolen credentials are worth.
- [N09 – AI Security](N09-AI-Security): evasion attacks and data poisoning are both adversarial ML.
- [N12 – Threat Modelling](N12-Threat-Modelling): the adversarial-logo attack is defined by the attacker's knowledge, capabilities and strategy (slide 40).
- [N13 – AI Agents](N13-AI-Agents): the ML and DL basics behind the detectors.

## Further research:
- [Real Attackers Don't Compute Gradients](https://real-gradients.github.io) – the gap between adversarial ML research and real attacks.
- [SpacePhish project site](https://spacephish.github.io) – examples of evasive phishing pages from the ACSAC'22 paper.
- [Adversarial phishing and users](https://threatadvphish.github.io/) – user studies on how people perceive adversarial phishing pages (WWW'24).
- [CISA – Recognize and Report Phishing](https://www.cisa.gov/secure-our-world/recognize-and-report-phishing) – signs of phishing and how to report it.
- The Canvas further study questions are answered in [L14 – Phishing](L14-Phishing#further-research--study-notes).
