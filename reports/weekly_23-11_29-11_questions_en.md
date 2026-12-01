# Questions that may come up in the report for 23/11 to 29/11/2026

Each item is a term I mention in the [weekly report](weekly_23-11-2026_29-11-2026_en.md). Each answer covers three points: what it is, what it is for, and when to use it. For details and concrete examples, see my notes: [design patterns](../02-rest-api/algorithm-design-patterns/README.md), [API design](../02-rest-api/design-best-practices/README.md), [spring boot](../02-rest-api/spring-boot/README.md). (The notes are written in Vietnamese.)

## Table of contents
- [Questions that may come up in the report for 23/11 to 29/11/2026](#questions-that-may-come-up-in-the-report-for-2311-to-29112026)
  - [Table of contents](#table-of-contents)
  - [1. Design patterns](#1-design-patterns)
  - [2. REST API](#2-rest-api)
  - [3. Resilience4j](#3-resilience4j)
  - [4. Actuator, Prometheus, Grafana](#4-actuator-prometheus-grafana)

## 1. Design patterns

**What is a design pattern?**
These are ready-made solutions to problems that developers often run into when writing code. They make code easier to extend and maintain, and they help the team understand each other more easily.
- A ready-made solution to a problem developers often run into. The team can just say the pattern's name and everyone understands.
- Use it when you have the exact problem the pattern solves. Using a pattern without a real problem only makes the code more complicated.

**What is Singleton?**
- The whole system has exactly one object of that class, shared everywhere.
- Use it for things that only need one shared instance, such as configuration, a connection to another service, or a database connection.
- Note: do not store data that belongs to a single request in a shared object.

**What is Factory?**
- It puts the choosing and creating of objects in one place, instead of scattering `if/else` everywhere.
- Use it when you must create objects of several types depending on a condition, and new types are added often.

**What is Strategy?**
- Each way of doing something is its own class, and the right one is chosen at runtime.
- Use it when one task has several ways of being done and new ways are added often. If there are only a few fixed branches, a `switch` is simpler.

**What is Observer?**
- One side only announces "something just happened", and anyone interested listens and does their own work.
- Use it when one event triggers several independent tasks and new tasks are added often. The trade-off is that it is harder to debug.

**What is Builder?**
- It creates an object by filling in one named field at a time.
- Use it when an object has many fields, many of them optional, and a long constructor makes it easy to mix up the order of arguments.

## 2. REST API

**What is REST?**
- A common convention for writing APIs: use standard HTTP to operate on resources.
- It makes every API name things and behave in the same way, so clients do not have to learn each one from scratch.

**What are a resource and a URI?**
- A resource is something the API manages. A URI is the address of that resource.
- Rule: use plural nouns, not verbs, because the action is already expressed by the method.

**What is stateless?**
- The server does not remember the client between two requests. Each request carries all the information it needs.
- Use it so any request can land on any server, which makes running several servers easy.

**What are the `GET`, `POST`, `PUT`, `PATCH` and `DELETE` methods?**
- `GET` reads, `POST` creates, `PUT` replaces the whole resource, `PATCH` changes part of it, `DELETE` removes it.
- Each method has a fixed meaning so clients can predict the behavior.

**What are the `201` status code and the `Location` header?**
- `201 Created` says the resource was created successfully. `Location` is the URL of the resource that was just created.
- Use them after creating something, so the client knows where the new resource is.

**What is idempotent?**
- Calling it many times gives the same result as calling it once. `PUT` is idempotent, `POST` is not.
- You need to know this to decide which requests are safe to retry after a network error.

**What is `202`?**
- The server says "received, working on it in the background", and the client checks back later to see whether it is done.
- Use it for long-running work, so the client does not have to wait.

**What is pagination?**
- Return a list page by page, with a maximum size per page.
- Use it when a list is large, so you do not send too much data at once and slow down or overload the server.

**What is HATEOAS?**
- The response includes links to related resources.
- Use it so clients follow links instead of building URLs themselves. If the server changes a URL, the client does not break.

**What is versioning?**
- Adding a new version of the API when you have to change or remove something that already exists.
- Use it so old clients keep working with the old version. Just adding a new field does not need it.

## 3. Resilience4j

**What is Resilience4j?**
- A Java library that helps a system tolerate failures when it calls another service or an external service.
- Use it anywhere you call outside your own code and the call can be slow or fail, such as another service, SMTP, or a payment gateway.

**What is Retry?**
- Try again when a temporary error happens.
- Use it when errors are usually short-lived and trying again is enough.

**What is Circuit Breaker?**
- Stop calling a service that keeps failing, for a while.
- Use it to avoid piling more load onto something that is already failing, and to avoid waiting for nothing.

**What is Bulkhead?**
- Limit the resources that one part is allowed to use.
- Use it so one slow part cannot use up the resources of the whole system.

**What is Rate Limiter?**
- Limit the number of requests in a period of time.
- Use it to protect against overload.

## 4. Actuator, Prometheus, Grafana

**What is Spring Boot Actuator?**
- A module in Spring Boot that exposes endpoints so you can see the state of a running app.
- Use it to monitor the app: is it alive, and what do its numbers look like.

**What is health?**
- An endpoint that returns `UP` or `DOWN`.
- Use it to know whether the service can still work, including its dependencies such as the database.

**What are metrics?**
- Numbers about the app, such as memory, number of requests and response time.
- Use them to track performance and spot anything unusual.

**What is Prometheus?**
- A separate server that regularly pulls the numbers from Actuator and stores them over time.
- Use it to keep a history of the numbers. If the backend is down, the numbers already stored are still there.

**What is Grafana?**
- A tool that reads data from Prometheus, then draws charts and sets up alerts.
- Use it to see the numbers visually.

Overall flow: App (Actuator) ← Prometheus pulls the numbers ← Grafana reads and draws them.
