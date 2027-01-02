
# Phase 4 - Topic 10: DNS Resolution

## 1. What is DNS?

DNS stands for Domain Name System.

It translates human-readable domain names into IP addresses.

Example:

google.com -> IP address

## 2. Why Do We Need DNS?

Humans can easily remember domain names instead of numerical IP addresses.

DNS helps browsers locate the servers associated with domain names.

## 3. DNS Components

1. **DNS Resolver:** Receives client queries and finds answers.
2. **Root DNS Server:** Directs queries towards appropriate TLD servers.
3. **TLD Server:** Handles domains such as .com, .org and .in.
4. **Authoritative DNS Server:** Provides the requested DNS records.

## 4. How DNS Resolution Works

1. User enters a domain name.
2. Browser checks its DNS cache.
3. Browser asks a DNS resolver if necessary.
4. Resolver checks its cache.
5. If needed, resolver queries the DNS hierarchy.
6. Authoritative DNS server provides the requested record.
7. Resolver returns the answer to the client.
8. Browser connects to the destination IP address.

## 5. DNS Records

| Record | Purpose |
|---|---|
| A | Maps domain to IPv4 address |
| AAAA | Maps domain to IPv6 address |
| CNAME | Creates an alias for another domain |
| MX | Specifies mail servers |
| NS | Identifies authoritative name servers |
| TXT | Stores text information |

## 6. DNS Caching

DNS caching temporarily stores DNS answers.

Benefits:
- Faster resolution.
- Fewer DNS queries.
- Reduced network traffic.

TTL (Time To Live) determines how long a DNS record can be cached.

## 7. Recursive vs Iterative Queries

| Recursive Query | Iterative Query |
|---|---|
| Resolver is expected to return a final answer or error | Server returns an answer or referral |
| Client relies on resolver to find the answer | Resolver follows referrals |

## 8. Why DNS Is Important

- Domain name resolution.
- Traffic distribution.
- Directing users towards server endpoints.
- Supporting failover configurations.
- Helping build scalable applications.

## 9. Key Takeaway

DNS translates domain names into IP addresses and helps clients locate servers on the internet.
