## Context:
Modern warehouses and e-commerce platforms handle a high volume of products and daily transactions. These operations include product registration, stock updates, order processing, and transaction tracking.

## Problem:
As the number of products and transactions increases, it becomes difficult for managers to maintain accurate tracking of operations. Errors can occur due to manual processes or lack of centralized systems. Additionally, there is no efficient way to monitor activities in real time or quickly retrieve specific information.

## Current limitations:
Existing systems allow basic operations such as creating, updating, and listing products. However, they lack advanced features such as detailed transaction tracking, role-based access control, and real-time monitoring. This makes it difficult to ensure data consistency and system transparency.

## Proposed solution:
To address these limitations, we aim to build a scalable and reliable backend system. The system will secure transactions, provide role-based authentication (ADMIN and USER), and enable efficient data tracking and filtering.

## Functional goals:
- Allow users to register and authenticate
- Allow users to update their profile information and password
- Allow users to place orders
- Allow users to view and track their own orders and transactions
- Allow administrators to manage products (create, update, delete)
- Allow administrators to manage users (activate, deactivate, block)
- Allow administrators to monitor all system transactions
- Provide filtering and pagination for users, orders, and products
- Provide basic analytics (number of users, orders, revenue)

## Non-functional goals:
- Ensure secure authentication and authorization (role-based access)
- Guarantee data integrity and consistency
- Handle concurrent operations (e.g., multiple orders on the same product)
- Provide high availability and reliability
- Optimize query performance (pagination, indexing)
- Ensure scalability for increasing number of users and transactions

# User stories:

## USER:

- As a user, I want to register and create an account so that I can access the system and place orders

- As a user, I want to authenticate securely so that I can access my personal data and orders

- As a user, I want to place and track my orders so that I can monitor their status and history


## ADMIN:

- As an admin, I want to manage products (create, update, delete) so that the catalog remains accurate and up to date

- As an admin, I want to manage users (enable, disable) so that I can control access to the system


## Business rules:

- A user can only access and manage their own orders

- An order must contain at least one product with a quantity greater than zero

- A product cannot be ordered if its available stock is zero

- Product stock must be decreased when an order is placed

- Each product must have a unique identifier (e.g., SKU or name)

## Assumptions:
- Users have stable internet access to interact with the system
- The system does not handle payment processing in this version
- Each user has a unique email address
- The number of users and transactions is moderate (not at large-scale production level)
- Administrators are trusted and have full access to management features

## Constraints:
- The system will be implemented as a monolithic application
- No integration with external systems (e.g., payment gateways, third-party services)
- Real-time features (e.g., live updates) are not included in the initial version
- The system must use a relational database (MySQL)
- Authentication will be based on JWT (stateless)