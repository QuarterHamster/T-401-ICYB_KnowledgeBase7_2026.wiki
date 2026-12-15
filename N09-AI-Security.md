# 3rd December Topic: AI Security 

## Short summary:
AI has limits to its security. This lecture went over how AI models could be attacked and how it could be defended. The lab made us jailbreak a known LLM (Make it give us information it is not allowed to give us). This showed how AI could be used for bad things like making phishing emails and such and how AI is not as safe as we would have hoped.

## Terminology/Concepts:
- [Prompt injection](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#prompts-injection)
- [Polymorphic Malware](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#polymorphic-malware)
- [Jailbreak](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#jailbreak)
- [Model Inversion](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#model-inversion)
- [Data Poisoning](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#data-poisoning)
- [Hallucination Squatting](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#hallucination-squatting)
- [Content moderation](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#content-moderation)
- [Flagging](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#flagging)

## Tools:
- Tokens
- Agents

## Key takeaways:
- Generative AI is probabilistic software: inputs are natural language and the logic is statistical, so input validation, filters and signatures don't carry over (slide 4).
- The core weakness: instructions and data share one context window, so the model can't always tell them apart. Prompt injection is SQL injection without the fix (slides 7, 33).
- Indirect prompt injection arrives as data, such as hidden text on a web page, a file or a tool result (slides 13, 18).
- Agents amplify it: the harness feeds tool output back into the loop, so one injected instruction can trigger real actions (slides 8–13).
- Treat LLM output as untrusted user input, and never run it directly with eval() (slide 23).
- Defenses are mitigations, not fixes: the sandwich defense, guardrails, human approval checked by the harness, and assuming the system prompt leaks (slides 26–27).

## Further research:
- The 2024 Hong Kong deepfake scam: answered in [L09 – AI Security](L09-AI-Security#further-research--study-notes).
- Machine unlearning, bias, Sybil attacks and model collapse (slides 29–32).




