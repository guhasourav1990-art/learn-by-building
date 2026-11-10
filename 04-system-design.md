# List 4: System design (27 concepts + 10 build projects)

System design means: how do you build something that many people use at the same time, without it falling over or costing too much?

> **The big idea:** there are only a few building blocks. "Design Instagram", "design a URL shortener" and "design a taxi app" are the same blocks in a different order: caching, queues, replicas, load balancing and monitoring. Learn the blocks, and every question becomes a remix.

> **Note on sources:** this list is my own selection and wording, based on the common advice that a small set of concepts covers most design questions. It is not copied from any one post.

## A tiny example of "thinking in numbers"

A URL shortener might see about 400 reads per second but only about 40 writes per second. Reads are ten times more common, so the first thing to add is a **cache**: keep popular answers in fast memory.

An app that is up 99.9% of the time is still down about **8 hours 45 minutes a year** (0.1% of 8,760 hours). If that is too much, you need **replicas**: more than one copy, so one failing does not stop the service.

Notice the pattern: a number leads to a decision.

---

## The 27 concepts

**Basics**
1. **Client and server:** a request goes out, an answer comes back.
2. **Latency vs throughput:** how long one request takes vs how many you handle per second.
3. **Scaling up vs out:** a bigger machine vs more machines.
4. **Load balancing:** spreading requests across machines.
5. **Availability maths:** what "99.9%" really means in hours.

**Data**
6. **SQL vs NoSQL:** tables with strict rules vs flexible stores built for scale.
7. **Indexing:** a lookup shortcut, like a book index.
8. **Replication:** keeping copies of data on several machines.
9. **Sharding:** splitting data across machines so no one machine holds it all.
10. **Consistency and CAP:** when a network breaks, you choose between "always answer" and "always be correct".
11. **Caching:** keep common answers close and fast.
12. **CDN:** keep copies of files near the user.

**Talking between parts**
13. **APIs:** the agreed way for parts to ask each other for things.
14. **Queues:** a waiting line that lets slow work happen later.
15. **Publish and subscribe:** one message, many listeners.
16. **Streaming:** a never-ending flow of events.
17. **Idempotency:** doing the same request twice has the same result as once.
18. **Retries and backoff:** try again, but wait longer each time.
19. **Rate limiting:** stop one user from using everything.

**Staying up**
20. **Health checks and failover:** notice a broken part and switch to a spare.
21. **Backpressure:** tell fast senders to slow down when the receiver is full.
22. **Circuit breakers:** stop calling something that keeps failing.
23. **Consensus (basics):** how several machines agree on one answer.
24. **Disaster recovery:** how to come back after losing a whole site.

**Running it**
25. **Monitoring and SLOs:** measure what users feel and set a target.
26. **Security basics:** who are you, and what are you allowed to do.
27. **Cost:** every design choice has a price; know it.

## An 8-week plan (about 8 to 10 hours a week)

| Week | Focus | Concepts |
|---|---|---|
| 1 | Basics and numbers | 1-5 |
| 2 | Data storage | 6-9 |
| 3 | Consistency and caching | 10-12 |
| 4 | Talking between parts | 13-16 |
| 5 | Safe retries | 17-19 |
| 6 | Staying up | 20-24 |
| 7 | Running it | 25-27 |
| 8 | Put it together: design three full systems out loud | all |

---

## The 10 build projects

Building a tiny version teaches more than reading about it. Each project is small on purpose.

### 1. URL shortener 🟢

```mermaid
flowchart LR
  U["User"] --> API["API"]
  API --> CA{"In cache?"}
  CA -->|"yes: fast"| RD["Redirect"]
  CA -->|"no"| DB[("Database")]
  DB --> CA2["Fill the cache"] --> RD
```

*Reads are common, so a cache serves popular links.*
- **Build:** a service that turns a long link into a short one and redirects.
- **Why:** it teaches reads vs writes, ID creation and caching.
- **Steps:** 1) API to create a short link. 2) Store the mapping. 3) Redirect on visit. 4) Add a cache for popular links. 5) Measure with a load test.
- **Done when:** repeat visits are served from cache and you can show the speed difference.

### 2. Rate limiter 🟢

```mermaid
flowchart LR
  RQ["Request"] --> RL{"Rate limiter: token left?"}
  RL -->|"yes"| SV["Service"]
  RL -->|"no"| E["429: too many requests"]
  RL --> RDS[("Shared counter in Redis")]
```

*A gate with a shared counter, so the limit holds across servers.*
- **Build:** a gate that allows only N requests per user per minute.
- **Why:** it protects a service fairly.
- **Steps:** 1) Fixed-window counter. 2) Improve to a token bucket. 3) Store counts in Redis. 4) Test with many parallel requests.
- **Done when:** the (N+1)th request is rejected and the limit works across two server copies.

### 3. LRU cache 🟢

```mermaid
flowchart LR
  G["get(key)"] --> HM["Hash map: finds the item fast"]
  HM --> MV["Move the item to the front of the list"]
  P["put(key) when full"] --> EV["Remove the item at the back: least recently used"]
```

*A hash map for speed plus a list for order.*
- **Build:** a cache that throws away the least recently used item when full.
- **Why:** it teaches eviction, the heart of caching.
- **Steps:** 1) Use a hash map plus a linked list. 2) Add get and put. 3) Add a size limit. 4) Test the eviction order.
- **Done when:** both get and put take constant time and tests pass.

### 4. Consistent hashing ring 🟡

```mermaid
flowchart LR
  K["Key"] --> H["Hash onto a ring"]
  H --> N["Next server clockwise owns it"]
  S1["Server 1"] --- S2["Server 2"] --- S3["Server 3"]
  NEW["Add Server 4"] --> MV["Only about 1/4 of keys move"]
```

*Adding a server moves few keys, which is why sharding survives growth.*
- **Build:** a way to spread keys across servers so adding a server moves few keys.
- **Why:** it explains how sharding survives growth.
- **Steps:** 1) Place servers on a ring. 2) Map keys to the next server. 3) Add virtual nodes. 4) Add a server and count how many keys moved.
- **Done when:** adding a server moves only about 1/N of the keys.

### 5. Key-value store with a write-ahead log 🟡

```mermaid
flowchart LR
  W["Write"] --> LG["1. Append to the log file"]
  LG --> MEM["2. Update memory"]
  MEM --> ACK["3. Acknowledge"]
  CR["Crash and restart"] --> RP["Replay the log"] --> MEM
```

*Write to the log first, so a crash loses nothing that was acknowledged.*
- **Build:** a small database that survives a crash.
- **Why:** it teaches durability.
- **Steps:** 1) Write each change to a log file first. 2) Keep data in memory. 3) On restart, replay the log. 4) Kill the process mid-write and check recovery.
- **Done when:** no acknowledged write is lost after a crash.

### 6. Message queue 🟡

```mermaid
flowchart LR
  P["Producer"] --> Q["Queue"]
  Q --> C["Consumer"]
  C -->|"ack"| DN["Done"]
  C -.->|"no ack"| Q
  Q -->|"after N tries"| DLQ["Dead-letter queue"]
```

*A message is only removed after it is acknowledged.*
- **Build:** a queue with producers, consumers and retries.
- **Why:** it teaches delivery guarantees.
- **Steps:** 1) Producers add messages. 2) Consumers take and acknowledge them. 3) Unacknowledged messages come back. 4) After N tries, send to a dead-letter queue.
- **Done when:** a crashing consumer never loses a message.
- **In my repos:** the `queue` module in [terraform-modules](https://github.com/guhasourav1990-art/terraform-modules).

### 7. Load balancer 🟡

```mermaid
flowchart LR
  C["Clients"] --> LB["Load balancer"]
  LB --> S1["Server 1"]
  LB --> S2["Server 2"]
  LB --> S3["Server 3: unhealthy"]
  HC["Health checks"] --> LB
  style S3 fill:#fdd,stroke:#c00
```

*Requests skip servers that fail their health check.*
- **Build:** a program that spreads requests across servers and skips broken ones.
- **Why:** it teaches health checks and routing.
- **Steps:** 1) Round-robin. 2) Add health checks. 3) Remove a failing server. 4) Add least-connections.
- **Done when:** killing a server causes no failed requests after the health check interval.

### 8. Chat with publish and subscribe 🟡

```mermaid
flowchart LR
  U1["User 1"] --> WS1["Chat server 1"]
  U2["User 2"] --> WS2["Chat server 2"]
  WS1 --> PS[("Pub/sub channel: room 42")]
  PS --> WS2
  WS2 --> U2
```

*A shared channel lets users on different servers chat.*
- **Build:** a chat where messages reach everyone in a room.
- **Why:** it teaches pub/sub, ordering and presence.
- **Steps:** 1) WebSocket server. 2) Rooms. 3) Broadcast through a pub/sub channel so many servers work. 4) Show who is online.
- **Done when:** two users on different server copies chat in the same room.

### 9. Web crawler 🔴

```mermaid
flowchart LR
  SD["Seed URLs"] --> Q["URL queue"]
  Q --> F["Fetch politely: delay per site"]
  F --> PA["Parse links"]
  PA --> SEEN{"Already seen?"}
  SEEN -->|"no"| Q
  SEEN -->|"yes"| SK["Skip"]
```

*A queue, a seen-set to avoid loops, and good manners.*
- **Build:** a crawler that visits pages politely and avoids loops.
- **Why:** it teaches queues, deduplication and politeness.
- **Steps:** 1) A queue of URLs. 2) Fetch and parse links. 3) Skip seen pages (a set or Bloom filter). 4) Respect robots.txt and delay per site.
- **Done when:** it crawls a small site fully with no repeats.

### 10. Notification service 🔴

```mermaid
flowchart LR
  R["Request + idempotency key"] --> Q["Queue"]
  Q --> W["Workers: send with retries and backoff"]
  W --> PV["Email / push provider"]
  W -.->|"still failing"| DLQ["Dead-letter queue"]
  W --> TR[("Delivery tracking")]
```

*Reliable delivery: retry safely, never send twice, never lose.*
- **Build:** a service that sends email or push messages reliably.
- **Why:** it combines queues, retries, idempotency and backpressure.
- **Steps:** 1) Accept a request. 2) Queue it. 3) Workers send with retries and backoff. 4) Use idempotency keys so a retry never sends twice. 5) Track failures.
- **Done when:** a provider outage delays messages but never duplicates or loses them.

---

## How to practise "design out loud"

For any design question, say these six things in order: **requirements, numbers, simple design, trade-offs, what fails, what you would revisit.** My worked examples follow this shape in [platform-architecture](https://github.com/guhasourav1990-art/platform-architecture/tree/main/docs/system-design).
