# Network & Web Application Security Assessment Lab

A hands-on security assessment of an isolated, intentionally vulnerable virtual lab: network reconnaissance, service enumeration, vulnerability research, controlled exploitation, web application testing, evidence collection and remediation. Each finding also includes **how a SOC analyst would detect it**.

> **Lab:** Kali Linux → Metasploitable 2 / DVWA on VMware Workstation, isolated network
> **Purpose:** Education and defensive security practice. No third-party systems were targeted.

| Finding | Severity | Result |
| --- | --- | --- |
| vsftpd 2.3.4 backdoor | Critical | Root shell on the target (`uid=0(root)`) |
| SQL injection (DVWA) | High | Every user record returned from one input field |
| Reflected XSS (DVWA) | Medium | Attacker-supplied JavaScript executed in the browser |

Full write-up: [security-assessment.md](security-assessment.md)

---

## Lab environment

| Component | Details |
| --- | --- |
| Attacker | Kali Linux |
| Target | Metasploitable 2 (`192.168.204.129`) |
| Web application | DVWA, security level **Low** |
| Virtualisation | VMware Workstation |
| Network | Isolated virtual lab |

**Tools:** Nmap · Metasploit Framework · SearchSploit · cURL · Firefox Developer Tools

## Methodology

```text
Lab setup → Network discovery → Port & service enumeration → Vulnerability research
→ Controlled exploitation → Web application testing → Evidence → Impact → Remediation → Detection
```

---

## 1. Network assessment

### Service enumeration

Nmap service and version detection (`nmap -sV`) found these exposed services on the target:

FTP (vsftpd 2.3.4) · SSH (OpenSSH) · Telnet · HTTP (Apache) · SMB (Samba) · MySQL · PostgreSQL · VNC · Apache Tomcat

### vsftpd 2.3.4 backdoor

SearchSploit matched the FTP version to the known vsftpd 2.3.4 backdoor. A controlled Metasploit test against the lab target opened a command shell, and `whoami` / `id` confirmed root access.

![Root shell on Metasploitable 2 after the vsftpd 2.3.4 backdoor](evidence/06-vsftpd-root-shell.png)

**Impact:** one outdated, internet-facing service gave unauthenticated root command execution.

**Remediation:** upgrade or remove vsftpd 2.3.4; disable services that aren't needed; restrict admin services with firewall rules; apply least privilege; scan for vulnerabilities regularly.

**How a defender would detect it**
- An FTP login whose username ends in `:)` (the backdoor trigger) in FTP or IDS logs
- A new inbound connection to **TCP 6200**, the port the backdoor opens, from a host that just used FTP
- A shell process (`sh`) started by the FTP service, or root commands like `whoami` and `id` right after an FTP session

---

## 2. Web application assessment (DVWA)

### SQL injection

A normal ID returns one record. The payload `1' OR '1'='1' #` makes the WHERE clause always true, so the query returns every user in the table.

| Normal input | Injected input |
| --- | --- |
| ![Normal query returns one user](evidence/01-sqli-normal-query.png) | ![Injected query returns all users](evidence/02-sqli-returns-all-users.png) |

The payload is visible in the request URL and in Firefox Developer Tools:

| Payload in the URL | Captured request |
| --- | --- |
| ![SQL injection payload in the URL](evidence/04-sqli-bypass.png) | ![HTTP request captured in Firefox Developer Tools](evidence/03-sqli-captured-request.png) |

**Impact:** an attacker can read or change data the application never meant to expose, limited only by the database account's privileges.

**Remediation:** parameterised queries / prepared statements; no SQL built from user input; input validation; least-privilege database accounts; generic error messages; regular application testing.

**How a defender would detect it**
- Web server or WAF logs with SQL syntax in parameters: `' OR '1'='1`, `UNION SELECT`, `--`, `#`, URL-encoded quotes (`%27`)
- One client sending many requests to the same parameter with changing payloads (scanner behaviour)
- Unusually large responses from an endpoint that normally returns one record

### Reflected cross-site scripting (XSS)

The payload `<script>alert('XSS')</script>` in the name field was reflected into the page unencoded, and the browser executed it and showed a JavaScript alert. The screenshot shows the payload in the URL and the field after the alert was dismissed.

![XSS payload reflected in DVWA](evidence/05-reflected-xss.png)

**Impact:** a crafted link can run an attacker's script in the victim's browser session, for example to steal session cookies.

**Remediation:** context-aware output encoding; input validation; never insert untrusted input into HTML or JavaScript; a Content Security Policy.

**How a defender would detect it**
- `<script>`, `onerror=`, `javascript:` or their URL-encoded forms (`%3Cscript%3E`) in request logs
- WAF XSS rule hits, and links with long encoded query strings arriving by email or chat

---

## Project structure

```text
.
├── README.md                  # Summary, evidence and detection notes
├── security-assessment.md     # Full assessment write-up
└── evidence/
    ├── 01-sqli-normal-query.png
    ├── 02-sqli-returns-all-users.png
    ├── 03-sqli-captured-request.png
    ├── 04-sqli-bypass.png
    ├── 05-reflected-xss.png
    └── 06-vsftpd-root-shell.png
```

## What I learned

Network reconnaissance and Nmap enumeration · vulnerability research with SearchSploit · Metasploit Framework · Linux command-line investigation · SQL injection and reflected XSS · HTTP request analysis · evidence collection · impact analysis and remediation · thinking about each attack from the defender's side

## Disclaimer

All testing took place in an isolated virtual lab against intentionally vulnerable systems, for education and defensive security practice. No third-party systems were targeted.

---

**Abdurrahman Fawmy** · BSc (Hons) Cyber Security & Digital Forensics · [LinkedIn](https://www.linkedin.com/in/abdurfwmy) · [GitHub](https://github.com/abdurfwmy)
