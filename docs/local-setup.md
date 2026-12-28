# Run the application locally

## Requirements

- JDK 17 or newer, with `JAVA_HOME` pointing to the JDK.
- A running MySQL instance and an account that can access the project database.
- Internet access for the first Maven Wrapper run and for view assets loaded from CDNs.

The Maven Wrapper downloads Maven 3.9.11. Alternatively, replace the wrapper command with an existing `mvn` installation.

## Configure MySQL

The checked-in configuration uses database `trip_db_v2` on port `3306`. It includes `createDatabaseIfNotExist=true`, and Hibernate uses `ddl-auto=update` to create or update mapped tables. Database creation requires suitable permissions; otherwise create the database first and grant the local application account access.

There is no SQL seed script in the supplied project. Register a local demonstration user through the application before creating a customer booking.

Use environment variables to override the checked-in connection settings without editing credentials into a commit.

### Windows PowerShell

```powershell
$env:SPRING_DATASOURCE_URL='jdbc:mysql://localhost:3306/trip_db_v2?createDatabaseIfNotExist=true'
$env:SPRING_DATASOURCE_USERNAME='your_local_database_user'
$env:SPRING_DATASOURCE_PASSWORD='your_local_database_password'
.\mvnw.cmd spring-boot:run
```

### macOS / Linux

```bash
export SPRING_DATASOURCE_URL='jdbc:mysql://localhost:3306/trip_db_v2?createDatabaseIfNotExist=true'
export SPRING_DATASOURCE_USERNAME='your_local_database_user'
export SPRING_DATASOURCE_PASSWORD='your_local_database_password'
sh ./mvnw spring-boot:run
```

Run these commands at the repository root, where `pom.xml` lives. Visit `http://localhost:8080/` once Spring Boot has started.

## Useful screens

| Route | Screen |
| --- | --- |
| `/` | Safari landing page |
| `/register` | Customer registration |
| `/login` | Customer login |
| `/create-booking` | Reservation form |
| `/bookings` | Traveller booking list |
| `/booking-management` | Administrative booking list |
| `/vehicle-management` | Vehicle records |
| `/vehicle-assignments` | Vehicle allocation |
| `/guide-schedule-management` | Guide schedules |
| `/create-payment` | Payment form |
| `/feedback` | Customer feedback |

These are controller mappings present in the source, not evidence of server-side access restrictions.

## Build and test commands

```powershell
.\mvnw.cmd test
.\mvnw.cmd package
```

For macOS/Linux, use `sh ./mvnw test` or `sh ./mvnw package`. The supplied test loads the Spring application context and can require the database configuration above. No isolated database test profile is included.

The views live under `src/main/webapp`. Start with `spring-boot:run` for the local JSP workflow; a standalone packaged deployment has not been verified in this portfolio update.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Java release error | Check `java -version` and `JAVA_HOME`; `pom.xml` targets Java 17. |
| Database connection fails | Confirm MySQL is running and the host, port, user and password match your instance. |
| Database creation denied | Create `trip_db_v2` locally or use an existing database accessible to your account. |
| Port 8080 is occupied | Set `SERVER_PORT` to an unused port and open that port in the browser. |
| Styles or icons do not appear | Check connectivity to the CDN URLs referenced in the JSP views. |
| Booking request fails | Confirm the customer exists; inspect the server log and required fields. |
