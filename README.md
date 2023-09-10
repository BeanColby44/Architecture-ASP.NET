
# ASP.NET Core Vertical Slice Architecture

[![Build](../../actions/workflows/dotnet.yml/badge.svg)](../../actions/workflows/dotnet.yml)
[![CodeQL](../../actions/workflows/codeql-analysis.yml/badge.svg)](../../actions/workflows/codeql-analysis.yml)
[![DevSkim](../../actions/workflows/devskim-analysis.yml/badge.svg)](../../actions/workflows/devskim-analysis.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A modern RESTful Blog API built with ASP.NET Core 10, Vertical Slice Architecture, and CQRS.

The project demonstrates a practical approach to building scalable, maintainable, and feature-oriented backend applications using Domain-Driven Design (DDD), SOLID principles, and modern .NET development practices.

## Overview

The application organizes business functionality into independent vertical slices, allowing individual features to evolve without introducing unnecessary dependencies across the system.

## Architecture

![Vertical Slice Architecture](img/vertical-slice.png)

Each vertical slice contains its own requests, handlers, validators, responses, and related business logic.

### Key Features

- Vertical Slice Architecture
- CQRS with MediatR
- RESTful API development
- JWT authentication and authorization
- Domain-Driven Design (DDD)
- SOLID design principles
- Entity Framework Core integration
- Request validation and result handling
- Automated unit and integration testing
- CI/CD and security analysis with GitHub Actions

## Technology Stack

| Category | Technologies |
|---|---|
| Framework | ASP.NET Core 10 |
| Language | C# |
| Database | SQLite |
| ORM | Entity Framework Core 10 |
| Architecture | Vertical Slice, CQRS, DDD |
| Messaging | MediatR |
| Validation | FluentValidation |
| Object Mapping | AutoMapper |
| Result Handling | Ardalis.Result |
| Authentication | JWT |
| Testing | xUnit, FluentAssertions |
| API Documentation | Scalar |
| CI/CD | GitHub Actions |
| Security | CodeQL, DevSkim |

## Project Structure

```text
.
├── src/
│   └── Blog.PublicAPI/
│       ├── Data/
│       ├── Domain/
│       ├── Features/
│       └── Extensions/
├── test/
│   └── Blog.PublicAPI.Tests/
│       ├── UnitTests/
│       └── IntegrationTests/
├── img/
├── .github/
│   └── workflows/
├── LICENSE
└── README.md
```

- **Data:** Database context and EF Core configurations.
- **Domain:** Domain entities, aggregates, and business rules.
- **Features:** Feature-specific controllers, requests, handlers, and responses.
- **Extensions:** Dependency injection and infrastructure helpers.
- **Tests:** Unit and integration tests.

## Getting Started

### Prerequisites

- .NET 10 SDK
- Git
- Visual Studio, Visual Studio Code, or JetBrains Rider

### Installation

1. Clone this repository and open the project directory.

2. Restore project dependencies.

   ```bash
   dotnet restore
   ```

3. Build the solution.

   ```bash
   dotnet build
   ```

4. Run the API.

   ```bash
   dotnet run --project src/Blog.PublicAPI
   ```

5. Open the Scalar API documentation using the application URL displayed in the terminal.

   ```text
   http://localhost:{port}/scalar/v1
   ```

## API Endpoints

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| POST | `/api/auth` | Authenticate and obtain a JWT token | No |
| POST | `/api/users` | Register a new user | No |
| POST | `/api/posts` | Create a blog post | Required |
| GET | `/api/posts/{id}` | Retrieve a blog post by ID | No |

## Running Tests

Run all unit and integration tests:

```bash
dotnet test
```

## Engineering Practices

The project demonstrates the following software engineering practices:

- Feature-oriented application design
- Separation of commands and queries
- Modular and maintainable business logic
- Secure API authentication
- Automated request validation
- Database persistence with Entity Framework Core
- Automated testing and continuous integration

## Continuous Integration

GitHub Actions workflows provide:

- Automated .NET builds
- Automated test execution
- CodeQL security analysis
- DevSkim security scanning

## Contributing

Contributions, suggestions, and improvements are welcome.

Feel free to open an issue or submit a pull request.

## Acknowledgments

Based on the open-source ASP.NET Core Vertical Slice Architecture project by [jeangatto](https://github.com/jeangatto/ASP.NET-Core-Vertical-Slice-Architecture), distributed under the MIT License.

## License

This project is distributed under the [MIT License](LICENSE).
