# Redis and Caching: Understanding In-Memory Databases

## 1. Introduction

Imagine developing an application where thousands of users access the same information repeatedly.

For example, an e-commerce application might receive hundreds of requests for the same product details.

One way to handle these requests is to retrieve the information directly from the main database every time.

However, repeatedly accessing the database can increase its workload and affect application performance.

What if we could temporarily store frequently requested information somewhere that allows very fast access?

This is the basic idea behind caching.

One technology commonly used for this purpose is **Redis**.

Redis is an in-memory data store that supports different data structures and is widely used for caching, real-time applications, messaging, and other backend workloads.

I wanted to understand how Redis works, why it is fast, and how it can be integrated into a backend application.

## 2. What Is Redis?

Redis stands for Remote Dictionary Server.

It is an open-source, in-memory data structure store.

Unlike traditional database systems that commonly retrieve data from persistent storage, Redis primarily keeps its working dataset in memory (RAM).

This allows it to perform many operations with very low latency.

Redis supports several data structures, including:

- Strings
- Lists
- Sets
- Sorted Sets
- Hashes
- Streams

It is commonly used as a caching layer between an application and its primary database.

However, Redis is not limited to caching. It can also be used for session storage, counters, queues, rate limiting, and real-time data processing.

## 3. First, What Is Caching?

Caching means storing frequently accessed information in a location where it can be retrieved more quickly.

Let's consider an example.

Suppose we have an application that retrieves product information from MongoDB.

Without caching:

```text
User Request
     |
     v
Application Server
     |
     v
MongoDB Database
     |
     v
Product Information
     |
     v
User
```

Every request requires the application to query the database.

Now let's introduce Redis.

With caching:

```text
User Request
     |
     v
Application Server
     |
     v
Redis Cache
     |
     |---- Cache Hit ----> Return Cached Data
     |
     |---- Cache Miss
              |
              v
         MongoDB Database
              |
              v
         Store Result in Redis
              |
              v
         Return Data
```

Now the application can retrieve frequently requested information from Redis instead of repeatedly querying MongoDB.

This reduces the number of database queries and can improve response times.

## 4. Understanding Cache Hit and Cache Miss

Two important terms in caching are cache hit and cache miss.

### Cache Hit

A cache hit happens when the requested information is already available in the cache.

For example:

```text
Application requests product_101
          |
          v
Redis contains product_101
          |
          v
Cached information is returned
```

The application does not need to retrieve the same information from the primary database.

### Cache Miss

A cache miss happens when the requested information is not available in the cache.

For example:

```text
Application requests product_205
          |
          v
Redis does not contain product_205
          |
          v
Application queries MongoDB
          |
          v
Data is retrieved
          |
          v
Data is stored in Redis
```

The next request for the same product may become a cache hit.

The goal is to improve the proportion of requests that can be served from the cache.

## 5. Why Is Redis Fast?

One major reason is that Redis primarily operates with data in RAM.

Let's compare two storage types.

| RAM | SSD |
|---|---|
| Volatile memory | Non-volatile storage |
| Very low access latency | Generally higher access latency |
| Data is lost when power is removed unless persisted elsewhere | Data remains stored without power |
| More expensive per unit of capacity | Usually cheaper per unit of capacity |

RAM allows very fast data access, making it useful for workloads that require frequent reads and writes.

However, Redis performance is not determined by RAM alone. Its data structures, command execution model, networking, and workload also matter.

## 6. Understanding Redis Data Structures

Redis is interesting because it does not only store simple key-value pairs.

It provides several data structures for different types of problems.

### A. Strings

Strings are the simplest Redis data structure.

Example:

```redis
SET username "Arjun"
GET username
```

Output:

```text
"Arjun"
```

Strings can also store numbers.

For example:

```redis
SET visitors 100
INCR visitors
GET visitors
```

The result becomes:

```text
101
```

This is useful for counters and simple values.

### B. Lists

Redis lists store ordered collections of elements.

Example:

```redis
LPUSH tasks "Learn Python"
LPUSH tasks "Practice DSA"
LPUSH tasks "Study Redis"
```

Retrieve the elements:

```redis
LRANGE tasks 0 -1
```

Lists can be useful for task queues and other ordered collections.

### C. Sets

Sets store unique elements.

Example:

```redis
SADD skills "Python" "Java" "C++"
SADD skills "Python"
```

Even though Python is added twice, it is stored only once in the set.

Retrieve the values:

```redis
SMEMBERS skills
```

This is useful when we need to maintain unique collections.

### D. Hashes

Hashes store field-value pairs.

They are useful for representing objects.

Example:

```redis
HSET user:101 name "Arjun" age 21 city "Kolkata"
```

Retrieve a particular field:

```redis
HGET user:101 name
```

Retrieve all fields:

```redis
HGETALL user:101
```

This makes hashes useful for storing structured information.

### E. Sorted Sets

Sorted Sets store unique members associated with scores.

Example:

```redis
ZADD leaderboard 1500 "PlayerA"
ZADD leaderboard 1800 "PlayerB"
ZADD leaderboard 1200 "PlayerC"
```

Retrieve players in score order:

```redis
ZRANGE leaderboard 0 -1 WITHSCORES
```

This can be useful for leaderboards, ranking systems, and scoring applications.

## 7. Understanding TTL (Time To Live)

One problem with caching is that stored information may become outdated.

For example, imagine an e-commerce application where the price of a product changes.

If Redis continues returning the old price, users may see incorrect information.

Redis provides TTL, or Time To Live, to control how long a key remains available.

Example:

```redis
SET product:101 "Gaming Mouse"
EXPIRE product:101 60
```

This means the key will automatically expire after approximately 60 seconds.

We can also set an expiration directly:

```redis
SET session:101 "active" EX 300
```

The key will expire after 300 seconds.

To check the remaining lifetime:

```redis
TTL session:101
```

TTL is useful for temporary data such as:

- Login sessions
- OTP-related temporary records
- Cached product information
- Temporary verification tokens
- Short-lived application data

Expiration is not a complete solution to stale data, though. Applications still need an appropriate cache invalidation strategy.

## 8. What Is Cache Invalidation?

Cache invalidation means removing or updating cached information when it is no longer correct or relevant.

Let's take an example.

Suppose a product has a price of ₹2,000.

Redis stores:

```text
product:101 = ₹2,000
```

Now the administrator changes the price to ₹2,500 in MongoDB.

If Redis still contains ₹2,000, the application may return the old value.

One approach is to delete the cached value after updating the database.

```text
Update product in MongoDB
          |
          v
Delete product:101 from Redis
          |
          v
Next request queries MongoDB
          |
          v
New value is stored in Redis
```

This approach is commonly known as cache-aside invalidation.

It is important because caching introduces another copy of the data, and that copy must be managed properly.

## 9. Redis vs MongoDB

Both Redis and MongoDB are useful technologies, but they are designed around different priorities.

| Feature | Redis | MongoDB |
|---|---|---|
| Primary design | In-memory data structure store | Document database |
| Data model | Strings and multiple data structures | BSON documents |
| Typical use | Caching, counters, sessions | Persistent application data |
| Storage | Primarily RAM, with persistence options | Persistent storage |
| Querying | Commands based on keys and data structures | Rich document queries |
| Common role | Fast access layer | Primary application database |

They are not necessarily competitors.

A backend application can use both.

For example, MongoDB can store the main product records while Redis temporarily stores frequently accessed product information.

## 10. Does Redis Lose Data When the Server Restarts?

Since Redis primarily stores its working dataset in RAM, an important question is what happens when the system restarts.

Redis supports persistence mechanisms to preserve data.

Two important options are:

### A. RDB (Redis Database Backup)

RDB creates point-in-time snapshots of the dataset.

These snapshots can be used to restore data after a restart.

### B. AOF (Append Only File)

AOF records write operations so that Redis can reconstruct the dataset by replaying those operations during recovery.

Both approaches have different trade-offs involving durability, recovery time, and storage.

Redis can also operate without persistence when it is being used as a disposable cache.

## 11. Practical Experiment

Now let's try some Redis commands.

The following experiment assumes Redis is installed and running, with access to its command-line interface.

Start the Redis command-line interface:

```bash
redis-cli
```

Create a key:

```redis
SET student_name "Arjun"
```

Retrieve the value:

```redis
GET student_name
```

Create a counter:

```redis
SET total_visitors 0
INCR total_visitors
INCR total_visitors
```

Check its value:

```redis
GET total_visitors
```

Create a temporary key:

```redis
SET temporary_data "Learning Redis" EX 30
```

Check its remaining lifetime:

```redis
TTL temporary_data
```

Retrieve all keys in a small practice instance:

```redis
KEYS *
```

Note: Avoid using `KEYS *` on large production databases because it can block Redis while scanning the keyspace. For production exploration, `SCAN` is generally more appropriate.

## 12. Where Is Redis Used in Real Applications?

Redis is used in several areas of backend engineering.

**1. Session Management**

Applications can store session information so that users remain authenticated across requests.

**2. API Rate Limiting**

Redis can maintain request counters and help prevent users or clients from sending too many requests within a particular time window.

**3. Caching**

Frequently requested information can be stored temporarily to reduce database workload.

**4. Real-Time Leaderboards**

Sorted Sets can maintain scores and rankings efficiently.

**5. Message Processing**

Redis Streams and other messaging features can support communication between different application components.

**6. Real-Time Applications**

Redis can support features such as notifications, live updates, and messaging using its data structures and communication capabilities.

## 13. What I Learned

The main thing I understood is that a database does not always need to handle every request directly.

Sometimes, storing frequently accessed information in a separate, faster layer can reduce unnecessary database operations.

Redis provides this capability through its in-memory data structures.

I also learned about cache hits, cache misses, TTL, cache invalidation, persistence, and the differences between Redis and MongoDB.

However, caching is not something that should be added blindly. It introduces additional complexity, storage requirements, and the possibility of stale data.

The real challenge is deciding what information should be cached and how that information should be maintained.

## 14. Questions for Further Exploration

1. Why is RAM generally faster than SSD storage?
2. What is the difference between a cache hit and a cache miss?
3. Why is cache invalidation considered a difficult problem?
4. What happens when a Redis key reaches its TTL?
5. What is the difference between RDB and AOF persistence?
6. How can Redis be used to implement API rate limiting?
7. Can Redis replace MongoDB as the primary database for every application?
8. What happens when multiple application servers use the same Redis instance?
9. What is a cache stampede, and how can developers prevent it?

---

**Next learning target:** Build a small Python application that uses Redis as a caching layer in front of a database.
