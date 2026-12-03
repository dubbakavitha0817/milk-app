# Functional and Non-Functional Requirements

**Document:** Functional and Non-Functional Requirements  
**Project Name:** Dairy Milk Collection and Live Vehicle Tracking System  
**Document Version:** 1.0  
**Status:** Initial Draft  
**Architecture Style:** Microservices Architecture  
**Backend:** Java 21, Spring Boot  
**Cloud Platform:** AWS  
**Target Client Platforms:** Web and Android

---

# 1. Introduction

## 1.1 Purpose

This document defines the functional and non-functional requirements of the Dairy Milk Collection and Live Vehicle Tracking System.

It describes the expected system behavior, business capabilities, performance expectations, security requirements, availability requirements, scalability requirements, and operational constraints.

These requirements will serve as the foundation for:

- High-Level Design (HLD)
- Low-Level Design (LLD)
- Microservices decomposition
- Database design
- API design
- Security architecture
- Infrastructure design
- Test strategy
- Performance and reliability testing

## 1.2 System Overview

The system will provide a centralized digital platform for managing the family dairy's daily milk collection operations.

The platform consists of:

1. Owner Web Dashboard
2. Driver Android Application
3. Milk Seller Android Application
4. Java Spring Boot microservices backend

The backend will use independently deployable services with clearly defined business responsibilities and data ownership.

## 1.3 User Roles

| Role | Application | Responsibilities |
|---|---|---|
| Owner/Admin | Web | Manage dairy operations |
| Driver | Android | Execute assigned collection trips |
| Seller | Android | Track vehicle and view collection records |

---

# 2. Functional Requirements

Functional requirements define what the system must do.

Each requirement has a unique identifier to support traceability between requirements, design, implementation and testing.

## 2.1 Authentication and Authorization

**FR-AUTH-001:** The system shall provide secure login for Owner, Driver and Seller users.

**FR-AUTH-002:** The system shall authenticate users using their registered credentials.

**FR-AUTH-003:** The system shall issue access tokens after successful authentication.

**FR-AUTH-004:** The system shall support token refresh and logout.

**FR-AUTH-005:** The system shall enforce role-based access control.

**FR-AUTH-006:** The system shall prevent users from accessing resources belonging to other unauthorized users.

**FR-AUTH-007:** The system shall support account activation and deactivation.

**FR-AUTH-008:** The system shall record relevant authentication and authorization failures.

**Acceptance criteria:**
- An owner can access owner-specific functionality.
- A driver can access only assigned trips.
- A seller can access only their own profile and collection records.
- Expired or invalid tokens cannot access protected APIs.

## 2.2 Seller Management

**FR-SELL-001:** The owner shall be able to register a new milk seller.

**FR-SELL-002:** The system shall generate or assign a unique seller code.

**FR-SELL-003:** The owner shall be able to update seller details.

**FR-SELL-004:** The owner shall be able to maintain seller contact information.

**FR-SELL-005:** The owner shall be able to register and update seller pickup locations.

**FR-SELL-006:** The owner shall be able to activate or deactivate a seller.

**FR-SELL-007:** The owner shall be able to search sellers using seller code or name.

**FR-SELL-008:** The system shall maintain seller information required by route and collection operations.

**Acceptance criteria:**
- Seller codes must not be duplicated.
- An inactive seller cannot be added to a new collection route.
- Seller location coordinates must be validated.
- Seller records must not be accessible to unauthorized users.

## 2.3 Driver and Vehicle Management

**FR-FLEET-001:** The owner shall be able to register drivers.

**FR-FLEET-002:** The owner shall be able to update driver information.

**FR-FLEET-003:** The owner shall be able to register vehicles.

**FR-FLEET-004:** The owner shall be able to update vehicle information.

**FR-FLEET-005:** The owner shall be able to assign a driver to a vehicle.

**FR-FLEET-006:** The system shall maintain driver-vehicle assignment history.

**FR-FLEET-007:** The system shall prevent conflicting active vehicle assignments.

**FR-FLEET-008:** The system shall allow the owner to deactivate drivers and vehicles.

**Acceptance criteria:**
- A vehicle cannot have conflicting active trip assignments.
- A driver cannot execute an unauthorized trip.
- Historical assignments must remain available for audit and reporting.

## 2.4 Route Management

**FR-ROUTE-001:** The owner shall be able to create a pickup route.

**FR-ROUTE-002:** The owner shall be able to add sellers to a route.

**FR-ROUTE-003:** The owner shall be able to remove sellers from a route.

**FR-ROUTE-004:** The owner shall be able to configure pickup sequence numbers.

**FR-ROUTE-005:** The owner shall be able to reorder route stops.

**FR-ROUTE-006:** The owner shall be able to configure route start and end locations.

**FR-ROUTE-007:** The system shall maintain route versions.

**FR-ROUTE-008:** The system shall validate route changes before saving.

**FR-ROUTE-009:** The system shall preserve historical trip route information.

**FR-ROUTE-010:** The system shall communicate applicable route changes to affected trips.

**Acceptance criteria:**
- A route cannot contain duplicate sequence numbers.
- A route cannot contain invalid or inactive sellers.
- A newly created trip shall retain a snapshot of its assigned route stops.
- Changes to a route template shall not modify completed historical trips.

## 2.5 Trip Management

**FR-TRIP-001:** The owner shall be able to create daily collection trips.

**FR-TRIP-002:** The owner shall be able to select a configured route for a trip.

**FR-TRIP-003:** The owner shall be able to assign a driver and vehicle.

**FR-TRIP-004:** The system shall maintain the trip's route-stop snapshot.

**FR-TRIP-005:** The driver shall be able to view assigned trip details.

**FR-TRIP-006:** The driver shall be able to start an assigned trip.

**FR-TRIP-007:** The driver shall be able to pause and resume an active trip.

**FR-TRIP-008:** The driver shall be able to complete an active trip.

**FR-TRIP-009:** The system shall maintain trip status and timestamps.

**FR-TRIP-010:** The system shall track pending, completed and unsuccessful pickup stops.

**FR-TRIP-011:** The driver shall provide a reason for an unsuccessful pickup.

**FR-TRIP-012:** The system shall prevent normal pickup operations after trip completion.

**FR-TRIP-013:** The system shall support two daily
collection sessions: Morning and Evening.

**FR-TRIP-014:** The owner shall be able to schedule
separate trips for Morning and Evening sessions.

**FR-TRIP-015:** The system shall maintain independent
trip status and pickup progress for each session.

**FR-TRIP-016:** The system shall support assigning
the same driver and vehicle to Morning and Evening
collection trips on the same collection date.

**FR-TRIP-017:** The system shall maintain separate
trip records, statuses, and pickup progress for
Morning and Evening sessions, even when the driver
and vehicle are the same.

**Acceptance criteria:**
- Only an authorized driver can start an assigned trip.
- A trip cannot be started before it is assigned.
- A completed trip cannot be restarted through normal driver operations.
- Trip status transitions must follow the defined state machine.

## 2.6 GPS Tracking and Live Vehicle Location

**FR-GPS-001:** The driver application shall capture the vehicle's GPS coordinates during an active trip, subject to device permissions and operating-system restrictions.

**FR-GPS-002:** The application shall target GPS updates approximately every 10 seconds during active tracking.

**FR-GPS-003:** The application shall send GPS coordinates to the backend.

**FR-GPS-004:** The backend shall validate incoming GPS updates against the driver's active trip and assignment.

**FR-GPS-005:** The system shall maintain the latest vehicle location.

**FR-GPS-006:** The system shall maintain GPS history for operational tracking and investigation.

**FR-GPS-007:** The owner shall be able to view active vehicle locations.

**FR-GPS-008:** A seller shall be able to view only the vehicle associated with their authorized active pickup trip.

**FR-GPS-009:** The system shall reject duplicate GPS events.

**FR-GPS-010:** Older GPS events shall not overwrite newer vehicle locations.

**FR-GPS-011:** The system shall identify stale GPS information.

**FR-GPS-012:** The driver application shall temporarily buffer GPS updates when network connectivity is unavailable.

**FR-GPS-013:** The driver application shall synchronize buffered GPS updates after connectivity is restored.

**Acceptance criteria:**
- GPS updates must be associated with an authorized trip.
- Invalid coordinates must be rejected.
- Duplicate events must not create duplicate GPS history records.
- An old buffered event must not replace a newer latest location.
- Stale locations must be clearly identified in the user interface.
- GPS tracking shall stop when the trip is completed or tracking is explicitly stopped.

## 2.7 ETA and Pickup Queue

**FR-ETA-001:** The system shall calculate estimated arrival time for upcoming pickup locations.

**FR-ETA-002:** ETA calculations shall use road-based travel information from the configured mapping provider.

**FR-ETA-003:** ETA calculations shall consider pending pickup stops.

**FR-ETA-004:** The seller shall be able to view approximate distance to the approaching vehicle.

**FR-ETA-005:** The seller shall be able to view their pickup sequence position.

**FR-ETA-006:** The system shall refresh ETA when relevant vehicle location or route information changes.

**FR-ETA-007:** The system shall handle unavailable or failed mapping-provider responses.

**Acceptance criteria:**
- ETA must not be calculated solely using straight-line distance.
- Completed stops must not be counted as pending pickups.
- The user interface must distinguish unavailable ETA from a valid ETA.
- Cached ETA information must not be presented as a guaranteed arrival time.

## 2.8 Milk Collection Management

**FR-COL-001:** The driver shall be able to record milk collection against an authorized seller and trip stop.

**FR-COL-002:** The system shall record collection date and time.

**FR-COL-003:** The system shall capture milk quantity.

**FR-COL-004:** The system shall support milk type.

**FR-COL-005:** The system may capture fat percentage and SNF.

**FR-COL-006:** The system may calculate the collection amount using configured rates.

**FR-COL-007:** The system shall maintain seller-wise collection history.

**FR-COL-008:** The owner shall be able to view daily collection reports.

**FR-COL-009:** The owner shall be able to view seller-wise collection reports.

**FR-COL-010:** The system shall prevent duplicate collection submissions.

**FR-COL-011:** The system shall maintain audit information for collection corrections.

**FR-COL-012:** Each milk collection record shall be
associated with a collection session (Morning or Evening).

**FR-COL-013:** The owner shall be able to view
Morning and Evening collection reports separately.

**FR-COL-014:** The system shall support seller-wise
daily collection summaries combining both sessions.

**Acceptance criteria:**
- Collection quantity must be greater than zero.
- A collection must reference a valid seller and trip stop.
- Duplicate submissions must not create duplicate collection records.
- Collection corrections must be traceable.

## 2.9 Notifications

**FR-NOT-001:** The system shall notify relevant users when a trip starts.

**FR-NOT-002:** The system shall support vehicle approaching notifications.

**FR-NOT-003:** The system shall notify drivers about applicable route changes.

**FR-NOT-004:** The system shall notify owners about relevant operational failures.

**FR-NOT-005:** The system shall maintain notification delivery status.

**FR-NOT-006:** The system shall support push notifications through Firebase Cloud Messaging.

**Acceptance criteria:**
- Notifications must be sent only to authorized recipients.
- Notification delivery failures shall not cause the underlying business transaction to fail.
- Failed notifications shall be eligible for retry according to configured policies.

## 2.10 Reporting and Dashboard

**FR-REP-001:** The owner shall be able to view a daily operational dashboard.

**FR-REP-002:** The dashboard shall display active and completed trips.

**FR-REP-003:** The dashboard shall display completed and pending pickups.

**FR-REP-004:** The owner shall be able to view vehicle tracking information.

**FR-REP-005:** The owner shall be able to view daily milk collection totals.

**FR-REP-006:** The owner shall be able to view seller-wise collection history.

**FR-REP-007:** The system shall support date-based reporting.

---

# 3. Non-Functional Requirements

Non-functional requirements define how well the system must operate.

The following targets are initial design targets for the pilot and must be validated through testing.

## 3.1 Performance

| ID | Requirement | Initial Target |
|---|---|---|
| NFR-PERF-001 | Normal API response time | p95 under 500 ms |
| NFR-PERF-002 | Normal API response time | p99 under 1 second |
| NFR-PERF-003 | GPS ingestion response time | p95 under 1 second |
| NFR-PERF-004 | Latest location retrieval | p95 under 300 ms |
| NFR-PERF-005 | ETA calculation | p95 under 5 seconds, excluding exceptional provider outages |
| NFR-PERF-006 | WebSocket update delivery | Target under 2 seconds after backend acceptance |

These targets exclude exceptional third-party service outages and should be measured under a defined representative test load.

## 3.2 Scalability

**NFR-SCALE-001:** The system shall support at least 5 simultaneously active collection vehicles in the initial pilot.

**NFR-SCALE-002:** The system shall support approximately 20 concurrent application users in the initial pilot.

**NFR-SCALE-003:** The system shall support an initial target of approximately 0.5 GPS updates per second for 5 vehicles reporting every 10 seconds.

**NFR-SCALE-004:** Backend services shall be independently deployable and capable of scaling independently.

**NFR-SCALE-005:** The system shall support adding vehicles, sellers, drivers and routes without major architectural redesign.

**NFR-SCALE-006:** The GPS tracking service shall support horizontal scaling when required.

**NFR-SCALE-007:** The system shall avoid unnecessary synchronous dependencies between services.

## 3.3 Availability and Reliability

**NFR-AVAIL-001:** The initial pilot shall target 99.5% monthly backend availability, excluding planned maintenance.

**NFR-AVAIL-002:** Failure of the notification service shall not prevent trip creation or milk collection.

**NFR-AVAIL-003:** Temporary GPS network failures shall not permanently lose buffered location updates.

**NFR-AVAIL-004:** The system shall handle temporary unavailability of external mapping services.

**NFR-AVAIL-005:** Critical business operations shall provide appropriate retry and failure handling.

**NFR-AVAIL-006:** The system shall detect service failures through health checks and monitoring.

**NFR-AVAIL-007:** Duplicate requests and message redelivery shall not create duplicate business transactions.

## 3.4 Security

**NFR-SEC-001:** All external API communication shall use HTTPS.

**NFR-SEC-002:** User authentication shall use secure token-based authentication.

**NFR-SEC-003:** The system shall enforce role-based and resource-level authorization.

**NFR-SEC-004:** Passwords shall be stored using an appropriate one-way password hashing algorithm.

**NFR-SEC-005:** Secrets, passwords and API keys shall not be stored in source code or Docker images.

**NFR-SEC-006:** Sensitive configuration shall be managed through AWS Secrets Manager or an equivalent secure configuration mechanism.

**NFR-SEC-007:** Service-to-service communication shall be authenticated and authorized.

**NFR-SEC-008:** The system shall validate and sanitize external input.

**NFR-SEC-009:** Sensitive information shall be encrypted at rest.

**NFR-SEC-010:** GPS and seller information shall only be accessible to authorized users.

**NFR-SEC-011:** Security-sensitive operations shall be auditable.

**NFR-SEC-012:** Access tokens and refresh tokens shall have appropriate expiry and revocation policies.

## 3.5 Data Integrity and Consistency

**NFR-DATA-001:** Each service shall own and manage its business data.

**NFR-DATA-002:** Services shall not directly access another service's database tables.

**NFR-DATA-003:** Critical business data shall be persisted reliably.

**NFR-DATA-004:** Collection records shall maintain valid references to the relevant seller and trip information.

**NFR-DATA-005:** The system shall prevent duplicate collection submissions through idempotency and database constraints.

**NFR-DATA-006:** GPS updates shall be processed using timestamp and sequence validation.

**NFR-DATA-007:** Asynchronous business events shall support duplicate detection and idempotent consumption.

**NFR-DATA-008:** Cross-service workflows shall support eventual consistency and recovery from partial failures.

**NFR-DATA-009:** Critical database updates and corresponding event publication shall use a reliable event-publishing approach, such as the Transactional Outbox pattern.

## 3.6 Offline Capability

**NFR-OFFLINE-001:** The driver application shall temporarily store GPS updates locally when network connectivity is unavailable.

**NFR-OFFLINE-002:** The driver application shall retry synchronization when connectivity is restored.

**NFR-OFFLINE-003:** Buffered GPS events shall preserve their original capture timestamps and event identifiers.

**NFR-OFFLINE-004:** Duplicate synchronization attempts shall not create duplicate GPS records.

**NFR-OFFLINE-005:** The system shall distinguish live location updates from delayed synchronized updates.

**NFR-OFFLINE-006:** Critical collection submissions shall provide clear synchronization status to the driver.

## 3.7 Maintainability and Extensibility

**NFR-MAINT-001:** Backend services shall follow consistent coding standards.

**NFR-MAINT-002:** Services shall expose documented REST APIs.

**NFR-MAINT-003:** Service interfaces shall be versioned where necessary.

**NFR-MAINT-004:** Business logic shall be separated from infrastructure concerns.

**NFR-MAINT-005:** The system shall support automated unit and integration testing.

**NFR-MAINT-006:** Each service shall be independently buildable and deployable.

**NFR-MAINT-007:** Configuration shall be externalized from application binaries.

## 3.8 Observability and Monitoring

**NFR-OBS-001:** Each service shall expose health-check endpoints.

**NFR-OBS-002:** Services shall produce structured application logs.

**NFR-OBS-003:** Logs shall include correlation identifiers for distributed request tracing.

**NFR-OBS-004:** The system shall collect service-level metrics.

**NFR-OBS-005:** Distributed traces shall support investigation of cross-service requests.

**NFR-OBS-006:** The system shall monitor API errors, latency and throughput.

**NFR-OBS-007:** The GPS tracking service shall monitor location freshness and ingestion failures.

**NFR-OBS-008:** Kafka consumer lag and processing failures shall be monitored.

## 3.9 Backup and Disaster Recovery

**NFR-DR-001:** Production databases shall have automated backups.

**NFR-DR-002:** Database backups shall be stored securely.

**NFR-DR-003:** The initial pilot shall target a Recovery Point Objective (RPO) of 15 minutes, subject to the selected database backup and recovery configuration.

**NFR-DR-004:** The initial pilot shall target a Recovery Time Objective (RTO) of 4 hours.

**NFR-DR-005:** Database restoration shall be tested periodically.

**NFR-DR-006:** Recovery procedures shall be documented.

## 3.10 Data Retention and Privacy

**NFR-PRIV-001:** The system shall retain operational collection records according to the family's business and applicable legal requirements.

**NFR-PRIV-002:** GPS history shall have a configurable retention period. The initial proposal is 90 days.

**NFR-PRIV-003:** Access to historical GPS information shall be restricted to authorized users.

**NFR-PRIV-004:** User and location information shall not be exposed through public APIs.

**NFR-PRIV-005:** Personal information shall be excluded from application logs wherever possible.

---

# 4. Initial Workload and Capacity Assumptions

The following assumptions are used for initial capacity planning.

| Parameter | Initial Assumption |
|---|---:|
| Active collection vehicles | 5 |
| GPS update target | Every 10 seconds |
| Collection duration | 10 hours per day |
| GPS updates per minute per vehicle | 6 |
| GPS updates per vehicle per day | 3,600 |
| Total GPS updates per day | 18,000 |
| Total GPS updates per month (30 days) | 540,000 |
| Concurrent application users | Approximately 20 |

### GPS Volume Calculation

For one vehicle:

10 hours × 60 minutes × 6 updates = 3,600 updates/day.

For five vehicles:

5 × 3,600 = 18,000 updates/day.

For 30 days:

18,000 × 30 = 540,000 updates/month.

These estimates exclude retries and additional GPS events generated during synchronization.

---

# 5. Requirement Priority

Requirements shall be prioritized to support phased implementation.

| Priority | Meaning |
|---|---|
| P0 | Essential for initial working system |
| P1 | Important for operational completeness |
| P2 | Enhancement for future releases |

Initial priority proposal:

| Capability | Priority |
|---|---|
| Authentication and authorization | P0 |
| Seller management | P0 |
| Driver and vehicle management | P0 |
| Route management | P0 |
| Trip management | P0 |
| GPS tracking | P0 |
| Live location display | P0 |
| Milk collection recording | P0 |
| Basic ETA | P1 |
| Push notifications | P1 |
| Advanced reporting | P1 |
| Advanced route optimization | P2 |
| Predictive analytics | P2 |

---

# 6. Acceptance and Validation Strategy

The system shall be validated using the following test categories.

| Test Type | Purpose |
|---|---|
| Unit Testing | Validate individual business logic |
| Integration Testing | Validate service and database interactions |
| API Testing | Validate REST contracts and authorization |
| Contract Testing | Validate service communication compatibility |
| End-to-End Testing | Validate complete business workflows |
| Performance Testing | Validate latency and throughput targets |
| Load Testing | Validate behavior under expected workload |
| Resilience Testing | Validate behavior during service failures |
| Security Testing | Validate authentication and authorization |
| Recovery Testing | Validate backup and restore procedures |

Tools planned:

- JUnit 5
- Mockito
- Testcontainers
- WireMock
- REST Assured
- k6 or JMeter
- SonarQube
- OWASP security testing tools

---

# 7. Dependencies and External Integrations

| Integration | Purpose |
|---|---|
| Google Maps SDK | Display maps in applications |
| Google Routes API | Road distance and ETA calculation |
| Firebase Cloud Messaging | Push notifications |
| AWS | Application hosting and managed infrastructure |
| Apache Kafka | Asynchronous service communication |

External integrations shall be isolated behind appropriate service interfaces to reduce coupling.

---

# 8. Requirement Traceability

Requirements shall be traceable across the project lifecycle.

Example:

| Requirement | Design Component | Implementation Component | Test |
|---|---|---|---|
| FR-GPS-003 | GPS ingestion flow | GPS Tracking Service | GPS API test |
| FR-GPS-008 | Seller authorization flow | Identity and GPS services | Authorization test |
| FR-TRIP-004 | Trip-stop snapshot | Trip Service | Trip integration test |
| FR-COL-010 | Idempotent collection submission | Collection Service | Duplicate request test |
| NFR-PERF-001 | API performance design | Backend services | k6 performance test |
| NFR-DATA-009 | Transactional Outbox | Event-producing services | Outbox integration test |

The traceability matrix shall be updated as architecture and implementation evolve.

---

# 9. Open Questions and Decisions Pending

The following items require business confirmation before final implementation:

1. Should collection be recorded by the driver, owner, or both?
2. Should seller payments be calculated and tracked in the initial release?
3. What is the expected number of sellers during the first year?
4. What are the normal collection operating hours?
5. What should happen when a driver changes a route during an active trip?
6. How long should GPS history be retained?
7. Who can correct or approve milk collection records?
8. Should morning and evening collection be treated as separate trips?
9. Should collection records support different milk types and pricing rules?

---

**End of Document**
