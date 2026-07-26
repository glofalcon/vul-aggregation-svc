# vul-aggregation-svc

Initial Spring Boot setup using Boot 3.5.x and Java 21.

## Included Dependencies

- REST API: `spring-boot-starter-web`
- Unit testing: `spring-boot-starter-test`
- Integration testing: `spring-boot-testcontainers`, `testcontainers-junit-jupiter`
- Mapping: `mapstruct`
- Boilerplate reduction: `lombok`
- Logging: `spring-boot-starter-logging` (Logback)

## Build and Test

```bash
mvn clean verify
```

## Run

```bash
mvn spring-boot:run
```
