# API Documentation

## Authentication
Endpoints related to user authentication and authorization.

| Method | Endpoint        | Description          | Request Body                            | Response                           |
|--------|----------------|----------------------|-----------------------------------------|------------------------------------|
| POST   | /auth/register  | Register a new user  | `{ "email": "user@example.com", "password": "123456" }` | `{ "message": "User registered" }` |
| POST   | /auth/login     | Authenticate a user  | `{ "email": "user@example.com", "password": "123456" }` | `{ "accessToken": "jwt_token" }`   |

---

## Products
Endpoints for managing products in the system.

| Method | Endpoint      | Description              | Request Body                              | Response                         |
|--------|--------------|--------------------------|-------------------------------------------|----------------------------------|
| GET    | /products     | Get all products         | None                                      | `[{"id": 1, "name": "Product A"}]`|
| POST   | /products     | Create a new product     | `{ "name": "New Product", "price": 100 }`  | `{ "id": 1, "message": "Created" }` |
| GET    | /products/:id | Get product details      | None                                      | `{ "id": 1, "name": "Product A" }` |
| PUT    | /products/:id | Update product details   | `{ "name": "Updated Product" }`           | `{ "message": "Updated" }`       |
| DELETE | /products/:id | Delete a product         | None                                      | `{ "message": "Deleted" }`       |

---

## Orders
Endpoints for processing and tracking orders.

| Method | Endpoint      | Description              | Request Body                                      | Response                         |
|--------|--------------|--------------------------|--------------------------------------------------|----------------------------------|
| POST   | /orders       | Create a new order       | `{ "userId": 1, "productIds": [1,2], "total": 200 }` | `{ "id": 101, "message": "Success" }` |
| GET    | /orders/:id   | Get order details        | None                                              | `{ "id": 101, "status": "Pending" }` |
| PUT    | /orders/:id   | Update order status      | `{ "status": "Shipped" }`                          | `{ "message": "Updated" }`       |
| DELETE | /orders/:id   | Cancel an order          | None                                              | `{ "message": "Cancelled" }`     |

---

## Users
Endpoints for managing user profiles.

| Method | Endpoint      | Description              | Request Body                            | Response                           |
|--------|--------------|--------------------------|-----------------------------------------|------------------------------------|
| GET    | /users        | Get all users            | None                                    | `[{"id": 1, "email": "user@xyz.com"}]` |
| GET    | /users/:id    | Get user profile         | None                                    | `{ "id": 1, "email": "user@xyz.com" }` |
| PUT    | /users/:id    | Update user profile      | `{ "email": "newemail@xyz.com" }`       | `{ "message": "Updated" }`         |
| DELETE | /users/:id    | Delete user              | None                                    | `{ "message": "Deleted" }`         |

---

## Cart
Endpoints for handling shopping cart operations.

| Method | Endpoint         | Description              | Request Body                              | Response                         |
|--------|-----------------|--------------------------|-------------------------------------------|----------------------------------|
| POST   | /cart/add        | Add product to cart      | `{ "userId": 1, "productId": 2 }`         | `{ "message": "Added to cart" }` |
| GET    | /cart/:userId    | Get user's cart items    | None                                      | `[{"productId": 2, "quantity": 1}]` |
| DELETE | /cart/remove     | Remove item from cart    | `{ "userId": 1, "productId": 2 }`         | `{ "message": "Removed" }`       |

---

## Payment
Endpoints for processing payments.

| Method | Endpoint      | Description              | Request Body                              | Response                         |
|--------|--------------|--------------------------|-------------------------------------------|----------------------------------|
| POST   | /payment/checkout | Process payment         | `{ "userId": 1, "amount": 100, "method": "stripe" }` | `{ "message": "Payment successful" }` |
| GET    | /payment/status/:id | Get payment status      | None                                      | `{ "id": 1, "status": "Completed" }` |

---

## Reviews
Endpoints for product reviews.

| Method | Endpoint          | Description              | Request Body                              | Response                         |
|--------|------------------|--------------------------|-------------------------------------------|----------------------------------|
| POST   | /reviews          | Submit a product review  | `{ "productId": 1, "rating": 5, "comment": "Great!" }` | `{ "message": "Review added" }`  |
| GET    | /reviews/:productId | Get all reviews for a product | None                                    | `[{"rating": 5, "comment": "Great!"}]` |

---

## Notifications
Endpoints for managing notifications.

| Method | Endpoint          | Description              | Request Body                              | Response                         |
|--------|------------------|--------------------------|-------------------------------------------|----------------------------------|
| GET    | /notifications    | Get all notifications    | None                                      | `[{"message": "New Order Received"}]` |
| DELETE | /notifications/:id | Delete a notification    | None                                      | `{ "message": "Deleted" }`       |

---

## Error Handling
Common API error responses.

| Status Code | Message                 | Description                           |
|-------------|-------------------------|---------------------------------------|
| 400         | Bad Request               | Invalid input data                    |
| 401         | Unauthorized              | Authentication required                |
| 403         | Forbidden                  | Not enough permissions                 |
| 404         | Not Found                  | Resource does not exist                |
| 500         | Internal Server Error      | Unexpected server error                |

---

## Rate Limiting
To ensure fair use of the API, rate limiting is applied to all endpoints:

- **Maximum Requests:** 100 requests per minute
- **Headers to check:** `X-RateLimit-Limit`, `X-RateLimit-Remaining`
- **Example Response:**
  ```json
  {
    "message": "Too many requests, please try again later."
  }
