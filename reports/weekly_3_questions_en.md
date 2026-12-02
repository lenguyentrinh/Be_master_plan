# Questions that may come up in the report for 30/11 to 06/12/2026

Each item is a term I mention in the [weekly report](weekly_30-11_06-12_en.md). Each answer covers what it is and what it is for. For details, see my notes: [sync and async](../03-async-sync/reason-to-use/README.md), [microservice architecture](../04-microservices/service-design/README.md). (The notes are written in Vietnamese.)

## Table of contents
- [Questions that may come up in the report for 30/11 to 06/12/2026](#questions-that-may-come-up-in-the-report-for-3011-to-06122026)
  - [Table of contents](#table-of-contents)
  - [1. Sync and async](#1-sync-and-async)
  - [2. Microservice architecture](#2-microservice-architecture)

## 1. Sync and async

**What is synchronous communication?**
- Service A calls service B and waits for the answer before it continues. It usually uses REST or gRPC.
- It helps when you need the answer right now, such as payment, login or reading user data. It is simple to build and easy to debug.
- Downside: the services depend on each other. If B is slow or down, A is affected too.

**What is asynchronous communication?**
- Service A sends an event to a queue or message broker (Kafka, RabbitMQ) and does not wait. Service B handles it on its own time.
- It helps the services stay loosely coupled. If B is down, the broker keeps the message and B handles it when it comes back. It also scales better.
- Downside: it is harder to debug and needs extra infrastructure.

**What is a message broker?**
- A middle layer that receives events from the sender and keeps them until the receiver is ready. Kafka and RabbitMQ are examples.
- It helps the sender and receiver work without knowing about each other or being online at the same time.

**When do I use sync and when async?**
- Sync for real-time needs: payment, login, getting user info.
- Async for work that can happen later or at high volume: order processing, sending emails, logs.
- A hybrid is best: the user sends the order through a REST API (sync), the Order Service publishes an event, and other services handle it in the background (async).

**What is a correlation ID?**
- A unique ID attached to a request and passed through every service it touches.
- It helps you trace one request across many services, which is especially useful in async flows.

**What is a Dead Letter Queue (DLQ)?**
- A place to put messages that failed to process, so they are not lost or stuck in a retry loop.
- It helps you inspect and fix failed messages later.

## 2. Microservice architecture

**What is a microservice architecture?**
- An application split into two or more small services. Each one is deployed on its own, depends little on the others, and is owned by one team.
- It helps teams work and release independently, so changes ship faster and more safely.

**What is a monolith?**
- The whole application is one deployable unit.
- It is simpler: one database, one transaction, plain function calls. The cost is that any change means redeploying everything.

**What are the forces (dark energy and dark matter)?**
- Two groups of forces that pull in opposite directions. Dark energy pushes us to split into services (simple parts, autonomous teams, fast pipelines). Dark matter pulls us to keep things together (simple and efficient calls, ACID transactions, less coupling).
- It helps us decide: split only when the benefits of splitting outweigh the cost of distributed communication.

**What are the benefits and drawbacks?**
- Benefits: simple services, autonomous teams, fast deployment, a separate tech stack per service, and scaling or securing parts separately.
- Drawbacks: distributed operations are harder to understand and debug, they can be slow, data is only eventually consistent, and one failing service can affect others.

**What is Database per Service?**
- Each service owns its own database, and others can only reach the data through that service.
- It helps keep services independent, but it makes transactions across services harder.

**What is Saga?**
- A way to run an operation that spans several services as a chain of local transactions. If one step fails, the earlier steps are undone.
- It helps keep data consistent when there is no single shared transaction. Example: placing an order must create the order and reduce stock in two different services.

**What is an API Gateway?**
- A single entry point for clients to reach all the services.
- It helps clients avoid knowing where each service lives, and gives one place for common work such as authentication.

**What is eventual consistency?**
- Data across services may be briefly out of date, but it becomes consistent after a short time.
- It is the price of having a separate database per service, instead of one ACID transaction.
