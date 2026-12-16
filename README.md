<div align="center">

# ReviewIn — Backend

**Spring Boot · REST APIs · Academic Peer Review**

A Spring Boot backend for a collaborative peer-review platform supporting teacher and student workflows.

</div>

---

## Overview

ReviewIn is designed to help teachers manage classes and assignments while enabling students to submit work and participate in structured peer reviews.

This repository contains the backend service. The React frontend is maintained separately in [Reviewin-frontend](https://github.com/Abhirami-2006/Reviewin-frontend).

## Backend Capabilities

The documented backend scope includes:

- JWT-based authentication
- Email OTP verification during registration
- Role-based access for teachers and students
- Class creation and student enrollment
- Assignment creation and submission
- File upload and download
- Grade management
- Peer-review workflows
- Input validation and exception handling

## Technology Stack

| Area | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 3 |
| Security | Spring Security, JWT |
| Persistence | Spring Data JPA, Hibernate |
| Database | MySQL |
| Build | Maven |
| Email | Spring JavaMailSender |

## Architecture

```text
React frontend
      |
      v
Spring Boot REST API
      |
      +---- Spring Security and JWT
      |
      v
Spring Data JPA / Hibernate
      |
      v
MySQL
```

## Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/Abhirami-2006/Reviewin-backend.git
cd Reviewin-backend
```

### 2. Configure the database and credentials

Create a local environment configuration using the variable names expected by the application. Example values:

```env
DB_NAME=reviewin_db
DB_USER=root
DB_PASS=your_local_password
JWT_SECRET=replace_with_a_strong_secret
MAIL_USERNAME=your_email@example.com
MAIL_PASSWORD=your_mail_app_password
```

Do not commit real passwords, tokens, or mail credentials. Confirm the exact configuration keys against the application source before running.

### 3. Start the service

```bash
mvn spring-boot:run
```

The README's documented local service URL is:

```text
http://localhost:8080
```

## Main API Areas

- Authentication and user management
- Class and enrollment management
- Assignment management
- Submission and file handling
- Grades
- Peer reviews

For exact routes and request formats, refer to the controller implementations in the source.

## Related Repository

- **Frontend:** [Reviewin-frontend](https://github.com/Abhirami-2006/Reviewin-frontend)

## Team Project

ReviewIn was developed collaboratively by a team of three members. Individual contributions should be documented using the actual tasks completed by the repository owner; this README does not assume unverified ownership of backend modules.

## Potential Improvements

- Add API documentation with OpenAPI/Swagger
- Add unit and integration tests
- Add Docker-based local development
- Add deployment and CI/CD instructions

## Project Status

Academic team project. This repository documents the backend scope and setup; production readiness should not be inferred from the feature list alone.

---

<div align="center">

Built as a collaborative full-stack software engineering project.

</div>
