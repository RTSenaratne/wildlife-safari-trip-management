# Architecture notes

## One application, organised by feature

The project runs as a single Spring Boot application. Feature packages group controllers, DTOs, services, repositories, models and view routes. JSP templates render the screens, while browser JavaScript calls the REST endpoints.

```mermaid
flowchart TB
    subgraph Browser
        A[JSP-rendered screens]
        B[JavaScript fetch requests]
        A --> B
    end
    subgraph SpringBoot[Spring Boot application]
        C[View controllers]
        D[REST controllers]
        E[Service classes]
        F[Spring Data JPA repositories]
        C --> A
        D --> E --> F
    end
    B --> D
    F --> G[(MySQL tables)]
```

## Module map

Package paths below are relative to `src/main/java/com/example/tripsystem/features/`.

| Package | REST base path | Responsibility |
| --- | --- | --- |
| `booking_management` | `/api/bookings` | Customer reservations |
| `vehicle_management` | `/api/vehicles` | Vehicle records |
| `vehicle_assigment_management` | `/api/vehicle-assignments` | Vehicle-to-booking allocation |
| `guide_schedule_management` | `/api/guide-schedules` | Guide and booking references |
| `payment_management` | `/api/payments` | Payment records |
| `feedback_management` | `/api/feedbacks` | Ratings and feedback |
| `user_management` | `/api/users` | User records and login |

The spelling `vehicle_assigment_management` is retained from the source.

## Selected persisted relationships

The [booking model](../src/main/java/com/example/tripsystem/features/booking_management/BookingModel.java) references a customer through `customer_id`. The [vehicle assignment model](../src/main/java/com/example/tripsystem/features/vehicle_assigment_management/VehicleAssignmentModel.java) connects a booking and a vehicle. [Guide schedules](../src/main/java/com/example/tripsystem/features/guide_schedule_management/GuideScheduleModel.java) connect a guide and booking. [Payments](../src/main/java/com/example/tripsystem/features/payment_management/PaymentModel.java) reference the paying user and a booking. [Feedback](../src/main/java/com/example/tripsystem/features/feedback_management/FeedbackModel.java) references a user.

These links describe entity mappings. They do not imply that every operational rule, such as a scheduling conflict check, is enforced.

## Implementation boundaries

These observations describe the supplied source and distinguish implemented behaviour from future work:

- **Login:** the user service queries by email and password directly. The admin login JSP contains a browser-side demonstration credential check. This edition does not claim production-ready authentication or role enforcement.
- **Booking validation:** the reservation form checks for a future date in JavaScript. The booking service saves request values without an equivalent future-date check.
- **Booking statuses:** admin JavaScript lists `PENDING`, `FAILED`, `COMPLETED` and `CANCELLED`; traveller screens also refer to `CONFIRMED`. A shared status definition is an improvement opportunity.
- **Prices and party size:** the booking form calculates a total in the browser and passes it to the payment page. The booking entity stores date, customer, notes and status, not package price or party size.
- **Error handling:** booking controllers catch general exceptions and often return HTTP 500 with an exception message. More specific error responses would make the API easier to use.
- **Tests:** the supplied test is an application-context smoke test. This edition adds documentation, not new automated coverage or a verified deployment.

Possible next steps include unifying booking statuses, adding server-side request validation, separating pricing data from display parameters, and exercising booking/payment integration with dedicated tests. These are proposals, not features added by this documentation update.
