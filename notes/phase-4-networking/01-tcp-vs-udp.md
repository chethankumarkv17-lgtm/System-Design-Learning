
# Phase 4 - Topic 1: TCP vs UDP

## 1. What is a Protocol?

A protocol is a set of rules that defines how devices communicate over a network.

TCP and UDP are transport-layer protocols.

## 2. TCP (Transmission Control Protocol)

TCP provides reliable and ordered data delivery.

### Characteristics
- Connection-oriented
- Reliable delivery
- Preserves data order
- Retransmits lost data
- Has more communication overhead

### Working
1. Establishes a connection.
2. Divides data into segments.
3. Transmits the data.
4. Detects missing data and retransmits when needed.
5. Delivers data in the correct order.

### Applications
- Web communication using HTTP/HTTPS over TCP
- Email
- File transfers
- Database connections

## 3. UDP (User Datagram Protocol)

UDP sends data without a TCP-style connection or guaranteed delivery.

### Characteristics
- Connectionless
- No guaranteed delivery
- No guaranteed ordering
- Low protocol overhead
- Useful for low-latency communication

### Applications
- Online gaming
- Real-time voice and video
- DNS queries
- Real-time data transmission

## 4. TCP vs UDP

| Feature | TCP | UDP |
|---|---|---|
| Reliability | Reliable | Not guaranteed |
| Ordering | Ordered | Not guaranteed |
| Connection | Connection-oriented | Connectionless |
| Overhead | More | Less |
| Use case | Reliable delivery | Low-latency communication |

## 5. System Design Example

For a chat application, TCP is a natural choice when message delivery and ordering are important.

For live voice communication or online gaming, UDP may be preferred because receiving fresh data quickly can matter more than retransmitting old data.

## 6. Important Note

UDP does not guarantee delivery, but applications can implement their own reliability mechanisms.

HTTP/3 uses QUIC over UDP while providing reliable streams.

## 7. Summary

TCP prioritizes reliable and ordered delivery.

UDP prioritizes low overhead and low latency.

The choice depends on the application's requirements.
