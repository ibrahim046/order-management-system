# 1. ARCHITECTURE OVERVIEW

## Architecture style:
The system will be implemented as a modular monolithic application using a layered architecture (Controller, Service, Repository).

## Justification:
A monolithic architecture is chosen for simplicity and faster development, as the system is currently designed as a minimum viable product (MVP). It reduces operational complexity compared to microservices and is easier to develop, test, and deploy.

Additionally, a modular structure will be applied to ensure clear separation of concerns and maintainability. This approach allows the system to evolve and potentially transition to microservices in the future if scalability requirements increase.

## High-level structure:
The application follows a layered architecture composed of:
- Controller layer: handles HTTP requests and responses
    - Service layer: contains business logic
    - Repository layer: handles data access
    - Entity/Model layer: represents database objects

# 2. System Components

## System components:

- Authentication & Authorization:
  Handles user authentication (login, JWT) and role-based access control (USER, ADMIN)

- User Management:
  Manages user data, including profile updates and account status (enable/disable)

- Product Management:
  Handles product lifecycle (create, update, delete) and stock management

- Order Management:
  Manages order creation, tracking, and status updates

- Analytics & Reporting:
  Provides system insights such as number of users, orders, and revenue statistics

# 3. Data Model (high level)

## Entities:
- User
    - Product
    - Order
    - OrderItem

## Relationships:
- A User can have multiple Orders
    - An Order belongs to one User

    - An Order contains multiple OrderItems
    - An OrderItem belongs to one Order

    - An OrderItem references a Product
    - A Product can be included in multiple OrderItems

# 4. API Design (high level)

## Authentication:
- POST /auth/register
- POST /auth/login
- POST /auth/logout

## User:
- GET /users/me
- PUT /users/me
- PUT /users/me/update-password

## Product:
- POST /products           (admin)
- GET /products
- GET /products/{id}
- PUT /products/{id}       (admin)
- DELETE /products/{id}    (admin)

## Order:
- POST /orders
- GET /orders    (user: own orders, admin: all orders)
- GET /orders/{id}
- PUT /orders/{id}/status  (admin)

## Analytics:
- GET /analytics/summary   (admin)

# 5. Security Design

## Authentication mechanism:
    The system uses stateless authentication based on JSON Web Tokens (JWT). Each incoming request is intercepted to extract the token from the Authorization header.

    If the token is missing or invalid, the system returns a 401 Unauthorized response. If the token is valid, user information such as user ID and role is extracted and stored in the security context for further processing.

## Authorization:
    The system implements role-based access control (RBAC). Access to endpoints is restricted based on user roles (USER, ADMIN).

- USER can access only their own resources (e.g., personal orders)
- ADMIN has access to management endpoints (e.g., products, users, analytics)

    If a user attempts to access a resource without sufficient permissions, a 403 Forbidden response is returned.

## Token type:
    JWT tokens signed with a secure algorithm are used to ensure integrity and prevent tampering.

# 6. Scalability & Performance Considerations

## Scalability:
The system is designed as a modular monolith, which allows clear separation of components and easier future evolution. If the application grows, specific modules such as Order Management or Authentication can be extracted into independent microservices.

The stateless authentication using JWT also supports scalability, as it removes the need for server-side session storage.

## Performance:
To ensure good performance, the system will implement pagination for large data retrieval (e.g., orders, products) to avoid loading excessive data at once.

Database indexing will be applied on frequently queried fields such as userId and productId to optimize query execution.

Basic optimization techniques such as efficient query design and limiting unnecessary data fetching will also be applied.