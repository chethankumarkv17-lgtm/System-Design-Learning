# Topic 8: Throughput

## 1. What is Throughput?

Throughput is the number of requests or tasks a system can process within a given amount of time.

It measures the processing capacity of a system.

Example:

A server processes 1,000 requests every second.

Its throughput is:

**1,000 requests/second (RPS)**

## 2. Real-World Example

Imagine a restaurant:

- 10 customers served per minute = Low throughput
- 100 customers served per minute = High throughput

A software server works similarly.

If YouTube handles 10,000 video requests every second, its throughput is 10,000 requests per second.

## 3. Latency vs Throughput

| Latency | Throughput |
|---|---|
| Time taken for one request | Requests processed per unit of time |
| Measured in milliseconds or seconds | Measured in requests per second |
| Measures response speed | Measures processing capacity |

A system can have high throughput but still have high latency if requests wait in long queues.

## 4. How to Increase Throughput

| Technique | Purpose |
|---|---|
| Horizontal Scaling | Adds more servers |
| Load Balancing | Distributes requests across servers |
| Caching | Avoids repeated expensive processing |
| Database Optimization | Improves query handling |
| Asynchronous Processing | Allows tasks to run without blocking other work |
| Message Queues | Buffer work during traffic spikes |

## 5. System Design Example

A scholarship website handles 100 searches per second.

During application season, traffic increases to 5,000 searches per second.

The system may need:
- More servers
- Load balancing
- Caching
- Optimized database queries

The goal is to process more requests without becoming overloaded.

## 6. Key Takeaway

Throughput measures how much work a system can process in a given time.

Higher throughput means greater processing capacity, provided the system maintains acceptable latency and reliability.