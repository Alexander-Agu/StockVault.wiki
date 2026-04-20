This document defines the API design and behaviour for managing member contributions within payout cycles in StockVault. Contributions represent the payments made by members for each payout period.

---

## 1. Scope

This controller is responsible for:

- Recording member contributions
- Tracking payment status per cycle
- Enforcing contribution rules before payouts
- Exposing contribution data for a cycle

It does not handle:

- Payout distribution
- Contribution schedule creation
- Member management

---

## 2. Data Model

### Table: contributions

| Field | Type | Notes |
|---|---|---|
| id | int | Primary key |
| cycle_id | int | FK → payout_cycles.id |
| user_id | int | FK → users.id |
| amount_cents | int | Contribution amount (in cents) |
| status | varchar(20) | PENDING / PAID / LATE |
| paid_at | datetime | Timestamp of payment |
| created_at | datetime | Auto-generated |

---

## 3. Constraints

- Each member must contribute once per payout round (except the receiver)
- A user cannot contribute more than once per cycle round
- Contributions are tied to a specific payout cycle
- Contribution amount is fixed based on the schedule snapshot
- Contributions cannot be modified after payment is recorded

---

## 4. Roles & Permissions

| Action | Required Role |
|---|---|
| Make contribution | MEMBER |
| View contributions | MEMBER |
| Validate contributions | ADMIN |

---

## 5. Authentication

All endpoints require:

`Authorization: Bearer <jwt-token>`

The authenticated user must be a member of the joint account.

---

## 6. API Endpoints

### 6.1 Make Contribution

**POST** `/api/v1/cycles/{cycleId}/contributions`

Records a contribution for the authenticated user.

#### Request Body

```json
{
  "amountCents": 50000
}
```

#### Behaviour

- Only MEMBERS can contribute
- Validates:
  - User is part of the cycle
  - User has not already contributed
  - User is not the current payout receiver
- Sets status to `PAID`
- Records `paid_at` timestamp

#### Response (201 Created)

```json
{
  "message": "Contribution recorded successfully"
}
```

---

### 6.2 Get Contributions for Cycle

**GET** `/api/v1/cycles/{cycleId}/contributions`

Returns all contributions for a specific cycle.

#### Response (200 OK)

```json
[
  {
    "userId": 3,
    "amountCents": 50000,
    "status": "PAID",
    "paidAt": "2026-02-01T10:00:00"
  }
]
```

---

### 6.3 Get My Contribution Status

**GET** `/api/v1/cycles/{cycleId}/contributions/me`

Returns the authenticated user’s contribution status.

---

### 6.4 Validate Contributions (Before Payout)

**POST** `/api/v1/cycles/{cycleId}/contributions/validate`

Checks if all required contributions are complete.

#### Behaviour

- Only ADMINs can trigger validation
- Ensures:
  - All required members (excluding receiver) have paid
- Returns success or failure

#### Response (200 OK)

```json
{
  "isValid": true,
  "message": "All contributions received"
}
```

---

## 7. Business Rules Summary

- All members must contribute except the payout receiver
- Contributions must be completed before payout execution
- Contribution amount is fixed per cycle
- Members cannot skip contributions unless they are receiving payout
- Late or missing contributions block payout

---

## 8. Status Codes

| Code | Meaning |
|---|---|
| 200 | Success |
| 201 | Created |
| 400 | Validation error |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not found |
| 409 | Conflict |