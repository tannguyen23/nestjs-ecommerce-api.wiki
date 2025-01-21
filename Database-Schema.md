# Database Schema

## Overview
The database schema is designed to support core functionalities such as user management, product catalog, orders, and payments. It follows a relational model with clear relationships between entities.

---

## Entity Relationships
- **User** → One-to-Many → **Order**
- **Order** → Many-to-Many → **Product**
- **Product** → One-to-Many → **Review**
- **User** → One-to-Many → **Cart**

---

## Tables

### **1. Users Table**
Stores registered users and their authentication credentials.

| Column      | Type         | Constraints              |
|-------------|-------------|--------------------------|
| id          | INT          | PRIMARY KEY, AUTO_INCREMENT |
| email       | VARCHAR(255) | UNIQUE, NOT NULL          |
| password    | VARCHAR(255) | NOT NULL                   |
| role        | ENUM         | ('user', 'admin')          |
| created_at  | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP  |
| updated_at  | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |

**Relationships:**
- One-to-Many with `orders`
- One-to-Many with `cart`
- One-to-Many with `reviews`

---

### **2. Products Table**
Stores all product details available for purchase.

| Column      | Type          | Constraints                |
|-------------|--------------|----------------------------|
| id          | INT           | PRIMARY KEY, AUTO_INCREMENT |
| name        | VARCHAR(255)  | NOT NULL                    |
| description | TEXT          | NULL                        |
| price       | DECIMAL(10,2) | NOT NULL                    |
| stock       | INT           | DEFAULT 0                   |
| created_at  | TIMESTAMP     | DEFAULT CURRENT_TIMESTAMP   |
| updated_at  | TIMESTAMP     | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |

**Relationships:**
- Many-to-Many with `orders`
- One-to-Many with `reviews`

---

### **3. Orders Table**
Stores order details including products purchased by users.

| Column      | Type         | Constraints                |
|-------------|-------------|----------------------------|
| id          | INT          | PRIMARY KEY, AUTO_INCREMENT |
| user_id     | INT          | FOREIGN KEY REFERENCES users(id) |
| status      | ENUM         | ('pending', 'shipped', 'delivered', 'cancelled') |
| total_price | DECIMAL(10,2)| NOT NULL                    |
| created_at  | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP   |
| updated_at  | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |

**Relationships:**
- Many-to-One with `users`
- Many-to-Many with `products` via `order_items`

---

### **4. Order_Items Table**
Stores details of products included in each order.

| Column      | Type         | Constraints                |
|-------------|-------------|----------------------------|
| id          | INT          | PRIMARY KEY, AUTO_INCREMENT |
| order_id    | INT          | FOREIGN KEY REFERENCES orders(id) |
| product_id  | INT          | FOREIGN KEY REFERENCES products(id) |
| quantity    | INT          | NOT NULL                    |
| price       | DECIMAL(10,2)| NOT NULL                    |

**Relationships:**
- Many-to-One with `orders`
- Many-to-One with `products`

---

### **5. Cart Table**
Stores items added to the user's shopping cart.

| Column      | Type         | Constraints                |
|-------------|-------------|----------------------------|
| id          | INT          | PRIMARY KEY, AUTO_INCREMENT |
| user_id     | INT          | FOREIGN KEY REFERENCES users(id) |
| product_id  | INT          | FOREIGN KEY REFERENCES products(id) |
| quantity    | INT          | NOT NULL                    |

**Relationships:**
- Many-to-One with `users`
- Many-to-One with `products`

---

### **6. Reviews Table**
Stores user reviews for products.

| Column      | Type         | Constraints                |
|-------------|-------------|----------------------------|
| id          | INT          | PRIMARY KEY, AUTO_INCREMENT |
| user_id     | INT          | FOREIGN KEY REFERENCES users(id) |
| product_id  | INT          | FOREIGN KEY REFERENCES products(id) |
| rating      | INT          | CHECK (rating BETWEEN 1 AND 5) |
| comment     | TEXT         | NULL                        |
| created_at  | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP   |

**Relationships:**
- Many-to-One with `users`
- Many-to-One with `products`

---

### **7. Payments Table**
Stores payment transactions for orders.

| Column      | Type          | Constraints                |
|-------------|--------------|----------------------------|
| id          | INT           | PRIMARY KEY, AUTO_INCREMENT |
| order_id    | INT           | FOREIGN KEY REFERENCES orders(id) |
| payment_method | ENUM       | ('credit_card', 'paypal', 'stripe') |
| amount      | DECIMAL(10,2) | NOT NULL                    |
| status      | ENUM          | ('pending', 'completed', 'failed') |
| transaction_id | VARCHAR(255)| UNIQUE, NOT NULL            |
| created_at  | TIMESTAMP     | DEFAULT CURRENT_TIMESTAMP   |

**Relationships:**
- One-to-One with `orders`

---

### **8. Coupons Table**
Stores discount codes applicable to orders.

| Column      | Type         | Constraints                |
|-------------|-------------|----------------------------|
| id          | INT          | PRIMARY KEY, AUTO_INCREMENT |
| code        | VARCHAR(50)  | UNIQUE, NOT NULL            |
| discount    | DECIMAL(5,2) | NOT NULL                    |
| expiration_date | DATE     | NOT NULL                    |
| is_active   | BOOLEAN      | DEFAULT TRUE                |

---

## Schema Diagram
To visualize relationships, refer to the following entity relationship diagram (ERD):

