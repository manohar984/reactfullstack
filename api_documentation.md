# StyleHub API Documentation

This document describes the REST API endpoints provided by the StyleHub backend. 

All paths are relative to the server host `http://localhost:5001`.

---

## 1. Authentication APIs

### Admin Login

Verifies admin credentials and returns a signed JWT.

* **URL:** `/api/admin/login`
* **Method:** `POST`
* **Headers:** 
  * `Content-Type: application/json`
* **Request Body:**
  ```json
  {
    "username": "admin",
    "password": "admin123"
  }
  ```
* **Success Response (Status 200 OK):**
  ```json
  {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
  ```
* **Error Responses:**
  * **Status 400 Bad Request:** Missing username or password.
    ```json
    { "message": "Please provide both username and password" }
    ```
  * **Status 401 Unauthorized:** Invalid credentials.
    ```json
    { "message": "Invalid admin username or password" }
    ```

---

## 2. Product APIs

### Get All Products

Retrieves products from the database with keyword search, category filter, sorting, and pagination options.

* **URL:** `/api/products`
* **Method:** `GET`
* **Query Parameters (Optional):**
  * `search` (string): Matches keyword in name or description.
  * `category` (string): Filters by category (e.g., `Apparel`). Default is `All`.
  * `sort` (string): Sort index. Options: `newest`, `oldest`, `price_asc`, `price_desc`.
  * `page` (number): Current page. Default: `1`.
  * `limit` (number): Items per page. Default: `8`.
* **Headers:** None required.
* **Success Response (Status 200 OK):**
  ```json
  {
    "products": [
      {
        "_id": "6485fb0b042d3856a282f1b4",
        "name": "Sleek Winter Coat",
        "description": "Premium down filled insulation jacket with windproof lining.",
        "category": "Apparel",
        "price": 149.99,
        "stock": 10,
        "image": "/uploads/image-1686481675200.jpg",
        "createdAt": "2026-06-11T12:00:00.000Z",
        "updatedAt": "2026-06-11T12:00:00.000Z"
      }
    ],
    "page": 1,
    "pages": 1,
    "totalProducts": 1,
    "categories": ["Apparel", "Footwear"]
  }
  ```

---

### Get Product By ID

Fetch the details of a single product.

* **URL:** `/api/products/:id`
* **Method:** `GET`
* **URL Params:** `id=[string]` (MongoDB Object ID)
* **Headers:** None required.
* **Success Response (Status 200 OK):**
  ```json
  {
    "_id": "6485fb0b042d3856a282f1b4",
    "name": "Sleek Winter Coat",
    "description": "Premium down filled insulation jacket with windproof lining.",
    "category": "Apparel",
    "price": 149.99,
    "stock": 10,
    "image": "/uploads/image-1686481675200.jpg",
    "createdAt": "2026-06-11T12:00:00.000Z",
    "updatedAt": "2026-06-11T12:00:00.000Z"
  }
  ```
* **Error Responses:**
  * **Status 404 Not Found:** Product ID not found in database.
    ```json
    { "message": "Product not found" }
    ```

---

### Create Product (Protected)

Creates a new product record and uploads the display image. Requires a Bearer JWT.

* **URL:** `/api/products`
* **Method:** `POST`
* **Headers:** 
  * `Authorization: Bearer <token>`
  * `Content-Type: multipart/form-data`
* **Request Body (FormData):**
  * `name` (string, required)
  * `description` (string, required)
  * `category` (string, required)
  * `price` (number, required)
  * `stock` (number, required)
  * `image` (binary file, required - image files only)
* **Success Response (Status 201 Created):**
  ```json
  {
    "_id": "6485fb0b042d3856a282f1b4",
    "name": "Sleek Winter Coat",
    "description": "Premium down filled insulation jacket with windproof lining.",
    "category": "Apparel",
    "price": 149.99,
    "stock": 10,
    "image": "/uploads/image-1686481675200.jpg",
    "createdAt": "2026-06-11T12:00:00.000Z",
    "updatedAt": "2026-06-11T12:00:00.000Z"
  }
  ```
* **Error Responses:**
  * **Status 400 Bad Request:** Missing fields or upload file missing.
    ```json
    { "message": "Please provide all required product fields" }
    ```
  * **Status 401 Unauthorized:** Invalid, missing, or expired JWT.
    ```json
    { "message": "Not authorized, token failed" }
    ```

---

### Update Product (Protected)

Updates details of an existing product. Uploading a replacement image is optional. Old images are automatically deleted from the disk on replacement. Requires a Bearer JWT.

* **URL:** `/api/products/:id`
* **Method:** `PUT`
* **URL Params:** `id=[string]` (MongoDB Object ID)
* **Headers:**
  * `Authorization: Bearer <token>`
  * `Content-Type: multipart/form-data`
* **Request Body (FormData):**
  * `name` (string, optional)
  * `description` (string, optional)
  * `category` (string, optional)
  * `price` (number, optional)
  * `stock` (number, optional)
  * `image` (binary file, optional - replaces current cover)
* **Success Response (Status 200 OK):**
  ```json
  {
    "_id": "6485fb0b042d3856a282f1b4",
    "name": "Sleek Winter Coat (V2 Edition)",
    "description": "Premium down filled insulation jacket with windproof lining.",
    "category": "Apparel",
    "price": 169.99,
    "stock": 8,
    "image": "/uploads/image-1686482594200.jpg",
    "createdAt": "2026-06-11T12:00:00.000Z",
    "updatedAt": "2026-06-11T12:15:20.000Z"
  }
  ```
* **Error Responses:**
  * **Status 404 Not Found:** Product ID not found in database.
    ```json
    { "message": "Product not found" }
    ```
  * **Status 401 Unauthorized:** Invalid, missing, or expired JWT.
    ```json
    { "message": "Not authorized, token failed" }
    ```

---

### Delete Product (Protected)

Removes a product record from MongoDB and deletes its image file from server storage. Requires a Bearer JWT.

* **URL:** `/api/products/:id`
* **Method:** `DELETE`
* **URL Params:** `id=[string]` (MongoDB Object ID)
* **Headers:**
  * `Authorization: Bearer <token>`
* **Success Response (Status 200 OK):**
  ```json
  {
    "message": "Product deleted successfully"
  }
  ```
* **Error Responses:**
  * **Status 404 Not Found:** Product ID not found in database.
    ```json
    { "message": "Product not found" }
    ```
  * **Status 401 Unauthorized:** Invalid, missing, or expired JWT.
    ```json
    { "message": "Not authorized, token failed" }
    ```

---

### Get Dashboard Stats (Protected)

Compiles counts, category breakdowns, and recent product lists for dashboard analytics. Requires a Bearer JWT.

* **URL:** `/api/products/stats`
* **Method:** `GET`
* **Headers:**
  * `Authorization: Bearer <token>`
* **Success Response (Status 200 OK):**
  ```json
  {
    "totalProducts": 15,
    "totalCategories": 4,
    "recentProducts": [ ... ],
    "categoryStats": [
      { "category": "Footwear", "count": 6 },
      { "category": "Apparel", "count": 5 }
    ],
    "dbStatus": "Connected"
  }
  ```
