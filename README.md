# Cookiecutter Java Spring Boot REST API

A [Cookiecutter](https://github.com/cookiecutter/cookiecutter) template for creating production-ready Spring Boot REST API services with Java 21.

## Features

This template generates a fully-configured Spring Boot project with:

- **Java 21** and **Spring Boot 3.4.0**
- RESTful API structure with controllers, services, repositories, and models
- PostgreSQL database integration
- Optional Lombok for reducing boilerplate code
- Optional Swagger/OpenAPI documentation
- Optional Spring Boot Actuator for monitoring
- Optional Flyway for database migrations
- Optional Docker and Docker Compose configuration
- Optional CI/CD pipelines (GitLab CI and GitHub Actions)
- Comprehensive test structure (unit and integration tests)

## Prerequisites

- Python 3.7+ with [Cookiecutter](https://github.com/cookiecutter/cookiecutter) installed
- Java 21 (for running the generated project)
- Maven 3.6+ (for building the generated project)
- Docker (optional, if you include Docker support)

## Installation

Install cookiecutter if you haven't already:

```bash
pip install cookiecutter
```

## Usage

Generate a new Spring Boot project:

```bash
cookiecutter /path/to/cookiecutter-java
```

Or use it directly from a git repository (if hosted):

```bash
cookiecutter gh:yourusername/cookiecutter-java
```

## Template Variables

You'll be prompted to provide values for the following variables:

| Variable | Description | Default |
|----------|-------------|---------|
| `project_name` | Human-readable project name | `My REST Service` |
| `project_slug` | URL/filesystem-friendly project name | Auto-generated from project_name |
| `project_description` | Brief description of the project | `A Spring Boot REST API service` |
| `group_id` | Maven group ID | `com.example` |
| `artifact_id` | Maven artifact ID | Auto-generated from project_slug |
| `package_name` | Base Java package name | Auto-generated from group_id and project_slug |
| `java_version` | Java version | `21` |
| `spring_boot_version` | Spring Boot version | `3.4.0` |
| `database_name` | PostgreSQL database name | Auto-generated from project_slug |
| `database_user` | Database username | `postgres` |
| `database_password` | Database password | `postgres` |
| `database_port` | Database port | `5432` |
| `app_port` | Application port | `8080` |
| `author_name` | Your name | `Your Name` |
| `author_email` | Your email | `you@example.com` |
| `version` | Initial project version | `1.0.0-SNAPSHOT` |
| `use_lombok` | Include Lombok dependency | `y` |
| `include_swagger` | Include Swagger/OpenAPI | `y` |
| `include_actuator` | Include Spring Boot Actuator | `y` |
| `include_flyway` | Include Flyway migrations | `y` |
| `include_docker` | Include Docker configuration | `y` |
| `include_gitlab_ci` | Include GitLab CI configuration | `y` |
| `include_github_actions` | Include GitHub Actions workflow | `y` |
| `include_tests` | Include test examples | `y` |

## Project Structure

The generated project follows standard Maven conventions:

```
my-rest-service/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/myrestservice/
│   │   │       ├── config/          # Configuration classes
│   │   │       ├── controller/      # REST controllers
│   │   │       ├── dto/             # Data Transfer Objects
│   │   │       ├── exception/       # Exception handlers
│   │   │       ├── model/           # JPA entities
│   │   │       ├── repository/      # JPA repositories
│   │   │       └── service/         # Business logic
│   │   └── resources/
│   │       ├── db/migration/        # Flyway migration scripts
│   │       └── application.yml      # Application configuration
│   └── test/
│       └── java/
│           └── com/example/myrestservice/
│               ├── controller/      # Controller tests
│               ├── integration/     # Integration tests
│               └── service/         # Service tests
├── .github/workflows/               # GitHub Actions (if included)
├── .gitlab-ci.yml                   # GitLab CI (if included)
├── docker-compose.yml               # Docker Compose (if included)
├── Dockerfile                       # Dockerfile (if included)
└── pom.xml                          # Maven configuration
```

## Getting Started with Generated Project

After generating your project:

1. Navigate to the project directory:
   ```bash
   cd my-rest-service
   ```

2. Build the project:
   ```bash
   mvn clean install
   ```

3. If Docker is included, start the database:
   ```bash
   docker-compose up -d postgres
   ```

4. Run the application:
   ```bash
   mvn spring-boot:run
   ```

5. Access the API:
   - API endpoint: `http://localhost:8080/api`
   - Swagger UI (if included): `http://localhost:8080/swagger-ui.html`
   - Actuator (if included): `http://localhost:8080/actuator`

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the LICENSE file for details.
