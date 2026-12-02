# Movimo

A movie catalog and purchase web app based on the classic **Sakila** sample database schema. Users browse films, actors and categories, keep a watchlist, rate and discuss films, and buy films, with a PDF invoice sent by email.

## Features

- Browse and search films, actors and categories
- Film detail pages with ratings, comments and replies (with likes and dislikes)
- Personal **watchlist** and **watched films** lists, both searchable
- Buy a film: a PDF invoice is generated and emailed as a purchase confirmation
- Login for customers stored in the database

## Tech stack

| Part | Technology |
| --- | --- |
| Backend | Java 17, Spring Boot 3.3, Spring Security, Spring Data JPA, Spring Mail |
| Views | JSP and JSTL |
| Database | H2, filled with sample data from `data.sql` |
| PDF | iText, Apache PDFBox |

## Getting started

### Prerequisites

- JDK 17
- An SMTP account for purchase emails (for example [Mailtrap](https://mailtrap.io))

### Configuration

`src/main/resources/application.properties` isn't committed, so create it first. A minimal example:

```properties
spring.mvc.view.prefix=/WEB-INF/jsp/
spring.mvc.view.suffix=.jsp

spring.datasource.url=jdbc:h2:mem:movimo
spring.jpa.defer-datasource-initialization=true

spring.mail.host=your.smtp.host
spring.mail.port=587
spring.mail.username=your-username
spring.mail.password=your-password
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

The recipient address for purchase emails is set in `EmailService`.

### Run

```bash
./mvnw spring-boot:run
```

Open `http://localhost:8080` and log in with a sample customer from `data.sql`, for example `john.doe@example.com` / `password`.

## Project structure

```
src/main/java/com/omer/sakila/movimo/
├── controller/   # Films, actors, categories, comments, replies, purchases, menu
├── entity/       # Sakila entities (Film, Actor, Customer, Payment...) plus Comment, Reply, Rating, Purchase
├── repository/   # JPA repositories
├── security/     # Spring Security configuration
└── service/      # Business logic, PDF invoice and email
src/main/resources/
├── META-INF/resources/WEB-INF/jsp/   # JSP views
└── data.sql                          # Sample films, actors and customers
```
