# 27th November Topic: Cryptography
## Short summary:
Never roll your own crypto.  
A general-purpose hash is designed to be cheap. Use a vetted password hash function implementation, and its defaults.  
Do not invent your own Random Number Generator, because it's much more likely to make mistakes.  
Use asymmetric encryption to agree on a shared key.
Use symmetric encryption for the data.  
Hashing functions have a lifetime due to escalation of computation.  
Need Certificate Authority key to be able to claim who they are and prevent Man-In-The-Middle Attack.  


## Terminology/Concepts:
- Certificate Authority
- Cryptographic
- [Chain of trust](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#chain-of-trust)
- [Encryption](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#encryption)
- Hash
- Man-In-The-Middle Attack
- Message Authentication Code
- Non-repudiation
- [Random Number Generator](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#random-number-generator)
- Replay attacks
- Rainbow table
- Signature
- Privilege Escalation
- Zero-knowledge proof
## Tools:
- LinPEAS (Linux Privilege Escalation Awesome Script)
- cron
- gtfobins
## Further research:
- eMudhra
- Password manager’s master password exception
- Post-quantum key exchange
- Server’s key life cycle




