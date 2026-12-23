<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Ali Talha Çoban" width="100%">
</picture>

### Backend developer working with Java, Spring Boot and Kafka

I build event-driven microservices, explore distributed systems patterns through hands-on projects, and write about what I learn.

**Open to backend roles** · [LinkedIn](https://www.linkedin.com/in/alitalhacoban) · [Medium](https://medium.com/@alitalhacoban) · [Email](mailto:cobanalitalha@gmail.com)

## Selected projects

### [spring-saga-payment-system](https://github.com/alitalhacoban/spring-saga-payment-system)

What happens when the payment is taken but the order fails? Saga orchestration across four services, with a transactional outbox, idempotency keys, compensation and stuck saga recovery.<br>
`Java` `Spring Boot` `Kafka` `gRPC` `PostgreSQL`

<a href="https://github.com/alitalhacoban/spring-saga-payment-system">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/saga-dark.svg">
    <img src="assets/saga-light.svg" alt="Saga flow: an orchestrator drives order, stock, payment and confirm steps, and undoes them in reverse if payment fails" width="100%">
  </picture>
</a>

### [scalable-notification-system](https://github.com/alitalhacoban/scalable-notification-system)

How do you push a notification to 1 million users without melting your servers? Kafka decoupling, idempotency, shared rate limiting, retries with a DLQ and delivery tracking.<br>
`Java` `Spring Boot` `Kafka` `Redis` `PostgreSQL`

<a href="https://github.com/alitalhacoban/scalable-notification-system">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/notification-dark.svg">
    <img src="assets/notification-light.svg" alt="Notification flow: API to Kafka partitions to workers to push provider" width="100%">
  </picture>
</a>

### [cache-first-url-shortener](https://github.com/alitalhacoban/cache-first-url-shortener)

A URL shortener built around Redis: cache-aside with stampede protection, write-behind click analytics, a live leaderboard and token-bucket rate limiting.<br>
`Java` `Spring Boot` `Redis` `PostgreSQL`

<a href="https://github.com/alitalhacoban/cache-first-url-shortener">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/url-shortener-dark.svg">
    <img src="assets/url-shortener-light.svg" alt="Redirect flow: Redis on a cache hit, PostgreSQL on a miss, then the cache is refilled" width="100%">
  </picture>
</a>

## Tech stack

<table>
  <tr>
    <td><b>Backend</b></td>
    <td>
      <img alt="Java" src="https://img.shields.io/badge/Java-30363d?style=flat-square&logo=openjdk&logoColor=white">
      <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-30363d?style=flat-square&logo=springboot&logoColor=white">
      <img alt="Spring Security" src="https://img.shields.io/badge/Spring%20Security-30363d?style=flat-square&logo=springsecurity&logoColor=white">
    </td>
  </tr>
  <tr>
    <td><b>Messaging</b></td>
    <td>
      <img alt="Kafka" src="https://img.shields.io/badge/Kafka-30363d?style=flat-square&logo=apachekafka&logoColor=white">
      <img alt="gRPC" src="https://img.shields.io/badge/gRPC-30363d?style=flat-square">
    </td>
  </tr>
  <tr>
    <td><b>Data</b></td>
    <td>
      <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-30363d?style=flat-square&logo=postgresql&logoColor=white">
      <img alt="Redis" src="https://img.shields.io/badge/Redis-30363d?style=flat-square&logo=redis&logoColor=white">
      <img alt="Liquibase" src="https://img.shields.io/badge/Liquibase-30363d?style=flat-square&logo=liquibase&logoColor=white">
    </td>
  </tr>
  <tr>
    <td><b>Tooling</b></td>
    <td>
      <img alt="Docker" src="https://img.shields.io/badge/Docker-30363d?style=flat-square&logo=docker&logoColor=white">
      <img alt="Maven" src="https://img.shields.io/badge/Maven-30363d?style=flat-square&logo=apachemaven&logoColor=white">
    </td>
  </tr>
  <tr>
    <td><b>Also used</b></td>
    <td>TypeScript, Angular, Node.js, Kotlin</td>
  </tr>
</table>

## Writing

- [How do you send a push notification to 1 million users without melting your servers?](https://alitalhacoban.medium.com/how-do-you-send-a-push-notification-to-1-million-users-without-melting-your-servers-8120c93e5392)
- [The Saga Pattern: Managing Distributed Transactions](https://alitalhacoban.medium.com/the-saga-pattern-managing-distributed-transactions-a5a3e7597597)
- [CAP Theorem: Consistency vs Availability in Distributed Systems](https://alitalhacoban.medium.com/cap-theorem-brewers-theorem-consistency-vs-availability-in-distributed-systems-7b0e93e42b24)
