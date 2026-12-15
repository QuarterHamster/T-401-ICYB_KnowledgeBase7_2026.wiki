# C12 – Threat Modelling

**Related lecture:** N12 Threat Modelling

## Threat Modelling & Attack Surface Analysis
**Description:** Structured threat modelling evaluates controls by asking what they protect against, what gaps remain (using STRIDE), what they cost, and who owns them. Alongside attack surface mapping tools and Lab 11 Day 2 verification checks, these methods ensure mends reduce risk without breaking graded service availability.

<a name=Frameworks></a>
### Threat Modelling Frameworks & Checklists
| Framework / Model | Purpose | Basic Syntax / Usage Example | Components / Categories | Context | Documentation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Four-Question Model` | Evaluates any security habit or control systematically. | Ask in order: Protects against? Not against? Costs? Who? | Protects, Gaps, Cost, Ownership | Lecture 12 | Lecture 12 slides |
| `STRIDE` | Checklist for identifying what a control does *not* protect against. | Review each threat category against an asset/control. | **S**poofing, **T**ampering, **R**epudiation, **I**nfo disclosure, **D**oS, **E**levation of privilege | Application & System Design | OWASP Threat Modeling |
| `Control Classification` | Identifies what job a control performs when prevention fails. | Label each control as Preventive, Detective, or Corrective. | **Preventive** (stops), **Detective** (notices), **Corrective** (recovers) | Defense in Depth | Lecture 11 & 12 slides |

<a name=AttackSurface></a>
### Attack Surface Mapping & Visualization Tools
| Command / Tool | Purpose | Basic Syntax / Usage Example | Flags / Options | Operating System(s) | Documentation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `OWASP ZAP` | Crawls and maps web application entry points and parameters. | Run automated crawl/scan against target URL. | Spider / AJAX Spider / Active Scan | Linux, macOS, Windows | OWASP ZAP Docs |
| `Cilium Hubble` | Visualizes network flows and attack surface in Kubernetes/service meshes. | Deploy in Kubernetes cluster to observe service flows. | Flow filtering by namespace/pod | Linux (Kubernetes) | OWASP Attack Surface Cheat Sheet |
| `Kubeshark` | Captures and visualizes API traffic across Kubernetes workloads. | Run traffic viewer against cluster interfaces. | API/protocol filtering | Linux (Kubernetes) | OWASP Attack Surface Cheat Sheet |

<a name=MendingWorkflow></a>
### Lab 11 Day 2 Mending & Verification Workflow
| Command / Practice | Purpose | Basic Syntax / Usage Example | Flags / Options | Operating System(s) | Documentation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `py_compile` | Verifies Python service syntax before restarting after a mend. | `python3 -m py_compile app.py` | Run against edited Flask/Gunicorn apps. | Linux | Python Docs |
| `systemctl status` | Confirms a ward service remains active and healthy after patching. | `systemctl status frostmart` | `is-active`, `restart`, `journalctl -u <svc>` | Linux (`systemd`) | `systemctl(1)` |
| `War Log` | Tracks every change step-by-step so broken mends can be reversed without resets. | Record timestamp, file changed, how noticed, and rollback step. | Plain-text / Markdown log | Any | Lab 11 & Lecture 12 |
