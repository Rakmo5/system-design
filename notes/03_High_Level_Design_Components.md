# 🏗️ Cheat Sheet: High-Level Design (HLD) Building Blocks

This document summarizes core distributed systems components used in system design interviews.

---

## 1. Caching Strategies (Redis & Memcached)

### Cache Eviction Policies
1. **LRU (Least Recently Used)**: Evicts the item that hasn't been accessed for the longest time. (Implemented via `unordered_map` + Doubly Linked List in $O(1)$).
2. **LFU (Least Frequently Used)**: Evicts the item with the lowest access count.
3. **TTL (Time to Live)**: Items expire after a fixed duration (e.g. 5 minutes).

### Caching Write Strategies
* **Cache-Aside (Lazy Loading)**: App reads from Cache. On Cache Miss, App queries DB, writes to Cache, and returns data.
* **Write-Through**: App writes data to Cache, and Cache synchronously writes to DB before returning.
* **Write-Back (Write-Behind)**: App writes to Cache immediately; Cache batches writes and saves to DB asynchronously (super fast, but risk of data loss if cache crashes).

### Cache Pitfalls (Interview Traps!)
* **Cache Penetration**: Malicious queries for non-existent IDs bypass cache and hit DB repeatedly.  
  * *Fix*: Cache `null` values with short TTL, or use a **Bloom Filter**.
* **Cache Avalanche**: Hundreds of thousands of cache keys expire simultaneously at midnight, crashing the DB.  
  * *Fix*: Add random jitter to TTLs (e.g., `TTL = 300s + rand(0, 60s)`).
* **Cache Stampede (Thundering Herd)**: A high-traffic key expires, and 10,000 concurrent requests all miss and hit DB at the exact same millisecond.  
  * *Fix*: Mutex locks (only 1 thread regenerates cache).

---

## 2. Load Balancers & Proxies

* **L4 Load Balancing**: Operates at Transport Layer (TCP/UDP, routing based on IP and Port). Fast, but unaware of content.
* **L7 Load Balancing**: Operates at Application Layer (HTTP/HTTPS, routing based on URL path, headers, cookies).
* **Algorithms**:
  * **Round Robin**: Distributes requests sequentially.
  * **Least Connections**: Sends traffic to the server with fewest active connections.
  * **IP Hash**: Ensures a user consistently hits the same backend server (useful for in-memory sessions).

---

## 3. Message Queues: RabbitMQ vs Apache Kafka

| Feature | RabbitMQ | Apache Kafka |
| :--- | :--- | :--- |
| **Model** | Traditional Message Queue (Push model) | Distributed Commit Log (Pull model) |
| **Message Retention**| Deleted once consumed | Persisted on disk for days/weeks |
| **Throughput** | High (tens of thousands msgs/sec) | Ultra-High (millions of msgs/sec) |
| **Best Used For** | Task background jobs, complex routing | Event streaming, log aggregation, real-time analytics |

---

## 4. CAP Theorem (The Golden Law)

In any distributed network, you can only guarantee **2 out of 3**:
* **C (Consistency)**: Every read receives the most recent write or an error.
* **A (Availability)**: Every non-failing request receives a non-error response.
* **P (Partition Tolerance)**: The system continues to operate despite network packet loss/partition.

> **💡 Note**: Since network partitions are an inevitable physical reality of distributed systems, **you MUST choose P**. Therefore, your real-world architectural choice is always between **CP (Consistency)** vs **AP (Availability)**.

---

## 5. Distributed Architecture & Reliability Patterns

1. **Modular Monolith vs. Microservices**:
   * **Start with a Modular Monolith** (single deployable FastAPI/app process with strict internal module boundaries like `users/`, `orders/`, `payments/`).
   * Split into **Microservices** only when teams/scaling profiles diverge—avoid premature distributed-network overhead, latency, and debugging pain.
2. **gRPC vs. REST**:
   * **REST (HTTP/JSON):** Human-readable, browser-friendly, ideal for public/external client APIs.
   * **gRPC (HTTP/2 + Protocol Buffers):** Binary, strongly typed `.proto` contracts, streaming, 5x–10x smaller/faster payloads—ideal for **internal service-to-service** calls.
3. **Reliability: Circuit Breaker & Backpressure**:
   * **Circuit Breaker:** If a downstream payment or LLM service fails 5 times in 10s, **open the circuit** and fail fast immediately (e.g., return fallback) instead of piling up hanging threads across the whole backend; periodically probe (`half-open`) to recover.
   * **Backpressure:** When queues/workers fill up faster than consumers can drain them, push back with `429 Too Many Requests` or bounded queue sizes so the server doesn't OOM crash.
4. **Distributed Transactions: Saga & Transactional Outbox**:
   * **Saga Pattern:** Across microservices (Order Service $\to$ Payment Service $\to$ Delivery Service), avoid brittle 2-Phase Commit. Instead run sequential local transactions; if step 3 fails, execute **compensating actions** (e.g., `refund_payment()`, `cancel_order()`).
   * **Transactional Outbox:** Never do `db.commit()` followed by `kafka.publish()` in two separate steps (if the app crashes in between, DB updated but event was lost!). Write the event into an **`outbox` table inside the SAME DB transaction**, and have a relay worker publish it reliably to Kafka/RabbitMQ.
5. **Distributed Locks (`Redis SET NX EX`)**:
   * When multiple backend instances race to reserve the last concert seat or restaurant inventory item, use an atomic Redis lock (`SET lock:seat_42 uuid NX EX 10`)—and release it only if the UUID still matches (preventing one worker from deleting another's expired lock).
