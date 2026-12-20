# Topic 7: Request and Response

## 1. What is a Request?
A request is a message sent by a client to a server asking it to perform an action or provide information.

## 2. What is a Response?
A response is the message a server sends back after processing a request. It may contain data, a status code, or error details.

## 3. HTTP Request Structure
An HTTP request can contain:
- Method
- URL or path
- Headers
- Optional body

## 4. Common HTTP Methods
- GET: Retrieve data
- POST: Submit data or create a resource
- PUT: Replace a resource
- PATCH: Update part of a resource
- DELETE: Delete a resource

## 5. HTTP Response Structure
An HTTP response can contain:
- Status code
- Headers
- Optional body

## 6. Common Status Codes
- 200: OK
- 201: Created
- 400: Bad Request
- 401: Unauthorized
- 404: Not Found
- 500: Internal Server Error

## 7. Real-World Example
During login:
1. User enters credentials.
2. App sends a POST request.
3. Server validates the credentials.
4. Server returns a response.
5. App displays success or failure.

## 8. System Design Connection
Understanding requests and responses helps engineers design APIs, handle errors, and improve application performance.

## Key Takeaways
- Clients send requests.
- Servers process requests and send responses.
- HTTP methods describe the action.
- Status codes describe the result.
- Response bodies can contain requested data.

## Quiz
Completed a 5-question quiz on requests and responses.
