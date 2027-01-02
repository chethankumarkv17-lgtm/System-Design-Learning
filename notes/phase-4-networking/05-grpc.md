
# Phase 4 - Topic 5: gRPC

## 1. What is RPC?

RPC stands for Remote Procedure Call.

It allows one application or service to call a function on another computer over a network.

## 2. What is gRPC?

gRPC is a high-performance remote procedure call framework.

It commonly uses:
- HTTP/2 for transport
- Protocol Buffers for serialization
- Strongly defined service contracts

## 3. Protocol Buffers

Protocol Buffers (Protobuf) is a language-neutral format used to serialize structured data.

Example:

```protobuf
message Student {
  int32 student_id = 1;
  string name = 2;
}
```

A `.proto` file defines the structure of messages and services.

## 4. How gRPC Works

1. Client calls a remote method.
2. Request data is serialized using Protobuf.
3. Request travels over HTTP/2.
4. Server executes the method.
5. Server sends the response.
6. Client receives and decodes the response.

## 5. Four Types of gRPC Communication

| Type | Communication |
|---|---|
| Unary RPC | One request → One response |
| Server streaming | One request → Multiple responses |
| Client streaming | Multiple requests → One response |
| Bidirectional streaming | Both sides send multiple messages |

## 6. REST vs gRPC

| Feature | REST | gRPC |
|---|---|---|
| Common transport | HTTP/1.1 or HTTP/2 | HTTP/2 |
| Data format | Often JSON | Usually Protobuf |
| Communication | Request/response commonly | Unary and streaming |
| Browser support | Straightforward | Usually needs gRPC-Web or a proxy |
| Typical use | Web and public APIs | Service-to-service communication |

## 7. Applications

- Microservices communication
- Backend service communication
- Real-time streaming
- Low-latency communication
- Multi-language distributed systems

## 8. Summary

gRPC allows services to communicate by calling remote methods.

It commonly uses HTTP/2 and Protocol Buffers.

Its four communication patterns are unary, server streaming, client streaming and bidirectional streaming.
