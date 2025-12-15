# Smart Travel System – Microservices-Based Booking Platform

The **Smart Travel System** is a distributed backend application designed using a **microservices architecture** to manage end-to-end travel bookings.  
The system is built with **Spring Boot 3**, follows modern REST communication practices, and ensures scalability, maintainability, and loose coupling between services.

Each microservice is independently deployable, runs on its own port, and communicates using **OpenFeign** and **Spring WebClient**, avoiding deprecated technologies such as `RestTemplate`.

---

## System Architecture Overview

The platform consists of **six independent microservices**, each responsible for a specific business capability.

### Microservices & Ports

| Microservice     | Port | Description |
|------------------|------|-------------|
| Booking Service  | 8080 | Orchestrates the booking workflow |
| User Service     | 8081 | Manages user validation and details |
| Flight Service   | 8082 | Handles flight availability |
| Hotel Service    | 8083 | Handles hotel availability |
| Payment Service  | 8084 | Processes payments |
| Notification Service | 8085 | Sends booking notifications |

All services use **H2 in-memory databases** for development and testing purposes.

---
## Communication Flow
1. POST to Booking with {userId, flightId, hotelId, travelDate}.
2. Validate user (WebClient to 8081).
3. Check flight/hotel (Feign to 8082/8083).
4. Calculate cost, save PENDING.
5. Process payment (WebClient to 8084).
6. Send notification (WebClient to 8085).
7. Update CONFIRMED.

## Setup
- Java 17+, Maven, Spring Boot 3.2+.
- Run each: `cd <service> && mvn spring-boot:run`.
- H2 Console: http://localhost:<port>/h2-console.

## Testing
- Postman Collection: smart-travel-postman-collection.json.
- Screenshots: See /screenshots/ folder.

## Submission
- GitHub Repo: https://github.com/Hanan-Haseem/SmartTravelSystem
- Postman JSON attached.
- Screenshots of successful flow/errors.


```bash
cd <service-name>
mvn spring-boot:run
