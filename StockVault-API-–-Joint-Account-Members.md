This document defines the **API design and behaviour** for managing **joint account memberships and roles** in StockVault. This controller owns **who belongs to a joint account** and **what role they have**.

---

## 1. Scope

This controller is responsible for:
- Adding members to a joint account
- Removing members from a joint account
- Changing member roles (ADMIN / MEMBER)
- Listing members of a joint account

It does **not** handle:
- Joint account creation/deletion
- Invitations (if implemented separately)
- Contributions or payouts

---

## 2. Data Model

### Table: `joint_account_members`

| Field | Type | Notes |
|---|---|---|
| id | int | Primary key |
| joint_account_id | int | FK → joint_accounts.id |
| user_id | int | FK → users.id |
| role | varchar(20) | ADMIN / MEMBER |
| joined_at | datetime | Set when membership is created |

### Constraints
- A user may only appear **once per joint account**
- Every joint account must have **at least one ADMIN**

---

## 3. Roles & Permissions

| Action | Required Role |
|---|---|
| Add member | ADMIN |
| Remove member | ADMIN |
| Change role | ADMIN |
| List members | MEMBER |

> An ADMIN **cannot remove themselves** if they are the last admin.

---

## 4. Authentication

All endpoints require:
```
Authorization: Bearer <jwt-token>
```

The authenticated user must be a **member of the joint account**.

---

## 5. API Endpoints

### 5.1 Add Member

**POST** `/api/v1/joint-accounts/{jointAccountId}/members`

Adds a user to a joint account.

#### Request Body
```json
{
  "userId": 12,
  "role": "MEMBER"
}
```

#### Behaviour
- Only ADMINs can add members
- Prevents duplicate memberships
- Sets `joined_at` to current timestamp

#### Response (201 Created)
```json
{
  "message": "Member added successfully"
}
```

---

### 5.2 Remove Member

**DELETE** `/api/v1/joint-accounts/{jointAccountId}/members/{userId}`

Removes a member from a joint account.

#### Behaviour
- Only ADMINs can remove members
- Cannot remove the last remaining ADMIN

#### Response (200 OK)
```json
{
  "message": "Member removed successfully"
}
```

---

### 5.3 Change Member Role

**PUT** `/api/v1/joint-accounts/{jointAccountId}/members/{userId}/role`

Updates a member’s role.

#### Request Body
```json
{
  "role": "ADMIN"
}
```

#### Behaviour
- Only ADMINs can change roles
- Must leave at least one ADMIN

#### Response (200 OK)
```json
{
  "message": "Member role updated successfully"
}
```

---

### 5.4 List Members

**GET** `/api/v1/joint-accounts/{jointAccountId}/members`

Returns all members of a joint account.

#### Response (200 OK)
```json
[
  {
    "userId": 3,
    "role": "ADMIN",
    "joinedAt": "2026-01-10"
  },
  {
    "userId": 12,
    "role": "MEMBER",
    "joinedAt": "2026-01-11"
  }
]
```

---

## 6. Business Rules Summary

- Membership is unique per user per joint account
- Every joint account must always have an ADMIN
- Only ADMINs manage membership and roles
- Membership changes are auditable

---

## 7. Status Codes

| Code | Meaning |
|---|---|
| 200 | Success |
| 201 | Created |
| 400 | Validation error |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not found |
| 409 | Conflict |

---

**StockVault API – Joint Account Members Controller**

