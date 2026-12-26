# Phase 3 — Topic 10: Database Sharding

## 1. What is Database Sharding?

Database sharding is splitting a large database into smaller parts called shards and distributing them across multiple database servers.

Each shard stores and manages a portion of the data.

## 2. Why Sharding?

When an application grows, a single database server may struggle with:

- Large amounts of data
- High read and write traffic
- Storage limitations
- Heavy query workload

Sharding helps distribute storage and workload across servers.

## 3. Sharding Strategies

### Range-Based Sharding

Data is split according to ranges.

Example:
- IDs 1–1000 → Shard 1
- IDs 1001–2000 → Shard 2
- IDs 2001–3000 → Shard 3

Risk: Some shards may receive more traffic than others.

### Hash-Based Sharding

A hash function determines which shard stores the record.

Example:

```text
hash(user_id) % 3
```

This can help distribute records more evenly.

### Geographic Sharding

Data is stored based on geographical location.

Example:
- India users → India shard
- Europe users → Europe shard
- US users → US shard

This can reduce regional latency, but adds complexity.

## 4. Sharding vs Replication

| Sharding | Replication |
|---|---|
| Splits data into parts | Copies data |
| Each shard stores a portion | Each replica stores a copy |
| Helps scale storage and workload | Helps scale reads and redundancy |
| Requires shard routing | Requires replication coordination |

## 5. Sharding Challenges

- Choosing the right shard key
- Uneven traffic distribution
- Hotspots
- Cross-shard queries
- Data migration when adding shards
- Maintaining consistency across shards

## 6. Important Principle

Sharding is not necessary for every application.

Start with a simple database architecture and introduce sharding when scale justifies the added complexity.

## Key Takeaway

Sharding distributes portions of a large database across servers to improve scalability, while introducing routing and consistency challenges.
