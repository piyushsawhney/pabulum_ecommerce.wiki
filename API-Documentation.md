# API Documentation

## Overview

The User Registration API allows new users to create an account in the e-commerce application. This API endpoint accepts user details and returns a confirmation of successful registration or error messages in case of failure.

## Base URL
BASE_URL = https://api.yourecommerceapp.com/v1

## User Flows

### Register User

```
POST {{BASE_URL}}/users/register
```

#### Request

#### Headers

| Name             | Type   | Description                      |
|------------------|--------|----------------------------------|
| `Content-Type`   | string | Must be `application/json`      |

#### Request Body

```json
{
  "email": "string",
  "password": "string",
  "first_name": "string",
  "last_name": "string",
  "mobile_no": "string",

}
```

#### Parameters

| Name         | Type   | Required | Description                                      |
|--------------|--------|----------|--------------------------------------------------|
| `email`      | string | Yes      | User's email address (must be unique).           |
| `password`   | string | Yes      | Password for the account (minimum 8 characters).|
| `first_name` | string | Yes      | User's first name.                              |
| `last_name`  | string | Yes      | User's last name.                               |
| `mobile_no`  | string | No       | User's phone number, with country code (Eg: "+919988776655") (optional).                  |

#### Example Request
POST {{BASE_URL}}/users/register HTTP/1.1
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "SecurePass123",
  "first_name": "John",
  "last_name": "Doe",
  "mobile_no": "+1234567890"
}

#### Response

#### Success Response

**Code:** `201 Created`

```json
{
  "message": "User registered successfully."
}
```

#### Error Response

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

- **Email**: Must be a valid email format and unique.
- **Password**: Must contain at least one uppercase letter, one lowercase letter, one number, and be a minimum of 8 characters.
- **Phone**: Must be in a valid phone number format (optional).


- This endpoint does not require authentication for user registration.


