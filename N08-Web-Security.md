
# N08 – Web Security

**Course:** T-401-ICYB – Introduction to Cyber Security  
**Lecture:** Lecture 08 – Web Security  
**Topic:** Web Application Security

## Short summary

This lecture introduces web application security and common vulnerabilities affecting websites, APIs and authentication systems.

The main topics include input validation, access control, authentication, session management, injection vulnerabilities and secure application development.

In Lab 8 – The Glass House, these concepts were applied by investigating an intentionally vulnerable web application in an authorized university environment.

The lab demonstrated how individual vulnerabilities can be combined into an attack chain and how appropriate defensive measures can prevent them.

## Terminology/Concepts

For definitions and examples, see the [Web Security Terminology Glossary](Terminology-Glossary#web-security).

| Term | Short explanation |
|---|---|
| [HTTP](Terminology-Glossary#http) | Protocol used for communication between web clients and servers. |
| [HTTPS](Terminology-Glossary#https) | HTTP communication protected by TLS. |
| [API](Terminology-Glossary#api) | Interface allowing applications to communicate. |
| [SQL Injection](Terminology-Glossary#sql-injection) | Untrusted input changes the meaning of a database query. |
| [XSS](Terminology-Glossary#xss) | Unintended scripts execute in a user's browser. |
| [IDOR](Terminology-Glossary#idor) | Unauthorized access to objects through user-controlled identifiers. |
| [BOLA](Terminology-Glossary#bola) | Missing object-level authorization in an API. |
| [CSRF](Terminology-Glossary#csrf) | A browser performs an unwanted authenticated request. |
| [SSRF](Terminology-Glossary#ssrf) | A server makes an unintended request. |
| [JWT](Terminology-Glossary#jwt) | Compact format for representing claims. |
| [CSP](Terminology-Glossary#csp) | Browser policy restricting permitted content. |
| [LFI](Terminology-Glossary#lfi) | Unintended inclusion of local files. |
| [RCE](Terminology-Glossary#rce) | Unauthorized code execution on a remote system. |
| [MFA](Terminology-Glossary#mfa) | Authentication using multiple independent factor types. |
| [OAuth 2.0](Terminology-Glossary#oauth-20) | Framework for delegated authorization. |
| [OIDC](Terminology-Glossary#oidc) | Identity layer built on OAuth 2.0. |
| [OWASP](Terminology-Glossary#owasp) | Organization providing application security guidance. |

## How web applications work

Web applications normally consist of a client, a web server, application logic and a database.

The client sends requests to the server. The server processes those requests, checks permissions and returns a response.

### Basic web application architecture

```text
Browser / Client
       |
       | HTTP / HTTPS
       v
   Web Server
       |
       v
 Application Logic
       |
       v
    Database
```

Every component represents a potential attack surface.

Security checks must be performed on the server because client-side restrictions can be modified or bypassed by users.

### HTTP methods

| Method | Purpose |
|---|---|
| GET | Retrieves a resource. |
| POST | Submits data for processing. |
| PUT | Creates or replaces a resource at a specified location. |
| PATCH | Partially modifies a resource. |
| DELETE | Requests removal of a resource. |
| HEAD | Retrieves response headers without the response body. |

Source: [RFC 9110 – HTTP Semantics](L08-Web-Security#rfc-9110).

### HTTP status codes

| Status code | Meaning |
|---|---|
| 200 OK | Request succeeded. |
| 201 Created | A resource was created. |
| 301 Moved Permanently | Resource has permanently moved. |
| 302 Found | Temporary redirection. |
| 400 Bad Request | Request could not be processed as supplied. |
| 401 Unauthorized | Valid authentication credentials are required. |
| 403 Forbidden | Server refuses to authorize the request. |
| 404 Not Found | Requested resource could not be found. |
| 429 Too Many Requests | Request rate limit exceeded. |
| 500 Internal Server Error | Unexpected server-side error. |

HTTP response codes help identify application behavior, but a successful response does not prove that an application is secure.

## Authentication and authorization

Authentication and authorization are separate security mechanisms.

| Mechanism | Purpose | Example |
|---|---|---|
| Authentication | Verifies identity. | Logging in using a password. |
| Authorization | Determines permitted actions. | Checking whether a user may access a record. |
| Session management | Maintains application state between requests. | Recognizing a logged-in user through a session cookie. |

An authenticated user should not automatically have access to every application resource.

Authorization must be checked for each protected action and requested object.

Sources:

- [OWASP Authentication](L08-Web-Security#authentication)
- [OWASP Authorization](L08-Web-Security#authorization)
- [OWASP Session Management](L08-Web-Security#session-management)

### Cookies and sessions

HTTP is a stateless protocol. Applications commonly use cookies and session identifiers to associate multiple requests with the same user.

| Cookie attribute | Purpose |
|---|---|
| [HttpOnly](Terminology-Glossary#httponly) | Prevents direct JavaScript access to the cookie. |
| [Secure](Terminology-Glossary#secure-cookie) | Restricts cookie transmission to secure connections. |
| [SameSite](Terminology-Glossary#samesite) | Restricts cookie transmission in certain cross-site contexts. |

These attributes reduce security risks but do not replace proper authentication and authorization.

Source: [MDN HTTP Cookies](L08-Web-Security#cookies).

### Token-based authentication

Applications may use signed tokens to represent identity and authorization information.

A [JWT](Terminology-Glossary#jwt) is a common token format.

Signing provides integrity and authenticity when the signing mechanism and keys are properly protected. Signing does not automatically encrypt the token contents.

Exposed signing secrets can compromise the entire authentication mechanism.

Sources:

- [RFC 7519 – JSON Web Token](L08-Web-Security#rfc-7519)
- [RFC 2104 – HMAC](L08-Web-Security#rfc-2104)

### Modern authentication mechanisms

| Mechanism | Purpose |
|---|---|
| [MFA](Terminology-Glossary#mfa) | Requires multiple independent authentication factor types. |
| [OAuth 2.0](Terminology-Glossary#oauth-20) | Allows delegated authorization. |
| [OIDC](Terminology-Glossary#oidc) | Adds authentication and identity information to OAuth 2.0. |
| [PKCE](Terminology-Glossary#pkce) | Protects OAuth authorization code redemption. |
| [SSO](Terminology-Glossary#sso) | Allows authentication through a shared identity system. |
| [WebAuthn](Terminology-Glossary#webauthn) | Supports public-key authentication. |
| [Passkeys](Terminology-Glossary#passkeys) | Provide authentication using public-key credentials. |

## Common web vulnerabilities

| Vulnerability | Explanation | Defensive measure |
|---|---|---|
| [Information Disclosure](Terminology-Glossary#information-disclosure) | Sensitive information is unintentionally exposed. | Remove secrets and restrict diagnostic information. |
| [IDOR](Terminology-Glossary#idor) | Object identifiers are accepted without appropriate authorization. | Verify ownership and permissions on the server. |
| [SQL Injection](Terminology-Glossary#sql-injection) | User input changes database query logic. | Use parameterized queries. |
| [Reflected XSS](Terminology-Glossary#reflected-xss) | Unsafe input is immediately returned in a response. | Apply context-appropriate output encoding. |
| [Stored XSS](Terminology-Glossary#stored-xss) | Unsafe content is stored and displayed later. | Safely encode or sanitize displayed content. |
| [DOM XSS](Terminology-Glossary#dom-xss) | Client-side code processes untrusted data unsafely. | Use safe DOM APIs. |
| [Attribute Injection](Terminology-Glossary#attribute-injection) | Untrusted input changes HTML attribute structure. | Use appropriate attribute encoding and safe APIs. |
| [Path Traversal](Terminology-Glossary#path-traversal) | File access escapes an intended directory. | Restrict file access to approved resources. |
| [Mass Assignment](Terminology-Glossary#mass-assignment) | Users can modify fields they should not control. | Allowlist permitted fields. |
| [Token Forgery](Terminology-Glossary#token-forgery) | An unauthorized token is accepted as authentic. | Protect signing keys and validate tokens. |
| [CSRF](Terminology-Glossary#csrf) | A browser performs an unwanted authenticated request. | Use CSRF tokens and appropriate cookie policies. |
| [SSRF](Terminology-Glossary#ssrf) | A server contacts an unintended resource. | Restrict outbound requests and validate destinations. |
| [Insecure Deserialization](Terminology-Glossary#insecure-deserialization) | Untrusted serialized objects are processed unsafely. | Avoid unsafe deserialization of untrusted data. |
| [LFI](Terminology-Glossary#lfi) | An application includes unintended local files. | Use fixed or allowlisted file references. |

Sources:

- [OWASP Top 10](L08-Web-Security#owasp-top-10)
- [OWASP Cheat Sheet Series](L08-Web-Security#owasp-cheat-sheet-series)
- [PortSwigger Web Security Academy](L08-Web-Security#portswigger)

## SQL injection

SQL injection occurs when untrusted input is interpreted as part of a database query rather than ordinary data.

The vulnerability may allow unauthorized reading or modification of database records.

### Defensive example

Parameterized queries separate SQL instructions from user-controlled values.

```python
cursor.execute(
    "SELECT name FROM users WHERE id = ?",
    (user_id,)
)
```

The database treats the supplied parameter as data rather than SQL instructions.

Additional protection includes least privilege, appropriate input validation and safe error handling.

Source: [OWASP SQL Injection Prevention](L08-Web-Security#sql-injection-prevention).

## Cross-site scripting

Cross-site scripting occurs when an application allows unintended scripts to execute in a user's browser.

| Type | Explanation |
|---|---|
| Reflected XSS | Unsafe input is returned immediately. |
| Stored XSS | Unsafe input is stored and displayed later. |
| DOM XSS | Unsafe client-side processing introduces executable content. |

### Defensive example

When displaying plain text in JavaScript, use safe DOM APIs.

```javascript
element.textContent = userInput;
```

This displays the input as text instead of interpreting it as HTML.

A Content Security Policy provides additional protection but should not replace secure coding.

Sources:

- [OWASP XSS Prevention](L08-Web-Security#xss-prevention)
- [MDN Content Security Policy](L08-Web-Security#csp)

## Password storage

Passwords should not be stored in plaintext.

Secure password storage requires a dedicated password-hashing algorithm, unique salts and appropriate computational work factors.

| Mechanism | Purpose |
|---|---|
| Salt | Makes identical passwords produce different stored hashes. |
| Argon2id | Memory-hard password-hashing algorithm. |
| scrypt | Password-based key derivation function with memory cost. |
| bcrypt | Password-hashing algorithm with configurable computational cost. |
| Work factor | Increases the computational effort required for password guessing. |

Base64 encoding is not encryption or password protection.

Source: [OWASP Password Storage](L08-Web-Security#password-storage).

## Tools

| Tool | Purpose |
|---|---|
| [Browser Developer Tools](C08-Web-Security#browser-developer-tools) | Inspect HTML, JavaScript and HTTP requests. |
| [curl](C08-Web-Security#curl) | Send HTTP requests and inspect responses. |
| [Burp Suite](C08-Web-Security#burp-suite) | Inspect and replay authorized web requests. |
| [OWASP ZAP](C08-Web-Security#owasp-zap) | Assess web application security. |
| [SSH](C08-Web-Security#ssh) | Establish encrypted connections and tunnels. |
| [PowerShell](C08-Web-Security#powershell) | Run commands and process information. |
| [Get-Content](C08-Web-Security#get-content) | Read local files. |
| [grep](C08-Web-Security#grep) | Search text and application responses. |
| [Base64 decoding](C08-Web-Security#base64-decoding) | Examine encoded data. |
| [HMAC-SHA256](C08-Web-Security#hmac-sha256) | Understand message authentication and integrity. |
| [Gobuster](C08-Web-Security#gobuster) | Discover web resources in authorized environments. |
| [Nikto](C08-Web-Security#nikto) | Assess web server security. |
| [SQLMap](C08-Web-Security#sqlmap) | Assess SQL injection vulnerabilities in authorized environments. |

See [C08 Web Security](C08-Web-Security) for usage examples, operating systems and documentation.

## Lab 8 – The Glass House

**Topic:** Web Exploitation  
**Documented individual result:** Six flags found.

> **Privacy note:** All private IP addresses, usernames, credentials, authentication tokens, signing secrets, passwords, password hashes, flag values and lab-specific exploit payloads have been omitted.

### Overview

The purpose of this lab was to investigate an intentionally vulnerable web application in an authorized university environment.

The application contained ten standalone vulnerabilities and a five-step attack chain.

The objective was to understand how weaknesses in input validation, authentication, authorization and secret management can compromise an application.

### Rules of engagement

- Testing was restricted to the assigned application.
- Access was established through an authorized SSH tunnel.
- The jump host and university infrastructure were outside the attack scope.
- Other students' sessions were outside the attack scope.
- Requests were performed carefully to avoid unnecessary disruption.
- Sensitive findings were kept separate from the public knowledge base.

### Lab architecture

```text
Student Computer
       |
       | Authorized SSH Tunnel
       v
    Jump Host
       |
       v
Assigned Web Application
       |
       v
 Application Services
```

### Practical methodology

The investigation began by establishing an SSH tunnel and opening the application in a browser.

Browser Developer Tools and curl were used to inspect application responses, HTML and JavaScript.

The investigation identified exposed information and weaknesses in the application's authentication mechanism.

Several vulnerabilities were connected through the application's internal attack chain.

### Findings

| Challenge | Vulnerability | Finding | Result |
|---|---|---|---|
| 01 | [Information Disclosure](Terminology-Glossary#information-disclosure) | Sensitive information was exposed in HTML comments. | Flag found |
| 02 | [robots.txt](Terminology-Glossary#robots-txt) | Crawler instructions revealed additional application paths. | Flag found |
| 11 | [Client-Side Secret Exposure](Terminology-Glossary#client-side-secret-exposure) | Public JavaScript contained sensitive authentication information. | Flag found |
| 12 | [Token Forgery](Terminology-Glossary#token-forgery) | An exposed signing secret compromised authentication. | Flag found |
| 13 | [SQL Injection](Terminology-Glossary#sql-injection) | Unsafe database queries exposed unintended information. | Flag found |
| 14 | [Weak Password Hashing](Terminology-Glossary#password-hashing) | Insufficient password protection compromised an account. | Flag found |
| 15 | [Local File Inclusion](Terminology-Glossary#lfi) | The final challenge involved unintended local file access. | Not documented as completed |

### Challenge 01 – Information disclosure

Inspection of the HTML source revealed information that was not visible in the rendered page.

This demonstrated that information hidden from the normal user interface is not necessarily protected.

**Defensive measures:**

- Remove sensitive information from HTML comments.
- Keep credentials and secrets on the server.
- Review application content before deployment.

### Challenge 02 – Exposed paths

The robots.txt file revealed additional application paths.

The purpose of robots.txt is to provide instructions to web crawlers. It does not prevent users from accessing listed resources.

**Defensive measures:**

- Require authentication for restricted resources.
- Verify authorization on the server.
- Do not rely on hidden URLs for protection.

### Challenge 11 – Client-side secret exposure

Inspection of publicly accessible JavaScript revealed sensitive information about the authentication mechanism.

The signing secret was encoded rather than securely protected.

**Defensive measures:**

- Store signing secrets exclusively on the server.
- Rotate exposed keys.
- Never treat encoding as encryption.

### Challenge 12 – Forged authentication token

The exposed signing secret compromised the integrity of the authentication mechanism.

The application accepted an unauthorized authentication cookie.

This demonstrated that cryptographic protection depends on secure key management and correct implementation.

**Defensive measures:**

- Protect signing secrets.
- Rotate compromised keys.
- Validate authentication tokens.
- Perform independent authorization checks.

### Challenge 13 – SQL injection

The internal search functionality handled user-controlled input unsafely.

Database errors revealed information about query construction.

Authorized testing demonstrated that unintended database information could be returned.

**Defensive measures:**

- Use parameterized queries.
- Restrict database account permissions.
- Avoid exposing detailed database errors.

### Challenge 14 – Weak password hashing

The investigation identified weaknesses in the protection of stored account credentials.

Insufficient password protection allowed an account to be compromised.

**Defensive measures:**

- Use Argon2id, scrypt or another appropriate password-hashing algorithm.
- Use unique salts.
- Configure appropriate computational work factors.
- Implement multi-factor authentication where appropriate.

### Other vulnerabilities introduced in the lab

The lab instructions also introduced the following vulnerabilities. Their inclusion does not claim that they were completed during the individual investigation.

| Vulnerability | Security lesson |
|---|---|
| IDOR | Verify permissions for every requested object. |
| Reflected XSS | Safely encode displayed user input. |
| Stored XSS | Prevent stored content from becoming executable code. |
| Path Traversal | Restrict access to approved files and directories. |
| Mass Assignment | Accept only fields that users may modify. |
| Debug Information Leakage | Restrict diagnostic information. |
| Local File Inclusion | Prevent unintended inclusion of local files. |

### Attack chain

```text
Client-Side Secret Exposure
             |
             v
Compromised Authentication
             |
             v
       SQL Injection
             |
             v
 Weak Credential Protection
             |
             v
Potential Unauthorized File Access
```

The first four stages were completed in the documented individual investigation.

The final stage was not documented as completed.

Defense in depth is important because preventing any one of these stages could interrupt the attack chain.

### Troubleshooting

A connection attempt from Windows Subsystem for Linux failed because the application was not reachable through that environment's localhost connection.

Switching to Windows PowerShell and using curl.exe allowed the application to be reached through the established tunnel.

This demonstrated that Windows and WSL may have different networking environments.

HTTP response codes were also used to understand application behavior and distinguish authentication failures from unavailable resources.

### Results

| Category | Flags found | Potential points |
|---|---:|---:|
| Standalone challenges | 2 | 10 |
| Attack chain | 4 | 60 |
| Total documented individual work | 6 | 70 |

The lab offered 125 possible points, with 100 points representing a full grade.

These results describe the documented individual investigation, not the final group submission or confirmed grade.

### Lessons learned

- Information hidden in HTML and JavaScript is still accessible.
- Encoding is not encryption.
- Hidden URLs do not provide access control.
- Exposed signing secrets compromise authentication.
- Unsafe SQL queries can expose sensitive information.
- Password hashing requires suitable algorithms and unique salts.
- Multiple vulnerabilities can form a serious attack chain.
- Defense in depth can interrupt an attack chain.
- Testing must remain within the authorized scope.

## Connections to earlier lectures

| Lecture | Connection |
|---|---|
| [N01 – Introduction](N01-Introduction) | CIA triad, security principles and attack surfaces. |
| [N03 – CLI](N03-CLI) | Command-line tools and information processing. |
| [N04 – Operating Systems](N04-OS) | Permissions, access control and isolation. |
| [N05 – Cryptography](N05-Cryptography) | Hashing, encryption, HMAC and key management. |
| [N06 – OSINT](N06-OSINT) | Discovering unintentionally exposed information. |
| [N07 – Networks](N07-Networks) | HTTP, HTTPS, TLS and SSH tunnels. |

## Further research

### 1. What is CSRF and how can it be prevented?

Cross-Site Request Forgery causes a user's browser to perform an unwanted authenticated request.

The browser may automatically include existing authentication cookies.

Applications can reduce this risk by using unpredictable CSRF tokens, appropriate SameSite cookie settings and origin validation.

Sensitive actions may also require additional confirmation.

Source: [OWASP CSRF Prevention](L08-Web-Security#csrf-prevention).

### 2. What is SSRF and why is it dangerous?

Server-Side Request Forgery occurs when untrusted input influences requests made by a server.

The server may have access to internal resources that are unavailable to ordinary external users.

Applications should restrict permitted destinations, validate requests and enforce network-level outbound access controls.

Source: [OWASP SSRF Prevention](L08-Web-Security#ssrf-prevention).

### 3. Why is insecure deserialization dangerous?

Serialization converts application objects into a format suitable for storage or transmission.

Deserialization reconstructs objects from that representation.

Unsafe deserialization of untrusted data may cause unexpected application behavior, unauthorized modification or code execution.

Applications should avoid unsafe object deserialization, use restricted data formats and validate incoming data.

Source: [OWASP Deserialization Prevention](L08-Web-Security#deserialization-prevention).

### 4. Why does HTTPS not prevent SQL injection or XSS?

HTTPS protects communication between the browser and server.

It does not correct vulnerabilities in application logic.

A website using HTTPS can still contain unsafe database queries, missing authorization checks or unsafe handling of user input.

Transport security and application security are separate requirements.

Sources:

- [RFC 9110](L08-Web-Security#rfc-9110)
- [OWASP Top 10](L08-Web-Security#owasp-top-10)

### 5. What is the difference between authentication and authorization?

Authentication verifies identity.

Authorization determines which resources and actions an authenticated user may access.

An application can correctly authenticate a user while still containing broken access control vulnerabilities.

Source: [OWASP Authorization](L08-Web-Security#authorization).

### 6. Why is Base64 unsuitable for protecting secrets?

Base64 changes the representation of data.

It does not require a secret key and can be reversed easily.

Sensitive credentials must be protected through appropriate encryption, access controls and secret management.

Source: [GNU Base64 Documentation](L08-Web-Security#base64).

### 7. Why are parameterized queries effective against SQL injection?

Parameterized queries separate database instructions from user-controlled values.

The database processes supplied values as data rather than interpreting them as additional SQL instructions.

This prevents untrusted input from changing the intended query structure.

Source: [OWASP SQL Injection Prevention](L08-Web-Security#sql-injection-prevention).

### 8. Why are salts important in password storage?

A unique salt ensures that identical passwords do not normally produce identical stored hashes.

Salts also reduce the usefulness of precomputed password-hash tables.

However, salts do not replace strong passwords or computationally expensive password-hashing algorithms.

Source: [OWASP Password Storage](L08-Web-Security#password-storage).

## Key takeaways

- Never trust client-controlled input.
- Authentication and authorization are different mechanisms.
- Access control must be enforced on the server.
- HTTPS protects communication, not application logic.
- Parameterized queries help prevent SQL injection.
- Context-appropriate output encoding helps prevent XSS.
- Cookie security attributes reduce session-related risks.
- Secrets must not be distributed to clients.
- Passwords require secure password-hashing algorithms.
- Defense in depth reduces the impact of individual vulnerabilities.
- Security testing requires explicit authorization.

## Questions for discussion

- Why is client-side validation insufficient as a security control?
- How can several minor vulnerabilities combine into a serious compromise?
- Why should applications avoid exposing detailed error messages?
- What are the advantages and limitations of token-based authentication?
- How can organizations protect signing secrets?
- Why should authorization be checked for every requested object?
- How can secure coding reduce the need for reactive security fixes?

## References

The notes are based on Lecture 08 – Web Security, Lab 8 – The Glass House and the public technical references listed below.

| Resource | Relevance |
|---|---|
| [OWASP Top 10](L08-Web-Security#owasp-top-10) | Common web application security risks. |
| [OWASP Cheat Sheet Series](L08-Web-Security#owasp-cheat-sheet-series) | Secure coding and defensive measures. |
| [OWASP Web Security Testing Guide](L08-Web-Security#owasp-wstg) | Authorized application security testing. |
| [OWASP API Security](L08-Web-Security#owasp-api-security) | API security and authorization. |
| [PortSwigger Web Security Academy](L08-Web-Security#portswigger) | Educational web security resources. |
| [RFC 9110](L08-Web-Security#rfc-9110) | HTTP semantics. |
| [RFC 7519](L08-Web-Security#rfc-7519) | JSON Web Tokens. |
| [RFC 9309](L08-Web-Security#rfc-9309) | Robots Exclusion Protocol. |

See [L08 Web Security](L08-Web-Security) for the complete resource library.

## Related pages

| Page | Description |
|---|---|
| [Terminology Glossary – Web Security](Terminology-Glossary#web-security) | Definitions and related concepts. |
| [C08 Web Security](C08-Web-Security) | Tools, commands and documentation. |
| [L08 Web Security](L08-Web-Security) | Online resources and further reading. |
| [N07 Networks](N07-Networks) | Previous lecture. |
| [N09 AI Security](N09-AI-Security) | Next lecture. |

---

[Back to Home](Home)
