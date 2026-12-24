# Phase 3 — Topic 2: SQL vs NoSQL Databases

## 1. SQL Databases

SQL databases are relational databases that organize data into tables containing rows and columns.

Example:

| ID | Name | Amount |
|---|---|---|
| 1 | Merit Scholarship | 25000 |
| 2 | State Scholarship | 40000 |

SQL databases commonly use predefined schemas to structure data.

Examples:
- PostgreSQL
- MySQL
- Microsoft SQL Server

## 2. NoSQL Databases

NoSQL databases use data models other than the traditional relational table model.

Common types:
- Document databases
- Key-value databases
- Wide-column databases
- Graph databases

Example document:

```json
{
  "id": 1,
  "name": "Merit Scholarship",
  "amount": 25000,
  "eligibility": {
    "minimum_marks": 80,
    "income_limit": 200000
  }
}
```

Examples:
- MongoDB
- Redis
- Apache Cassandra

## 3. SQL vs NoSQL

| Feature | SQL | NoSQL |
|---|---|---|
| Structure | Tables | Documents, key-value, graphs, etc. |
| Schema | Usually predefined | Often flexible |
| Relationships | Strong support for joins | Depends on database model |
| Transactions | Strong relational transaction support | Varies by database |
| Scaling | Vertical and horizontal options | Often designed for distributed scaling |
| Use cases | Structured data and complex relationships | Flexible data models and distributed workloads |

## 4. When to Use SQL

SQL is useful when:
- Data is structured.
- Relationships between records are important.
- Complex queries are needed.
- Transaction consistency is important.

Examples:
- Banking systems
- Scholarship catalogues
- Student records
- Orders and payments

## 5. When to Use NoSQL

NoSQL is useful when:
- Data structures vary significantly.
- Flexible document models are useful.
- Distributed scaling is a major requirement.
- A specialized data model suits the workload.

Examples:
- Document-oriented applications
- Distributed event data
- Caching and sessions
- Flexible product catalogues

## 6. System Design Example

ScholarLens could use PostgreSQL for:
- Scholarship records
- Eligibility rules
- Scholarship providers
- Relationships between scholarships and providers

A document database could be useful if scholarship information arrives in highly variable document formats.

## 7. Key Takeaway

SQL databases commonly use relational tables and predefined schemas.

NoSQL databases support other data models and often offer more flexible structures.

Neither is always better. Database selection depends on data structure, queries, consistency needs, and scaling requirements.