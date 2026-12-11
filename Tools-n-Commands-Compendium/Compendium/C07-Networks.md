# C07 – Networks

**Related lecture:** [N07 Networks](N07-Networks)

## Networks

**Description:** Network tools and commands are used to investigate network connectivity, identify active devices, examine network services, analyse traffic and troubleshoot communication problems.

The following tools were introduced during Lecture 7 or used during Lab 7 – Network Scanning.

All command examples use placeholders or public documentation examples. Network scanning and service enumeration should only be performed within an authorized environment.

## Connectivity and Routing

| Command / Tool | Purpose | Basic Syntax / Usage Example | Flags / Options | Operating System(s) | Documentation |
|---|---|---|---|---|---|
| <a name="ping"></a>`ping` | Tests network connectivity and measures round-trip time. | `ping example.com` | `-c` specifies the number of requests on Linux/macOS; `-n` on Windows. | Linux, macOS, Windows | [Linux ping](https://man7.org/linux/man-pages/man8/ping.8.html), [Windows ping](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ping) |
| <a name="traceroute"></a>`traceroute` | Displays the network path towards a destination. | `traceroute example.com` | `-n` disables hostname resolution; `-m` specifies the maximum number of hops. | Linux, macOS | [Traceroute Documentation](https://man7.org/linux/man-pages/man8/traceroute.8.html) |
| <a name="tracert"></a>`tracert` | Windows equivalent of traceroute. | `tracert example.com` | `-d` disables hostname resolution; `-h` specifies the maximum number of hops. | Windows | [Microsoft Documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/tracert) |

## Network Interfaces and Connections

| Command / Tool | Purpose | Basic Syntax / Usage Example | Flags / Options | Operating System(s) | Documentation |
|---|---|---|---|---|---|
| <a name="ip-addr"></a>`ip addr` | Displays network interfaces, IP addresses and subnet information. | `ip addr show` | `-4` displays IPv4 information; `-6` displays IPv6 information. | Linux | [ip-address Documentation](https://man7.org/linux/man-pages/man8/ip-address.8.html) |
| <a name="ip-route"></a>`ip route` | Displays the routing table and default gateway. | `ip route show` | `show` displays routes; `get` looks up a destination route. | Linux | [ip-route Documentation](https://man7.org/linux/man-pages/man8/ip-route.8.html) |
| <a name="ip-neigh"></a>`ip neigh` | Displays the network neighbour table, including ARP information. | `ip neigh show` | `show` displays neighbour entries. | Linux | [ip-neighbour Documentation](https://man7.org/linux/man-pages/man8/ip-neighbour.8.html) |
| <a name="ss"></a>`ss` | Displays socket statistics and listening network ports. | `ss -tunlp` | `-t` TCP; `-u` UDP; `-n` numeric addresses; `-l` listening sockets; `-p` processes. | Linux | [ss Documentation](https://man7.org/linux/man-pages/man8/ss.8.html) |
| <a name="get-netipaddress"></a>`Get-NetIPAddress` | Displays IP address configuration. | `Get-NetIPAddress -AddressFamily IPv4` | `-AddressFamily` filters by IPv4 or IPv6. | Windows PowerShell | [Microsoft Documentation](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netipaddress) |
| <a name="get-netroute"></a>`Get-NetRoute` | Displays the Windows routing table. | `Get-NetRoute -AddressFamily IPv4` | `-AddressFamily` filters by address family. | Windows PowerShell | [Microsoft Documentation](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netroute) |
| <a name="get-netneighbor"></a>`Get-NetNeighbor` | Displays the Windows network neighbour cache. | `Get-NetNeighbor` | `-AddressFamily` filters by address family. | Windows PowerShell | [Microsoft Documentation](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netneighbor) |

## DNS and Name Resolution

| Command / Tool | Purpose | Basic Syntax / Usage Example | Flags / Options | Operating System(s) | Documentation |
|---|---|---|---|---|---|
| <a name="dig"></a>`dig` | Performs detailed DNS queries and displays DNS records. | `dig example.com` | `MX` requests mail exchange records; `+short` displays a shortened answer; `@SERVER` selects a DNS resolver. | Linux, macOS, Windows with BIND tools or WSL | [BIND Documentation](https://bind9.readthedocs.io/en/latest/manpages.html) |
| <a name="nslookup"></a>`nslookup` | Queries DNS servers to resolve domain names and other DNS records. | `nslookup example.com` | `-type=MX` requests mail exchange records; `-type=TXT` requests text records. | Linux, macOS, Windows | [Microsoft Documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup) |

## Network Scanning and Assessment

| Command / Tool | Purpose | Basic Syntax / Usage Example | Flags / Options | Operating System(s) | Documentation |
|---|---|---|---|---|---|
| <a name="nmap"></a>`nmap` | Discovers active hosts, open ports and network service versions. | `nmap -sn <AUTHORIZED_NETWORK>` | `-sn` host discovery without port scanning; `-sV` service version detection; `-p` selected ports; `-p-` all ports from 1 to 65535. | Linux, macOS, Windows | [Nmap Documentation](https://nmap.org/book/man.html) |
| <a name="gobuster"></a>`gobuster` | Discovers web directories, files and other resources during authorized security assessments. | `gobuster dir -u <URL> -w <WORDLIST>` | `dir` directory enumeration mode; `-u` target URL; `-w` wordlist; `-x` file extensions; `-t` threads. | Linux, macOS, Windows | [Gobuster Documentation](https://github.com/OJ/gobuster) |

## Packet Capture and Monitoring

| Command / Tool | Purpose | Basic Syntax / Usage Example | Flags / Options | Operating System(s) | Documentation |
|---|---|---|---|---|---|
| <a name="wireshark"></a>Wireshark | Graphical tool for capturing and analysing network packets. | Open a permitted capture file and apply the display filter `dns`. | `dns` displays DNS packets; `tcp` displays TCP packets; `udp` displays UDP packets. | Linux, macOS, Windows | [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) |
| <a name="tcpdump"></a>`tcpdump` | Command-line tool for capturing and analysing network traffic. | `tcpdump -r <CAPTURE_FILE>` | `-i` selects an interface; `-n` disables address resolution; `-w` writes a capture; `-r` reads a capture. | Linux, macOS, Unix-like systems | [tcpdump Documentation](https://www.tcpdump.org/manpages/tcpdump.1.html) |
| <a name="tshark"></a>`tshark` | Command-line version of Wireshark used for packet analysis. | `tshark -r <CAPTURE_FILE> -Y dns` | `-i` selects an interface; `-r` reads a capture; `-Y` applies a display filter. | Linux, macOS, Windows | [TShark Documentation](https://www.wireshark.org/docs/man-pages/tshark.html) |

## Service Interaction and Remote Access

| Command / Tool | Purpose | Basic Syntax / Usage Example | Flags / Options | Operating System(s) | Documentation |
|---|---|---|---|---|---|
| <a name="curl"></a>`curl` | Sends requests to network services, including HTTP and HTTPS servers. | `curl -I https://example.com` | `-I` requests HTTP headers; `-i` includes response headers; `-v` verbose output; `-L` follows redirects; `-o` saves output to a file. | Linux, macOS, Windows | [curl Documentation](https://curl.se/docs/manpage.html) |
| <a name="ftp"></a>`ftp` | Connects to FTP servers and transfers files. Traditional FTP does not encrypt communication. | `ftp <AUTHORIZED_HOST>` | `ls` lists files; `pwd` displays the current directory; `cd` changes directory; `get` downloads a file; `bye` disconnects. | Linux, macOS with installed client, Windows | [Microsoft FTP Documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ftp) |
| <a name="smbclient"></a>`smbclient` | Connects to SMB servers and accesses shared network resources. | `smbclient -L <AUTHORIZED_HOST> -U <USERNAME>` | `-L` lists shares; `-U` specifies a username; `-N` disables the password prompt. | Linux, macOS with Samba, Windows through WSL | [Samba Documentation](https://www.samba.org/samba/docs/current/man-html/smbclient.1.html) |
| <a name="telnet"></a>`telnet` | Connects to text-based network services. Telnet does not encrypt communication. | `telnet <AUTHORIZED_HOST> <PORT>` | Host specifies the destination; port specifies the service; `quit` closes the client. | Linux, macOS, Windows with Telnet client installed | [Microsoft Telnet Documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/telnet) |
| <a name="nc"></a>`nc` (Netcat) | Establishes TCP or UDP connections and assists with network troubleshooting. | `nc -v <AUTHORIZED_HOST> <PORT>` | `-v` verbose output; `-u` UDP mode. Available options vary by implementation. | Linux, macOS, Windows with compatible client | [OpenBSD Netcat Documentation](https://man.openbsd.org/nc.1) |
| <a name="mosquitto_sub"></a>`mosquitto_sub` | Subscribes to MQTT topics and receives messages from an MQTT broker. | `mosquitto_sub -h <BROKER> -t <TOPIC>` | `-h` broker hostname; `-p` port; `-t` topic; `-v` displays the topic and message. | Linux, macOS, Windows | [Mosquitto Documentation](https://mosquitto.org/man/mosquitto_sub-1.html) |
| <a name="ssh"></a>`ssh` | Establishes an encrypted remote connection to another machine. | `ssh <USERNAME>@<HOST>` | `-p` specifies the port; `-i` specifies an identity file; `-v` enables verbose output. | Linux, macOS, Windows | [OpenSSH Documentation](https://man.openbsd.org/ssh.1) |

## File Inspection and Information Processing

| Command / Tool | Purpose | Basic Syntax / Usage Example | Flags / Options | Operating System(s) | Documentation |
|---|---|---|---|---|---|
| <a name="grep"></a>`grep` | Searches text and files for matching patterns. | `grep "pattern" <FILE>` | `-i` case-insensitive search; `-r` recursive search; `-n` line numbers; `-v` inverted match; `-c` counts matching lines. | Linux, macOS, Windows through WSL | [GNU grep Documentation](https://www.gnu.org/software/grep/manual/grep.html) |
| <a name="ls"></a>`ls` | Lists files and directories. | `ls -la` | `-l` detailed listing; `-a` includes hidden files; `-h` human-readable sizes; `-t` sorts by modification time. | Linux, macOS, Windows through WSL | [GNU ls Documentation](https://www.gnu.org/software/coreutils/manual/html_node/ls-invocation.html) |
| <a name="cat"></a>`cat` | Displays or combines the contents of text files. | `cat <FILE>` | `-n` displays line numbers; `-b` numbers non-empty lines. | Linux, macOS, Windows through WSL | [GNU cat Documentation](https://www.gnu.org/software/coreutils/manual/html_node/cat-invocation.html) |

## Lab 7 – Network Scanning

During Lab 7, several of the tools listed above were used to investigate an authorized internal network, identify active devices and examine available network services.

The main tools used during the lab were:

- [`ssh`](#ssh) – Establishing secure remote access.
- [`nmap`](#nmap) – Network discovery and service identification.
- [`curl`](#curl) – Examining HTTP services.
- [`gobuster`](#gobuster) – Web resource enumeration.
- [`ftp`](#ftp) – Examining FTP services.
- [`smbclient`](#smbclient) – Examining SMB services.
- [`mosquitto_sub`](#mosquitto_sub) – Interacting with MQTT services.
- [`telnet`](#telnet) – Interacting with text-based network services.
- [`grep`](#grep), [`ls`](#ls) and [`cat`](#cat) – Inspecting and processing information.

The lab demonstrated how network services can expose sensitive information when authentication, encryption or access controls are configured incorrectly.

All private network addresses, usernames, credentials, flag values and sensitive configuration details have been omitted.

## Course sources

- [Lecture 07 – Computer Networks](N07-Networks)
- [Lab 7 – Network Scanning](N07-Networks#lab-7--network-scanning)
- [Terminology Glossary](Terminology-Glossary)
- [L07 Networks – Online Resources](L07-Networks)

The tools and commands are based on Lecture 7, Lab 7 and the external documentation referenced in the tables. All examples use public information or anonymized placeholders.

---

[Back to N07 Networks](N07-Networks) | [Back to Home](Home)