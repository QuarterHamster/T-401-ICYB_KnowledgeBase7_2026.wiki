
# C08 – Web Security

**Related lecture:** [N08 – Web Security](N08-Web-Security)

## Web Security

This section contains tools and commands used to inspect web applications, examine HTTP communication, investigate vulnerabilities and improve application security.

All examples use public information, generic placeholders or authorized demonstration environments.

## HTTP inspection and web development

| Command / Tool | Purpose | Basic Syntax / Usage Example | Flags / Options | Operating System(s) | Documentation |
|---|---|---|---|---|---|
| <a name="browser-developer-tools"></a>**Browser Developer Tools** | Inspects HTML, JavaScript, network requests and browser storage. | Open Developer Tools using `F12` or the browser menu. | Elements, Network, Sources, Console, Storage | Windows, Linux, macOS | [Chrome DevTools](https://developer.chrome.com/docs/devtools/) |
| <a name="curl"></a>**curl** | Sends HTTP requests and examines responses. | `curl -i https://example.com` | `-i` includes response headers; `-I` requests headers; `-L` follows redirects; `-o` saves output; `-s` silent mode; `-f` fails on HTTP errors. | Windows, Linux, macOS | [curl Manual](https://curl.se/docs/manpage.html) |
| <a name="burp-suite"></a>**Burp Suite** | Intercepts and inspects HTTP traffic during authorized testing. | Inspect requests from a permitted test application using Proxy and HTTP History. | Proxy, Repeater, Decoder | Windows, Linux, macOS | [Burp Suite Documentation](https://portswigger.net/burp/documentation) |
| <a name="owasp-zap"></a>**OWASP ZAP** | Supports authorized web application security assessment. | Open ZAP and explore a permitted demonstration application. | Manual Explore, History, Passive Scan | Windows, Linux, macOS | [ZAP Documentation](https://www.zaproxy.org/docs/) |

## Secure connectivity

| Command / Tool | Purpose | Basic Syntax / Usage Example | Flags / Options | Operating System(s) | Documentation |
|---|---|---|---|---|---|
| <a name="ssh"></a>**ssh** | Establishes encrypted remote connections and tunnels. | `ssh -N -L 8080:127.0.0.1:80 user@example.com` | `-N` does not execute a remote command; `-L` local port forwarding; `-i` identity file. | Windows, Linux, macOS | [OpenSSH Manual](https://man.openbsd.org/ssh) |

## Vulnerability scanning and assessment

| Command / Tool | Purpose | Basic Syntax / Usage Example | Flags / Options | Operating System(s) | Documentation |
|---|---|---|---|---|---|
| <a name="gobuster"></a>**Gobuster** | Discovers web directories and files in authorized environments. | `gobuster dir --help` | `dir` directory discovery; `-u` URL; `-w` wordlist. | Windows, Linux, macOS | [Gobuster Documentation](https://github.com/OJ/gobuster) |
| <a name="dirb"></a>**Dirb** | Discovers web content using wordlists. | `man dirb` | Wordlist selection and content discovery options. | Linux, Windows through WSL | [Kali Dirb Documentation](https://www.kali.org/tools/dirb/) |
| <a name="nikto"></a>**Nikto** | Checks web servers for known security issues and misconfigurations. | `nikto -Help` | `-h` target host; `-Help` usage information. | Linux, macOS, Windows with Perl | [Nikto Documentation](https://github.com/sullo/nikto) |
| <a name="sqlmap"></a>**SQLMap** | Supports authorized assessment of SQL injection vulnerabilities. | `sqlmap --help` | `--help` usage information; `--version` version information. | Windows, Linux, macOS | [SQLMap Documentation](https://github.com/sqlmapproject/sqlmap/wiki) |
| <a name="nmap"></a>**Nmap** | Identifies network services and supports security assessment. | `nmap --help` | `-sV` service version detection; `-p` port selection. | Windows, Linux, macOS | [Nmap Documentation](https://nmap.org/book/man.html) |

## File inspection and information processing

| Command / Tool | Purpose | Basic Syntax / Usage Example | Flags / Options | Operating System(s) | Documentation |
|---|---|---|---|---|---|
| <a name="powershell"></a>**PowerShell** | Provides command-line administration, scripting and data processing. | `Get-Help Get-Content` | `Get-Help` displays command documentation. | Windows; modern PowerShell also supports Linux and macOS | [PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/) |
| <a name="get-content"></a>**Get-Content** | Reads the contents of a file. | `Get-Content .\example.js` | `-Raw` reads the file as one string; `-Tail` reads the last lines. | Windows, Linux, macOS with PowerShell | [Get-Content Documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-content) |
| <a name="grep"></a>**grep** | Searches text for matching patterns. | `grep -in "example" example.html` | `-i` case-insensitive; `-n` line numbers; `-E` extended regular expressions. | Linux, macOS, Windows through WSL | [GNU grep Documentation](https://www.gnu.org/software/grep/manual/grep.html) |
| <a name="base64-decoding"></a>**Base64 decoding** | Converts Base64-encoded data back to its original representation. | `echo SGVsbG8= > sample.b64` followed by `base64 -d sample.b64` on Linux. | `-d` decodes data on GNU systems. | Linux, Windows through WSL; macOS with platform-specific options | [GNU Base64 Documentation](https://www.gnu.org/software/coreutils/manual/html_node/base64-invocation.html) |

Base64 is an encoding mechanism, not encryption.

## Cryptographic mechanisms and secure coding

| Command / Tool | Purpose | Basic Syntax / Usage Example | Flags / Options | Operating System(s) | Documentation |
|---|---|---|---|---|---|
| <a name="hmac-sha256"></a>**HMAC-SHA256** | Provides message authentication and integrity using a shared secret. | Python: `hmac.new(b"demo-key", b"hello", "sha256").hexdigest()` after importing hmac. | Requires a key, message and hash algorithm. | Windows, Linux, macOS with Python | [Python HMAC Documentation](https://docs.python.org/3/library/hmac.html) |
| <a name="parameterized-queries"></a>**Parameterized SQL Queries** | Separates SQL instructions from untrusted input. | Python SQLite: `cursor.execute("SELECT name FROM users WHERE id = ?", (user_id,))` | Parameters are supplied separately from SQL instructions. | Windows, Linux, macOS with Python | [OWASP SQL Injection Prevention](L08-Web-Security#sql-injection-prevention) |
| <a name="password-hashing"></a>**Password Hashing** | Protects stored passwords against offline guessing. | Use a maintained Argon2id password-hashing library. | Unique salt, memory cost, time cost and parallelism. | Windows, Linux, macOS | [OWASP Password Storage](L08-Web-Security#password-storage) |
| <a name="safe-dom-apis"></a>**Safe DOM APIs** | Prevents plain text from being interpreted as HTML. | JavaScript: `element.textContent = userInput;` | Use context-appropriate safe APIs. | Modern web browsers | [OWASP XSS Prevention](L08-Web-Security#xss-prevention) |

## Detection and monitoring

| Command / Tool | Purpose | Basic Syntax / Usage Example | Flags / Options | Operating System(s) | Documentation |
|---|---|---|---|---|---|
| <a name="wireshark"></a>**Wireshark** | Captures and examines network traffic. | Open an authorized packet capture and apply the display filter `http`. | Display filters, protocol inspection, packet analysis. | Windows, Linux, macOS | [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) |
| <a name="tail"></a>**tail** | Displays the end of a file or follows new log entries. | `tail -f example.log` | `-f` follows new entries; `-n` selects number of lines. | Linux, macOS, Windows through WSL | [GNU tail Documentation](https://www.gnu.org/software/coreutils/manual/html_node/tail-invocation.html) |

## Lab 8 – The Glass House

The following tools and mechanisms were documented in the individual practical investigation:

- [Browser Developer Tools](#browser-developer-tools) – Inspecting HTML and JavaScript.
- [curl](#curl) – Examining HTTP requests and responses.
- [SSH](#ssh) – Establishing an authorized tunnel.
- [PowerShell](#powershell) – Running commands and processing application data.
- [Get-Content](#get-content) – Reading downloaded JavaScript files.
- [grep](#grep) – Searching application responses.
- [Base64 decoding](#base64-decoding) – Examining encoded information.
- [HMAC-SHA256](#hmac-sha256) – Understanding signed authentication mechanisms.

The remaining tools are included as additional educational resources. Their inclusion does not claim that they were used during the individual lab investigation.

## Responsible use

Web security tools must only be used against systems where explicit authorization has been granted.

All private addresses, usernames, credentials, authentication tokens, signing secrets, flags and lab-specific exploit payloads have been omitted.

## Course sources

- [Lecture 08 – Web Security](N08-Web-Security)
- [Lab 8 – The Glass House](N08-Web-Security#lab-8--the-glass-house)
- [Terminology Glossary – Web Security](Terminology-Glossary#web-security)
- [L08 Web Security – Online Resources](L08-Web-Security)

The tools and commands are based on course material, Lab 8 and the public documentation referenced in the tables.

---

[Back to N08 Web Security](N08-Web-Security) | [Back to Home](Home)
