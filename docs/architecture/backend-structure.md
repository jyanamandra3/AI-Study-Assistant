# AI Study Assistant Platform

# Phase 1 FastAPI Folder Structure

## Version

Phase 1

## Status

Architecture Approved

---

# Goal

Build a production-ready FastAPI backend that supports:

* PostgreSQL
* JWT Authentication
* User Management
* Notes CRUD

while remaining scalable for future modules such as:

* OCR
* ONNX Models
* Summarization
* Flashcards
* Quiz Generation
* RAG
* Analytics
* Docker
* AWS
* Microservices

---

# Architecture Philosophy

The backend follows a layered architecture:

```text id="sk2btx"
Client
   │
   ▼

Router Layer
   │
   ▼

Service Layer
   │
   ▼

Repository Layer
   │
   ▼

Database Layer
```

Each layer has a single responsibility.

Benefits:

* Maintainability
* Scalability
* Testability
* Cleaner codebase
* Easier onboarding

---

# Complete Folder Structure

```text id="d9fhv2"
backend/

├── app/
│
│   ├── api/
│   │
│   │   ├── auth/
│   │   │   ├── routes.py
│   │   │   └── __init__.py
│   │   │
│   │   ├── notes/
│   │   │   ├── routes.py
│   │   │   └── __init__.py
│   │   │
│   │   └── __init__.py
│   │
│   ├── core/
│   │
│   │   ├── config.py
│   │   ├── database.py
│   │   ├── security.py
│   │   ├── dependencies.py
│   │   └── constants.py
│   │
│   ├── models/
│   │
│   │   ├── user.py
│   │   ├── note.py
│   │   └── __init__.py
│   │
│   ├── schemas/
│   │
│   │   ├── auth.py
│   │   ├── user.py
│   │   ├── note.py
│   │   └── common.py
│   │
│   ├── repositories/
│   │
│   │   ├── user_repository.py
│   │   ├── note_repository.py
│   │   └── __init__.py
│   │
│   ├── services/
│   │
│   │   ├── auth_service.py
│   │   ├── note_service.py
│   │   └── __init__.py
│   │
│   ├── middleware/
│   │
│   │   ├── logging.py
│   │   └── __init__.py
│   │
│   ├── exceptions/
│   │
│   │   ├── custom_exceptions.py
│   │   ├── handlers.py
│   │   └── __init__.py
│   │
│   ├── utils/
│   │
│   │   ├── pagination.py
│   │   ├── datetime_utils.py
│   │   └── __init__.py
│   │
│   ├── tests/
│   │
│   │   ├── test_auth.py
│   │   ├── test_notes.py
│   │   └── conftest.py
│   │
│   └── main.py
│
├── migrations/
│
├── .env
│
├── requirements.txt
│
├── alembic.ini
│
└── README.md
```

---

# Folder Explanations

---

# app/

Main application package.

Contains all backend business logic.

---

# api/

Contains API endpoints.

Responsibilities:

* Receive requests
* Validate request schemas
* Call service layer
* Return responses

Should NOT:

* Access database directly
* Implement business logic

---

# api/auth/

Authentication endpoints.

Examples:

```http id="0x1ztu"
POST /auth/register

POST /auth/login
```

---

## routes.py

Responsible for:

```text id="8w0ehw"
Register User

Login User
```

Only request handling.

---

# api/notes/

Note management endpoints.

Examples:

```http id="v1x2rj"
POST /notes

GET /notes

GET /notes/{id}

PUT /notes/{id}

DELETE /notes/{id}
```

---

# core/

Contains application-wide infrastructure.

This folder becomes the backbone of the application.

---

## config.py

Application settings.

Examples:

```text id="f4a6or"
DATABASE_URL

JWT_SECRET

TOKEN_EXPIRE_MINUTES

ENVIRONMENT
```

Loads environment variables.

---

## database.py

Database initialization.

Responsibilities:

```text id="bgrx8y"
Create Engine

Create Session

Database Connection
```

---

## security.py

Authentication utilities.

Responsibilities:

```text id="sftye5"
Password Hashing

Password Verification

JWT Creation

JWT Verification
```

---

## dependencies.py

Reusable FastAPI dependencies.

Examples:

```text id="h6lqfc"
Get Current User

Get Database Session
```

Used by routes.

---

## constants.py

Application constants.

Examples:

```text id="u33v9v"
Roles

Status Values

Default Pagination Values
```

---

# models/

Database table definitions.

Each file maps to one database table.

---

## user.py

Represents:

```text id="b1vrti"
users table
```

---

## note.py

Represents:

```text id="mrz8co"
notes table
```

---

# schemas/

Request and response validation models.

These define API contracts.

---

## auth.py

Schemas for:

```text id="v5gdcm"
Register Request

Login Request

Login Response
```

---

## user.py

Schemas for:

```text id="9yvlzs"
User Response

User Profile
```

---

## note.py

Schemas for:

```text id="mwlf5z"
Create Note

Update Note

Note Response
```

---

## common.py

Shared schemas.

Examples:

```text id="0v3z7q"
Pagination Response

Success Response

Error Response
```

---

# repositories/

Handles database operations.

This layer talks directly to PostgreSQL.

---

## Why Repository Pattern?

Without repository:

```text id="q0x1s7"
Route → Database
```

Bad practice.

With repository:

```text id="8p7g1h"
Route
 ↓
Service
 ↓
Repository
 ↓
Database
```

Cleaner architecture.

---

## user_repository.py

Database operations for users.

Examples:

```text id="u6th9k"
Create User

Find By Email

Find By ID
```

---

## note_repository.py

Database operations for notes.

Examples:

```text id="40c4yd"
Create Note

Get Notes

Get Note

Delete Note
```

---

# services/

Business logic layer.

Most application logic lives here.

---

## auth_service.py

Responsibilities:

```text id="dbn4r5"
Validate Registration

Hash Password

Login User

Generate JWT
```

---

## note_service.py

Responsibilities:

```text id="1x59ru"
Create Note

Validate Ownership

Update Note

Delete Note
```

---

# middleware/

Custom request middleware.

---

## logging.py

Request logging.

Example:

```text id="d9jlwm"
Request Method

URL

Response Time

Status Code
```

Useful for debugging.

---

# exceptions/

Centralized error handling.

---

## custom_exceptions.py

Application-specific exceptions.

Examples:

```text id="q4zv0l"
UserAlreadyExists

InvalidCredentials

NoteNotFound
```

---

## handlers.py

Converts exceptions into API responses.

Example:

```json id="r7bsxj"
{
  "success": false,
  "message": "Note not found"
}
```

---

# utils/

Reusable helper functions.

---

## pagination.py

Pagination helpers.

Used by:

```http id="yvskov"
GET /notes?page=1&limit=20
```

---

## datetime_utils.py

Date formatting helpers.

---

# tests/

Automated tests.

Every module gets tests.

---

## test_auth.py

Tests:

```text id="0xkwzs"
Register

Login

JWT
```

---

## test_notes.py

Tests:

```text id="n01kgx"
Create Note

Update Note

Delete Note
```

---

## conftest.py

Shared testing setup.

Examples:

```text id="5r7wna"
Database Fixtures

Mock User

Test Client
```

---

# main.py

Application entry point.

Responsibilities:

```text id="0mjlwm"
Create FastAPI App

Register Routers

Register Middleware

Register Exception Handlers
```

---

# Root-Level Files

---

## .env

Environment variables.

Examples:

```text id="vr3xkz"
DATABASE_URL

JWT_SECRET

TOKEN_EXPIRE_MINUTES
```

Never commit this file.

---

## requirements.txt

Python dependencies.

---

## alembic.ini

Database migration configuration.

---

# migrations/

Database migration files.

Managed by Alembic.

Benefits:

* Versioned database changes
* Team collaboration
* Safe deployments

---

# Future Scalability

The structure is intentionally designed for future modules.

---

# OCR Module

Future:

```text id="o7ck2r"
api/ocr/

services/ocr/

repositories/ocr_repository.py

schemas/ocr.py

models/ocr_document.py
```

---

# AI Module

Future:

```text id="c4b42o"
api/ai/

services/ai/

schemas/summary.py

schemas/quiz.py

schemas/flashcard.py
```

---

# RAG Module

Future:

```text id="t0o6qn"
api/rag/

services/rag/

repositories/chroma_repository.py
```

---

# Analytics Module

Future:

```text id="xhdbsd"
api/analytics/

services/analytics/

schemas/analytics.py
```

---

# Microservices Evolution

Current:

```text id="3hpcjf"
FastAPI Monolith
```

Future:

```text id="tzqojx"
Auth Service

Study Service

AI Service

OCR Service

Analytics Service
```

Because modules are already isolated, extraction becomes easier.

---

# Final Architecture Summary

```text id="vzccu3"
API Layer
    │
    ▼

Service Layer
    │
    ▼

Repository Layer
    │
    ▼

PostgreSQL
```

This folder structure follows production backend patterns used in scalable FastAPI applications and provides a strong foundation for the upcoming OCR, ONNX AI, RAG, Docker, AWS, Redis, and Kubernetes phases of the AI Study Assistant Platform.
