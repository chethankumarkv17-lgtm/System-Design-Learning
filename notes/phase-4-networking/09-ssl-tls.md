
# Phase 4 - Topic 9: SSL/TLS

## 1. What is SSL?

SSL stands for Secure Sockets Layer.

It is an older protocol designed to secure communication over a network.

SSL is outdated and deprecated.

## 2. What is TLS?

TLS stands for Transport Layer Security.

It is the modern and more secure successor to SSL.

Modern HTTPS uses TLS.

## 3. What Does TLS Provide?

TLS provides three important security properties:

1. **Encryption:** Prevents outsiders from reading transmitted data.
2. **Authentication:** Helps verify the server's identity.
3. **Integrity:** Helps detect data modification during transmission.

## 4. What is HTTPS?

HTTPS = HTTP + TLS protection.

HTTPS protects communication between a browser and a web server.

Default ports:

- HTTP: 80
- HTTPS: 443

## 5. What is a TLS Handshake?

A TLS handshake establishes a secure connection between a client and server.

Simplified steps:

1. Client Hello: Browser proposes supported TLS options.
2. Server Hello: Server selects connection parameters.
3. Certificate: Server provides its digital certificate.
4. Key Establishment: Both sides establish shared secret material.
5. Secure Communication: Encrypted application data is exchanged.

## 6. What is a Digital Certificate?

A digital certificate is an electronic document that helps verify a website's identity.

It contains information such as:

- Domain name.
- Public key.
- Certificate issuer.
- Validity period.
- Digital signature.

Certificates are generally issued by trusted Certificate Authorities (CAs).

Examples:

- Let's Encrypt
- DigiCert
- GlobalSign

## 7. Public Key vs Private Key

| Public Key | Private Key |
|---|---|
| Can be shared publicly | Must remain secret |
| Included in the certificate | Kept securely by its owner |
| Used in cryptographic operations | Used in cryptographic operations |

Modern TLS uses public-key cryptography for authentication and key establishment, then symmetric encryption for application data.

## 8. HTTP vs HTTPS

| HTTP | HTTPS |
|---|---|
| No TLS protection | Uses TLS protection |
| Data is not encrypted by HTTP itself | Data is encrypted in transit |
| Port 80 by default | Port 443 by default |

## 9. Why is TLS Important?

- Protects login credentials.
- Protects personal information in transit.
- Helps prevent data tampering.
- Verifies server identity.
- Secures online transactions.

## 10. Key Takeaway

TLS provides encryption, authentication and integrity.

HTTPS uses TLS to protect communication between clients and servers.
