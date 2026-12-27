
# Phase 4 - Topic 2: WebSockets

## 1. What is a WebSocket?

WebSocket is a communication protocol that enables persistent, two-way communication between a client and a server.

It allows both sides to send messages whenever needed without creating a new request for every message.

## 2. How WebSockets Work

1. Client sends an HTTP request to establish a WebSocket connection.
2. Server accepts the WebSocket handshake.
3. The connection remains open.
4. Client and server can exchange messages in both directions.
5. The connection closes when either side terminates it.

## 3. Characteristics

- Persistent connection
- Two-way communication (full duplex)
- Low overhead after connection establishment
- Server can push updates to clients
- Useful for real-time applications

## 4. HTTP vs WebSocket

| Feature | HTTP | WebSocket |
|---|---|---|
| Communication | Request and response | Two-way |
| Connection | Requests are independent, though connections may be reused | Persistent |
| Server push | Requires additional mechanisms | Supported |
| Best for | Normal APIs and web requests | Real-time communication |

## 5. Applications

- Live chat applications
- Online multiplayer games
- Real-time dashboards
- Collaborative editing
- Live notifications

## 6. System Design Challenges

- Managing many persistent connections
- Scaling across multiple servers
- Routing messages to the correct user
- Handling disconnections and reconnections
- Monitoring connection health

## 7. Summary

WebSockets provide persistent, two-way communication.

They are useful when applications need real-time updates without repeated client requests.
