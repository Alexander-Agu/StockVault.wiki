# StockVault API – Authentication & User Onboarding

This document defines the **API endpoint design and behaviour** for **User Authentication, Onboarding, and Profile Management** in the StockVault platform. It is intended for backend, frontend.

---

## 1. Scope
This README focuses **strictly on user onboarding and authentication**, including:
- User registration
- Email verification
- Login & logout
- JWT-based authentication
- Profile management
- Password security rules

---

## 2. Core Principles
- RESTful, resource-based API design
- JWT token-based authentication
- Passwords are **never stored in plain text**
- Email must be verified before full access
- Private routes are protected by access tokens

---

## 3. User Entity

### Database Table: `users`

| Field | Type | Notes |
|---|---|---|
| id | int | Primary key |
| first_name | varchar(40) | Required |
| last_name | varchar(40) | Required |
| email | varchar(100) | Unique, required |
| phone_number | varchar(15) | Optional |
| password_hash | varchar(255) | Hashed + salted |
| created_at | datetime | Auto-generated |
| updated_at | datetime | Auto-updated |

> ⚠️ Passwords are hashed using a strong one-way algorithm (e.g. bcrypt / Argon2).

---

## 4. Authentication Flow (High Level)

1. User registers with email + password
2. System sends email verification link/token
3. User verifies email
4. User logs in → receives JWT access token
5. Token is sent with every protected request
6. User logs out (token invalidated client-side or via blacklist)

---

## 5. API Endpoints

### 5.1 Register User

**POST** `/api/v1/auth/register`

Registers a new user account.

#### Request Body
```json
{
  "firstName": "Alex",
  "lastName": "Agu",
  "email": "alex@example.com",
  "phoneNumber": "+27781234567",
  "password": "StrongPassword123!"
}
```

#### Behaviour
- Validates input
- Hashes password
- Creates user record
- Generates email verification token
- Sends verification email

#### Response (201 Created)
```json
{
  "message": "Registration successful. Please verify your email."
}
```

---

### 5.2 Verify Email

**POST** `/api/v1/auth/verify-email`

Verifies a user email using a token.

#### Request Body
```json
{
  "token": "email-verification-token"
}
```

#### Behaviour
- Validates token
- Marks email as verified
- Token becomes invalid after use

#### Response (200 OK)
```json
{
  "message": "Email verified successfully."
}
```

---

### 5.3 Login

**POST** `/api/v1/auth/login`

Authenticates a user and returns a JWT.

#### Request Body
```json
{
  "email": "alex@example.com",
  "password": "StrongPassword123!"
}
```

#### Behaviour
- Checks email exists
- Verifies password hash
- Confirms email is verified
- Issues JWT access token

#### Response (200 OK)
```json
{
  "accessToken": "jwt-token",
  "expiresIn": 3600
}
```

---

### 5.4 Logout

**POST** `/api/v1/auth/logout`

Logs the user out.

#### Headers
```
Authorization: Bearer <jwt-token>
```

#### Behaviour
- Client removes token OR
- Server blacklists token (optional)

#### Response (200 OK)
```json
{
  "message": "Logged out successfully."
}
```

---

## 6. Profile Management

### 6.1 Get Current User Profile

**GET** `/api/v1/users/me`

Returns authenticated user details.

#### Headers
```
Authorization: Bearer <jwt-token>
```

#### Response
```json
{
  "id": 1,
  "firstName": "Alex",
  "lastName": "Agu",
  "email": "alex@example.com",
  "phoneNumber": "+27781234567",
  "createdAt": "2026-01-10"
}
```

---

### 6.2 Update Profile

**PUT** `/api/v1/users/me`

Updates user profile details.

#### Request Body
```json
{
  "firstName": "Alexander",
  "lastName": "Agu",
  "phoneNumber": "+27781230000"
}
```

#### Behaviour
- Only updates allowed fields
- Email change requires re-verification

#### Response (200 OK)
```json
{
  "message": "Profile updated successfully."
}
```

---

## 7. Password Security

### Rules
- Passwords are hashed and salted
- Plain passwords are never stored or logged
- Minimum strength rules enforced
- Password reset tokens are **time-limited** and **single-use**

---

## 8. Password Recovery Flow

### 8.1 Forgot Password

**POST** `/api/v1/auth/forgot-password`

Initiates the password reset process.

#### Request Body
```json
{
  "email": "alex@example.com"
}
```

#### Behaviour
- Does not reveal whether email exists
- Generates a secure, time-limited reset token
- Sends password reset link via email

#### Response (200 OK)
```json
{
  "message": "If the email exists, a password reset link has been sent."
}
```

---

### 8.2 Reset Password

**POST** `/api/v1/auth/reset-password`

Resets the user password using a valid token.

#### Request Body
```json
{
  "token": "password-reset-token",
  "newPassword": "NewStrongPassword123!"
}
```

#### Behaviour
- Validates token and expiry
- Hashes new password
- Invalidates token after use
- Forces re-login on all devices

#### Response (200 OK)
```json
{
  "message": "Password reset successfully. Please log in again."
}
```

---

## 9. Authentication Middleware

Protected routes require:
```
Authorization: Bearer <jwt-token>
```

The backend must:
- Validate token signature
- Check expiration
- Attach user context to request

---

## 9. Frontend Responsibilities

- Store JWT securely (memory / http-only cookies)
- Protect private routes
- Redirect unverified users
- Handle token expiration

---

## 10. Status Codes Summary

| Code | Meaning |
|---|---|
| 200 | Success |
| 201 | Created |
| 400 | Validation error |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not found |
| 409 | Conflict (duplicate email) |

---

## 11. Versioning

All endpoints are versioned:
```
/api/v1/
```

Breaking changes require a new version.

---

## 12. Next Steps
- Extend auth to stokvel permissions
- Add role-based access control (RBAC)
- Add refresh tokens
- Add audit logging hooks

---

**StockVault API – Authentication & User Management**