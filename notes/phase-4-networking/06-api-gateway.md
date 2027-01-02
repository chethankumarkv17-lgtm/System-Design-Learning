
# Phase 4 - Topic 6: API Gateway

## 1. What is an API Gateway?

An API Gateway is a single entry point through which clients access backend services.

It receives client requests and routes them to the appropriate service.

## 2. How It Works

1. Client sends a request.
2. API Gateway receives the request.
3. Gateway applies relevant policies.
4. Gateway routes the request to the correct backend service.
5. Backend service processes the request.
6. Gateway returns the response.

## 3. Main Responsibilities

| Responsibility | Purpose |
|---|---|
| Routing | Sends requests to the correct service |
| Authentication | Checks user identity |
| Rate limiting | Controls excessive requests |
| Load balancing | Distributes requests when configured |
| Caching | Stores selected responses |
| Monitoring | Tracks requests and errors |
| Response aggregation | Combines data from services |

## 4. Why Do We Need an API Gateway?

Without an API Gateway:
- Clients may need multiple service addresses.
- Authentication logic may be repeated.
- Service changes can affect clients.
- Managing API policies becomes harder.

With an API Gateway:
- Single entry point for clients
- Centralized request handling
- Easier routing and policy management
- Backend services can remain hidden from direct public access

## 5. API Gateway vs Reverse Proxy

| API Gateway | Reverse Proxy |
|---|---|
| API-focused entry point | General intermediary for backend servers |
| Can manage authentication and rate limits | Commonly handles routing and forwarding |
| Can aggregate API responses | Usually forwards requests |
| Common in microservices | Common in web infrastructure |

An API Gateway often uses reverse-proxy functionality and adds API-specific features.

## 6. Example Architecture

Client
  |
  v
API Gateway
  |
  |---- Student Service
  |
  |---- Scholarship Service
  |
  |---- Application Service

## 7. Summary

An API Gateway provides a single entry point for clients.

It helps manage routing, authentication, rate limiting, monitoring and other API-related responsibilities.
