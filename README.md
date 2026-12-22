# Municipal Library Management — Java

A console-based Java application for managing a municipal library's document inventory and lending workflow.

## Features

- Add books and magazines to the collection.
- Borrow and return documents.
- List the available documents.
- Search for documents by title or another supported criterion.

## Design

The application separates responsibilities into presentation, business, and utility concerns:

- **Presentation:** `ConsoleUI` provides the interactive console menu.
- **Domain model:** abstract `Document` with `Livre` and `Magazine` specializations.
- **Library operations:** `Bibliotheque` manages the collection and lending operations.
- **Utilities:** `DateUtils` handles date-related operations.

The documented implementation uses Java collections such as `ArrayList` and `HashMap` to manage and look up documents.

## Technology

- Java
- Maven
- MySQL Connector/J
- JSON library
- JUnit 5

The Maven configuration currently sets the compiler source and target to Java 22. Use a compatible JDK when building this version.

## Build

Prerequisites: JDK 22 and Maven.

```bash
mvn clean package
mvn test
```

Run the application from the IDE or the configured main class in the source tree.

## Project Scope

This is an educational console application demonstrating object-oriented programming, inheritance, collections, and separation of concerns. It is not presented as a production library platform.

## Author

**Anouar Belhassan** · [GitHub](https://github.com/BelAnouar) · [LinkedIn](https://www.linkedin.com/in/anouar-belhassan)
