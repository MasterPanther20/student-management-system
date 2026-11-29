# Student Management System — Academic Project Report

> **Course:** Enterprise Java Laboratory (Experiments 1–9)  
> **Author:** Daksh Tyagi — B.Tech, Information Technology, IIIT Sonepat  
> **Tech Stack:** Java 21 · Spring Boot 4.1.1 · Spring Data JPA · Hibernate · MySQL · Spring Security · Maven · JUnit 5

---

## Table of Contents

1. [Abstract & Academic Objectives](#1-abstract--academic-objectives)
2. [Technology Stack](#2-technology-stack)
3. [Codebase Structure & Component Analysis](#3-codebase-structure--component-analysis)
   - [3.1 Directory & Package Layout](#31-directory--package-layout)
   - [3.2 Build & Dependency Configuration (`pom.xml`)](#32-build--dependency-configuration-pomxml)
   - [3.3 Runtime Configuration (`application.properties`)](#33-runtime-configuration-applicationproperties)
   - [3.4 Domain Entities & Database Schema](#34-domain-entities--database-schema)
   - [3.5 Component-by-Component Responsibilities](#35-component-by-component-responsibilities)
   - [3.6 Complete REST API Surface (`HelloController`)](#36-complete-rest-api-surface-hellocontroller)
   - [3.7 Structural Observations & Test Suite Status](#37-structural-observations--test-suite-status)
4. [Three-Tier Architecture & Modularity in Spring Boot](#4-three-tier-architecture--modularity-in-spring-boot)
   - [4.1 The Classic Three-Tier Architecture Model](#41-the-classic-three-tier-architecture-model)
   - [4.2 How This Repository Maps to the Three-Tier Model](#42-how-this-repository-maps-to-the-three-tier-model)
   - [4.3 End-to-End Request Lifecycle](#43-end-to-end-request-lifecycle)
   - [4.4 Why Modularity & Separation of Responsibilities Matter](#44-why-modularity--separation-of-responsibilities-matter)
   - [4.5 Evolving Toward a Complete Enterprise 3-Tier Structure](#45-evolving-toward-a-complete-enterprise-3-tier-structure)
5. [Low-Level Design (LLD) Principles Applied](#5-low-level-design-lld-principles-applied)
   - [5.1 Single Responsibility Principle (SRP)](#51-single-responsibility-principle-srp)
   - [5.2 Dependency Inversion Principle (DIP) & Constructor Injection](#52-dependency-inversion-principle-dip--constructor-injection)
   - [5.3 Interface Segregation & Repository Abstraction](#53-interface-segregation--repository-abstraction)
   - [5.4 Open/Closed Principle (OCP) & Aspect-Style Extensibility](#54-openclosed-principle-ocp--aspect-style-extensibility)
   - [5.5 Encapsulation & Domain Entity Modeling](#55-encapsulation--domain-entity-modeling)
   - [5.6 Defensive HTTP Handling & Optional Chaining](#56-defensive-http-handling--optional-chaining)
   - [5.7 Summary Matrix of LLD Principles](#57-summary-matrix-of-lld-principles)
6. [Enterprise Java & Spring Boot Concepts: Implementation & Learnings](#6-enterprise-java--spring-boot-concepts-implementation--learnings)
   - [6.1 Spring Boot Auto-Configuration & Bootstrapping](#61-spring-boot-auto-configuration--bootstrapping)
   - [6.2 Maven Build System & Starter Dependency Management](#62-maven-build-system--starter-dependency-management)
   - [6.3 RESTful Web Services with Spring MVC](#63-restful-web-services-with-spring-mvc)
   - [6.4 Object-Relational Mapping (ORM) with JPA & Hibernate](#64-object-relational-mapping-orm-with-jpa--hibernate)
   - [6.5 Bidirectional JSON Serialization Management](#65-bidirectional-json-serialization-management)
   - [6.6 Spring Data JPA: Repositories, Derived Queries, Pagination & Sorting](#66-spring-data-jpa-repositories-derived-queries-pagination--sorting)
   - [6.7 Declarative Input Validation (Jakarta Bean Validation)](#67-declarative-input-validation-jakarta-bean-validation)
   - [6.8 Global Exception Handling (`@RestControllerAdvice`)](#68-global-exception-handling-restcontrolleradvice)
   - [6.9 Application Security with Spring Security](#69-application-security-with-spring-security)
   - [6.10 Automated Integration & Web-Layer Testing (`JUnit 5` & `MockMvc`)](#610-automated-integration--web-layer-testing-junit-5--mockmvc)
7. [Setup, Build & Execution](#7-setup-build--execution)
8. [Academic Information](#8-academic-information)

---

## 1. Abstract & Academic Objectives

The **Student Management System** is an enterprise-grade RESTful backend service developed using **Java 21** and **Spring Boot 4.1.1** as part of the **Enterprise Java Laboratory (Experiments 1–9)**. The project demonstrates the end-to-end engineering of a modular, database-backed web application—covering object-relational mapping (`Student` and `Course` one-to-many persistence in MySQL), Spring Data JPA derived queries, pagination and sorting, Jakarta Bean Validation, centralized exception handling, HTTP Basic security, and automated web-layer integration testing with `MockMvc`.

### Academic Objectives

1. **Enterprise Project Bootstrapping**: Configure a reproducible Maven build (`pom.xml`, Maven Wrapper) with Spring Boot starters.
2. **Layered & Modular Architecture**: Organize code across presentation (`controller`), persistence (`repository`), security (`config`), and error-handling (`exception`) packages, and evaluate alignment with the **3-Tier Architecture** standard.
3. **Low-Level Design (LLD) & SOLID Practices**: Apply constructor-based Dependency Inversion, Single Responsibility, encapsulation, and null-safe `Optional` pipelines.
4. **Relational Persistence (ORM)**: Model bidirectional `@OneToMany` / `@ManyToOne` associations with cascading lifecycles and circular-serialization protection.
5. **Querying & Scalability**: Leverage `JpaRepository` derived queries, `Pageable`, and `Sort` abstractions.
6. **Validation, Error Handling & Security**: Enforce `@Valid` domain constraints, unify error responses via `@RestControllerAdvice`, and secure endpoints with `SecurityFilterChain`.
7. **Automated Verification**: Validate application startup, endpoints, and validation responses using JUnit 5 and `MockMvc`.

---

## 2. Technology Stack

| Layer / Area | Technology | Version / Details |
| :--- | :--- | :--- |
| **Language** | Java | Java 21 |
| **Application Framework** | Spring Boot (`spring-boot-starter-parent`) | `4.1.1` |
| **Web / REST Layer** | Spring Web MVC (`spring-boot-starter-webmvc`) | Embedded server on port `8081`, Jackson JSON |
| **Persistence / ORM** | Spring Data JPA & Hibernate (`spring-boot-starter-data-jpa`) | `ddl-auto=update`, `show-sql=true` |
| **Relational Database** | MySQL (`com.mysql:mysql-connector-j`) | `jdbc:mysql://localhost:3306/studentdb` |
| **Input Validation** | Jakarta Bean Validation (`spring-boot-starter-validation`) | `@NotBlank`, `@Email`, `@Valid` |
| **Security** | Spring Security (`spring-boot-starter-security`) | `SecurityFilterChain` with HTTP Basic auth |
| **Build & Tooling** | Apache Maven & Maven Wrapper | `mvnw` / `mvnw.cmd`, `spring-boot-devtools` |
| **Testing** | JUnit 5 & Spring MockMvc (`spring-boot-starter-webmvc-test`) | `@SpringBootTest`, `@AutoConfigureMockMvc` |

---

## 3. Codebase Structure & Component Analysis

### 3.1 Directory & Package Layout

The codebase follows the standard Maven project layout (`src/main/java`, `src/main/resources`, `src/test/java`) under the base package `com.example.uit067.studentmanagement`:

```text
student-management/
├── src/
│   ├── main/
│   │   ├── java/com/example/uit067/studentmanagement/
│   │   │   ├── StudentManagementApplication.java # Spring Boot entry point (@SpringBootApplication)
│   │   │   ├── Student.java                      # JPA entity mapped to `students` table
│   │   │   ├── Course.java                       # JPA entity mapped to `course` table
│   │   │   ├── config/
│   │   │   │   └── SecurityConfig.java           # Spring Security filter chain & HTTP Basic setup
│   │   │   ├── controller/
│   │   │   │   └── HelloController.java          # 14 REST endpoints for students & courses
│   │   │   ├── exception/
│   │   │   │   └── GlobalExceptionHandler.java   # Centralized validation exception handler
│   │   │   └── repository/
│   │   │       ├── StudentRepository.java        # JpaRepository + derived query methods
│   │   │       └── CourseRepository.java         # JpaRepository for Course persistence
│   │   └── resources/
│   │       ├── application.properties            # Server, MySQL, Hibernate, and Security config
│   │       ├── static/                           # Static web assets directory
│   │       └── templates/                        # Server-side template directory
│   └── test/
│       └── java/com/example/uit067/studentmanagement/
│           └── StudentManagementApplicationTests.java # SpringBootTest + MockMvc integration tests
├── HELP.md                                      # Spring Initializr reference guide
├── mvnw / mvnw.cmd                              # Maven Wrapper executables (Unix / Windows)
├── pom.xml                                      # Maven Project Object Model & dependencies
└── README.md                                    # Complete academic project report
```

### 3.2 Build & Dependency Configuration (`pom.xml`)

The project inherits from `spring-boot-starter-parent` version `4.1.1` and targets **Java 21**. Maven Starters bundle compatible libraries to avoid version conflicts:

| Dependency | Scope | Role in Project |
| :--- | :--- | :--- |
| `spring-boot-starter-webmvc` | Compile | Embedded servlet container, Spring MVC dispatcher, Jackson JSON serialization |
| `spring-boot-starter-data-jpa` | Compile | Spring Data JPA repositories, Hibernate ORM, Jakarta Persistence (`jakarta.persistence.*`) |
| `spring-boot-starter-validation` | Compile | Jakarta Bean Validation (`@Valid`, `@NotBlank`, `@Email`) backed by Hibernate Validator |
| `spring-boot-starter-security` | Compile | Authentication and URL authorization via `SecurityFilterChain` |
| `mysql-connector-j` | Runtime | Official Type-4 MySQL JDBC driver for connecting to `studentdb` |
| `spring-boot-devtools` | Runtime (optional) | Fast restarts and developer ergonomics during local development |
| `spring-boot-starter-webmvc-test` | Test | JUnit 5, Spring TestContext, and `MockMvc` support for controller tests |

### 3.3 Runtime Configuration (`application.properties`)

Located in `src/main/resources/application.properties`, runtime behavior is externalized from Java source code:

- **Application & Server**: `spring.application.name=student-management` runs on `server.port=8081`.
- **Database Connection**: Connects via JDBC to `jdbc:mysql://localhost:3306/studentdb` using configured MySQL credentials.
- **Hibernate / JPA**:
  - `spring.jpa.hibernate.ddl-auto=update`: Automatically creates or alters database tables (`students`, `course`) to match JPA `@Entity` definitions on startup.
  - `spring.jpa.show-sql=true`: Logs generated SQL statements to stdout for debugging and educational inspection of ORM queries.
- **Default Security User**: Configures a default principal (`admin` / `admin123`) via `spring.security.user.name` and `spring.security.user.password`.

> **Engineering Note**: Storing database and security credentials directly in `application.properties` is convenient for local laboratory setups, whereas production deployments should inject them via environment variables or a secrets manager.

### 3.4 Domain Entities & Database Schema

The application models a bidirectional **One-to-Many** relationship between `Student` and `Course`:

```mermaid
erDiagram
    STUDENTS ||--o{ COURSE : "enrolls in (1:N)"
    STUDENTS {
        int id PK "AUTO_INCREMENT"
        varchar name "NOT NULL (@NotBlank)"
        varchar email "NOT NULL (@NotBlank, @Email)"
    }
    COURSE {
        int id PK "AUTO_INCREMENT"
        varchar course_name
        int credits
        int student_id FK "References students(id)"
    }
```

1. **`Student`** (`com.example.uit067.studentmanagement.Student`)
   - Mapped explicitly to table `students` via `@Table(name = "students")`.
   - Primary key `id` (`Integer`) uses `GenerationType.IDENTITY` for MySQL `AUTO_INCREMENT`.
   - Bean validation constraints: `@NotBlank` on `name`; `@NotBlank` and `@Email` on `email`.
   - Relationship field `courses` uses `@OneToMany(mappedBy = "student", cascade = CascadeType.ALL, orphanRemoval = true)` and `@JsonManagedReference` so saving or deleting a `Student` cascades to owned `Course` records while preventing circular JSON serialization.

2. **`Course`** (`com.example.uit067.studentmanagement.Course`)
   - Mapped to default entity table `course`.
   - Primary key `id` (`int`) uses `GenerationType.IDENTITY`.
   - Fields `courseName` (`String`) and `credits` (`int`).
   - Owning side of the relationship: `student` annotated with `@ManyToOne` and `@JsonBackReference`, creating the foreign key column linking each course to its enrolled student.

### 3.5 Component-by-Component Responsibilities

| Component | Package | Responsibility |
| :--- | :--- | :--- |
| `StudentManagementApplication` | `...studentmanagement` | Bootstraps Spring auto-configuration, component scanning, and the embedded web server. |
| `HelloController` | `...controller` | Defines 14 HTTP endpoints covering health checks, CRUD operations, search queries, pagination, sorting, and course enrollment. |
| `StudentRepository` | `...repository` | Inherits CRUD, `Pageable`, and `Sort` operations from `JpaRepository<Student, Integer>` and declares 3 derived query methods. |
| `CourseRepository` | `...repository` | Inherits standard persistence operations from `JpaRepository<Course, Integer>`. |
| `SecurityConfig` | `...config` | Configures the `SecurityFilterChain`: disables CSRF for stateless API testing, opens `GET /hello`, protects all other routes, and enables HTTP Basic auth. |
| `GlobalExceptionHandler` | `...exception` | Intercepts `MethodArgumentNotValidException` globally via `@RestControllerAdvice` and returns HTTP `400 Bad Request` with a field-to-message JSON map. |

### 3.6 Complete REST API Surface (`HelloController`)

All endpoints except `GET /hello` require **HTTP Basic Authentication** (`admin` / `admin123`).

| HTTP Method | Endpoint | Access | Request / Parameters | Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/hello` | Public (`permitAll`) | None | `String` (`"Hello, Spring Boot!"`) |
| `GET` | `/student` | Authenticated | None | Sample `Student` JSON (`Rahul`) |
| `GET` | `/students` | Authenticated | None | `List<Student>` |
| `POST` | `/students` | Authenticated | `@Valid @RequestBody Student` | Created `Student` (or `400` on validation error) |
| `GET` | `/students/{id}` | Authenticated | Path `id` (`int`) | `200 OK` with `Student` or `404 Not Found` |
| `PUT` | `/students/{id}` | Authenticated | Path `id`, `@Valid @RequestBody Student` | `200 OK` with updated `Student` or `404 Not Found` |
| `DELETE` | `/students/{id}` | Authenticated | Path `id` (`int`) | `200 OK` confirmation string or `404 Not Found` |
| `GET` | `/students/search/name/{name}` | Authenticated | Path `name` | `List<Student>` matching exact name |
| `GET` | `/students/search/name/contains/{keyword}` | Authenticated | Path `keyword` | `List<Student>` containing keyword |
| `GET` | `/students/search/email/{email}` | Authenticated | Path `email` | `List<Student>` matching email |
| `GET` | `/students/page` | Authenticated | Query `Pageable` (`page`, `size`, `sort`) | `Page<Student>` metadata + content |
| `GET` | `/students/sort/name` | Authenticated | None | `List<Student>` sorted ascending by `name` |
| `GET` | `/courses` | Authenticated | None | `List<Course>` |
| `POST` | `/students/{studentId}/courses` | Authenticated | Path `studentId`, `@RequestBody Course` | `200 OK` with saved `Course` or `404 Not Found` |

### 3.7 Structural Observations & Test Suite Status

- **Root-Level Entities**: `Student.java` and `Course.java` currently reside in the root package rather than a dedicated `entity/` or `model/` subpackage. Moving them into `model/` or `entity/` would make package boundaries uniform with `controller/`, `repository/`, `config/`, and `exception/`.
- **Test Suite (`StudentManagementApplicationTests`)**: Contains three `MockMvc` tests (`contextLoads`, `helloEndpointReturnsMessage`, `invalidStudentDataReturnsBadRequest`). Notably:
  - `invalidStudentDataReturnsBadRequest()` posts to `/students` without HTTP Basic credentials and checks for custom error strings (`"Student name is required"` and `"Please provide a valid email address"`), whereas `SecurityConfig` requires authentication on `/students` and `Student.java` relies on default Jakarta Bean Validation messages. Aligning security test setup (e.g., `@WithMockUser` or HTTP Basic headers) and custom validation messages in `@NotBlank(message = ...)` / `@Email(message = ...)` is a clear next improvement.
  - Because `@SpringBootTest` loads the full application context, running tests requires a reachable MySQL instance at `localhost:3306/studentdb` (or an H2 test profile).

---

## 4. Three-Tier Architecture & Modularity in Spring Boot

Enterprise Java applications built with Spring Boot are predominantly structured around the **3-Tier (Layered) Architecture**. This architectural style divides an application into distinct logical layers, each with a single, well-defined responsibility, improving modularity, maintainability, testability, and team scalability.

### 4.1 The Classic Three-Tier Architecture Model

In a standard Spring Boot backend, responsibilities are partitioned across three horizontal tiers supported by cross-cutting infrastructure and a shared domain model:

1. **Presentation / Web Tier (`@RestController`)**
   - **Responsibility**: Handle HTTP transport concerns—routing URLs, deserializing JSON payloads (`@RequestBody`), extracting path/query parameters (`@PathVariable`, `Pageable`), triggering input validation (`@Valid`), and returning appropriate HTTP status codes (`ResponseEntity`).
   - **Should NOT contain**: Direct SQL/JPA queries, database transaction management, or complex business rules.

2. **Business Logic / Service Tier (`@Service`)**
   - **Responsibility**: Enforce domain rules, orchestrate workflows across multiple repositories, manage transaction boundaries (`@Transactional`), map between DTOs and JPA entities, and throw domain-specific exceptions.
   - **Why it exists**: Decouples *how* data is exposed (HTTP/REST, CLI, messaging) from *how* data is stored (MySQL, PostgreSQL, external APIs).

3. **Data Access / Persistence Tier (`@Repository` / `JpaRepository`)**
   - **Responsibility**: Abstract database communication—executing CRUD operations, derived queries, pagination, and sorting via JPA/Hibernate against the relational database (`MySQL`).
   - **Should NOT contain**: HTTP response formatting or security checks.

### 4.2 How This Repository Maps to the Three-Tier Model

Because this repository evolved incrementally across **Enterprise Java Laboratory Experiments 1–9**, it implements a **Pragmatic 2-Tier Implementation** (Controller + Repository) backed by **Cross-Cutting Layers** (`config` and `exception`), while omitting the intermediate `@Service` tier for simplicity.

```mermaid
flowchart LR
    Client["HTTP Client / Browser"] --> Security["SecurityFilterChain<br/>(config/SecurityConfig.java)"]
    Security -->|Authenticated / Permitted| Controller["Presentation Tier<br/>(controller/HelloController.java)"]
    Controller -.->|Validation Failure| Advice["Cross-Cutting Error Handling<br/>(exception/GlobalExceptionHandler.java)"]
    Controller -->|"Direct Delegation (No Service Tier Yet)"| Repo["Data Access Tier<br/>(StudentRepository & CourseRepository)"]
    Repo --> Hibernate["Hibernate ORM / JPA"]
    Hibernate --> DB[("MySQL: studentdb<br/>students & course tables")]
```

| Architectural Role | Package / Files in This Repo | Current Status & Observations |
| :--- | :--- | :--- |
| **Presentation Tier** | `controller/HelloController.java` | Implemented. Handles all 14 REST endpoints, `@Valid` triggers, `Pageable`/`Sort` binding, and `ResponseEntity` construction. |
| **Business Logic Tier** | *(Not yet extracted)* | Currently embedded inside `HelloController` (e.g., checking `existsById` before deletion, linking `course.setStudent(student)` in `addCourseToStudent`, updating `name`/`email` in `updateStudent`). |
| **Data Access Tier** | `repository/StudentRepository.java`, `repository/CourseRepository.java` | Implemented cleanly via Spring Data `JpaRepository` interfaces without SQL boilerplate. |
| **Domain Model** | `Student.java`, `Course.java` | Implemented as JPA `@Entity` classes with Bean Validation and Jackson relationship annotations (currently placed in root package). |
| **Cross-Cutting: Security** | `config/SecurityConfig.java` | Implemented as an isolated filter chain intercepting requests *before* they reach `HelloController`. |
| **Cross-Cutting: Exceptions** | `exception/GlobalExceptionHandler.java` | Implemented via `@RestControllerAdvice` intercepting validation exceptions *after* controller binding fails. |

### 4.3 End-to-End Request Lifecycle

Tracing `POST /students` demonstrates how Spring Boot coordinates layers and cross-cutting filters without polluting business endpoints:

```mermaid
sequenceDiagram
    participant C as Client
    participant SF as SecurityFilterChain
    participant DS as DispatcherServlet
    participant HC as HelloController
    participant GH as GlobalExceptionHandler
    participant SR as StudentRepository
    participant DB as MySQL (studentdb)

    C->>SF: POST /students (Basic Auth + JSON)
    alt Missing or invalid credentials
        SF-->>C: 401 Unauthorized
    else Authenticated as admin
        SF->>DS: Forward request
        DS->>HC: Deserialize JSON & run @Valid on Student
        alt Bean Validation fails (@NotBlank / @Email)
            DS->>GH: MethodArgumentNotValidException
            GH-->>C: 400 Bad Request {field: errorMessage}
        else Validation passes
            HC->>SR: studentRepository.save(student)
            SR->>DB: INSERT INTO students (name, email) VALUES (?, ?)
            DB-->>SR: Generated ID & persisted row
            SR-->>HC: Saved Student entity
            HC-->>C: 200 OK (Student JSON)
        end
    end
```

### 4.4 Why Modularity & Separation of Responsibilities Matter

Separating packages by responsibility yields clear engineering benefits:

1. **Independent Evolution**: Changing authentication from HTTP Basic to JWT only touches `config/SecurityConfig.java`; `HelloController` and `StudentRepository` remain untouched.
2. **Centralized Policy Enforcement**: Validation formatting lives once in `GlobalExceptionHandler` instead of repeating `BindingResult` checks in every controller method.
3. **Database Portability**: `HelloController` programs against `StudentRepository` and `CourseRepository` interfaces, while Hibernate generates dialect-specific SQL. Switching from MySQL to PostgreSQL or H2 requires only `pom.xml` and `application.properties` changes.
4. **Clear Code Navigation**: Endpoint routes reside in `controller/`, query definitions in `repository/`, security policies in `config/`, and error schemas in `exception/`.

### 4.5 Evolving Toward a Complete Enterprise 3-Tier Structure

As the Student Management System grows beyond laboratory experiments (for example, enforcing duplicate-email checks, credit limits per student, or audit logging), the next architectural step is introducing a `service/` tier and DTOs:

```text
controller/StudentController.java   ──▶  HTTP mapping & DTO validation only
service/StudentService.java         ──▶  @Service + @Transactional business rules
repository/StudentRepository.java   ──▶  Pure database persistence
model/Student.java & Course.java    ──▶  Dedicated domain/entity package
dto/StudentRequest.java             ──▶  Decouples API contract from DB schema
```

- **Current strength**: Clean separation of HTTP routing (`controller`), persistence (`repository`), security (`config`), and error handling (`exception`).
- **Next maturity step**: Extracting orchestration logic from `HelloController` into `StudentService` and `CourseService` (and moving `Student`/`Course` into a `model/` package) completes the textbook Spring Boot 3-tier architecture where controllers never touch repositories directly.

---

## 5. Low-Level Design (LLD) Principles Applied

Maintainable Java backends rely on sound **Low-Level Design (LLD)** and **SOLID** principles at the class, interface, and method levels.

### 5.1 Single Responsibility Principle (SRP)

> *"A class should have one, and only one, reason to change."*

- **Applied**:
  - `GlobalExceptionHandler` (`exception/GlobalExceptionHandler.java`) is isolated solely to translating `MethodArgumentNotValidException` into HTTP `400 Bad Request` JSON error maps.
  - `SecurityConfig` (`config/SecurityConfig.java`) encapsulates authentication (`httpBasic`) and route authorization rules independently of business endpoints.
  - `StudentRepository` and `CourseRepository` (`repository/`) own persistence contracts for their respective aggregate entities.
  - `Student` and `Course` model domain state, validation constraints, and JPA associations without HTTP or database-connection concerns.
- **Improvement Opportunity**: `HelloController` currently handles health checks (`/hello`), `Student` CRUD/search/paging, and `Course` operations (`/courses`, `/students/{studentId}/courses`). Splitting it into `StudentController` and `CourseController` (backed by a `@Service` tier) enforces SRP more strictly.

### 5.2 Dependency Inversion Principle (DIP) & Constructor Injection

> *"High-level modules should not depend on low-level modules; both should depend on abstractions."*

In `HelloController.java`, dependencies are declared as `private final` interfaces and injected through the constructor:

```java
private final StudentRepository studentRepository;
private final CourseRepository courseRepository;

public HelloController(
        StudentRepository studentRepository,
        CourseRepository courseRepository) {
    this.studentRepository = studentRepository;
    this.courseRepository = courseRepository;
}
```

- **Immutability**: `final` fields guarantee dependencies cannot be reassigned after object construction.
- **Abstraction Over Implementation**: `HelloController` depends on `StudentRepository` and `CourseRepository` interfaces, never on Hibernate's `SimpleJpaRepository` or JDBC `Connection` objects; Spring Data injects runtime proxies via Inversion of Control (IoC).
- **Testability**: Explicit constructor parameters make dependencies transparent and unit testing with mocks straightforward.

### 5.3 Interface Segregation & Repository Abstraction

> *"Clients should not be forced to depend on interfaces they do not use."*

- `CourseRepository` extends `JpaRepository<Course, Integer>` without adding unused methods.
- `StudentRepository` extends `JpaRepository<Student, Integer>` and adds only the three query methods actually required by the controller: `findByName(String name)`, `findByNameContaining(String keyword)`, and `findByEmail(String email)`.
- Pagination and sorting reuse Spring Data's `Pageable` and `Sort` abstractions rather than custom wrapper types.

### 5.4 Open/Closed Principle (OCP) & Aspect-Style Extensibility

> *"Software entities should be open for extension, but closed for modification."*

- **Centralized Advice (`@RestControllerAdvice`)**: New endpoints using `@Valid` automatically inherit validation formatting from `GlobalExceptionHandler` without modifying existing handler code or duplicating `try/catch` blocks.
- **Derived Query Extension**: New query methods can be declared on `StudentRepository` by naming convention without changing existing repository or controller logic.
- **Filter Chain Composition (`SecurityFilterChain`)**: Additional `.requestMatchers(...)` rules can be added inside `SecurityConfig` without modifying any controller signature.

### 5.5 Encapsulation & Domain Entity Modeling

1. **State Encapsulation**: `Student` and `Course` keep all fields `private`, exposing controlled access through constructors (no-arg constructor required by JPA reflection plus parameterized constructors) and getters/setters.
2. **Defensive Collection Initialization**: `Student.courses` initializes eagerly to `new ArrayList<>()`, preventing `NullPointerException` before courses are added.
3. **Referential Integrity & Cascading**: `@OneToMany(mappedBy = "student", cascade = CascadeType.ALL, orphanRemoval = true)` ensures `Course` lifecycles follow their parent `Student` and prevents orphaned foreign keys.
4. **Infinite-Recursion Prevention**: `@JsonManagedReference` on `Student.courses` paired with `@JsonBackReference` on `Course.student` prevents cyclic `StackOverflowError` during Jackson JSON serialization.
5. **Improvement Opportunities**: Introducing Request/Response DTOs decouples HTTP contracts from JPA entity schemas (preventing mass assignment), and adding validation constraints (`@NotBlank`, `@Min`) plus `@Valid` on `Course` in `addCourseToStudent` makes input validation consistent across both entities.

### 5.6 Defensive HTTP Handling & Optional Chaining

In `HelloController`, lookups that may not find a record use Java `Optional<Student>` functional chaining (`map` / `orElse`) instead of null checks or uncaught exceptions:

- `getStudentById`: `studentRepository.findById(id).map(ResponseEntity::ok).orElse(ResponseEntity.notFound().build())`
- `updateStudent`: locates the record, updates `name` and `email`, saves, and returns `200 OK` or `404 Not Found`.
- `addCourseToStudent`: verifies the parent `Student` exists before calling `course.setStudent(student)` and saving, returning `404 Not Found` if `studentId` is absent.
- `deleteStudent`: checks `studentRepository.existsById(id)` before calling `deleteById(id)`.

### 5.7 Summary Matrix of LLD Principles

| Principle / Pattern | Where Observed | Concrete Mechanism |
| :--- | :--- | :--- |
| **Single Responsibility (SRP)** | `config/`, `exception/`, `repository/`, `controller/` | Each class owns one technical concern |
| **Dependency Inversion (DIP)** | `HelloController` constructor | Depends on `StudentRepository` & `CourseRepository` interfaces |
| **Inversion of Control (IoC)** | `@SpringBootApplication`, `@Bean`, `@RestController` | Spring container instantiates & wires beans |
| **Open/Closed (OCP)** | `GlobalExceptionHandler`, `StudentRepository` | Cross-cutting advice & declarative query extension |
| **Encapsulation** | `Student`, `Course` | `private` fields, constructors, getters/setters |
| **Serialization Safety** | `Student.courses`, `Course.student` | `@JsonManagedReference` / `@JsonBackReference` |
| **Null-Safe Functional Flow** | `HelloController` (`findById` endpoints) | `Optional.map(...).orElse(ResponseEntity.notFound().build())` |

---

## 6. Enterprise Java & Spring Boot Concepts: Implementation & Learnings

This section analyzes all ten core Enterprise Java and Spring Boot concepts applied across **Experiments 1–9** in the `student-management` repository—explaining **what each concept is**, **how it is implemented in this codebase**, and **what we learn from it**.

### 6.1 Spring Boot Auto-Configuration & Bootstrapping

- **Concept**: Spring Boot auto-configuration inspects classpath dependencies and automatically configures beans (embedded Tomcat/servlet server, Jackson JSON converter, Hibernate `EntityManagerFactory`, `DispatcherServlet`, and Spring Security filter chain) without manual XML setup.
- **How It Is Used in This Codebase**:
  - `StudentManagementApplication.java` is annotated with `@SpringBootApplication` (combining `@SpringBootConfiguration`, `@EnableAutoConfiguration`, and `@ComponentScan`) and launches the application via `SpringApplication.run(StudentManagementApplication.class, args)`.
  - `src/main/resources/application.properties` overrides defaults declaratively (`spring.application.name=student-management`, `server.port=8081`).
- **What We Learn**:
  - Convention over configuration eliminates legacy XML deployment descriptors (`web.xml`, `applicationContext.xml`).
  - Component scanning under `com.example.uit067.studentmanagement` automatically discovers `@RestController`, `@Configuration`, `@RestControllerAdvice`, and `JpaRepository` interfaces in subpackages.

### 6.2 Maven Build System & Starter Dependency Management

- **Concept**: Apache Maven standardizes project layout, compilation, testing, and transitive dependency resolution via a Project Object Model (`pom.xml`), while Spring Boot Starters group compatible libraries for specific capabilities.
- **How It Is Used in This Codebase**:
  - `pom.xml` inherits from `spring-boot-starter-parent` (`4.1.1`) and configures `<java.version>21</java.version>`.
  - Declares focused starters (`spring-boot-starter-webmvc`, `spring-boot-starter-data-jpa`, `spring-boot-starter-validation`, `spring-boot-starter-security`, `spring-boot-starter-webmvc-test`), runtime `mysql-connector-j`, and optional `spring-boot-devtools`.
  - Ships with `mvnw` and `mvnw.cmd` (Maven Wrapper) so any developer can build and test without installing Maven globally.
- **What We Learn**:
  - Parent POMs and starter BOMs (Bills of Materials) prevent transitive dependency version mismatches.
  - Separating dependency scopes (`compile`, `runtime`, `test`) keeps production builds minimal and test tooling isolated.

### 6.3 RESTful Web Services with Spring MVC

- **Concept**: Representational State Transfer (REST) models backend capabilities as HTTP resources manipulated through standard HTTP verbs (`GET`, `POST`, `PUT`, `DELETE`) and status codes.
- **How It Is Used in This Codebase**:
  - `HelloController.java` is annotated with `@RestController` (`@Controller` + `@ResponseBody`), mapping 14 endpoints across `@GetMapping`, `@PostMapping`, `@PutMapping`, and `@DeleteMapping`.
  - Uses `@PathVariable` to bind URI parameters (`{id}`, `{studentId}`, `{name}`, `{keyword}`, `{email}`), `@RequestBody` to deserialize incoming JSON into `Student` / `Course` objects, and `ResponseEntity<T>` to emit explicit `200 OK` or `404 Not Found` responses.
- **What We Learn**:
  - How HTTP semantics map cleanly to CRUD and nested resource creation (`POST /students/{studentId}/courses`).
  - Why returning `ResponseEntity` gives precise status-code control instead of returning `null` or raising unhandled `500` errors when an ID is missing.

### 6.4 Object-Relational Mapping (ORM) with JPA & Hibernate

- **Concept**: ORM maps object-oriented Java classes and entity associations onto relational database tables, columns, and foreign-key constraints, backed by Hibernate as the JPA provider.
- **How It Is Used in This Codebase**:
  - `Student.java` (`@Entity`, `@Table(name = "students")`) and `Course.java` (`@Entity`) define persistent entities with `@Id` and `@GeneratedValue(strategy = GenerationType.IDENTITY)` mapped to MySQL `AUTO_INCREMENT` primary keys.
  - Models a bidirectional 1:N association:
    ```java
    // In Student.java (inverse side)
    @OneToMany(mappedBy = "student", cascade = CascadeType.ALL, orphanRemoval = true)
    @JsonManagedReference
    private List<Course> courses = new ArrayList<>();

    // In Course.java (owning side)
    @ManyToOne
    @JsonBackReference
    private Student student;
    ```
  - `application.properties` sets `spring.jpa.hibernate.ddl-auto=update` for automatic schema synchronization and `spring.jpa.show-sql=true` to print generated SQL statements.
- **What We Learn**:
  - `mappedBy = "student"` marks `Student.courses` as the non-owning inverse side so Hibernate manages a single foreign key on `course` instead of creating an extra join table.
  - `CascadeType.ALL` and `orphanRemoval = true` propagate persistence and deletion cleanly from parent `Student` to child `Course` rows.

### 6.5 Bidirectional JSON Serialization Management

- **Concept**: Bidirectional JPA relationships create cyclic object graphs (`Student` -> `List<Course>` -> `Student` -> ...), which cause infinite recursion during JSON serialization unless explicitly broken.
- **How It Is Used in This Codebase**:
  - `Student.courses` uses `@JsonManagedReference` (serialized normally as part of `Student` JSON).
  - `Course.student` uses `@JsonBackReference` (omitted during serialization to break the cycle while remaining usable during deserialization/persistence).
- **What We Learn**:
  - Why naive bidirectional entities trigger Jackson `StackOverflowError`, and how `@JsonManagedReference` / `@JsonBackReference` (or dedicated response DTOs) prevent recursive JSON loops.

### 6.6 Spring Data JPA: Repositories, Derived Queries, Pagination & Sorting

- **Concept**: Spring Data JPA eliminates repetitive DAO/JDBC boilerplate by generating runtime proxy implementations from repository interfaces, supporting method-name query derivation, pagination, and sorting.
- **How It Is Used in This Codebase**:
  - `CourseRepository` extends `JpaRepository<Course, Integer>`, inheriting `save`, `findById`, `findAll`, `existsById`, and `deleteById` with zero implementation code.
  - `StudentRepository` extends `JpaRepository<Student, Integer>` and declares derived queries:
    ```java
    List<Student> findByName(String name);
    List<Student> findByNameContaining(String keyword);
    List<Student> findByEmail(String email);
    ```
  - `HelloController` uses `studentRepository.findAll(Pageable pageable)` on `GET /students/page` and `studentRepository.findAll(Sort.by("name"))` on `GET /students/sort/name`.
- **What We Learn**:
  - Method-name parsing generates parameterized, SQL-injection-safe JPQL/SQL queries (`WHERE name LIKE %?%`) purely from Java interface signatures.
  - `Pageable` and `Sort` enable scalable slice-based retrieval (`?page=0&size=5&sort=name,asc`) without loading full database tables into memory.

### 6.7 Declarative Input Validation (Jakarta Bean Validation)

- **Concept**: Bean Validation attaches constraint metadata directly to domain properties and triggers automatic verification at the web boundary before controller logic executes.
- **How It Is Used in This Codebase**:
  - `Student.java` annotates `name` with `@NotBlank` and `email` with `@NotBlank` + `@Email`.
  - `HelloController.java` enables validation on `POST /students` (`addStudent(@Valid @RequestBody Student student)`) and `PUT /students/{id}` (`updateStudent(..., @Valid @RequestBody Student updatedStudent)`).
- **What We Learn**:
  - Declarative constraints keep validation rules co-located with the model and prevent malformed payloads from reaching repositories or corrupting database state.
  - Consistency matters: applying the same `@Valid` + constraint pattern to `Course` ensures uniform data quality across all endpoints.

### 6.8 Global Exception Handling (`@RestControllerAdvice`)

- **Concept**: Aspect-oriented controller advice centralizes exception-to-HTTP-response translation across all `@RestController` classes in one place.
- **How It Is Used in This Codebase**:
  - `GlobalExceptionHandler.java` is annotated with `@RestControllerAdvice` and intercepts `MethodArgumentNotValidException`:
    ```java
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> handleValidationErrors(
            MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(error ->
                errors.put(error.getField(), error.getDefaultMessage()));
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(errors);
    }
    ```
- **What We Learn**:
  - Cross-cutting error formatting belongs outside individual controller methods, avoiding repeated `try/catch` or `BindingResult` boilerplate.
  - Returning a structured `{field: message}` JSON map with HTTP `400 Bad Request` gives API consumers clear, actionable feedback.

### 6.9 Application Security with Spring Security

- **Concept**: Spring Security places a servlet filter chain in front of `DispatcherServlet` to enforce authentication and route-level authorization policies before controller endpoints run.
- **How It Is Used in This Codebase**:
  - `SecurityConfig.java` exposes a `@Bean SecurityFilterChain`:
    ```java
    http
        .csrf(csrf -> csrf.disable())
        .authorizeHttpRequests(auth -> auth
            .requestMatchers(HttpMethod.GET, "/hello").permitAll()
            .anyRequest().authenticated())
        .httpBasic(withDefaults());
    ```
  - Default credentials (`admin` / `admin123`) are configured in `application.properties`.
- **What We Learn**:
  - How security filters decouple authentication from business endpoints and support mixed public (`GET /hello`) and protected (`/students`, `/courses`) routes.
  - Understanding production security gaps: disabling CSRF is common for stateless REST clients, whereas production apps should also use `BCryptPasswordEncoder`, JWT/OAuth2, and environment-injected credentials rather than plain-text properties.

### 6.10 Automated Integration & Web-Layer Testing (`JUnit 5` & `MockMvc`)

- **Concept**: `MockMvc` simulates HTTP requests through Spring's `DispatcherServlet`, filters, validation, and exception handlers in-process without needing an external HTTP client.
- **How It Is Used in This Codebase**:
  - `StudentManagementApplicationTests.java` uses `@SpringBootTest` and `@AutoConfigureMockMvc` with three `@Test` methods:
    - `contextLoads()`: Verifies the Spring application context starts cleanly.
    - `helloEndpointReturnsMessage()`: Performs `GET /hello` and asserts HTTP `200 OK` and body `"Hello, Spring Boot!"`.
    - `invalidStudentDataReturnsBadRequest()`: Performs `POST /students` with invalid JSON and checks HTTP `400 Bad Request` via `jsonPath`.
- **What We Learn**:
  - Automated `MockMvc` tests verify routing, JSON serialization, `@Valid` enforcement, and `@RestControllerAdvice` responses together.
  - Testing full Spring contexts also reveals real integration dependencies—such as needing authenticated test requests (`@WithMockUser`) when `SecurityConfig` is active, matching custom validation messages, and isolating test runs with an H2 profile when MySQL is unavailable.

---

## 7. Setup, Build & Execution

### Prerequisites

- **Java JDK 21**
- **MySQL Server** running on `localhost:3306` with database `studentdb` created:
  ```sql
  CREATE DATABASE IF NOT EXISTS studentdb;
  ```
- Update credentials in [`src/main/resources/application.properties`](src/main/resources/application.properties) to match your local MySQL setup if needed.

### Build & Run

```bash
# Clone the repository
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd student-management

# Run the application (macOS / Linux)
./mvnw spring-boot:run

# Run the application (Windows)
mvnw.cmd spring-boot:run
```

The server starts on **`http://localhost:8081`**.

### Quick Verification

```bash
# Public endpoint
curl http://localhost:8081/hello

# Authenticated endpoint (HTTP Basic)
curl -u admin:admin123 http://localhost:8081/students
```

### Run Automated Tests

```bash
# macOS / Linux
./mvnw test

# Windows
mvnw.cmd test
```

> **Note on Tests:** `@SpringBootTest` loads the full application context and connects to `jdbc:mysql://localhost:3306/studentdb`. Ensure MySQL is running before executing tests.

---

## 8. Academic Information

- **Author:** Daksh Tyagi
- **Program:** B.Tech – Information Technology
- **Institution:** Indian Institute of Information Technology (IIIT), Sonepat
- **Purpose:** Submitted as comprehensive academic documentation for the **Enterprise Java Laboratory (Experiments 1–9)**.
