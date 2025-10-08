# Network+ Course

----------------------------------MODULE 1--------------------------------------
What is Networking? 
   A network is a collection of nodes, connected together so that they can exchange data such as voice, video, storage, or management.


# 🌐 Characteristics of a Network

Understanding the **core characteristics of a network** helps you evaluate how data flows, how secure the network is, and how scalable or efficient it can be. These characteristics are important for network administrators, security analysts, and architects alike.

---

## 🔑 Core Characteristics of a Network

---

### 1. **Availability**
> The ability of a network to remain accessible and operational when needed.

- Goal: Maximize **uptime**
- Measured in **uptime percentage** (e.g., 99.999% = "five nines" availability)
- High availability achieved via:
  - Redundant systems
  - Failover mechanisms
  - Load balancing

---

### 2. **Scalability**
> The network’s ability to **grow** and handle increased traffic, devices, or users without performance degradation.

- Vertical scalability: Upgrading existing hardware
- Horizontal scalability: Adding more devices/servers
- Important for growing businesses and cloud architectures

---

### 3. **Reliability**
> The **consistency** of network performance and its ability to function without errors or failures over time.

- Often confused with availability, but focuses more on **performance stability**
- Includes:
  - Consistent packet delivery
  - Low error rates
  - Backup systems for fault tolerance

---

### 4. **Latency**
> The **delay** between a data packet being sent and received.

- Measured in milliseconds (ms)
- Affected by:
  - Distance
  - Network congestion
  - Routing efficiency
- Low latency is critical for:
  - VoIP
  - Gaming
  - Video conferencing

---

### 5. **Bandwidth**
> The **maximum amount of data** that can be transmitted over a network in a given time.

- Measured in Mbps, Gbps
- Higher bandwidth = better performance for large file transfers, streaming
- Not the same as speed — speed is **how fast**, bandwidth is **how much**

---

### 6. **Throughput**
> The **actual** rate at which data is successfully transmitted.

- Often lower than bandwidth due to:
  - Congestion
  - Packet loss
  - Protocol overhead
- Key metric for network performance monitoring

---

### 7. **Security**
> The ability of a network to protect **data, devices, and resources** from unauthorized access or attacks.

- Includes:
  - Firewalls
  - Encryption
  - Access controls (IAM)
  - Intrusion detection/prevention systems
- Strong security supports **confidentiality, integrity, and availability (CIA)**

---

### 8. **Redundancy**
> Having **backup systems** or paths to ensure the network remains functional even when a component fails.

- Examples:
  - Dual ISPs
  - Redundant switches/routers
  - RAID storage
- Part of high availability and disaster recovery planning

---

## 📌 Summary Table

| Characteristic | Description | Why It Matters |
|----------------|-------------|----------------|
| Availability | Is the network up? | Business continuity |
| Scalability | Can it grow easily? | Supports future needs |
| Reliability | Does it work consistently? | User trust, low downtime |
| Latency | How fast is the response? | UX for real-time apps |
| Bandwidth | How much data can be sent? | Determines capacity |
| Throughput | How much data actually gets through? | Indicates performance |
| Security | Is it protected? | Prevents breaches |
| Redundancy | Are there backups? | Prevents failure |

---

## 🧠 Real-World Examples

- A high-availability server cluster has **redundancy** and ensures **availability**
- A VoIP system requires **low latency** for quality calls
- Cloud services are highly **scalable** to handle user growth
- A VPN ensures **security** of data across public networks

----------------------------------------------------------------------------------------------------------

# 🌐 OSI Model – 7 Layers of Networking (Network+ / Cybersecurity Study Guide)

The **OSI Model (Open Systems Interconnection)** is a conceptual framework that standardizes how communication occurs between different devices on a network. It divides networking into **7 distinct layers**, each with specific functions, protocols, and hardware/software components.

---

## 🧱 OSI Model – 7 Layers (Top to Bottom)

| # | Layer | Description | Example Protocols / Devices |
|--:|:------|:------------|:-----------------------------|
| 7 | **Application** | Closest to the user. Interfaces with software that uses network. | HTTP, HTTPS, FTP, DNS, SMTP |
| 6 | **Presentation** | Formats and encrypts/decrypts data; handles encoding | SSL/TLS, JPEG, ASCII, MPEG |
| 5 | **Session** | Manages sessions between applications | NetBIOS, RPC, SQL sessions |
| 4 | **Transport** | Delivers data across the network reliably | TCP, UDP |
| 3 | **Network** | Determines path; handles IP addressing and routing | IP, ICMP, Routers |
| 2 | **Data Link** | Transfers frames between devices on the same network | MAC addresses, ARP, Switches |
| 1 | **Physical** | Deals with raw bit transmission over physical media | Cables, Hubs, NICs, RJ45 |

---

## 🎯 Mnemonics

| Direction | Mnemonic | Meaning |
|-----------|----------|---------|
| Top-Down | **All People Seem To Need Data Processing** | Application → Physical |
| Bottom-Up | **Please Do Not Throw Sausage Pizza Away** | Physical → Application |

---

## 🧠 Quick Layer Functions

- **Application (Layer 7):** User interface and services (e.g., browsers, email apps)
- **Presentation (Layer 6):** Data formatting, compression, encryption
- **Session (Layer 5):** Establishes, maintains, and ends communication sessions
- **Transport (Layer 4):** Reliable or best-effort delivery (TCP vs UDP)
- **Network (Layer 3):** Routing, logical addressing (IP)
- **Data Link (Layer 2):** MAC addressing, switching, framing
- **Physical (Layer 1):** Physical media, signaling (electrical, light, radio)

---

## 🔍 Common Interview/Exam Scenarios

- **Ping (ICMP):** Layer 3 – Network  
- **HTTPS Web Traffic:** Layer 7 – Application  
- **MAC Filtering:** Layer 2 – Data Link  
- **Switches operate at:** Layer 2  
- **Routers operate at:** Layer 3  
- **Encryption protocols (TLS):** Layer 6 – Presentation  
- **TCP/UDP:** Layer 4 – Transport

---

## 📘 Why It Matters in Cybersecurity

- Helps identify **where an issue occurs** in a network
- Assists in **threat detection** (e.g., packet sniffing at Layer 2 or 3)
- Used in **firewall configuration** and traffic filtering
- Crucial for **SOC analysts** when reviewing PCAPs or writing detection rules

---

## 📌 Bonus: TCP vs UDP (Layer 4 Focus)

| Protocol | TCP | UDP |
|----------|-----|-----|
| Reliable? | ✅ Yes | ❌ No |
| Connection-oriented? | ✅ Yes | ❌ No |
| Example Use | Web browsing, email | Video streaming, DNS |

---

## 🧠 Final Tips

- Don’t just memorize — **understand what each layer does**
- Use diagrams, flashcards, or draw it from memory
- During threat analysis, think: “What layer is this activity happening on?”

---------------------------------------------------------------------------------

# 🧠 Intro to Cyber Threat Intelligence (CTI)  
## 📚 SOC Level 1 – TryHackMe

---

## 🕵️‍♂️ What Is Cyber Threat Intelligence (CTI)?

**Cyber Threat Intelligence (CTI)** is the process of collecting, analyzing, and applying data about potential or current cyber threats to help organizations make informed decisions and defend proactively.

CTI helps organizations:
- Understand **who** is targeting them
- Predict **how** they may be attacked
- Know **what indicators** to look for
- Develop **mitigations and response plans**

---

## 🎯 Key Objectives of CTI

| Goal | Description |
|------|-------------|
| 🌐 Situational Awareness | Know your threat landscape, actors, and assets |
| 🧱 Proactive Defense | Enable detection/prevention before compromise |
| 🛡️ Incident Response | Accelerate triage, investigation, and containment |
| 🔁 Feedback Loop | Improve security posture based on new intel |

---

## 🔍 Types of Threat Intelligence

| Type | Description | Example |
|------|-------------|---------|
| **Strategic** | High-level overview of threats and risks (for execs) | Nation-state threat reports |
| **Operational** | Details of current campaigns, TTPs, and motivations | Ongoing phishing campaigns |
| **Tactical** | Specific technical details used in attacks | Indicators of compromise (IOCs), hashes, domains |
| **Technical** | Raw data feeds useful for detection systems | IP lists, malware signatures, log anomalies |

---

## 🔗 Threat Intelligence Feeds

**Feeds** provide continuously updated threat data from trusted sources.

Examples:
- AlienVault OTX
- Recorded Future
- MISP (Malware Information Sharing Platform)
- IBM X-Force Exchange
- VirusTotal
- Abuse.ch

Feeds can include:
- IPs, hashes, URLs
- TTPs
- Actor attribution
- Campaign context

---

## 🧠 Threat Actor Basics

| Term | Definition |
|------|------------|
| **Threat Actor** | Individual/group conducting malicious activity |
| **APT (Advanced Persistent Threat)** | Skilled, organized, often nation-state backed |
| **TTPs** | Tactics, Techniques, and Procedures used by attackers |
| **Indicators of Compromise (IOCs)** | Forensic artifacts (e.g., hash, domain, registry entry) that indicate a breach |

---

## ⚙️ CTI Tools & Platforms

- MISP (Sharing platform for threat intel)
- Maltego (Link analysis & investigation)
- ATT&CK Navigator (Mapping TTPs)
- OpenCTI (Intel lifecycle management)
- Shodan / Censys (Open-source footprinting)

---

## 📌 Why CTI Matters in a SOC

| Benefit | Impact |
|---------|--------|
| Better detection rules | Based on real-world actor behavior |
| Context for alerts | Prioritize based on known threat groups |
| Stronger defenses | Proactively block C2 infrastructure or malicious tools |
| Informed response | Know how to contain, based on TTPs |

---

## ✅ Summary

- CTI turns raw data into **actionable security insight**
- It supports **prevention**, **detection**, and **response**
- A solid SOC depends on good intel to stay one step ahead of adversaries

---------------------------------------------------------------------------------------------------------------------

# 🧰 Threat Intelligence Tools  
### 📚 SOC Level 1 – TryHackMe  
_Last updated: Sept 2025_

This note summarizes key threat intelligence tools used in SOC environments. These tools help analysts **collect**, **analyze**, and **share** cyber threat data effectively.

---

## 🧠 Why Use Threat Intel Tools?

Threat Intel tools support:
- Proactive defense (blocking threats before they strike)
- Faster alert triage (enriching alerts with intel)
- Better incident response (knowing your adversaries)
- Sharing knowledge across teams and orgs

---

## 🔗 Core Threat Intel Tools

| Tool | Type | What It Does | Why It Matters |
|------|------|---------------|----------------|
| **VirusTotal** | Threat Lookup | Scans files, hashes, IPs, domains with dozens of antivirus engines | Quick check for malicious indicators |
| **AbuseIPDB** | IP Reputation | Crowdsourced database of abusive IPs | Helps block/alert on bad IPs |
| **AlienVault OTX** | Threat Feed | Open threat sharing platform with IOCs, pulses, actors | Crowd-powered intel; integrates with SIEMs |
| **MISP** | Platform | Malware Information Sharing Platform – share and receive intel | Used by SOCs to automate intel exchange |
| **Shodan** | Search Engine | Finds devices/services exposed to the internet | Great for footprinting and exposure analysis |
| **Censys** | Search Engine | Like Shodan, used to discover internet-facing infrastructure | Helps identify threat surfaces or attacker infrastructure |
| **Any.Run** | Malware Sandbox | Interactive malware analysis in real-time | Safe place to "watch" malware behavior |
| **Hybrid Analysis** | Sandbox | Automated malware analysis reports + IOCs | Great for finding related malware families |
| **MalwareBazaar** | Malware Samples | Download and research known malware samples | Used for deeper malware reverse engineering |
| **ThreatFox** | IOC Feed | IOC database with context on malware families | Useful for hunting or blocking known bad IOCs |
| **MITRE ATT&CK** | Framework | Maps attacker behavior via tactics, techniques, procedures (TTPs) | Standard framework for threat detection and response |
| **Engage (MITRE)** | Deception | Plan and deploy active defense (e.g., honeypots, fake personas) | Helps slow down and trap attackers |
| **OpenCTI** | Platform | Threat intelligence management + visualization | SOC teams use it to centralize intel data |
| **Maltego** | Link Analysis | Graph-based tool for investigating threat infrastructure | Helps visualize attacker relationships and links |

---

## 🔎 Bonus Lookup Tools

| Tool | Use |
|------|-----|
| `whois` | Look up domain owner info |
| `nslookup` | DNS record investigation |
| `urlscan.io` | Scan and preview suspicious URLs |
| `hunter.io` | Find associated email addresses/domains |
| `Hashlookup` | Look up known file hashes (MD5, SHA256) |

---

## 🧪 Sample Use Cases

- ✅ Scan a suspicious domain in VirusTotal  
- ✅ Check login attempt IPs in AbuseIPDB  
- ✅ Enrich SIEM alerts with AlienVault OTX  
- ✅ Analyze malware behavior in Any.Run  
- ✅ Track phishing kit infrastructure in Shodan

---

## 🔐 TL;DR Cheat Sheet

- **VirusTotal** = Is this file or domain bad?
- **AlienVault OTX** = What's the latest threat campaign?
- **MISP** = Share threat info with other orgs
- **MITRE ATT&CK** = What techniques are attackers using?
- **Shodan/Censys** = What's exposed on the internet?
- **Hybrid Analysis** = How does this malware behave?
- **Maltego** = What's the attacker's infrastructure map?

-------------------------------------------------------------------------------------------------

# 🔍 YARA – The Pattern Matching Swiss Army Knife 🧠  
### 📚 TryHackMe – SOC Level 1 / Threat Intel Tools  
_Last updated: Sept 2025_

---

## 📘 What Is YARA?

**YARA** is a tool used to identify and classify **malware** based on patterns (or rules) found in files, memory, and executables. It's especially useful in **malware analysis**, **threat hunting**, and **incident response**.

Think of it like “**grep** for malware” — but much more powerful.

---

## 🧠 Why Is YARA Important?

| Use Case | Benefit |
|----------|---------|
| Classify malware | Tag known families based on structure or content |
| Detect malware | Scan systems/files for matches |
| Threat hunting | Look for known threats in memory, logs, or files |
| Reverse engineering | Build detection rules after analyzing malware samples |

---

## 🧪 Example YARA Rule

```yara
rule Suspicious_PDF
{
  meta:
    author = "SOC Analyst"
    description = "Detects suspicious PDF with embedded JavaScript"
    threat_level = 3

  strings:
    $pdf = "%PDF"
    $js = "/JavaScript"
    $obj = "obj"

  condition:
    $pdf at 0 and $js and $obj
}
----------

🔍 What This Rule Does:
Looks for a file that:

Starts with %PDF

Contains /JavaScript

Contains the keyword obj

All conditions must be met for a positive match

🔧 How YARA Works
📁 1. Define Rules
Each rule has strings and a condition

🧪 2. Scan Targets
You can scan:

Files (yara rule.yar sample.exe)

Memory

Directories

📈 3. Get Matches
YARA prints matches if files contain patterns defined in the rules

🛠️ Common YARA Use Tools
Tool	Use
yara CLI	Basic scanning (files, memory)
yarGen	Auto-generate rules from malware
yara-python	Use YARA inside Python scripts
VirusTotal	Supports uploading YARA rules to scan sample base
Hybrid Analysis	Offers YARA rule matching on sandboxed malware

🧠 Best Practices
Use meaningful meta tags (author, description, severity)

Combine static strings with wildcards, hex patterns, or regex

Make rules specific enough to avoid false positives

Test rules against clean files & multiple malware samples

🧠 Use YARA In:
SOCs (detecting threats via rules)

Malware Labs (creating signatures for families)

Threat Hunting (searching across systems for known patterns)

DFIR (Digital Forensics & Incident Response)

🔐 YARA in Threat Intel
Intel analysts may receive YARA rules in shared IOCs

Rules can help detect malware families mentioned in threat reports

Great way to convert analysis into actionable detection
