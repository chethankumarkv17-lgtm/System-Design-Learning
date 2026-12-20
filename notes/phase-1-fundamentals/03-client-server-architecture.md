# Topic 3: Client-Server Architecture

## 1. Definition

Client-Server Architecture is a software architecture in which a client requests data or services from a server, and the server processes the request and returns a response.

## 2. Client

A client is an application or device that requests services from a server.

Examples:
- Google Chrome
- Firefox
- Instagram Mobile App
- Laptop Browser

## 3. Server

A server receives requests, processes application logic, and sends responses to clients.

Responsibilities:
- Authentication
- Business Logic
- Processing Requests
- Fetching Database Information
- Returning Responses

## 4. Request-Response Flow

1. Client sends a request.
2. Server receives the request.
3. Server processes the request.
4. Server retrieves information from the database if needed.
5. Server sends a response.
6. Client displays the result.

## 5. Real-World Example

Instagram Login:

1. User enters username and password.
2. Client sends login request over HTTPS.
3. Server securely validates credentials.
4. Server returns success or failure.
5. Client displays the result.

Important: Authentication should be handled securely on the server.

## 6. Types of Architecture

### Two-Tier Architecture
Client communicates directly with a server or data layer.

### Three-Tier Architecture
Separates the application into:

- Presentation Layer: User Interface
- Application Layer: Business Logic
- Data Layer: Database

## 7. Key Takeaways

- Client requests services.
- Server processes requests.
- Server returns responses.
- Database stores persistent information.
- Three-tier architecture separates UI, business logic, and data.

## Quiz Result

Score: 3/5

Topic Status: Completed

---

Next Topic: How the Internet Works
