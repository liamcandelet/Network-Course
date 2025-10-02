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

