# System Design Lesson #15: NoSQL Databases (Document, Key-Value, Columnar & Graph)

* **Primary Video:** [How do NoSQL databases work? Simply Explained!](https://www.youtube.com/watch?v=0buKQHokLK8)
* **Deep-Dive Video (Watch This One!):** [7 Database Paradigms (Redis, MongoDB, Cassandra, Neo4j, SQL)](https://www.youtube.com/watch?v=W2Z7fbCLSTw)
* **Reference Notes:** `notes/02_Databases_SQL_NoSQL_ACID.md`

> [!TIP]
> **Watch Strategy:** Focus on **how data is physically stored** in each NoSQL family (JSON documents vs RAM hash-maps vs wide-column SSTables vs adjacency nodes/edges) and **what workload each is built to dominate**—don't memorize vendor marketing slogans.

---

## Your Assignment (Fill This File Directly)

### 1. Decision Matrix (Fill the 4 Cells per Row)
Compare **PostgreSQL (SQL)**, **MongoDB (Document)**, **Redis (Key-Value)**, and **Cassandra (Wide-Column)** across these 5 dimensions:

| Dimension | PostgreSQL (SQL) | MongoDB (Document) | Redis (Key-Value) | Cassandra (Wide-Column) |
| :--- | :--- | :--- | :--- | :--- |
| **Data Model** | *(e.g. Strict tables + rows)* | Collection of json documents which are fast accessed by B+tree| Key value (hash to actual data) | coloumn type db , key and value no relations |
| **Primary Strength** | Structures , tables and joins (ACID)| Access and management of documents | Cache the data in ram for fast access| Fast writes|
| **Typical Latency / Storage** |disk | disk+  B+tree (1-10ms)(some type of key they use for fast search)| memory(<1ms)| disk(1-5ms)|
| **Scaling Model (Vertical vs Horizontal Sharding)** (nosql are both hori and ver scalable) | vertical| horizontal | Faster access , so probably horizontal and vertical| horizaontal 
| **When NOT to use it** | when data structure is not that clear and defined (when we have highly structured data and need to perform join operation) | when need to manage cache data  (when we need to manage clusters of documents) | for the disk data optimization (only use in memory layer) | when need frequent update /delete|

---

### 2. Real-World Architecture Mapping (1–2 Lines Each)
Which database family (and exact tech: **Postgres / MongoDB / Redis / Cassandra / Neo4j**) would you pick for each scenario, and **why**?

1. **Social network "Friends of Friends" recommendation engine (3-hop traversal across millions of users):**
   > Neo4j as this is enitity relation graph

2. **IoT Fleet Telemetry ingesting 500,000 sensor writes/sec across 10 regions with append-only time-series lookups:**
   > casandra ( just go on appending the data)

3. **E-commerce Product Catalog where Shoes have `size`/`color`, Laptops have `RAM`/`CPU`/`GPU`, and Cameras have `megapixels`:**
   > mongo , casandra (store the key as object hash and rest data in value of json like amazon does)

4. **API Rate Limiter + User Session Store needing sub-millisecond reads and automatic key expiration (TTL):**
   > Redis 

5. **Food Delivery Wallet & Order Ledger (`payments`, `orders`, `balances`) where losing $1 or double-charging is unacceptable:**
   > Postgress (ACID by default)
