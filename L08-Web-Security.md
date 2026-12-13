
# L08 – Web Security

**Related lecture:** [N08 – Web Security](N08-Web-Security)

## Web Security

This section contains official documentation, technical standards and educational resources related to web application vulnerabilities, authentication, secure coding and defensive security.

## Course material

| Resource Name | URL | Brief Description | Relevance to the Course | Keywords/Tags |
|---|---|---|---|---|
| <a name="lecture-8"></a>Lecture 08 – Web Security | [Lecture Notes](N08-Web-Security) | Summary of web security concepts. | Supports understanding of vulnerabilities and defensive measures. | Lecture, Web Security |
| <a name="lab-8"></a>Lab 8 – The Glass House | [Lab Notes](N08-Web-Security#lab-8--the-glass-house) | Anonymized practical findings and learning outcomes. | Connects theoretical vulnerabilities to practical experience. | Lab, Web Exploitation |

## Recommended reading material

| Resource Name | URL | Brief Description | Relevance to the Course | Keywords/Tags |
|---|---|---|---|---|
| <a name="owasp-top-10"></a>OWASP Top 10 | [Official Website](https://owasp.org/www-project-top-ten/) | Overview of major web application security risks. | Introduces common vulnerabilities and security failures. | OWASP, Vulnerabilities, Web Security |
| <a name="owasp-cheat-sheet-series"></a>OWASP Cheat Sheet Series | [Official Website](https://cheatsheetseries.owasp.org/) | Practical guidance for secure application development. | Provides defensive recommendations for web vulnerabilities. | Secure Coding, Prevention |
| <a name="owasp-wstg"></a>OWASP Web Security Testing Guide | [Official Website](https://owasp.org/www-project-web-security-testing-guide/) | Methodology for authorized web application security testing. | Supports practical assessment and vulnerability identification. | Testing, Assessment |
| <a name="owasp-api-security"></a>OWASP API Security Top 10 | [Official Website](https://owasp.org/www-project-api-security/) | Overview of major API security risks. | Supports understanding of BOLA and API authorization. | API, BOLA, Authorization |
| <a name="portswigger"></a>PortSwigger Web Security Academy | [Official Website](https://portswigger.net/web-security) | Educational explanations and controlled web security exercises. | Supports further study of web vulnerabilities. | Web Security, Education |
| <a name="cwe"></a>MITRE CWE | [Official Website](https://cwe.mitre.org/) | Catalogue of common software and hardware weaknesses. | Helps classify vulnerability mechanisms. | CWE, Software Weaknesses |
| <a name="nvd"></a>National Vulnerability Database | [Official Website](https://nvd.nist.gov/) | Public database of documented vulnerabilities. | Supports vulnerability research and assessment. | CVE, CVSS, Vulnerabilities |

## Vulnerabilities and defensive measures

| Resource Name | URL | Brief Description | Relevance to the Course | Keywords/Tags |
|---|---|---|---|---|
| <a name="sql-injection-prevention"></a>OWASP SQL Injection Prevention | [Official Documentation](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) | Explains defenses against SQL injection. | Supports parameterized queries and safe database access. | SQLi, Databases, Prevention |
| <a name="idor-prevention"></a>OWASP IDOR Prevention | [Official Documentation](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html) | Explains object-level authorization controls. | Supports understanding of IDOR and broken access control. | IDOR, Authorization |
| <a name="xss-prevention"></a>OWASP XSS Prevention | [Official Documentation](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) | Explains safe output encoding and XSS defenses. | Supports understanding of stored, reflected and DOM-based XSS. | XSS, HTML, JavaScript |
| <a name="csrf-prevention"></a>OWASP CSRF Prevention | [Official Documentation](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) | Explains defenses against unwanted authenticated requests. | Supports the CSRF further research question. | CSRF, Cookies, Sessions |
| <a name="ssrf-prevention"></a>OWASP SSRF Prevention | [Official Documentation](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) | Explains how to restrict unintended server requests. | Supports the SSRF further research question. | SSRF, Networks, Validation |
| <a name="deserialization-prevention"></a>OWASP Deserialization Prevention | [Official Documentation](https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html) | Explains risks associated with untrusted serialized objects. | Supports the insecure deserialization research question. | Serialization, RCE |
| <a name="mass-assignment"></a>OWASP Mass Assignment | [Official Documentation](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html) | Explains how to restrict user-controlled object fields. | Supports understanding of unsafe API updates. | Mass Assignment, APIs |
| <a name="input-validation"></a>OWASP Input Validation | [Official Documentation](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html) | Guidance for validating application input. | Supports secure handling of client-controlled data. | Validation, Secure Coding |
| <a name="secrets-management"></a>OWASP Secrets Management | [Official Documentation](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) | Guidance for protecting sensitive keys and credentials. | Supports the client-side secret exposure findings in Lab 8. | Secrets, Credentials, Keys |

## Authentication and session security

| Resource Name | URL | Brief Description | Relevance to the Course | Keywords/Tags |
|---|---|---|---|---|
| <a name="authentication"></a>OWASP Authentication | [Official Documentation](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) | Guidance for secure authentication systems. | Supports understanding of identity verification. | Authentication, Passwords |
| <a name="authorization"></a>OWASP Authorization | [Official Documentation](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) | Guidance for implementing access control. | Supports object authorization and least privilege. | Authorization, Access Control |
| <a name="session-management"></a>OWASP Session Management | [Official Documentation](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) | Explains secure session identifiers and management. | Supports understanding of authentication cookies and tokens. | Sessions, Cookies, Authentication |
| <a name="password-storage"></a>OWASP Password Storage | [Official Documentation](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) | Guidance for secure password hashing and storage. | Supports the weak password hashing challenge in Lab 8. | Hashing, Argon2id, Salt |
| <a name="mfa"></a>OWASP Multi-Factor Authentication | [Official Documentation](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) | Explains authentication factors and implementation. | Supports authentication beyond passwords. | MFA, Authentication |
| <a name="cookies"></a>MDN HTTP Cookies | [Official Documentation](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies) | Explains browser cookies and security attributes. | Supports HttpOnly, Secure and SameSite concepts. | HTTP, Cookies, Sessions |
| <a name="csp"></a>MDN Content Security Policy | [Official Documentation](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) | Explains browser content security policies. | Supports defense in depth against XSS. | CSP, XSS, Browser Security |

## Technical standards

| Resource Name | URL | Brief Description | Relevance to the Course | Keywords/Tags |
|---|---|---|---|---|
| <a name="rfc-9110"></a>HTTP Semantics | [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) | Defines HTTP semantics, methods and status codes. | Supports HTTP request and response inspection. | HTTP, Status Codes |
| <a name="rfc-7519"></a>JSON Web Token | [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519) | Defines the JWT format. | Supports understanding of token-based authentication. | JWT, JSON, Tokens |
| <a name="rfc-6749"></a>OAuth 2.0 Authorization Framework | [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) | Defines the OAuth 2.0 authorization framework. | Supports delegated authorization concepts. | OAuth, Authorization |
| <a name="rfc-7636"></a>Proof Key for Code Exchange | [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) | Defines PKCE for OAuth authorization flows. | Supports protection of authorization codes. | PKCE, OAuth |
| <a name="rfc-9700"></a>OAuth 2.0 Security Best Current Practice | [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) | Provides security recommendations for OAuth 2.0. | Supports secure authorization architecture. | OAuth, Security |
| <a name="rfc-9309"></a>Robots Exclusion Protocol | [RFC 9309](https://www.rfc-editor.org/rfc/rfc9309) | Defines the robots.txt protocol. | Explains why crawler instructions are not access controls. | robots.txt, Crawlers |
| <a name="rfc-2104"></a>HMAC | [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104) | Describes keyed-hash message authentication. | Supports understanding of signed authentication mechanisms. | HMAC, Integrity |
| <a name="openid-connect"></a>OpenID Connect Core | [Official Specification](https://openid.net/specs/openid-connect-core-1_0.html) | Defines the OpenID Connect identity layer. | Supports OIDC and single sign-on concepts. | OIDC, OAuth, SSO |
| <a name="webauthn"></a>W3C Web Authentication | [Official Specification](https://www.w3.org/TR/webauthn-2/) | Defines public-key authentication for web applications. | Supports WebAuthn and passwordless authentication. | WebAuthn, Public Keys |
| <a name="passkeys"></a>FIDO Alliance Passkeys | [Official Website](https://fidoalliance.org/passkeys/) | Explains passkey authentication. | Supports phishing-resistant authentication concepts. | Passkeys, Authentication |

## Tool documentation

| Resource Name | URL | Brief Description | Relevance to the Course | Keywords/Tags |
|---|---|---|---|---|
| <a name="curl"></a>curl Manual | [Official Documentation](https://curl.se/docs/manpage.html) | Reference for command-line HTTP requests. | Supports HTTP inspection during Lab 8. | curl, HTTP, CLI |
| <a name="browser-developer-tools"></a>Chrome DevTools | [Official Documentation](https://developer.chrome.com/docs/devtools/) | Guide to browser inspection and debugging tools. | Supports HTML, JavaScript and network request inspection. | Browser, JavaScript |
| <a name="burp-suite"></a>Burp Suite Documentation | [Official Documentation](https://portswigger.net/burp/documentation) | Documentation for web security testing tools. | Supports authorized HTTP traffic inspection. | Burp, Proxy, Testing |
| <a name="owasp-zap"></a>ZAP Documentation | [Official Documentation](https://www.zaproxy.org/docs/) | Documentation for web application security assessment. | Supports authorized security testing. | ZAP, Proxy, Testing |
| <a name="gobuster"></a>Gobuster | [GitHub Repository](https://github.com/OJ/gobuster) | Documentation for web resource discovery. | Supports understanding of exposed web resources. | Enumeration, Web |
| <a name="dirb"></a>Dirb | [Kali Documentation](https://www.kali.org/tools/dirb/) | Reference for web content discovery. | Supports authorized resource enumeration. | Directories, Web |
| <a name="nikto"></a>Nikto | [GitHub Repository](https://github.com/sullo/nikto) | Documentation for web server security assessment. | Supports detection of known security issues. | Scanning, Web Servers |
| <a name="sqlmap"></a>SQLMap | [Official Documentation](https://github.com/sqlmapproject/sqlmap/wiki) | Documentation for SQL injection assessment. | Supports understanding of automated vulnerability testing. | SQLi, Assessment |
| <a name="nmap"></a>Nmap | [Official Documentation](https://nmap.org/book/man.html) | Reference for network and service assessment. | Connects network scanning to web security assessment. | Nmap, Services |
| <a name="openssh"></a>OpenSSH Manual | [Official Documentation](https://man.openbsd.org/ssh) | Reference for secure connections and forwarding. | Supports understanding of SSH tunnels. | SSH, Tunnelling |
| <a name="powershell"></a>PowerShell Documentation | [Official Documentation](https://learn.microsoft.com/en-us/powershell/) | Reference for PowerShell commands and scripting. | Supports practical command-line work in Lab 8. | PowerShell, Windows |
| <a name="grep"></a>GNU grep | [Official Documentation](https://www.gnu.org/software/grep/manual/grep.html) | Reference for searching and processing text. | Supports inspection of application responses. | grep, CLI |
| <a name="base64"></a>GNU Base64 | [Official Documentation](https://www.gnu.org/software/coreutils/manual/html_node/base64-invocation.html) | Explains Base64 encoding and decoding. | Supports understanding of encoded application data. | Base64, Encoding |
| <a name="python-hmac"></a>Python HMAC | [Official Documentation](https://docs.python.org/3/library/hmac.html) | Documentation for message authentication using HMAC. | Supports understanding of token integrity and shared secrets. | Python, HMAC |
| <a name="wireshark"></a>Wireshark User Guide | [Official Documentation](https://www.wireshark.org/docs/wsug_html_chunked/) | Guide to network packet inspection. | Connects network monitoring to web communication. | Wireshark, Monitoring |
| <a name="tail"></a>GNU tail | [Official Documentation](https://www.gnu.org/software/coreutils/manual/html_node/tail-invocation.html) | Reference for reading and monitoring file contents. | Supports application log monitoring. | Logs, Monitoring, CLI |

## Responsible use

All resources are intended for educational purposes and authorized security testing.

No private lab addresses, usernames, credentials, authentication tokens, signing secrets, flag values or sensitive configuration details are included.

## Related pages

| Page | Description |
|---|---|
| [N08 Web Security](N08-Web-Security) | Lecture notes, lab findings and further research. |
| [Terminology Glossary – Web Security](Terminology-Glossary#web-security) | Terminology, definitions and related concepts. |
| [C08 Web Security](C08-Web-Security) | Tools, commands, usage examples and documentation. |

---

[Back to N08 Web Security](N08-Web-Security) | [Back to Home](Home)
