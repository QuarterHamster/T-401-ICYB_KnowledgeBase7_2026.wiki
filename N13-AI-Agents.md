# 9th December Topic: AI Agents

## Short summary:
In this lecture, we learned more about how AI (LLM's) works, how AI models are trained and where the models get their training data from. The lecture included information on how AI is used was used in software development and cyber security. In the lab we experimented with the security features of different LLMs to try to jailbreak them, have them show their system prompt and more.


## Terminology/Concepts:
- [AI (Artificial Intelligence)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#ai-artifical-intelligence)
- [ML (Machine Learning)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#machine-learning-ml)
- [DL (Deep Learning)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#deep-learning-dl)
- [LLM (Large Language Model)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#large-language-model-llm)
- [Reinforcement Learning](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#reinforcement-learning-rl)
- [RLHF (Reinforcement Learning from Human Feedback)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#reinforcement-learning-from-human-feedback-rlhf)
- [HITL (Human in the Loop)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#human-in-the-loop-hitl)
- [Training Data](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#training-data)
- [Data Annotation](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#data-annotation)
- [A/B Testing](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#ab-testing)
- [AI Agent](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#ai-agent)
- [Agent Harness](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#agent-harness)
- [Agent Autonomy](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#agent-autonomy)
- [Coding Agents](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#coding-agents)
- [Multi-Agent Systems](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#multi-agent-systems)
- [Agent Loop](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#agent-loop)
- [Tokenization](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#tokenization)
- [Input and Output Tokens](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#input-tokens)
- [Token Usage and Computational Costs](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#token-usage-and-computational-costs)
- [Dual-Use Technology](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#dual-use-technology)
- [Backdoors](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#backdoor)
- [Natural Language User Interface (NLUI)](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#natural-language-user-interface-nlui)


## Tools:
- [ChatGPT](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C13-AI-Agents#chatgpt)
- [Claude](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C13-AI-Agents#claude)
- [Deepseek](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C13-AI-Agents#deepseek)
- [Hugging face](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C13-AI-Agents#hugging-face)
- [OpenClaw](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C13-AI-Agents#openclaw)
- [SWE-agent](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C13-AI-Agents#swe-agent)
- [Aider](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C13-AI-Agents#aider)
- [CyberGym](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C13-AI-Agents#cybergym)
- [ARTEX](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C13-AI-Agents#artex)
- [YARA](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C13-AI-Agents#yara)
- [Ansible](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C13-AI-Agents#ansible)
- [Github](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C13-AI-Agents#github)

## Further research:

- [Hugging Face Datasets](https://huggingface.co/datasets) – A repository of publicly accessible datasets used for training and evaluating AI models.
- [Understanding and Counting Tokens](https://help.openai.com/en/articles/4936856-understanding-and-counting-tokens) – Explains how AI models process text through tokens and how token usage relates to computational costs.
- **FREEHAND: The Bitter Lesson Comes to Agent Harnesses** – A research paper demonstrating how less restrictive agent harnesses can improve the performance, speed and cost efficiency of advanced AI models.
- **AI Training Data Quality** – How the accuracy, reliability, diversity and maintenance of training data influence AI performance and trustworthiness.
- **Human Involvement in AI Training** – How human feedback, data annotation and expert evaluation are used to improve AI models and their responses.
- **Levels of AI Agent Autonomy** – The different levels of independence in AI agents and how increased autonomy introduces additional security risks.
- **Security of Third-Party AI Agents** – Security risks associated with untrusted AI agents, including backdoors, excessive permissions and software supply chain attacks.
- **AI-Assisted Software Development** – The use of AI agents to generate, modify and test code, and the importance of reviewing generated code for errors and vulnerabilities.
- **Artificial Intelligence vs. Natural Language User Interfaces** – Exploring the distinction between intelligent decision-making and systems that simplify human interaction with computers through natural language.
- **Icelandic Language Models** – The development of AI models trained on Icelandic-language datasets and the challenges associated with training models for languages with limited training data.




