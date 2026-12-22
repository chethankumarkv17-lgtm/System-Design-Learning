# Phase 2 — Topic 4: Availability

## 1. What is Availability?

Availability is the percentage of time a system is operational and accessible when users need it.

Example:
A scholarship website with 99.9% availability is working nearly all the time, but may still experience downtime.

## 2. Availability Formula

Availability = Uptime / (Uptime + Downtime) × 100

- Uptime: Time the system works.
- Downtime: Time the system is unavailable.

## 3. Availability Levels

| Availability | Approx. Downtime per Year |
|---|---|
| 99% | 3 days 15 hours |
| 99.9% | 8 hours 46 minutes |
| 99.99% | 52 minutes 34 seconds |
| 99.999% | 5 minutes 15 seconds |

These figures assume a 365-day year.

## 4. How to Improve Availability

### Redundancy
Have backup servers or components so another can continue if one fails.

### Load Balancing
Distribute requests across multiple healthy servers.

### Failover
Automatically switch to a backup system when the primary system fails.

### Health Checks
Regularly check whether servers and services are working properly.

## 5. Real-World Example

An online scholarship portal has two application servers behind a load balancer.

If Server A fails:
1. Health checks detect the failure.
2. Traffic is routed to Server B.
3. Users can continue accessing the portal.

This helps improve availability.

## 6. Availability vs Reliability

- Availability: Is the system accessible?
- Reliability: Does the system work correctly and consistently?

A website may be available but still return incorrect scholarship eligibility results.

## Key Takeaways

- Availability measures operational accessibility.
- Uptime and downtime determine availability.
- Redundancy, load balancing, and failover improve availability.
- Availability and reliability are different concepts.

## Quiz

Completed a 5-question quiz on Availability.

Score: 5/5
