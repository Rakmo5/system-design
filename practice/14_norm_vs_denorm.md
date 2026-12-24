# System Design Lesson #14: Normalization (1NF to BCNF) vs. Denormalization

* **Primary Video:** [Database Normalization Explained (1NF, 2NF, 3NF, BCNF)](https://www.youtube.com/watch?v=5GDTIUVlHB8)
* **Reference Notes:** `notes/02_Databases_SQL_NoSQL_ACID.md`

---

## Your Assignment (Fill This File Directly)

### 1. Normalization Basics (1–2 Lines Each)
1. **What problem does Normalization solve (`1NF` $\to$ `3NF`), and why do transactional SQL systems normalize by default?**
   > *(Write here)*

2. **What is Denormalization, and what is its exact trade-off (Reads vs. Writes / Consistency)?**
   > *(Write here)*

---

### 2. Real-World Case Study: Social Media `comment_count`
Suppose Instagram has a `posts` table (100M rows) and a `comments` table (5B rows).  
Every time a user opens their feed (showing 20 posts), the app must display the **comment count** under each post.

1. **Normalized approach:** How would you compute the count with `COUNT(*)` / `JOIN`, and why does that collapse at 50,000 reads/sec? *(2 sentences)*
   > *(Write here)*

2. **Denormalized approach:** How do you add `comment_count` directly onto `posts`, and how do you keep it accurate when a user adds or deletes a comment? *(2–3 sentences)*
   > *(Write here)*
