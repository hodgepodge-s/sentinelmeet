
# ADR-003: Use Socket.IO for Real-Time Signaling

## Status

Accepted for initial implementation.

## Date

2026-12-08

## Context

WebRTC requires a signaling mechanism to exchange
connection negotiation information.

The signaling process must coordinate:

- Participant presence.
- SDP offers.
- SDP answers.
- ICE candidates.
- Meeting events.
- Connection coordination.

WebRTC does not define a mandatory signaling
transport or provide a complete signaling server.

SentinelMeet therefore requires a separate
real-time communication mechanism.

## Decision

We will use Socket.IO for signaling and
real-time application events.

Socket.IO will run within the Node.js backend.

The signaling module will manage:

- Participant connections.
- Meeting-specific communication rooms.
- SDP offer exchange.
- SDP answer exchange.
- ICE candidate exchange.
- Participant join and leave events.
- Meeting termination notifications.

All sensitive signaling operations must
be validated by the backend.

## Alternatives Considered

### 1. Raw WebSocket API

Advantages:
- Standardized browser API.
- Full control over message formats.
- Lightweight protocol implementation.

Disadvantages:
- Requires more manual connection management.
- Reconnection logic must be implemented.
- Event acknowledgement mechanisms require custom work.
- Additional application-level infrastructure.

### 2. Socket.IO

Advantages:
- Event-based communication.
- Automatic reconnection support.
- Room functionality.
- Acknowledgements.
- Convenient client/server APIs.
- Suitable for the initial signaling requirements.

Disadvantages:
- Additional library overhead.
- Uses its own protocol rather than raw WebSocket alone.
- Server and client compatibility must be maintained.
- Reconnection does not guarantee application-state recovery.

### 3. HTTP Polling

Advantages:
- Simple request-response model.
- Widely supported.

Disadvantages:
- Less suitable for frequent real-time events.
- Repeated requests introduce overhead.
- More complicated event coordination.

## Decision Rationale

Socket.IO provides useful real-time application
communication features without requiring us to
implement every connection-management feature
from scratch.

It allows us to focus on understanding signaling
and WebRTC negotiation.

## Consequences

### Positive

- Clear event-driven communication.
- Convenient meeting-room coordination.
- Acknowledgement support.
- Reconnection support.
- Straightforward integration with Node.js.

### Negative

- Additional protocol and library dependency.
- Application-level state synchronization remains necessary.
- Socket.IO reconnection does not automatically
  restore WebRTC media.
- Scaling across multiple backend instances
  may eventually require shared infrastructure.

## Security Requirements

- Authenticate signaling connections.
- Authorize every sensitive event.
- Validate sender and recipient.
- Verify meeting membership.
- Reject unauthorized room access.
- Validate event payloads.
- Apply rate limits where appropriate.
- Avoid logging credentials or sensitive media data.

## Implementation Guidelines

Use explicit event names.

Initial event groups:

### Meeting Events
- meeting:join
- meeting:leave
- meeting:ended

### Signaling Events
- signal:offer
- signal:answer
- signal:ice-candidate

### Participant Events
- participant:joined
- participant:left
- participant:removed

Event names and payload schemas will be finalized
in the signaling API specification.

## Reconsideration Conditions

Reconsider the signaling mechanism if:

- Custom protocol requirements emerge.
- Raw WebSocket provides measurable benefits.
- Distributed signaling infrastructure becomes necessary.
- Operational evidence identifies a significant limitation.

## References

- https://socket.io/docs/v4/
- https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API
- https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API

---

**Decision Owner:** SentinelMeet Project Developer
