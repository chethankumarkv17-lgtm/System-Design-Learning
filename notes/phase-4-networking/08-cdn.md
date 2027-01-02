
# Phase 4 - Topic 8: CDN (Content Delivery Network)

## 1. What is a CDN?

A Content Delivery Network (CDN) is a geographically distributed network of servers that delivers content to users from locations closer to them.

It helps websites load faster and reduces the load on the origin server.

## 2. Important Terms

- **Origin Server:** Original source of website content.
- **Edge Server:** Server located closer to users.
- **Cache:** Temporarily stored copy of content.
- **Cache Hit:** Requested content is available in the cache.
- **Cache Miss:** Requested content is not available in the cache.

## 3. How Does a CDN Work?

1. User requests website content.
2. CDN directs the request to a suitable edge server.
3. If content is cached, the edge server delivers it.
4. If content is not cached, CDN fetches it from the origin server.
5. Content can be cached for future requests.

## 4. Benefits of CDN

- Faster content delivery.
- Reduced latency.
- Reduced origin server load.
- Better availability.
- Handles large amounts of traffic.

## 5. CDN Providers

- Cloudflare
- Amazon CloudFront
- Akamai
- Google Cloud CDN

## 6. CDN vs Reverse Proxy

| CDN | Reverse Proxy |
|---|---|
| Focuses on global content delivery | Focuses on forwarding requests |
| Uses distributed edge locations | Sits in front of backend servers |
| Caches content near users | Can also cache content |
| Reduces distance to content | Manages backend traffic |

## 7. Real-World Example

Imagine a user in India watching a video hosted on a server in the USA.

A CDN can store a copy of that video on an edge server closer to India.

The user can receive the video from the nearby edge server instead of repeatedly requesting it from the USA.

## 8. Key Takeaway

A CDN improves content delivery speed by storing and serving cached content from geographically distributed edge servers.
