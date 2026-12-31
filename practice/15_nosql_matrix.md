# System Design Lesson #15: NoSQL Databases (Document, Key-Value, Columnar & Graph)

* **Primary Video:** [How do NoSQL databases work? Simply Explained!](https://www.youtube.com/watch?v=0buKQHokLK8)
* **Secondary Video (Scaling/Sharding Context):** [Database Sharding Explained](https://www.youtube.com/watch?v=K7iRfOs-aUw)
* **Reference Notes:** `notes/02_Databases_SQL_NoSQL_ACID.md`

> [!TIP]
> **Watch Strategy:** Focus on **how data is physically stored** in each NoSQL family (JSON documents vs RAM hash-maps vs wide-column SSTables vs adjacency nodes/edges) and **what workload each is built to dominate**—don't memorize vendor marketing slogans.

---

## Your Assignment (Fill This File Directly)

### 1. Decision Matrix (Fill the 4 Cells per Row)
Compare **PostgreSQL (SQL)**, **MongoDB (Document)**, **Redis (Key-Value)**, and **Cassandra (Wide-Column)** across these 5 dimensions:

| Dimension | PostgreSQL (SQL) | MongoDB (Document) | Redis (Key-Value) | Cassandra (Wide-Column) |
| :--- | :--- | :--- | :--- | :--- |
| **Data Model** | *(e.g. Strict tables + rows)* | | | |
| **Primary Strength** | | | | |
| **Typical Latency / Storage** | | | | |
| **Scaling Model (Vertical vs Horizontal Sharding)** | | | | |
| **When NOT to use it** | | | | |

---

### 2. Real-World Architecture Mapping (1–2 Lines Each)
Which database family (and exact tech: **Postgres / MongoDB / Redis / Cassandra / Neo4j**) would you pick for each scenario, and **why**?

1. **Social network "Friends of Friends" recommendation engine (3-hop traversal across millions of users):**
   > 

2. **IoT Fleet Telemetry ingesting 500,000 sensor writes/sec across 10 regions with append-only time-series lookups:**
   > 

3. **E-commerce Product Catalog where Shoes have `size`/`color`, Laptops have `RAM`/`CPU`/`GPU`, and Cameras have `megapixels`:**
   > 

4. **API Rate Limiter + User Session Store needing sub-millisecond reads and automatic key expiration (TTL):**
   > 

5. **Food Delivery Wallet & Order Ledger (`payments`, `orders`, `balances`) where losing $1 or double-charging is unacceptable:**
   > 
