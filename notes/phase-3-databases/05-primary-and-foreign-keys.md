# Phase 3 — Topic 5: Primary Keys and Foreign Keys

## 1. Primary Key (PK)

A Primary Key uniquely identifies each row in a database table.

Example:

| student_id | name | branch |
|---|---|---|
| 101 | Ravi | CSE |
| 102 | Ravi | ECE |
| 103 | Priya | CSE |

Here, student_id is the Primary Key.

### Rules
- Must be unique.
- Cannot be NULL.
- Each table has one Primary Key constraint.
- It can consist of one or multiple columns.

```sql
CREATE TABLE Students (
    student_id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    branch TEXT
);
```

## 2. Foreign Key (FK)

A Foreign Key connects records between tables.

Example:

Students table:

| student_id | name |
|---|---|
| 101 | Ravi |
| 102 | Priya |

Enrollments table:

| enrollment_id | student_id | course |
|---|---|---|
| 1 | 101 | Java |
| 2 | 102 | Python |
| 3 | 101 | SQL |

Enrollments.student_id is a Foreign Key referencing Students.student_id.

```sql
CREATE TABLE Enrollments (
    enrollment_id INTEGER PRIMARY KEY,
    student_id INTEGER REFERENCES Students(student_id),
    course TEXT NOT NULL
);
```

## 3. Primary Key vs Foreign Key

| Primary Key | Foreign Key |
|---|---|
| Identifies a row uniquely | Connects tables |
| Must be unique | May repeat |
| Cannot be NULL | May be NULL if allowed |
| One PK constraint per table | Multiple FKs allowed |

## 4. Why Keys Matter

- Prevent duplicate identities.
- Maintain relationships between tables.
- Preserve data integrity.
- Make database queries reliable.

## Key Takeaway

A Primary Key identifies a record. A Foreign Key links a record to another table.
