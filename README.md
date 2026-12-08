# Aftas API

Backend for Aftas, an app to organize fishing competitions.

## Features

- Competitions, members and fish species with their levels
- Recording hunts (catches) during a competition
- Member rankings per competition
- Sign up, login and email verification
- Roles and permissions with JWT
- Database migrations with Liquibase

## Stack

Java, Spring Boot, Spring Security, JWT, Spring Data JPA, PostgreSQL, Liquibase.

The Angular frontend is in [aftas-web](https://github.com/md-naciri/aftas-web).

## Run it

```bash
./mvnw spring-boot:run
```
