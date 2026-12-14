# Stefan Kabasaj

Backend engineer working with Java, Spring Boot and PostgreSQL. I build software for tennis clubs, business teams and students.

[Portfolio](https://stefankabasaj.me) · [GitHub repositories](https://github.com/stefankabasaj?tab=repositories)

## Projects

### [Courtly](https://github.com/stefankabasaj/Courtly)

A tennis court booking API built around a domain I know from competitive tennis. PostgreSQL exclusion constraints prevent overlapping reservations; row locks serialize simulated payment attempts. A transactional outbox sends booking events to Kafka, and a separate service delivers notification emails.

[Architecture](https://github.com/stefankabasaj/Courtly/blob/main/Courtly/docs/architecture.md) · [Database model](https://github.com/stefankabasaj/Courtly/blob/main/Courtly/docs/database.md) · [CI](https://github.com/stefankabasaj/Courtly/actions)

### [White Cat OS](https://github.com/stefankabasaj/White-Cat)

A business workspace for CRM, projects, invoices and AI-assisted task proposals. Organization-scoped queries and composite foreign keys protect tenant-owned relationships. Task proposals require approval before they can be executed.

[Architecture](https://github.com/stefankabasaj/White-Cat/blob/HEAD/docs/ARCHITECTURE.md) · [Database model](https://github.com/stefankabasaj/White-Cat/blob/HEAD/docs/DATABASE.md) · [CI](https://github.com/stefankabasaj/White-Cat/actions)

### Knowra

A study platform that lets students ask questions about course PDFs and check answers against the original passages. Students can turn their notes into flashcards, review them with spaced repetition and practice under timed exam conditions. The Spring Boot API uses PostgreSQL with pgvector and serves both a Next.js web app and a React Native mobile app.

*Private repository.*

Courtly and White Cat OS are available for local review with Docker Compose. Both are in development.

## Background

I'm completing a Bachelor of Professional Studies at the University of Memphis, with concentrations in Business and Information Technology. Before that, I played NCAA Division I tennis at Sacramento State.

[Personal website](https://stefankabasaj.me)
