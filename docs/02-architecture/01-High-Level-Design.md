# High-Level Design (HLD)
## Dairy Milk Collection and Live Vehicle Tracking System

**Document Version:** 1.1  
**Status:** Proposed Architecture – Business Decisions Finalized  
**Architecture Style:** Microservices and Event-Driven Architecture  
**Backend:** Java 21, Spring Boot 3.x  
**Cloud Platform:** AWS

---

## 1. Introduction

### 1.1 Purpose

This document describes the high-level architecture of the Dairy Milk Collection and Live Vehicle Tracking System.

The system supports a single family dairy business that collects milk from multiple sellers through scheduled morning and evening vehicle trips.

It provides:

- Seller, driver and vehicle management.
- Route and trip scheduling.
- Morning and evening milk collection.
- Live vehicle tracking and estimated arrival time.
- Milk collection amount calculation.
- Seller payment and outstanding balance tracking.
- Collection reports and operational monitoring.

### 1.2 Scope

This HLD defines the system components, microservice boundaries, communication patterns, data ownership, core workflows, security, reliability and proposed AWS deployment.

It is a logical architecture. Detailed database schemas, API contracts, event schemas and infrastructure configurations will be defined in the LLD and subsequent design documents.

### 1.3 Architecture Goals

1. Independently deployable business services.
2. Clear ownership of business capabilities and data.
3. Reliable milk collection and payment tracking.
4. Real-time vehicle location updates.
5. Secure access based on user roles.
6. Resilience against temporary network and service failures.
7. Horizontal scalability within the expected initial capacity.
8. Maintainability, auditability and observability.

---

## 2. Business Context and Confirmed Decisions

The initial system supports one family dairy business.

| Area | Confirmed decision |
|---|---|
| Dairy model | Single family dairy |
| Initial sellers | Up to 100 |
| Initial vehicles | Up to 5 |
| Collection sessions | MORNING and EVENING |
| Trip scheduling | Fixed morning and evening schedules |
| Driver and vehicle | Same driver and vehicle may be reused for both sessions if schedules do not overlap |
| Collection entry | Driver records collection using the mobile app |
| Collection correction | Owner only, with audit history |
| Payment | Calculate collection amounts and track payments and outstanding balances |
| GPS update target | Approximately every 10 seconds during active tracking |
| GPS history retention | 90 days |
| Active route changes | Not permitted; changes apply to future trips |
| ETA integration | Provider-independent routing interface |

The exact clock times for the two collection windows will be configured before implementation. The architecture does not assume unconfirmed clock times.

---

## 3. Architecture Overview

The application follows a microservices architecture.

The React web application and Flutter Android applications communicate with backend services through an API Gateway.

Each microservice owns its business logic and persistent data. REST APIs are used for synchronous interactions, while Kafka supports asynchronous event-driven communication.

Redis stores the latest vehicle location and short-lived cached data. PostgreSQL stores persistent business records and GPS history.

WebSocket provides live location updates to authorized clients.

### 3.1 High-Level Architecture Diagram

```mermaid
flowchart TB
    subgraph CLIENTS["Client Applications"]
        WEB["Owner Web Dashboard<br/>React"]
        DRIVER["Driver Mobile App<br/>Flutter Android"]
        SELLER["Seller Mobile App<br/>Flutter Android"]
    end

    subgraph EDGE["Application Entry"]
        ALB["Application Load Balancer"]
        GW["API Gateway<br/>Spring Cloud Gateway"]
    end

    subgraph SERVICES["Spring Boot Microservices"]
        AUTH["Identity Service"]
        SELL["Seller Service"]
        FLEET["Fleet Service"]
        ROUTE["Route Service"]
        TRIP["Trip Service"]
        GPS["GPS Tracking Service"]
        COL["Collection Service"]
        PAYMENT["Payment Service"]
        NOTIFY["Notification Service"]
    end

    subgraph PLATFORM["Supporting Infrastructure"]
        KAFKA["Apache Kafka"]
        REDIS["Redis"]
        DB[("PostgreSQL<br/>Service-owned databases")]
        WS["WebSocket"]
        FCM["Firebase Cloud Messaging"]
        ROUTING["Routing Provider Adapter"]
    end

    WEB --> ALB
    DRIVER --> ALB
    SELLER --> ALB
    ALB --> GW

    GW --> AUTH
    GW --> SELL
    GW --> FLEET
    GW --> ROUTE
    GW --> TRIP
    GW --> GPS
    GW --> COL
    GW --> PAYMENT

    AUTH --> DB
    SELL --> DB
    FLEET --> DB
    ROUTE --> DB
    TRIP --> DB
    GPS --> DB
    COL --> DB
    PAYMENT --> DB
    NOTIFY --> DB

    TRIP <--> KAFKA
    GPS <--> KAFKA
    COL <--> KAFKA
    PAYMENT <--> KAFKA
    NOTIFY <--> KAFKA

    GPS --> REDIS
    GPS --> WS
    WS --> WEB
    WS --> SELLER

    NOTIFY --> FCM
    FCM --> DRIVER
    FCM --> SELLER

    ROUTING --> TRIP
```

*Note: The diagram represents logical relationships, not the physical number of database servers or deployed instances.*

### 3.2 Architecture Layers

| Layer | Components | Responsibility |
|---|---|---|
| Presentation | React, Flutter | User interaction |
| API Gateway | Spring Cloud Gateway | Routing, token validation, rate limiting |
| Business | Spring Boot microservices | Business operations |
| Messaging | Kafka | Asynchronous communication |
| Cache | Redis | Latest GPS location and short-lived cache |
| Persistence | PostgreSQL | Persistent business data |
| Real-time | WebSocket | Live location updates |
| Notification | Firebase Cloud Messaging | Push notifications |
| Routing integration | Provider adapter | Road-based travel time and distance |
| Infrastructure | AWS, Docker | Hosting and deployment |

---

## 4. Client Applications

### 4.1 Owner Web Dashboard

**Technology:** React

Responsibilities:

- Manage sellers and seller codes.
- Manage drivers and vehicles.
- Create and maintain route templates.
- Configure morning and evening collection windows.
- Schedule trips and assign drivers and vehicles.
- Monitor active vehicle locations.
- View trip and pickup progress.
- View milk collection reports.
- Correct collection records with a mandatory reason.
- View seller collection amounts, payment history and outstanding balances.
- Record seller payments.

### 4.2 Driver Mobile Application

**Technology:** Flutter for Android

Responsibilities:

- Driver authentication.
- View assigned trip and route.
- View pickup sequence.
- Start and complete trips.
- Send GPS coordinates while tracking is active.
- Record milk collection at each pickup stop.
- Record failed pickup reasons.
- Temporarily store GPS samples and pending collection submissions when offline.
- Synchronize pending data after connectivity returns.

The driver can submit collection records but cannot correct an already recorded collection. Corrections are restricted to the Owner.

Android background location behavior depends on operating-system permissions, foreground-service requirements and battery restrictions. The approximately 10-second update interval is a target, not a guaranteed operating-system delivery interval.

### 4.3 Seller Mobile Application

**Technology:** Flutter for Android

Responsibilities:

- Seller authentication.
- View own collection history.
- View own collection amounts.
- View payment history and outstanding balance.
- View authorized active vehicle location.
- View estimated vehicle arrival time.
- View pickup sequence and queue position.
- Receive vehicle-arrival notifications.

A seller must only access their own records and tracking information for a trip in which they are an authorized pickup stop.

---

## 5. Microservices Architecture

Each microservice represents a business capability and owns its business logic and data.

### 5.1 Identity Service

Responsibilities:

- User authentication and logout.
- JWT generation and validation.
- User and role management.
- Password hashing and account management.
- Role-based authorization information.

Roles:

- OWNER
- DRIVER
- SELLER

### 5.2 Seller Service

Responsibilities:

- Create and update seller profiles.
- Generate and manage seller codes.
- Manage seller pickup locations.
- Maintain seller contact information.
- Provide seller information to authorized services.

### 5.3 Fleet Service

Responsibilities:

- Manage drivers.
- Manage vehicles.
- Maintain driver and vehicle availability.
- Maintain registration and operational details.
- Validate assignment eligibility.

### 5.4 Route Service

Responsibilities:

- Create and maintain route templates.
- Add sellers as route stops.
- Define pickup sequence.
- Maintain route versions.
- Provide route details for trip scheduling.

Route templates are reusable definitions. They are separate from actual daily trips.

Changes to a route template apply to future trips. Existing active trips retain their original trip-stop snapshots.

### 5.5 Trip Service

Responsibilities:

- Schedule daily trips.
- Support fixed MORNING and EVENING collection windows.
- Assign drivers and vehicles.
- Associate trips with route templates.
- Create separate trip IDs for each session.
- Create immutable trip-stop snapshots.
- Manage trip lifecycle and pickup progress.
- Reject overlapping driver or vehicle assignments.
- Publish trip lifecycle events.

The same driver and vehicle can be reused for morning and evening trips on the same date if their scheduled windows do not overlap.

Each session has independent trip status, route-stop records and pickup progress.

### 5.6 GPS Tracking Service

Responsibilities:

- Receive GPS coordinates from the driver application.
- Validate driver, vehicle and active-trip association.
- Validate timestamps and sequence numbers.
- Reject duplicate or outdated location updates.
- Store latest location in Redis.
- Persist location history in PostgreSQL.
- Publish authorized live updates through WebSocket.
- Detect stale locations.
- Enforce the 90-day detailed GPS history retention policy.

### 5.7 Collection Service

Responsibilities:

- Record milk collection submitted by the driver.
- Associate collection records with the correct trip and trip stop.
- Capture quantity, milk type and quality measurements where applicable.
- Calculate collection amount using configured rate rules.
- Maintain collection history.
- Support owner-only collection corrections.
- Maintain original and corrected values, correction reason, actor and timestamp.
- Publish collection events.

Collection session is derived from the associated trip. It should not be independently supplied as an unrelated value by the client.

### 5.8 Payment Service

Responsibilities:

- Maintain seller payment records.
- Track payments made by or on behalf of sellers.
- Track collection amounts due.
- Maintain outstanding balances.
- Maintain payment allocation against seller dues.
- Provide seller payment history.
- Provide seller-wise outstanding balance.
- Publish payment-related events.

The Payment Service owns payment transactions and seller financial balances. Collection Service owns collection records and collection amount calculation.

The initial payment scope is payment recording and balance tracking. Integration with an external payment gateway is not part of the confirmed initial scope.

### 5.9 Notification Service

Responsibilities:

- Consume notification-related Kafka events.
- Send push notifications using Firebase Cloud Messaging.
- Notify sellers about vehicle approach and arrival.
- Notify drivers about trip assignments and operational updates.
- Track notification delivery status.
- Retry failed notifications according to configured policies.

---

## 6. Service Communication Architecture

### 6.1 Synchronous Communication

REST APIs are used when the calling service requires an immediate response.

Examples:

- API Gateway to Identity Service for authentication.
- Trip Service to Route Service for route details.
- Trip Service to Fleet Service for assignment validation.
- Collection Service to Trip Service to validate trip-stop eligibility.
- Payment Service to Collection Service to retrieve collection amounts or process collection-related financial events where appropriate.

Internal calls require authentication, timeouts and bounded retries.

### 6.2 Asynchronous Communication

Kafka supports event-driven workflows.

| Event | Publisher | Consumers |
|---|---|---|
| TripScheduled | Trip Service | Notification Service |
| TripStarted | Trip Service | GPS Tracking, Notification |
| VehicleLocationUpdated | GPS Tracking Service | Real-time delivery or ETA processing |
| CollectionRecorded | Collection Service | Payment Service, reporting consumers |
| CollectionCorrected | Collection Service | Payment Service, audit/reporting consumers |
| PaymentRecorded | Payment Service | Notification and reporting consumers |
| TripCompleted | Trip Service | Notification Service |

Events should contain stable identifiers, event IDs, timestamps and the minimum data required by consumers.

### 6.3 Transactional Outbox Pattern

Services that publish business events will use the Transactional Outbox Pattern.

1. Update business data in the service database.
2. Insert the corresponding event into an outbox table in the same database transaction.
3. An outbox publisher sends pending events to Kafka.
4. Mark events as published after successful delivery.
5. Retry failed publication.

Kafka consumers must be idempotent because duplicate delivery is possible.

### 6.4 Data Ownership and Cross-Service Communication

Services must not directly access another service's database.

Cross-service information is obtained through:

- REST APIs for immediate validation or retrieval.
- Kafka events for asynchronous propagation.
- Service-owned read models or projections where justified.

A service must not depend on another service's internal table structure.

---

## 7. Data Architecture

### 7.1 Database Strategy

**Primary database:** PostgreSQL

Each microservice owns its business data.

| Service | Data Ownership |
|---|---|
| Identity | Users, roles, credentials, permissions |
| Seller | Seller profiles, seller locations |
| Fleet | Drivers, vehicles |
| Route | Route templates, versions, route stops |
| Trip | Trips, assignments, trip stops, trip status |
| GPS Tracking | GPS location history and metadata |
| Collection | Milk collections, quality details, collection corrections |
| Payment | Seller payments, allocations, outstanding balance ledger |
| Notification | Notification records and delivery status |

For the initial deployment, service-owned databases can run on shared PostgreSQL infrastructure while retaining separate database/schema ownership and credentials.

### 7.2 Redis

Redis stores:

- Latest vehicle location.
- Short-lived active-trip information.
- Frequently accessed operational cache entries.

Redis is not the permanent source of truth for collection, payment or GPS history.

### 7.3 Data Consistency

- Each service manages transactions within its own database.
- Cross-service workflows use events and explicit state transitions.
- No distributed database transaction is assumed.
- Consumers must be idempotent.
- Collection corrections must be audited.
- Financial balances must be derived from traceable collection dues, corrections and payment transactions.

### 7.4 Route and Trip Data Separation

A route is a reusable template.

A trip is a scheduled execution of a route on a specific collection date and session.

When a trip is created, the Route Service data is copied into trip-stop records owned by the Trip Service.

After a trip becomes active, its stop sequence and pickup locations cannot be changed. Route template modifications apply to future trips.

### 7.5 Collection and Payment Data Separation

Collection Service records the quantity, quality and calculated amount for a pickup.

Payment Service tracks the amount due, payments received and outstanding balance for each seller.

A collection correction must generate an auditable correction event. The Payment Service must process the financial impact idempotently so that the seller's outstanding balance reflects the corrected amount without losing the original financial history.

---

## 8. Core Business Workflows

### 8.1 Daily Trip Scheduling

```mermaid
sequenceDiagram
    actor Owner
    participant Gateway as API Gateway
    participant Trip as Trip Service
    participant Route as Route Service
    participant Fleet as Fleet Service
    participant DB as Trip Database
    participant Kafka

    Owner->>Gateway: Schedule morning/evening trip
    Gateway->>Trip: Create trip request
    Trip->>Route: Retrieve route and version
    Route-->>Trip: Route details and stops
    Trip->>Fleet: Validate driver and vehicle
    Fleet-->>Trip: Assignment validation
    Trip->>Trip: Validate schedule conflicts
    Trip->>DB: Save trip and stop snapshot
    Trip->>DB: Save event in outbox
    Trip-->>Gateway: Trip created
    Gateway-->>Owner: Confirmation
    DB->>Kafka: Publish TripScheduled
```

Business rules:

- One trip record is created for each scheduled route execution and session.
- MORNING and EVENING trips are independent.
- Same driver and vehicle may be reused across sessions when schedules do not overlap.
- Overlapping driver or vehicle assignments are rejected.
- Active trips retain their original stop snapshots.

### 8.2 Live Vehicle Tracking

```mermaid
sequenceDiagram
    participant Driver as Driver App
    participant Gateway as API Gateway
    participant GPS as GPS Tracking Service
    participant Redis
    participant DB as GPS Database
    participant WS as WebSocket
    participant Seller as Seller App
    participant Owner as Owner Dashboard

    Driver->>Gateway: Send GPS coordinates
    Gateway->>GPS: Authenticated request
    GPS->>GPS: Validate driver, trip and timestamp
    GPS->>Redis: Update latest location
    GPS->>DB: Persist GPS history
    GPS->>WS: Publish authorized update
    WS-->>Seller: Live vehicle location
    WS-->>Owner: Live vehicle location
```

Important considerations:

- GPS updates are accepted only for an authorized active trip.
- Duplicate and older samples cannot overwrite newer locations.
- Redis provides the latest location.
- PostgreSQL stores detailed history for 90 days.
- The UI indicates stale or unavailable location.
- WebSocket subscriptions enforce owner and seller authorization.

### 8.3 Milk Collection Workflow

```mermaid
sequenceDiagram
    actor Driver
    participant App as Driver App
    participant Gateway as API Gateway
    participant Collection as Collection Service
    participant Trip as Trip Service
    participant DB as Collection Database
    participant Kafka
    participant Payment as Payment Service

    Driver->>App: Enter collection details
    App->>Gateway: Submit collection
    Gateway->>Collection: Create collection
    Collection->>Trip: Validate trip and stop
    Trip-->>Collection: Validation result
    Collection->>Collection: Calculate collection amount
    Collection->>DB: Save collection and outbox event
    Collection-->>Gateway: Collection confirmation
    Gateway-->>App: Success
    DB->>Kafka: Publish CollectionRecorded
    Kafka->>Payment: Consume collection event
    Payment->>Payment: Update seller amount due
```

The driver can record a collection only for an eligible stop in their assigned trip.

### 8.4 Collection Correction Workflow

```mermaid
sequenceDiagram
    actor Owner
    participant Gateway as API Gateway
    participant Collection as Collection Service
    participant DB as Collection Database
    participant Kafka
    participant Payment as Payment Service

    Owner->>Gateway: Submit correction with reason
    Gateway->>Collection: Authenticated owner request
    Collection->>Collection: Verify OWNER role
    Collection->>DB: Save original and corrected values
    Collection->>DB: Save correction audit and outbox
    Collection-->>Gateway: Correction confirmed
    Gateway-->>Owner: Success
    DB->>Kafka: Publish CollectionCorrected
    Kafka->>Payment: Consume correction event
    Payment->>Payment: Apply financial adjustment once
```

Correction audit information includes:

- Collection ID.
- Original values.
- Corrected values.
- Reason for correction.
- Actor/user ID.
- Correction timestamp.

The original collection must not be silently overwritten.

### 8.5 Payment and Outstanding Balance Workflow

1. Collection Service records a milk collection and calculates its amount.
2. Collection Service publishes `CollectionRecorded`.
3. Payment Service consumes the event and records the seller's amount due.
4. Owner records a payment received from the seller.
5. Payment Service records the payment and its allocation.
6. Payment Service calculates the outstanding balance.
7. Seller and Owner can view payment history and outstanding balance according to their permissions.

Conceptually:

**Outstanding Balance = Total Collection Amount Due − Total Payments Allocated**

Collection corrections must generate corresponding financial adjustments. Payment transactions and adjustment history must remain traceable.

### 8.6 Seller Live Tracking and ETA

1. Seller logs in.
2. Seller requests the active vehicle for their authorized pickup.
3. Backend verifies seller-to-trip association.
4. Backend retrieves the latest vehicle location from Redis.
5. Seller receives updates through WebSocket.
6. ETA service obtains road travel time through a provider-independent routing interface.
7. The application displays vehicle location, estimated arrival and location freshness.

---

## 9. Real-Time Tracking and ETA Architecture

### 9.1 GPS Data Flow

1. Android location services capture coordinates.
2. Flutter application sends location updates approximately every 10 seconds during active tracking.
3. GPS Tracking Service validates the update.
4. Latest location is stored in Redis.
5. Location history is persisted in PostgreSQL.
6. Authorized subscribers receive WebSocket updates.

### 9.2 GPS Update Fields

- Driver ID
- Vehicle ID
- Trip ID
- Latitude and longitude
- Accuracy
- Device timestamp
- Server received timestamp
- Sequence number or unique event ID

### 9.3 GPS Retention

Detailed GPS history is retained for 90 days.

The GPS data lifecycle must include:

- Retention cutoff calculation.
- Scheduled cleanup or archival process.
- Appropriate database indexing and partitioning strategy where justified.
- Monitoring of storage growth.
- Confirmation that expired detailed records are removed according to policy.

Latest location in Redis has a separate short-lived lifecycle and must not be confused with historical retention.

### 9.4 ETA Provider Abstraction

The system will define a provider-independent routing interface.

For example:

`RoutingProvider`

Responsibilities:

- Calculate road distance.
- Calculate estimated travel duration.
- Support route matrix or multiple-destination calculations where required.
- Handle provider timeouts, errors and quota limits.

A provider-specific adapter will implement this interface when the provider is selected during implementation.

The ETA calculation considers:

- Current vehicle location.
- Seller pickup location.
- Road-network travel time.
- Pending route stops.
- Expected pickup service time.
- Traffic information when available.

Straight-line distance alone must not be used as the final road ETA.

### 9.5 Offline Handling

When connectivity is unavailable:

- Driver application temporarily stores GPS samples and pending collection submissions locally.
- Data is synchronized when connectivity returns.
- Unique event IDs and sequence numbers prevent duplicate processing.
- Delayed GPS samples are retained as history but must not replace newer live locations.
- Collection submission retries must be idempotent.

---

## 10. Security Architecture

### 10.1 Authentication

- JWT-based authentication.
- Secure password hashing.
- Token expiry and refresh strategy.
- HTTPS for external communication.

### 10.2 Authorization

| Role | Permissions |
|---|---|
| OWNER | Manage dairy operations, view reports, correct collections, record payments |
| DRIVER | Access assigned trips, submit GPS and record collections |
| SELLER | Access own profile, collection history, payments and authorized vehicle tracking |

Only OWNER can correct an existing collection.

### 10.3 Service Security

- Validate user identity and permissions.
- Authenticate service-to-service communication.
- Restrict database credentials to owning services.
- Store secrets outside source code and Docker images.
- Apply API rate limits and input validation.
- Protect WebSocket connections and subscriptions.
- Maintain audit history for sensitive business operations.

---

## 11. AWS Deployment Architecture

### 11.1 Proposed AWS Services

| AWS Service | Purpose |
|---|---|
| Amazon Route 53 | DNS management |
| AWS Certificate Manager | TLS certificates |
| Application Load Balancer | Incoming application traffic |
| Amazon ECS with Fargate | Run containerized microservices |
| Amazon ECR | Store Docker images |
| Amazon RDS for PostgreSQL | Managed relational database |
| Amazon ElastiCache for Redis | Managed Redis |
| Amazon MSK | Managed Apache Kafka |
| Amazon S3 | Store files and backups where required |
| AWS Secrets Manager | Application secrets |
| Amazon CloudWatch | Logs, metrics and alarms |
| OpenTelemetry-compatible tracing backend | Distributed tracing |
| AWS IAM | Access and permissions |

### 11.2 Logical Deployment Diagram

```mermaid
flowchart TB
    CLIENT["Web and Mobile Clients"]
    DNS["Route 53"]
    ALB["Application Load Balancer"]

    subgraph VPC["AWS VPC"]
        subgraph PUBLIC["Public Subnets - Multiple AZs"]
            ALB
            NAT["NAT Gateway"]
        end

        subgraph APP["Private Application Subnets"]
            ECS["ECS Fargate Cluster"]
            GW["API Gateway"]
            MS["Spring Boot Microservices"]
        end

        subgraph DATA["Private Data Subnets"]
            RDS[("RDS PostgreSQL")]
            REDIS[("ElastiCache Redis")]
            MSK["Amazon MSK"]
        end
    end

    ECR["Amazon ECR"]
    SECRET["Secrets Manager"]
    CW["CloudWatch"]

    CLIENT --> DNS
    DNS --> ALB
    ALB --> GW
    GW --> MS
    MS --> RDS
    MS --> REDIS
    MS --> MSK
    ECR --> ECS
    SECRET --> ECS
    ECS --> CW
```

The exact subnet, availability-zone, security-group and routing configuration will be detailed in the AWS infrastructure design.

### 11.3 Network Design

- Public subnets host internet-facing load-balancing components.
- Application workloads run in private subnets.
- Databases, Redis and Kafka are not publicly exposed.
- Security groups restrict traffic between application and data layers.
- NAT provides controlled outbound access where required.
- Administrative access uses secure and audited mechanisms.

### 11.4 Deployment Strategy

- Build service-specific Docker images.
- Push versioned images to Amazon ECR.
- Deploy services using ECS Fargate.
- Use Jenkins for CI/CD automation.
- Run automated tests before deployment.
- Use health checks and deployment rollback.
- Manage infrastructure using Terraform.

---

## 12. Scalability, Performance and Reliability

### 12.1 Initial Capacity Baseline

The initial design targets:

- Up to 100 sellers.
- Up to 5 vehicles.
- Morning and evening collection sessions.
- Approximately 10-second GPS update target per actively tracking vehicle.
- Approximately 20 concurrent application users as an initial planning assumption.

At five vehicles, each sending one GPS update every 10 seconds for a combined 10 hours of active tracking per day, the system would receive approximately 18,000 GPS updates per day.

This is an estimate for capacity planning, not a measured production workload.

### 12.2 Horizontal Scaling

Services can scale independently based on workload.

Examples:

- GPS Tracking Service based on GPS request rate.
- Notification Service based on Kafka consumer lag.
- Collection Service based on collection request volume.
- Payment Service based on payment and financial event processing.

### 12.3 Fault Tolerance

- Apply connection and request timeouts.
- Use bounded retries with exponential backoff and jitter.
- Use circuit breakers where appropriate.
- Use Kafka retry and dead-letter handling.
- Make consumers idempotent.
- Avoid unbounded queues and retries.
- Use database backups and recovery procedures.

### 12.4 Failure Scenarios

| Failure | Expected Handling |
|---|---|
| Driver internet unavailable | Store GPS and pending collection data locally; synchronize later |
| GPS service unavailable | Retry safely and retain samples on device |
| Redis unavailable | Do not treat cache as permanent data; recover latest state from persistent data where feasible |
| Kafka unavailable | Retain unpublished outbox events and retry |
| Payment consumer unavailable | Retain events for retry; prevent duplicate financial processing |
| Notification provider unavailable | Retry notifications and track delivery failures |
| Routing provider unavailable | Display ETA unavailable or last known ETA with its timestamp |
| Database unavailable | Fail safely, alert operations and recover using database recovery procedures |

### 12.5 Monitoring

Monitor:

- API response times and error rates.
- CPU and memory utilization.
- Database connection pool usage.
- Kafka consumer lag.
- GPS ingestion rate and rejected updates.
- WebSocket connection count.
- Location freshness.
- Payment event processing failures.
- Notification delivery failures.
- GPS retention cleanup execution.
- Service health and availability.

Use correlation IDs and distributed tracing to follow requests across services.

---

## 13. Technology Stack

| Area | Technology |
|---|---|
| Backend | Java 21 |
| Backend Framework | Spring Boot 3.x |
| API Gateway | Spring Cloud Gateway |
| Security | Spring Security, JWT |
| Service Communication | REST APIs, OpenFeign |
| Messaging | Apache Kafka |
| Database | PostgreSQL |
| Cache | Redis |
| Real-time Communication | WebSocket |
| Web Frontend | React |
| Mobile | Flutter Android |
| Push Notifications | Firebase Cloud Messaging |
| Routing Integration | Provider-independent adapter |
| Containerization | Docker |
| Container Orchestration | Amazon ECS Fargate |
| Cloud | AWS |
| CI/CD | Jenkins |
| Infrastructure as Code | Terraform |
| Monitoring | CloudWatch, OpenTelemetry-compatible tracing |
| Testing | JUnit 5, Mockito, Testcontainers |

---

## 14. Key Architecture Decisions

| ID | Decision | Reason |
|---|---|---|
| ADR-001 | Use microservices | Independent business capabilities and deployments |
| ADR-002 | Use PostgreSQL | Relational consistency for business data |
| ADR-003 | Use Kafka | Asynchronous event-driven communication |
| ADR-004 | Use Redis for latest GPS | Low-latency location retrieval |
| ADR-005 | Use WebSocket | Real-time location updates |
| ADR-006 | Use JWT and role-based authorization | Secure access for owner, driver and seller |
| ADR-007 | Separate route templates from trips | Preserve historical trip execution data |
| ADR-008 | Separate morning and evening trips | Independent session tracking and reporting |
| ADR-009 | Use Transactional Outbox | Reliable database-to-event publication |
| ADR-010 | Use ECS Fargate | Managed container execution |
| ADR-011 | Add Payment Service | Separate payment transactions and outstanding balances from collection records |
| ADR-012 | Owner-only collection correction | Protect collection integrity and retain audit history |
| ADR-013 | Retain detailed GPS history for 90 days | Defined data retention policy |
| ADR-014 | Use immutable active-trip stop snapshots | Prevent route changes from altering active trips |
| ADR-015 | Use provider-independent routing interface | Avoid coupling ETA logic to one provider |

---

## 15. Remaining Configuration and Implementation Items

The major business and architecture decisions have been finalized. The following are implementation details, not blockers to the HLD:

1. Enter the exact morning and evening clock times before implementing trip scheduling.
2. Define milk pricing and quality-based rate rules in Collection LLD.
3. Define payment allocation rules, partial payments and adjustment handling in Payment LLD.
4. Select the routing provider during ETA implementation.
5. Finalize GPS database partitioning and retention job design.
6. Finalize exact API contracts, Kafka topic names and event schemas.
7. Validate performance assumptions through load testing.

---

## 16. Future Detailed Design Documents

1. Microservice LLD and service boundaries.
2. Database design and ER diagrams.
3. REST API design.
4. Kafka event and topic design.
5. GPS tracking and ETA design.
6. Collection and pricing design.
7. Payment and outstanding balance design.
8. Security design.
9. AWS infrastructure design.
10. CI/CD pipeline design.
11. Testing strategy.
12. Deployment and operations runbook.

---

## 17. Conclusion

The proposed architecture uses independently deployable Spring Boot microservices, PostgreSQL, Kafka, Redis and WebSocket to support dairy operations, milk collection, payments and live vehicle tracking.

The architecture separates collection records from payment transactions, enforces owner-only collection corrections and preserves historical trip execution data.

It provides a foundation for detailed database, API, event-driven and infrastructure designs, followed by incremental implementation and deployment on AWS.
