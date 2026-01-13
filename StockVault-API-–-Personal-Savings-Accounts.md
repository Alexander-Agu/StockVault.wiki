This document defines the **API design and behaviour** for **Personal Savings Accounts** in the StockVault platform. It covers account creation, deposits, withdrawals, balance visibility, lock enforcement, and transaction visibility.

---

## 1. Scope
This README focuses on **individual (non-joint) savings accounts**, excluding stokvel/joint logic.

Included:
- Personal account creation
- Deposits & withdrawals
- Balance tracking
- Savings locks
- Transaction history access

Authentication is required for **all endpoints**.

---

## 2. Core Principles
- One personal account belongs to exactly one user
- All monetary changes are recorded as immutable transactions
- Balances are derived from transactions (stored balance is authoritative but validated)
- Locked funds cannot be withdrawn
- All amounts are stored in **cents** to avoid floating-point errors

---

## 3. Data Model

### 3.1 Table: `personal_accounts`

| Field | Type | Notes |
|---|---|---|
| id | int | Primary key |
| user_id | int | FK → users.id |
| title | varchar(30) | User-defined name |
| balance_cents | int | Current balance (in cents) |
| created_at | datetime | Auto-generated |

---

### 3.2 Table: `account_locks`

| Field | Type | Notes |
|---|---|---|
| id | int | Primary key |
| personal_account_id | int | FK → personal_accounts.id |
| locked_until | datetime | Lock expiry date |
| is_active | bool | Lock status |

> Only **one active lock** may exist per account at any time.

---

## 4. Authentication Requirements

All endpoints require:
```
Authorization: Bearer <jwt-token>
```

The authenticated user **must own the account**.

---

## 5. API Endpoints

### 5.1 Create Personal Account

**POST** `/api/v1/personal-accounts`

Creates a new personal savings account.

#### Request Body
```json
{
  "title": "Emergency Fund"
}
```

#### Behaviour
- Associates account with authenticated user
- Initializes balance to 0

#### Response (201 Created)
```json
{
  "id": 1,
  "title": "Emergency Fund",
  "balanceCents": 0,
  "createdAt": "2026-01-12"
}
```

---

### 5.2 Get All Personal Accounts

**GET** `/api/v1/personal-accounts`

Returns all personal accounts for the authenticated user.

#### Response
```json
[
  {
    "id": 1,
    "title": "Emergency Fund",
    "balanceCents": 150000
  }
]
```

---

### 5.3 Get Single Personal Account

**GET** `/api/v1/personal-accounts/{id}`

Returns details of a specific personal account.

---

### 5.4 Deposit Funds

**POST** `/api/v1/personal-accounts/{id}/deposit`

Deposits money into a personal account.

#### Request Body
```json
{
  "amountCents": 50000
}
```

#### Behaviour
- Amount must be > 0
- Creates a deposit transaction
- Updates account balance

#### Response (200 OK)
```json
{
  "message": "Deposit successful",
  "newBalanceCents": 200000
}
```

---

### 5.5 Withdraw Funds

**POST** `/api/v1/personal-accounts/{id}/withdraw`

Withdraws money from a personal account.

#### Request Body
```json
{
  "amountCents": 20000
}
```

#### Behaviour
- Fails if account is locked
- Fails if insufficient balance
- Creates a withdrawal transaction
- Updates account balance

#### Error (403 Locked)
```json
{
  "error": "Funds are locked until 2026-03-01"
}
```

---

## 6. Account Locking

### 6.1 Lock Savings

**POST** `/api/v1/personal-accounts/{id}/lock`

Locks withdrawals until a specified date.

#### Request Body
```json
{
  "lockedUntil": "2026-03-01"
}
```

#### Behaviour
- Only one active lock allowed
- Cannot shorten an existing lock
- Lock automatically expires

#### Response (200 OK)
```json
{
  "message": "Account locked successfully"
}
```

---

### 6.2 View Active Lock

**GET** `/api/v1/personal-accounts/{id}/lock`

Returns current lock status.

#### Response
```json
{
  "isActive": true,
  "lockedUntil": "2026-03-01"
}
```

---

## 8. Business Rules Summary

- Withdrawals fail if lock is active
- All balance changes create transactions
- Balances are stored in cents
- Users cannot access other users’ accounts
- Locks auto-expire but remain auditable

---

## 9. Status Codes

| Code | Meaning |
|---|---|
| 200 | Success |
| 201 | Created |
| 400 | Validation error |
| 401 | Unauthorized |
| 403 | Forbidden / Locked |
| 404 | Not found |

---


**StockVault API – Personal Savings Accounts**

