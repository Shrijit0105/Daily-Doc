# How Operating Systems Handle Network Communication: Sockets, System Calls and TCP/IP

## 1. Introduction

An Operating System (OS) is responsible for managing hardware resources and providing services to applications.

One of its important responsibilities is enabling applications to communicate with other devices over a network.

For example, when we open a website in a browser, several operations happen internally:

1. The browser requests data from a remote server.
2. The Operating System provides networking services to the browser.
3. The OS uses networking protocols to prepare and transmit data.
4. The network interface sends the data through the network.
5. The remote server processes the request.
6. The response travels back to our computer.
7. The OS delivers the received data to the correct application.

This process involves both Operating System architecture and computer networking.

**Core idea:** Applications generally do not communicate directly with network hardware. They use networking interfaces provided by the Operating System.

## 2. Why Does an Operating System Need Networking?

Modern operating systems support multiple applications that may require network access simultaneously.

For example:

- A browser downloads webpages.
- A messaging application receives messages.
- A game communicates with a multiplayer server.
- A cloud storage application synchronizes files.
- An operating system downloads updates.

The OS manages these communications while coordinating access to system resources.

Its networking responsibilities include:

- Providing networking APIs.
- Managing network connections.
- Processing network packets.
- Managing communication buffers.
- Handling network interfaces.
- Supporting network protocols.
- Delivering received data to the appropriate applications.
- Enforcing networking and security policies.

## 3. Understanding the Network Architecture Inside an OS

A simplified networking architecture looks like this:

```text
        USER APPLICATIONS
      Browser / Game / Chat App
                 |
                 v
          SOCKET API
                 |
                 v
          SYSTEM CALLS
                 |
                 v
       OPERATING SYSTEM KERNEL
                 |
          NETWORK STACK
                 |
       +---------+---------+
       |         |         |
       v         v         v
      TCP       UDP        IP
       |         |         |
       +---------+---------+
                 |
                 v
        DEVICE DRIVER
                 |
                 v
       NETWORK INTERFACE
          Wi-Fi / Ethernet
                 |
                 v
              NETWORK
```

This is a simplified conceptual model. Actual implementations differ across operating systems, and some networking work may also happen in hardware or user-space components.

### Understanding the layers

| Component | Responsibility |
|---|---|
| Application | Generates or consumes network data |
| Socket API | Provides networking operations to applications |
| System Calls | Allow applications to request OS services |
| Kernel Network Stack | Processes transport and network protocols |
| Device Driver | Communicates with network hardware |
| Network Interface | Transmits and receives network data |

## 4. What Are System Calls?

A system call is a mechanism through which a user-space application requests a service from the Operating System kernel.

Applications normally execute in user mode, while the kernel operates with greater privileges.

When an application needs to perform a protected operation, it requests the appropriate service from the OS.

Examples of system-call operations include:

- Creating processes.
- Reading files.
- Writing files.
- Allocating resources.
- Communicating through sockets.

For networking, applications use socket-related APIs that ultimately rely on OS services.

For example, a server application may request the OS to:

1. Create a socket.
2. Bind it to an IP address and port.
3. Listen for incoming connections.
4. Accept a client connection.
5. Receive and send data.

## 5. Understanding Sockets

A socket is a communication endpoint used by an application to send and receive data.

Sockets allow applications to communicate over networks or, in some cases, locally on the same machine.

For example, a browser communicates with a web server using networking sockets.

### Important socket information

A network connection is commonly identified by information such as:

- Source IP address.
- Source port.
- Destination IP address.
- Destination port.
- Transport protocol.

For TCP, a connection is commonly identified by the combination of source IP, source port, destination IP and destination port.

### Example

Suppose a browser connects to a web server:

```text
Client:
IP Address: 192.168.1.10
Port: 52000

Server:
IP Address: 93.184.216.34
Port: 443

Protocol: TCP
```

The browser uses a temporary client-side port, while the server uses port 443 for HTTPS.

The OS uses this connection information to associate network traffic with the correct socket.

## 6. Understanding TCP and UDP

TCP and UDP are transport-layer protocols.

They provide different communication mechanisms to applications.

### TCP (Transmission Control Protocol)

TCP provides reliable, ordered byte-stream communication.

Important characteristics:

- Connection-oriented.
- Reliable data delivery.
- Retransmission of lost data.
- Ordered delivery.
- Flow control.
- Congestion control.

Common applications include:

- Web communication using HTTP/1.1 and HTTP/2.
- Secure shell connections.
- File transfers.

### UDP (User Datagram Protocol)

UDP provides connectionless datagram communication.

Important characteristics:

- No connection establishment like TCP.
- No built-in retransmission guarantee.
- No built-in ordering guarantee.
- Lower protocol overhead.
- Supports application-controlled reliability.

Common applications include:

- DNS queries.
- Real-time voice communication.
- Online gaming.
- Live media transport.

Modern HTTP/3 uses QUIC, which runs over UDP and provides reliable transport features at the QUIC layer.

### TCP vs UDP

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Reliability | Built-in reliable delivery | No built-in delivery guarantee |
| Ordering | Preserves byte order | No ordering guarantee |
| Retransmission | Supported | Not provided automatically |
| Overhead | Generally higher | Generally lower |
| Example | HTTP/1.1, HTTP/2 | DNS, QUIC transport |

## 7. What Happens When an Application Sends Data?

Consider a browser sending an HTTPS request.

A simplified process:

### Step 1: Application Creates Data

The browser prepares an HTTP request.

### Step 2: Application Uses a Socket

The browser uses a socket API to communicate with the server.

### Step 3: Data Enters the OS Networking Stack

The OS processes the outgoing data through the relevant networking components.

### Step 4: Transport Layer Processing

TCP divides the byte stream into segments and handles sequencing, reliability and retransmission.

If the application uses UDP, UDP adds its own transport header instead.

### Step 5: Network Layer Processing

IP adds addressing information required to route packets towards the destination.

### Step 6: Link Layer Processing

The data is prepared for transmission over the local network technology, such as Ethernet or Wi-Fi.

### Step 7: Network Interface Transmission

The device driver and network interface coordinate the transmission.

The packet travels through the network towards its destination.

## 8. What Happens When Data Is Received?

The receiving process follows the reverse general direction.

1. Network interface receives data.
2. Hardware and driver mechanisms make the received data available to the OS.
3. The network stack processes the link and IP information.
4. Transport-layer processing identifies the relevant socket.
5. TCP or UDP processes the received data.
6. Data becomes available to the receiving application.
7. The application reads and processes the data.

The OS ensures that data is delivered to the appropriate communication endpoint.

## 9. Understanding Ports and Their Importance

An IP address identifies a network interface or destination, while a port identifies a communication endpoint associated with an application or service.

Example:

```text
192.168.1.10:5000
```

Here:

- `192.168.1.10` is the IP address.
- `5000` is the port number.

Commonly used port numbers:

| Port | Common Service |
|---|---|
| 22 | SSH |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 5000 | Common development server port |

These are conventional or default port assignments, not restrictions. Applications can use other ports when configured appropriately.

### Why are ports important?

Suppose a computer is running:

- A React development server.
- An Express backend.
- A PostgreSQL database.

They may listen on different ports.

The OS uses socket information to deliver incoming traffic to the correct service.

## 10. Practical Experiment: Observe Network Connections

We can inspect network connections using built-in operating system commands.

### Windows

Open PowerShell or Command Prompt.

Display active connections:

```powershell
netstat -ano
```

This displays information such as:

- Local address.
- Local port.
- Remote address.
- Remote port.
- Connection state.
- Process ID.

To inspect listening ports:

```powershell
netstat -ano | findstr LISTENING
```

To identify the process using a specific PID:

```powershell
tasklist /FI "PID eq 1234"
```

Replace `1234` with the actual process ID.

### Linux

Display listening TCP and UDP sockets:

```bash
ss -tuln
```

Display established connections:

```bash
ss -tun
```

These commands help us understand which services are listening for network traffic.

## 11. Practical Experiment: Build a Simple TCP Server

Python provides a socket library that allows us to experiment with networking.

Create a file named:

`server.py`

```python
import socket

server = socket.socket(
    socket.AF_INET,
    socket.SOCK_STREAM
)

server.bind(("127.0.0.1", 5001))

server.listen()

print("Server is listening...")

connection, address = server.accept()

print("Connected by:", address)

message = connection.recv(1024)

print("Received:", message.decode())

connection.sendall(
    b"Hello from the server!"
)

connection.close()
server.close()
```

### Understanding the code

- `AF_INET`: Uses IPv4 addressing.
- `SOCK_STREAM`: Creates a TCP socket.
- `bind()`: Associates the socket with an IP address and port.
- `listen()`: Waits for incoming connections.
- `accept()`: Accepts a client connection.
- `recv()`: Receives data.
- `sendall()`: Sends data to the connected client.

### Create a client

Create another file named:

`client.py`

```python
import socket

client = socket.socket(
    socket.AF_INET,
    socket.SOCK_STREAM
)

client.connect(("127.0.0.1", 5001))

client.sendall(
    b"Hello from the client!"
)

response = client.recv(1024)

print("Server response:", response.decode())

client.close()
```

### Run the experiment

Open two terminals.

Terminal 1:

```bash
python server.py
```

Terminal 2:

```bash
python client.py
```

Expected client output:

```text
Server response: Hello from the server!
```

Expected server output will show the client connection and received message.

This demonstrates how two applications can communicate through TCP sockets on the same computer.

**Note:** `127.0.0.1` is the loopback address. This experiment demonstrates local communication, not communication across two physical devices.

## 12. Understanding Loopback and Localhost

The loopback address allows a computer to communicate with itself through its networking stack.

Common loopback addresses:

- IPv4: `127.0.0.1`
- IPv6: `::1`

The hostname `localhost` commonly resolves to one or both of these addresses.

For example:

```text
http://localhost:5000
```

This means the application is being accessed through the local machine's networking interface.

It does not automatically make the service accessible to other computers on the network.

## 13. How This Connects to Full-Stack Development

Consider a React frontend communicating with a Node.js backend.

```text
        REACT FRONTEND
       localhost:5173
              |
              | HTTP Request
              v
        EXPRESS BACKEND
       localhost:5000
              |
              v
          API ROUTE
              |
              v
          DATABASE
        PostgreSQL
```

When React executes:

```javascript
fetch("http://localhost:5000/api/health");
```

Several things happen:

1. Browser identifies the destination hostname.
2. The hostname resolves to a loopback address.
3. Browser establishes the required transport communication.
4. The HTTP request is sent through the OS networking stack.
5. Express receives the request on its listening socket.
6. Express processes the route.
7. The server sends an HTTP response.
8. The browser receives the response.
9. React updates the user interface.

This is why understanding OS networking makes backend and full-stack development easier.

## 14. Security Considerations

The Operating System and networking stack play important roles in system security.

Important mechanisms include:

### Firewall

Controls incoming and outgoing network traffic according to configured rules.

### Process Isolation

Helps prevent one process from freely accessing another process's protected resources.

### Access Permissions

Controls which users and processes can access system resources.

### TLS

Protects data during communication by providing encryption and authentication.

### Network Monitoring

Helps identify unusual connections and suspicious traffic.

A developer must also implement application-level security, such as authentication, authorization, input validation and secure session handling.

## 15. Key Takeaways

1. The OS provides networking services to applications.
2. Applications use socket APIs to communicate.
3. System calls provide access to protected OS services.
4. TCP and UDP provide different transport mechanisms.
5. IP handles addressing and routing.
6. Network drivers coordinate communication with hardware.
7. Ports help deliver traffic to the appropriate service.
8. The OS manages network buffers and socket communication.
9. Tools such as `netstat` and `ss` help inspect network activity.
10. Understanding OS networking helps developers build better backend and full-stack applications.

**Remember:** When an application sends data over a network, it relies on a chain of cooperation between application code, socket APIs, the OS networking stack, device drivers and network hardware.

## 16. Knowledge Check

1. Why do applications need the Operating System for network communication?
2. What is a socket?
3. What is the relationship between system calls and socket APIs?
4. What is the difference between TCP and UDP?
5. What is the purpose of a port number?
6. What happens when an application sends data through a TCP socket?
7. What is the function of a network device driver?
8. What is the difference between `localhost` and a public IP address?
9. What does `netstat -ano` display on Windows?
10. Why is a firewall important?

## 17. Practical Challenges

### Challenge 1: Network Inspection

- Run `netstat -ano`.
- Identify a listening port.
- Find its associated process ID.
- Identify the process using that PID.

### Challenge 2: Socket Programming

Modify the Python TCP server to:

- Accept multiple client connections sequentially.
- Receive multiple messages from a client.
- Send a response for each message.
- Handle client disconnections gracefully.

### Challenge 3: Full-Stack Connection

Run your React frontend and Express backend simultaneously.

- Identify both listening ports.
- Inspect their network connections.
- Send a request from React to Express.
- Observe the request and response.
- Explain how the OS delivers the request to the backend process.

---

## Further Learning

- [Linux Kernel Networking Documentation](https://docs.kernel.org/networking/)
- [Python Socket Programming Documentation](https://docs.python.org/3/library/socket.html)
- [Microsoft Windows Networking Documentation](https://learn.microsoft.com/en-us/windows-server/networking/)
- [MDN: An Overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview)
- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)

> Understanding networking at the OS level helps you move beyond simply using APIs. You begin to understand what actually happens underneath them.
