# Phase 2 — Topic 3: Scalability

## 1. What is Scalability?

Scalability is a system's ability to handle increasing workload by adding resources.

Example:
A scholarship website grows from 100 users to 100,000 users. A scalable system can handle the increased demand without becoming unusably slow or failing.

## 2. Types of Scaling

### Vertical Scaling (Scale Up)

Increase the power of one server.

Examples:
- 4 GB RAM → 32 GB RAM
- 2 CPU cores → 16 CPU cores

Advantages:
- Simple to implement.
- Often requires fewer architecture changes.

Disadvantages:
- Hardware has limits.
- Powerful machines can be expensive.
- One server can remain a single point of failure.

### Horizontal Scaling (Scale Out)

Add more servers to share the workload.

Examples:
- One server → Three servers
- Three servers → Ten servers

A load balancer distributes incoming requests among the servers.

Advantages:
- Can grow by adding more machines.
- Redundancy can improve availability.
- Workload can be distributed.

Disadvantages:
- More complex to manage.
- Servers may need to coordinate.
- Shared sessions and data require additional design.

## 3. Vertical vs Horizontal Scaling

| Feature | Vertical | Horizontal |
|---|---|---|
| Method | Upgrade one machine | Add more machines |
| Also called | Scale Up | Scale Out |
| Complexity | Usually simpler | Usually more complex |
| Hardware limit | Yes | Expand by adding nodes |
| Availability | Single machine can be a risk | Redundancy can improve availability |

## 4. Real-World Example

An online shopping application initially runs on one server.

When traffic increases:
- Vertical Scaling: Upgrade the server's CPU and RAM.
- Horizontal Scaling: Add more application servers and use a load balancer.

## 5. Important System Design Insight

Adding more servers does not automatically make an application scalable.

Consider:
- Database bottlenecks
- Load balancing
- Shared storage
- Session management
- Network capacity

Scalability means handling growth effectively, not simply having more servers.

## Key Takeaways

- Scalability means handling increasing workload.
- Vertical scaling upgrades one machine.
- Horizontal scaling adds more machines.
- Load balancers distribute traffic.
- Bottlenecks must be addressed for effective scaling.

## Quiz

Completed a 5-question quiz on Scalability.

Score: 5/5
