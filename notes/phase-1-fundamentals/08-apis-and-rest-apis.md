# Topic 8: APIs and REST APIs

## 1. What is an API?

API stands for Application Programming Interface.

An API allows two software applications to communicate with each other.

### Example
A weather app:
1. Sends a request to a weather service.
2. The service processes the request.
3. The service returns weather data.
4. The app displays temperature and conditions.

The app doesn't need to know how the weather service works internally.

## 2. What is a REST API?

REST stands for Representational State Transfer.

REST is an architectural style used to design web APIs.

REST APIs commonly use HTTP methods to perform operations on resources.

## 3. Common HTTP Methods

- GET: Retrieve data
- POST: Create or submit data
- PUT: Replace a resource
- PATCH: Update part of a resource
- DELETE: Remove a resource

## 4. Student API Example

| Request | Purpose |
|---|---|
| GET /students | Get all students |
| GET /students/10 | Get student 10 |
| POST /students | Create a student |
| PATCH /students/10 | Update part of student 10 |
| DELETE /students/10 | Delete student 10 |

## 5. How an API Works

1. Client sends a request.
2. API receives the request.
3. Server processes the request.
4. Server returns a response.
5. Client displays the result.

## 6. Benefits of APIs

- Allow applications to communicate.
- Separate frontend and backend responsibilities.
- Allow services to be reused.
- Make systems easier to maintain.
- Support integration with external services.

## 7. System Design Connection

APIs define how different components of a system communicate.

A well-designed API helps create scalable, maintainable, and reliable applications.

## Key Takeaways

- API allows software applications to communicate.
- REST is an architectural style for designing APIs.
- REST APIs commonly use HTTP methods.
- APIs define communication between clients and servers.
- APIs help separate application components.

## Quiz

Completed a 5-question quiz on APIs and REST APIs.

Score: 5/5
