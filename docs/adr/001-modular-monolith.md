
# ADR-001: Adopt Modular Monolith Architecture

## Status

Accepted for initial implementation.

## Date

2026-12-08

## Context

SentinelMeet is a security-first, fault-tolerant,
browser-based real-time collaboration platform.

The application requires several logical components:

- Authentication
- Authorization
- Meeting management
- Participant management
- Session management
- Real-time signaling
- Observability
- Persistence

We need an architecture that supports modularity,
maintainability, testability and future extensibility.

However, the initial project is developed by one
developer on a Windows 11 machine with 8 GB RAM.

Introducing distributed services immediately would
increase infrastructure and operational complexity.

We therefore need an architecture that provides
clear internal boundaries without unnecessary
distributed deployment.

## Decision

We will adopt a Modular Monolith architecture.

The backend will initially run as one deployable
Node.js application.

Internally, responsibilities will be separated
into independently organized modules.

Proposed modules:

1. Authentication Module
2. Authorization Module
3. Meeting Management Module
4. Participant Management Module
5. Session Management Module
6. Signaling Module
7. Observability Module
8. Persistence Module

Modules should communicate through clearly defined
interfaces rather than accessing each other's
internal implementation directly.

## Alternatives Considered

### 1. Traditional Monolith

Advantages:
- Simple deployment.
- Easy initial development.
- Lower operational overhead.

Disadvantages:
- Can become tightly coupled.
- Responsibilities may become mixed.
- Difficult to maintain without clear boundaries.

### 2. Microservices

Advantages:
- Independent deployment.
- Independent scaling.
- Service-level isolation.
- Technology flexibility.

Disadvantages:
- More infrastructure.
- Network communication complexity.
- Distributed failure handling.
- More demanding monitoring and debugging.
- Additional deployment overhead.

### 3. Serverless Architecture

Advantages:
- Managed execution environment.
- Potentially reduced server management.

Disadvantages:
- Platform dependency.
- Execution and networking constraints.
- Potential costs and quota restrictions.
- Not necessary for the local-first MVP.

## Consequences

### Positive

- Clear module responsibilities.
- Easier local development.
- Easier debugging.
- Lower infrastructure requirements.
- Better maintainability than an unstructured monolith.
- Easier unit and integration testing.
- Future migration options remain open.

### Negative

- Modules share the same deployment lifecycle.
- A process-level failure can affect multiple modules.
- Independent module scaling is not available.
- Module boundaries require discipline.

## Implementation Guidelines

- Keep business logic separate from HTTP controllers.
- Keep persistence logic behind defined interfaces.
- Avoid circular module dependencies.
- Use dependency injection where useful.
- Keep authorization centralized.
- Test module boundaries.
- Avoid unnecessary abstractions.

## Reconsideration Conditions

Reconsider this decision if:

- Individual modules require independent scaling.
- Independent deployment becomes necessary.
- Resource isolation becomes important.
- Team size and organizational complexity increase.
- Operational evidence justifies distributed services.

## References

- https://martinfowler.com/articles/modular-monolith.html
- https://microservices.io/patterns/monolithic.html

---

**Decision Owner:** SentinelMeet Project Developer
