# Phase 3 — Topic 4: Database Schema

## 1. What is a Database Schema?

A database schema is the blueprint or structure of a database.

It defines:
- Tables
- Columns
- Data types
- Relationships
- Keys
- Constraints

## 2. Schema vs Data

**Schema:** Defines the structure of a database.

**Data:** The actual records stored inside the database.

Example:

| id | scholarship_name | amount |
|---|---|---|
| 1 | Merit Scholarship | 25000 |
| 2 | Need-Based Grant | 15000 |

The column names and their rules are part of the schema. The scholarship records are data.

## 3. SQL Schema Example

```sql
CREATE TABLE Scholarships (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    amount NUMERIC,
    deadline DATE
);
```

- CREATE TABLE: Creates a table.
- INTEGER: Stores whole numbers.
- PRIMARY KEY: Uniquely identifies each row.
- TEXT: Stores text.
- NOT NULL: Value cannot be missing.
- NUMERIC: Stores numeric values.
- DATE: Stores date values.

## 4. Database Constraints

| Constraint | Purpose |
|---|---|
| PRIMARY KEY | Uniquely identifies each row |
| FOREIGN KEY | Connects tables |
| NOT NULL | Prevents missing values |
| UNIQUE | Prevents duplicate values |
| CHECK | Enforces a condition |
| DEFAULT | Sets a default value |

Example:

```sql
amount NUMERIC CHECK (amount > 0)
```

This prevents zero or negative scholarship amounts.

## 5. Why Schema Matters

- Organizes data
- Prevents invalid records
- Maintains relationships
- Makes queries easier
- Improves maintainability

## Key Takeaway

A database schema is the blueprint that defines how data is organized and what rules the data must follow.
