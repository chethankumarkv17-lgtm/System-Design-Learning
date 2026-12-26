# Phase 3 — Topic 9: Database Replication

## 1. What is Database Replication?

Database replication is the process of copying data from one database server to one or more other database servers.

It helps distribute traffic, improve availability, and provide redundancy.

## 2. Primary-Replica Architecture

In a common primary-replica setup:

- Primary database handles writes.
- Replicas receive copies of the primary's data.
- Read requests can be distributed across replicas.

## 3. Advantages

- Improves read scalability
- Distributes read traffic
- Provides redundancy
- Can help recover from certain server failures

## 4. Replication Lag

Replication lag is the delay before a replica catches up with the primary.

Example:

A user updates their profile name on the primary database. A replica may temporarily show the old name.

This is called a stale read.

## 5. Synchronous vs Asynchronous Replication

### Synchronous
- Primary waits for replica acknowledgment.
- Can provide stronger consistency.
- May increase write latency.

### Asynchronous
- Primary may respond before replicas catch up.
- Often reduces write latency.
- Can temporarily serve stale data.

## 6. Example

A social media app:

1. A user creates a post.
2. The primary database stores it.
3. Replicas receive the new post.
4. Read requests can be served by replicas.
5. Some users may briefly not see the latest post.

## Key Takeaway

Replication copies data across database servers to improve read scalability and redundancy, but replication lag can cause stale reads.
