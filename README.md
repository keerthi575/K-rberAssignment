# K-rberAssignment
Overview

This project implements a microservices-based inventory and order management system for an e-commerce scenario.

Inventory Service – Manages product inventory batches with expiry dates

Order Service – Accepts orders, checks inventory availability, and updates stock

The solution is modular, extensible, and testable.

Architecture
koerber-assignment/
├── inventory-service/
└── order-service/

Technology Stack
Java 17
Spring Boot 3.x
Spring Data JPA
H2 In-Memory Database
Liquibase (CSV data loading)
REST APIs
JUnit 5 & Mockito
Maven

Project Setup Instructions
1️⃣ Clone repository
git clone <repo-url>
cd koerber-assignment

2️⃣ Inventory Service
cd inventory-service
mvn clean install
mvn spring-boot:run

Runs on: http://localhost:8080

3️⃣ Order Service
cd order-service
mvn clean install
mvn spring-boot:run

Runs on: http://localhost:8081
H2 Console:

Inventory: http://localhost:8080/h2-console

Orders: http://localhost:8081/h2-console

🔹 API Documentation
Inventory Service
1️⃣ Get Inventory Batches
GET /inventory/{productId}


Example:

GET http://localhost:8080/inventory/1001

Response:

[
  {
    "batchId": 1,
    "productId": 1001,
    "productName": "Laptop",
    "quantity": 68,
    "expiryDate": "2026-06-25"
  }
]

2️⃣ Update Inventory
POST /inventory/update

Request:

{
  "productId": 1002,
  "quantity": 3,
  "batchIds": [9]
}


Response:

Inventory updated successfully

Order Service
1️⃣ Place an Order
POST /order


Request:

{
  "productId": 1002,
  "quantity": 3
}

Response:

{
  "orderId": 5012,
  "productId": 1002,
  "productName": "Smartphone",
  "quantity": 3,
  "status": "PLACED",
  "reservedFromBatchIds": [3],
  "message": "Order placed. Inventory reserved."
}

🧪 Testing Instructions
1️⃣ Unit Tests

Inventory Service: Service layer using Mockito

Order Service: Service layer using Mockito

Run:

mvn test

2️⃣ Integration / Component Tests

@SpringBootTest with H2 database

Test REST endpoints and end-to-end service interaction

InventoryService: /inventory endpoints

OrderService: /order endpoint

Run:

mvn clean test
