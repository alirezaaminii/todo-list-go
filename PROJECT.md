# Project Overview: Personal Task Management

## Goal

Build an API for managing personal tasks while learning backend development with Go. The project should ultimately be usable and provide opportunities to practice software design and Go capabilities.

## First-version scope

- User registration and login.
- Create, view, edit, and delete personal tasks.
- Set a status and due date for each task.
- Each user manages only their own tasks; sharing is outside the first version's scope.
- After the core features are ready, process reminders in the background and make them available as notifications through the API.
- A user interface is outside the current scope.

The exact statuses, reminder behavior, and API contract will be decided during design.

## Initial tools

As in the previous project, the starting stack is:

- Go and Fiber for the API.
- PostgreSQL and GORM for persistence.
- Viper for configuration and Cobra for application commands.
- Air for automatic reloads during development.
- golang-jwt for token-based authentication.
- Docker Compose to run PostgreSQL in the development environment.

Versions and the way each tool is used will be reviewed during setup.

## Architecture

Use Clean Architecture as a guide, keeping the design proportionate to the project's needs. The main dependency rule is that business rules must not depend on Fiber, GORM, PostgreSQL, or other infrastructure details.

- **Domain:** core entities and business rules.
- **Application:** use cases that coordinate domain behavior and declare the external capabilities they need.
- **Adapters and infrastructure:** HTTP handlers, database implementations, and other integrations that connect external tools to the application.
- **Composition:** application startup assembles the concrete dependencies and starts the server and, later, background processing.

Use interfaces at meaningful boundaries when they help decouple behavior or enable useful tests. Do not introduce an interface, layer, or generic abstraction for every type. Decide package layout and concrete boundaries when designing the project structure.

## Coding approach

- Separate responsibilities according to actual needs and avoid premature complexity.
- Share repeated code when its common purpose is clear; do not introduce abstractions by default.
- Handle errors explicitly and keep API responses consistent.
- Validate inputs, authenticate users, and check resource ownership where appropriate.
- Manage dependencies and configuration so important components can be tested.
- Write meaningful tests for important behavior, especially access control and reminder logic.
- Evolve the project structure gradually in response to real needs.

## Suggested learning path

There is no need to study every topic before starting. Review each area before the related implementation stage.

1. **Before API design and implementation:** Go packages, interfaces, and error handling; HTTP methods and status codes; Clean Architecture's dependency rule, use cases, and dependency injection.
2. **Before database implementation:** PostgreSQL relationships, constraints, indexes, and transactions; GORM models and migrations.
3. **Before authentication and authorization:** password hashing, the JWT lifecycle, and resource ownership checks.
4. **During implementation:** testing in Go with `testing` and `httptest`, and testing behavior without unnecessary reliance on implementation details.
5. **Before implementing reminders:** goroutines, channels, `context`, `time.Ticker`, and graceful shutdown of background processing; consider how to avoid duplicate processing.

## Next steps

1. Design database entities and relationships.
2. Choose a project structure and dependency boundaries suited to Clean Architecture and the requirements.
3. Set up the project and database.
4. Implement user accounts and task management.
5. Add reminder processing and related tests.
