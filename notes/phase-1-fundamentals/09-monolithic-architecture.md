# Topic 9: Monolithic Architecture

## 1. What is Monolithic Architecture?

Monolithic Architecture is a software architecture where multiple application components are built and deployed together as one application.

Example components:
- User Login
- Product Catalogue
- Shopping Cart
- Payments
- Orders

These components run as part of the same application.

## 2. How It Works

1. Client sends a request.
2. The monolithic application receives it.
3. The appropriate component processes the request.
4. The application interacts with the database if needed.
5. The application returns a response.

## 3. Architecture Structure

Client / Browser
        |
        v
Monolithic Application
  - Login
  - Products
  - Cart
  - Orders
  - Payments
        |
        v
     Database

All application components are generally deployed together.

## 4. Advantages

- Easy to develop initially.
- Simple deployment.
- Straightforward internal communication.
- Easy to test when the project is small.
- Suitable for small and medium applications.

## 5. Disadvantages

- Difficult to maintain as the application grows.
- A bug in one component may affect the whole application.
- Scaling individual components is difficult.
- Small changes may require deploying the entire application.
- Large teams may face development and deployment coordination challenges.

## 6. Real-World Example

An online shopping application contains:
- Login
- Products
- Shopping Cart
- Orders
- Payments

In a monolithic architecture, these components are part of one application.

If the payment component requires more resources, the whole application may need to be scaled instead of scaling only payments.

## 7. System Design Connection

Monolithic architecture is often a good starting point for smaller applications.

As an application grows, engineers may consider microservices to independently deploy and scale different services.

## Key Takeaways

- A monolith is deployed as one application.
- Components are part of the same application.
- It is simple to start with.
- Maintenance and independent scaling can become difficult at larger scale.

## Quiz

Completed a 5-question quiz on Monolithic Architecture.

Score: 5/5
