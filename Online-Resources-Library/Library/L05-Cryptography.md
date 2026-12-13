# Online Resources 

Supplementary reference material and notes addressing the further research topics and study questions.

## The Register — eMudhra Private Keys Compromised (October 2026)
- **URL:** https://www.theregister.com/security/2026/10/20/indian-certification-authority-emudhras-private-keys-compromised-one-of-them-was-the-number-4/5304312
- **Brief Description:** Reporting on the October 2026 compromise of eight eMudhra intermediate/signing private keys generated with trivial values (including `4`), leading to rapid revocation and trust-store blocks.
- **Relevance to the Course:** Real-world PKI failure illustrating why key generation entropy, key validation, and certificate trust stores matter.
- **Keywords/Tags:** `PKI`, `Certificate Authority`, `Key Generation`, `TLS`

### Research Notes: Catching a Trivial Private Key at Issuance
- **Check that would catch it:** Range, bit-length/entropy, and statistical/known-weak-key checks on generated key material before issuing a certificate—rejecting small integers, low-bit values, or keys outside the expected mathematical domain/group order (or checking against blocklists of weak/known keys).
- **Why CAs often miss it:** Many certificate issuance workflows and HSM/key-generation pipelines assume the underlying random number generator or key generator already outputs cryptographically valid keys by construction, focusing policy checks on X.509 fields (subject, validity period, key usage, extensions) rather than re-validating raw key randomness at issuance.
- **Why does this matter?:** Cryptographic key generation and validation are critical for ensuring the security of cryptographic systems, including PKI. By performing range, bit-length/entropy, and statistical/known-weak-key checks on generated key material before issuing a certificate, CAs can prevent the issuance of trivial private keys that could be easily compromised. This helps protect against attacks such as brute-force key guessing and ensures the integrity and confidentiality of the cryptographic keys used in the system.

---

## OWASP — Password Storage Cheat Sheet (Master Passwords & Work Factor)
- **URL:** https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
- **Brief Description:** Guidance on password hashing, work factors, salts, and peppers for credential storage.
- **Relevance to the Course:** Contrasts standard hashed credential databases with client-side master passwords and key-derivation functions (KDFs).
- **Keywords/Tags:** `Passwords`, `KDF`, `Work Factor`, `Salt`, `Pepper`

### Research Notes: Master Password Exception to the Work-Factor Argument
- In standard server-side login systems, a high KDF work factor protects against *offline* guessing if an attacker steals a password hash database, while remaining tolerable for occasional server logins.
- A password manager's master password is not just verified against a stored hash—it derives the encryption key used to decrypt the vault locally (often with an authentication verifier), and the vault itself may be synced or cached offline. Increasing the work factor slows every unlock or sync on the user's own device (mobile/browser), creating a direct usability/battery/latency cost on the client rather than only slowing a server or an offline cracker. Additionally, strong master passwords rely heavily on high user entropy and client-side key stretching/salting rather than server-side secrets alone.

---

## NIST — Transition to Post-Quantum Cryptography Standards (NIST IR 8547 & FIPS 203)
- **URL:** https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf
- **Brief Description:** NIST guidance on transitioning from quantum-vulnerable public-key cryptography to post-quantum standards such as ML-KEM (FIPS 203).
- **Relevance to the Course:** Evaluates which cryptographic primitives are threatened by quantum attacks and how key exchange transitions to post-quantum algorithms.
- **Keywords/Tags:** `Post-Quantum`, `ML-KEM`, `Key Exchange`, `Symmetric Crypto`

### Research Notes: Post-Quantum Key Exchange & Threatened Primitives
- **Threatened by quantum algorithms (e.g., Shor's algorithm):** Classical public-key key exchange and asymmetric schemes based on integer factorization or discrete logarithms (such as RSA, Diffie-Hellman, and ECDH/ECDSA) are broken in polynomial time by a sufficiently large cryptographically relevant quantum computer.
- **Not broken in the same way (symmetric / hash primitives):** Symmetric encryption (such as AES) and cryptographic hash functions (such as SHA-256) are not broken by Shor's algorithm; Grover's algorithm offers at most a quadratic speedup, which NIST addresses primarily by using sufficient key/output sizes (for example, AES-128/AES-256 and 256-bit+ hashes) rather than replacing the cryptographic family.

---

## NIST SP 800-57 — Recommendation for Key Management & Ephemeral Keys
- **URL:** https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final
- **Brief Description:** Standard framework covering cryptographic key lifecycles, generation, storage, rotation, compromise, and destruction.
- **Relevance to the Course:** Explains key lifecycle controls and forward secrecy against "harvest now, decrypt later" traffic capture.
- **Keywords/Tags:** `Key Lifecycle`, `Forward Secrecy`, `Ephemeral Keys`, `TLS`

### Research Notes: Recording Today's Traffic and Stealing the Server Key Next Year
- If a session uses **static RSA key transport** (where the client encrypts the session key directly with the server's long-term public key), an attacker who records encrypted traffic today can decrypt past sessions once they steal the server's private key later.
- **Forward secrecy** (such as ephemeral Diffie-Hellman / ECDHE, or hybrid post-quantum ephemeral key exchange) prevents this because each session negotiates a fresh, ephemeral shared secret that is never derived from the long-term server key and is erased from memory when the session ends. Even if the server's long-term signing/identity key is compromised later, past session keys cannot be reconstructed from it.
