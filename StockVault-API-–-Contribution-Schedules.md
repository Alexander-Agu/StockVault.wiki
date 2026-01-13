This document defines the **API design and behaviour** for managing **contribution schedules** in StockVault. This controller owns the **rules that govern how much members contribute and how often** for a joint account.

---

## 1. Scope

This controller is responsible for:
- Setting contribution amounts
- Defining contribution frequency
- Activating and deactivating schedules
- Exposing schedule details for a joint account

It does **not** handle:
- Collecting payments
- Tracking individual member compliance
- Payout logic

---

## 2. Data Model

### Table: `contribution_schedules`

| Field | Type | Notes |
|---|---|---|
| id | int | Primary key |
| joint_account_id | int | FK → joint_accounts.id |
| amount_cents | int | Contribution amount (in cents) |
| frequency | varchar(20) | WEEKLY / MONTHLY |
| start_date | date | Schedule start date |
| is_active | bool | Only one active schedule allowed |

### Constraints
- Only **one active schedule** per joint account
- Schedules are **immutable once active** (recommended)

---

## 3. Roles & Permissions

| Action | Required Role |
|---|---|
| Create schedule | ADMIN |
| Activate / deactivate | ADMIN |
| View schedule | MEMBER |

---

## 4. Authentication

All endpoints require:
```
Authorization: Bearer <jwt-token>
```

The authenticated user must be a **member** of the joint account.

---

## 5. API Endpoints

### 5.1 Create Contribution Schedule

**POST** `/api/v1/joint-accounts/{jointAccountId}/contribution-schedules`

Creates a new contribution schedule.

#### Request Body
```json
{
  "amountCents": 50000,
  "frequency": "MONTHLY",
  "startDate": "2026-02-01"
}
```

#### Behaviour
- Only ADMINs can create schedules
- Newly created schedules start as inactive
- Prevents creation if an active schedule exists

#### Response (201 Created)
```json
{
  "id": 1,
  "amountCents": 50000,
  "frequency": "MONTHLY",
  "startDate": "2026-02-01",
  "isActive": false
}
```

---

### 5.2 Activate Contribution Schedule

**POST** `/api/v1/contribution-schedules/{id}/activate`

Activates a contribution schedule.

#### Behaviour
- Only ADMINs can activate
- Deactivates any existing active schedule
- Schedule becomes immutable once active

#### Response (200 OK)
```json
{
  "message": "Contribution schedule activated"
}
```

---

### 5.3 Deactivate Contribution Schedule

**POST** `/api/v1/contribution-schedules/{id}/deactivate`

Deactivates an active contribution schedule.

#### Behaviour
- Only ADMINs can deactivate
- Does not delete the schedule

#### Response (200 OK)
```json
{
  "message": "Contribution schedule deactivated"
}
```

---

### 5.4 Change Contribution Frequency

**PUT** `/api/v1/contribution-schedules/{id}/frequency`

Updates the frequency of an inactive schedule.

#### Request Body
```json
{
  "frequency": "WEEKLY"
}
```

#### Behaviour
- Only ADMINs can update
- Cannot modify an active schedule

---

### 5.5 Get Active Schedule for Joint Account

**GET** `/api/v1/joint-accounts/{jointAccountId}/contribution-schedules/active`

Returns the active contribution schedule for a joint account.

---

## 6. Business Rules Summary

- Contribution amounts are stored in cents
- Only one schedule can be active at a time
- Active schedules cannot be modified
- Admins control the contribution rules

---

**StockVault API – Contribution Schedules**

