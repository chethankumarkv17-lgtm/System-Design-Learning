# Phase 3 — Topic 7: Database Normalization

## 1. What is Normalization?

Database normalization is the process of organizing tables to reduce unnecessary duplication and prevent data inconsistencies.

## 2. Why Normalize?

Normalization helps prevent:

- **Update Anomaly:** Repeated information must be changed in multiple rows.
- **Insertion Anomaly:** Information cannot be inserted without unrelated data.
- **Deletion Anomaly:** Deleting a record accidentally removes other useful information.

## 3. Example Before Normalization

| Student ID | Student Name | Course | Instructor |
|---|---|---|---|
| 101 | Ravi | Java | Kumar |
| 102 | Priya | Python | Sharma |
| 103 | Ravi | Java | Kumar |

Course information is repeated.

## 4. After Normalization

### Students

| Student ID | Student Name |
|---|---|
| 101 | Ravi |
| 102 | Priya |
| 103 | Ravi |

### Courses

| Course ID | Course | Instructor |
|---|---|---|
| 1 | Java | Kumar |
| 2 | Python | Sharma |

### Enrollments

| Student ID | Course ID |
|---|---|
| 101 | 1 |
| 102 | 2 |
| 103 | 1 |

The tables are connected using keys.

## 5. Normal Forms

- **1NF:** Each cell contains one value; no repeating groups.
- **2NF:** In 1NF, and every non-key attribute depends on the whole candidate key.
- **3NF:** In 2NF, and non-key attributes don't depend transitively on a key.

## 6. Normalization Trade-off

Advantages:
- Reduces duplication
- Improves consistency
- Makes data easier to maintain

Disadvantage:
- Queries may require more joins

Denormalization is sometimes used to improve read performance.

## Key Takeaway

Normalization organizes database tables to reduce duplication and maintain data integrity.
