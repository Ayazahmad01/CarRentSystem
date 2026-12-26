<div align="center">
  <img src="docs/project-cover.svg" alt="Car Rental Management System project cover" width="100%">
</div>

# Car Rental Management System

**Academic Java project | Rental workflows, desktop interfaces and JDBC**

A source collection for an object-oriented car rental management system. It demonstrates car and customer records, bookings, rental and return workflows, and administrative operations using Java and MySQL database access.

## Project structure

| Area | Representative source files |
| :--- | :--- |
| Domain models | `Car.java`, `Rent.java`, `User.java`, `Admin.java`, `Client.java` |
| Console operations | `RentCar.java`, `ReturnCar.java`, `AddNewCar.java`, `UpdateCar.java`, `ViewCars.java` |
| JavaFX interface | `LoginPage.java`, `Dashboard.java`, `AddCarForm.java`, `BookCarForm.java`, `ViewBookingsForm.java` |
| JDBC connection | `Database.java`, `DatabaseConnection.java`, `TestDB.java`, `TestDBConnection.java` |

## Architecture

```mermaid
flowchart LR
  A[Console commands] --> B[Model and operation classes]
  C[JavaFX forms and dashboard] --> D[JDBC data access]
  B --> D
  D --> E[(MySQL)]
```

The repository contains both console-operation classes and JavaFX UI sources. `Main.java` is a JavaFX sample launcher, not a verified full application entry point.

## Local development

The source files use Java, JavaFX and the MySQL JDBC driver. Configure a local development environment with those dependencies and a disposable database. The repository does not contain a Maven/Gradle build file, a database schema, or the `com.carrental.db.DBConnector` class referenced by some UI files. A complete build/setup procedure cannot yet be reproduced from this checkout alone.

Use only fictional customer records; do not use hardcoded source credentials or connect it to a production database. Review authentication, query safety and database schema requirements before any real use.

## Verification

The repository includes `TestDB.java` and `TestDBConnection.java` as connection smoke-test sources. This documentation records the actual code layout; neither the JavaFX application nor database connectivity has been run as part of this review.

## Scope

Academic prototype and source reference. No packaged release, screenshots, license grant or production-readiness guarantee is inferred from the repository.
