# Topic 5: IP Address and DNS

## 1. What is an IP Address?
An IP address is used to identify a device or network interface and help route data across a network.

Example IPv4: `192.168.1.10`

## 2. IP Address Versions
- **IPv4:** 32-bit address, such as `192.168.1.10`
- **IPv6:** 128-bit address, such as `2001:db8::1`

## 3. Public and Private IP
- **Private IP:** Used inside local networks.
- **Public IP:** Used for communication over the Internet.

## 4. What is DNS?
DNS stands for Domain Name System.

It translates domain names into IP addresses.

Example:
`youtube.com` → DNS lookup → IP address

## 5. How DNS Works
1. User enters a domain name in the browser.
2. Browser checks whether it already knows the IP address.
3. If needed, a DNS lookup is performed.
4. DNS returns an IP address.
5. Browser connects to the server.
6. Server responds with requested content.

## 6. System Design Connection
DNS can direct users toward different servers or locations, helping large applications distribute traffic and improve response times.

## Key Takeaways
- IP addresses help identify network interfaces and route data.
- IPv4 uses 32 bits; IPv6 uses 128 bits.
- DNS translates domain names into IP addresses.
- DNS can help large systems direct users to appropriate servers.

## Quiz
Completed a 5-question quiz on IP addresses and DNS.
