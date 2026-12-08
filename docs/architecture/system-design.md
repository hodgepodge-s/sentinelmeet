
# SentinelMeet - System Design Document

**Document Version:** 0.1
**Status:** Initial Architecture Proposal
**Project:** SentinelMeet
**Architecture Style:** Modular Monolith
**Development Strategy:** Local-First
**Budget:** Zero Monetary Cost

---

# 1. Introduction

## 1.1 Purpose

This document describes the proposed software architecture
of SentinelMeet.

It explains the system components, responsibilities,
communication mechanisms, database design, security
boundaries, technology choices and operational constraints.

The document serves as the technical blueprint for
implementation.

## 1.2 Product Overview

SentinelMeet is a security-first, fault-tolerant,
browser-based real-time collaboration platform.

Its primary engineering objectives are:

- Secure meeting admission.
- Real-time audio/video communication.
- Participant authorization.
- Connection recovery.
- Network diagnostics.
- Security event monitoring.
- Privacy-conscious data management.

## 1.3 Scope

The initial implementation supports:

- Meeting creation.
- OTP-based participant admission.
- Host and participant roles.
- One-to-one WebRTC communication.
- Real-time signaling.
- Session management.
- Basic network diagnostics.
- Security event logging.

Group conferencing and advanced media infrastructure
are future enhancements.

---

# 2. Architecture Overview

## 2.1 Selected Architecture

SentinelMeet will initially follow a modular monolith
architecture.

A modular monolith is a single deployable application
organized into independently understandable modules
with clearly defined responsibilities.

The backend will have separate logical modules for:

1. Authentication.
2. Meeting management.
3. Authorization.
4. Session management.
5. Signaling.
6. Observability.
7. Persistence.

These modules will share one application deployment
and an initial SQLite database.

## 2.2 Why Modular Monolith?

Reasons for selecting this architecture:

- Lower operational complexity.
- Easier local development.
- Simpler debugging.
- Clear separation of concerns.
- Easier automated testing.
- No mandatory distributed infrastructure.
- Ability to evolve module boundaries later.

Microservices are intentionally excluded from the
initial implementation.

They would introduce additional deployment,
communication, monitoring and consistency complexity
without providing sufficient initial value.

## 2.3 Architecture Diagram

Refer to:

`component-diagram.mmd`

The architecture has four major layers:

1. Client Layer.
2. Application Layer.
3. Persistence Layer.
4. WebRTC Connectivity Layer.

---

# 3. Technology Stack

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | React | User interface |
| Language | TypeScript | Application type safety |
| Styling | CSS | Interface presentation |
| Backend | Node.js | Server runtime |
| HTTP framework | Express | REST endpoints |
| Signaling | Socket.IO | Real-time coordination |
| Media | WebRTC | Audio/video communication |
| Database | SQLite | Persistent data |
| ORM | Prisma | Database access |
| Unit testing | Vitest | Unit and integration tests |
| E2E testing | Playwright | Browser workflows |
| Version control | Git | Source management |

All selected technologies have free/open-source
development options.

Exact dependency versions will be recorded in the
project package manifests.

---

# 4. System Components

## 4.1 Frontend

Technology: React + TypeScript.

Responsibilities:

- Render application screens.
- Manage meeting controls.
- Request camera and microphone permissions.
- Display participant information.
- Initiate WebRTC connections.
- Display connection states.
- Collect browser-side network statistics.
- Handle user interactions.

The frontend must not be trusted as the final
authority for security-sensitive operations.

All protected actions must be validated by the backend.

## 4.2 HTTP API Layer

Technology: Express.

Responsibilities:

- Receive HTTP requests.
- Validate request data.
- Invoke application services.
- Return structured responses.
- Handle errors consistently.

Initial endpoint groups:

- Authentication endpoints.
- Meeting endpoints.
- Participant endpoints.
- Administrative meeting operations.
- Health-check endpoint.

## 4.3 Authentication Module

Responsibilities:

- Generate OTP credentials.
- Verify submitted OTPs.
- Enforce expiration.
- Enforce attempt limits.
- Prevent OTP reuse.
- Establish authenticated sessions.

OTP generation must use a cryptographically secure
random number generator.

OTP verification records must never contain plaintext
OTP values.

Because OTPs have low entropy, a keyed HMAC verifier
with a protected server-side secret is preferred over
a simple unsalted hash.

OTP consumption must be atomic to prevent concurrent
verification requests from successfully consuming
the same credential.

## 4.4 Authorization Module

Responsibilities:

- Validate participant permissions.
- Enforce host-only operations.
- Verify meeting membership.
- Validate participant status.
- Reject revoked sessions.
- Protect signaling events.

Authorization must be checked on the server for
every sensitive operation.

A browser-provided role or meeting identifier is
not sufficient proof of permission.

## 4.5 Meeting Management Module

Responsibilities:

- Create meetings.
- Generate unique meeting identifiers.
- Maintain meeting states.
- Manage participant admission.
- End meetings.
- Enforce meeting expiration.

Meeting state changes must follow explicitly
defined state transitions.

Refer to `meeting-lifecycle.mmd`.

## 4.6 Session Management Module

Responsibilities:

- Create participant sessions.
- Track session expiration.
- Handle revocation.
- Coordinate reconnection.
- Prevent unauthorized session reuse.
- Maintain server-authoritative session state.

A Socket.IO connection and a WebRTC peer connection
are separate communication mechanisms.

Reconnecting one does not automatically restore the other.

## 4.7 Signaling Module

Technology: Socket.IO.

Responsibilities:

- Manage signaling connections.
- Coordinate participant presence.
- Exchange SDP offers.
- Exchange SDP answers.
- Exchange ICE candidates.
- Deliver meeting lifecycle events.
- Validate signaling participants.

Signaling messages must be authorized.

The backend should verify that the sender belongs
to the relevant meeting and that the recipient is
eligible to receive the message.

The signaling server transports negotiation data.
It does not normally transport the actual media.

## 4.8 Observability Module

Responsibilities:

- Record relevant security events.
- Capture application errors.
- Track meeting lifecycle events.
- Monitor connection states.
- Collect selected diagnostic measurements.

Sensitive authentication values must never be logged.

---

# 5. Communication Architecture

SentinelMeet uses two distinct communication paths.

## 5.1 Control Plane

The control plane manages application operations.

Examples:

- Meeting creation.
- OTP verification.
- Participant authorization.
- Session management.
- Signaling.
- Meeting termination.

HTTP/HTTPS is used for request-response operations.

Socket.IO is used for ongoing real-time signaling
and application events.

## 5.2 Media Plane

The media plane handles real-time audio/video.

Technology: WebRTC.

WebRTC uses RTCPeerConnection to manage peer
connection negotiation and media transport.

The media path can be:

- Direct between browsers.
- Relayed through a TURN server.

The backend signaling server helps exchange
connection negotiation information.

It does not automatically carry the media.

## 5.3 Connectivity Technologies

### ICE

Interactive Connectivity Establishment.

Responsible for discovering, checking and selecting
usable network paths.

### STUN

Session Traversal Utilities for NAT.

Helps discover public-facing network address
information and connectivity candidates.

### TURN

Traversal Using Relays around NAT.

Provides a relay path when direct connectivity
cannot be established.

STUN does not guarantee connectivity.

TURN infrastructure may be required for restrictive
network configurations.

---

# 6. Database Design

Initial database: SQLite.

The database will contain:

1. USERS
2. MEETINGS
3. PARTICIPANTS
4. MEETING_INVITES
5. PARTICIPANT_SESSIONS
6. AUDIT_EVENTS

Refer to `database-er-diagram.mmd`.

## 6.1 Data Management Principles

- Use unique primary keys.
- Enforce foreign-key relationships.
- Apply appropriate database constraints.
- Use transactions for sensitive state changes.
- Index frequently queried fields.
- Define retention and deletion policies.
- Avoid storing unnecessary personal information.

## 6.2 Persistent vs Transient Data

Persistent data:

- Meeting metadata.
- Participant records.
- OTP verification metadata.
- Session verification metadata.
- Security audit events.

Transient data:

- Active socket connections.
- In-memory WebRTC objects.
- Live media streams.
- Temporary connection negotiation state.

Video and audio streams are not stored in SQLite.

---

# 7. Meeting and Participant Lifecycle

Meeting states:

- Created.
- Active.
- Ended.
- Expired.

Participant states:

- Admission Pending.
- Authorized.
- Connecting.
- Connected.
- Disconnected.
- Reconnecting.
- Failed.
- Rejected.
- Removed.

Refer to:

- `meeting-lifecycle.mmd`
- `participant-lifecycle.mmd`

Meeting lifecycle and participant lifecycle must
remain independent.

A participant can disconnect while the meeting
remains active.

A participant whose authorization is revoked
must not be allowed to reconnect using an old session.

---

# 8. WebRTC Signaling Workflow

The initial one-to-one connection workflow:

1. Participants are authenticated and admitted.
2. Both establish signaling connections.
3. An authorized peer creates an RTCPeerConnection.
4. The initiating peer creates an SDP offer.
5. The offer is transmitted through signaling.
6. The receiving peer processes the offer.
7. The receiving peer generates an SDP answer.
8. The answer is transmitted through signaling.
9. Both peers exchange ICE candidates.
10. ICE connectivity checks select a usable path.
11. A media connection is established if negotiation succeeds.

Refer to `signaling-sequence.mmd`.

ICE candidate exchange must account for candidates
arriving before the remote description is ready.

The implementation must queue such candidates
until they can be processed safely.

---

# 9. Security Architecture

Security is a core design requirement.

## 9.1 Authentication

- Cryptographically secure OTP generation.
- OTP expiration.
- Single-use admission credentials.
- Attempt limits.
- Secure verification.
- Protected session credentials.

## 9.2 Authorization

- Server-side permission validation.
- Host and participant role separation.
- Meeting membership verification.
- Session revocation.
- Protected signaling operations.

## 9.3 Transport Security

Public deployment must use HTTPS and secure
WebSocket connections.

WebRTC media transport uses its built-in
encryption mechanisms.

This does not automatically guarantee application-level
end-to-end confidentiality against every possible
media-server architecture.

## 9.4 Input Validation

- Validate request bodies.
- Validate identifiers.
- Reject malformed messages.
- Enforce payload size limits.
- Avoid trusting browser-provided permissions.

## 9.5 Security Logging

Record relevant events without recording:

- OTP values.
- Session tokens.
- Passwords.
- Private media content.
- Unnecessary personal information.

Security logs must have appropriate access controls
and retention policies.

---

# 10. Reliability Architecture

The application must handle:

- Unexpected network interruption.
- Signaling disconnection.
- WebRTC connection failure.
- Session expiration.
- Meeting termination.
- Duplicate connection attempts.

Recovery must be controlled and bounded.

The client may initiate recovery, but the backend
must validate current meeting and participant
authorization before restoring access.

Socket.IO connection recovery does not guarantee
WebRTC media recovery.

Both connection mechanisms require independent
state management.

---

# 11. Network Observability

The application will use browser WebRTC statistics
where available.

Measurements may include:

- Round-trip time.
- Jitter.
- Packet loss.
- Bitrate.
- Frames per second.
- Connection state.

Measurements must include their context and units.

Missing values must not be represented as zero.

The system will distinguish raw browser measurements
from application-derived quality indicators.

Performance benchmarks will document:

- Test hardware.
- Browser versions.
- Network conditions.
- Number of participants.
- Measurement duration.
- Measurement methodology.

---

# 12. Privacy and Data Retention

The MVP will not record meetings.

The application will collect only data necessary
for its operation and security.

Meeting metadata and audit-event retention
must be defined before deployment.

Participant sessions must expire or be revoked
according to application policy.

---

# 13. Testing Strategy

## 13.1 Unit Testing

Test individual business logic components.

Examples:

- OTP generation.
- OTP verification.
- Expiration.
- Meeting state transitions.
- Authorization rules.

## 13.2 Integration Testing

Test interactions between modules.

Examples:

- Authentication and database.
- Meeting creation and persistence.
- Admission and session creation.
- Signaling authorization.

## 13.3 End-to-End Testing

Use browser automation to test:

- Meeting creation.
- Participant admission.
- Invalid OTP rejection.
- Camera and microphone permissions.
- Meeting termination.

## 13.4 Network Failure Testing

Test:

- Disconnection.
- Reconnection.
- High latency.
- Packet loss.
- ICE negotiation failure.

Network tests must be reproducible and
their conditions documented.

---

# 14. Performance and Reliability Evaluation

The project will establish measurable baselines.

Key measurements:

- Successful connection establishment rate.
- Authentication success and rejection behaviour.
- Connection recovery time.
- Available network latency measurements.
- Packet loss and jitter.
- CPU and memory consumption.
- Application error rates.

No performance target will be presented as
an achieved result until it has been measured.

---

# 15. Deployment Strategy

## 15.1 Development

The initial environment is local Windows 11.

The frontend, backend and SQLite database
will run locally.

## 15.2 Demonstration

The initial demonstration will use two browser
instances or two devices on a suitable network.

Direct peer connectivity will be tested first.

TURN relay functionality will be evaluated
separately.

## 15.3 Production Considerations

Public deployment requires evaluation of:

- HTTPS.
- Secure secrets management.
- TURN availability.
- Firewall configuration.
- Database backups.
- Resource limits.
- Logging and monitoring.
- Privacy and retention.
- Service availability.

No unlimited free production infrastructure
is assumed.

A complete local demonstration remains mandatory.

---

# 16. Architectural Decisions

Initial decisions:

| ADR | Decision |
|---|---|
| ADR-001 | Modular monolith |
| ADR-002 | WebRTC for media |
| ADR-003 | Socket.IO for signaling |
| ADR-004 | SQLite for persistence |

These decisions are provisional and may be
revisited when implementation evidence
justifies a change.

---

# 17. Definition of Done

A feature is considered complete only when:

1. Its requirement is documented.
2. Implementation is complete.
3. Error cases are addressed.
4. Relevant tests pass.
5. Security implications are reviewed.
6. Documentation is updated.
7. Changes are committed to Git.
8. The feature can be demonstrated.

---

# 18. References

- WebRTC API:
  https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API

- Socket.IO:
  https://socket.io/docs/v4/

- WebRTC Statistics:
  https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/getStats

- ICE Standard:
  https://www.rfc-editor.org/rfc/rfc8445

- OWASP Cheat Sheet Series:
  https://cheatsheetseries.owasp.org/

- SQLite Documentation:
  https://www.sqlite.org/docs.html

- TypeScript Documentation:
  https://www.typescriptlang.org/docs/

---

**End of Document**

**Next Stage:** Architecture Review and Computer
Networking Foundations.
