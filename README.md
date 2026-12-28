![Wildlife Safari — Software Engineering group project](assets/repository-banner.svg)

# Wildlife Safari Trip Management

A Java web application that connects safari reservations, vehicle allocation, guide schedules, payment records and customer feedback.

**Year 2 · Semester 1 · Software Engineering · Group project**

This is **Riviprabha Tharakee Senaratne's portfolio edition** of our shared academic project. My credited module is **Trip Booking Management**. This edition adds an original overview and implementation walkthroughs; the application source comes from the team's supplied project archive.

[My booking module](docs/booking-module.md) · [Run locally](docs/local-setup.md) · [Architecture](docs/architecture.md) · [Team & provenance](docs/team.md)

## The problem we worked on

A safari reservation connects several activities: a traveller chooses a trip, staff arrange transport and guides, a payment is recorded, and feedback follows the visit. Our project models these activities as connected modules, with separate traveller and management screens.

## My focus: trip bookings

The booking module connects the customer-facing reservation form to the backend and database:

- Create a reservation with a date, customer reference, notes and status.
- List a customer's bookings and retrieve bookings for a date.
- Update and delete booking records through REST endpoints.
- Present traveller bookings and an administrative booking list.
- Pass the new booking reference to the payment page.

The [booking walkthrough](docs/booking-module.md) follows an actual request through the JavaScript, controller, service and persistence layers, with links to the implementation.

## What the shared application contains

| Area | What the code covers |
| --- | --- |
| Bookings | Reservation creation, lists, editing and customer/date queries |
| Vehicles | Vehicle records and availability queries |
| Vehicle assignments | Linking a vehicle to a booking |
| Guide schedules | Guide-to-booking schedule records |
| Payments | Payment records associated with users and bookings |
| Feedback | Customer ratings and comments, with management views |
| Users | Registration, login, profiles and user management |

## How it fits together

```mermaid
flowchart LR
    A[JSP screens and JavaScript] --> B[REST controllers]
    B --> C[Services and DTOs]
    C --> D[Spring Data JPA repositories]
    D --> E[(MySQL)]
```

| Layer | Implementation |
| --- | --- |
| Runtime | Java 17; Spring Boot 3.5.6 |
| Web application | Spring MVC, JSP, JavaScript and Tailwind CSS used in the views |
| Persistence | Spring Data JPA / Hibernate and MySQL Connector/J |
| Build | Maven; Maven Wrapper included |

## Get started

Use JDK 17 or newer and a local MySQL instance. Start from the repository root:

```bash
git clone https://github.com/RTSenaratne/wildlife-safari-trip-management.git
cd wildlife-safari-trip-management
```

Override the database settings using Spring environment variables, then run with the Maven Wrapper. For Windows PowerShell:

```powershell
$env:SPRING_DATASOURCE_URL='jdbc:mysql://localhost:3306/trip_db_v2?createDatabaseIfNotExist=true'
$env:SPRING_DATASOURCE_USERNAME='your_local_database_user'
$env:SPRING_DATASOURCE_PASSWORD='your_local_database_password'
.\mvnw.cmd spring-boot:run
```

Open **http://localhost:8080/**. The [local setup guide](docs/local-setup.md) covers macOS/Linux, configuration, useful routes and troubleshooting.

## Explore the repository

```text
assets/                     Repository presentation
docs/                       Setup, architecture and contribution notes
src/main/java/              Spring Boot application and feature modules
src/main/resources/         Application configuration
src/main/webapp/            JSP views and browser JavaScript
src/test/java/              Supplied application context test
.mvn/                       Maven Wrapper configuration
pom.xml                     Dependencies and Java version
```

## Project status

This repository records an academic prototype. The supplied implementation includes a demonstration admin login in the browser, direct email/password matching in the user service, and differing booking-status options between screens. See the [architecture notes](docs/architecture.md#implementation-boundaries) for details and improvement ideas.

Documentation was checked against the source. This portfolio update does not claim that the application has been deployed or that its end-to-end workflows have been tested.

## Shared work and attribution

Our team credits are preserved in [Team & provenance](docs/team.md). [Thisul Herath's repository](https://github.com/ThisulHerath/Web-based-Wild-Life-Safari-Trip-Management-System) contains the same shared academic project. Individual module responsibilities come from the team's README; this portfolio edition does not attribute all application code to one person.
