
# ADR-002: Use WebRTC for Real-Time Media Communication

## Status

Accepted for initial implementation.

## Date

2026-12-08

## Context

SentinelMeet requires browser-based real-time
audio and video communication.

The system must support:

- Microphone access.
- Camera access.
- Real-time media transmission.
- Peer connection establishment.
- Network connectivity negotiation.
- Connection state monitoring.
- Connection recovery.

We need a technology that supports real-time
communication directly within modern browsers.

## Decision

We will use WebRTC for audio and video communication.

The browser's native WebRTC APIs will be used.

Important APIs include:

- navigator.mediaDevices.getUserMedia()
- RTCPeerConnection
- RTCSessionDescription
- RTCIceCandidate
- RTCPeerConnection.getStats()

For the initial MVP, we will implement
one-to-one peer-to-peer communication.

## Alternatives Considered

### 1. WebRTC

Advantages:
- Browser-native APIs.
- Real-time audio/video capabilities.
- Supports peer-to-peer communication.
- Supports ICE connectivity mechanisms.
- Provides media encryption mechanisms.
- No mandatory paid SDK.

Disadvantages:
- Complex connection negotiation.
- NAT traversal challenges.
- TURN infrastructure may be required.
- Browser differences require testing.
- Group conferencing requires additional architecture.

### 2. WebSocket-Based Media Transport

Advantages:
- Persistent bidirectional communication.
- Useful for application messaging.

Disadvantages:
- Not a replacement for WebRTC media transport.
- Requires designing media handling and transport.
- Does not provide WebRTC's complete media stack.

### 3. Paid Video Communication SDKs

Advantages:
- May provide managed infrastructure.
- May simplify integration.
- May provide additional conferencing capabilities.

Disadvantages:
- Potential subscription or usage charges.
- Vendor dependency.
- Possible free-tier limitations.
- Less direct exposure to WebRTC internals.

## Decision Rationale

WebRTC provides the browser-native media
communication capabilities required by SentinelMeet.

It also creates opportunities to learn:

- Computer networking.
- NAT traversal.
- ICE.
- STUN.
- TURN.
- SDP negotiation.
- Real-time media statistics.
- Connection state management.

## Consequences

### Positive

- No mandatory paid video SDK.
- Direct exposure to real-time communication.
- Strong networking learning opportunities.
- Browser-native media APIs.
- Suitable for one-to-one conferencing.

### Negative

- Connection establishment is complex.
- Direct peer connectivity is not always possible.
- TURN relay infrastructure may be needed.
- Peer-to-peer mesh does not scale efficiently
  for larger meetings.

## Security Considerations

- Use secure browser contexts.
- Validate meeting authorization before signaling.
- Protect signaling messages.
- Do not trust client-side permissions.
- Understand the difference between transport
  encryption and end-to-end encryption.
- Avoid recording media in the MVP.

## Implementation Guidelines

- Acquire media using browser permission APIs.
- Establish RTCPeerConnection instances.
- Exchange SDP through the signaling module.
- Exchange ICE candidates.
- Monitor connection state.
- Handle failed negotiation.
- Collect relevant WebRTC statistics.

## Reconsideration Conditions

Reconsider the media architecture if:

- Group conferencing becomes a core requirement.
- Media relay infrastructure becomes necessary.
- Server-side recording is required.
- Advanced media routing becomes necessary.

An SFU-based architecture may then be evaluated.

## References

- https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API
- https://www.rfc-editor.org/rfc/rfc8445
- https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection

---

**Decision Owner:** SentinelMeet Project Developer
