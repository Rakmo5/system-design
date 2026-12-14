# System Design Lesson #9: Relational Databases (SQL / RDBMS) Architecture

* **Primary Video:** [SQL Explained in 100 Seconds](https://www.youtube.com/watch?v=zsjvFFKOm3c)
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
3. **`menu_items`**:menus(id PK,restaurant_id FK->restaurants.id,string item ,float price)
4. **`orders`**:(id PK,user_id FK-> users.id,restaurant_id->restaurants.id, Total_amount, created_at,status)
5. **`order_items`** *(Think: why do we need a separate `order_items` table instead of putting `menu_item_id` directly on `orders`? cause then we need to maintain entry for each item in order which will make total priicing table difficult to maintain , so instead we just maintain the order summary in orders and keep the itmes purchased , quantity and all the data in different table for each order under order_items)*:
order_items(id,orders_id FK->orders.id,menu_item_id FK-> menus.id, unit_price_at_order,quantity)
---

### 2. Core Interview Question (Schema Integrity)
1. **Why should `order_items` store `unit_price_at_order` instead of only referencing `menu_items.price` via a foreign key?** *(2 sentences)*
   > Initially i didnt understand why will we do this so i looked up with chat gpt the it clicked . Lets say today price of burger in a restaurant A is 150 , so in billing for quantity = 2 will be 300 , but later someday restaurant increase the price to 200 , and they wanna check the old bill ,in that case the payable price will be 400 but what customer actully paid was 300 , it will create in consistency in records

2. **What is the difference between a Primary Key (`PK`) and a Foreign Key (`FK`), and what happens if you try to insert an order with a `user_id` that does not exist in `users`?** *(2–3 sentences)*
   > Primary key is used to uniquely identify the item in the table (like customer id) , foreign key is used to connect two different tables like join operations
   > system wont be able to find the user , foreign key voilation will happen and operation will fail 