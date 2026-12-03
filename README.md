# Spring Boot Learning & Practice Repository

[![Java](https://img.shields.io/badge/Java-21-orange.svg)](https://openjdk.org/projects/jdk/21/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.0%20%7C%204.1.0-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Maven](https://img.shields.io/badge/Build-Maven%20Wrapper-blue.svg)](https://maven.apache.org/)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248.svg)](https://www.mongodb.com/)
[![Redis](https://img.shields.io/badge/Cache-Redis-DC382D.svg)](https://redis.io/)

A personal **Spring Boot learning and practice repository** containing hands-on backend projects, experimental prototypes, and structured study notes. Rather than serving as a single finished production product, this repository documents practical backend development exercises across REST APIs, database persistence, authentication, caching, scheduling, testing, logging, and configuration management.

This repository is useful for:
- Learning Spring Boot through practical, code-first implementations.
- Understanding layered backend architecture (`Controller -> Service -> Repository`).
- Exploring REST API design, JWT authentication, and role-based security.
- Practicing MongoDB integration and Redis cache-aside patterns.
- Understanding unit testing, Mockito test doubles, and Spring integration tests.
- Learning SLF4J/Logback logging, Spring profiles, and application configuration.
- Reviewing commonly used Spring annotations and bean lifecycle hooks.

---

## Table of Contents

- [Repository Overview & Architecture](#repository-overview--architecture)
- [Repository Structure](#repository-structure)
- [Projects](#projects)
  - [1. Journal App (`journal_app/`)](#1-journal-app-journal_app)
  - [2. Redis Cache Practice (`RedisCachePrac/demo/`)](#2-redis-cache-practice-rediscachepracdemo)
- [Technology Stack](#technology-stack)
- [API Documentation](#api-documentation)
- [Installation & Running Instructions](#installation--running-instructions)
- [Environment Configuration & Security](#environment-configuration--security)
- [Spring Boot Concepts & Learning Notes](#spring-boot-concepts--learning-notes)
  - [Configuration & Property Precedence](#configuration--property-precedence)
  - [Unit Testing & Mocking (Test Doubles)](#unit-testing--mocking-test-doubles)
  - [Spring Boot Logging (SLF4J & Logback)](#spring-boot-logging-slf4j--logback)
  - [Spring Profiles](#spring-profiles)
  - [`@PostConstruct` & Startup Caching](#postconstruct--startup-caching)
  - [Additional Concepts Demonstrated in Code](#additional-concepts-demonstrated-in-code)
- [Screenshots](#screenshots)
- [Learning Outcomes](#learning-outcomes)
- [Future Improvements](#future-improvements)

---

## Repository Overview & Architecture

The repository contains two separate Maven-based Spring Boot projects alongside VS Code workspace settings and root-level study notes:

```mermaid
flowchart TB
    Repo["Spring-boot Repository"]
    Repo --> Journal["journal_app/ (Spring Boot 3.5.0)"]
    Repo --> RedisPrac["RedisCachePrac/demo/ (Spring Boot 4.1.0)"]
    Repo --> Notes["README.md (Learning Notes)"]
    Repo --> VSCode[".vscode/ (IDE Launch & Settings)"]

    Journal --> JMongo["MongoDB (Users, Entries, Config)"]
    Journal --> JRedis["Redis (Weather API Cache)"]
    Journal --> JMail["SMTP Mail (Sentiment Reports)"]
    Journal --> JWeather["External Weather API (RestTemplate)"]

    RedisPrac --> RMongo["MongoDB (UserProfile)"]
    RedisPrac --> RRedis["Redis (Manual Cache-Aside)"]
```

---

## Repository Structure

```text
Spring-boot/
├── .vscode/
│   ├── launch.json                  # VS Code Java/Spring Boot launch configs
│   └── settings.json                # Workspace Java & Maven view settings
├── RedisCachePrac/
│   ├── .vscode/
│   │   └── settings.json            # Subproject VS Code Java settings
│   └── demo/                        # Experimental Redis + MongoDB practice app
│       ├── .mvn/wrapper/
│       ├── src/
│       │   ├── main/
│       │   │   ├── java/com/RedisCache/demo/
│       │   │   │   ├── DemoApplication.java
│       │   │   │   ├── config/RedisConfig.java
│       │   │   │   ├── controller/CacheController.java
│       │   │   │   ├── entity/UserProfile.java
│       │   │   │   ├── repository/UserProfileRepository.java
│       │   │   │   └── services/
│       │   │   │       ├── RedisService.java
│       │   │   │       └── UserProfileService.java
│       │   │   └── resources/application.yaml
│       │   └── test/java/com/RedisCache/demo/DemoApplicationTests.java
│       ├── mvnw
│       ├── mvnw.cmd
│       └── pom.xml
├── journal_app/                     # Multi-feature Spring Boot learning app
│   ├── .mvn/wrapper/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/journal_app/
│   │   │   │   ├── JournalApplication.java
│   │   │   │   ├── Utills/JwtUtil.java
│   │   │   │   ├── api/response/WeatherApiResponse.java
│   │   │   │   ├── cache/AppCache.java
│   │   │   │   ├── config/
│   │   │   │   │   ├── RedisConfig.java
│   │   │   │   │   └── Security.java
│   │   │   │   ├── controller/
│   │   │   │   │   ├── AdminController.java
│   │   │   │   │   ├── JournalEntryController.java
│   │   │   │   │   ├── PublicController.java
│   │   │   │   │   └── UserEntryController.java
│   │   │   │   ├── entity/
│   │   │   │   │   ├── ConfigJournalAppEntity.java
│   │   │   │   │   ├── JournalEntry.java
│   │   │   │   │   └── User.java
│   │   │   │   ├── enums/Sentiment.java
│   │   │   │   ├── filter/JwtFilter.java
│   │   │   │   ├── repository/
│   │   │   │   │   ├── ConfigJournalAppRepository.java
│   │   │   │   │   ├── JournalEntryRepository.java
│   │   │   │   │   ├── UserRepository.java
│   │   │   │   │   └── UserRepositoryImpl.java
│   │   │   │   ├── scheduler/UserScheduler.java
│   │   │   │   └── services/
│   │   │   │       ├── EmailService.java
│   │   │   │       ├── JournalEntryService.java
│   │   │   │       ├── RedisService.java
│   │   │   │       ├── UserDetailServiceImp.java
│   │   │   │       ├── UserService.java
│   │   │   │       └── WeatherService.java
│   │   │   └── resources/
│   │   │       ├── application.properties
│   │   │       ├── application-dev.yml
│   │   │       └── application-prod.yml
│   │   └── test/java/com/example/journal_app/
│   │       ├── JournalAppApplicationTests.java
│   │       ├── repository/UserRepositoryImplTest.java
│   │       └── serviceTest/
│   │           ├── EmailServiceTest.java
│   │           ├── RedisTest.java
│   │           ├── UserDetailServiceImpTest.java
│   │           └── UserServiceTest.java
│   ├── .gitignore
│   ├── mvnw
│   ├── mvnw.cmd
│   └── pom.xml
├── journalApp.log                   # Sample startup log from dev profile testing
├── Test.class                       # Local scratch compiled class
└── README.md
```

> **Note on Ignored Local Files:** `journal_app/.gitignore` ignores `*.yml`, `*.log`, `target/`, and `.vscode/`, though `application-dev.yml`, `application-prod.yml`, `journalApp.log`, and `.vscode/` are tracked in Git. A local `journal_app/src/main/resources/application.yml` may exist untracked for local profile configuration.

### Key Directories

| Directory | Purpose |
|---|---|
| `journal_app/` | Main Spring Boot `3.5.0` learning project with REST APIs, JWT security, MongoDB, Redis caching, scheduling, and mail |
| `RedisCachePrac/demo/` | Standalone Spring Boot `4.1.0` experimental project practicing manual Redis cache-aside with MongoDB |
| `.vscode/` | Root VS Code Java/Spring Boot launch configuration and workspace settings |
| `RedisCachePrac/.vscode/` | VS Code Java settings specific to the `RedisCachePrac` workspace |

---

## Projects

### 1. Journal App (`journal_app/`)

**Status:** Actively developed learning project (functional REST APIs, security, persistence, caching, scheduling, and mail integration, alongside learning-stage artifacts and live-service integration tests).

#### Purpose
`journal_app` is a backend REST API for managing user accounts and personal journal entries with sentiment tracking. It serves as the primary sandbox for practicing Spring Boot features together in a single codebase.

#### Core Architecture & Request Flow

```mermaid
flowchart LR
    Client["HTTP Client"] --> JwtFilter["JwtFilter (OncePerRequestFilter)"]
    JwtFilter --> Security["SecurityFilterChain"]
    Security --> Controllers["Controllers (Public / User / Journal / Admin)"]
    Controllers --> Services["Service Layer"]
    Services --> Repos["MongoDB Repositories & MongoTemplate"]
    Services --> Redis["RedisService (Weather Cache)"]
    Services --> Rest["RestTemplate (Weather API)"]
    Services --> Mail["EmailService (JavaMailSender)"]
    AppCache["AppCache (@PostConstruct)"] --> Repos
    Services --> AppCache
    Scheduler["UserScheduler (@Scheduled)"] --> Repos
    Scheduler --> Mail
```

#### Key Implemented Components

- **Entry Point ([`JournalApplication.java`](journal_app/src/main/java/com/example/journal_app/JournalApplication.java)):**
  - Enables `@SpringBootApplication`, `@EnableTransactionManagement`, and `@EnableScheduling`.
  - Registers `@Bean` definitions for `MongoTransactionManager`, `RestTemplate`, and `AuthenticationManager`.
- **Entities & Models:**
  - [`User`](journal_app/src/main/java/com/example/journal_app/entity/User.java) (`users` collection): Stores unique indexed `username`, BCrypt-encoded `password`, `roles`, `email`, `sentimentAnalysis` flag, and `@DBRef` references to `JournalEntry` documents.
  - [`JournalEntry`](journal_app/src/main/java/com/example/journal_app/entity/JournalEntry.java) (`journal_entries` collection): Stores `id`, `title`, `content`, `date` (`LocalDate`), and `sentiment` ([`Sentiment`](journal_app/src/main/java/com/example/journal_app/enums/Sentiment.java): `HAPPY`, `SAD`, `ANGRY`, `ANXIOUS`, `DISAPPOITMENT`).
  - [`ConfigJournalAppEntity`](journal_app/src/main/java/com/example/journal_app/entity/ConfigJournalAppEntity.java) (`config_journal_app` collection): Key-value configuration pairs loaded at startup.
  - [`WeatherApiResponse`](journal_app/src/main/java/com/example/journal_app/api/response/WeatherApiResponse.java): DTO mapping external weather JSON (`observation_time` via `@JsonProperty`, `temperature`, `weather_descriptions`) plus a local `origin` marker.
- **Security & JWT Authentication:**
  - [`Security`](journal_app/src/main/java/com/example/journal_app/config/Security.java): Configures `SecurityFilterChain` with CSRF disabled, `ROLE_ADMIN` required for `/admin/**`, authenticated access for `/journal/**` and `/user/**`, and public access for other routes (such as `/public/**`). Uses `BCryptPasswordEncoder` and `DaoAuthenticationProvider` via [`UserDetailServiceImp`](journal_app/src/main/java/com/example/journal_app/services/UserDetailServiceImp.java).
  - [`JwtFilter`](journal_app/src/main/java/com/example/journal_app/filter/JwtFilter.java) & [`JwtUtil`](journal_app/src/main/java/com/example/journal_app/Utills/JwtUtil.java): Extracts `Bearer <token>` from the `Authorization` header, validates token expiration, and populates `SecurityContextHolder`. Tokens are signed with HMAC-SHA using JJWT `0.12.5` with a 1-hour expiration.
- **Database & Custom Queries:**
  - Spring Data `MongoRepository` interfaces: [`UserRepository`](journal_app/src/main/java/com/example/journal_app/repository/UserRepository.java), [`JournalEntryRepository`](journal_app/src/main/java/com/example/journal_app/repository/JournalEntryRepository.java), [`ConfigJournalAppRepository`](journal_app/src/main/java/com/example/journal_app/repository/ConfigJournalAppRepository.java).
  - [`UserRepositoryImpl`](journal_app/src/main/java/com/example/journal_app/repository/UserRepositoryImpl.java): Uses `MongoTemplate` and `Criteria` (regex email match + `sentimentAnalysis == true`) to query users eligible for scheduled sentiment summaries.
- **External Weather API & Redis Caching:**
  - [`AppCache`](journal_app/src/main/java/com/example/journal_app/cache/AppCache.java): Uses `@PostConstruct` to preload `ConfigJournalAppEntity` entries from MongoDB into an in-memory `HashMap<String, String>` (including the `"weather_api"` URL template).
  - [`WeatherService`](journal_app/src/main/java/com/example/journal_app/services/WeatherService.java): Checks Redis first via [`RedisService`](journal_app/src/main/java/com/example/journal_app/services/RedisService.java) using key `weather_of_<city>`. On a cache miss, substitutes `{city}` and `{apiKey}` into the cached URL template, fetches weather data with `RestTemplate`, and stores the JSON response in Redis with a 300-second TTL.
- **Scheduled Sentiment Emails:**
  - [`UserScheduler`](journal_app/src/main/java/com/example/journal_app/scheduler/UserScheduler.java): Runs on a `@Scheduled(cron = "*/10 * * * * *")` schedule, filters each opted-in user's journal entries from the last 7 days, determines the most frequent `Sentiment`, and sends an email via [`EmailService`](journal_app/src/main/java/com/example/journal_app/services/EmailService.java).
- **Testing:**
  - [`UserDetailServiceImpTest`](journal_app/src/test/java/com/example/journal_app/serviceTest/UserDetailServiceImpTest.java): Pure Mockito unit test (`@Mock`, `@InjectMocks`) testing `loadUserByUsername`.
  - [`JournalAppApplicationTests`](journal_app/src/test/java/com/example/journal_app/JournalAppApplicationTests.java), [`UserRepositoryImplTest`](journal_app/src/test/java/com/example/journal_app/repository/UserRepositoryImplTest.java), [`EmailServiceTest`](journal_app/src/test/java/com/example/journal_app/serviceTest/EmailServiceTest.java): `@SpringBootTest` integration tests (require configured MongoDB/SMTP services).
  - [`RedisTest`](journal_app/src/test/java/com/example/journal_app/serviceTest/RedisTest.java): Currently marked `@Disabled`.
  - [`UserServiceTest`](journal_app/src/test/java/com/example/journal_app/serviceTest/UserServiceTest.java): Empty placeholder class.

#### Project Folder Structure (`journal_app/`)

```text
journal_app/src/main/
├── java/com/example/journal_app/
│   ├── JournalApplication.java      # Entry point, MongoTransactionManager, RestTemplate, AuthenticationManager
│   ├── Utills/JwtUtil.java          # JWT creation, parsing, and expiration validation
│   ├── api/response/                # WeatherApiResponse DTO
│   ├── cache/AppCache.java          # @PostConstruct startup config cache
│   ├── config/                      # SecurityFilterChain & RedisConfig
│   ├── controller/                  # Public, Journal, User, and Admin REST controllers
│   ├── entity/                      # User, JournalEntry, ConfigJournalAppEntity
│   ├── enums/Sentiment.java         # Sentiment enum values
│   ├── filter/JwtFilter.java        # OncePerRequestFilter for Bearer JWT auth
│   ├── repository/                  # MongoRepository interfaces & UserRepositoryImpl
│   ├── scheduler/UserScheduler.java # @Scheduled sentiment analysis email job
│   └── services/                    # Business logic, Email, Redis, Weather, and UserDetails services
└── resources/
    ├── application.properties       # Commented-out base property examples
    ├── application-dev.yml          # Dev profile (port 8081, /journal)
    └── application-prod.yml         # Prod profile (port 8082, /journal)
```

---

### 2. Redis Cache Practice (`RedisCachePrac/demo/`)

**Status:** Experimental practice project exploring manual Redis caching with MongoDB.

#### Purpose
`RedisCachePrac/demo` is a lightweight Spring Boot `4.1.0` sandbox created to practice storing and retrieving `UserProfile` objects using Redis as a manual cache layer in front of MongoDB.

#### What the Implementation Actually Demonstrates

- **Manual Cache-Aside Pattern (Not Spring Cache Annotations):**
  - This project does **not** use `@EnableCaching`, `@Cacheable`, `@CachePut`, or `@CacheEvict`.
  - Instead, [`RedisService`](RedisCachePrac/demo/src/main/java/com/RedisCache/demo/services/RedisService.java) directly injects `RedisTemplate<String, String>` and serializes/deserializes [`UserProfile`](RedisCachePrac/demo/src/main/java/com/RedisCache/demo/entity/UserProfile.java) instances as JSON strings using Jackson 3 (`tools.jackson.databind.ObjectMapper`), setting a TTL of `330` seconds (`TimeUnit.SECONDS`).
- **MongoDB Persistence:**
  - [`UserProfileRepository`](RedisCachePrac/demo/src/main/java/com/RedisCache/demo/repository/UserProfileRepository.java) extends `MongoRepository<UserProfile, String>` and provides `findByName(String name)` backed by MongoDB database `RedisCachePractice`.
- **Current Experimental Notes in Source Code:**
  - [`RedisConfig`](RedisCachePrac/demo/src/main/java/com/RedisCache/demo/config/RedisConfig.java) uses `@Configurable` instead of `@Configuration` / `@Bean`, so Spring Boot's auto-configured `RedisTemplate` / `StringRedisTemplate` handles injection at runtime.
  - In [`UserProfileService.getUser`](RedisCachePrac/demo/src/main/java/com/RedisCache/demo/services/UserProfileService.java), cache reads look up `username`, whereas cache writes store the value under `username + "_info"` — a leftover detail from experimentation worth noting when testing cache hits.
  - [`UserProfile`](RedisCachePrac/demo/src/main/java/com/RedisCache/demo/entity/UserProfile.java) defines `@Document(collection = "userProfile\r\n\r\n")`.

#### Cache Workflow

```mermaid
flowchart TD
    Req["GET /user/getUser/{name}"] --> Check["RedisService.get(...)"]
    Check -->|Cache Hit| ReturnCache["Return Cached UserProfile"]
    Check -->|Cache Miss| QueryDB["UserProfileRepository.findByName(name)"]
    QueryDB -->|Found in MongoDB| SaveCache["RedisService.set(key, user, 330s TTL)"]
    SaveCache --> ReturnDB["Return UserProfile (200 OK)"]
    QueryDB -->|Not Found| NotFound["Return 404 Not Found"]
```

---

## Technology Stack

Because the two projects were initialized at different times, they use different Spring Boot versions and starter artifacts:

| Category | `journal_app/` | `RedisCachePrac/demo/` |
|---|---|---|
| **Language** | Java 21 | Java 21 |
| **Framework** | Spring Boot `3.5.0` | Spring Boot `4.1.0` |
| **Build Tool** | Maven (Wrapper `3.9.12`) | Maven (Wrapper `3.9.16`) |
| **Web Starter** | `spring-boot-starter-web` | `spring-boot-starter-webmvc` |
| **Database** | MongoDB (`spring-boot-starter-data-mongodb`) | MongoDB (`spring-boot-starter-data-mongodb`) |
| **Caching** | Redis (`spring-boot-starter-data-redis`) + in-memory `HashMap` | Redis (`spring-boot-starter-data-redis`) |
| **Security & Auth** | Spring Security + JJWT (`0.12.5`) | Not used |
| **Email** | `spring-boot-starter-mail` | Not used |
| **Monitoring** | `spring-boot-starter-actuator` | Not used |
| **Testing** | `spring-boot-starter-test` (JUnit 5, Mockito) | `spring-boot-starter-webmvc-test`, `spring-boot-starter-data-mongodb-test` |
| **Logging** | SLF4J & Logback (Spring Boot default) | SLF4J & Logback (`@Slf4j`) |
| **Developer Utilities** | Lombok (`1.18.38`) | Lombok |

---

## API Documentation

### Journal App (`journal_app/`)

> **Context Path Note:** When running with the `dev` (`8081`) or `prod` (`8082`) profiles in `application-dev.yml` / `application-prod.yml`, `server.servlet.context-path` is set to `/journal` (so endpoints are prefixed with `/journal`, e.g., `/journal/public/login`). The endpoints below show the controller mappings directly.

#### Public Endpoints (`PublicController` — `/public`) — No Authentication Required

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/public` | Returns a welcome HTML greeting message. |
| `GET` | `/public/{username}` | Retrieves a user record by username. |
| `POST` | `/public/signup` | Registers a new user with a BCrypt-encoded password. |
| `POST` | `/public/login` | Authenticates username/password and returns a JWT token string. |

#### Journal Endpoints (`JournalEntryController` — `/journal`) — JWT Authentication Required

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/journal` | Returns all journal entries belonging to the authenticated user. |
| `GET` | `/journal/getContent/{id}` | Returns a specific journal entry by ID if owned by the authenticated user. |
| `POST` | `/journal` | Creates a new journal entry and links it to the authenticated user. |
| `PUT` | `/journal/id/{id}` | Updates the title and/or content of an existing entry owned by the authenticated user. |
| `DELETE` | `/journal/id/{id}` | Deletes a journal entry by ID and removes its reference from the user. |

#### User Endpoints (`UserEntryController` — `/user`) — JWT Authentication Required

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/user` | Returns a personalized greeting containing current weather info for `"Rajkot"` (cached in Redis or fetched via external API). |
| `PUT` | `/user` | Updates the authenticated user's username and password. |
| `DELETE` | `/user/{username}` | Deletes a user record by username. |

#### Admin Endpoints (`AdminController` — `/admin`) — `ROLE_ADMIN` Required

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/admin/allUser` | Returns all registered users. |
| `POST` | `/admin/create-admin-User` | Creates a user with `USER` and `ADMIN` roles. |

---

### Redis Cache Practice (`RedisCachePrac/demo/`)

#### User Profile Cache Endpoints (`CacheController` — `/user`) — No Authentication

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/user/getUser/{name}` | Looks up a `UserProfile` in Redis first, falls back to MongoDB on cache miss, and caches the result with a 330s TTL. |
| `POST` | `/user/create-user` | Saves a `UserProfile` document directly to MongoDB. |

---

## Installation & Running Instructions

### Prerequisites

- **Java Development Kit (JDK) 21** (required by both `pom.xml` files)
- **Maven** or the included **Maven Wrapper** (`mvnw.cmd` on Windows / `./mvnw` on Linux/macOS)
- **MongoDB** (local instance on `localhost:27017` or MongoDB Atlas URI)
- **Redis Server** (required on `localhost:6379` for `RedisCachePrac/demo`, and required by `journal_app` when calling weather/Redis features or configured Redis URL)
- **IDE (Optional):** VS Code with Java Extension Pack & Spring Boot Extension Pack (workspace settings are provided in `.vscode/`)

---

### Setup: Journal App (`journal_app/`)

1. **Clone the repository and navigate to the project directory:**

   ```powershell
   git clone https://github.com/rathod-falgun/Spring-boot.git
   cd Spring-boot\journal_app
   ```

2. **Configure MongoDB, Redis, Mail, and Weather properties:**
   - The tracked `application-dev.yml` (`port: 8081`, `context-path: /journal`) and `application-prod.yml` (`port: 8082`, `context-path: /journal`) expect local MongoDB on `localhost:27017` (database `test`).
   - Create or update a local `src/main/resources/application.yml` (git-ignored via `*.yml`) or pass environment variables (see [Environment Configuration & Security](#environment-configuration--security)).
   - Note that `EmailService` reads `${spring.mail.username}` and `WeatherService` reads `${Weather.apiKey}`, so these properties must be defined (either in config or via environment/CLI overrides) for the application context to start.

3. **Build and download dependencies:**

   ```powershell
   .\mvnw.cmd clean compile
   ```

4. **Run the application (for example, using the `dev` profile):**

   ```powershell
   .\mvnw.cmd spring-boot:run -Dspring-boot.run.profiles=dev
   ```

5. **Run unit tests:**
   - Note that `@SpringBootTest` classes (`JournalAppApplicationTests`, `UserRepositoryImplTest`, `EmailServiceTest`) connect to configured MongoDB/SMTP services, while `UserDetailServiceImpTest` uses Mockito without external services:

   ```powershell
   .\mvnw.cmd test -Dtest=UserDetailServiceImpTest
   ```

6. **Verify it is running:**
   - With `dev` profile (`port: 8081`, `context-path: /journal`), open or request:
     `http://localhost:8081/journal/public`

---

### Setup: Redis Cache Practice (`RedisCachePrac/demo/`)

1. **Navigate to the project directory:**

   ```powershell
   cd Spring-boot\RedisCachePrac\demo
   ```

2. **Start MongoDB and Redis locally:**
   - `application.yaml` is configured for:
     - **Redis:** `localhost:6379`
     - **MongoDB:** `localhost:27017` (database: `RedisCachePractice`)
     - **Server Port:** `8082`
   - Ensure both MongoDB and Redis are running locally (for example, Redis via Windows service, WSL2, or Docker: `docker run -d -p 6379:6379 redis`).

3. **Build and run the application:**

   ```powershell
   .\mvnw.cmd spring-boot:run
   ```

4. **Test the endpoints:**
   - Create a user profile (`POST http://localhost:8082/user/create-user`) with JSON body containing `name` and `age`.
   - Fetch the user profile (`GET http://localhost:8082/user/getUser/{name}`) and inspect Redis keys (e.g., via `redis-cli KEYS *`).

---

## Environment Configuration & Security

Both projects rely on external connection settings and secrets that should **never** be committed to version control.

### Configuration Variables Used by `journal_app/`

Use safe environment variables or an untracked `application.yml` / `.env` file (referenced by `.vscode/launch.json`) instead of hardcoding values:

| Property / Environment Variable | Purpose | Example Placeholder |
|---|---|---|
| `SPRING_DATA_MONGODB_URI` (`spring.data.mongodb.uri`) | MongoDB Atlas or server connection URI | `mongodb+srv://user:password@cluster.example.net/test` |
| `SPRING_DATA_REDIS_URL` (`spring.data.redis.url`) | Redis connection URL (or use `host`/`port`) | `redis://default:password@host:port` |
| `SPRING_MAIL_HOST` (`spring.mail.host`) | SMTP mail server host | `smtp.gmail.com` |
| `SPRING_MAIL_PORT` (`spring.mail.port`) | SMTP server port | `587` |
| `SPRING_MAIL_USERNAME` (`spring.mail.username`) | Sender email address for `EmailService` | `your_email@example.com` |
| `SPRING_MAIL_PASSWORD` (`spring.mail.password`) | SMTP app password / credential | `your_smtp_app_password` |
| `WEATHER_APIKEY` (`Weather.apiKey`) | API key injected into the weather URL template | `your_weather_api_key` |

### Configuration Settings Used by `RedisCachePrac/demo/`

Configured in [`application.yaml`](RedisCachePrac/demo/src/main/resources/application.yaml) with local defaults (`localhost:6379` for Redis, `localhost:27017` / `RedisCachePractice` for MongoDB, port `8082`). These can also be overridden with standard Spring Boot environment variables (`SPRING_DATA_REDIS_HOST`, `SPRING_DATA_REDIS_PORT`, `SPRING_DATA_MONGODB_HOST`, `SPRING_DATA_MONGODB_PORT`, `SPRING_DATA_MONGODB_DATABASE`).

### Security Observations & Recommendations

- **Git Ignore Status:** `journal_app/.gitignore` excludes `*.yml` and `*.log` (keeping local `application.yml` out of Git), while `RedisCachePrac/demo/.gitignore` ignores `target/` and IDE files. However, there is currently **no root `.gitignore`** to exclude `${workspaceFolder}/.env` (referenced in `.vscode/launch.json`). Adding a root `.gitignore` with `.env`, `*.log`, and `*.class` is recommended.
- **JWT Signing Key:** In `JwtUtil.java`, `SECRET_KEY` is currently defined as a literal string in source code. For better security practices, inject it via `@Value("${jwt.secret}")` from an environment variable.
- **Externalized Config:** `AppCache` loads the `"weather_api"` URL template from the MongoDB `config_journal_app` collection, keeping the endpoint template configurable without code changes.

---

## Spring Boot Concepts & Learning Notes

The sections below preserve and organize the study notes collected in this repository alongside the verified implementations.

### Configuration & Property Precedence

Spring Boot supports both `.properties` and `.yml` / `.yaml` configuration files:

- **`application.properties`:** Key-value format (`app.name=Journal_app`).
- **`application.yml` / `application.yaml`:** Indentation-based hierarchical format:

  ```yaml
  app:
    name: Journal_app
  ```

- **Precedence:**
  - **Command-line arguments** (e.g., `--server.port=8085`) take higher precedence than configuration files.
  - When both `application.properties` and `application.yml` exist in the same location and define the same property, **`application.properties` takes precedence over `application.yml`**.
  - Profile-specific files (such as `application-dev.yml` or `application-prod.yml`) override properties in the base `application.yml` when that profile is active.
  - Simplified precedence order among these sources:

    `Command Line Arguments > Profile-Specific Config > application.properties > application.yml`

---

### Unit Testing & Mocking (Test Doubles)

Mocking replaces real dependencies (databases, external APIs, mail servers) with **Test Doubles** so components can be tested in isolation, under controlled conditions, and without slow external calls.

#### 1. Mock
- **Definition:** A test double created to **verify interactions** between objects.
- **Purpose:** Confirm that expected methods were called with the right arguments.
- **Characteristics:**
  - Checks whether methods were called correctly.
  - Verifies method arguments and call counts.
  - Fails the test if expectations are not met.
- **Example (Mockito):**
  Verify that `sendEmail()` is called after successful user registration:
  ```java
  verify(emailService).sendEmail(user);
  ```

#### 2. Stub
- **Definition:** A test double that returns **predefined responses** to method calls.
- **Purpose:** Supply controlled test data and isolate dependencies.
- **Characteristics:**
  - Returns fixed/configured data.
  - Does not verify interactions.
  - Used to isolate the unit under test from real repositories or APIs.
- **Example (Mockito):**
  Return a predefined user object instead of querying a real database (as also practiced in `UserDetailServiceImpTest.java`):
  ```java
  when(userRepository.findByUsername(anyString()))
      .thenReturn(mockUser);
  ```

#### 3. Fake
- **Definition:** A **simplified working implementation** of a real component.
- **Purpose:** Provide realistic behavior without heavyweight external infrastructure.
- **Characteristics:**
  - Contains actual working logic.
  - Simpler than the real implementation.
  - Commonly used for fast, self-contained tests.
- **Example:**
  Using an in-memory map instead of a real database:
  ```java
  Map<Long, User> fakeDatabase = new HashMap<>();
  ```

#### 4. Spy
- **Definition:** A wrapper around a **real object** (or partial mock) that executes real behavior by default while recording method calls for later verification.
- **Purpose:** Inspect interactions on a real instance or selectively stub specific methods.
- **Characteristics:**
  - Tracks method calls and arguments.
  - Delegates to the real object's methods unless explicitly stubbed.
  - Allows post-execution verification without failing automatically on unverified calls.
- **Example (Mockito):**
  Track how many times a method on a spied object was called:
  ```java
  UserService spyService = spy(realUserService);
  // ... invoke code under test ...
  verify(spyService, times(2)).getUserById(1L);
  ```

#### Test Doubles Comparison

| Type | Purpose | Verifies Calls | Returns Data |
|---|---|---|---|
| **Mock** | Verify interactions | Yes | Optional |
| **Stub** | Provide predefined test data | No | Yes (configured) |
| **Fake** | Simplified working implementation | No | Yes (computed) |
| **Spy** | Record interactions on real object | Yes (after execution) | Uses real behavior (unless stubbed) |

---

### Spring Boot Logging (SLF4J & Logback)

Spring Boot records runtime events using **SLF4J** as the logging facade/API and **Logback** as the default logging implementation, auto-configured out of the box.

#### Logging Architecture

```mermaid
flowchart LR
    Code["Application Code"] --> SLF4J["SLF4J API"]
    SLF4J --> Logback["Logback Implementation"]
    Logback --> Console["ConsoleAppender"]
    Logback --> File["FileAppender / RollingFileAppender"]
    Logback --> External["External Appenders"]
```

#### Key Concepts

| Concept | Role |
|---|---|
| **SLF4J** | Logging facade/API — decouples application code from the underlying logging framework |
| **Logback** | Default Spring Boot logging implementation — formats and routes logs |
| **Log Levels** | `TRACE < DEBUG < INFO < WARN < ERROR` |
| **Appenders** | Output destinations (`ConsoleAppender`, `FileAppender`, `RollingFileAppender`, external sinks) |
| **MDC** | Mapped Diagnostic Context — thread-local map for request tracing (e.g., `MDC.put("requestId", uuid)`) |

#### Usage in Code

- Using `LoggerFactory` directly (as seen in `PublicController.java`):
  ```java
  private static final Logger logger = LoggerFactory.getLogger(PublicController.class);
  ```
- Using Lombok's `@Slf4j` (as used in `UserService.java`, `EmailService.java`, `RedisService.java`, and `UserScheduler.java`):
  ```java
  log.info("Processing order: {}", orderId);
  log.error("Payment failed for order: {}", orderId, exception);
  ```
- Always use `{}` placeholders instead of string concatenation so arguments are formatted only when the log level is enabled.

#### Configuration Notes

- **Via `application.properties`:**
  ```properties
  logging.level.root=WARN
  logging.level.com.myapp=DEBUG
  logging.file.name=logs/app.log
  logging.pattern.console=%d{HH:mm:ss} %-5level [%logger{20}] - %msg%n
  ```
- **`logback-spring.xml` vs `logback.xml`:** Prefer `logback-spring.xml` when you need Spring profile tags (`<springProfile>`) or Spring Environment properties. If `logback.xml` is placed on the classpath, Logback loads it directly before Spring initializes its extensions.
- **Rolling File Logs:** Use `RollingFileAppender` paired with `TimeBasedRollingPolicy` (or `SizeAndTimeBasedRollingPolicy`) to rotate log files by date/size.
- **Switching to Log4j2:** Exclude `spring-boot-starter-logging` from `spring-boot-starter` and add `spring-boot-starter-log4j2`.
- **Example `logback.xml` Structure (from repository study notes):**
  ```xml
  <configuration>
      <appender name="myConsoleAppender" class="ch.qos.logback.core.ConsoleAppender">
          <encoder>
              <pattern>%d{HH:mm:ss} %-5level [%logger{20}] - %msg%n</pattern>
          </encoder>
      </appender>

      <appender name="myFileAppender" class="ch.qos.logback.core.FileAppender">
          <encoder>
              <pattern>%d{HH:mm:ss} %-5level [%logger{20}] - %msg%n</pattern>
          </encoder>
          <file>journalApp.log</file>
      </appender>

      <root level="INFO">
          <appender-ref ref="myConsoleAppender"/>
          <appender-ref ref="myFileAppender"/>
      </root>
  </configuration>
  ```
  *(Sample output from testing Logback console/file patterns is visible in `journalApp.log` at the repository root.)*

---

### Spring Profiles

Spring Profiles allow you to separate environment-specific configuration and selectively register beans per environment (e.g., `dev`, `prod`).

- **Profile-Specific Configuration Files:** In `journal_app/src/main/resources/`, `application-dev.yml` configures port `8081` and `application-prod.yml` configures port `8082`, both overriding base defaults when activated via `spring.profiles.active=dev` or `-Dspring-boot.run.profiles=dev`.
- **`@Profile` Annotation (Conceptual Note):** Annotating a `@Component` or `@Configuration` class with `@Profile("dev")` restricts Spring from registering that bean unless the `dev` profile is active. *(Note: `@Profile` is covered in the repository study notes; the current Java classes do not yet use `@Profile` annotations directly.)*

---

### `@PostConstruct` & Startup Caching

- **Lifecycle Execution:** `@PostConstruct` (`jakarta.annotation.PostConstruct`) runs **once** on a Spring bean immediately after dependency injection is complete and before the bean serves application traffic.
- **How It Is Used in This Repository:**
  In [`AppCache.java`](journal_app/src/main/java/com/example/journal_app/cache/AppCache.java), `@PostConstruct` initializes an in-memory `HashMap<String, String>` by reading `ConfigJournalAppEntity` documents from MongoDB (`config_journal_app` collection) at startup. `WeatherService` then reads the `"weather_api"` URL template from this in-memory map instead of querying MongoDB on every HTTP request.
- **Concept vs. Production Security:** While `@PostConstruct` is useful for preloading non-sensitive lookup tables or configuration templates into memory, loading sensitive secrets from a database into an unsynchronized map is **not** a production secret-management system; production credentials should use environment variables or a dedicated secrets manager.

---

### Additional Concepts Demonstrated in Code

Beyond the notes in the original README, the source code also practices:
- **Spring Security & Stateless JWT Filtering:** Custom `OncePerRequestFilter` (`JwtFilter`) validating JJWT tokens and setting `SecurityContextHolder`.
- **MongoDB Object Relationships & Custom Criteria Queries:** Using `@DBRef` between `User` and `JournalEntry`, plus `MongoTemplate` with regex `Criteria` in `UserRepositoryImpl`.
- **Scheduled Background Tasks:** `@EnableScheduling` and `@Scheduled(cron = ...)` in `UserScheduler`.
- **External REST Consumption:** Using `RestTemplate` and Jackson `@JsonProperty` mapping in `WeatherService` and `WeatherApiResponse`.
- **MongoDB Transaction Management:** Declaring `MongoTransactionManager` with `@EnableTransactionManagement` in `JournalApplication`.

---

## Screenshots

No screenshots are currently included in this repository. Screenshots of Postman/API responses, Swagger/OpenAPI output, or Redis/MongoDB inspection views can be added to a `docs/` or `assets/` folder and linked here as the projects evolve.

---

## Learning Outcomes

Through the code and notes in this repository, the following practical Spring Boot skills are demonstrated:
- Structuring multi-layer Spring Boot applications with Maven and Java 21.
- Building CRUD and role-restricted REST APIs with Spring Web and Spring Security.
- Implementing JWT generation, verification, and custom servlet filters.
- Integrating MongoDB with both `MongoRepository` and `MongoTemplate`.
- Practicing manual Redis cache-aside workflows with TTL expiration.
- Writing Mockito unit tests alongside `@SpringBootTest` integration tests.
- Configuring SLF4J/Logback logging, Spring profiles, and `@PostConstruct` startup hooks.

---

## Future Improvements

Suggested next steps for expanding this learning repository *(not yet implemented)*:
- Externalize the hardcoded JWT secret in `JwtUtil.java` into an environment variable and add a root `.gitignore` covering `.env`, `*.log`, and `*.class`.
- Add `@Bean` annotations to `RedisConfig.java` in both projects and align the cache key (`username` vs. `username + "_info"`) in `RedisCachePrac/demo`'s `UserProfileService.java`.
- Add an example in `RedisCachePrac/demo` using Spring's declarative caching annotations (`@EnableCaching`, `@Cacheable`, `@CachePut`, `@CacheEvict`) to compare with the manual `RedisTemplate` approach.
- Expand isolated unit test coverage (especially in `UserServiceTest.java` and `RedisCachePrac/demo`) using mocks instead of live database/SMTP dependencies.
- Add global exception handling (`@RestControllerAdvice`) and OpenAPI/Swagger documentation for `journal_app`.
- Include Postman collections or API screenshots once endpoints are finalized.
