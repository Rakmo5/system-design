# System Design Lesson #6: HTTP Methods & Idempotency Deep Dive

* **Primary Video:** [HTTP Request Methods | GET, POST, PUT, DELETE](https://www.youtube.com/watch?v=tkfVQK6UxDI)
* **Reference Notes:** `notes/01_REST_APIs_and_Networking.md` (Section 2)

---

## Your Assignment (Fill This File Directly)

### 1. Safety & Idempotency Matrix
Fill in **Safe? (Read-only)** and **Idempotent?** (`Yes` / `No`) for each HTTP method:

| Method | Purpose | Safe? | Idempotent? | Real Example |
| :--- | :--- | :---: | :---: | :--- |
| `GET` |1. Simple request for information, retrives data , doesnt modify anything  | Yes | Yes | `Get /api/v1/users/42`
| `POST` | create new resourse or modify the existing data| No | No | `Post /api/v1/users/42` |
| `PUT` | To modify the existing data (completely)| No |Yes | `Put /api/v1/users/42`|
| `PATCH` | To modify the existing resource partially | No| No| `Post /api/v1/users/42`|
| `DELETE` | To remove a record from Db| No | Yes| `Delete /api/v1/users/42`|

---
CRUD-Post (create new resource)(not imdempotent), get (read)(only safe)(idempotent), Put (Update the resourse entirely)(idemotent as once updated tehn nothing change for same request ), Delete (Ha ha easy)(WTF will you delete when its already deleted)
### 2. Design Task: E-Commerce Cart & Checkout Endpoints
> **No coding needed here!** You are designing the **API Contract** (just Method + URL Path + Expected Status Code), just like a System Design interview whiteboard.
>
> **Worked Example (Different Domain — Saved Playlists API):**
> 1. View all songs in user's playlist (`playlist_id = 7`): `GET /api/v1/playlists/7/songs` $\to$ `200 OK`
> 2. Add a song to playlist: `POST /api/v1/playlists/7/songs` $\to$ `201 Created`
> 3. Rename a specific song note (`song_id = 9`): `PATCH /api/v1/playlists/7/songs/9` $\to$ `200 OK`
> 4. Remove a song (`song_id = 9`): `DELETE /api/v1/playlists/7/songs/9` $\to$ `204 No Content`
>
> **Now write the 5 endpoints for E-Commerce Cart & Checkout using this exact format (keep URLs as nouns, not verbs like `/addToCart`):**
Design clean REST endpoints (Method + Path + Expected Status Code) for:
1. View items currently in user's cart:
`Get /api/v1/user/cart/items -> 200 OK`
2. Add an item to cart:(item_id)`Post /api/v1/user/cart/items -> 201 Created`
3. Update quantity of a specific cart item (`item_id = 12`,quantity=4):()
`Patch /api/v1/user/cart/item_id/quantity/4 -> 200 OK`
4. Remove an item from cart (`item_id = 12`):
`Delete /api/v1/user/cart/12 ->204 No content`

5. Submit payment & place order:
`Post /api/v1/user/order -> 201 Created `
---

---

### 3. Core Interview Question (Double-Payment Prevention)
**A user clicks "Pay Now" (`POST /api/v1/orders`), the payment succeeds on the backend, but the mobile network drops before the `201 Created` response arrives. The user taps "Pay Now" again.**
**How do you use an `Idempotency-Key` header on the backend so the user is NOT charged twice?** *(3–5 sentences)*

*Your answer:*
> We can generate a unique key when user clicks the payment , and store it in the database like redis or postgress as uniqe , if the network fails then user try to make payment with same key we check in DB if it already exist , if does then inform user and dont allow to proceed , if doesnt then allow user to proceed for payment , as key is generated each time uniquely if user will be purchasing the same thing again it will have new key  
