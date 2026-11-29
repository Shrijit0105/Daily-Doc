# Why System Design Matters in Software Engineering

## 1. Introduction

Imagine building an application that allows students to register for courses.

Initially, the application has only 20 users. A simple backend and database might handle everything comfortably.

Now imagine that the application becomes popular and receives 100,000 users.

Suddenly, several questions appear:

- Can the server handle thousands of requests?
- What happens if the database becomes overloaded?
- How do we prevent duplicate registrations?
- What happens if the server crashes?
- How do we store and retrieve information efficiently?
- Can we add new features without breaking existing functionality?

These are system design problems.

**System design is the process of planning how different components of a software application work together to satisfy functional and non-functional requirements.**

It focuses on architecture, communication, data storage, scalability, reliability, security, and maintainability.

## 2. Why writing code is not enough

Programming focuses on implementing individual instructions and algorithms.

System design focuses on how those pieces fit together.

Consider a simple online shopping application.

The application might require:

- User authentication.
- Product management.
- Shopping carts.
- Order processing.
- Payment integration.
- Inventory management.
- Notifications.

Writing each feature independently is not enough.

We must decide:

- Where should the data be stored?
- How should different services communicate?
- How should payment failures be handled?
- How do we prevent two customers from purchasing the same last item?
- What happens when traffic increases?

These decisions influence the entire application.

Good system design reduces unnecessary complexity and makes future improvements easier.

## 3. Functional and non-functional requirements

Before designing a system, we need to understand what it must do.

### Functional requirements

These describe the features and operations of the application.

For an online shopping platform:

- Users can register and log in.
- Users can search for products.
- Users can add products to a cart.
- Users can place orders.
- Users can view order history.

### Non-functional requirements

These describe how well the system should operate.

Examples:

- Performance.
- Scalability.
- Reliability.
- Availability.
- Security.
- Maintainability.
- Fault tolerance.

A system can technically perform every required function but still be poorly designed if it is too slow, unreliable, or difficult to maintain.

## 4. Understanding a basic system architecture

A typical web application can be represented using three major components.

```text
             USER
               |
               v
           WEB BROWSER
               |
               v
          BACKEND SERVER
               |
               v
            DATABASE
```

### Frontend

The frontend provides the user interface.

Technologies include:

- HTML
- CSS
- JavaScript
- React
- Angular

### Backend

The backend processes requests and implements application logic.

Technologies include:

- Python
- Java
- PHP
- Node.js
- C#

### Database

The database stores information.

Examples:

- PostgreSQL
- MySQL
- MongoDB
- Redis

The components communicate through defined interfaces and protocols.

## 5. Client-server architecture

Client-server architecture divides responsibilities between clients and servers.

The client sends a request, and the server processes it and returns a response.

For example:

```http
GET /products/101
```

The backend might retrieve product information from PostgreSQL and return:

```json
{
    "id": 101,
    "name": "Mechanical Keyboard",
    "price": 2499
}
```

This separation allows the frontend and backend to evolve independently, provided they maintain compatible interfaces.

## 6. Monolithic architecture

A monolithic application contains multiple application responsibilities within one deployable application.

For example:

```text
            APPLICATION
                 |
      -----------------------
      |          |          |
   USERS      PRODUCTS    ORDERS
      |          |          |
      -----------------------
                 |
              DATABASE
```

A monolithic application may contain authentication, product management, and order processing in the same codebase and deployment unit.

### Advantages

- Easier to start developing.
- Simpler deployment initially.
- Straightforward communication between internal modules.
- Often suitable for small and medium-sized applications.

### Disadvantages

- A growing codebase can become difficult to maintain.
- Components may become tightly coupled.
- Scaling individual parts independently is difficult.
- Large deployments can become risky.

A monolithic architecture is not automatically bad. A well-structured monolith can support substantial applications.

## 7. Microservices architecture

Microservices divide an application into smaller, independently deployable services.

For example:

```text
                CLIENT
                   |
              API GATEWAY
                   |
       --------------------------
       |           |            |
       v           v            v
   USER SERVICE PRODUCT      ORDER SERVICE
                 SERVICE
       |           |            |
       v           v            v
   USER DB     PRODUCT DB     ORDER DB
```

Each service manages a specific business responsibility.

### Advantages

- Services can be deployed independently.
- Different services can scale separately.
- Teams can work on separate services.
- Failure isolation can be improved with proper design.

### Disadvantages

- Network communication introduces complexity.
- Monitoring becomes harder.
- Distributed data consistency requires careful handling.
- Deployment and infrastructure management become more complicated.

Microservices are useful when the scale, organizational structure, and operational requirements justify their complexity.

They are not a mandatory upgrade for every project.

## 8. Scalability

Scalability refers to a system's ability to handle increasing workloads.

Two common approaches are horizontal and vertical scaling.

### Vertical scaling

Increasing the resources of an existing machine.

Examples:

- More RAM.
- Faster CPU.
- More storage.
- Higher network capacity.

```text
       EXISTING SERVER
              |
              v
       MORE RESOURCES
```

### Horizontal scaling

Adding more machines or instances to distribute the workload.

```text
             CLIENTS
                |
                v
          LOAD BALANCER
                |
       -------------------
       |        |        |
       v        v        v
    SERVER 1 SERVER 2 SERVER 3
```

Horizontal scaling can improve capacity and resilience, but requires careful handling of shared state, sessions, data consistency, and failures.

## 9. Load balancing

A load balancer distributes incoming requests across multiple servers.

Without load balancing, one server may receive too many requests while others remain underused.

Common load-balancing approaches include:

- Round Robin.
- Least Connections.
- Weighted distribution.
- IP Hash.

Load balancers can also perform health checks and stop sending traffic to unhealthy instances.

## 10. Caching

Caching stores frequently accessed data in a faster storage layer.

Consider an application that receives thousands of requests for the same product information.

Repeatedly querying the database for unchanged information wastes resources.

A caching layer can help.

```text
          CLIENT
             |
             v
         BACKEND
             |
             v
          REDIS
          /   \
       HIT     MISS
        |       |
        v       v
      RETURN  DATABASE
                 |
                 v
              CACHE
```

Redis is commonly used for:

- Frequently accessed data.
- User sessions.
- Rate limiting.
- Temporary information.
- Real-time counters.

Caching improves performance, but introduces additional concerns such as expiration, stale data, and cache invalidation.

## 11. Database design

Databases are among the most important parts of a system.

A poor database design can create performance and consistency problems.

Important database concepts include:

- Normalization.
- Primary and foreign keys.
- Indexing.
- Transactions.
- Query optimization.
- Replication.
- Backup and recovery.

### SQL vs NoSQL

SQL databases such as PostgreSQL organize data using relational structures.

NoSQL databases such as MongoDB support different data models, including document-oriented storage.

The choice depends on:

- Data structure.
- Query patterns.
- Consistency requirements.
- Relationships between records.
- Operational requirements.

Choosing a database because it is popular is not a substitute for understanding the data.

## 12. Reliability and fault tolerance

A reliable system should continue operating correctly despite expected failures.

Consider an application running on three backend servers.

If one server crashes, the other two may continue serving requests.

This is possible when the architecture supports redundancy and appropriate failure handling.

Important concepts:

- Redundancy: Maintaining alternative resources.
- Failover: Switching to a healthy resource when another fails.
- Health checks: Detecting unhealthy components.
- Backups: Maintaining recoverable copies of data.
- Retry mechanisms: Reattempting certain failed operations.
- Circuit breakers: Temporarily stopping calls to an unhealthy dependency.

Retries must be designed carefully. Repeating a payment request without safeguards could accidentally charge a customer more than once.

## 13. Security in system design

Security should be considered from the beginning rather than added as an afterthought.

Important practices include:

- Authentication.
- Authorization.
- HTTPS.
- Input validation.
- Secure password hashing.
- Database access controls.
- Rate limiting.
- Secrets management.
- Logging and auditing.

Authentication answers: Who are you?

Authorization answers: What are you allowed to do?

For example, a student may view their own academic records but should not be allowed to modify another student's records.

## 14. API design

An API defines how different components communicate.

REST is a common architectural style for designing web APIs.

Example endpoints for a student management system:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /students | Retrieve students |
| GET | /students/1 | Retrieve one student |
| POST | /students | Create a student |
| PUT | /students/1 | Replace a student resource |
| PATCH | /students/1 | Partially update a student |
| DELETE | /students/1 | Delete a student |

Good API design should consider:

- Consistent naming.
- Appropriate HTTP methods.
- Meaningful status codes.
- Input validation.
- Authentication and authorization.
- Pagination.
- Error handling.
- Versioning when needed.

## 15. Monitoring and observability

A system may work perfectly during development and fail under real-world conditions.

Monitoring helps engineers understand what is happening in production.

Three important concepts are:

### Logs

Records of events generated by an application.

Example:

```text
2026-11-29 10:30:00 INFO User login successful
2026-11-29 10:31:00 ERROR Database connection failed
```

### Metrics

Numerical measurements of system behavior.

Examples:

- CPU usage.
- Memory consumption.
- Request count.
- Error rate.
- Response time.

### Traces

Help follow a request as it travels through multiple services.

These three concepts provide different views of system behavior and are often grouped under observability.

## 16. A practical system design example: URL Shortener

Imagine building a service that converts long URLs into short links.

Example:

```text
Original:
https://example.com/articles/system-design-introduction

Short:
https://short.example/abc123
```

### Functional requirements

1. Users can submit long URLs.
2. The system generates unique short codes.
3. Users can access the original URL through the short link.
4. The system redirects users to the original URL.

### Non-functional requirements

1. Fast redirects.
2. High availability.
3. Unique short codes.
4. Protection against abusive requests.
5. Reliable storage.

### Basic architecture

```text
             USER
               |
               v
          WEB SERVER
               |
               v
          APPLICATION
               |
          -----------
          |         |
          v         v
        REDIS    POSTGRESQL
        CACHE     DATABASE
```

### How it works

1. A user submits a long URL.
2. The backend validates the URL.
3. The backend generates a unique short code.
4. The mapping is stored in PostgreSQL.
5. When someone visits the short URL, the backend checks Redis.
6. If the mapping exists in Redis, the original URL is retrieved.
7. Otherwise, PostgreSQL is queried and the result may be cached.
8. The user is redirected.

This is a simplified architecture. A production implementation would also need to consider code collisions, expiration policies, abuse prevention, analytics, and database availability.

## 17. Important system design concepts to learn

| Concept | Why it matters |
|---|---|
| Load balancing | Distributes incoming traffic |
| Caching | Reduces repeated expensive operations |
| Database indexing | Improves query performance |
| Replication | Maintains additional data copies |
| Sharding | Distributes data across multiple database partitions or servers |
| Message queues | Enable asynchronous communication |
| CDN | Delivers content closer to users |
| Rate limiting | Controls excessive requests |
| Fault tolerance | Helps systems handle failures |
| CAP theorem | Explores consistency and availability trade-offs during network partitions in distributed systems |

These concepts become increasingly important as applications grow.

## 18. How to approach a system design problem

A structured approach helps prevent random technology selection.

Follow these steps:

1. Understand the problem.
2. Identify functional requirements.
3. Identify non-functional requirements.
4. Estimate expected traffic and data volume.
5. Define the main components.
6. Design the database and APIs.
7. Identify possible bottlenecks.
8. Consider failure scenarios.
9. Add appropriate scaling strategies.
10. Review security, cost, and maintainability.

The goal is not to use every technology available. The goal is to choose the simplest architecture that satisfies the requirements.

## 19. Practical experiment

Design a basic online learning platform.

It should support:

- Student registration.
- Login and authentication.
- Course creation.
- Course enrollment.
- Video lesson access.
- Progress tracking.
- Course completion.

Your task:

1. Write down the functional requirements.
2. Write down the non-functional requirements.
3. Draw a basic client-server architecture.
4. Identify the backend components.
5. Design the database tables.
6. Define the main API endpoints.
7. Decide where caching could help.
8. Explain how the system could handle 10,000 concurrent users.
9. Identify three possible failure scenarios.
10. Suggest ways to improve reliability.

Do not immediately jump into microservices. Start with a well-structured monolithic design and explain when a more distributed architecture might become necessary.

## 20. Questions to test your understanding

1. What is system design?
2. What is the difference between functional and non-functional requirements?
3. How does a monolithic architecture differ from microservices?
4. What is horizontal scaling?
5. Why is a load balancer useful?
6. How does caching reduce database workload?
7. What is database replication?
8. What is sharding?
9. Why is fault tolerance important?
10. What is the difference between authentication and authorization?
11. Why do distributed systems need monitoring?
12. Why should we not use microservices for every project?

## 21. Final thoughts

Writing code solves individual problems. System design helps us understand how those solutions work together as a complete application.

A good software engineer should be able to think beyond individual functions and consider:

- How the system behaves under heavy traffic.
- How information is stored and protected.
- How components communicate.
- What happens when something fails.
- How the application can evolve over time.

System design is not only for experienced architects working on massive applications. Even a small project benefits from good architectural decisions.

Start with simple systems, understand their components, identify their limitations, and gradually explore more complex designs.

The objective is not to build the most complicated system. It is to build the right system for the problem.
