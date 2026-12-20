# Topic 2: Why Do We Need System Design?

## 1. Introduction

System Design helps engineers plan software systems that are scalable, reliable, performant, and available.

It helps us identify problems before implementing the application.

## 2. Problems System Design Solves

### Scalability
The ability of a system to handle increasing workloads and users.

### Performance
How quickly a system processes requests and responds to users.

### Reliability
The ability of a system to continue working correctly, even when failures occur.

### Availability
The degree to which a system remains accessible to users when needed.

## 3. Example

Imagine a college management application used by 100 students.

A single server and database might handle the workload easily.

If 50,000 students start using it, the server may become overloaded and response times may increase.

System Design helps us plan solutions for these problems.

## 4. Improving the System

We can introduce:

- Multiple servers
- Load balancers
- Database optimization
- Caching
- Replication
- Distributed infrastructure

These techniques help systems handle larger workloads and improve performance and availability.

## 5. Load Balancer

A load balancer distributes incoming requests among multiple servers.

Example:

Client → Load Balancer → Server 1 / Server 2 / Server 3

This prevents one server from handling all requests.

## 6. Real-World Example

YouTube serves video content to millions of users.

A scalable architecture uses distributed infrastructure, caching, and content delivery networks to handle large amounts of traffic.

## 7. Key Takeaways

- System Design helps build scalable applications.
- Scalability handles growing workloads.
- Performance focuses on speed.
- Reliability focuses on correct operation.
- Availability focuses on accessibility.
- Load balancing distributes requests across servers.

## Quiz Result

Score: 5/5

Topic Status: Completed

---

Next Topic: Client-Server Architecture
