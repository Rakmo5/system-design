# System Design Lesson #16: Database Replication (Read Replicas & Lag)

* **Primary Video:** [Database Replication Explained (in 5 Minutes)](https://www.youtube.com/watch?v=bI8Ry6GhMSE)
* **Secondary Video:** [Distributed Consensus and Data Replication strategies on the server](https://www.youtube.com/watch?v=GeGxgmPTe4c)
* **Reference Notes:** `notes/02_Databases_SQL_NoSQL_ACID.md`

---

## Your Assignment (Fill This File Directly)

### 1. Sync vs. Async Replication (2–3 Lines Each)
1. **What is the exact trade-off between Synchronous and Asynchronous Leader-Follower replication (write latency, durability, availability)? Why do most high-traffic web apps default to Async?**
   > 

2. **Failover Risk:** Suppose the Leader disk crashes permanently under **Async** replication and a Follower is promoted to Leader. What happens to writes from the last 500ms that hadn't shipped yet?
   > 

---

### 2. Production Case Study: Solving "Read-Your-Own-Writes"
You scale your app with **1 Postgres Leader** (writes) and **3 Async Read Replicas** (reads, lagging by ~300ms).  
A user edits their delivery address (`PATCH /profile` $\to$ Leader), and 50ms later their browser reloads `GET /profile` ($\to$ Read Replica). They see their **old address** and think the save failed!

**Describe 2 practical strategies to guarantee "Read-Your-Own-Writes" for that user *without* sending 100% of all users' reads back to the Leader:**
1. **Strategy 1 (Time/User-scoped routing):**
   > 

2. **Strategy 2 (Replication Offset / LSN / Cache token):**
   > 
