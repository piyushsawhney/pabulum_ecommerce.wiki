# API Documentation

## Base URL

```plaintext
BASE_URL = https://api.yourecommerceapp.com/v1
```

## User Flows

### **Register User**

```
POST {{BASE_URL}}/users/register
```

#### **Request**

##### Headers

| Name             | Type   | Description                      |
|------------------|--------|----------------------------------|
| `Content-Type`   | string | Must be `application/json`      |
| `Authorization`  | string | Optional: Bearer token for authenticated requests |

##### Request Body

```json
{
  "username": "string",
  "email": "string",
  "password": "string",
  "first_name": "string",
  "last_name": "string",
  "phone": "string"
}
```

##### Parameters

| Name         | Type   | Required | Description                                      |
|--------------|--------|----------|--------------------------------------------------|
| `username`   | string | Yes      | Unique username for the user.                    |
| `email`      | string | Yes      | User's email address (must be unique).           |
| `password`   | string | Yes      | Password for the account (minimum 8 characters).|
| `first_name` | string | Yes      | User's first name.                              |
| `last_name`  | string | Yes      | User's last name.                               |
| `phone`      | string | No       | User's phone number (optional).                  |

##### Example Request

```http
POST {{BASE_URL}}/users/register HTTP/1.1
Host: api.yourecommerceapp.com
Content-Type: application/json

{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "SecurePass123",
  "first_name": "John",
  "last_name": "Doe",
  "phone": "+1234567890"
}
```

#### **Response**

##### Success Response

**Code:** `201 Created`

```json
{
  "message": "User registered successfully.",
  "user": {
    "id": "string",
    "username": "john_doe",
    "email": "john@example.com",
    "first_name": "John",
    "last_name": "Doe",
    "phone": "+1234567890"
  }
}
```

##### Error Response

**Code:** `400 Bad Request`

```json
{
  "error": {
    "message": "Validation failed.",
    "details": [
      "Email is already in use.",
      "Password must be at least 8 characters."
    ]
  }
}
```

**Code:** `500 Internal Server Error`

```json
{
  "error": {
    "message": "Internal server error. Please try again later."
  }
}
```

#### Validation Rules

- **Username**: Must be unique and 3-20 characters long.
- **Email**: Must be a valid email format and unique.
- **Password**: Must contain at least one uppercase letter, one lowercase letter, one number, and be a minimum of 8 characters.
- **Phone**: Must be in a valid phone number format (optional).


#### Authentication

- This endpoint does not require authentication for user registration.
