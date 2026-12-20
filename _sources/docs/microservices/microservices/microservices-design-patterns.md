Microservices Design Patterns
==============================


## 1. Saga Pattern

The most commonly used approach for handling distributed transactions in microservices is the **Saga Pattern**.  
Saga divides a large distributed transaction into smaller local transactions.  
If one step fails, previously completed steps can be compensated using compensating transactions.

**Saga Pattern – Order Processing**

**1. Order Service**
Create order – SUCCESS

**2. Payment Service**
Deduct payment – SUCCESS 

**3. Inventory Service**
Update stock – FAILED

**Compensating Transactions**  
Refund payment and cancel order
This helps maintain business consistency when a transaction fails.

### Two types of Saga Pattern
**A. Choreography-based Saga**
In choreography, microservices communicate through events using Kafka or RabbitMQ.  
There is no central coordinator.
**Example:**
1. Order Service publishes `OrderCreated`.
2. Payment Service consumes it and publishes `PaymentCompleted`.
3. Inventory Service consumes it and publishes `InventoryUpdated`.
4. If payment fails, a failure event triggers order cancellation.

**Choreography**

Order Service

OrderCreated event

Payment Service

PaymentCompleted event

Inventory Service

**B. Orchestration-based Saga**
In orchestration, a central coordinator manages the entire transaction flow.
**Example:**
1. Saga orchestrator tells Order Service to create an order.
2. It tells Payment Service to process payment.
3. It tells Inventory Service to update stock.
4. If Inventory Service fails, the orchestrator initiates payment refund and order cancellation.

**Orchestration**
**Saga Orchestrator**
Controls transaction workflow

Order

Payment

Inventory

Orchestrator sends commands and receives results from services.

## **4. Other important concepts**

| Concept                | Purpose                                                       |
| ---------------------- | ------------------------------------------------------------- |
| Saga Pattern           | Manages transactions across multiple services                 |
| Two-Phase Commit (2PC) | Coordinates distributed commit/rollback                       |
| Outbox Pattern         | Ensures database changes and event publishing are coordinated |
| Idempotency            | Prevents duplicate processing                                 |
| Retry                  | Handles temporary failures                                    |

**Important:** 2PC provides stronger atomicity but introduces coordination and availability trade-offs. Saga is commonly preferred for long-running business transactions in microservices.
