# OS and Networking Project Roadmap

A collection of practical projects to understand Operating Systems, Computer Networks, system programming, and how computers communicate.

The projects are arranged by difficulty. Start with the fundamentals, then gradually move towards system-level and network-oriented applications.

---

## 1. Beginner-Level Projects

### Project 1: Process Monitor

**Concepts:** Processes, process IDs (PID), CPU usage, memory management, process states.

**What to build:**
- Display currently running processes.
- Show process IDs, names, CPU usage, and memory consumption.
- Search for a process by name.
- Allow the user to terminate a process with appropriate permissions.

**Suggested technologies:** Python, `psutil`.

**Learning outcome:** Understand how an operating system manages running programs and allocates resources.

### Project 2: File System Explorer

**Concepts:** File systems, directories, file permissions, file metadata.

**What to build:**
- Display files and folders.
- Create, rename, and delete files.
- Display file size and modification time.
- Search for files using extensions or names.
- Display basic file permissions.

**Suggested technologies:** Python (`os`, `pathlib`, `shutil`).

**Learning outcome:** Understand how applications interact with the file system through operating-system interfaces.

### Project 3: LAN Device Scanner

**Concepts:** IP addresses, local networks, ports, TCP/IP.

**What to build:**
- Identify devices on your local network.
- Display reachable IP addresses.
- Perform basic connectivity checks.
- Display hostname information when available.

**Suggested technologies:** Python, `socket`, `subprocess`.

**Learning outcome:** Understand IP addressing and how devices communicate inside a local network.

**Safety:** Scan only networks you own or have permission to test.

### Project 4: File Transfer Application

**Concepts:** Client-server architecture, TCP sockets, ports, data transmission.

**What to build:**
- Create a TCP server.
- Create a client that connects to the server.
- Transfer files between two computers.
- Display transfer progress.
- Handle connection failures.

**Suggested technologies:** Python, `socket`, `threading`.

**Learning outcome:** Understand how data moves between two applications over a network.

---

## 2. Intermediate-Level Projects

### Project 5: Multithreaded Chat Application

**Concepts:** TCP sockets, threads, concurrency, client-server communication.

**What to build:**
- Allow multiple clients to connect to one server.
- Send and receive messages.
- Broadcast messages to connected users.
- Handle users joining and leaving.
- Maintain a simple chat history.

**Suggested technologies:** Python, TCP sockets, threading.

**Learning outcome:** Understand concurrent network connections and how servers manage multiple clients.

### Project 6: Custom HTTP Web Server

**Concepts:** HTTP, TCP, sockets, request-response architecture.

**What to build:**
- Create a server that listens on a port.
- Accept HTTP requests.
- Parse basic request methods such as GET.
- Return HTML pages and text responses.
- Implement basic status codes such as 200, 404, and 500.

**Suggested technologies:** Python, `socket`, HTML.

**Learning outcome:** Understand what happens behind the scenes when a browser requests a webpage.

### Project 7: CPU Scheduling Simulator

**Concepts:** Process scheduling, CPU bursts, waiting time, turnaround time.

**What to build:**

Implement and compare:
- First Come First Serve (FCFS)
- Shortest Job First (SJF)
- Round Robin
- Priority Scheduling

Display:
- Waiting time
- Turnaround time
- Completion time
- Average waiting time
- Average turnaround time

**Suggested technologies:** Python or C++.

**Learning outcome:** Understand how an operating system decides which process gets CPU time.

### Project 8: Memory Management Simulator

**Concepts:** RAM allocation, paging, page replacement, virtual memory.

**What to build:**
- Simulate memory allocation.
- Implement First Fit, Best Fit, and Worst Fit.
- Implement FIFO, LRU, and Optimal page replacement.
- Calculate page faults.
- Display memory allocation visually.

**Suggested technologies:** Python or C++.

**Learning outcome:** Understand how operating systems manage memory and handle page replacement.

### Project 9: DNS Lookup Tool

**Concepts:** DNS, domain names, IP addresses, name resolution.

**What to build:**
- Accept a domain name.
- Resolve its IP address.
- Display available IPv4 and IPv6 records.
- Display reverse DNS information when available.
- Measure lookup duration.

**Suggested technologies:** Python, `socket`, `dnspython`.

**Learning outcome:** Understand how domain names are translated into network addresses.

---

## 3. Advanced-Level Projects

### Project 10: Mini Operating System Shell

**Concepts:** Shells, system calls, process creation, command execution.

**What to build:**
- Create a command-line interface.
- Support commands such as `cd`, `pwd`, `ls`, and `mkdir`.
- Execute external programs.
- Support command history.
- Implement basic input and output redirection.

**Suggested technologies:** C or C++.

**Learning outcome:** Understand how command interpreters interact with the operating system.

### Project 11: TCP Port Diagnostic Tool

**Concepts:** TCP connections, ports, connection timeouts, sockets.

**What to build:**
- Accept a hostname or IP address.
- Test selected TCP ports.
- Display whether a connection succeeded or timed out.
- Measure connection latency.
- Save diagnostic results to a file.

**Suggested technologies:** Python, `socket`, `concurrent.futures`.

**Learning outcome:** Understand TCP connection establishment and basic network troubleshooting.

**Safety:** Restrict testing to systems you own or have permission to examine.

### Project 12: Network Packet Analyzer

**Concepts:** Network interfaces, packets, TCP, UDP, IP headers, packet inspection.

**What to build:**
- Capture packets from an authorized network interface.
- Display source and destination IP addresses.
- Identify protocols such as TCP, UDP, ICMP, and DNS.
- Display packet sizes.
- Filter packets by protocol.

**Suggested technologies:** Python, Scapy, Wireshark.

**Learning outcome:** Understand how network packets are structured and transmitted.

**Safety:** Capture only traffic you are authorized to inspect. Do not collect or expose other people's private data.

### Project 13: Mini Proxy Server

**Concepts:** Client-server architecture, HTTP, proxies, caching.

**What to build:**
- Accept requests from a client.
- Forward permitted HTTP requests to an upstream server.
- Return the upstream response.
- Implement a simple cache.
- Track cache hits and misses.

**Suggested technologies:** Python, sockets, HTTP libraries.

**Learning outcome:** Understand how proxy servers forward requests and how caching reduces repeated network operations.

### Project 14: Distributed File Synchronization System

**Concepts:** Distributed systems, networking, file systems, synchronization.

**What to build:**
- Maintain a shared folder across two or more computers.
- Detect newly created or modified files.
- Transfer updated files.
- Maintain file metadata and timestamps.
- Handle interrupted transfers.
- Detect conflicting changes.

**Suggested technologies:** Python, TCP sockets, hashing, threading.

**Learning outcome:** Understand synchronization, network reliability, and basic distributed-system design.

---

## 4. Project Comparison

| Project | Difficulty | Main Concept |
|---|---|---|
| Process Monitor | Beginner | Process management |
| File System Explorer | Beginner | File systems |
| LAN Device Scanner | Beginner | IP networking |
| File Transfer Application | Beginner | TCP sockets |
| Multithreaded Chat | Intermediate | Concurrency |
| HTTP Web Server | Intermediate | HTTP |
| CPU Scheduling Simulator | Intermediate | Scheduling |
| Memory Simulator | Intermediate | Memory management |
| DNS Lookup Tool | Intermediate | DNS |
| Mini OS Shell | Advanced | System calls |
| TCP Diagnostic Tool | Advanced | TCP connections |
| Packet Analyzer | Advanced | Packet inspection |
| Mini Proxy Server | Advanced | HTTP and caching |
| File Synchronization | Advanced | Distributed systems |

---

## 5. Recommended Development Order

If you are learning OS and networking together, follow this sequence:

1. Process Monitor
2. File System Explorer
3. CPU Scheduling Simulator
4. Memory Management Simulator
5. LAN Device Scanner
6. File Transfer Application
7. Multithreaded Chat Application
8. DNS Lookup Tool
9. Custom HTTP Web Server
10. Mini Operating System Shell
11. Network Packet Analyzer
12. Mini Proxy Server
13. Distributed File Synchronization System

This order gradually moves from operating-system fundamentals to network programming and distributed systems.

---

## 6. How to Document Each Project

For every project, maintain a separate Markdown document containing:

1. **Problem Statement:** What problem does the project solve?
2. **Core Concepts:** Which OS or networking concepts are involved?
3. **System Architecture:** How do the components interact?
4. **Technology Stack:** Which programming languages and libraries are used?
5. **Implementation:** Explain the code and important functions.
6. **Testing:** Test normal cases, invalid inputs, and failures.
7. **Challenges:** Record bugs and how they were resolved.
8. **Improvements:** Identify what could be added in a future version.

### Suggested Repository Structure

```text
Daily-Doc/
│
└── Computer-Science/
    ├── Operating-Systems/
    │   ├── OS_Concepts.md
    │   ├── OS_and_Networking_Project_Roadmap.md
    │   └── Projects/
    │       ├── Process_Monitor.md
    │       ├── CPU_Scheduling_Simulator.md
    │       └── Memory_Management_Simulator.md
    │
    └── Networking/
        └── Projects/
            ├── LAN_Device_Scanner.md
            ├── File_Transfer_Application.md
            ├── Chat_Application.md
            └── HTTP_Server.md
```

---

## 7. Final Challenge: Build Your Own Network Toolkit

After completing the individual projects, combine selected features into one application.

**Network Toolkit features:**
- IP address lookup
- DNS resolution
- TCP port diagnostics
- Local network connectivity checks
- File transfer
- Basic HTTP request testing
- Network diagnostic reports

This can become a portfolio project demonstrating your understanding of networking, operating-system interfaces, Python programming, error handling, and software architecture.

**Remember:** Don't just make the projects run. Understand why they work, what happens when they fail, and how you would improve them. That is where actual engineering skill develops.
