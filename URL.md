# What Happens When You Enter a URL in Your Browser?

## 1. Introduction

Have you ever wondered what actually happens when you type `https://www.example.com` into your browser and press Enter?

It looks like a simple action, but several operations take place behind the scenes.

Your browser needs to locate the server, establish a connection, communicate using HTTP, receive the response, and finally render the webpage.

This process involves multiple technologies working together.

Understanding this journey gives us a better picture of computer networking, web development, and backend engineering.

## 2. Step 1: URL Parsing

The browser first examines the URL.

Consider:

```text
https://www.example.com/products?id=101
```

It contains several parts:

| Component | Value |
|---|---|
| Protocol / Scheme | HTTPS |
| Hostname | www.example.com |
| Domain | example.com |
| Path | /products |
| Query parameter | id=101 |

The browser uses this information to understand which resource is being requested and how it should communicate with the server.

## 3. Step 2: DNS Resolution

Computers communicate using IP addresses, but humans prefer domain names.

For example:

```text
www.example.com
```

DNS (Domain Name System) translates domain names into IP addresses.

A simplified DNS resolution process:

1. Browser checks its DNS cache.
2. Operating system checks its DNS cache.
3. A DNS resolver is contacted if necessary.
4. The resolver may query root, TLD, and authoritative DNS servers.
5. The resulting IP address is returned.

Example:

```text
www.example.com
       |
       v
      DNS
       |
       v
93.184.216.34
```

The IP address above is illustrative, not a guarantee of the current address for that domain.

DNS helps the browser discover where to send the request.

## 4. Step 3: Establishing a Connection

After obtaining an IP address, the browser needs to communicate with the server.

For a typical HTTPS connection using TCP, the client and server establish a connection using the TCP three-way handshake.

### TCP Three-Way Handshake

```text
CLIENT                    SERVER
  |                          |
  |-------- SYN ------------>|
  |                          |
  |<------- SYN-ACK ----------|
  |                          |
  |-------- ACK ------------>|
  |                          |
  |                    CONNECTED
```

The three steps are:

1. SYN: Client requests a connection.
2. SYN-ACK: Server acknowledges the request and responds.
3. ACK: Client acknowledges the server's response.

TCP provides reliable, ordered byte-stream communication.

Not every modern HTTPS connection uses TCP. HTTP/3 uses QUIC, which runs over UDP.

## 5. Step 4: TLS Handshake

HTTPS is HTTP communication protected by TLS (Transport Layer Security).

TLS helps provide:

- Encryption.
- Server authentication.
- Data integrity.

During a typical TLS 1.3 handshake:

1. Client sends a ClientHello with supported cryptographic options.
2. Server responds with its selected parameters and certificate.
3. Client verifies the server's certificate.
4. Both sides establish shared session keys.
5. Encrypted communication begins.

Simplified representation:

```text
CLIENT                    SERVER
  |                          |
  |------ ClientHello ------>|
  |                          |
  |<----- ServerHello -------|
  |<----- Certificate -------|
  |<----- Finished ----------|
  |                          |
  |------ Finished --------->|
  |                          |
  |                    SECURE CHANNEL
```

The exact handshake messages and ordering depend on the TLS version and configuration.

The important idea is that TLS establishes a secure communication channel before protected application data is exchanged.

## 6. Step 5: Sending an HTTP Request

Now the browser can send an HTTP request.

Example:

```http
GET /products?id=101 HTTP/1.1
Host: www.example.com
Accept: text/html
User-Agent: Mozilla/5.0
```

This request tells the server that the browser wants the `/products` resource with the specified query parameter.

Common HTTP methods include:

| Method | Purpose |
|---|---|
| GET | Retrieve information |
| POST | Submit information |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |

HTTP is an application-layer protocol.

## 7. Step 6: Server-Side Processing

The server receives the request and decides how to process it.

A simplified web application architecture:

```text
             BROWSER
                |
                v
           WEB SERVER
                |
                v
         BACKEND APPLICATION
                |
          -------------
          |           |
          v           v
       DATABASE    CACHE
```

The backend might perform several operations:

1. Identify the requested route.
2. Validate incoming parameters.
3. Check authentication and authorization.
4. Execute business logic.
5. Retrieve information from a database.
6. Prepare the response.

For example, a product request may cause the backend to query PostgreSQL for product details.

## 8. Step 7: Database Communication

The backend may communicate with a database to retrieve the requested information.

Example SQL query:

```sql
SELECT *
FROM products
WHERE product_id = 101;
```

The database processes the query and returns the matching record.

The backend then converts the result into a suitable response format.

Databases such as PostgreSQL and MySQL are commonly used for this purpose.

Caching systems such as Redis can reduce repeated database queries when frequently requested information is suitable for caching.

## 9. Step 8: HTTP Response

After processing the request, the server sends an HTTP response.

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
    "product_id": 101,
    "name": "Mechanical Keyboard",
    "price": 2499
}
```

The response contains:

- Status code.
- Headers.
- Response body, when applicable.

Some common HTTP status codes:

| Status | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 301 | Moved Permanently |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

## 10. Step 9: Browser Rendering

The browser receives the response and processes its contents.

For an HTML webpage, the browser generally:

1. Parses HTML into the DOM.
2. Parses CSS and constructs the CSSOM.
3. Combines layout information.
4. Calculates element positions and dimensions.
5. Paints visual elements.
6. Composites layers for display.

JavaScript can also execute and modify the page during this process.

The browser may request additional resources such as:

- CSS files.
- JavaScript files.
- Images.
- Fonts.
- Videos.

These additional resources can trigger further network requests.

Eventually, the webpage becomes visible to the user.

## 11. The Complete Journey

Here is a simplified view of the entire process:

```text
       USER ENTERS URL
               |
               v
         URL PARSING
               |
               v
          DNS LOOKUP
               |
               v
       SERVER IP FOUND
               |
               v
      CONNECTION SETUP
               |
               v
         TLS HANDSHAKE
               |
               v
       HTTP REQUEST SENT
               |
               v
      SERVER PROCESSES IT
               |
               v
       DATABASE / CACHE
               |
               v
       HTTP RESPONSE
               |
               v
       BROWSER RENDERING
               |
               v
        WEBSITE DISPLAYED
```

This is a conceptual sequence. Real browsers and networks can perform some operations concurrently, reuse existing connections, and cache resources.

## 12. Important Technologies Involved

| Technology | Responsibility |
|---|---|
| DNS | Resolves domain names |
| IP | Addresses and routes packets |
| TCP | Reliable, ordered transport |
| UDP | Connectionless datagram transport |
| QUIC | Transport protocol used by HTTP/3 |
| TLS | Secures communication |
| HTTP | Defines web request-response communication |
| HTML | Structures webpage content |
| CSS | Controls visual presentation |
| JavaScript | Adds application behavior |
| PHP / Python / Node.js | Can implement backend logic |
| PostgreSQL | Stores relational data |
| Redis | Provides in-memory data structures and caching |

## 13. Practical Experiments

Try these commands on your computer.

### Experiment 1: DNS lookup

```bash
nslookup example.com
```

Observe the IP addresses returned by the DNS resolver.

### Experiment 2: Test network connectivity

```bash
ping example.com
```

This can help test basic network reachability, although some servers block ICMP requests.

### Experiment 3: Inspect HTTP headers

```bash
curl -I https://example.com
```

Observe the HTTP response status and headers.

### Experiment 4: Inspect DNS records

```bash
nslookup -type=MX example.com
```

This requests the domain's mail exchange records.

### Experiment 5: Trace the network route

On Windows:

```bash
tracert example.com
```

This displays the route taken by packets toward the destination, subject to network filtering and routing behavior.

## 14. Why This Knowledge Matters

Understanding what happens when a URL is entered is useful in several areas of software engineering.

**Frontend development**

Helps explain how browsers retrieve resources and render websites.

**Backend development**

Helps understand HTTP requests, APIs, server processing, and database communication.

**Cloud computing**

Helps explain DNS configuration, networking, load balancers, TLS certificates, and server deployment.

**Cybersecurity**

Provides a foundation for understanding encryption, certificates, network attacks, and secure communication.

**DevOps**

Helps with troubleshooting connectivity, monitoring services, configuring infrastructure, and diagnosing deployment problems.

## 15. Questions to Test Your Understanding

1. Why do we need DNS?
2. What is the purpose of an IP address?
3. What happens during the TCP three-way handshake?
4. Why is HTTPS more secure than plain HTTP?
5. What is the role of TLS?
6. What is the difference between HTTP and TCP?
7. Why does a backend communicate with a database?
8. What is the purpose of HTTP status codes?
9. What happens when a browser renders HTML and CSS?
10. How does caching reduce network and database workload?
11. How does HTTP/3 differ from HTTP/2 at the transport layer?
12. Why might a website fail to load even when its server is running?

## 16. Final Thoughts

A website loading in a browser might look like a simple operation, but it depends on several layers of technology working together.

DNS helps locate the server. Transport protocols carry information. TLS protects communication. HTTP defines the request and response. Backend applications process information, databases store it, and browsers render the final result.

Understanding these interactions helps us move beyond writing individual programs and start thinking about how the Internet and modern software systems actually work.

The next time you enter a URL, remember that your browser is coordinating an entire sequence of operations just to show you a webpage.
