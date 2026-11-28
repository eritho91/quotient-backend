# Quotient – Backend

Backend för Quotient, en webbaserad tjänst för kundhantering, offerter och AI-stödd kundkommunikation.

## Teknikstack
- Java 25
- Spring Boot
- Maven
- Spring Data JPA och Hibernate
- H2 (lokalt)
- PostgreSQL (planerad produktionsdatabas)
- Swagger / OpenAPI
- GitHub Actions

## Starta lokalt

Öppna projektet i IntelliJ och ange följande i Program arguments:

`--spring.profiles.active=local`

Starta applikationen.

- Backend: http://localhost:8080
- Swagger: http://localhost:8080/swagger-ui.html
- H2 Console: http://localhost:8080/h2-console

## CI

GitHub Actions bygger projektet och kör automatiserade tester vid push och pull requests mot main.

## Frontend

https://github.com/eritho91/quotient-frontend
