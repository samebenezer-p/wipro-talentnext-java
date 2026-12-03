# Wipro TalentNext Java Full-Stack Program (2026)

Consolidated repository containing hands-on Java programming, Object-Oriented Programming, Collections, Servlets, JSP, Spring MVC, and Spring Boot coursework completed under the **Wipro TalentNext 2026** program.

---

## Repository Structure

| Module | Topic & Implementation | Technologies |
| :--- | :--- | :--- |
| [`01-logical-building-and-video-store/`](01-logical-building-and-video-store/) | Logical Building exercises (`L1`–`L5`) and OOP Video Rental Inventory mini-project (`Video`, `VideoStore`, `VideoLauncher`) | Java SE, OOP |
| [`03-oop-abstraction-packages-exceptions/`](03-oop-abstraction-packages-exceptions/) | Abstract classes, interfaces, packages, exception handling, and wrapper classes | Java SE |
| [`04-io-streams-collections-lambdas/`](04-io-streams-collections-lambdas/) | File I/O streams, Java Collections (`List`, `Set`, `Map`), Lambda expressions, Functional interfaces, and Stream API | Java 8+, Collections |
| [`05-numbers-and-strings/`](05-numbers-and-strings/) | Number manipulation and string processing programs | Java SE |
| [`06-servlets-intro/`](06-servlets-intro/) | Java Servlet web request/response basics | Jakarta/Java Servlets, HTML |
| [`07-jsp-inventory/`](07-jsp-inventory/) | JSP-based inventory and product pages | JSP, HTML |
| [`09-spring-mvc-student-management/`](09-spring-mvc-student-management/) | Spring MVC Student Management web application with DAO, Entity, Controller, and JSP views | Spring MVC, Maven, JSP |
| [`10-spring-boot-student-crud/`](10-spring-boot-student-crud/) | Spring Boot Student Management CRUD application with Spring Data JPA, Service layer, and JSP views | Spring Boot, Spring Data JPA, Maven |

---

## Running Modules

### Core Java Exercises (`01`–`05`)
```bash
javac Path/To/File.java
java ClassName
```

### Spring Boot Student Management CRUD (`10-spring-boot-student-crud`)
```bash
cd 10-spring-boot-student-crud/StudentManagementCRUD
./mvnw spring-boot:run
```

> **Note:** Original Git commit histories from the individual Wipro TalentNext exercise repositories were preserved using `git subtree`.
