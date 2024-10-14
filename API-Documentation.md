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

##### Request Body

```json
{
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
| `email`      | string | Yes      | User's email address (must be unique).           |
| `password`   | string | Yes      | Password for the account (minimum 8 characters).|
| `first_name` | string | Yes      | User's first name.                              |
| `last_name`  | string | Yes      | User's last name.                               |
| `phone`      | string | No       | User's phone number with country code. Eg. +919988776655(optional).                  |

##### Example Request

```http
POST {{BASE_URL}}/users/register HTTP/1.1
Content-Type: application/json

{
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

### **Login User**

```
POST {{BASE_URL}}/users/login
```

#### **Request**

##### Headers

| Name             | Type   | Description                      |
|------------------|--------|----------------------------------|
| `Content-Type`   | string | Must be `application/json`      |

##### Request Body

```json
{
  "email": "string",
  "password": "string"
}
```

##### Parameters

| Name         | Type   | Required | Description                                      |
|--------------|--------|----------|--------------------------------------------------|
| `email`      | string | Yes      | User's email address.           |
| `password`   | string | Yes      | Password for the account.       |                |

##### Example Request

```http
POST {{BASE_URL}}/users/login HTTP/1.1
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "SecurePass123"
}
```

#### **Response**

##### Success Response

**Code:** `200 Ok`

```json
{
  "tokens":{
  "access_token":"pQ5mIWxDrxkSMJx5odov9qRZyCAChP29St44uZfAqCqVO8UTCost8BYs938Mvfje9zfRelxRkyT11JXWThATbT19xgaL6fkEa4UyrMrkH3bQJg7aybmQ8prMG9L3memIzMgHTHL6uI2LQYHrF61kmtegTYGB5WiyS7b0iB6P9t3olmXaE8hWtaPGtTg02lvMKLywgR7Ie6doIkaHbZesAwjQ6eo96MABflC1AKvH03RvEeJ1WMqrTP4oR2owLV7w",
  "refresh_token":"dMrfzeOd0c8h8W7k6pushk78hBbsClifIiH7gVlDEJf1qZYwkPLPx3hi7eILotlciXE11gXBG4UvZkfYdzrvy19pAojtuzGxmAjsMjaIYRMjYZeryzxUmKOHFLhLi4iLmcVRTwBpbxqk1kCjRlOV85U8JURbGj6vyIiVZRP4Za6UFbjd83Qkyq33Qq93mfdE1VoJyFLibHxeyAkhFjPhGeWwB0l4VY8WWOwQFCVCIr9gFr2XZQ3dL8YGps6HE0vj"
  }
  "user_details": {
    "user_id": UUID,
    "email": "john@example.com",
    "first_name": "John",
    "last_name": "Doe"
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
