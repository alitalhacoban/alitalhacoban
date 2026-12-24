<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-minimal-dark.svg">
  <img src="assets/header-minimal-light.svg" alt="Ali Talha Çoban" width="100%">
</picture>

### Backend developer working with Java, Spring Boot, PostgreSQL and Kafka

I build event-driven microservices, explore distributed systems patterns through hands-on projects, and write about what I learn.

<p>
  <a href="https://www.linkedin.com/in/alitalhacoban"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/contact-linkedin-dark.svg"><img src="assets/contact-linkedin-light.svg" alt="LinkedIn" height="36"></picture></a>
  <a href="https://medium.com/@alitalhacoban"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/contact-medium-dark.svg"><img src="assets/contact-medium-light.svg" alt="Medium" height="36"></picture></a>
  <a href="mailto:cobanalitalha@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/contact-email-dark.svg"><img src="assets/contact-email-light.svg" alt="Email" height="36"></picture></a>
</p>

## Selected projects

### [order-fulfillment-saga](https://github.com/alitalhacoban/order-fulfillment-saga)

How do you keep an order consistent when stock, payment and shipping live in different services? Kafka-driven Saga orchestration with reverse-order compensation, transactional outbox, inbox deduplication, timeouts and dead letter topics, behind a JWT-secured API gateway.<br>
`Java` `Spring Boot` `Kafka` `gRPC` `PostgreSQL` `Keycloak`

<a href="https://github.com/alitalhacoban/order-fulfillment-saga">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/order-fulfillment-dark.svg">
    <img src="assets/order-fulfillment-light.svg" alt="Saga orchestration: successful orders become CONFIRMED and record a confirmation notification; shipping failure triggers refund and stock release before CANCELLED" width="100%">
  </picture>
</a>

### [scalable-notification-system](https://github.com/alitalhacoban/scalable-notification-system)

How do you push a notification to 1 million users without melting your servers? A runnable learning sandbox with Kafka partitioning, idempotency, shared Redis rate limiting, batch sends to a mock provider, retries, DLQ and delivery tracking.<br>
`Java` `Spring Boot` `Kafka` `Redis` `PostgreSQL`

<a href="https://github.com/alitalhacoban/scalable-notification-system">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/notification-dark.svg">
    <img src="assets/notification-light.svg" alt="Notification flow: API to Kafka partitions, parallel worker consumers, shared Redis rate limit, mock push provider and delivery tracking" width="100%">
  </picture>
</a>

### [cache-first-url-shortener](https://github.com/alitalhacoban/cache-first-url-shortener)

A URL shortener built around Redis: cache-aside with stampede protection, write-behind click analytics, a live leaderboard and token-bucket rate limiting.<br>
`Java` `Spring Boot` `Redis` `PostgreSQL`

<a href="https://github.com/alitalhacoban/cache-first-url-shortener">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/url-shortener-dark.svg">
    <img src="assets/url-shortener-light.svg" alt="Redirect flow: Redis on a hit; distributed lock, PostgreSQL and cache refill on a miss; asynchronous Redis click analytics" width="100%">
  </picture>
</a>

## Tech stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg">
  <img src="assets/stack-light.svg" alt="Backend: Java, Spring Boot, Spring Security. Messaging: Kafka, gRPC with Protobuf. Data: PostgreSQL, Redis, Liquibase. Tooling: Docker, Maven." width="560">
</picture>

**Architecture & patterns**<br>
`Microservices` `Event-driven architecture` `Saga` `Transactional outbox` `Idempotency` `RBAC`

## Writing

<a href="https://alitalhacoban.medium.com/how-do-you-send-a-push-notification-to-1-million-users-without-melting-your-servers-8120c93e5392">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/writing-push-dark.svg">
    <img src="assets/writing-push-light.svg" alt="How Do You Send a Push Notification to 1 Million Users Without Melting Your Servers?" width="100%">
  </picture>
</a>

<a href="https://alitalhacoban.medium.com/the-saga-pattern-managing-distributed-transactions-a5a3e7597597">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/writing-saga-dark.svg">
    <img src="assets/writing-saga-light.svg" alt="The Saga Pattern: Managing Distributed Transactions" width="100%">
  </picture>
</a>

<a href="https://alitalhacoban.medium.com/cap-theorem-brewers-theorem-consistency-vs-availability-in-distributed-systems-7b0e93e42b24">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/writing-cap-dark.svg">
    <img src="assets/writing-cap-light.svg" alt="CAP Theorem: Consistency vs Availability in Distributed Systems" width="100%">
  </picture>
</a>

[More on Medium](https://medium.com/@alitalhacoban)
