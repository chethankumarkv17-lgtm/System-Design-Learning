# Topic 10: Microservices Architecture

## 1. What is Microservices Architecture?

Microservices Architecture is a design approach where an application is divided into small, independent services.

Each service handles a specific business function.

Example services:
- User Service
- Product Service
- Order Service
- Payment Service

Each service can be developed, deployed, and scaled independently.

## 2. How It Works

1. Client sends a request.
2. API Gateway routes the request to the appropriate service.
3. The service processes the request.
4. Services communicate when necessary.
5. The response is returned to the client.

## 3. Architecture Structure

Client / Browser
        |
        v
    API Gateway
        |
        v
  -----------------------
  |          |          |
User      Product      Order
Service   Service      Service
                       |
                       v
                  Payment Service

Each service is responsible for a specific function.

## 4. Advantages

- Independent deployment.
- Independent scaling.
- Services have clear responsibilities.
- Different teams can work on different services.
- Failures can be isolated when the system is designed properly.

## 5. Disadvantages

- More complex architecture.
- Network communication introduces latency.
- Debugging distributed services is harder.
- Network failures must be handled.
- Monitoring and deployment require more infrastructure.
- Data consistency across services can be challenging.

## 6. Monolith vs Microservices

| Feature | Monolith | Microservices |
|---|---|---|
| Architecture | One application | Multiple services |
| Deployment | Together | Independently |
| Scaling | Usually whole app | Individual services |
| Complexity | Simpler initially | More complex |
| Communication | Internal calls | Network communication |
| Best fit | Small and medium apps | Large or independently evolving apps |

## 7. Real-World Example

An online shopping application can use:
- User Service for user accounts.
- Product Service for product information.
- Order Service for orders.
- Payment Service for payments.

If the Payment Service needs more resources, it can be scaled independently.

## 8. System Design Connection

Microservices help large systems scale and evolve independently.

However, they introduce additional complexity.

Engineers should choose microservices when their benefits justify the operational cost.

## Key Takeaways

- Microservices divide an application into independent services.
- Each service handles a specific business function.
- Services can be deployed and scaled independently.
- Network communication and operational complexity increase.
- Microservices are not always better than monoliths.

## Quiz

Completed a 5-question quiz on Microservices Architecture.

Score: 5/5
