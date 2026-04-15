This document defines the API design and behaviour for managing payout
cycles in StockVault. A payout cycle represents one full rotation where
each member in a joint account receives a payout exactly once.

------------------------------------------------------------------------

## 1. Scope

This controller is responsible for:

-   Creating and starting payout cycles
-   Freezing contribution rules and members for the duration of a cycle
-   Managing payout order (rotation)
-   Tracking cycle progress and completion

It does not handle:

-   Payment processing
-   Member management (handled by members controller)
-   Contribution schedule creation (handled separately)

------------------------------------------------------------------------

## 2. Data Model

### Table: payout_cycles

  Field                    Type          Notes
  ------------------------ ------------- --------------------------------
  id                       int           Primary key
  joint_account_id         int           FK → joint_accounts.id
  schedule_id              int           FK → contribution_schedules.id
  cycle_number             int           Incremental cycle number
  start_date               date          Cycle start date
  end_date                 date          Cycle end date
  status                   varchar(20)   ACTIVE / COMPLETED
  total_members_at_start   int           Locked member count

------------------------------------------------------------------------

### Table: payout_slots

  Field         Type   Notes
  ------------- ------ -----------------------------
  id            int    Primary key
  cycle_id      int    FK → payout_cycles.id
  user_id       int    FK → users.id
  position      int    Order in rotation (1..n)
  payout_date   date   Expected payout date
  is_paid_out   bool   Whether payout is completed

------------------------------------------------------------------------

## 3. Constraints

-   A cycle locks:
    -   Contribution amount
    -   Frequency
    -   Member list
-   Members cannot be added to an active cycle
-   Only one active cycle per joint account
-   Each member must appear exactly once in payout_slots per cycle

------------------------------------------------------------------------

## 4. Roles & Permissions

  Action           Required Role
  ---------------- ---------------
  Start cycle      ADMIN
  View cycle       MEMBER
  Execute payout   ADMIN

------------------------------------------------------------------------

## 5. Authentication

All endpoints require:

Authorization: Bearer `<jwt-token>`{=html}

The authenticated user must be a member of the joint account.

------------------------------------------------------------------------

## 6. API Endpoints

### 6.1 Start Payout Cycle

POST /api/v1/joint-accounts/{jointAccountId}/cycles

Creates and starts a new payout cycle.

#### Behaviour

-   Only ADMINs can start a cycle
-   Fails if an active cycle already exists
-   Captures current members
-   Generates payout slots

#### Response (201 Created)

{ "id": 1, "cycleNumber": 1, "status": "ACTIVE", "totalMembers": 4 }

------------------------------------------------------------------------

### 6.2 Get Cycle Details

GET /api/v1/cycles/{id}

Returns details of a payout cycle including slots.

------------------------------------------------------------------------

### 6.3 List Cycles for Joint Account

GET /api/v1/joint-accounts/{jointAccountId}/cycles

Returns all cycles for a joint account.

------------------------------------------------------------------------

### 6.4 Get Rotation Schedule

GET /api/v1/cycles/{id}/schedule

Returns payout order.

#### Response (200 OK)

\[ { "position": 1, "userId": 3, "isPaidOut": false }, { "position": 2,
"userId": 5, "isPaidOut": false }\]

------------------------------------------------------------------------

### 6.5 Execute Payout

POST /api/v1/cycles/{id}/payouts/execute

Executes payout for the current slot.

#### Behaviour

-   Validates all required contributions are paid
-   Marks slot as paid
-   Moves to next position
-   Completes cycle when last member is paid

------------------------------------------------------------------------

## 7. Business Rules Summary

-   A payout cycle represents one full rotation
-   Each member receives payout exactly once per cycle
-   Contribution rules are immutable during a cycle
-   New members join only in future cycles
-   Cycle must complete before a new one starts

------------------------------------------------------------------------

## 8. Status Codes

  Code   Meaning
  ------ ------------------
  200    Success
  201    Created
  400    Validation error
  401    Unauthorized
  403    Forbidden
  404    Not found
  409    Conflict
