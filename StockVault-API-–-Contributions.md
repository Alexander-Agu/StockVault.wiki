## Overview

The Contributions module manages member payments toward specific payout slots within a payout cycle. Each contribution is tied to exactly one payout slot, enabling precise tracking of who has paid toward which receiver's payout.

## Data Model

### Table: `contributions`

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique contribution identifier |
| `payout_slot_id` | INT | NOT NULL, FOREIGN KEY → `payout_slots(id)` | The payout slot this contribution is paying toward |
| `user_id` | INT | NOT NULL, FOREIGN KEY → `users(id)` | The member making the contribution |
| `amount_cents` | INT | NOT NULL | Contribution amount in cents |
| `status` | VARCHAR(20) | NOT NULL, DEFAULT 'PENDING' | One of: `PENDING`, `PAID`, `LATE`, `FAILED` |
| `paid_at` | DATETIME | NULL | Timestamp when payment was recorded |
| `created_at` | DATETIME | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Record creation timestamp |
| `updated_at` | DATETIME | NULL, ON UPDATE CURRENT_TIMESTAMP | Last update timestamp |

### Constraints

```sql
-- Unique constraint: One contribution per user per payout slot
UNIQUE KEY uk_contribution_slot_user (payout_slot_id, user_id)

-- Foreign key constraints
FOREIGN KEY (payout_slot_id) REFERENCES payout_slots(id) ON DELETE RESTRICT
FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE RESTRICT

-- Check constraint for valid status
CONSTRAINT chk_contribution_status CHECK (status IN ('PENDING', 'PAID', 'LATE', 'FAILED'))


