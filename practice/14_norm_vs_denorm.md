# System Design Lesson #14: Normalization (1NF to BCNF) vs. Denormalization

* **Primary Video:** [Database Normalization Explained (1NF, 2NF, 3NF, BCNF)](https://www.youtube.com/watch?v=5GDTIUVlHB8)
* **Reference Notes:** `notes/02_Databases_SQL_NoSQL_ACID.md`

---

## Your Assignment (Fill This File Directly)

### 1. Normalization Basics (1–2 Lines Each)
1. **What problem does Normalization solve (`1NF` $\to$ `3NF`), and why do transactional SQL systems normalize by default?**
   > it solves 99% of insertion , deletion and updation anamoly

2. **What is Denormalization, and what is its exact trade-off (Reads vs. Writes / Consistency)?**
   > Denormalization is process of delibrately adding redundant data or precomputed values into normalized data to speed up reads , ar the cost of slower writes , more storage and added consistency burden

---

### 2. Real-World Case Study: Social Media `comment_count`
Suppose Instagram has a `posts` table (100M rows) and a `comments` table (5B rows).  
Every time a user opens their feed (showing 20 posts), the app must display the **comment count** under each post.

1. **Normalized approach:** How would you compute the count with `COUNT(*)` / `JOIN`, and why does that collapse at 50,000 reads/sec? *(2 sentences)*
   > 5B rows we need to go for each single post , for 20 posts 20 times , it will be insane for any no. of replicas, with no way to cache the results as it changes everytime someone comments

2. **Denormalized approach:** How do you add `comment_count` directly onto `posts`, and how do you keep it accurate when a user adds or deletes a comment? *(2–3 sentences)*
   > Instead maintain a varaible comment_count directly , increment it with insertion (new comment ) and decrement it with deletetion , accurate value will be reflected and no need to scan this big dataset just for count
