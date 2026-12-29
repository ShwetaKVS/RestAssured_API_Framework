# REST Assured API Automation Framework (Java 21 + Maven + JUnit 5)

A CI/CD-ready **REST Assured API testing framework** targeting [JSONPlaceholder](https://jsonplaceholder.typicode.com) and [ReqRes](https://reqres.in/api), featuring clean service clients, key design patterns, JSON Schema validation, parameterized tests, and **36 test executions**.

## Design Patterns Included
- **Singleton**: `ConfigManager` (single source of truth for config, env vars, and system properties)
- **Factory**: `SpecFactory` (reusable `RequestSpecification` and `ResponseSpecification` builders)
- **Facade / Service Client**: `PostClient`, `UserClient`, `CommentClient` (separates HTTP calls from assertions)
- **Builder**: `Post` POJO (readable, immutable-style request payloads)
- **Strategy**: `AuthStrategy` (swappable `Bearer`, `ApiKey`, or `None` authentication)
- **Filter / Interceptor**: `CorrelationIdFilter` (injects `X-Correlation-Id` on every request)
- **Object Mother / Test Data Factory**: `TestDataFactory` (centralized payload creation)

## Running Tests Locally
```bash
# Run smoke tests (fast PR check)
mvn test -Dgroups=smoke

# Run full suite (all 36 test executions)
mvn test

# Run with an API token override
mvn test -Dapi.token="your-token-here"
```

## CI/CD
GitHub Actions workflow is pre-configured in `.github/workflows/api-tests.yml`. It runs on pushes/PRs to `main` and `develop`, supports manual tag selection via `workflow_dispatch`, and uploads Surefire XML reports as artifacts.
