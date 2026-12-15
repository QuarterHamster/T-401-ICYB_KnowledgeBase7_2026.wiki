# L14 – Phishing

**Related lecture:** [N14 – Phishing](N14-Phishing)

# Online Resources

## ACSAC 2022 — SpacePhish: The Evasion-space of Adversarial Attacks against Phishing Website Detectors using Machine Learning
- **URL:** https://www.giovanniapruzzese.com/publications/acsac22
- **Brief Description:** Apruzzese, Conti & Yuan define the "evasion-space" of ML phishing website detectors and test 12 realistic, low-cost evasion attacks. Realistic attacks lowered detector accuracy by about 3–10%.
- **Relevance to the Course:** Feature-based detectors and cheap URL/HTML evasion (slides 12–14, 30–36).
- **Keywords/Tags:** `Phishing`, `Adversarial ML`, `Evasion Attack`, `Feature-Based Detection`

## IEEE SaTML 2023 — "Real Attackers Don't Compute Gradients": Bridging the Gap Between Adversarial ML Research and Practice
- **URL:** https://www.giovanniapruzzese.com/publications/satml23
- **Brief Description:** Three real-world case studies show that attackers mostly use simple tactics rather than the attacks studied in adversarial ML papers. The authors propose positions on threat modelling, industry–academia collaboration and reproducible research.
- **Relevance to the Course:** "Real attackers favor cheap tactics" (slides 4, 89).
- **Keywords/Tags:** `Adversarial ML`, `Threat Model`, `Research vs Practice`

## ESORICS 2023 — Attacking Logo-based Phishing Website Detectors with Adversarial Perturbations
- **URL:** https://www.giovanniapruzzese.com/publications/esorics23
- **Brief Description:** Lee et al. use generative adversarial perturbations to craft adversarial logos that evade deep-learning logo-based detectors, with an evasion rate of up to 95%. Two user studies found people could not reliably tell the adversarial logos from the originals.
- **Relevance to the Course:** Logo-based detectors and adversarial logos (slides 17–20, 37–45).
- **Keywords/Tags:** `Adversarial Logo`, `GAP`, `Logo-Based Detection`

## USENIX Security 2024 — It Doesn't Look Like Anything to Me: Using Diffusion Model to Subvert Visual Phishing Detectors
- **URL:** https://www.giovanniapruzzese.com/publications/sec24
- **Brief Description:** Hao et al. present LogoMorph, which changes logos with alternate fonts or an adversarial diffusion model while keeping their meaning. The logos bypass three state-of-the-art visual detectors end-to-end, and in a 150-person user study the phishing pages were detected only about 59% of the time.
- **Relevance to the Course:** LogoMorph, transferability and the human side (slides 46–55, 65–74).
- **Keywords/Tags:** `LogoMorph`, `Diffusion Model`, `Visual Phishing Detection`, `User Study`

## APWG eCrime 2023 — "Do Users Fall for Real Adversarial Phishing?" Investigating the Human Response to Evasive Webpages
- **URL:** https://www.giovanniapruzzese.com/publications/ecrime23
- **Brief Description:** Draganovic et al. ran the first user study (N=126) on real phishing pages that evaded a commercial deep-learning detector. Some pages fooled most participants, including IT experts, while others were easy to spot.
- **Relevance to the Course:** Humans as the ultimate target of phishing (slides 57–64).
- **Keywords/Tags:** `User Study`, `Evasive Phishing`, `Human Factor`

## TheWebConf (WWW) 2024 — "Are Adversarial Phishing Webpages a Threat in Reality?" Understanding the Users' Perception of Adversarial Webpages
- **URL:** https://www.giovanniapruzzese.com/publications/www24
- **Brief Description:** Yuan et al. ran two user studies with 470 participants. Most adversarial phishing pages deceived users about as well as unperturbed ones; typos were noticed more often than large visual changes such as a replaced background.
- **Relevance to the Course:** Combining technical work with user studies (slides 59–66).
- **Keywords/Tags:** `User Study`, `Adversarial Phishing`, `Human Factor`

## IEEE EuroS&P 2026 — I can't recognize (yet): Delayed Rendering to Defeat Visual Phishing Detectors
- **URL:** https://www.giovanniapruzzese.com/publications/eurosp26
- **Brief Description:** Yuan et al. delay the rendering of key elements such as the logo until after the detector's screenshot is taken. With pixelation-style perturbations, the detection rate of state-of-the-art detectors fell from 100% to 0%, and a user study found people could not reliably spot the perturbations.
- **Relevance to the Course:** When the screenshot is captured, delayed rendering (slides 76–87).
- **Keywords/Tags:** `Delayed Rendering`, `Visual Phishing Detection`, `Evasion Attack`

## USENIX Security 2021 — Phishpedia: A Hybrid Deep Learning Based Approach to Visually Identify Phishing Webpages
- **URL:** https://www.usenix.org/conference/usenixsecurity21/presentation/lin
- **Brief Description:** Lin et al. identify phishing pages by detecting the logo on a page and checking whether the domain matches the imitated brand.
- **Relevance to the Course:** Reference-based detection and the system LogoMorph transferred to (slides 15–16, 51–55).
- **Keywords/Tags:** `Phishpedia`, `Reference-Based Detection`, `Deep Learning`

## UCI Machine Learning Repository — Phishing Websites Dataset
- **URL:** https://archive.ics.uci.edu/dataset/327/phishing+websites
- **Brief Description:** Dataset of URL, HTML and domain features labelled phishing or legitimate, from Mohammad et al.'s 2012 feature assessment.
- **Relevance to the Course:** The features behind feature-based detectors (slides 22–23).
- **Keywords/Tags:** `Dataset`, `Features`, `Feature-Based Detection`

## CISA — Recognize and Report Phishing
- **URL:** https://www.cisa.gov/secure-our-world/recognize-and-report-phishing
- **Brief Description:** Signs of phishing (urgent language, requests for personal or financial information, shortened URLs, lookalike addresses) and what to do: don't click, report and delete. Also covers strong passwords, MFA and updates.
- **Relevance to the Course:** Reading material listed on the Lecture 14 Canvas page.
- **Keywords/Tags:** `Phishing`, `Awareness`, `Reporting`, `MFA`

---

### Further Research / Study Notes
- **Question / Prompt:** How can individuals best protect themselves from phishing? Which protections catch a page whose URL has been changed, which catch one whose HTML has been perturbed, and which catch neither? (Canvas, Lecture 14)
- **Key Takeaway:** Both evasions target the detector, not the person, and neither page is on the brand's real domain. A careful check of the address bar catches both, but a changed URL is made to look harmless at a glance. A password manager and [passkeys](Terminology-Glossary#passkeys) catch both automatically, because they only work on the real domain. Judging the page by its look, or trusting the browser's ML/blocklist warning, catches neither, since that is exactly what both evasions defeat.

- **Question / Prompt:** What approaches can companies use against phishing aimed at their employees? Give one technical and one human measure, how to measure each, and which still protects someone who ignores every warning. (Canvas, Lecture 14)
- **Key Takeaway:** Technical: phishing-resistant MFA ([WebAuthn](Terminology-Glossary#webauthn-web-authentication) security keys or passkeys), measured by the share of staff enrolled and the number of account takeovers after reported phishing. Human: phishing-awareness training with simulated phishing emails, measured by click rate and report rate over time. Only the technical measure protects someone who ignores every warning, because the key won't sign in on the wrong domain.
