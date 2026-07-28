# ReviewIn – Backend

ReviewIn is a peer review platform that enables teachers to create classes, manage assignments, grade submissions, and facilitate structured peer reviews. This backend provides secure REST APIs, authentication, file management, and database operations using Spring Boot.

---

## Features

- Secure user authentication with JWT
- Email OTP verification during registration
- Role-based access control (Teacher & Student)
- Class creation and enrollment management
- Assignment creation and submission
- File upload and download support
- Grade management
- Peer review workflow
- Input validation and global exception handling

---

## Tech Stack

- Java 17
- Spring Boot 3
- Spring Security
- JWT Authentication
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- JavaMailSender

---

## Project Architecture

```
Client (React)
       │
       ▼
Spring Boot REST APIs
       │
       ▼
Spring Security + JWT
       │
       ▼
Spring Data JPA
       │
       ▼
MySQL Database
```

---

## API Modules

- Authentication
- User Management
- Class Management
- Enrollment Management
- Assignment Management
- Submission Management
- Grade Management
- Peer Review Management

---

## Running the Project

### Clone Repository

```bash
git clone https://github.com/Abhirami-2006/Reviewin-backend.git
```

### Configure Environment Variables

Create a `.env` file:

```env
DB_NAME=reviewin_db
DB_USER=root
DB_PASS=your_password

JWT_SECRET=your_secret_key

MAIL_USERNAME=your_email@gmail.com
MAIL_PASSWORD=your_app_password
```

---

### Start Backend

```bash
mvn spring-boot:run
```

Backend runs at:

```
http://localhost:8080
```

---

## Database

Database: **MySQL**

Main tables include:

- Users
- OTP Verifications
- Classes
- Class Enrollments
- Assignments
- Submissions
- Grades
- Peer Reviews

---

## Team Project

This project was developed collaboratively by a team of three members.

### My Contributions

> Replace this section with your actual contributions.

Examples:

- Implemented backend REST APIs
- Developed authentication workflow
- Integrated MySQL database
- Tested and debugged APIs

---

## Future Enhancements

- Docker deployment
- AWS deployment
- Swagger/OpenAPI documentation
- Unit & Integration testing
- CI/CD pipeline

---

## License

Educational Project