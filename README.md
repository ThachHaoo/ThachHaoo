# Hi, I'm Hiệp (Knight) 👋

Software Engineering student in Ho Chi Minh City, Vietnam.
I build web applications, mostly with TypeScript, React and Java Spring Boot.

## Projects

### [LeeTKOB](https://github.com/tkob-team/LeeTKOB) · in progress
An online judge for programming classes. It runs student code in a Docker sandbox, then uses an LLM to check code constraints that tests cannot catch. Uncertain and flagged results go to a teaching assistant before grades are published.

- **My part:** most of the React frontend and the Python LLM checker, plus parts of the Spring Boot backend and the load tests.
- **Result:** grading two jobs at once cut p95 time-to-verdict from 187 s to 123 s in our 80-student load test.
- **Stack:** React, TypeScript, Spring Boot, Python, PostgreSQL, Docker, Gemini API
- [Live site](https://tkob-leetkob.duckdns.org)

### Tickefy · Software Design course
A concert ticketing platform built as microservices, designed for the traffic spike when ticket sales open.

- **My part:** the auth, inventory and order services, and most of the customer website and admin dashboard. I also helped decide the Saga, caching and messaging design.
- **No overselling:** a Redis Lua script checks stock and the per-user limit, then reserves tickets in one atomic step.
- **Consistency across services:** the order service orchestrates a Saga and releases reserved tickets when creating the payment fails. Events reach RabbitMQ through an outbox table.
- **Stack:** Java, Spring Boot, PostgreSQL, Redis, RabbitMQ, Next.js, React, TypeScript
- [Backend](https://github.com/software-design-138gogo/tickefy-backend) · [Web](https://github.com/software-design-138gogo/tickefy-web)

### [TKQR-in](https://github.com/tkob-team/tkob-qr-order-system) · Web Development course
A multi-tenant restaurant ordering platform. Guests scan a QR code at their table to order and pay; owners, waiters and kitchen staff each get their own workspace.

- **My part:** led development of the restaurant web app (menu, tables, orders, kitchen display, analytics) and contributed to the customer app.
- **Stack:** Next.js, TypeScript, NestJS, PostgreSQL, Redis, Socket.IO
- [Customer app](https://tkob-qr-order-system-web-customer.vercel.app/) · [Restaurant app](https://tkob-qrorder-system.vercel.app/)

## How I work

I use AI-assisted development, and I review and test what I ship.

## Contact

[Email](mailto:tanhiep24135@gmail.com) · [LinkedIn](https://www.linkedin.com/in/tan-hiep-le/)

## GitHub stats

![GitHub stats](./profile/stats.svg)
