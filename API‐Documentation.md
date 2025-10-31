```markdown
# API Documentation

Complete reference for all API endpoints in the api-design-node project.

## Base URL

```
http://localhost:3000/api/v1
```

## Authentication

Most endpoints require authentication using JWT (JSON Web Tokens).

Include the token in the Authorization header:
```
Authorization: Bearer <your_jwt_token>
```

---

## 🔐 Authentication Endpoints

### Register a New User

Create a new user account.

**Endpoint:** `POST /api/v1/auth/register`

**Request Body:**
```json
{
  "username": "johndoe",
  "email": "john@example.com",
  "password": "SecurePass123!"
}
```

**Response:** `201 Created`
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "username": "johndoe",
    "email": "john@example.com"
  }
}
```

### Login

Authenticate an existing user.

**Endpoint:** `POST /api/v1/auth/login`

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "SecurePass123!"
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "username": "johndoe",
    "email": "john@example.com"
  }
}
```

### Get Current User

Get authenticated user's information.

**Endpoint:** `GET /api/v1/auth/me`

**Headers:**
```
Authorization: Bearer <token>
```

**Response:** `200 OK`
```json
{
  "success": true,
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "username": "johndoe",
    "email": "john@example.com",
    "createdAt": "2024-10-30T10:30:00.000Z"
  }
}
```

---

## 📝 Posts Endpoints

### Get All Posts

Retrieve all posts with pagination.

**Endpoint:** `GET /api/v1/posts`

**Query Parameters:**
- `page` (optional) - Page number (default: 1)
- `limit` (optional) - Items per page (default: 10)
- `sort` (optional) - Sort field (default: -createdAt)

**Example:**
```
GET /api/v1/posts?page=1&limit=10
```

**Response:** `200 OK`
```json
{
  "success": true,
  "count": 2,
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 2
  },
  "data": [
    {
      "id": "507f1f77bcf86cd799439011",
      "title": "My First Post",
      "content": "This is the content of my first post",
      "author": {
        "id": "507f1f77bcf86cd799439012",
        "username": "johndoe"
      },
      "createdAt": "2024-10-30T10:30:00.000Z",
      "updatedAt": "2024-10-30T10:30:00.000Z"
    }
  ]
}
```

### Get Single Post

Retrieve a specific post by ID.

**Endpoint:** `GET /api/v1/posts/:id`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "id": "507f1f77bcf86cd799439011",
    "title": "My First Post",
    "content": "This is the content of my first post",
    "author": {
      "id": "507f1f77bcf86cd799439012",
      "username": "johndoe",
      "email": "john@example.com"
    },
    "createdAt": "2024-10-30T10:30:00.000Z",
    "updatedAt": "2024-10-30T10:30:00.000Z"
  }
}
```

### Create Post

Create a new post (requires authentication).

**Endpoint:** `POST /api/v1/posts`

**Headers:**
```
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body:**
```json
{
  "title": "My New Post",
  "content": "This is the content of my new post"
}
```

**Response:** `201 Created`
```json
{
  "success": true,
  "data": {
    "id": "507f1f77bcf86cd799439013",
    "title": "My New Post",
    "content": "This is the content of my new post",
    "author": "507f1f77bcf86cd799439012",
    "createdAt": "2024-10-31T14:30:00.000Z"
  }
}
```

### Update Post

Update an existing post (requires authentication and ownership).

**Endpoint:** `PUT /api/v1/posts/:id`

**Headers:**
```
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body:**
```json
{
  "title": "Updated Post Title",
  "content": "Updated content"
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "id": "507f1f77bcf86cd799439013",
    "title": "Updated Post Title",
    "content": "Updated content",
    "updatedAt": "2024-10-31T15:30:00.000Z"
  }
}
```

### Delete Post

Delete a post (requires authentication and ownership).

**Endpoint:** `DELETE /api/v1/posts/:id`

**Headers:**
```
Authorization: Bearer <token>
```

**Response:** `200 OK`
```json
{
  "success": true,
  "message": "Post deleted successfully"
}
```

---

## 👥 Users Endpoints

### Get All Users

Retrieve all users (admin only).

**Endpoint:** `GET /api/v1/users`

**Headers:**
```
Authorization: Bearer <admin_token>
```

**Response:** `200 OK`
```json
{
  "success": true,
  "count": 10,
  "data": [
    {
      "id": "507f1f77bcf86cd799439012",
      "username": "johndoe",
      "email": "john@example.com",
      "role": "user",
      "createdAt": "2024-10-30T10:30:00.000Z"
    }
  ]
}
```

### Get User by ID

Retrieve a specific user.

**Endpoint:** `GET /api/v1/users/:id`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "id": "507f1f77bcf86cd799439012",
    "username": "johndoe",
    "email": "john@example.com",
    "createdAt": "2024-10-30T10:30:00.000Z"
  }
}
```

---

## ❌ Error Responses

All errors follow this format:

```json
{
  "success": false,
  "error": "Error message here"
}
```

### Common HTTP Status Codes

- `200 OK` - Request succeeded
- `201 Created` - Resource created successfully
- `400 Bad Request` - Invalid request data
- `401 Unauthorized` - Authentication required
- `403 Forbidden` - Not authorized to access resource
- `404 Not Found` - Resource not found
- `500 Internal Server Error` - Server error

### Example Error Responses

**404 Not Found:**
```json
{
  "success": false,
  "error": "Post not found with id of 507f1f77bcf86cd799439011"
}
```

**401 Unauthorized:**
```json
{
  "success": false,
  "error": "Not authorized to access this route"
}
```

**400 Bad Request:**
```json
{
  "success": false,
  "error": "Please provide email and password"
}
```

---

## 🧪 Testing the API

### Using cURL

```bash
# Register a user
curl -X POST http://localhost:3000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"johndoe","email":"john@example.com","password":"Pass123!"}'

# Login
curl -X POST http://localhost:3000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"john@example.com","password":"Pass123!"}'

# Get posts (with token)
curl -X GET http://localhost:3000/api/v1/posts \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

### Using Postman

1. Import the API collection
2. Set the base URL: `http://localhost:3000/api/v1`
3. Add Authorization header with your JWT token
4. Test each endpoint

### Using JavaScript (Fetch API)

```javascript
// Register
const register = async () => {
  const response = await fetch('http://localhost:3000/api/v1/auth/register', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      username: 'johndoe',
      email: 'john@example.com',
      password: 'Pass123!'
    })
  });
  const data = await response.json();
  console.log(data);
};

// Get posts with authentication
const getPosts = async (token) => {
  const response = await fetch('http://localhost:3000/api/v1/posts', {
    headers: {
      'Authorization': `Bearer ${token}`
    }
  });
  const data = await response.json();
  console.log(data);
};
```

---

## 📌 Rate Limiting

API requests are rate-limited to prevent abuse:

- **100 requests per 15 minutes** per IP address
- Rate limit headers are included in responses:
  - `X-RateLimit-Limit`: Request limit
  - `X-RateLimit-Remaining`: Requests remaining
  - `X-RateLimit-Reset`: Time until limit resets
