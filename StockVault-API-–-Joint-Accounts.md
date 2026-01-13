This document defines the **core API endpoints** for managing **Joint Accounts** in StockVault. It is intentionally limited to the `joint_accounts` table only and excludes membership, invitations, contributions, and payouts.

---

## 1. Scope

This controller is responsible for:
- Creating a joint account
- Fetching joint account details
- Listing a user’s joint accounts
- Deleting / closing a joint account

All endpoints require authentication.

---

## 2. Data Model

### Table: `joint_accounts`

| Field | Type | Notes |
|---|---|---|
| id | int | Primary key |
| title | varchar(50) | Joint account name |
| created_by | int | FK → users.id |
| created_at | datetime | Auto-generated |

> The `created_by` user is considered the **owner/admin** of the joint account.

---

## 3. Authentication

All requests must include:
```
Authorization: Bearer <jwt-token>
```

The authenticated user must be the **creator** of the joint account to manage or delete it.

---

## 4. API Endpoints

### 4.1 Create Joint Account

**POST** `/api/v1/joint-accounts`

Creates a new joint account.

#### Request Body
```json
{
  "title": "Family Stokvel"
}
```

#### Behaviour
- Authenticated user becomes `created_by`
- Creates a new joint account record

#### Response (201 Created)
```json
{
  "id": 1,
  "title": "Family Stokvel",
  "createdBy": 3,
  "createdAt": "2026-01-12"
}
```

---

### 4.2 Fetch Joint Account Details

**GET** `/api/v1/joint-accounts/{id}`

Returns details of a specific joint account.

#### Behaviour
- User must be the creator

#### Response (200 OK)
```json
{
  "id": 1,
  "title": "Family Stokvel",
  "createdBy": 3,
  "createdAt": "2026-01-12"
}
```

---

### 4.3 List User’s Joint Accounts

**GET** `/api/v1/joint-accounts`

Returns all joint accounts created by the authenticated user.

#### Response (200 OK)
```json
[
  {
    "id": 1,
    "title": "Family Stokvel",
    "createdAt": "2026-01-12"
  }
]
```

---

### 4.4 Delete / Close Joint Account

**DELETE** `/api/v1/joint-accounts/{id}`

Deletes (closes) a joint account.

#### Behaviour
- Only the creator can delete the account
- Deletion may be:
  - **Hard delete** (row removed), or
  - **Soft delete** (recommended for audit purposes)

#### Response (200 OK)
```json
{
  "message": "Joint account closed successfully"
}
```

---

## 5. Business Rules Summary

- Only authenticated users can create joint accounts
- A joint account has exactly one creator
- Only the creator can view or delete their joint accounts
- Joint account lifecycle is managed entirely by this controller

---

## 6. Status Codes

| Code | Meaning |
|---|---|
| 200 | Success |
| 201 | Created |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not found |

---

**StockVault API – Joint Accounts (Core Controller)**

