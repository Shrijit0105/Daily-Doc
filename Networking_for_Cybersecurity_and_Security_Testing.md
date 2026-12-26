
# Networking for Cybersecurity and Security Testing

## A Practical Guide to Network Architecture, Protocols, Vulnerabilities and Defensive Testing

**Objective:** Understand how computer networks operate, how network-based attacks exploit weaknesses, and how security professionals identify, assess and mitigate network vulnerabilities.

---

# 1. Introduction to Network Security

Network security is the practice of protecting network infrastructure, connected devices, communication channels and transmitted information against unauthorised access, misuse and disruption.

Every time you:
- Open a website.
- Connect to a Wi-Fi network.
- Access a remote server.
- Send an API request.
- Transfer a file.
- Connect to a database.

Your device communicates through networking protocols.

Cybersecurity professionals study these communication mechanisms to understand where vulnerabilities can occur.

### Three important security objectives

| Principle | Meaning | Example |
|---|---|---|
| Confidentiality | Information is accessible only to authorised parties | Encrypting network traffic |
| Integrity | Information cannot be modified without detection | Cryptographic hashes and message authentication |
| Availability | Systems and services remain accessible | DDoS protection and redundancy |

These three principles form the CIA Triad.

---

# 2. Understanding Network Architecture

A computer network consists of interconnected devices that communicate and exchange information.

### Important network components

| Component | Purpose |
|---|---|
| Router | Forwards packets between networks |
| Switch | Connects devices within a local network |
| Firewall | Controls network traffic according to security rules |
| Access Point | Provides wireless network connectivity |
| Server | Provides services and resources |
| Client | Requests services or resources |
| Modem | Connects a local network to an internet service provider's access network |

### Types of networks

- LAN: Local Area Network.
- WAN: Wide Area Network.
- WLAN: Wireless Local Area Network.
- PAN: Personal Area Network.
- VPN: Virtual Private Network.

### Security relevance

Different network environments introduce different risks.

For example:

- An unsecured Wi-Fi network can expose communication.
- An incorrectly configured router can expose internal services.
- An improperly protected server can allow unauthorised access.
- A poorly segmented LAN can allow threats to spread between systems.

---

# 3. IP Addressing and Subnetting

An IP address identifies a network interface within an IP network.

Two commonly used versions exist.

### IPv4

Example:

```text
192.168.1.10
```

IPv4 addresses contain 32 bits.

### IPv6

Example:

```text
2001:db8::10
```

IPv6 addresses contain 128 bits.

### Private IPv4 address ranges

| Range | Address block |
|---|---|
| Class A private range | 10.0.0.0/8 |
| Class B private range | 172.16.0.0/12 |
| Class C private range | 192.168.0.0/16 |

These addresses are used inside private networks and are not directly routable across the public internet.

### What is CIDR?

CIDR stands for Classless Inter-Domain Routing.

Example:

```text
192.168.1.0/24
```

The `/24` indicates that the first 24 bits represent the network prefix.

An IPv4 `/24` network contains 256 total addresses, traditionally 254 usable host addresses in a conventional subnet.

### Why does subnetting matter in cybersecurity?

Subnetting helps administrators:
- Separate internal systems.
- Restrict communication between departments.
- Isolate sensitive servers.
- Create dedicated management networks.
- Reduce unnecessary network exposure.

**Security principle:** Network segmentation limits the potential impact of a compromised device.

---

# 4. Ports and Network Services

An IP address identifies a network interface, while a port identifies a particular communication endpoint on a device.

TCP and UDP use 16-bit port numbers.

### Common network ports

| Port | Protocol / Service | Security relevance |
|---|---|---|
| 20/21 | FTP | Traditional FTP does not encrypt credentials or data |
| 22 | SSH | Secure remote administration |
| 23 | Telnet | Unencrypted remote administration |
| 25 | SMTP | Email transmission |
| 53 | DNS | Domain name resolution |
| 80 | HTTP | Unencrypted web traffic |
| 110 | POP3 | Email retrieval |
| 143 | IMAP | Email access |
| 443 | HTTPS | Encrypted web communication |
| 3306 | MySQL | Database service |
| 5432 | PostgreSQL | Database service |
| 3389 | RDP | Remote desktop access |

These are default or commonly assigned ports. Actual services can use different ports.

### What is an open port?

An open port generally indicates that a service is accepting connections on that port.

An open port is not automatically a vulnerability.

However, unnecessary or improperly configured services increase the attack surface.

### What is an attack surface?

An attack surface is the collection of points through which a system could potentially be accessed, influenced or attacked.

Examples:
- Open network services.
- Public APIs.
- Web applications.
- Remote administration interfaces.
- Exposed database services.

Reducing unnecessary exposure is an important security practice.

---

# 5. TCP and UDP

TCP and UDP are transport-layer protocols.

## TCP: Transmission Control Protocol

TCP provides reliable, ordered byte-stream communication.

Its characteristics include:
- Connection establishment.
- Sequence numbers.
- Acknowledgements.
- Retransmission.
- Flow control.
- Congestion control.

### TCP three-way handshake

```text
Client                  Server
  |                        |
  |------ SYN ------------>|
  |                        |
  |<----- SYN-ACK ----------|
  |                        |
  |------ ACK ------------>|
  |                        |
  |   Connection established
```

The handshake establishes a TCP connection.

### Security relevance

Security professionals study:
- Unexpected connection attempts.
- Connection exhaustion.
- TCP state handling.
- Firewall filtering.
- Abnormal traffic patterns.

## UDP: User Datagram Protocol

UDP provides datagram-based communication without TCP's connection establishment and delivery guarantees.

It is commonly used in:
- DNS.
- Real-time voice communication.
- Video streaming.
- Online gaming.
- Certain VPN and tunnelling protocols.

### TCP vs UDP

| Feature | TCP | UDP |
|---|---|---|
| Connection setup | Yes | No |
| Delivery guarantee | Yes, at transport level | No |
| Ordered delivery | Yes | No |
| Retransmission | Built in | Not built in |
| Common use | Web applications, file transfer | DNS, real-time communication |

Neither protocol is inherently secure or insecure. Security depends on the application, configuration and protections surrounding the communication.

---

# 6. DNS Security

DNS stands for Domain Name System.

It translates domain names into information used to locate network services, commonly IP addresses.

For example:

```text
example.com
     |
     v
DNS Resolver
     |
     v
IP Address
     |
     v
Server Connection
```

### Common DNS security concerns

**1. DNS spoofing**

An attacker attempts to provide false DNS information to redirect a user or application.

**2. DNS cache poisoning**

Incorrect DNS records are introduced into a resolver's cache.

**3. DNS tunnelling**

DNS queries and responses are misused to transport data through DNS infrastructure.

**4. DNS amplification**

DNS infrastructure can be abused as part of reflected denial-of-service attacks.

### Defensive measures

- Use trusted DNS resolvers.
- Implement DNSSEC validation where appropriate.
- Monitor unusual DNS query patterns.
- Restrict unauthorised DNS server access.
- Use protective DNS filtering.
- Investigate unexpected DNS traffic.

DNSSEC provides mechanisms for validating the authenticity and integrity of DNS data. It does not encrypt DNS queries.

---

# 7. HTTP, HTTPS and TLS

HTTP is an application-layer protocol used for communication between clients and web servers.

HTTPS is HTTP protected by TLS.

### HTTP request example

```http
GET /products HTTP/1.1
Host: example.com
Accept: application/json
```

### HTTP response example

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
    "message": "Products retrieved successfully"
}
```

### Why is HTTPS important?

Without transport encryption, network traffic may be exposed to interception or modification by an attacker positioned to observe or manipulate the communication.

TLS provides:
- Encryption.
- Integrity protection.
- Server authentication through certificates.
- Optional client authentication.

### TLS handshake overview

A simplified TLS 1.3 connection involves:

1. Client sends supported cryptographic capabilities.
2. Server selects parameters and presents its certificate.
3. Both parties establish shared cryptographic secrets.
4. The parties verify the handshake.
5. Encrypted application data is exchanged.

TLS 1.3 uses a streamlined handshake compared with older TLS versions.

### Important distinction

HTTPS protects data in transit.

It does not automatically protect:
- A compromised server.
- Weak application passwords.
- Insecure database queries.
- Malicious browser extensions.
- Poor application authorisation.

Encryption is one security layer, not an entire security strategy.

---

# 8. Firewalls and Network Filtering

A firewall monitors and controls network traffic according to configured rules.

### Types of firewalls

| Type | Purpose |
|---|---|
| Packet-filtering firewall | Filters traffic using packet attributes |
| Stateful firewall | Tracks connection states |
| Proxy firewall | Intermediates application communication |
| Next-generation firewall | Adds advanced inspection and security capabilities |
| Host-based firewall | Protects an individual computer or server |

### Example firewall policy

| Traffic | Decision |
|---|---|
| HTTPS to public web server | Allow |
| SSH from authorised management network | Allow |
| Database traffic from public internet | Deny |
| Unnecessary inbound connections | Deny |

A useful principle is default deny for inbound traffic, followed by explicit rules for required services.

### Windows firewall inspection

PowerShell:

```powershell
Get-NetFirewallProfile
```

View firewall rules:

```powershell
Get-NetFirewallRule
```

Check a specific port's connectivity to a system you administer:

```powershell
Test-NetConnection localhost -Port 443
```

The last command tests connectivity. It does not perform a full security assessment.

---

# 9. Network Segmentation and Zero Trust

## Network segmentation

Network segmentation divides a network into smaller security zones.

Example:

```text
                 Internet
                    |
                 Firewall
                    |
             Public Web Zone
                    |
             Application Zone
                    |
              Database Zone
```

The objective is to restrict unnecessary communication between zones.

For example:
- Users may access the public web application.
- The web application may communicate with the backend.
- The backend may communicate with the database.
- Ordinary users should not directly access the database.

## Zero Trust

Zero Trust is a security approach based on the principle:

**Never automatically trust a user or device merely because it is inside a network.**

Important principles:
- Verify identity.
- Enforce least privilege.
- Authenticate devices.
- Continuously evaluate access.
- Monitor activity.
- Limit access to necessary resources.

Zero Trust does not mean blocking everything. It means making access decisions based on identity, context and policy.

---

# 10. Common Network-Based Security Threats

Understanding threats helps security professionals identify defensive requirements.

| Threat | Explanation | Defensive measure |
|---|---|---|
| Port scanning | Discovering exposed network services | Asset inventory, filtering and monitoring |
| DoS | Making a service unavailable | Rate limiting and resilience |
| DDoS | Distributed denial-of-service activity | DDoS protection and traffic management |
| MITM | Intercepting or manipulating communication | TLS and certificate validation |
| ARP spoofing | Sending misleading local network address mappings | Network protections and monitoring |
| DNS spoofing | Providing false DNS information | DNS security and validation |
| Packet sniffing | Capturing network traffic | Encryption and access controls |
| Brute-force attempts | Repeated authentication guesses | MFA, rate limits and account protections |
| Misconfiguration | Incorrect security settings | Configuration reviews and hardening |

### Important distinction

A vulnerability is a weakness.

A threat is something capable of exploiting a weakness.

A risk combines the likelihood and potential impact of an adverse event.

---

# 11. Security Testing: What Does It Mean?

Security testing is the process of evaluating systems to identify weaknesses, verify security controls and improve protection.

It can include:
- Network security testing.
- Web application security testing.
- API security testing.
- Vulnerability assessment.
- Configuration reviews.
- Authentication and authorisation testing.
- Penetration testing.

### Vulnerability assessment vs penetration testing

| Vulnerability Assessment | Penetration Testing |
|---|---|
| Identifies and evaluates weaknesses | Validates selected weaknesses through controlled testing |
| Often broader in coverage | Usually focused on defined objectives |
| Prioritises findings | Evaluates realistic security impact |
| May use automated scanners | Combines tools with manual analysis |

Penetration testing requires explicit authorisation and a defined scope.

---

# 12. Practical Security Testing Tools

These tools are commonly used in legitimate security administration and testing.

| Tool | Purpose |
|---|---|
| Wireshark | Network packet analysis |
| Nmap | Network discovery and service auditing |
| tcpdump | Command-line packet capture |
| OpenSSL | Cryptographic and TLS diagnostics |
| curl | HTTP communication testing |
| Traceroute | Network path investigation |
| Windows Defender Firewall | Host-level traffic filtering |
| OWASP ZAP | Web application security testing |

Official resources:

- Wireshark: https://www.wireshark.org/
- Nmap: https://nmap.org/
- OpenSSL: https://www.openssl.org/
- OWASP ZAP: https://www.zaproxy.org/
- tcpdump: https://www.tcpdump.org/

---

# 13. Practical Lab 1: Inspect Your Own Network

**Objective:** Understand your device's network configuration.

On Windows PowerShell:

```powershell
ipconfig /all
```

Observe:
- IPv4 address.
- Subnet mask.
- Default gateway.
- DNS servers.
- Network adapter information.

Next:

```powershell
arp -a
```

This displays the local ARP cache.

Then:

```powershell
route print
```

This displays the routing table.

### Questions

1. What is your local IPv4 address?
2. What is your default gateway?
3. What is the purpose of a subnet mask?
4. Why does a device need a default gateway?
5. What information does the ARP cache contain?

Do not publish your public IP, private network details or other identifying network information in a public repository.

---

# 14. Practical Lab 2: Inspect Network Connections

On Windows:

```powershell
netstat -ano
```

This displays network connections and listening endpoints, including associated process IDs.

Useful options:

```powershell
netstat -an
netstat -ano
netstat -b
```

Meanings:
- `-a`: Displays listening ports and active connections.
- `-n`: Displays addresses and ports numerically.
- `-o`: Displays associated process IDs.
- `-b`: Displays the executable involved, where permissions allow.

You can investigate a process ID with:

```powershell
Get-Process -Id 1234
```

Replace `1234` with an actual PID from your output.

### Questions

1. What is a listening port?
2. What is an established TCP connection?
3. Why might a computer have multiple active connections?
4. How can you identify the process associated with a connection?
5. Does an open port automatically indicate a vulnerability?

---

# 15. Practical Lab 3: Capture and Analyse Network Traffic

**Tool:** Wireshark.

Objective: Understand how network communication appears in packet captures.

### Procedure

1. Install Wireshark from its official website.
2. Open Wireshark.
3. Select your own active network interface.
4. Start a capture.
5. Visit a website that you are authorised to access.
6. Stop the capture.
7. Inspect the traffic.

### Useful display filters

DNS:

```text
dns
```

TCP:

```text
tcp
```

UDP:

```text
udp
```

TLS:

```text
tls
```

HTTP:

```text
http
```

ICMP:

```text
icmp
```

### Things to investigate

- Source IP address.
- Destination IP address.
- Source and destination ports.
- Protocol.
- Packet length.
- TCP flags.
- DNS query and response.
- TLS handshake information.

HTTPS application content should remain encrypted in an ordinary packet capture.

Do not capture other people's traffic or inspect communications without permission.

---

# 16. Practical Lab 4: Test Your Local Firewall

**Objective:** Understand how firewall rules influence connectivity.

First, inspect firewall profiles:

```powershell
Get-NetFirewallProfile
```

Next, inspect rules:

```powershell
Get-NetFirewallRule |
    Select-Object DisplayName, Enabled, Direction, Action
```

Test a local service:

```powershell
Test-NetConnection localhost -Port 8080
```

You can compare the result before and after starting a test server on your own computer.

### Questions

1. What is the difference between inbound and outbound traffic?
2. What happens when a firewall blocks a connection?
3. Why should unnecessary services be disabled?
4. Why should database services generally not be publicly exposed?
5. What is the difference between allowing a port and allowing an application?

Only modify firewall rules on systems you own or administer. Preserve existing remote-management access and avoid disabling firewall protection globally.

---

# 17. Practical Lab 5: Build a Secure Networked Application

Use your existing programming knowledge to build a small client-server application.

Suggested architecture:

```text
Client
  |
  | HTTPS Request
  |
Backend API
  |
  | Authentication
  |
Application Logic
  |
  | Restricted Database Access
  |
Database
```

### Suggested requirements

1. Create a backend API.
2. Add input validation.
3. Implement authentication.
4. Enforce authorisation.
5. Use HTTPS in a properly configured deployment.
6. Store secrets outside source code.
7. Restrict database network access.
8. Log important security events.
9. Handle errors safely.
10. Test access restrictions.

### Example security checklist

- [ ] Passwords are securely hashed.
- [ ] API inputs are validated.
- [ ] Database credentials are not hardcoded.
- [ ] Unauthorised requests are rejected.
- [ ] Sensitive information is not returned in error messages.
- [ ] Database access is restricted.
- [ ] HTTPS is configured.
- [ ] Logs do not expose passwords or access tokens.

---

# 18. Network Security Testing Methodology

A professional assessment should follow a structured process.

## Phase 1: Define scope

Identify:
- Systems authorised for testing.
- IP ranges and domains.
- Testing objectives.
- Excluded systems.
- Permitted techniques.
- Testing schedule.
- Emergency contact and stop conditions.

## Phase 2: Reconnaissance

Collect authorised information about the environment.

Examples:
- Network architecture.
- Device inventory.
- DNS configuration.
- Exposed services.
- Security policies.

## Phase 3: Discovery

Identify systems and services within the approved scope.

## Phase 4: Assessment

Evaluate:
- Unnecessary open ports.
- Outdated services.
- Weak configurations.
- Missing encryption.
- Authentication weaknesses.
- Network segmentation.

## Phase 5: Validation

Safely verify whether a suspected weakness is real.

Avoid destructive tests and unnecessary access to sensitive data.

## Phase 6: Reporting

Document:
- Finding.
- Affected asset.
- Evidence.
- Security impact.
- Severity.
- Recommended remediation.
- Retest result.

## Phase 7: Remediation and retesting

Fix the issue, verify the fix and update the assessment.

---

# 19. Understanding Security Severity

Not every security issue has the same impact.

A common framework is CVSS, the Common Vulnerability Scoring System.

It helps communicate vulnerability severity using factors such as:
- Attack vector.
- Attack complexity.
- Privileges required.
- User interaction.
- Scope.
- Confidentiality impact.
- Integrity impact.
- Availability impact.

CVSS scores are useful for prioritisation, but they should be considered alongside the actual business context and asset importance.

Reference: https://www.first.org/cvss/

---

# 20. Essential Cybersecurity Concepts to Learn Next

After completing this guide, explore:

| Topic | Why it matters |
|---|---|
| OSI and TCP/IP models | Understand network communication layers |
| ARP and DHCP | Understand local addressing and configuration |
| DNSSEC | Understand DNS integrity |
| TLS certificates | Understand authentication and encryption |
| VPN architecture | Understand secure network tunnelling |
| Firewall policies | Understand traffic control |
| IDS and IPS | Understand intrusion detection and prevention |
| SIEM | Understand centralised security monitoring |
| Network segmentation | Limit lateral movement |
| Zero Trust | Improve access security |
| Web application security | Understand application-level threats |
| API security | Protect backend services |
| Cloud security | Secure cloud infrastructure |

---

# 21. Knowledge Assessment

Try answering these without looking at the explanations.

1. What is the difference between an IP address and a port?
2. Why is TCP connection-oriented?
3. What happens during the TCP three-way handshake?
4. Why is Telnet considered insecure?
5. What is the purpose of DNS?
6. How does HTTPS protect network communication?
7. What is the difference between a firewall and an IDS?
8. Why is network segmentation important?
9. What is the difference between a vulnerability assessment and penetration test?
10. Why does an open port not necessarily represent a security vulnerability?
11. What does a packet capture reveal?
12. What is the purpose of Zero Trust?

---

# 22. Recommended Learning Roadmap

A sensible progression:

**Stage 1: Networking foundations**
- IP addressing.
- Subnetting.
- DNS.
- DHCP.
- TCP and UDP.
- Routing.
- Switching.

**Stage 2: Network security**
- Firewalls.
- TLS.
- VPNs.
- Network segmentation.
- Access control.
- Secure DNS.

**Stage 3: Security testing**
- Wireshark.
- Nmap.
- Service identification.
- Configuration audits.
- Vulnerability assessment.
- Security reporting.

**Stage 4: Application security**
- HTTP security.
- Authentication.
- API security.
- OWASP Top 10.
- Secure coding.
- Web application testing.

**Stage 5: Infrastructure and cloud security**
- Linux security.
- IAM.
- VPC security.
- Security groups.
- Network ACLs.
- Cloud monitoring.
- Container security.

---

# Final Engineering Principle

Network security is not simply about finding open ports or running security tools.

It is about understanding how communication works, identifying where trust is placed, discovering weaknesses in those assumptions and designing controls that reduce risk.

**Understand the network. Understand the protocol. Understand the vulnerability. Validate the risk. Fix the weakness. Test again.**

That is the foundation of responsible cybersecurity engineering.
