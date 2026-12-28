# My module: Trip Booking Management

**Credited contributor:** Rivi — Riviprabha Tharakee Senaratne. The module responsibility is recorded in the shared project's README; see [team credits](team.md).

## What a booking records

The [booking entity](../src/main/java/com/example/tripsystem/features/booking_management/BookingModel.java) maps to `bookings` and stores an ID, booking date, customer reference, additional notes and status. The [response DTO](../src/main/java/com/example/tripsystem/features/booking_management/BookingDTOS.java) also exposes the customer's name and email for display.

## Follow a reservation through the code

1. The [`/create-booking` view route](../src/main/java/com/example/tripsystem/features/booking_management/BookingViews.java) returns the reservation JSP.
2. The [booking JavaScript](../src/main/webapp/js/booking_management/create.js) reads the user ID from local storage, loads customer details, reads package information from URL parameters and checks the form.
3. It sends `bookingDate`, `customerId`, `additionalNotes` and `status: "PENDING"` to `POST /api/bookings`.
4. The [REST controller](../src/main/java/com/example/tripsystem/features/booking_management/BookingController.java) passes the request DTO to the service.
5. The [service](../src/main/java/com/example/tripsystem/features/booking_management/BookingService.java) finds the customer, constructs a booking, saves it through the repository and converts the result into a response DTO.
6. After success, the browser redirects to `/create-payment` with the new booking ID and calculated total.

```mermaid
sequenceDiagram
    participant T as Traveller
    participant UI as Booking JavaScript
    participant API as BookingController
    participant S as BookingService
    participant DB as JPA repositories / MySQL
    T->>UI: Submit reservation form
    UI->>API: POST /api/bookings
    API->>S: createBooking(request)
    S->>DB: Find customer, then save booking
    DB-->>S: Saved entity
    S-->>API: BookingResponse
    API-->>UI: 201 Created + response
    UI-->>T: Redirect to payment page
```

## Booking API reference

| Method | Endpoint | Behaviour |
| --- | --- | --- |
| `POST` | `/api/bookings` | Create a booking; returns 201 on success |
| `GET` | `/api/bookings` | List bookings |
| `GET` | `/api/bookings/{id}` | Retrieve a booking; returns 404 if absent |
| `GET` | `/api/bookings/customer/{customerId}` | List bookings for a customer |
| `GET` | `/api/bookings/date/{date}` | List bookings for an ISO date (`YYYY-MM-DD`) |
| `PUT` | `/api/bookings/{id}` | Update date, customer, notes and status; returns 404 if absent |
| `DELETE` | `/api/bookings/{id}` | Delete a booking; returns 404 if absent |

Example request body, using an existing local customer ID and a future date:

```json
{
  "bookingDate": "2030-01-15",
  "customerId": 1,
  "additionalNotes": "Selected Package: Wildlife Adventure",
  "status": "PENDING"
}
```

Use a date after the day you run the application. This example is illustrative and was not executed against a database in this documentation update.

## Files to explore

| Part | Source |
| --- | --- |
| HTTP routes and responses | [BookingController.java](../src/main/java/com/example/tripsystem/features/booking_management/BookingController.java) |
| Request and response objects | [BookingDTOS.java](../src/main/java/com/example/tripsystem/features/booking_management/BookingDTOS.java) |
| Customer lookup and persistence flow | [BookingService.java](../src/main/java/com/example/tripsystem/features/booking_management/BookingService.java) |
| Queries by customer and date | [BookingRepository.java](../src/main/java/com/example/tripsystem/features/booking_management/BookingRepository.java) |
| Traveller list and filtering | [traveler_list.js](../src/main/webapp/js/booking_management/traveler_list.js) |
| Management list | [admin_list.js](../src/main/webapp/js/booking_management/admin_list.js) |

## What I would improve next

The walkthrough reveals useful next steps: validate requests on the server, return clearer errors for missing customers, and use one booking-status vocabulary across both interfaces. Pricing and party size would benefit from an explicit persisted model. These are future improvements; the shared code has not been rewritten in this portfolio edition.
