# MasterFloor | Partner management

A JavaFX desktop project for browsing and managing business partner information.

## Features

- Partner list and data model, including company attributes and calculated discount fields.
- Add/edit forms and controller-based application logic.
- Database access code and a sample PostgreSQL dump.

## Technology

Java · JavaFX · JDBC · PostgreSQL · Maven.

## Local development

The Maven compiler configuration targets Java 24. Configure a separate local database and review the sample schema before using it. Open the Maven project in your IDE; `./mvnw javafx:run` is the configured JavaFX plugin entry point. Local database configuration and driver availability need to be verified before running the UI.

## Database configuration

Set `DB_URL` (JDBC PostgreSQL URL), `DB_USER` and `DB_PASSWORD` in the Java process environment before starting the application. Do not commit database credentials.
