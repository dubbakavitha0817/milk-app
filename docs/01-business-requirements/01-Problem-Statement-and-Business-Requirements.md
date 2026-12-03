# Dairy Milk Collection and Live Vehicle Tracking System

**Document:** Problem Statement and Business Requirements  
**Project Name:** Milk App  
**Document Version:** 1.0  
**Status:** Initial Draft  
**Architecture Style:** Microservices Architecture  
**Backend Technology:** Java 21, Spring Boot  
**Target Deployment:** AWS  

---

## 1. Project Overview

The Dairy Milk Collection and Live Vehicle Tracking System is a digital platform designed to automate and streamline daily milk collection operations.

The system connects dairy owners, milk sellers, and vehicle drivers through a centralized digital platform.

Currently, milk collection operations in many dairy businesses are coordinated manually. Dairy owners manage seller details, vehicle assignments, pickup routes, and collection information using registers, phone calls, and messaging applications.

This creates operational challenges such as inefficient route management, lack of real-time vehicle visibility, delays in milk collection, and difficulty tracking daily collection records.

The proposed system provides a centralized platform to manage dairy operations, track collection vehicles in real time, monitor pickup progress, and maintain digital milk collection records.

The platform consists of:

- Owner Web Dashboard
- Driver Mobile Application
- Milk Seller Mobile Application
- Java-based backend services

The backend will follow a microservices architecture to support independent business capabilities, scalability, maintainability, and future expansion.

## 2. Problem Statement

The existing dairy milk collection process has several operational limitations.

### 2.1 Manual Seller Management

- Seller details are maintained manually.
- Seller codes and pickup locations are difficult to manage consistently.
- Updating seller information requires manual coordination.
- There is no centralized view of seller information.

### 2.2 Manual Route Management

- Pickup routes and seller sequences are managed manually.
- Drivers may not always have the latest route information.
- Changes to pickup sequences are difficult to communicate.
- Route optimization and pickup progress are not centrally tracked.

### 2.3 Lack of Real-Time Vehicle Tracking

- Milk sellers cannot see the current location of the collection vehicle.
- Sellers need to call drivers to understand vehicle arrival times.
- Dairy owners cannot centrally monitor all active collection vehicles.
- Vehicle delays are difficult to identify.

### 2.4 No Centralized Pickup Monitoring

- Owners cannot easily identify completed and pending pickups.
- Drivers communicate pickup progress manually.
- There is no real-time dashboard showing trip progress.

### 2.5 Manual Milk Collection Records

- Daily milk collection quantities are recorded manually.
- Historical collection information is difficult to retrieve.
- Generating seller-wise and daily collection reports requires manual effort.
- Collection discrepancies are difficult to investigate.

## 3. Business Objectives

The primary objectives of the system are:

1. Digitize dairy seller and driver management.
2. Maintain centralized vehicle and route information.
3. Provide real-time vehicle tracking.
4. Enable sellers to view the approaching vehicle's location, distance, and estimated arrival time.
5. Enable drivers to view assigned routes and pickup sequences.
6. Allow owners to monitor daily collection trips.
7. Digitize milk collection records.
8. Maintain historical trip and collection information.
9. Reduce manual coordination between owners, drivers, and sellers.
10. Provide a scalable foundation to support the family dairy's growing number of milk sellers, drivers, vehicles, routes, and daily collection trips.

## 4. Stakeholders and User Roles

The system has three primary business roles.

### 4.1 Dairy Owner / Administrator

The owner manages dairy operations through a web dashboard.

Responsibilities:

- Manage milk sellers.
- Generate and maintain unique seller codes.
- Manage driver information.
- Register and manage vehicles.
- Assign drivers and vehicles.
- Create and maintain pickup routes.
- Add sellers to routes.
- Configure pickup sequence.
- Assign routes to daily trips.
- Monitor active vehicles.
- Monitor pickup progress.
- View completed and pending pickups.
- Access milk collection records and reports.

### 4.2 Vehicle Driver

The driver uses a mobile application to perform assigned milk collection operations.

Responsibilities:

- Login securely.
- View assigned vehicle and trip.
- View assigned pickup route.
- View seller details and pickup sequence.
- Start, pause, resume, and complete a trip.
- Share GPS location while on an active trip, subject to device permissions and operating-system restrictions.
- Mark a pickup as completed or unsuccessful.
- Record milk collection information where authorized.
- Receive route changes and operational notifications.

### 4.3 Milk Seller

The seller uses a mobile application to track the collection vehicle and view their collection information.

Responsibilities:

- Login securely.
- View their seller profile and pickup location.
- View the assigned collection vehicle's live location when applicable.
- View estimated vehicle arrival time.
- View approximate distance to the vehicle.
- View their pickup position in the assigned route.
- View their historical milk collection records.

Sellers must only be able to access their own information and authorized trip information.

## 5. Functional Business Requirements

### 5.1 Authentication and User Management

- The system shall provide secure login for all user roles.
- The system shall support Owner, Driver, and Seller roles.
- The system shall enforce role-based access control.
- The system shall support account activation and deactivation.
- The system shall associate each driver and seller with the appropriate dairy.

### 5.2 Seller Management

- The owner shall be able to register a new seller.
- The system shall generate or assign a unique seller code within a dairy.
- The owner shall be able to update seller details.
- The owner shall maintain seller contact and pickup location details.
- The owner shall be able to activate or deactivate sellers.
- Seller information shall be available to authorized route and trip operations.

### 5.3 Driver and Vehicle Management

- The owner shall be able to register drivers.
- The owner shall be able to register vehicles.
- The owner shall be able to update driver and vehicle information.
- The owner shall assign drivers to vehicles.
- The system shall maintain assignment history.
- A driver shall only access their authorized vehicle and trip information.

### 5.4 Route Management

- The owner shall be able to create pickup routes.
- The owner shall add sellers to a route.
- The owner shall define pickup sequence numbers.
- The owner shall reorder route stops.
- The owner shall configure route start and end locations.
- The system shall maintain route versions.
- Route changes shall be communicated to affected active or upcoming trips according to defined business rules.

### 5.5 Trip Management

- The owner shall create daily collection trips using configured routes.
- The owner shall assign a driver and vehicle to a trip.
- The system shall maintain the status of each trip.
- A trip shall have its own snapshot of assigned route stops.
- The driver shall be able to start, pause, resume, and complete an authorized trip.
- The system shall track pending, completed, and unsuccessful pickup stops.
- The system shall maintain trip history.

### 5.6 Live Vehicle Tracking

- The driver application shall capture GPS coordinates during an active trip, subject to location permissions and device capabilities.
- The application shall target GPS updates approximately every 10 seconds.
- The backend shall validate incoming GPS updates.
- The system shall maintain the latest vehicle location.
- The system shall persist GPS history for authorized operational purposes.
- The owner shall be able to monitor active vehicles.
- Sellers shall be able to track only the vehicle associated with their applicable active pickup trip.
- The system shall identify stale GPS data and avoid presenting stale coordinates as live locations.

### 5.7 Estimated Time of Arrival (ETA)

- The system shall calculate approximate vehicle arrival time for upcoming pickup stops.
- ETA calculations shall consider road travel time and pending pickup stops.
- The system may consider traffic information when supported by the mapping provider.
- The seller shall be able to view the estimated arrival time.
- The system shall refresh ETA when relevant vehicle location or route information changes.

### 5.8 Milk Collection Management

- The driver shall be able to record milk collection against an authorized seller and trip stop.
- The system shall record collection date and time.
- The system shall capture milk quantity.
- The system may capture milk type, fat percentage, SNF, rate, and calculated amount.
- The system shall maintain seller-wise collection history.
- The owner shall be able to view daily and historical collection reports.
- The system shall prevent unauthorized or duplicate collection submissions.

### 5.9 Notifications

The system shall support notifications for relevant business events, such as:

- Vehicle approaching a seller's pickup location.
- Trip started.
- Route changed.
- Pickup completed.
- Trip delayed or interrupted.
- Important operational alerts.

Notifications may be delivered through Firebase Cloud Messaging.

## 6. Business Rules

1. Each seller shall have a unique seller code within the associated dairy.
2. A driver shall only access trips assigned to that driver.
3. A vehicle shall not have conflicting active assignments.
4. A trip shall be associated with a configured route.
5. A trip shall maintain a snapshot of its route stops at creation time.
6. Route changes shall not silently modify completed historical trips.
7. A seller shall only view their own collection information.
8. A seller shall only track an authorized vehicle associated with their active pickup trip.
9. GPS updates shall be validated against the active trip and driver assignment.
10. Older or duplicate GPS updates shall not overwrite a newer vehicle location.
11. A completed trip shall not accept normal new pickup operations.
12. Collection records shall be traceable to the seller, trip, and pickup stop.

## 7. Non-Functional Business Expectations

Detailed technical non-functional requirements will be defined in a separate document. At a business level, the system should provide:

- **Availability:** Core operations should remain accessible during normal collection hours.
- **Scalability:** The platform should support an increasing number of sellers, vehicles, and daily trips.
- **Performance:** Seller and owner screens should receive timely location and trip updates.
- **Security:** User data and operational information must be protected.
- **Reliability:** GPS updates and collection submissions should handle intermittent network connectivity.
- **Data integrity:** Collection and trip records must remain consistent and traceable.
- **Maintainability:** Business capabilities should be independently maintainable.
- **Observability:** Failures and operational issues should be traceable through logs, metrics, and distributed tracing.

## 8. Scope of the Project

### 8.1 In Scope

- Multi-role authentication and authorization.
- Seller management.
- Driver and vehicle management.
- Route creation and sequencing.
- Daily trip management.
- GPS tracking.
- Live vehicle location updates.
- ETA calculation.
- Milk collection recording.
- Notifications.
- Operational dashboards and reports.
- Automated testing.
- Docker-based deployment.
- Jenkins CI/CD.
- AWS deployment.
- Monitoring and logging.

### 8.2 Out of Scope for Initial Release

- Online payment gateway integration.
- Automated milk quality laboratory integration.
- AI-based route optimization.
- Predictive vehicle maintenance.
- Third-party accounting software integration.
- Multi-country operations.
- Advanced financial settlement and accounting workflows.

These capabilities may be considered in future releases.

## 9. Assumptions and Constraints

- The initial implementation will target Android mobile devices.
- The owner dashboard will be a web application.
- Drivers and sellers will use mobile applications.
- GPS tracking depends on device hardware, permissions, network connectivity, and Android background-execution policies.
- GPS updates will target an approximate 10-second interval during active tracking, but this interval cannot be guaranteed by the operating system.
- Google Maps and Routes APIs will be used for map display and road-based ETA calculations.
- Internet connectivity is expected for real-time tracking.
- The driver application should support temporary offline GPS buffering and synchronization.
- AWS will be the target cloud platform.
- The backend will use independently deployable Java Spring Boot microservices.

## 10. Expected Business Benefits

The proposed system is expected to:

- Reduce manual coordination.
- Improve visibility into vehicle movement.
- Improve pickup planning and operational coordination.
- Provide sellers with better visibility into vehicle arrival.
- Improve accuracy and traceability of milk collection records.
- Simplify daily operational reporting.
- Provide a foundation for future dairy business expansion.

## 11. Success Criteria

The initial release will be considered successful when:

1. An owner can manage sellers, drivers, vehicles, and routes.
2. An owner can create and assign a daily trip.
3. A driver can access and execute the assigned trip.
4. The driver application can submit GPS updates during an active trip.
5. The owner can view the vehicle's latest location.
6. An authorized seller can view the approaching vehicle and ETA.
7. The driver can record pickup completion and milk collection.
8. The owner can view trip and collection reports.
9. Unauthorized users cannot access another user's information.
10. The application can be built, tested, containerized, and deployed through the defined CI/CD pipeline.

---

**End of Document**
