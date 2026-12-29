

# System Architecture and System Design: A Complete Engineering Foundation

**Category:** Computer Science / Software Engineering / System Design  
**Level:** Beginner to Intermediate  
**Focus:** Architecture, Scalability, Distributed Systems, Backend Engineering and Cloud Infrastructure

---

# 1. What Is System Architecture?

System Architecture is the structural design of a software system.

It defines:

- How different components communicate.
- How information flows through the system.
- Where data is stored.
- How requests are processed.
- How security is maintained.
- How the system handles failures.
- How the system grows when users increase.

Think of a software application as a building.

A building requires:
- A foundation.
- Structural support.
- Electrical systems.
- Water supply.
- Ventilation.
- Security.
- Proper connections between different sections.

Similarly, a software system requires frontend components, backend services, databases, networking, authentication, infrastructure and communication protocols.

**System architecture defines how these components work together.**

## System Architecture vs System Design

These terms are closely related but have slightly different focuses.

| System Architecture | System Design |
|---|---|
| Defines the overall structure | Defines how components work |
| Focuses on major components | Focuses on implementation details |
| Defines communication patterns | Defines APIs, schemas and algorithms |
| Establishes architectural decisions | Refines technical decisions |

Architecture establishes the structural direction. System design turns that direction into a workable technical solution.

---

# 2. Fundamental Components of a Software System

A typical web application contains several major components.

## 2.1 Client / Frontend

The frontend is the interface through which users interact with an application.

Examples:
- Websites.
- Mobile applications.
- Desktop applications.
- Admin dashboards.

Technologies:
- HTML
- CSS
- JavaScript
- React
- Angular
- Vue

Responsibilities:
- Display information.
- Collect user input.
- Send requests to backend services.
- Display responses.
- Manage interface state.

## 2.2 Backend / Application Server

The backend processes business logic and manages application operations.

Responsibilities:
- Authentication.
- Authorization.
- Business logic.
- Data processing.
- API handling.
- Database communication.
- Payment processing.

Technologies:
- Node.js and Express.
- Python and FastAPI.
- Django.
- Java and Spring Boot.
- Go.

## 2.3 Database

A database stores and manages application information.

Two major categories:

### Relational Databases

Store structured information in tables.

Examples:
- PostgreSQL.
- MySQL.
- Microsoft SQL Server.

Useful for:
- Banking.
- E-commerce.
- Financial transactions.
- Inventory management.

### NoSQL Databases

Support different data models, including documents, key-value pairs and wide-column structures.

Examples:
- MongoDB.
- Redis.
- Cassandra.

Useful for:
- Flexible document storage.
- Caching.
- Large-scale distributed data workloads.

Choosing a database depends on data structure, consistency requirements, query patterns and operational needs.

## 2.4 Networking and Communication

Networking connects system components.

Important concepts:
- DNS.
- TCP/IP.
- HTTP and HTTPS.
- TLS.
- Load balancing.
- Reverse proxies.
- Firewalls.
- API communication.

## 2.5 Infrastructure

Infrastructure provides the computing resources required to operate a system.

Examples:
- Virtual machines.
- Containers.
- Cloud platforms.
- Storage systems.
- Networking services.
- Monitoring systems.

Cloud providers:
- AWS.
- Microsoft Azure.
- Google Cloud Platform.

---

# 3. Common Software Architecture Patterns

Architecture patterns provide reusable approaches to organizing software.

## 3.1 Monolithic Architecture

A monolithic application is built and deployed as one main application unit.

Its components may include:
- User authentication.
- Product management.
- Payment processing.
- Order management.
- Database access.

All these modules exist within one application deployment.

### Advantages

- Easier initial development.
- Simpler deployment.
- Easier debugging in smaller applications.
- Less network communication between internal modules.

### Disadvantages

- Large applications can become difficult to maintain.
- Scaling individual modules independently is difficult.
- A poorly isolated failure can affect the entire application.
- Large deployments can become slower and riskier.

A monolith is not automatically bad. Many successful applications use well-structured monolithic architectures.

## 3.2 Microservices Architecture

Microservices divide an application into smaller, independently deployable services.

For example, an e-commerce application might contain:

- User Service.
- Product Service.
- Inventory Service.
- Order Service.
- Payment Service.
- Notification Service.

Each service owns a particular business responsibility.

### Advantages

- Independent deployment.
- Independent scaling.
- Clear service boundaries.
- Different services can use different technologies when justified.

### Disadvantages

- More infrastructure complexity.
- Network failures become important.
- Distributed transactions are difficult.
- Monitoring and debugging require more effort.
- Service communication introduces latency.

**Important:** Microservices are not automatically better than monoliths. They solve particular organizational and scaling problems while introducing new operational challenges.

## 3.3 Layered Architecture

Layered architecture divides an application into logical layers.

A common structure:

1. Presentation Layer.
2. Application / Service Layer.
3. Business Logic Layer.
4. Data Access Layer.
5. Database Layer.

Example:

```text
User
 |
 v
Frontend
 |
 v
API / Controller
 |
 v
Service Layer
 |
 v
Repository / Data Access
 |
 v
Database
```

Responsibilities:

- Presentation: Handles user interaction.
- Controller: Receives and validates HTTP requests.
- Service: Coordinates application operations.
- Repository: Handles data access.
- Database: Stores persistent information.

This separation improves maintainability and testability.

## 3.4 Event-Driven Architecture

In event-driven architecture, components communicate through events.

An event represents something that has happened.

Examples:
- UserRegistered.
- OrderPlaced.
- PaymentCompleted.
- ProductStockUpdated.

Example flow:

```text
Customer Places Order
        |
        v
    Order Service
        |
        v
   Publish Event
        |
        v
    Message Broker
      /       \
     v         v
Inventory   Notification
 Service       Service
```

Technologies:
- Apache Kafka.
- RabbitMQ.
- Amazon SQS.
- Google Pub/Sub.

Advantages:
- Loose coupling.
- Asynchronous processing.
- Easier integration of independent consumers.

Challenges:
- Duplicate events.
- Event ordering.
- Retry handling.
- Eventual consistency.
- Debugging distributed workflows.

---

# 4. Essential System Design Concepts

These concepts are central to building scalable systems.

## 4.1 Scalability

Scalability is the ability of a system to handle increasing workloads.

Imagine a website initially serving 100 users.

After becoming popular, it receives 100,000 users.

Can the system handle the additional requests?

That is a scalability problem.

Two major approaches exist.

### Vertical Scaling

Increase the resources of an existing machine.

For example:

```text
Before:
4 CPU Cores
8 GB RAM

After:
16 CPU Cores
32 GB RAM
```

Advantages:
- Relatively simple.
- Often requires fewer architectural changes.

Disadvantages:
- Hardware limits exist.
- Can become expensive.
- Does not provide unlimited growth.

### Horizontal Scaling

Add more machines or instances.

```text
          Load Balancer
          /     |     \
         v      v      v
       App 1  App 2  App 3
```

Advantages:
- Supports distributed workloads.
- Allows independent capacity increases.
- Can improve availability.

Disadvantages:
- Requires coordination.
- Introduces distributed-system complexity.
- Requires careful handling of shared state.

## 4.2 Load Balancing

A load balancer distributes incoming requests across multiple backend instances.

Without load balancing:

```text
Users
  |
  v
Single Server
```

With load balancing:

```text
           Users
             |
             v
        Load Balancer
        /     |     \
       v      v      v
    Server  Server  Server
      1       2       3
```

Benefits:
- Better distribution of workloads.
- Improved availability.
- Reduced pressure on individual servers.

Common algorithms:

**Round Robin:** Distributes requests in sequence.

**Least Connections:** Sends traffic to the server with fewer active connections.

**Weighted Round Robin:** Distributes requests according to configured server weights.

Load balancing does not automatically solve every performance problem. A shared database or overloaded downstream service can still become a bottleneck.

## 4.3 Caching

Caching stores frequently accessed information temporarily so that it can be retrieved faster.

Example:

A product page receives 10,000 requests.

Instead of querying the database for every request, frequently accessed product information can be cached.

```text
Client
  |
  v
Backend
  |
  v
Check Cache
  |
  +---- Cache Hit ----> Return Data
  |
  +---- Cache Miss ---> Database
                            |
                            v
                       Update Cache
```

Common caching systems:
- Redis.
- Memcached.
- Browser Cache.
- CDN Cache.

Important concepts:

- Cache Hit: Requested data exists in the cache.
- Cache Miss: Requested data is not available.
- TTL: Time To Live, defining how long cached data remains valid.
- Cache Invalidation: Removing or updating outdated cached information.

Caching improves performance but creates a consistency challenge: cached information can become stale.

## 4.4 Database Replication

Replication means maintaining copies of database data across multiple database instances.

A common model:

```text
        Primary Database
          /       \
         v         v
      Replica 1  Replica 2
```

The primary database handles writes, while replicas can serve read requests.

Benefits:
- Read scalability.
- Improved availability.
- Additional copies of data.

However, replication can introduce replication lag. A recent write might not immediately appear on a replica.

## 4.5 Database Sharding

Sharding divides a dataset across multiple database instances.

Example:

A user database contains 1 million users.

Instead of storing everything on one database, records can be divided by user ID.

```text
User IDs 1 - 100000
        |
        v
      Shard 1

User IDs 100001 - 200000
        |
        v
      Shard 2

User IDs 200001 - 300000
        |
        v
      Shard 3
```

Benefits:
- Distributes storage.
- Distributes query workloads.
- Supports large datasets.

Challenges:
- Choosing a shard key.
- Rebalancing data.
- Cross-shard queries.
- Distributed transactions.

Sharding is an advanced scaling technique, not something every small application needs.

---

# 5. Availability, Reliability and Fault Tolerance

A system should not simply work under ideal conditions. It should also behave predictably when something fails.

## 5.1 Availability

Availability describes how often a system is operational and accessible.

It is commonly expressed as a percentage.

| Availability | Approximate yearly downtime |
|---|---:|
| 99% | 3.65 days |
| 99.9% | 8.76 hours |
| 99.99% | 52.6 minutes |
| 99.999% | 5.26 minutes |

These are theoretical annual downtime equivalents, assuming a 365-day year.

## 5.2 Reliability

Reliability describes the ability of a system to perform its intended functions correctly over time.

A system can be available but unreliable.

For example:
- The application responds.
- However, it calculates incorrect billing amounts.

It is available, but it is not reliable.

## 5.3 Fault Tolerance

Fault tolerance is the ability of a system to continue operating despite component failures.

Examples:
- Multiple application instances.
- Database replicas.
- Automatic failover.
- Retry mechanisms.
- Redundant network connections.

## 5.4 Health Checks

Health checks help determine whether a service is operating correctly.

Example using Express:

```javascript
app.get("/health", (req, res) => {
    res.status(200).json({
        status: "healthy"
    });
});
```

A basic health endpoint indicates that the application can respond.

Production systems may need separate checks for:
- Application health.
- Database connectivity.
- Dependency health.
- Readiness to receive traffic.

## 5.5 Retry and Timeout

A timeout prevents a service from waiting indefinitely for another service.

A retry attempts an operation again after a failure.

Example:

```text
Service A
   |
   v
Request to Service B
   |
   v
Request Timeout
   |
   v
Retry with Backoff
   |
   v
Try Again
```

Retries should be controlled.

Repeated retries can overload an already struggling service.

Exponential backoff increases the waiting period between retries.

Example:

```text
Attempt 1: Wait 1 second
Attempt 2: Wait 2 seconds
Attempt 3: Wait 4 seconds
Attempt 4: Wait 8 seconds
```

For operations that change data, retries must also consider idempotency.

---

# 6. CAP Theorem and Distributed Systems

The CAP theorem is an important concept in distributed database design.

It describes a trade-off involving three properties:

**Consistency (C):** Every read receives the latest successfully written value, according to the system's consistency model.

**Availability (A):** Every request to a non-failing node receives a response, even if that response may not contain the latest data.

**Partition Tolerance (P):** The system continues operating despite communication failures between parts of the distributed system.

When a network partition occurs, a distributed system cannot guarantee both strong consistency and availability for every request.

It must make a trade-off.

### Example

Imagine two database nodes:

```text
Database A  <---- Network Failure ----> Database B
```

A user updates their bank balance through Database A.

Database B has not received the update.

The system must decide:

- Reject or delay certain operations to preserve consistency.
- Or respond to requests even though some data may be outdated.

Real distributed systems use different consistency models depending on business requirements.

For banking transactions, correctness and strong consistency are extremely important.

For some social media feeds, temporary inconsistency may be acceptable.

**CAP is specifically about behaviour during network partitions, not a general rule that every system must permanently choose only two properties.**

---

# 7. API Architecture and Communication

APIs allow different software components to communicate.

## 7.1 REST APIs

REST is an architectural style commonly used for HTTP-based APIs.

Example endpoints:

```http
GET /api/products
GET /api/products/101
POST /api/products
PUT /api/products/101
DELETE /api/products/101
```

HTTP methods:

| Method | Purpose |
|---|---|
| GET | Retrieve information |
| POST | Create or submit information |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |

## 7.2 GraphQL

GraphQL allows clients to request specific fields from an API.

Example:

```graphql
query {
  product(id: 101) {
    name
    price
    category
  }
}
```

Useful when clients need flexible data selection.

## 7.3 gRPC

gRPC is a high-performance remote procedure call framework.

It commonly uses:
- HTTP/2.
- Protocol Buffers.
- Strongly defined service contracts.

It is frequently used for communication between backend services.

## 7.4 API Gateway

An API Gateway provides a central entry point for API requests.

```text
           Client
              |
              v
          API Gateway
          /    |    \
         v     v     v
       User  Product Order
      Service Service Service
```

Responsibilities can include:
- Request routing.
- Authentication.
- Rate limiting.
- Request validation.
- Logging.
- API version management.

An API Gateway does not replace business logic inside backend services.

---

# 8. Security in System Architecture

Security must be considered from the beginning.

Important concepts:

## Authentication

Verifies who a user is.

Examples:
- Password authentication.
- Multi-factor authentication.
- OAuth-based login.
- Passkeys.

## Authorization

Determines what an authenticated user is allowed to do.

Example:

A customer can view their own orders but cannot access another customer's private order details.

## Encryption

Protects information from unauthorized access.

Two important categories:

- Encryption in transit: Protects information travelling between systems, commonly using TLS.
- Encryption at rest: Protects stored data using encryption.

## Rate Limiting

Controls how frequently a client can make requests.

It helps protect APIs from excessive traffic and certain abuse patterns.

## Secrets Management

Sensitive credentials should not be hardcoded into source code.

Examples:
- Database passwords.
- API keys.
- Access tokens.
- Private keys.

Use environment variables or dedicated secrets-management systems, with appropriate access controls.

## Additional Security Practices

- Input validation.
- Output encoding.
- Secure session management.
- SQL injection prevention.
- Protection against cross-site scripting.
- Least-privilege access.
- Audit logging.
- Regular dependency updates.

---

# 9. Cloud Architecture

Cloud infrastructure provides resources for deploying and operating applications.

A simplified cloud architecture:

```text
              Internet
                 |
                 v
             DNS Service
                 |
                 v
             CDN / WAF
                 |
                 v
          Load Balancer
                 |
                 v
          Application Layer
           /           \
          v             v
       Backend 1     Backend 2
           \           /
            v         v
             Database
                 |
                 v
           Object Storage
```

Common AWS services:

| Service | Purpose |
|---|---|
| EC2 | Virtual computing instances |
| S3 | Object storage |
| RDS | Managed relational database |
| DynamoDB | Managed NoSQL database |
| CloudFront | Content delivery network |
| Route 53 | DNS and domain services |
| Elastic Load Balancing | Traffic distribution |
| Lambda | Serverless functions |
| CloudWatch | Monitoring and logging |
| IAM | Identity and access management |

## Containers

Containers package an application with its dependencies.

Docker is commonly used for containerization.

Example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 5000

CMD ["npm", "start"]
```

This is a simplified Dockerfile for a Node.js application. A production image should also consider dependency locking, non-root execution, image size and build security.

## Container Orchestration

Kubernetes manages containerized applications across clusters of machines.

It helps with:
- Container scheduling.
- Scaling.
- Service discovery.
- Health monitoring.
- Rolling updates.
- Recovery of failed workloads.

Docker packages and runs containers. Kubernetes coordinates containers across infrastructure.

---

# 10. Monitoring and Observability

A system needs visibility into its internal behaviour.

Three major observability signals:

### Logs

Records of events that occur inside an application.

Example:

```text
2026-12-29 10:30:00
INFO: User login successful
```

### Metrics

Numerical measurements of system behaviour.

Examples:
- CPU usage.
- Memory usage.
- Request count.
- Error rate.
- Response time.

### Traces

Follow a request as it travels through multiple services.

Example:

```text
Frontend
   |
   v
API Gateway
   |
   v
Order Service
   |
   v
Payment Service
   |
   v
Database
```

Distributed tracing helps identify where delays or failures occur.

Popular tools:
- Prometheus.
- Grafana.
- OpenTelemetry.
- AWS CloudWatch.
- Jaeger.

---

# 11. Designing an E-Commerce System: Practical Case Study

Let's design a simplified online shopping platform.

## Requirements

The application should allow customers to:

1. Register and log in.
2. Browse products.
3. Search products.
4. Add products to a cart.
5. Place orders.
6. Make payments.
7. Track order status.

Administrators should be able to:
- Add products.
- Update prices.
- Manage inventory.
- View orders.

## High-Level Architecture

```text
                  Customers
                      |
                      v
               React Frontend
                      |
                      v
                  API Gateway
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       User        Product      Order
       Module       Module      Module
          |           |           |
          v           v           v
       User DB    Product DB    Order DB
                                  |
                                  v
                           Payment Gateway
                                  |
                                  v
                           Payment Result
```

This diagram represents logical modules. They do not need to be separate microservices.

## Suggested Technology Stack

| Component | Technology |
|---|---|
| Frontend | React |
| Backend | Node.js + Express |
| Database | PostgreSQL |
| Cache | Redis |
| Authentication | Secure session or token-based authentication |
| API | REST |
| Object Storage | AWS S3 |
| Deployment | Docker + Cloud Infrastructure |
| Monitoring | CloudWatch / Prometheus |

## Order Processing Flow

```text
Customer clicks Place Order
          |
          v
Backend validates cart
          |
          v
Check product availability
          |
          v
Create pending order
          |
          v
Initiate payment
          |
          v
Payment Gateway processes payment
          |
          v
Verify payment result
          |
          v
Update order status
          |
          v
Send confirmation
```

Important engineering considerations:

- Do not trust payment success information coming only from the frontend.
- Verify payment through the payment provider's trusted server-side mechanism.
- Use idempotency to prevent duplicate order or payment processing.
- Handle payment timeouts and delayed notifications.
- Reserve inventory safely.
- Store transaction records.
- Use database transactions where appropriate.

## How Should the System Scale?

Suppose the platform grows from 100 customers to 100,000 customers.

Potential improvements:

1. Add multiple backend instances.
2. Introduce load balancing.
3. Cache frequently accessed product information.
4. Optimize database queries.
5. Add database read replicas where appropriate.
6. Use a CDN for static assets and images.
7. Introduce asynchronous background jobs.
8. Monitor bottlenecks before making architectural changes.

Do not add every technology immediately. Architecture should respond to actual requirements and measured problems.

---

# 12. Important System Design Terms

| Term | Meaning |
|---|---|
| Latency | Time taken to complete a request |
| Throughput | Number of operations processed per unit of time |
| Bandwidth | Data transfer capacity |
| Bottleneck | Component limiting system performance |
| Availability | How often a system is accessible |
| Fault Tolerance | Ability to continue despite failures |
| Scalability | Ability to handle increased workload |
| Redundancy | Additional resources for backup or resilience |
| Replication | Maintaining copies of data |
| Sharding | Dividing data across multiple storage units |
| Consistency | Rules governing the visibility and correctness of data |
| Idempotency | Repeating an operation produces the same intended effect |
| CDN | Distributed content delivery network |
| Reverse Proxy | Server that receives requests and forwards them to backend servers |
| Message Broker | Infrastructure for exchanging messages between services |
| SLA | Service Level Agreement |
| SLO | Service Level Objective |
| RTO | Target time to restore a service after disruption |
| RPO | Target maximum amount of data loss measured in time |

---

# 13. How to Approach a System Design Problem

When designing a system, avoid immediately choosing technologies.

Follow a structured process.

## Step 1: Understand Requirements

Determine:
- Who will use the system?
- What operations must it support?
- What information does it store?
- What are the security requirements?

## Step 2: Identify Functional Requirements

These describe what the system must do.

Example:
- Users can log in.
- Users can search products.
- Users can place orders.

## Step 3: Identify Non-Functional Requirements

These describe how well the system should operate.

Examples:
- Performance.
- Availability.
- Security.
- Scalability.
- Maintainability.
- Reliability.

## Step 4: Estimate Workload

Consider:
- Number of users.
- Requests per second.
- Database size.
- Storage requirements.
- Traffic patterns.

## Step 5: Design the High-Level Architecture

Identify:
- Frontend.
- Backend.
- Database.
- Cache.
- External services.
- Communication pathways.

## Step 6: Design Data Models and APIs

Define:
- Database tables.
- Relationships.
- API endpoints.
- Request and response formats.

## Step 7: Identify Bottlenecks and Failure Points

Ask:
- What happens if the database fails?
- What if traffic increases?
- What if payment processing times out?
- What if a service becomes unavailable?

## Step 8: Improve the Architecture

Choose suitable solutions based on the actual problem.

Do not introduce complexity just because a technology is popular.

---

# 14. Practical Engineering Exercises

### Exercise 1: Design a Student Management System

Requirements:
- Student registration.
- Login.
- Course enrollment.
- Attendance management.
- Result management.
- Admin dashboard.

Draw the architecture and identify the database entities.

### Exercise 2: Design a Banking Application

Requirements:
- Account creation.
- Balance inquiry.
- Money transfer.
- Transaction history.
- Authentication.

Think about:
- Database transactions.
- Consistency.
- Security.
- Audit logging.
- Duplicate transaction prevention.

### Exercise 3: Design a Video Streaming Platform

Requirements:
- User accounts.
- Video upload.
- Video streaming.
- Search.
- Recommendations.

Think about:
- Object storage.
- CDN.
- Video processing.
- Metadata databases.
- Content delivery.

### Exercise 4: Improve a Slow E-Commerce Website

Imagine the website takes five seconds to load product pages.

Investigate possible causes:
- Inefficient database queries.
- Large images.
- Missing caching.
- Slow backend processing.
- Network latency.

Propose improvements and explain why each would help.

---

# 15. Knowledge Check

Try answering these without looking at the document.

1. What is the difference between system architecture and system design?
2. Why might a monolithic architecture be better for an early-stage application?
3. What problem does a load balancer solve?
4. Explain vertical scaling and horizontal scaling.
5. Why is caching useful?
6. What is the difference between replication and sharding?
7. What happens during a network partition under the CAP theorem?
8. Why are retries dangerous when handling financial transactions?
9. What is the difference between authentication and authorization?
10. Why are logs, metrics and traces important?
11. What is the difference between Docker and Kubernetes?
12. Why should system architecture be based on requirements rather than technology trends?

---

# 16. Recommended Learning Roadmap

Study these subjects in sequence:

1. Computer Networks.
2. Operating Systems.
3. Database Management Systems.
4. Backend Development.
5. API Design.
6. Software Architecture Patterns.
7. Distributed Systems.
8. Database Scaling.
9. Cloud Architecture.
10. Docker and Kubernetes.
11. System Design Case Studies.
12. Reliability Engineering and Observability.

### Recommended Resources

- System Design Primer: https://github.com/donnemartin/system-design-primer
- AWS Architecture Center: https://aws.amazon.com/architecture/
- Google Cloud Architecture Framework: https://cloud.google.com/architecture/framework
- Martin Fowler's Architecture Articles: https://martinfowler.com/architecture/

---

# Final Engineering Perspective

System architecture is not about using the maximum number of technologies or creating the most complicated infrastructure.

It is about making the right technical decisions for a particular problem.

A good engineer should understand:

- Why a component exists.
- What responsibility it owns.
- How it communicates with other components.
- What happens when it fails.
- How it affects performance.
- How it can evolve as requirements change.

**Remember this engineering principle:**

> Good architecture makes a system understandable, maintainable, reliable and capable of evolving.

The objective is not simply to build software that works today. It is to build software that can continue working as the world around it changes.

