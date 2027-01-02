

# Designing Systems for 100+ Users: Scalability, Load Balancing, Sharding and Distributed Architecture

## 1. Introduction

Imagine you develop an e-commerce application.

Initially, only you and a few friends use it. The application works perfectly. Pages load quickly, database queries execute without noticeable delays, and the server handles every request.

Now imagine the application becomes popular:

- 100 users start using it.
- 500 users browse products simultaneously.
- 1,000 users place orders.
- 5,000 users access the platform during a sale.
- 50,000 users visit during a major promotional event.

Suddenly, the application starts experiencing:

- Slow response times.
- Database overload.
- Failed requests.
- Server crashes.
- Increased memory and CPU consumption.
- Network congestion.

The original architecture was designed for a small workload. It was not necessarily designed for a large number of simultaneous requests.

This is where **System Scalability and Distributed System Design** become important.

### What is scalability?

Scalability is the ability of a system to handle an increasing workload by increasing its available resources without unacceptable degradation in performance or reliability.

A scalable system should be capable of handling increasing:

- Users.
- Requests per second.
- Database operations.
- Data storage requirements.
- Background processing tasks.
- Network traffic.

### Important terminology

| Term | Meaning |
|---|---|
| Registered users | Total accounts created in the system |
| Active users | Users currently interacting with the application |
| Concurrent users | Users using the system at approximately the same time |
| Requests per second (RPS) | Number of requests processed every second |
| Throughput | Amount of work completed per unit of time |
| Latency | Time required to complete an operation |
| Availability | Percentage of time the system remains operational |
| Bottleneck | Component restricting overall system performance |

**Example:**

Suppose an application has 10,000 registered users, but only 200 users are active simultaneously.

The system does not necessarily need to process 10,000 requests at once.

It needs to be designed according to its actual workload, including peak concurrent activity.

---

## 2. Understanding the Basic Architecture

Before introducing advanced components, understand how a traditional web application works.

A typical application follows this structure:

```text
              USER
                |
                v
          Web Browser
                |
                v
           Web Server
                |
                v
         Backend Application
                |
                v
            Database
                |
                v
          Response to User
```

### Working process

1. A user opens the application.
2. The browser sends an HTTP request.
3. The web server receives the request.
4. The backend processes the business logic.
5. The backend communicates with the database if required.
6. The database returns the requested information.
7. The backend generates a response.
8. The browser displays the result.

This architecture is perfectly reasonable for learning and small applications.

However, when traffic increases, individual components can become bottlenecks.

For example:

- One application server may run out of CPU or memory.
- One database may struggle with thousands of queries.
- Repeated requests may unnecessarily retrieve the same information.
- Long-running operations may block application workers.

We need architectural improvements.

---

## 3. Vertical Scaling and Horizontal Scaling

These are two fundamental approaches to increasing system capacity.

### 3.1 Vertical Scaling (Scale Up)

Vertical scaling means increasing the resources of an existing machine.

For example:

An application initially runs on:

- 2 CPU cores.
- 4 GB RAM.
- 100 GB storage.

After increasing the workload, the machine is upgraded to:

- 8 CPU cores.
- 32 GB RAM.
- 500 GB storage.

The application still runs on one primary server, but that server has more resources.

```text
       BEFORE

    Application
         |
         v
   +-------------+
   | 2 CPU Cores |
   | 4 GB RAM    |
   +-------------+


       AFTER

    Application
         |
         v
   +-------------+
   | 8 CPU Cores |
   | 32 GB RAM   |
   +-------------+
```

**Advantages:**

- Relatively simple implementation.
- Less architectural complexity.
- No need to distribute application instances.
- Useful for small and medium workloads.

**Disadvantages:**

- Hardware upgrades have practical limits.
- Expensive high-performance machines.
- A single server can become a single point of failure.
- Scaling may require downtime depending on the infrastructure.

### 3.2 Horizontal Scaling (Scale Out)

Horizontal scaling means adding more machines or application instances to distribute the workload.

Instead of upgrading one server, we add additional servers.

```text
             USERS
                |
                v
          Load Balancer
                |
       +--------+--------+
       |        |        |
       v        v        v
    Server A Server B Server C
       |        |        |
       +--------+--------+
                |
                v
             Database
```

Each application server can process incoming requests.

**Advantages:**

- Increased processing capacity.
- Better fault tolerance.
- Easier incremental expansion.
- Traffic can be distributed between servers.

**Disadvantages:**

- More complex architecture.
- Requires traffic distribution.
- Session management becomes important.
- Distributed systems introduce network and consistency problems.

### Vertical vs Horizontal Scaling

| Feature | Vertical | Horizontal |
|---|---|---|
| Approach | Upgrade existing machine | Add more machines |
| Complexity | Lower | Higher |
| Hardware limit | Yes | Depends on architecture |
| Fault tolerance | Limited with one server | Can be improved |
| Cost | Powerful hardware can be expensive | Multiple instances add operational costs |
| Typical use | Smaller applications | Growing and distributed systems |

**Engineering insight:** Horizontal scaling is not automatically better. If your application has only a small workload, adding ten servers can create unnecessary cost and complexity.

---

## 4. Load Balancer

A load balancer distributes incoming network requests across multiple application servers.

It prevents one server from receiving all the traffic while other servers remain underutilized.

### Why do we need it?

Imagine 1,000 users send requests to an application.

Without load balancing:

```text
          1000 USERS
               |
               v
        +-------------+
        | Server A    |
        | Overloaded  |
        +-------------+
```

With load balancing:

```text
          1000 USERS
               |
               v
        +----------------+
        | Load Balancer  |
        +----------------+
          /      |      \
         v       v       v
     Server A Server B Server C
```

The load balancer distributes requests across available servers.

### 4.1 How does a load balancer work?

1. Receives incoming traffic.
2. Identifies available backend servers.
3. Selects a server according to its routing algorithm.
4. Forwards the request.
5. Receives the server's response.
6. Returns the response to the client.

### 4.2 Load Balancing Algorithms

#### A. Round Robin

Requests are distributed sequentially.

```text
Request 1 -> Server A
Request 2 -> Server B
Request 3 -> Server C
Request 4 -> Server A
Request 5 -> Server B
```

Useful when servers have approximately equal capacity and workloads.

#### B. Weighted Round Robin

Servers receive traffic according to their assigned weights.

Example:

| Server | Weight |
|---|---:|
| Server A | 5 |
| Server B | 3 |
| Server C | 2 |

Server A receives approximately 50% of the traffic, Server B 30%, and Server C 20%, assuming the configured weighting and traffic distribution behave as expected.

#### C. Least Connections

The load balancer forwards requests to the server currently handling the fewest active connections.

Useful when requests have significantly different processing durations.

#### D. IP Hash

A hash of the client's IP address is used to select a backend server.

This can help maintain a consistent routing destination, although it does not guarantee reliable session persistence in every network environment.

#### E. Least Response Time

Traffic is directed towards servers with favourable response times, often combined with connection counts.

The exact algorithm depends on the load balancer implementation.

### 4.3 Health Checks

A load balancer should not blindly send traffic to every server.

It performs health checks to determine whether servers are operational.

```text
           Load Balancer
                 |
       +---------+---------+
       |         |         |
       v         v         v
    Server A  Server B  Server C
     Healthy   Failed    Healthy
       |         X         |
       v                   v
    Receives             Receives
    Traffic              Traffic
```

If Server B fails its health checks, the load balancer can stop routing new requests to it.

### 4.4 Types of Load Balancers

| Type | Responsibility |
|---|---|
| Layer 4 | Routes TCP/UDP traffic using network and transport information |
| Layer 7 | Routes HTTP/HTTPS traffic using application information such as hostnames, paths and headers |

Examples:

- NGINX.
- HAProxy.
- AWS Elastic Load Balancing.
- Cloudflare Load Balancing.

**Important:** A load balancer distributes traffic. It does not magically increase the processing power of an individual application or eliminate database bottlenecks.

---

## 5. Application Servers and Stateless Architecture

An application server executes backend business logic.

Examples include:

- Node.js with Express.
- Python with Django.
- Java with Spring Boot.
- C# with ASP.NET Core.

When horizontal scaling is introduced, multiple application instances may process requests from the same user.

This introduces an important problem: session management.

### 5.1 Stateful Architecture

A stateful application server stores important user session information locally.

Example:

```text
User Login
    |
    v
Server A
    |
    v
Session stored in Server A memory
```

Suppose the next request reaches Server B.

Server B may not know that the user is already logged in.

This creates session consistency problems.

### 5.2 Stateless Architecture

In a stateless architecture, application instances do not depend on locally stored session state to process requests.

Shared state can be stored in an external system.

```text
             USERS
                |
                v
          Load Balancer
                |
       +--------+--------+
       |        |        |
       v        v        v
    Server A Server B Server C
       |        |        |
       +--------+--------+
                |
                v
         Shared Session Store
             (Redis)
```

The application servers can retrieve the required session information from a shared storage system.

Other approaches include signed tokens such as JWTs, provided token validation and expiration are handled correctly.

### Benefits

- Easier horizontal scaling.
- Better server replacement and recovery.
- Reduced dependency on individual application instances.
- Simpler load balancing.

**Important:** Stateless does not mean the application has no state. It means the application server does not rely on its own local memory as the authoritative location for shared session state.

---

## 6. Caching

Caching stores frequently accessed data in a faster storage layer so that the system does not need to repeatedly retrieve it from a slower source.

Consider an e-commerce platform.

Thousands of users repeatedly request:

- Product details.
- Categories.
- Product images.
- Popular product listings.
- Public configuration data.

Retrieving the same information from the database every time can create unnecessary load.

Caching reduces repeated database access.

### 6.1 Basic Cache Architecture

```text
          User Request
                |
                v
         Backend Server
                |
                v
           Check Cache
             /     \
          HIT       MISS
           |          |
           v          v
       Return      Query Database
       Data            |
                       v
                  Store in Cache
                       |
                       v
                  Return Data
```

### 6.2 Cache Hit

A cache hit occurs when requested data already exists in the cache.

The application retrieves the data directly.

### 6.3 Cache Miss

A cache miss occurs when the requested data is unavailable in the cache.

The application retrieves it from the database and may store it in the cache for future requests.

### 6.4 Types of Caching

| Cache Type | Purpose |
|---|---|
| Browser Cache | Stores resources in the user's browser |
| CDN Cache | Stores content near users geographically |
| Application Cache | Stores frequently used application data |
| Database Cache | Reuses query results or database pages |
| Distributed Cache | Shares cached data between application instances |

### 6.5 Redis

Redis is an in-memory data store commonly used for caching, session storage, counters, and certain coordination tasks.

Example:

```javascript
const redis = require("redis");

const client = redis.createClient();

await client.connect();

async function getProduct(productId) {
    const cacheKey = `product:${productId}`;

    // Check cache
    const cachedProduct = await client.get(cacheKey);

    if (cachedProduct) {
        return JSON.parse(cachedProduct);
    }

    // Fetch from database
    const product = await database.findProduct(productId);

    if (product) {
        await client.setEx(
            cacheKey,
            300,
            JSON.stringify(product)
        );
    }

    return product;
}
```

This example uses a five-minute cache expiration.

The database object and error handling are illustrative and would need to be implemented in a real application.

### 6.6 Cache Invalidation

One of the difficult problems in caching is keeping cached data consistent with the original data.

Suppose a product price changes from ₹1,000 to ₹900.

If the cache still contains ₹1,000, users may receive outdated information.

Common strategies:

- Time To Live (TTL): Automatically expire cached data after a defined duration.
- Write-through: Update the cache when the underlying data is written.
- Cache-aside: Application checks cache first and updates it after database retrieval or writes.
- Explicit invalidation: Remove or update cache entries when underlying data changes.

**Engineering insight:** Caching improves performance, but it introduces a data freshness problem. Not every type of data should have the same caching policy.

---

## 7. Database Scaling

The database is frequently one of the most important bottlenecks in a growing application.

Suppose 2,000 users are browsing an e-commerce platform.

Their activity may generate:

- Product searches.
- Product detail queries.
- User profile queries.
- Cart updates.
- Order creation.
- Payment status updates.

If every operation targets the same database instance, the database may become overloaded.

Database scaling involves several strategies.

### 7.1 Database Indexing

An index helps the database locate records without scanning every row.

Consider:

```sql
SELECT *
FROM users
WHERE email = 'user@example.com';
```

Without an appropriate index, the database may perform a full table scan.

An index can improve lookup performance:

```sql
CREATE INDEX idx_users_email
ON users(email);
```

However, indexes also consume storage and add overhead to insert, update, and delete operations.

Index design should be based on actual query patterns.

### 7.2 Database Read Replicas

A read replica is a copy of the primary database that can serve read queries.

Example:

```text
             Backend
                |
        +-------+-------+
        |               |
        v               v
   Primary DB       Read Replica
   (Writes)          (Reads)
        |
        v
   Replication
```

Typical responsibilities:

- Primary database: INSERT, UPDATE, DELETE.
- Read replicas: SELECT queries.

Benefits:

- Reduces read pressure on the primary database.
- Improves read capacity.
- Can improve availability and disaster recovery options.

However, replication may be asynchronous.

This means a recently committed update might not immediately appear on a replica.

This is called **replication lag**.

For operations requiring immediately consistent data, the application may need to read from the primary database.

### 7.3 Database Connection Pooling

Opening a new database connection for every request can become expensive.

Connection pooling maintains a reusable collection of database connections.

```text
          Application
               |
               v
       Connection Pool
        /     |     \
       v      v      v
    Conn 1  Conn 2  Conn 3
       |      |      |
       +------+------+
              |
              v
           Database
```

Benefits:

- Reduces connection establishment overhead.
- Limits excessive simultaneous database connections.
- Improves resource management.

---

## 8. Database Sharding

Sharding is a database scaling technique in which a large dataset is divided into smaller datasets called shards.

Each shard stores a portion of the overall data.

Instead of storing every record on one database server, records are distributed across multiple database servers.

### 8.1 Why do we need sharding?

Imagine a platform has 100 million user records.

A single database server may struggle with:

- Storage requirements.
- Query throughput.
- CPU and memory consumption.
- Write operations.
- Maintenance and scaling constraints.

Sharding distributes the workload.

### 8.2 Basic Sharding Architecture

```text
                 Application
                      |
                      v
                Shard Router
                      |
           +----------+----------+
           |          |          |
           v          v          v
        Shard 1    Shard 2    Shard 3
        Users      Users      Users
        1-1000     1001-2000  2001-3000
```

Each shard contains only a portion of the dataset.

### 8.3 Sharding Strategies

#### A. Range-Based Sharding

Data is distributed according to a range of values.

Example:

| Shard | User ID Range |
|---|---|
| Shard 1 | 1–1000 |
| Shard 2 | 1001–2000 |
| Shard 3 | 2001–3000 |

Advantages:

- Simple to understand.
- Range queries may be efficient.
- Easy to define initial partitions.

Disadvantages:

- Uneven traffic can overload particular shards.
- New records may concentrate on one shard.
- Requires careful partition management.

#### B. Hash-Based Sharding

A hash function determines which shard receives a record.

Example:

```python
def get_shard(user_id, total_shards):
    return hash(user_id) % total_shards

user_id = 105
total_shards = 4

shard_number = get_shard(user_id, total_shards)

print("Store user in shard:", shard_number)
```

Conceptually:

\[
Shard = hash(UserID) \bmod N
\]

Where:

- `UserID` is the partition key.
- `N` is the number of shards.
- `hash()` generates a hash value.

Advantages:

- Can distribute records relatively evenly when the key has suitable distribution.
- Easy to implement initially.

Disadvantages:

- Changing the number of shards can require extensive data redistribution.
- Poor partition keys can create hotspots.
- Range queries can become more difficult.

#### C. Directory-Based Sharding

A separate lookup service or directory maintains information about which shard stores a particular record.

Example:

```text
         User ID: 105
                |
                v
          Shard Directory
                |
                v
          Shard 2
```

Advantages:

- Flexible mapping.
- Shards can be reorganized without relying on a simple fixed hash formula.

Disadvantages:

- Directory becomes another system to maintain.
- Its availability and performance are important.
- Caching directory mappings introduces consistency considerations.

### 8.4 Consistent Hashing

Consistent hashing distributes keys across nodes using a hash ring.

Both keys and nodes are mapped onto the ring.

A key is assigned to the next node encountered according to the ring's defined direction.

When a node is added or removed, only a portion of keys generally need to move.

This is useful in distributed caching and some distributed storage systems.

Virtual nodes can improve distribution and reduce imbalance.

### 8.5 Choosing a Shard Key

A shard key determines how records are distributed.

Examples:

- User ID.
- Customer ID.
- Tenant ID.
- Geographic region.

A good shard key should:

- Distribute workload reasonably evenly.
- Avoid concentrating requests on one shard.
- Support important query patterns.
- Avoid requiring frequent cross-shard operations.

### 8.6 Problems Introduced by Sharding

Sharding increases complexity.

**Cross-shard queries:** A query involving records across multiple shards may require additional coordination.

**Cross-shard transactions:** Maintaining atomic transactions across shards is difficult and may require distributed transaction mechanisms.

**Rebalancing:** Moving records between shards requires planning and operational effort.

**Hotspots:** Some shards may receive substantially more traffic than others.

**Operational complexity:** Backups, monitoring, schema changes and recovery become more complicated.

**Important engineering principle:** Do not introduce sharding just because an application has crossed 100 users. First measure actual database bottlenecks and evaluate simpler optimisations.

---

## 9. Message Queues and Asynchronous Processing

Not every operation needs to be completed while the user waits for an HTTP response.

Consider an e-commerce application.

When a customer places an order, several tasks may follow:

1. Save order information.
2. Process payment.
3. Send confirmation email.
4. Update inventory.
5. Notify the warehouse.
6. Generate an invoice.

If every operation happens sequentially in the same request, the user may experience long delays.

A message queue helps separate tasks.

### 9.1 Queue Architecture

```text
             User
              |
              v
        Backend Server
              |
              v
         Message Queue
              |
       +------+------+
       |      |      |
       v      v      v
    Worker  Worker  Worker
       |      |      |
       v      v      v
    Email  Invoice  Inventory
```

The backend can publish a message to a queue.

Background workers consume messages and perform tasks independently.

### 9.2 Example

Suppose a user registers on a platform.

The backend:

1. Validates the registration.
2. Saves the user record.
3. Publishes a welcome-email task.
4. Returns a successful registration response.

A worker later sends the email.

### 9.3 Popular Message Queue Technologies

| Technology | Common Use |
|---|---|
| RabbitMQ | Message queuing and routing |
| Apache Kafka | Event streaming and high-throughput data pipelines |
| Amazon SQS | Managed message queues |
| Redis Streams | Stream-based message processing |

### 9.4 Important Queue Concepts

**Producer:** Creates and sends messages.

**Queue or topic:** Stores or distributes messages.

**Consumer:** Reads and processes messages.

**Acknowledgement:** Confirms successful processing.

**Retry:** Attempts processing again after failure.

**Dead Letter Queue (DLQ):** Stores messages that repeatedly fail processing.

### 9.5 Delivery Guarantees

Message systems may provide different delivery semantics:

- At-most-once: A message is delivered zero or one time.
- At-least-once: A message may be delivered more than once.
- Exactly-once: A carefully defined processing guarantee, whose practical meaning depends on the system and transaction boundaries.

A critical engineering practice is making consumers idempotent.

An idempotent operation can be safely repeated without producing unintended duplicate effects.

For example, a payment-processing worker should not charge a customer twice simply because a message was retried.

---

## 10. Content Delivery Network (CDN)

A CDN is a geographically distributed network of servers that delivers content from locations closer to users.

Imagine your application is hosted in India.

A user in Europe requests an image.

Without a CDN, the image may need to travel from the origin server in India.

With a CDN, a cached copy may be available from a nearby edge location.

```text
              Users
                |
        +-------+-------+
        |               |
        v               v
     India User      Europe User
        |               |
        v               v
    CDN Edge         CDN Edge
     India           Europe
        |               |
        +-------+-------+
                |
                v
          Origin Server
```

### What can a CDN deliver?

- Images.
- CSS files.
- JavaScript files.
- Videos.
- Fonts.
- Other cacheable static resources.

### Benefits

- Lower latency for cached content.
- Reduced origin-server traffic.
- Better content delivery during traffic spikes.
- Improved global distribution.

Examples:

- Cloudflare.
- Amazon CloudFront.
- Akamai.
- Fastly.

A CDN does not automatically solve slow database queries or inefficient backend code. It primarily improves content delivery.

---

## 11. API Gateway

An API Gateway acts as an entry point for requests going to backend services.

It can perform several responsibilities:

- Request routing.
- Authentication and authorisation integration.
- Rate limiting.
- Request validation.
- Logging.
- API version management.
- Response transformation.

Example:

```text
                 Client
                   |
                   v
               API Gateway
                   |
        +----------+----------+
        |          |          |
        v          v          v
      User       Product     Order
     Service     Service     Service
```

For example:

```text
GET /users/105
       |
       v
   User Service

GET /products
       |
       v
  Product Service

POST /orders
       |
       v
   Order Service
```

The API Gateway routes each request to the appropriate service.

**Difference between a load balancer and API Gateway:**

| Load Balancer | API Gateway |
|---|---|
| Distributes traffic between backend instances | Provides a central API entry point |
| Focuses on availability and traffic distribution | Focuses on API management and routing |
| Uses health checks and balancing algorithms | Can apply authentication, rate limits and transformations |
| Can operate at Layer 4 or Layer 7 | Typically understands application-level API requests |

They can work together in the same architecture.

---

## 12. Rate Limiting

A system should not allow one user or client to consume unlimited resources.

Rate limiting restricts the number of requests a client can make within a defined period.

Example:

```text
Maximum: 100 requests per minute

User A:
80 requests -> Allowed

User B:
100 requests -> Allowed

User C:
150 requests -> Some requests rejected
```

### Why is rate limiting important?

- Prevents accidental request flooding.
- Protects backend services.
- Reduces abuse.
- Controls resource consumption.
- Helps protect public APIs.

### Common algorithms

**Fixed Window Counter**

Counts requests within fixed time intervals.

**Sliding Window**

Tracks requests over a moving time period.

**Token Bucket**

Tokens are added to a bucket at a defined rate. Requests consume tokens.

**Leaky Bucket**

Processes requests at a controlled rate, smoothing bursts of traffic.

Rate limiting can be applied at an API Gateway, reverse proxy, application layer or other infrastructure component.

---

## 13. Reverse Proxy

A reverse proxy sits between clients and backend servers.

It receives client requests and forwards them to appropriate internal services.

```text
            Client
               |
               v
          Reverse Proxy
               |
       +-------+-------+
       |               |
       v               v
    Backend A       Backend B
```

Responsibilities may include:

- Request forwarding.
- TLS termination.
- Compression.
- Routing.
- Security filtering.
- Caching.

NGINX and HAProxy are commonly used in reverse-proxy configurations.

A reverse proxy and a load balancer can overlap in functionality, but they are not identical concepts.

A reverse proxy does not have to distribute traffic across multiple servers.

---

## 14. Microservices and Service Communication

As an application grows, developers may divide it into smaller independent services.

For example, an e-commerce platform might contain:

```text
               E-Commerce Platform
                        |
          +-------------+-------------+
          |             |             |
          v             v             v
      User Service  Product Service  Order Service
          |             |             |
          v             v             v
       User DB       Product DB      Order DB
```

Each service owns a particular business responsibility.

### Benefits

- Independent deployment.
- Independent scaling.
- Separation of responsibilities.
- Technology flexibility.
- Better team ownership boundaries.

### Challenges

- Network communication failures.
- Distributed data consistency.
- Service discovery.
- Monitoring complexity.
- Deployment complexity.
- Increased infrastructure requirements.

### Monolith vs Microservices

| Monolithic Architecture | Microservices Architecture |
|---|---|
| One main application | Multiple independent services |
| Simpler initial deployment | More complex deployment |
| Often easier local debugging | Distributed debugging required |
| Scaling may be application-wide | Services can scale independently |
| Shared codebase | Multiple service codebases or modules |

**Engineering insight:** A well-designed modular monolith can serve many users. Microservices are not a mandatory upgrade for every growing application.

---

## 15. Database Replication vs Sharding

These two concepts are often confused.

They solve different problems.

### Replication

Replication maintains copies of data across multiple database instances.

```text
        Primary Database
               |
         Replication
          /       \
         v         v
      Replica A  Replica B
```

Its main purposes include:

- Read scaling.
- Availability.
- Redundancy.
- Recovery.

### Sharding

Sharding divides the dataset into separate partitions.

```text
       Complete Dataset
              |
      +-------+-------+
      |       |       |
      v       v       v
   Shard A Shard B Shard C
```

Its main purpose is distributing storage and workload.

### Comparison

| Feature | Replication | Sharding |
|---|---|---|
| Data arrangement | Copies of data | Different portions of data |
| Main purpose | Availability and read scaling | Storage and workload distribution |
| Full dataset on each node? | Usually, depending on replication design | No, each shard stores a portion |
| Read scaling | Yes, with suitable replicas | Can distribute reads |
| Write scaling | Not automatically | Can distribute writes |
| Complexity | Moderate | Generally higher |

A system can use both replication and sharding.

Each shard may have its own replicas.

---

## 16. Monitoring, Logging and Observability

A scalable architecture must be measurable.

Without monitoring, developers may not know why an application is slowing down.

### Important metrics

| Metric | What it tells us |
|---|---|
| CPU utilisation | Processor workload |
| Memory usage | RAM consumption |
| Disk I/O | Storage read/write activity |
| Network throughput | Amount of network traffic |
| Request latency | Time taken to respond |
| Error rate | Frequency of failed requests |
| Database connections | Active and available connections |
| Queue depth | Number of pending messages |
| Cache hit ratio | How frequently requests find cached data |

### Three important observability concepts

**1. Logs**

Logs record events that happen inside the system.

Example:

```text
2027-01-02 10:30:15
INFO: User 105 logged in successfully
```

**2. Metrics**

Metrics provide numerical measurements over time.

Examples:

- Requests per second.
- CPU utilisation.
- Average latency.
- Error percentage.

**3. Distributed Tracing**

Tracing follows a request as it travels across multiple services.

Example:

```text
User Request
     |
     v
API Gateway
     |
     v
User Service
     |
     v
Order Service
     |
     v
Database
```

Tracing helps identify where delays occur.

### Popular tools

- Prometheus.
- Grafana.
- OpenTelemetry.
- AWS CloudWatch.
- ELK Stack.

---

## 17. Fault Tolerance and High Availability

A reliable system should continue providing important functionality even when individual components fail.

### Single Point of Failure (SPOF)

A Single Point of Failure is a component whose failure can cause the entire system or a critical part of it to become unavailable.

Example:

```text
           Users
             |
             v
        Load Balancer
             |
             v
        One Database
```

Even if the application servers are distributed, a single database may become a critical failure point.

### Strategies to improve availability

**Redundancy:** Maintain multiple instances of important components.

**Health Checks:** Detect unhealthy components.

**Failover:** Redirect operations to a healthy backup.

**Replication:** Maintain additional data copies.

**Backups:** Preserve recoverable data.

**Multi-AZ Deployment:** Distribute resources across separate availability zones where supported.

**Circuit Breaker:** Temporarily stop sending requests to an unhealthy dependency to prevent cascading failures.

### Circuit Breaker Concept

A circuit breaker commonly uses three states:

- Closed: Requests are allowed.
- Open: Requests are blocked temporarily.
- Half-open: A limited number of requests are tested to determine whether the dependency has recovered.

This helps prevent one failing service from overwhelming other services through repeated failed calls.

---

## 18. Putting Everything Together: Scalable E-Commerce Architecture

Now let's combine the major components.

Imagine building an e-commerce platform expected to handle increasing traffic.

```text
                    USERS
                       |
                       v
                    INTERNET
                       |
                       v
                      CDN
                       |
                       v
                Load Balancer
                       |
                       v
                  API Gateway
                       |
          +------------+------------+
          |            |            |
          v            v            v
       App Server   App Server   App Server
          A            B            C
          |            |            |
          +------------+------------+
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Redis       Message Queue   Services
       Cache           |             |
          |            v             |
          |         Workers          |
          |            |             |
          +------------+-------------+
                       |
                       v
                Database Layer
                       |
              +--------+--------+
              |        |        |
              v        v        v
           Shard A  Shard B  Shard C
              |        |        |
              v        v        v
           Replicas Replicas Replicas
```

This is a conceptual architecture, not a mandatory blueprint. Real systems may use different arrangements and omit components that do not solve an actual requirement.

### Request flow

Suppose a user opens the product listing page.

1. The browser requests the page.
2. The CDN serves cached frontend resources where available.
3. The request reaches the load balancer.
4. The load balancer selects a healthy application instance.
5. The API Gateway applies the required routing and policies.
6. The application checks Redis for cached product information.
7. If the cache contains the information, it returns the cached result.
8. Otherwise, the application queries the appropriate database shard.
9. The database returns the product information.
10. The application may cache the result.
11. The response is returned to the user.

Now suppose the user places an order.

1. The backend validates the request.
2. The order is recorded in the database.
3. Payment processing follows the required transaction and payment-provider workflow.
4. An event or message is published for suitable background operations.
5. Workers handle tasks such as notifications and invoice generation.
6. The user receives the order confirmation.

For critical business operations such as payments and inventory, the system must carefully handle retries, duplicate messages, transaction boundaries and consistency.

---

## 19. Practical Case Study: Designing for 100+ Concurrent Users

Let's design a small learning management system.

It has:

- Student registration.
- Login.
- Course listing.
- Video lessons.
- Assignments.
- Progress tracking.
- Quiz submissions.

### Initial requirements

Assume:

- 5,000 registered students.
- 100 concurrent users during normal activity.
- 500 concurrent users during examinations.
- Read-heavy course browsing.
- Frequent assignment submissions during deadlines.

These are hypothetical design assumptions, not measured performance results.

### Step 1: Identify the workload

Course browsing generates many read requests.

Assignment submissions generate writes.

Video delivery consumes significant network bandwidth.

Therefore, different parts of the system need different scaling strategies.

### Step 2: Design the application layer

Deploy multiple application instances behind a load balancer.

Use stateless application servers and external session management where required.

### Step 3: Optimise reads

Use Redis for frequently accessed course metadata.

Use a CDN or suitable video streaming infrastructure for video delivery.

### Step 4: Optimise the database

Add indexes for frequently queried columns.

Use connection pooling.

Evaluate read replicas if read traffic becomes a bottleneck.

### Step 5: Handle background tasks

Use a queue for:

- Email notifications.
- Assignment processing that can happen asynchronously.
- Report generation.
- Non-urgent analytics.

Keep operations that require immediate confirmation in the synchronous request path.

### Step 6: Protect the application

Implement:

- Authentication.
- Authorisation.
- Rate limiting.
- Input validation.
- Request timeouts.
- Monitoring.
- Database backups.

### Step 7: Load testing

Simulate concurrent users and observe system behaviour.

Possible tools:

- k6.
- Apache JMeter.
- Locust.

Measure:

- Requests per second.
- p50, p95 and p99 latency.
- Error rate.
- CPU and memory.
- Database query performance.

A system that works with 100 concurrent users in a development environment is not automatically production-ready for 100 concurrent users.

Infrastructure, workload patterns and testing conditions matter.

---

## 20. Important Performance Concepts

### 20.1 Latency

Latency is the time taken to complete an operation.

Example:

A user clicks Login.

The backend takes 200 milliseconds to process the request.

The measured response latency is approximately 200 ms, excluding any additional time outside the measurement boundary.

### 20.2 Throughput

Throughput measures how much work a system completes per unit of time.

Example:

A server processes 500 requests per second.

Its throughput is 500 RPS under the specified workload and test conditions.

### 20.3 Little's Law

Little's Law connects average concurrency, throughput and time spent in a system.

\[
L = \lambda W
\]

Where:

- \(L\) = Average number of requests in the system.
- \(\lambda\) = Average throughput.
- \(W\) = Average time spent in the system.

Example:

Suppose:

- Throughput = 100 requests per second.
- Average response time = 0.2 seconds.

Then:

\[
L = 100 \times 0.2
\]

\[
L = 20
\]

On average, approximately 20 requests are in the system.

This does not mean only 20 users are connected. It represents average in-flight work under the stated measurement assumptions.

### 20.4 Bottleneck Identification

A system's overall performance is often restricted by its slowest or most constrained component.

Example:

```text
Application Server: 1000 RPS capacity
Cache:              2000 RPS capacity
Database:            300 RPS capacity
```

Even if the application server and cache can process more requests, the database may limit the overall workload.

Increasing application servers alone will not necessarily solve this bottleneck.

---

## 21. Common Mistakes in Scalable System Design

### Mistake 1: Adding servers without identifying bottlenecks

More servers do not automatically solve database or network problems.

### Mistake 2: Sharding too early

Sharding creates operational complexity.

Optimise queries, indexes, connections and infrastructure first.

### Mistake 3: Caching everything

Some information must remain fresh and accurate.

Caching sensitive or frequently changing business data requires careful invalidation and consistency policies.

### Mistake 4: Ignoring database connection limits

Adding application servers can increase the total number of database connections.

Connection pooling and capacity planning are essential.

### Mistake 5: Treating a queue as a magic performance solution

Queues move work into asynchronous processing. They do not eliminate work.

If consumers process messages slower than producers create them, the queue grows.

### Mistake 6: Ignoring failure scenarios

A scalable system must consider:

- Server failure.
- Database failure.
- Network failure.
- Queue failure.
- Cache failure.
- Third-party API failure.

### Mistake 7: Building microservices without a reason

Microservices add operational and architectural complexity.

A modular monolith may be a better starting point.

---

## 22. How to Decide Which Component to Introduce

| Problem | Possible Solution |
|---|---|
| One application server is overloaded | Horizontal scaling and load balancing |
| Database reads are excessive | Indexing, caching, read replicas |
| Database storage or write workload is too large | Partitioning or sharding |
| Repeated static content requests | CDN |
| Long-running background operations | Message queues and workers |
| Excessive requests from one client | Rate limiting |
| Slow API routing or central API policies | API Gateway |
| Server-specific session problems | Shared session storage or suitable token-based authentication |
| Single component failure causes downtime | Redundancy and failover |
| Difficult debugging across services | Distributed tracing and centralised logging |
| Too many database connections | Connection pooling and capacity limits |

---

## 23. Learning and Implementation Roadmap

Learn these components in a practical order.

### Stage 1: Foundations

- HTTP and HTTPS.
- Client-server architecture.
- Backend servers.
- Databases.
- SQL indexing.
- Networking fundamentals.

### Stage 2: Scaling

- Vertical scaling.
- Horizontal scaling.
- Load balancing.
- Reverse proxies.
- Stateless architecture.
- Database connection pooling.

### Stage 3: Performance

- Redis caching.
- CDN.
- Query optimisation.
- Read replicas.
- Rate limiting.

### Stage 4: Distributed Architecture

- Message queues.
- Background workers.
- Database partitioning.
- Sharding.
- Replication.
- Microservices.

### Stage 5: Reliability and Operations

- Monitoring.
- Logging.
- Distributed tracing.
- Health checks.
- Failover.
- Circuit breakers.
- Load testing.

---

## 24. Practical Exercises

### Exercise 1: Load Balancer Design

You have three application servers.

Design a traffic distribution strategy for:

- Server A: 4 CPU cores.
- Server B: 8 CPU cores.
- Server C: 4 CPU cores.

Explain whether Round Robin or Weighted Round Robin is more appropriate.

### Exercise 2: Database Bottleneck

An application has:

- 10,000 registered users.
- 500 concurrent users.
- 2,000 database queries per second.

The database is experiencing high CPU utilisation.

Suggest at least four improvements before introducing sharding.

### Exercise 3: Sharding

You have 1 million user records.

Design a three-shard architecture.

Explain:

1. Your shard key.
2. Your distribution strategy.
3. How the application locates a user's shard.
4. What happens when a new shard is introduced.

### Exercise 4: Caching

An e-commerce platform repeatedly requests product information.

Design a cache-aside strategy.

Explain:

1. How a cache hit works.
2. How a cache miss works.
3. How long the data should remain cached.
4. How you would invalidate stale product information.

### Exercise 5: Asynchronous Processing

A customer places an order.

Identify which operations should happen synchronously and which can happen asynchronously.

Explain how you would prevent duplicate payment or notification processing.

### Exercise 6: Architecture Design

Design a learning platform capable of supporting 5,000 concurrent students during examinations.

Include:

- Load balancer.
- Application servers.
- Database.
- Caching.
- CDN.
- Queue.
- Monitoring.
- Fault tolerance.

Draw the architecture and explain the request flow.

---

## 25. Knowledge Check

Answer these without immediately looking at the explanations above.

1. What is the difference between vertical and horizontal scaling?
2. Why is a load balancer required when multiple application servers exist?
3. How does a health check help a load balancer?
4. Why can stateful sessions create problems in horizontally scaled systems?
5. What is the difference between a cache hit and a cache miss?
6. Why does caching introduce consistency challenges?
7. What is the difference between database replication and sharding?
8. Why is selecting a good shard key important?
9. What is consistent hashing, and why is it useful?
10. Why are message queues useful for background processing?
11. What is the difference between a reverse proxy and an API Gateway?
12. What is a single point of failure?
13. Why might adding more application servers increase database pressure?
14. What is the purpose of a CDN?
15. What does Little's Law explain?

---

## 26. Final Engineering Perspective

Building a system for more than 100 users is not simply about adding more servers.

It is about understanding how workload travels through the architecture and identifying which component becomes constrained as demand increases.

A strong system designer should be able to answer:

- Where does the request enter the system?
- How is traffic distributed?
- Where is application state stored?
- Which data should be cached?
- How are database reads and writes handled?
- When is sharding justified?
- Which operations can happen asynchronously?
- What happens when a component fails?
- How do we measure performance?
- How do we scale without introducing unnecessary complexity?

The goal is not to use every technology available.

The goal is to select the smallest, simplest architecture that satisfies the system's performance, reliability, security and business requirements.

**Remember: Scaling is an engineering decision backed by workload measurements, not a competition to collect infrastructure components.**

