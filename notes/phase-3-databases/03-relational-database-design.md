# Phase 3 — Topic 3: Relational Database Design

## 1. What is a Relational Database?

A relational database stores data in tables and connects those tables using relationships.

Example: A college database stores students, courses, and enrollments in separate tables.

## 2. Tables, Rows, and Columns

| Term | Meaning |
|---|---|
| Table | Collection of related data |
| Row | One individual record |
| Column | One type of information |
| Primary Key | Unique identifier for a row |
| Foreign Key | Key that references another table |

Example Students table:

| Student_ID | Name | Age |
|---|---|---|
| 101 | Ravi | 20 |
| 102 | Priya | 21 |

## 3. Why Separate Tables?

Storing all information in one large table can cause:
- Repeated data
- Difficult updates
- Inconsistent records
- Unnecessary storage

Separating data into related tables helps organize information and reduce duplication.

## 4. Example Relational Design

### Students

| Student_ID | Name |
|---|---|
| 101 | Ravi |
| 102 | Priya |

### Courses

| Course_ID | Course_Name |
|---|---|
| 1 | Computer Science |
| 2 | Mathematics |

### Enrollments

| Student_ID | Course_ID |
|---|---|
| 101 | 1 |
| 101 | 2 |
| 102 | 1 |

The Enrollments table connects students to courses.

## 5. Types of Relationships

### One-to-One
One record relates to one record.

Example: One person has one passport record.

### One-to-Many
One record relates to multiple records.

Example: One department has many students.

### Many-to-Many
Multiple records relate to multiple records.

Example: Many students enroll in many courses.

Many-to-many relationships are commonly implemented using a junction table, such as Enrollments.

## 6. Primary Key vs Foreign Key

### Primary Key (PK)
Uniquely identifies a row in its own table.

### Foreign Key (FK)
References a key in another table to connect records and enforce referential integrity.

Example:

Students:
- Student_ID 101 = Ravi
- Student_ID 102 = Priya

Enrollments:
- Student_ID 101 references Ravi
- Student_ID 102 references Priya

## 7. Why Relational Design Matters

- Reduces unnecessary duplication
- Organizes data
- Supports complex queries
- Helps maintain data integrity
- Makes applications easier to maintain

## 8. Key Takeaway

A relational database organizes data into tables and connects them through relationships.

Primary keys identify records, while foreign keys connect related records.