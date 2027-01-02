
# Phase 4 - Topic 7: Reverse Proxy

## 1. What is a Reverse Proxy?

A reverse proxy is a server that sits between clients and backend servers.

It receives client requests and forwards them to the appropriate backend server.

It acts on behalf of backend servers.

## 2. How Does It Work?

1. Client sends a request.
2. Reverse proxy receives the request.
3. It selects an appropriate backend server.
4. Backend server processes the request.
5. Reverse proxy returns the response to the client.

## 3. Main Functions

- **Routing:** Sends requests to appropriate backend servers.
- **Load Balancing:** Distributes traffic across multiple servers.
- **TLS Termination:** Handles HTTPS encryption at the proxy.
- **Caching:** Stores responses for reuse.
- **Compression:** Reduces response size.
- **Security:** Hides internal backend server details.

These features depend on configuration.

## 4. Forward Proxy vs Reverse Proxy

| Forward Proxy | Reverse Proxy |
|---|---|
| Acts on behalf of clients | Acts on behalf of servers |
| Controls outgoing traffic | Handles incoming traffic |
| Hides client identity from destinations | Hides backend server details |

## 5. Reverse Proxy vs API Gateway

| Reverse Proxy | API Gateway |
|---|---|
| General traffic management | API-specific management |
| Routes requests | Routes API requests |
| Can provide load balancing | Can provide authentication and rate limiting |
| Hides backend servers | Can aggregate API responses |

An API Gateway often uses reverse-proxy functionality and adds API-specific features.

## 6. Common Reverse Proxy Tools

- Nginx
- HAProxy
- Envoy
- Caddy

## 7. Why Is It Important?

- Distributes incoming traffic.
- Improves security.
- Hides internal servers.
- Helps manage HTTPS connections.
- Supports scalable backend architecture.

## 8. Real-World Example

Imagine an e-commerce website.

A reverse proxy receives requests and forwards them to different backend services:

- User Service
- Product Service
- Order Service
- Payment Service

The client communicates through the reverse proxy instead of directly accessing internal servers.

## 9. Key Takeaway

A reverse proxy stands in front of backend servers, receives incoming requests, and forwards them to appropriate servers.
