# AI Study Assistant Platform

# Phase 1 React Native Folder Structure

## Version

Phase 1

## Status

Architecture Approved

---

# Goal

Build a production-ready React Native application that supports:

* User Registration
* User Login
* JWT Authentication
* Notes CRUD

while remaining scalable for future modules such as:

* OCR
* AI Summaries
* Flashcards
* Quizzes
* RAG Chat
* Analytics Dashboard
* Offline Support
* Notifications

---

# Mobile Architecture Philosophy

The React Native application should follow a feature-oriented structure with clear separation between:

* UI
* Navigation
* State Management
* API Communication
* Business Logic
* Reusable Components

---

# High-Level Mobile Architecture

```text id="o7h7kr"
Screens
   │
   ▼

Hooks
   │
   ▼

Services (API Layer)
   │
   ▼

Backend API
```

Global application state:

```text id="8shq4q"
Redux Toolkit
       │
       ▼
Entire Application
```

---

# Complete Folder Structure

```text id="42f4hm"
mobile/

├── src/
│
│   ├── assets/
│   │
│   ├── screens/
│   │
│   │   ├── auth/
│   │   │   ├── LoginScreen.tsx
│   │   │   └── RegisterScreen.tsx
│   │   │
│   │   ├── notes/
│   │   │   ├── NotesListScreen.tsx
│   │   │   ├── CreateNoteScreen.tsx
│   │   │   ├── EditNoteScreen.tsx
│   │   │   └── NoteDetailsScreen.tsx
│   │   │
│   │   └── profile/
│   │       └── ProfileScreen.tsx
│   │
│   ├── navigation/
│   │
│   │   ├── AuthNavigator.tsx
│   │   ├── AppNavigator.tsx
│   │   ├── RootNavigator.tsx
│   │   └── navigationTypes.ts
│   │
│   ├── components/
│   │
│   │   ├── common/
│   │   │   ├── AppButton.tsx
│   │   │   ├── AppInput.tsx
│   │   │   ├── Loader.tsx
│   │   │   └── EmptyState.tsx
│   │   │
│   │   ├── notes/
│   │   │   └── NoteCard.tsx
│   │   │
│   │   └── auth/
│   │       └── AuthHeader.tsx
│   │
│   ├── services/
│   │
│   │   ├── api/
│   │   │   ├── apiClient.ts
│   │   │   ├── authApi.ts
│   │   │   └── notesApi.ts
│   │   │
│   │   └── storage/
│   │       └── secureStorage.ts
│   │
│   ├── store/
│   │
│   │   ├── slices/
│   │   │   ├── authSlice.ts
│   │   │   └── notesSlice.ts
│   │   │
│   │   ├── selectors/
│   │   │
│   │   └── index.ts
│   │
│   ├── hooks/
│   │
│   │   ├── useAuth.ts
│   │   └── useNotes.ts
│   │
│   ├── constants/
│   │
│   │   ├── api.ts
│   │   ├── routes.ts
│   │   └── appConstants.ts
│   │
│   ├── theme/
│   │
│   │   ├── colors.ts
│   │   ├── spacing.ts
│   │   ├── typography.ts
│   │   └── index.ts
│   │
│   ├── types/
│   │
│   │   ├── auth.ts
│   │   ├── note.ts
│   │   └── common.ts
│   │
│   ├── utils/
│   │
│   │   ├── validators.ts
│   │   ├── dateUtils.ts
│   │   └── helpers.ts
│   │
│   └── App.tsx
│
├── android/
│
├── ios/
│
└── package.json
```

---

# Screens

Screens represent complete pages.

Each screen is responsible for:

* User interaction
* Rendering UI
* Calling hooks
* Displaying data

Screens should NOT:

* Call APIs directly
* Store global state
* Contain reusable UI logic

---

# Authentication Screens

## LoginScreen

Purpose:

```text id="3hks3j"
User Login
```

Responsibilities:

* Email input
* Password input
* Login button
* Navigation to Register

---

## RegisterScreen

Purpose:

```text id="s4o5el"
User Registration
```

Responsibilities:

* Full Name
* Email
* Password
* Submit Registration

---

# Notes Screens

## NotesListScreen

Purpose:

```text id="d1c7dq"
Display all notes
```

Responsibilities:

* Notes list
* Search (future)
* Pagination (future)

---

## CreateNoteScreen

Purpose:

```text id="4rbjlwm"
Create a note
```

---

## EditNoteScreen

Purpose:

```text id="v6i6mo"
Edit existing note
```

---

## NoteDetailsScreen

Purpose:

```text id="c11kws"
View full note
```

---

# Profile Screen

## ProfileScreen

Purpose:

```text id="dly4nn"
User profile

Logout

Settings (future)
```

---

# Components

Reusable UI building blocks.

---

# Common Components

Reusable throughout the application.

---

## AppButton

Standard application button.

Benefits:

* Consistent design
* Single styling location

---

## AppInput

Reusable text input.

Used by:

```text id="e9g0xg"
Login

Register

Create Note

Edit Note
```

---

## Loader

Loading indicator.

---

## EmptyState

Displays:

```text id="izgtwi"
No Notes Found
```

---

# Notes Components

## NoteCard

Displays:

```text id="w76syx"
Title

Preview

Date
```

Used in notes list.

---

# Navigation

Handles movement between screens.

---

# Navigation Structure

```text id="vxl81f"
Root Navigator
      │
      ├── Auth Navigator
      │
      └── App Navigator
```

---

# RootNavigator

Determines:

```text id="j4kmvs"
Logged In?

Yes → App Navigator

No → Auth Navigator
```

---

# AuthNavigator

Authentication screens only.

```text id="x6iv7g"
Login

Register
```

---

# AppNavigator

Protected application screens.

```text id="d38m0f"
Notes

Profile
```

Future:

```text id="l7w5hu"
OCR

AI

Analytics

RAG Chat
```

---

# API Layer

The API layer is responsible for backend communication.

---

# Why Separate API Layer?

Bad:

```text id="1z9sbn"
Screen → Axios Call
```

Good:

```text id="d5spp9"
Screen
   │
Hook
   │
API Service
   │
Backend
```

Benefits:

* Easier testing
* Easier maintenance
* Centralized networking

---

# apiClient.ts

Responsible for:

```text id="k9dlv3"
Axios Instance

Headers

JWT Injection

Error Handling
```

Single source of API configuration.

---

# authApi.ts

Authentication endpoints.

Examples:

```text id="j9fjlwm"
register()

login()
```

---

# notesApi.ts

Notes endpoints.

Examples:

```text id="jlwm7v"
getNotes()

getNote()

createNote()

updateNote()

deleteNote()
```

---

# Secure Storage

## secureStorage.ts

Stores:

```text id="0yp7w3"
JWT Token
```

Recommended libraries:

```text id="6h6zgs"
React Native Keychain

Expo Secure Store
```

Avoid AsyncStorage for sensitive tokens.

---

# State Management

Recommended:

```text id="7g07zt"
Redux Toolkit
```

---

# Why Redux Toolkit?

Benefits:

* Predictable state
* Scalable architecture
* DevTools support
* Industry standard

---

# Store Structure

```text id="d7c9pw"
store/

├── slices/
│
├── selectors/
│
└── index.ts
```

---

# authSlice

Stores:

```text id="rvf8es"
User

JWT Token

Authentication Status
```

---

# notesSlice

Stores:

```text id="0lg4qj"
Notes List

Selected Note

Loading States
```

---

# Hooks

Hooks connect UI with business logic.

---

## useAuth

Responsibilities:

```text id="u2w00w"
Login

Register

Logout

Current User
```

---

## useNotes

Responsibilities:

```text id="7gjjsn"
Create Note

Update Note

Delete Note

Fetch Notes
```

---

# Constants

Application-wide constants.

---

## api.ts

Stores:

```text id="h9mfww"
Base URL

API Endpoints
```

---

## routes.ts

Stores:

```text id="2qom6r"
Screen Names

Navigation Routes
```

---

# Theme

Centralized design system.

---

## colors.ts

Application colors.

---

## spacing.ts

Application spacing system.

---

## typography.ts

Fonts and text styles.

---

# Types

TypeScript interfaces.

---

## auth.ts

Authentication models.

---

## note.ts

Note models.

---

## common.ts

Shared types.

---

# Utils

Reusable helper functions.

---

## validators.ts

Form validation.

Examples:

```text id="kuymu3"
Email Validation

Password Validation
```

---

## dateUtils.ts

Date formatting.

---

# Future Scalability

The structure is intentionally designed for future modules.

---

# OCR Module

Future structure:

```text id="bx0c7g"
screens/ocr/

components/ocr/

services/api/ocrApi.ts

hooks/useOCR.ts

store/slices/ocrSlice.ts
```

---

# AI Module

Future structure:

```text id="d2sr4h"
screens/ai/

components/ai/

services/api/aiApi.ts

hooks/useAI.ts

store/slices/aiSlice.ts
```

---

# Flashcards Module

Future structure:

```text id="zyabz9"
screens/flashcards/

components/flashcards/

store/slices/flashcardsSlice.ts
```

---

# Quiz Module

Future structure:

```text id="3bdh2l"
screens/quiz/

components/quiz/

store/slices/quizSlice.ts
```

---

# RAG Chat Module

Future structure:

```text id="4ydhwu"
screens/chat/

components/chat/

services/api/ragApi.ts

store/slices/chatSlice.ts
```

---

# Final Architecture Summary

```text id="1mgxbj"
Screens
    │
    ▼

Hooks
    │
    ▼

API Layer
    │
    ▼

Backend API


Global State
    │
    ▼

Redux Toolkit
```

This structure provides a clean, scalable foundation for the AI Study Assistant Platform and supports future expansion into OCR, AI-powered learning tools, RAG, analytics, offline synchronization, and cloud-native deployments without requiring major refactoring.
