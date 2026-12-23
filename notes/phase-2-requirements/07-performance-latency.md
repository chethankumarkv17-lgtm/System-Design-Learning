# Topic 7: Performance and Latency

## 1. What is Performance?

Performance describes how efficiently and quickly a software system performs its tasks.

Good performance means users can interact with the application smoothly without unnecessary delays.

## 2. What is Latency?

Latency is the time taken for a request to travel through a system and receive a response.

Example: A user clicks Login.

1. Browser sends a login request.
2. Server checks the credentials.
3. Server processes the request.
4. Server sends a response.
5. Browser displays the result.

If the process takes 200 milliseconds, the latency is 200 ms.

Lower latency generally means a faster response.

## 3. Examples of Good Performance

- WhatsApp delivers messages quickly.
- YouTube starts videos without long delays.
- Amazon loads product pages quickly.
- Google displays search results rapidly.

## 4. Causes of High Latency

- Slow database queries
- Poor network connections
- Overloaded servers
- Excessive processing
- Poor system architecture

## 5. Techniques to Reduce Latency

| Technique | Purpose |
|---|---|
| Caching | Stores frequently used data for faster access |
| CDN | Delivers content from servers closer to users |
| Database Indexing | Speeds up database searches |
| Load Balancing | Distributes requests across servers |
| Code Optimization | Reduces unnecessary processing |

## 6. Latency vs Throughput

| Latency | Throughput |
|---|---|
| Time taken for a request | Requests handled per unit of time |
| Measured in ms or seconds | Measured in requests per second |
| Lower is generally better | Higher is generally better |

Example:

A server responds to a request in 100 ms. This is latency.

A server handles 1,000 requests per second. This is throughput.

## 7. Key Takeaway

Performance measures how efficiently a system operates.

Latency measures how long a request takes to receive a response.

System designers aim to reduce latency while maintaining high throughput and reliability.