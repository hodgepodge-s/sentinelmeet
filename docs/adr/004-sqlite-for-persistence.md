
# ADR-004: Use SQLite for Initial Persistence

## Status

Accepted for initial implementation.

## Date

2026-12-08

## Context

SentinelMeet requires persistent storage for:

- Meeting metadata.
- User records.
- Participant records.
- OTP verification metadata.
- Participant session metadata.
- Security audit events.

The project must support zero-cost local development.

The development environment has 8 GB RAM.

We need a relational database that is lightweight,
reliable and suitable for a small initial application.

## Decision

We will use SQLite for initial persistence.

The application will access SQLite through
a structured data-access layer.

Prisma ORM is the proposed database access tool.

Database schema changes will be managed through
version-controlled migrations.

## Alternatives Considered

### 1. SQLite

Advantages:
- Free and open source.
- Embedded database.
- No separate database server required.
- Lightweight.
- Supports SQL.
- Suitable for local development.
- Transaction support.

Disadvantages:
- Limited concurrent write throughput.
- Database is stored in a local file.
- Not designed for horizontally distributed
  application writes.
- Requires appropriate backup and file-management
  practices.

### 2. PostgreSQL

Advantages:
- Advanced relational database capabilities.
- Strong concurrency support.
- Suitable for larger deployments.
- Rich indexing and query functionality.

Disadvantages:
- Requires a database server process.
- More setup and resource requirements.
- Additional operational complexity.
- Not necessary for the initial local MVP.

### 3. MongoDB

Advantages:
- Document-oriented storage.
- Flexible document structures.

Disadvantages:
- Our initial data model has clear relationships.
- Relational integrity is important.
- Additional database concepts and operational
  complexity are unnecessary initially.

## Decision Rationale

SQLite is sufficient for the initial application
because the first release is local-first and
does not require high-concurrency distributed writes.

It reduces setup requirements and allows us to
focus on application architecture.

## Consequences

### Positive

- Zero database licensing cost.
- Lightweight local development.
- Simple setup.
- Relational data modelling.
- Transaction support.
- Reproducible local environment.

### Negative

- Concurrent writes require careful management.
- Not an ideal choice for large-scale distributed
  production deployments.
- Database backup and persistence require attention.
- Scaling limitations must be evaluated.

## Data Management Requirements

- Enable foreign-key enforcement.
- Use transactions for critical state changes.
- Define primary and foreign keys.
- Add appropriate indexes.
- Enforce uniqueness where necessary.
- Use migrations.
- Define deletion and retention policies.
- Protect the database file.
- Never commit private production data.

## Implementation Guidelines

- Use Prisma for database access.
- Keep persistence logic isolated.
- Define schema migrations.
- Avoid direct database access from UI components.
- Test transactional operations.
- Handle concurrent OTP consumption safely.
- Document database constraints.

## Reconsideration Conditions

Consider PostgreSQL if:

- Concurrent write demand increases.
- Multiple backend instances require shared storage.
- Production deployment requires advanced database
  capabilities.
- Database performance measurements justify migration.

## References

- https://www.sqlite.org/docs.html
- https://www.sqlite.org/whentouse.html
- https://www.prisma.io/docs/

---

**Decision Owner:** SentinelMeet Project Developer
