This document defines the **API design and behaviour** for **transactions and balance calculation** in StockVault. This controller is the **single source of truth for money movement** and **current balances** across personal and joint accounts.

---

## 1. Scope

This controller is responsible for:
- Recording all monetary transactions
- Exposing transaction history
- Deriving current balances for accounts
- Acting as the audit trail for all money movement

It does **not**:
- Decide contribution rules
- Decide payout order
- Mutate balances directly without a transaction

---

## 2. Core Principle (IMPORTANT)

> **Balances are derived from transactions.**

- The `transactions` table is the **ledger**
- Account balances are calculated as the **sum of transactions**
- No balance may change without a corresponding transaction

This applies to **both personal and joint accounts**.

---

## 3. Data Model

### Table: `transactions`

| Field | Type | Notes |
|---|---|---|
| id | int | Primary key |
| user_id | int | Actor (who caused the transaction) |
| account_type | varchar(20) | PERSONAL / JOINT |
| account_id | int | personal_accounts.id or joint_accounts.id |
| amount_cents | int | Signed value (+ / -) |
| transaction_type | varchar(20) | DEPOSIT / WITHDRAWAL / CONTRIBUTION / PAYOUT |
| created_at | datetime | Auto-generated |

### Amount Sign Rules

| Transaction Type | amount_cents |
|---|---|
| DEPOSIT | + |
| CONTRIBUTION | + |
| PAYOUT | - |
| WITHDRAWAL | - |

---

## 4. Authentication

All endpoints require:
```
Authorization: Bearer <jwt-token>
```

Users may only view transactions for accounts they are authorized to access.

---

## 5. API Endpoints

### 5.1 Record Transaction (Internal)

**POST** `/api/v1/transactions`

> ⚠️ Internal-use only (called by other services)

#### Request Body
```json
{
  "userId": 3,
  "accountType": "JOINT",
  "accountId": 5,
  "amountCents": 50000,
  "transactionType": "CONTRIBUTION"
}
```

#### Behaviour
- Validates account ownership
- Writes immutable transaction record
- No balance mutation without this call

---

### 5.2 Get Account Transactions

**GET** `/api/v1/transactions`

Query parameters:
```
?accountType=JOINT&accountId=5
```

Returns all transactions for an account.

---

### 5.3 Get User Transactions

**GET** `/api/v1/users/me/transactions`

Returns all transactions initiated by the authenticated user.

---

### 5.4 Get Current Account Balance

**GET** `/api/v1/accounts/{accountType}/{accountId}/balance`

Returns the **current balance**, derived from transactions.

#### Behaviour
- Sums all `amount_cents` for the account
- Returns a single authoritative balance

#### Response (200 OK)
```json
{
  "accountType": "JOINT",
  "accountId": 5,
  "balanceCents": 250000
}
```

---

## 6. Balance Calculation Logic

### Formula
```text
balance = SUM(amount_cents)
```

### Example (Joint Account)

| Transaction | Amount |
|---|---|
| Contribution | +50000 |
| Contribution | +50000 |
| Payout | -30000 |

Balance = **70000 cents**

---

## 7. Business Rules Summary

- Transactions are immutable and append-only
- Every monetary action creates exactly one transaction
- Balances are always derived from transactions
- Transactions act as the audit trail

---

## 9. Performance Notes (IMPORTANT)

- Balances may be cached for performance
- Cached balances must always be reconcilable with transactions
- Periodic reconciliation jobs are recommended

---

**StockVault API – Transactions & Balances**

