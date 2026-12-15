# 27th November Topic: Cryptography
## Short summary

The lecture covered cryptography basics, including never rolling your own crypto, using vetted password hash functions, and using asymmetric encryption for key agreement. It also covered hashing function limitations and the need for a Certificate Authority for secure communication.

* Never roll your own crypto.
* A general-purpose hash is designed to be cheap. Use a vetted password hash function implementation and its defaults.
* Do not invent your own Random Number Generator, because mistakes are much more likely.
* Use asymmetric encryption to agree on a shared key.
* Use symmetric encryption for the data.
* Hashing functions have a lifetime due to the escalation of computation.
* A Certificate Authority key is needed to claim identity and prevent a Man-in-the-Middle attack.

## Lab 5 summary

The lab covered privilege escalation through three attack vectors: `sudo`, SUID, and `cron`. The goal was to find the flags in a Debian virtual machine, though the `sudo` exploit was powerful enough to let you find where the flags were stored.


## Terminology/Concepts:
- [Certificate Authority](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#certificate-authority)
- [Cryptographic](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#cryptographic)
- [Chain of trust](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#chain-of-trust)
- [Encryption](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#encryption)
- [Hash](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#hash)
- [Man-In-The-Middle Attack](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#man-in-the-middle-attack)
- [Message Authentication Code](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#message-authentication-code)
- [Non-repudiation](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#non-repudiation)
- [Random Number Generator](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#random-number-generator)
- [Replay attacks](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#replay-attacks)
- [Signature](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#signature)
- [Privilege Escalation](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#privilege-escalation)
- [Zero-knowledge proof](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/Terminology-Glossary#zero-knowledge-proof)
## Tools:
- [LinPEAS](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C05-Cryptography#linpeas) (Linux Privilege Escalation Awesome Script) 
- [cron](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C05-Cryptography#cron)
- [gtfobins](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/C05-Cryptography#gtfobins)
## Further research:
- [eMudhra](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/L05-Cryptography#the-register--emudhra-private-keys-compromised-october-2026)
- [Password manager’s master password exception](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/L05-Cryptography#research-notes-catching-a-trivial-private-key-at-issuance)
- [Post-quantum key exchange](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/L05-Cryptography#nist--transition-to-post-quantum-cryptography-standards-nist-ir-8547--fips-203)
- [Server’s key life cycle](https://github.com/QuarterHamster/T-401-ICYB_KnowledgeBase7_2026/wiki/L05-Cryptography#nist-sp-800-57--recommendation-for-key-management--ephemeral-keys)




