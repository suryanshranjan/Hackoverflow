# hackoverflow

A clinic appointment API built with Java 21, Spring Boot, and PostgreSQL. It records bookings between a patient and a doctor, lists each person’s appointments, and lets a clinic look up a doctor’s booked slots over a time window.

## How a booking works

1. `POST /appointments/create` accepts patient and doctor IDs plus the start and end times. The controller sends the request to the booking service. [Controller](HackOverflowBackend/src/main/java/com/example/Hack/Overflow/Controller/AppointmentController.java)
2. The service looks up both users, creates a pending appointment, and saves it through Spring Data JPA. A successful request returns the saved appointment with HTTP 201. [Service](HackOverflowBackend/src/main/java/com/example/Hack/Overflow/Service/AppointmentServiceImplementation.java)
3. The repository supports lookups by doctor, patient, and time. The API also exposes pending and completed lists and cancellation by appointment ID. [Repository](HackOverflowBackend/src/main/java/com/example/Hack/Overflow/Repo/Appointmentrepo.java)

## Run locally

You’ll need a JDK 21 installation and a local PostgreSQL server. The project includes the Maven wrapper. [Build configuration](HackOverflowBackend/pom.xml)

1. Create an empty PostgreSQL database called `hackoverflow` and give your local database user permission to create tables in it.
2. Create a file called `clinic-local.properties` **beside the cloned repository**. For example, if the repository is in `projects/Hackoverflow`, put the file in `projects/`. Use these settings and replace the two placeholders with the credentials for your local database.

   ```properties
   server.address=127.0.0.1
   server.port=8080
   spring.datasource.url=jdbc:postgresql://127.0.0.1:5432/hackoverflow
   spring.datasource.username=<local database user>
   spring.datasource.password=<local database password>
   spring.jpa.hibernate.ddl-auto=update
   ```

3. From the repository root, start the API with that configuration.

   **macOS or Linux**

   ```sh
   cd HackOverflowBackend
   sh ./mvnw '-Dspring-boot.run.arguments=--spring.config.location=file:../../clinic-local.properties' spring-boot:run
   ```

   **Windows PowerShell**

   ```powershell
   cd HackOverflowBackend
   .\mvnw.cmd '-Dspring-boot.run.arguments=--spring.config.location=file:../../clinic-local.properties' spring-boot:run
   ```

## Try an appointment query

Open `http://127.0.0.1:8080/appointments/pending` in a browser. On an empty local database the expected response is `[]`. After creating a booking with existing patient and doctor IDs, the same request returns the pending appointment.
