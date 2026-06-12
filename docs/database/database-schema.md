# AI Study Assistant Platform

# Phase 1 Database Design

## Version

Phase 1

## Status

Architecture Approved

---

# Overview

Phase 1 supports:

* User Registration
* User Login
* JWT Authentication
* Notes CRUD

The database is designed using a **future-ready approach** so that OCR, AI, RAG, Analytics, and other modules can be added without redesigning existing tables.

---

# Database Design Principles

## 1. UUID Primary Keys

All major entities use UUIDs.

### Why?

* Better support for distributed systems
* Easier migration to microservices
* No predictable IDs
* Safer for public APIs

---

## 2. Audit Fields

Every table should contain:

* created_at
* updated_at

Benefits:

* Debugging
* Analytics
* Tracking user activity

---

## 3. Soft Delete Ready

Instead of permanently deleting records, future versions can support:

```text
deleted_at
```

This enables:

* Recovery
* Compliance
* Audit history

---

# Entity Relationship Diagram (ERD)

```text
+-------------+
|    Users    |
+-------------+
| id (PK)     |
+-------------+
       |
       | 1 : N
       |
       v

+-------------+
|    Notes    |
+-------------+
| id (PK)     |
| user_id(FK) |
+-------------+
```

---

# Phase 1 Tables

## Users Table

Stores user account information.

### Table Name

```text
users
```

### Columns

| Column        | Type         | Description          |
| ------------- | ------------ | -------------------- |
| id            | UUID         | Primary Key          |
| full_name     | VARCHAR(255) | User full name       |
| email         | VARCHAR(255) | Unique email         |
| password_hash | TEXT         | Hashed password      |
| role          | VARCHAR(50)  | User role            |
| is_active     | BOOLEAN      | Account status       |
| last_login_at | TIMESTAMP    | Last login timestamp |
| created_at    | TIMESTAMP    | Record creation      |
| updated_at    | TIMESTAMP    | Last update          |

---

### Constraints

#### Primary Key

```text
PRIMARY KEY (id)
```

#### Unique Email

```text
UNIQUE(email)
```

Reason:

Prevent duplicate accounts.

#### Required Fields

```text
full_name NOT NULL

email NOT NULL

password_hash NOT NULL
```

---

### Suggested Values

#### Role

```text
student
admin
```

Future roles:

```text
teacher
moderator
premium_user
```

---

## Notes Table

Stores user-created notes.

### Table Name

```text
notes
```

### Columns

| Column     | Type         | Description   |
| ---------- | ------------ | ------------- |
| id         | UUID         | Primary Key   |
| user_id    | UUID         | Owner user    |
| title      | VARCHAR(255) | Note title    |
| content    | TEXT         | Note content  |
| created_at | TIMESTAMP    | Creation time |
| updated_at | TIMESTAMP    | Last update   |

---

### Constraints

#### Primary Key

```text
PRIMARY KEY(id)
```

#### Foreign Key

```text
user_id REFERENCES users(id)
```

#### Required Fields

```text
user_id NOT NULL

title NOT NULL
```

---

# Relationships

## User → Notes

Relationship:

```text
One User
      |
      | 1 : N
      |
Many Notes
```

Meaning:

* One user can own many notes.
* One note belongs to exactly one user.

---

# Detailed ER Diagram

```text
┌──────────────────────┐
│        USERS         │
├──────────────────────┤
│ id (PK)              │
│ full_name            │
│ email (UNIQUE)       │
│ password_hash        │
│ role                 │
│ is_active            │
│ last_login_at        │
│ created_at           │
│ updated_at           │
└──────────┬───────────┘
           │
           │ 1 : N
           │
           ▼

┌──────────────────────┐
│        NOTES         │
├──────────────────────┤
│ id (PK)              │
│ user_id (FK)         │
│ title                │
│ content              │
│ created_at           │
│ updated_at           │
└──────────────────────┘
```

---

# Index Strategy

Indexes are critical for performance.

---

## Users Table Indexes

### Primary Key Index

```text
users(id)
```

Automatically created.

---

### Unique Email Index

```text
users(email)
```

Used by:

```text
Login

Registration

Password Reset
```

This will be one of the most frequently queried columns.

---

## Notes Table Indexes

### Primary Key Index

```text
notes(id)
```

---

### User Notes Index

```text
notes(user_id)
```

Used for:

```text
GET /notes
```

Query example:

```text
Find all notes belonging to user
```

---

### Composite Index

```text
(user_id, created_at)
```

Used for:

```text
Latest Notes
Dashboard Screens
Pagination
```

---

# Authentication Design

## Why JWT Does Not Need a Table

Phase 1 uses:

```text
JWT Authentication
```

JWTs are stateless.

The server verifies:

```text
Token Signature
Expiration
User ID
```

No database lookup required.

---

## Future Refresh Tokens

When refresh tokens are added:

New table:

```text
user_sessions
```

Example:

```text
id
user_id
refresh_token
device_info
expires_at
created_at
```

---

# Future Database Expansion

The current schema is intentionally designed for future AI features.

---

# OCR Module

Future Table

```text
ocr_documents
```

### Relationship

```text
users
   |
   v
notes
   |
   v
ocr_documents
```

### Purpose

Store:

* Extracted text
* OCR confidence
* OCR status

---

# Summaries Module

Future Table

```text
summaries
```

### Relationship

```text
notes
   |
   v
summaries
```

### Purpose

Store:

* Generated summary
* Summary type
* Generation metadata

---

# Flashcards Module

Future Tables

```text
flashcard_sets

flashcards
```

### Relationship

```text
notes
   |
   v
flashcard_sets
   |
   v
flashcards
```

### Purpose

Store:

* Question
* Answer
* Difficulty
* Learning progress

---

# Quiz Module

Future Tables

```text
quizzes

quiz_questions

quiz_attempts
```

### Relationship

```text
notes
   |
   v
quizzes
   |
   v
quiz_questions
```

### Purpose

Store:

* Questions
* Options
* Correct answers
* User scores

---

# RAG Module

Future Tables

```text
document_chunks
```

### Relationship

```text
notes
   |
   v
document_chunks
```

### Purpose

Store:

* Chunk text
* Chunk metadata
* Embedding references

Actual vectors will be stored in:

```text
ChromaDB
```

PostgreSQL stores only metadata.

---

# Future ER Diagram

```text
users
  |
  | 1:N
  |
notes
  |
  ├──────── ocr_documents
  |
  ├──────── summaries
  |
  ├──────── flashcard_sets
  |              |
  |              └──── flashcards
  |
  ├──────── quizzes
  |              |
  |              └──── quiz_questions
  |
  └──────── document_chunks
```

---

# Scaling Considerations

## Pagination

Design all list APIs with pagination.

Example:

```text
GET /notes?page=1&limit=20
```

Avoid loading all notes at once.

---

## Large Notes

Future support:

```text
PDFs
Images
Documents
```

Store files separately.

Database stores:

```text
metadata
```

File contents belong in:

```text
Local Storage (Phase 1)

AWS S3 (Future)
```

---

## Read Performance

Important indexes:

```text
users(email)

notes(user_id)

notes(user_id, created_at)
```

These support the most common queries.

---

# Final Schema Summary

## Current Tables

```text
users
notes
```

## Current Relationships

```text
users (1)
    |
    |
    v
notes (many)
```

## Future Tables

```text
ocr_documents

summaries

flashcard_sets
flashcards

quizzes
quiz_questions
quiz_attempts

document_chunks

user_sessions
```

The schema remains simple for Phase 1 while providing a clear path for OCR, AI generation, analytics, and RAG features in later phases.
