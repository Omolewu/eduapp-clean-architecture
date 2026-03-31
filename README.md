<<<<<<< HEAD
# eduapp-clean-architecture
Learners Course Registration System API usin Clean Architecture
=======
﻿# EduApp

EduApp is a simple learner course registration system built with ASP.NET Core using Clean Architecture principles.

## Architecture

The solution follows Clean Architecture, separating concerns into distinct layers:

- **EduApp.Domain**  
  Core domain entities, value objects, and business rules.

- **EduApp.Application**  
  Application use cases, DTOs, interfaces, and business logic.

- **EduApp.Infrastructure**  
  Data access, external services, and framework-specific implementations.

- **EduApp.Api**  
  ASP.NET Core Web API exposing application functionality.

## Project Structure

```text
Src/
 ├── EduApp.Api
 ├── EduApp.Application
 ├── EduApp.Domain
 └── EduApp.Infrastructure

Tests/
 ├── EduApp.UnitTests
 └── EduApp.IntegrationTests
``
>>>>>>> 0ee1f59 (Initial Commit)
