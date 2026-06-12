# AI Study Assistant Platform

# Phase 1 API Specification

## Version

Phase 1

## Status

Architecture Approved

---

# Overview

Phase 1 APIs support:

## Authentication

* Register User
* Login User

## Notes Management

* Create Note
* Get Notes
* Get Note By ID
* Update Note
* Delete Note

Authentication is based on JWT Bearer Tokens.

---

# API Standards

## Base URL

```text
/api/v1
```

Examples:

```text
/api/v1/auth/register
/api/v1/auth/login
/api/v1/notes
```

---

## Content Type

All requests and responses use:

```http
Content-Type: application/json
```

---

## Authentication Header

Protected endpoints require:

```http
Authorization: Bearer <jwt_token>
```

---

# Authentication APIs

---

# Register User

## Endpoint

```http
POST /api/v1/auth/register
```

---

## Request Body

```json
{
  "full_name": "Jayaram",
  "email": "jayaram@example.com",
  "password": "StrongPassword123"
}
```

---

## Success Response

### Status Code

```http
201 Created
```

### Response Body

```json
{
  "message": "User registered successfully",
  "user": {
    "id": "uuid",
    "full_name": "Jayaram",
    "email": "jayaram@example.com"
  }
}
```

---

## Possible Errors

### Email Already Exists

```http
409 Conflict
```

```json
{
  "success": false,
  "message": "Email already registered"
}
```

---

### Validation Error

```http
422 Unprocessable Entity
```

```json
{
  "success": false,
  "message": "Validation failed",
  "errors": [
    {
      "field": "email",
      "message": "Invalid email format"
    }
  ]
}
```

---

# Login User

## Endpoint

```http
POST /api/v1/auth/login
```

---

## Request Body

```json
{
  "email": "jayaram@example.com",
  "password": "StrongPassword123"
}
```

---

## Success Response

### Status Code

```http
200 OK
```

### Response Body

```json
{
  "access_token": "jwt_token",
  "token_type": "bearer",
  "expires_in": 3600,
  "user": {
    "id": "uuid",
    "full_name": "Jayaram",
    "email": "jayaram@example.com"
  }
}
```

---

## Invalid Credentials

### Status Code

```http
401 Unauthorized
```

### Response

```json
{
  "success": false,
  "message": "Invalid email or password"
}
```

---

# Notes APIs

All Notes APIs require authentication.

---

# Create Note

## Endpoint

```http
POST /api/v1/notes
```

---

## Headers

```http
Authorization: Bearer <jwt_token>
```

---

## Request Body

```json
{
  "title": "Python Basics",
  "content": "Python is a high-level programming language."
}
```

---

## Success Response

### Status Code

```http
201 Created
```

### Response Body

```json
{
  "message": "Note created successfully",
  "note": {
    "id": "uuid",
    "title": "Python Basics",
    "content": "Python is a high-level programming language.",
    "created_at": "2026-06-12T10:00:00Z"
  }
}
```

---

## Validation Error

```http
422 Unprocessable Entity
```

```json
{
  "success": false,
  "message": "Title is required"
}
```

---

# Get Notes

## Endpoint

```http
GET /api/v1/notes
```

---

## Headers

```http
Authorization: Bearer <jwt_token>
```

---

## Query Parameters

```text
?page=1
&limit=20
```

---

## Example

```http
GET /api/v1/notes?page=1&limit=20
```

---

## Success Response

### Status Code

```http
200 OK
```

### Response Body

```json
{
  "page": 1,
  "limit": 20,
  "total": 120,
  "items": [
    {
      "id": "uuid",
      "title": "Python Basics",
      "created_at": "2026-06-12T10:00:00Z"
    },
    {
      "id": "uuid",
      "title": "FastAPI Notes",
      "created_at": "2026-06-12T11:00:00Z"
    }
  ]
}
```

---

# Get Note By ID

## Endpoint

```http
GET /api/v1/notes/{note_id}
```

---

## Example

```http
GET /api/v1/notes/123e4567
```

---

## Success Response

### Status Code

```http
200 OK
```

### Response Body

```json
{
  "id": "uuid",
  "title": "Python Basics",
  "content": "Python is a high-level programming language.",
  "created_at": "2026-06-12T10:00:00Z",
  "updated_at": "2026-06-12T10:30:00Z"
}
```

---

## Note Not Found

### Status Code

```http
404 Not Found
```

### Response

```json
{
  "success": false,
  "message": "Note not found"
}
```

---

# Update Note

## Endpoint

```http
PUT /api/v1/notes/{note_id}
```

---

## Headers

```http
Authorization: Bearer <jwt_token>
```

---

## Request Body

```json
{
  "title": "Updated Python Notes",
  "content": "Updated content"
}
```

---

## Success Response

### Status Code

```http
200 OK
```

### Response

```json
{
  "message": "Note updated successfully",
  "note": {
    "id": "uuid",
    "title": "Updated Python Notes",
    "content": "Updated content",
    "updated_at": "2026-06-12T12:00:00Z"
  }
}
```

---

## Unauthorized Access

### Status Code

```http
403 Forbidden
```

### Response

```json
{
  "success": false,
  "message": "You do not have permission to access this note"
}
```

---

# Delete Note

## Endpoint

```http
DELETE /api/v1/notes/{note_id}
```

---

## Headers

```http
Authorization: Bearer <jwt_token>
```

---

## Success Response

### Status Code

```http
200 OK
```

### Response

```json
{
  "message": "Note deleted successfully"
}
```

---

## Note Not Found

### Status Code

```http
404 Not Found
```

```json
{
  "success": false,
  "message": "Note not found"
}
```

---

# Authentication Flow

## Step 1: Register

```text
POST /auth/register
```

Creates a new user account.

---

## Step 2: Login

```text
POST /auth/login
```

Returns JWT access token.

---

## Step 3: Store Token

React Native stores:

```text
JWT Access Token
```

Recommended storage:

```text
Secure Storage
```

Examples:

* Expo Secure Store
* React Native Keychain

---

## Step 4: Send Token

Protected requests include:

```http
Authorization: Bearer <token>
```

---

## Step 5: Verify Token

Backend validates:

* Signature
* Expiration
* User ID

If valid:

```text
current_user available
```

If invalid:

```http
401 Unauthorized
```

---

# Standard Response Format

To keep APIs consistent, all responses should follow a common structure.

---

## Success Response

```json
{
  "success": true,
  "message": "Operation successful",
  "data": {}
}
```

---

## Error Response

```json
{
  "success": false,
  "message": "Something went wrong",
  "errors": []
}
```

---

# Error Handling Strategy

## Validation Errors

### Status Code

```http
422 Unprocessable Entity
```

### Example

```json
{
  "success": false,
  "message": "Validation failed",
  "errors": [
    {
      "field": "title",
      "message": "Title is required"
    }
  ]
}
```

---

## Authentication Errors

### Status Code

```http
401 Unauthorized
```

### Example

```json
{
  "success": false,
  "message": "Authentication required"
}
```

---

## Authorization Errors

### Status Code

```http
403 Forbidden
```

### Example

```json
{
  "success": false,
  "message": "Access denied"
}
```

---

## Resource Not Found

### Status Code

```http
404 Not Found
```

### Example

```json
{
  "success": false,
  "message": "Resource not found"
}
```

---

## Duplicate Resource

### Status Code

```http
409 Conflict
```

### Example

```json
{
  "success": false,
  "message": "Email already exists"
}
```

---

## Internal Server Error

### Status Code

```http
500 Internal Server Error
```

### Example

```json
{
  "success": false,
  "message": "Unexpected server error"
}
```

---

# HTTP Status Code Reference

| Status Code | Meaning          | Usage                        |
| ----------- | ---------------- | ---------------------------- |
| 200         | OK               | Read, Update, Delete Success |
| 201         | Created          | Resource Created             |
| 400         | Bad Request      | Invalid Request              |
| 401         | Unauthorized     | Invalid Token/Login          |
| 403         | Forbidden        | No Permission                |
| 404         | Not Found        | Resource Missing             |
| 409         | Conflict         | Duplicate Data               |
| 422         | Validation Error | Request Validation Failed    |
| 500         | Server Error     | Unexpected Error             |

---

# Future API Expansion

The API structure is designed to support future modules without breaking existing clients.

Future endpoints:

```http
POST /api/v1/ocr/extract

POST /api/v1/ai/summarize/{note_id}

POST /api/v1/ai/flashcards/{note_id}

POST /api/v1/ai/quiz/{note_id}

POST /api/v1/rag/ask
```

Because all APIs already use:

```text
/api/v1
```

future versions can evolve safely:

```text
/api/v2
```

without affecting existing mobile applications.

---

# Final Endpoint Summary

## Authentication

```http
POST   /api/v1/auth/register
POST   /api/v1/auth/login
```

## Notes

```http
POST   /api/v1/notes
GET    /api/v1/notes
GET    /api/v1/notes/{note_id}
PUT    /api/v1/notes/{note_id}
DELETE /api/v1/notes/{note_id}
```

Phase 1 delivers a clean, RESTful, production-ready API foundation that can scale into OCR, AI, RAG, analytics, and cloud-native services in future phases.
