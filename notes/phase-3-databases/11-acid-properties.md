# Phase 3 — Topic 11: ACID Properties

## 1. What is ACID?

ACID is a set of properties that help database transactions execute reliably and maintain correct data.

ACID stands for:
- Atomicity
- Consistency
- Isolation
- Durability

## 2. What is a Transaction?

A transaction is a group of database operations treated as one logical unit.

Example: A bank transfer deducts money from one account and deposits it into another.

```sql
BEGIN;

UPDATE Accounts
SET balance = balance - 1000
WHERE account_id = 1;

UPDATE Accounts
SET balance = balance + 1000
WHERE account_id = 2;

COMMIT;
```

## 3. ACID Properties

### Atomicity
All operations succeed together, or the transaction is rolled back.

### Consistency
A successful transaction preserves database rules and constraints.

### Isolation
Concurrent transactions behave according to the database's isolation level, preventing unwanted interference.

### Durability
Committed changes are designed to survive crashes and restarts, subject to the database's durability guarantees.

## 4. Bank Transfer Example

If money is deducted but the deposit fails, the transaction should roll back instead of leaving the transfer half-completed.

## 5. Why ACID Matters

- Reliable financial transactions
- Correct database records
- Safe concurrent operations
- Recovery from failures

## Key Takeaway

ACID properties help databases maintain reliable and correct transactions.

Remember:
- Atomicity = All or nothing
- Consistency = Rules remain valid
- Isolation = Transactions don't interfere improperly
- Durability = Committed changes survive failures
