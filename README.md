# Stefan Kabasaj

Backend engineer working with Java, Spring Boot and PostgreSQL. My public projects cover two domains: tennis reservations and business operations.

[Portfolio](https://stefankabasaj.me) · [GitHub repositories](https://github.com/stefankabasaj?tab=repositories)

## Projects

### [Courtly](https://github.com/stefankabasaj/Courtly)

A tennis court booking API built around a domain I know from competitive tennis. PostgreSQL exclusion constraints prevent overlapping reservations; row locks serialize simulated payment attempts. A transactional outbox sends booking events to Kafka, and a separate service delivers notification emails.

[Architecture](https://github.com/stefankabasaj/Courtly/blob/main/Courtly/docs/architecture.md) · [Database model](https://github.com/stefankabasaj/Courtly/blob/main/Courtly/docs/database.md) · [CI](https://github.com/stefankabasaj/Courtly/actions)

### [White Cat OS](https://github.com/stefankabasaj/White-Cat)

A business workspace for CRM, projects, invoices and AI-assisted task proposals. Organization-scoped queries and composite foreign keys protect tenant-owned relationships. Task proposals require approval before they can be executed.

[Architecture](https://github.com/stefankabasaj/White-Cat/blob/HEAD/docs/ARCHITECTURE.md) · [Database model](https://github.com/stefankabasaj/White-Cat/blob/HEAD/docs/DATABASE.md) · [CI](https://github.com/stefankabasaj/White-Cat/actions)

Both projects are available for local review with Docker Compose. They are development-stage applications, not hosted production services.

## Background

I'm completing a Bachelor of Professional Studies at the University of Memphis, with concentrations in Business and Information Technology. Before that, I played NCAA Division I tennis at Sacramento State.

[Personal website](https://stefankabasaj.me)
