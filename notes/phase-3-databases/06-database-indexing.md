# Phase 3 — Topic 6: Database Indexing

## 1. What is Database Indexing?

A database index is a data structure that helps the database find records faster without scanning every row.

It works like a book index or a library catalog.

## 2. Without an Index

```sql
SELECT * FROM Students
WHERE name = 'Ravi';
```

Without a suitable index, the database may need to scan many or all rows to find Ravi.

This is called a Full Table Scan.

## 3. Creating an Index

```sql
CREATE INDEX idx_students_name
ON Students(name);
```

This creates an index on the name column.

The database can use this index to locate matching records more efficiently.

## 4. Advantages

- Faster searches and lookups
- Can improve filtering
- Can help sorting and joins

## 5. Disadvantages

- Requires additional storage
- Inserts can become slower
- Updates and deletes may require index maintenance

## 6. Important Concept

Indexes do not guarantee that every query becomes faster.

The database optimizer decides whether using an index is worthwhile.

## Key Takeaway

Database indexing improves data retrieval speed by helping the database locate records efficiently, but it introduces storage and write-operation costs.
