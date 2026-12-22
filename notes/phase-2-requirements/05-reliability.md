# Phase 2 — Topic 5: Reliability

## 1. What is Reliability?

Reliability is the ability of a system to perform correctly and consistently over time.

A reliable system:
- Produces correct results.
- Avoids unexpected failures.
- Protects data from loss or corruption.
- Performs its intended functions consistently.

## 2. Real-World Example: Scholarship Application

A reliable application system should:
- Save applications correctly.
- Avoid accidental duplicate applications.
- Preserve submitted information.
- Return the correct application status.

## 3. Availability vs Reliability

| Availability | Reliability |
|---|---|
| Is the system accessible? | Does it work correctly? |
| Focuses on uptime | Focuses on correct operation |
| Website is online | Applications are saved accurately |

A website can be available but unreliable if it frequently produces incorrect results.

## 4. How to Improve Reliability

### Backups
Keep copies of important data to recover from loss or corruption.

### Replication
Maintain multiple copies of data or services to help survive failures.

### Error Handling
Handle failures safely instead of crashing unexpectedly.

### Monitoring
Track system health and detect problems early.

### Testing
Identify defects before they affect users.

### Retry Mechanisms
Retry temporary failures carefully, using limits and delays to avoid making an outage worse.

## 5. Real-World Example: Payment System

A user pays ₹1,000.

A reliable system should:
1. Process the payment correctly.
2. Avoid charging the user twice due to a retry.
3. Record the transaction accurately.
4. Return the correct payment status.

## 6. Fault Tolerance and Reliability

Fault tolerance helps a system continue operating when components fail.

Reliability is the broader goal of consistently performing correctly.

Fault tolerance is one way to improve reliability.

## Key Takeaways

- Reliability means correct and consistent operation.
- Backups help recover data.
- Replication can help survive failures.
- Monitoring and testing improve reliability.
- Fault tolerance contributes to reliability.

## Quiz

Completed a 5-question quiz on Reliability.

Score: 5/5
