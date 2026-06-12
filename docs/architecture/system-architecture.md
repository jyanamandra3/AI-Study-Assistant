# AI Study Assistant Platform

## Phase 1 – System Architecture

### Version

Phase 1

### Status

Architecture Approved

### Goal

Build a production-style learning project that gradually evolves from a simple application into a complete AI-powered study platform.

The project is designed to teach:

* React Native
* FastAPI
* PostgreSQL
* Authentication & Security
* OCR
* ONNX Models
* RAG
* Docker
* AWS
* Redis
* Microservices
* Kubernetes

---

# Phase 1 Scope

## Included Features

### Authentication

* User Registration
* User Login
* JWT Authentication

### Notes Management

* Create Notes
* Read Notes
* Update Notes
* Delete Notes

### Persistence

* PostgreSQL Database

### Client Application

* React Native Mobile App

### Backend Application

* FastAPI

---

## Excluded From Phase 1

The following features are intentionally postponed:

* OCR
* ONNX Models
* Summarization
* Quiz Generation
* Flashcards
* Fill-in-the-Blanks
* RAG
* ChromaDB
* Redis
* Docker
* AWS
* Microservices
* Kubernetes

The architecture will still be designed to support these future additions.

---

# Architecture Style

## Modular Monolith

Phase 1 follows a Modular Monolith architecture.

### Why?

A modular monolith provides:

* Simpler deployment
* Faster development
* Easier debugging
* Lower infrastructure complexity
* Clear module boundaries

This allows us to focus on software engineering fundamentals before introducing distributed systems.

---

# High-Level Architecture

```text
+-------------------------------------+
|       React Native Mobile App       |
+------------------+------------------+
                   |
                   | HTTPS / REST API
                   |
                   v
+-------------------------------------+
|             FastAPI API             |
|                                     |
|  - Auth Module                      |
|  - Notes Module                     |
+------------------+------------------+
                   |
                   v
+-------------------------------------+
|           Service Layer             |
|                                     |
|  - Auth Service                     |
|  - Notes Service                    |
+------------------+------------------+
                   |
                   v
+-------------------------------------+
|         Repository Layer            |
|                                     |
|  - User Repository                  |
|  - Notes Repository                 |
+------------------+------------------+
                   |
                   v
+-------------------------------------+
|            PostgreSQL               |
|                                     |
|  - Users Table                      |
|  - Notes Table                      |
+-------------------------------------+
```

---

# Request Flow

## User Login Flow

```text
User
 |
 v
React Native App
 |
 | POST /auth/login
 v
FastAPI Router
 |
 v
Auth Service
 |
 | Verify Password
 | Generate JWT
 v
User Repository
 |
 v
PostgreSQL
 |
 v
User Record
 |
 v
JWT Token Generated
 |
 v
Response Returned
 |
 v
React Native Stores Token
```

---

## Create Note Flow

```text
User
 |
 v
React Native App
 |
 | POST /notes
 | Authorization: Bearer <token>
 v
JWT Authentication Middleware
 |
 | Validate Token
 v
Notes Router
 |
 v
Notes Service
 |
 v
Notes Repository
 |
 v
PostgreSQL
 |
 v
Note Saved
 |
 v
Response Returned
```

---

# Component Responsibilities

## React Native Application

### Responsibilities

* User Interface
* Navigation
* Form Handling
* API Calls
* State Management
* Local Token Storage

### Not Responsible For

* Business Logic
* Authentication Rules
* Database Operations

---

## FastAPI Router Layer

### Responsibilities

* Receive Requests
* Validate Input
* Call Services
* Return Responses

### Example Endpoints

```http
POST /auth/register
POST /auth/login

GET /notes
POST /notes
PUT /notes/{id}
DELETE /notes/{id}
```

### Not Responsible For

* Database Access
* JWT Generation Logic
* Business Rules

---

## Service Layer

### Responsibilities

Business logic belongs here.

### Auth Service

* Register User
* Hash Password
* Validate Credentials
* Generate JWT

### Notes Service

* Create Note
* Update Note
* Delete Note
* Validate Ownership

---

## Repository Layer

### Responsibilities

Database access only.

### Examples

```text
create_user()

get_user_by_email()

create_note()

update_note()

delete_note()
```

### Not Responsible For

* Authentication Logic
* Business Logic
* Authorization

---

## PostgreSQL

### Responsibilities

Persistent data storage.

### Tables

* users
* notes

No application logic should exist in the database layer.

---

# Backend Project Structure

```text
backend/

└── app/
    ├── api/
    │   ├── auth/
    │   └── notes/
    │
    ├── core/
    │   ├── config/
    │   ├── security/
    │   └── database/
    │
    ├── models/
    │
    ├── schemas/
    │
    ├── repositories/
    │
    ├── services/
    │
    ├── tests/
    │
    ├── utils/
    │
    └── main.py
```

---

## Layer Responsibilities

| Layer        | Responsibility                  |
| ------------ | ------------------------------- |
| api          | Request handling                |
| services     | Business logic                  |
| repositories | Database access                 |
| models       | Database entities               |
| schemas      | Request and response validation |
| core         | Configuration and security      |
| tests        | Automated testing               |

---

# React Native Project Structure

```text
mobile/

└── src/
    ├── screens/
    ├── navigation/
    ├── components/
    ├── services/
    ├── hooks/
    ├── store/
    ├── utils/
    ├── constants/
    └── types/
```

---

# Security Considerations

## Password Security

Passwords must never be stored in plain text.

Store:

```text
hashed_password
```

Use:

```text
bcrypt
```

---

## JWT Authentication

Protected endpoints require:

```http
Authorization: Bearer <token>
```

Benefits:

* Stateless authentication
* Easy scaling
* Mobile-friendly

---

## Authorization

Users must only access their own notes.

Example validation:

```text
note.user_id == current_user.id
```

---

## Input Validation

Validate:

* Email format
* Password strength
* Note title length
* Request payload size

---

## HTTPS

Production deployments must use:

```text
HTTPS
```

Never expose authentication traffic over plain HTTP.

---

## SQL Injection Protection

Use:

* SQLAlchemy ORM
* Parameterized Queries

Avoid raw SQL whenever possible.

---

# Scalability Considerations

Although Phase 1 is small, design decisions should support future growth.

---

## Stateless API

FastAPI servers should not store user sessions.

Authentication relies entirely on JWT.

Benefits:

* Horizontal Scaling
* Load Balancers
* Multiple API Instances

---

## UUID Primary Keys

Use UUIDs instead of auto-increment integers.

Benefits:

* Better support for distributed systems
* Easier migration to microservices

---

## Pagination

Design APIs for pagination from day one.

Example:

```http
GET /notes?page=1&limit=20
```

Avoid returning large datasets.

---

## Storage Abstraction

Create a storage layer abstraction.

Current implementation:

```text
Local Storage
```

Future implementation:

```text
AWS S3
```

Application code should not change when storage changes.

---

# Future Integration Points

## OCR Module

Future architecture:

```text
Notes Upload
      |
      v
OCR Service
      |
      v
Extracted Text
      |
      v
PostgreSQL
```

Planned location:

```text
services/ocr/
```

---

## ONNX AI Module

Future architecture:

```text
OCR Text
      |
      v
AI Service
      |
      +--> Summarization
      +--> Quiz Generation
      +--> Flashcards
      +--> ELI5
```

Planned location:

```text
services/ai/
```

---

## RAG Module

Future architecture:

```text
OCR Text
      |
      v
Chunking
      |
      v
Embedding Model
      |
      v
ChromaDB
      |
      v
Question Answering
```

Planned location:

```text
services/rag/
```

---

## Docker Integration

Future deployment architecture:

```text
Docker Compose

├── FastAPI
├── PostgreSQL
├── ChromaDB
└── React Dashboard
```

Requirements already satisfied:

* Stateless API
* Environment-based configuration
* Externalized database

---

## AWS Integration

### Current

```text
Local Files
PostgreSQL
FastAPI Server
```

### Future

```text
AWS S3
AWS RDS
AWS EC2 / ECS
AWS Secrets Manager
```

### Mapping

| Current               | AWS Equivalent  |
| --------------------- | --------------- |
| Local Files           | S3              |
| PostgreSQL            | RDS             |
| FastAPI Server        | EC2 / ECS       |
| Environment Variables | Secrets Manager |

---

# Architecture Principles

The Phase 1 system must follow these principles:

1. Modular Monolith
2. Separation of Concerns
3. Stateless Authentication
4. Layered Architecture
5. Security by Default
6. Future-Ready Design
7. Testability
8. Scalability

---

# Final Architecture Summary

```text
React Native
      |
      v
FastAPI

├── Auth Module
├── Notes Module

      |
      v

Service Layer

      |
      v

Repository Layer

      |
      v

PostgreSQL
```

Future modules such as OCR, ONNX AI, RAG, Redis, Docker, AWS, Microservices, and Kubernetes will be added without requiring major architectural changes.
