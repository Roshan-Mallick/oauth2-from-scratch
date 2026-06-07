# OAuth 2.0 From Scratch

Build a complete OAuth 2.0 Authorization Server from scratch while exploring improvements to modern authentication and authorization systems.

---

## Why I Built This

I wanted to understand how OAuth 2.0 actually works behind the scenes instead of simply integrating existing providers.

While using Google Login, GitHub Login, and other OAuth-based authentication systems, I realized that I understood how to consume them as a developer but not how they were implemented internally.

This project is my attempt to learn:

* Backend Development
* Authentication & Authorization
* API Security
* JWTs and Token Management
* Database Design
* OAuth 2.0 Architecture

Rather than treating OAuth as a black box, I want to build every major component myself and understand the design decisions that make modern authentication systems work.

---

## Project Goals

* Build a complete OAuth 2.0 Authorization Server
* Implement the Authorization Code Flow
* Understand token issuance and validation
* Learn secure authentication practices
* Explore OAuth 2.0 limitations
* Experiment with improvements to existing authorization models

---

## Features

### Core OAuth Features

* User Registration
* User Login
* Password Hashing (bcrypt)
* Session Management
* Client Registration
* Authorization Endpoint
* Consent Screen
* Authorization Code Flow
* Access Tokens (JWT)
* Refresh Tokens
* Token Validation
* Protected APIs
* User Info Endpoint

### Security Features

* Secure Password Storage
* CSRF Protection
* Input Validation
* Secure Cookies
* Token Expiration
* Refresh Token Rotation

---

## Tech Stack

### Backend

* Node.js
* Express.js

### Database

* PostgreSQL

### Authentication

* bcrypt
* JWT

### Development Tools

* Git
* GitHub
* Postman

---

## Project Structure

```text
src/
├── controllers/
├── routes/
├── middleware/
├── services/
├── models/
├── database/
├── utils/
├── config/
├── validators/
└── app.js
```

---

## Database Schema

### users

```sql
id
email
password_hash
created_at
updated_at
```

### clients

```sql
id
client_id
client_secret
name
redirect_uri
created_at
```

### authorization_codes

```sql
id
code
user_id
client_id
expires_at
```

### access_tokens

```sql
id
token
user_id
client_id
expires_at
```

### refresh_tokens

```sql
id
token
user_id
client_id
expires_at
```

---

## OAuth 2.0 Flow

```text
User
 ↓
Client Application
 ↓
Authorization Server
 ↓
User Login
 ↓
Consent Screen
 ↓
Authorization Code
 ↓
Client Application
 ↓
Token Exchange
 ↓
Access Token
 ↓
Protected Resource
```

### Flow Steps

1. User visits a client application.
2. Client redirects the user to the authorization server.
3. User authenticates.
4. User grants permissions.
5. Authorization server generates an authorization code.
6. Client exchanges the code for an access token.
7. Client accesses protected resources.
8. Resource server validates the token.

---

## Problems With Current OAuth 2.0

Although OAuth 2.0 is widely adopted and battle-tested, it still has limitations:

* Complex implementation
* Difficult for beginners to understand
* Broad permission scopes
* Poor permission visibility for users
* Token theft remains a concern
* Limited auditing capabilities
* Consent screens are often confusing
* Revoking permissions is not always straightforward

---

## Planned Improvements

This project will also explore possible enhancements beyond standard OAuth 2.0.

### Fine-Grained Permissions

Instead of:

```text
Read Profile
```

Use:

```text
Read Name
Read Email
Read Avatar
```

### Time-Based Permissions

Users can grant access for:

* 10 Minutes
* 1 Hour
* 1 Day
* 7 Days
* 30 Days

### Permission Dashboard

Allow users to see:

* Connected Applications
* Granted Permissions
* Last Access Time
* Expiration Dates

### Audit Logs

Track:

* Authorization Requests
* Token Issuance
* API Access Events
* Permission Changes

### Device-Bound Tokens

Bind tokens to specific devices to reduce risks from token theft.

---

## Learning Outcomes

By completing this project I expect to gain practical experience with:

* HTTP Fundamentals
* REST APIs
* Backend Development
* Database Design
* Authentication Systems
* Authorization Systems
* JWT Internals
* OAuth 2.0 Architecture
* Secure Coding Practices
* API Security

---

## Disclaimer

This project is intended for educational and research purposes.

The primary goal is learning how OAuth 2.0 works internally and exploring possible improvements to existing authorization systems.

This implementation should not be considered production-ready without additional security reviews, testing, monitoring, auditing, and hardening.

---

## Status

🚧 Work In Progress

Building OAuth 2.0 from first principles while documenting the journey, lessons learned, design decisions, and potential improvements along the way.

