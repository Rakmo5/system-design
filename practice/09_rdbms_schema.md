# System Design Lesson #9: Relational Databases (SQL / RDBMS) Architecture

* **Primary Video (PK, FK & Relationships — watch first ~45 mins):** [Database Design Course - Learn how to design and plan a database](https://www.youtube.com/watch?v=ztHopE5Wnpc)
* **Quick 2-Min Recap:** [SQL Explained in 100 Seconds](https://www.youtube.com/watch?v=zsjvFFKOm3c)
* **Reference Notes:** `notes/02_Databases_SQL_NoSQL_ACID.md`

---

## Your Assignment (Fill This File Directly)

### 1. Design Task: Normalized Schema for a Food Delivery App
> **Worked Example (Different Domain — Doctor Appointment App):**
> - `patients(id PK, name, phone UNIQUE)`
> - `doctors(id PK, name, specialty)`
> - `appointments(id PK, patient_id FK -> patients.id, doctor_id FK -> doctors.id, scheduled_at, status)`

Design a **normalized relational schema** for a **Food Delivery App** (like Zomato/Swiggy). List the **tables, primary keys (`PK`), foreign keys (`FK`), and key columns** (no full SQL `CREATE TABLE` syntax needed—schema notation like the example above is enough!):

1. **`users`** (customers): customer(id PK,phone UNIQUE,email UNIQUE)
2. **`restaurants`**: restaurant(id PK,phone UNIQUE,email UNIQUE)
3. **`menu_items`**:menus(id,restaurant_id FK->restaurants.id,string item UNIQUE,float price)
4. **`orders`**:(id PK,user_id FK-> users.id,restaurant_id->restaurants.id)
5. **`order_items`** *(Think: why do we need a separate `order_items` table instead of putting `menu_item_id` directly on `orders`?)*:
order_items(id,orders_id FK->orders.id)
---

### 2. Core Interview Question (Schema Integrity)
1. **Why should `order_items` store `unit_price_at_order` instead of only referencing `menu_items.price` via a foreign key?** *(2 sentences)*
   > *(Write here)*

2. **What is the difference between a Primary Key (`PK`) and a Foreign Key (`FK`), and what happens if you try to insert an order with a `user_id` that does not exist in `users`?** *(2–3 sentences)*
   > Primary key is used to uniquely identify the item in the table (like customer id) we can do indexing and searching with it , foregin key is the 
