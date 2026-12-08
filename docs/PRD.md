# SentinelMeet
## Product Requirements Document (PRD)

**Document version:** 0.1  
**Status:** Initial Draft  
**Product category:** Real-Time Communication / Full-Stack Engineering  
**Development model:** Local-first, zero-cost, open-source toolchain  
**Primary platform:** Web application  
**Initial scope:** One-to-one video conferencing  
**Project owner:** Student Developer / Product Engineer

---

# 1. Executive Summary

SentinelMeet is a security-first, fault-tolerant, browser-based real-time collaboration platform.

The application aims to solve four interconnected engineering challenges:

1. Securely controlling who can enter a meeting.
2. Establishing real-time audio/video communication.
3. Maintaining communication during network instability.
4. Making security and network behaviour observable and measurable.

Unlike a conventional video conferencing clone, SentinelMeet emphasizes security engineering, networking fundamentals, reliability engineering and system observability.

The initial release will provide one-to-one video conferencing with OTP-based admission, meeting permissions, WebRTC connectivity, connection-state management and basic diagnostics.

Advanced functionality will be introduced incrementally after the MVP has been validated.

# 2. Problem Statement

Conventional beginner-level video conferencing projects frequently demonstrate only the happy path:

- Create a meeting.
- Share a meeting ID.
- Join a meeting.
- Start a video call.

However, a real-time communication system must address additional engineering challenges:

- Unauthorized meeting access.
- Expired or reused authentication credentials.
- Concurrent participant requests.
- Unreliable internet connectivity.
- Connection interruption and recovery.
- Network quality degradation.
- Session lifecycle management.
- Privacy and security event handling.

SentinelMeet aims to make these challenges explicit engineering requirements rather than treating them as optional enhancements.

# 3. Product Goals

## 3.1 Primary goals

G1. Provide controlled, OTP-based meeting admission.

G2. Establish reliable browser-based real-time audio/video communication.

G3. Prevent unauthorized access to meeting resources.

G4. Handle unexpected participant disconnections.

G5. Provide visibility into connection quality and failure conditions.

G6. Demonstrate measurable software security and reliability practices.

G7. Maintain a reproducible development environment using free and open-source tools.

## 3.2 Non-goals

The initial project will NOT attempt to:

- Replace commercial platforms such as Zoom or Microsoft Teams.
- Support unlimited concurrent participants.
- Provide enterprise-grade global media infrastructure.
- Offer cloud recording or transcription.
- Implement paid SMS or email delivery.
- Provide production-grade end-to-end encryption without a separately designed and verified protocol.
- Introduce AI features without a clearly validated use case.
- Implement microservices solely to demonstrate architectural complexity.

# 4. Target Users and Personas

## Persona A: Meeting Host

**Needs:**
- Create a meeting.
- Invite participants.
- Generate admission credentials.
- Approve or reject access.
- Remove participants.
- End the meeting.

**Pain points:**
- Unauthorized entry.
- Uncontrolled meeting access.
- Difficulty managing participants.

## Persona B: Meeting Participant

**Needs:**
- Request meeting access.
- Verify admission credentials.
- Join a meeting.
- Control camera and microphone.
- Recover after connectivity problems.

**Pain points:**
- Failed authentication.
- Unclear connection status.
- Unexpected disconnections.

## Persona C: System Operator / Developer

**Needs:**
- Inspect security events.
- Understand connection failures.
- Monitor network statistics.
- Investigate application errors.
- Evaluate performance.

**Pain points:**
- Insufficient diagnostics.
- Difficult-to-reproduce network failures.
- Lack of measurable reliability evidence.

# 5. Functional Requirements

Functional requirements describe what the system must do.

## FR-01: User and Meeting Management

- The system shall allow a host to create a meeting.
- Each meeting shall have a unique identifier.
- The system shall maintain meeting lifecycle states.
- A host shall be able to end an active meeting.
- Ended or expired meetings shall reject new admission requests.

## FR-02: OTP-Based Admission

- The host shall be able to generate participant admission credentials.
- The system shall generate credentials using a cryptographically secure random generator.
- Credentials shall have a configurable expiration period.
- Credentials shall be single-use by default.
- Verification attempts shall be rate-limited.
- Reused, expired or invalid credentials shall be rejected.
- Plaintext OTP values shall not be stored in the database.
- OTPs and other secrets shall never appear in application logs.

## FR-03: Authorization

- The system shall distinguish hosts from participants.
- Participants shall not be able to perform host-only operations.
- The server shall independently validate authorization for protected operations.
- The host shall be able to remove a participant.
- Revoked participants shall not retain authorization to perform meeting operations.

## FR-04: Real-Time Communication

- Authorized participants shall be able to establish audio/video communication.
- The browser shall request camera and microphone permissions.
- Users shall be able to mute/unmute their microphones.
- Users shall be able to enable/disable their cameras.
- The application shall display participant connection states.
- The system shall handle WebRTC negotiation failures.

## FR-05: Session Management

- The system shall track participant session states.
- Unexpected disconnections shall be detected.
- Reconnection attempts shall be bounded and controlled.
- Duplicate active participant sessions shall be prevented or explicitly resolved.
- Ended meetings shall invalidate associated admission and session permissions.

## FR-06: Network Diagnostics

- The application shall collect available WebRTC connection statistics.
- The application shall display connection quality indicators.
- Diagnostics shall include available measurements such as RTT, jitter, packet loss and bitrate.
- Missing or unavailable measurements shall not be misrepresented as zero.
- Diagnostics shall distinguish measured data from estimated or derived values.

## FR-07: Security Event Monitoring

- The system shall record relevant security events.
- Events may include failed admission, successful admission, access revocation and meeting termination.
- Logs shall avoid sensitive authentication data.
- Access to security logs shall be restricted.

# 6. Non-Functional Requirements

Non-functional requirements define how well the application must operate.

## NFR-01: Security

- Follow secure development practices.
- Use HTTPS for non-local deployment.
- Validate untrusted inputs on the server.
- Protect authentication endpoints against brute-force attempts.
- Apply secure session management.
- Avoid storing plaintext credentials.
- Follow applicable OWASP security guidance.

## NFR-02: Reliability

- The application shall handle unexpected network interruptions.
- Failed operations shall produce meaningful errors.
- Reconnection attempts shall not create duplicate sessions.
- Meeting state shall remain consistent across participant events.

## NFR-03: Performance

- The interface shall provide feedback during connection establishment.
- The system shall measure connection setup and recovery times.
- Performance results shall be documented with test conditions.
- No universal latency guarantee shall be claimed without controlled testing.

## NFR-04: Maintainability

- Use modular architecture.
- Separate presentation, application logic and persistence responsibilities.
- Apply SOLID principles where appropriate.
- Use TypeScript for application type safety.
- Maintain consistent coding standards.
- Document significant architectural decisions.

## NFR-05: Accessibility

- Support keyboard navigation.
- Provide visible focus indicators.
- Use accessible labels for controls.
- Provide text indicators for connection states.
- Avoid communicating status through colour alone.

## NFR-06: Privacy

- Collect only necessary information.
- Do not record conversations in the MVP.
- Avoid logging OTPs, tokens or private meeting content.
- Define meeting and security-event retention policies.
- Provide clear permission and privacy information.

# 7. MVP Scope

The MVP will support:

1. Meeting creation.
2. Unique meeting identifiers.
3. OTP generation and validation.
4. Participant admission.
5. Host and participant authorization.
6. One-to-one audio/video calling.
7. Microphone and camera controls.
8. Meeting termination.
9. Basic connection-state handling.
10. Basic WebRTC diagnostics.
11. Security event logging.
12. Automated testing of critical workflows.

The MVP will prioritize correctness, security and understandable architecture over feature quantity.

# 8. Future Enhancements

## Release 1.1
- Waiting room.
- Host admission approval.
- Participant removal.
- Improved session recovery.

## Release 1.2
- Network Failure Laboratory.
- Controlled latency and packet-loss testing.
- Adaptive video quality experiments.
- Detailed WebRTC statistics dashboard.

## Release 1.3
- Group conferencing exploration.
- Advanced authorization policies.
- Expanded observability.
- Reliability benchmark automation.

Future releases will be prioritized based on implementation feasibility and demonstrated value.

# 9. Acceptance Criteria

The MVP will be considered functionally complete when:

AC-01: A host can create a meeting successfully.

AC-02: An authorized participant can enter using a valid OTP.

AC-03: An expired OTP is rejected.

AC-04: A previously consumed OTP cannot be reused.

AC-05: Unauthorized participants cannot access protected meeting operations.

AC-06: Two browser instances can establish an audio/video session in a supported test environment.

AC-07: Microphone and camera controls function correctly.

AC-08: Meeting termination prevents further authorized meeting activity.

AC-09: Unexpected disconnection is detected and recovery behaviour is tested.

AC-10: Relevant WebRTC diagnostics can be inspected.

AC-11: Critical application workflows have automated tests.

AC-12: Security-sensitive information is excluded from application logs.

# 10. Technology and Infrastructure Constraints

The project shall prioritize:

- Free and open-source development tools.
- Local development and testing.
- Browser-native WebRTC.
- Open-source backend libraries.
- Local relational database storage.
- Reproducible setup instructions.
- No mandatory paid cloud infrastructure.
- No mandatory paid third-party APIs.

External deployment, email delivery and TURN relay infrastructure must be evaluated independently before being introduced.

A fully functional local demonstration is a mandatory project deliverable.

# 11. Success Metrics

Success shall be measured using actual test evidence.

| Metric | Measurement |
|---|---|
| Authentication correctness | Positive and negative test results |
| OTP replay prevention | Replay test results |
| Unauthorized access prevention | Authorization test results |
| Connection establishment | Successful sessions / attempted sessions |
| Recovery time | Time from interruption to restored communication |
| Network quality | Available RTT, jitter, loss and bitrate |
| Resource consumption | CPU and memory during defined tests |
| Test coverage | Coverage report with meaningful assertions |

Targets will be finalized after establishing a baseline and documenting the test environment.

# 12. Risks and Mitigations

**Risk: Restrictive NAT and firewall conditions**

Mitigation: Study ICE, STUN and TURN. Test direct connectivity and document relay limitations.

**Risk: Free hosting restrictions**

Mitigation: Make local execution the primary demonstration environment.

**Risk: OTP abuse**

Mitigation: Rate limiting, expiry, single-use verification and secure random generation.

**Risk: Concurrent session inconsistencies**

Mitigation: Define server-authoritative session states and test concurrent operations.

**Risk: Excessive project scope**

Mitigation: Enforce MVP boundaries and deliver features incrementally.

**Risk: Sensitive data exposure**

Mitigation: Data minimization, secure logging and secret-management practices.

# 13. Engineering Principles

The implementation shall emphasize:

- SOLID principles.
- Separation of concerns.
- Least privilege.
- Secure by design.
- Privacy by design.
- Fail-safe defaults.
- Explicit state transitions.
- Idempotent operations where appropriate.
- Test-driven development for critical logic.
- Evidence-based performance optimization.
- Documented architectural trade-offs.

# 14. Definition of Done

A feature is not complete merely because it works once.

A feature is complete when:

1. Requirements are documented.
2. Implementation is complete.
3. Error conditions are handled.
4. Relevant tests pass.
5. Security implications are reviewed.
6. Code is documented where necessary.
7. Changes are committed to Git.
8. Relevant documentation is updated.

# 15. Open Product Decisions

The following decisions require validation before final architecture approval:

- Whether participants require individual identities or meeting-scoped guest identities.
- How hosts receive admission credentials.
- Whether waiting-room approval belongs in the first release.
- Maximum participant count for the initial group-conferencing expansion.
- Whether group media will use peer-to-peer mesh or an SFU architecture.
- How long security event logs should be retained.
- Whether the public deployment will remain optional.

These decisions must be evaluated using security, usability, resource and zero-cost constraints.

---

**Document status:** Initial PRD draft  
**Next stage:** Requirements review and system architecture design  
**Approval condition:** Requirements and acceptance criteria reviewed before implementation begins.