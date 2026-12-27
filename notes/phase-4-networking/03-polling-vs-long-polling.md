
# Phase 4 - Topic 3: Polling vs Long Polling

## 1. What is Polling?

Polling is a technique where a client repeatedly sends requests to a server to check whether new data is available.

### Working
1. Client sends a request.
2. Server responds immediately.
3. Client waits for a fixed interval.
4. Client sends another request.

### Advantages
- Easy to implement
- Uses normal HTTP
- Simple server-side logic

### Disadvantages
- Many unnecessary requests
- Updates may be delayed
- Can waste bandwidth and server resources

## 2. What is Long Polling?

Long polling is a technique where the client sends a request and the server holds it until new data becomes available or a timeout occurs.

### Working
1. Client sends a request.
2. Server waits for new data.
3. Server responds when data arrives or timeout occurs.
4. Client immediately sends another request.

### Advantages
- Fewer unnecessary responses
- Updates can arrive quickly
- Works over standard HTTP

### Disadvantages
- Requests remain open for a long time
- Server must manage many waiting requests
- Timeout and reconnection handling adds complexity

## 3. Polling vs Long Polling

| Feature | Polling | Long Polling |
|---|---|---|
| Request behavior | Repeated at intervals | Repeated after response |
| Server response | Usually immediate | Waits for data or timeout |
| Empty responses | Frequent | Reduced |
| Update latency | Depends on interval | Usually lower |
| Complexity | Simple | More complex |

## 4. Applications

Polling:
- Periodic dashboards
- Checking job status
- Simple notification checks

Long Polling:
- Older chat systems
- Notification delivery
- Near-real-time updates over HTTP

## 5. System Design Comparison

| Technique | Best Use |
|---|---|
| Polling | Simple periodic updates |
| Long Polling | Near-real-time HTTP updates |
| WebSockets | Persistent two-way communication |

## 6. Summary

Polling repeatedly asks the server for updates at intervals.

Long polling holds the request until data is available or a timeout occurs.

Both can provide updates, but they have different resource and latency trade-offs.
