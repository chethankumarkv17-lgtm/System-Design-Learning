# Topic 9: Fault Tolerance

## 1. What is Fault Tolerance?

Fault Tolerance is the ability of a system to continue working even when one or more of its components fail.

A fault-tolerant system is designed to handle failures without completely stopping the service.

## 2. Real-World Example

Imagine an online shopping website running on three servers.

If one server fails, the other two servers can continue serving customers.

The website remains operational instead of shutting down completely.

## 3. Important Concepts

| Concept | Meaning |
|---|---|
| Fault | Something goes wrong, such as a server crash |
| Redundancy | Keeping extra components or copies |
| Failover | Switching to a healthy backup |
| Recovery | Restoring a failed component or service |
| Replication | Maintaining copies of data or services across systems |

## 4. How Fault Tolerance Works

1. A user sends a request.
2. A load balancer distributes the request.
3. One server fails.
4. The system detects the failure.
5. Requests are redirected to healthy servers.
6. The service continues operating.

## 5. Techniques to Achieve Fault Tolerance

### Redundancy
Keep additional servers or components available as backups.

### Failover
Switch traffic or operations to a healthy backup when a component fails.

### Replication
Maintain copies of important data across multiple systems.

### Retries
Retry temporary failures carefully.

### Graceful Degradation
Keep essential features working while disabling less important features during failures.

## 6. Fault Tolerance vs Reliability vs Availability

| Term | Meaning |
|---|---|
| Fault Tolerance | System keeps working despite component failures |
| Reliability | System performs correctly over time |
| Availability | System is operational and accessible when needed |

## 7. Key Takeaway

Fault Tolerance does not mean components never fail.

It means the system is designed to handle failures without completely stopping.

A fault-tolerant system uses redundancy, failover, replication, and recovery mechanisms to maintain service.