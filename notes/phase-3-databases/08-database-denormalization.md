# Phase 3 — Topic 8: Database Denormalization

## 1. What is Denormalization?

Denormalization is intentionally combining or duplicating data to make certain queries faster or simpler.

It is sometimes used to improve read performance.

## 2. Example

### Normalized Tables

Customers:

| customer_id | name |
|---|---|
| 101 | Ravi |

Orders:

| order_id | customer_id | total |
|---|---|---|
| 5001 | 101 | 2500 |
| 5002 | 101 | 1800 |

To retrieve order details with customer names, we may need a JOIN.

```sql
SELECT Customers.name, Orders.order_id, Orders.total
FROM Customers
JOIN Orders
ON Customers.customer_id = Orders.customer_id;
```

## 3. Denormalized Table

| order_id | customer_id | customer_name | total |
|---|---|---|---|
| 5001 | 101 | Ravi | 2500 |
| 5002 | 101 | Ravi | 1800 |

The customer's name is duplicated in the Orders table.

Some queries can now retrieve order details without joining the Customers table.

## 4. Advantages

- Can reduce joins
- Can improve selected read queries
- Can simplify reports and dashboards
- Can store precomputed values

## 5. Disadvantages

- More duplicated data
- Greater storage usage
- Updates may need to change multiple records
- Data inconsistency becomes a risk

## 6. When to Denormalize?

Consider denormalization when:
- A query is frequently used
- Performance measurements show joins are costly
- Read performance is more important for that workload
- Duplication can be safely maintained

## Key Takeaway

Normalization reduces unnecessary duplication. Denormalization intentionally introduces some duplication to improve selected workloads. Choose based on measured needs.
