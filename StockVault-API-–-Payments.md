This document defines the **API design and behaviour** for managing **member contribution payments** in StockVault. This controller owns **recording payments**, **tracking payment status**, and **exposing payment history** for users and joint accounts.

---

## 1. Scope

This controller is responsible for:
- Making a contribution payment
- Fetching payment history for a joint account
- Fetching payment history for a user
- Marking payments as LATE or MISSED

It does **not** handle:
- Defining contribution rules (handled by ContributionSchedulesController)
- Payout distribution
- Joint account membership

---

## 2. Data Model

### Table: `payments`

| Field | Type | Notes |
|---|---|---|
| id | int | Primary key |
| user_id | int | FK → users.id |
| joint_account_id | int | FK → joint_accounts.id |
| amount_cents | int | Contribution amount |
| paid_at | datetime | When payment was made |
| status | varchar(20) | PAID / LATE / MISSED |

### Constraints
- Payments are **append-only** (immutable)
- Status transitions are controlled by the system

---

## 3. Roles & Permissions

| Action | Required Role |
|---|---|
| Make payment | MEMBER |
| View joint payment history | MEMBER |
| View user payment history | USER |
| Mark late/missed | SYSTEM / ADMIN |

> Users may only view payments they are authorized to see.

---

## 4. Authentication

All endpoints require:
```
Authorization: Bearer <jwt-token>
```

The authenticated user must be a **member of the joint account**.

---

## 5. API Endpoints

### 5.1 Make a Payment

**POST** `/api/v1/joint-accounts/{jointAccountId}/payments`

Records a contribution payment for the authenticated user.

#### Request Body
```json
{
  "amountCents": 50000
}
```

#### Behaviour
- Validates against active contribution schedule
- Records payment with status `PAID`
- Sets `paid_at` to current timestamp

#### Response (201 Created)
```json
{
  "message": "Payment recorded successfully"
}
```

---

### 5.2 Fetch Joint Account Payment History

**GET** `/api/v1/joint-accounts/{jointAccountId}/payments`

Returns all payments made for a joint account.

---

### 5.3 Fetch User Payment History

**GET** `/api/v1/users/me/payments`

Returns all payments made by the authenticated user across all joint accounts.

---

### 5.4 Mark Payment as Late

**POST** `/api/v1/payments/{paymentId}/mark-late`

Marks a payment as late.

#### Behaviour
- Only ADMIN or system job can mark late
- Status changes from PAID → LATE

---

### 5.5 Mark Payment as Missed

**POST** `/api/v1/payments/{paymentId}/mark-missed`

Marks a payment as missed.

#### Behaviour
- Only ADMIN or system job can mark missed
- Typically triggered by scheduler

---

## 6. Business Rules Summary

- Payments are stored in cents
- Payments are immutable records
- Status reflects compliance with schedule
- Late/missed status impacts payout eligibility

---

**StockVault API – Payments**

