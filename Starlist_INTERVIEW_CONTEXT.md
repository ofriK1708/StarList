# StarList — Interview Context

Prepared as study material for an **Associate Software Engineer** interview (productionizing AI
models, Java/Python, AWS, testing, OOP). Everything below was read out of this repository; where
the repo's own docs disagree with the code, the code wins and the drift is called out.

No credentials, API keys, resource identifiers, or deployment hostnames appear in this document.
All of those live in environment variables (see §1.4) or in `aws/architecture-diagram.md`, which is
**not** safe to screen-share.

---

## 1. Overview

### 1.1 What it does

StarList is a **gamified productivity app**: tasks and habits earn virtual coins proportional to
their declared difficulty, and coins buy cosmetic "galaxy" items (stars, planets) that the user
arranges on a visual page. Habits track streaks with four scheduling modes. An AI assistant
(OpenAI, function/tool calling) can read the user's tasks and habits and create, update or delete
them conversationally, and produces a daily briefing plus "coach notices" for habits that are due
or overdue.

Two authors, academic workshop project, deployed live on AWS.

### 1.2 Repository layout

```
StarList/
├── StarList-Backend/        Java 25 / Spring Boot 4 — multi-module Maven
│   ├── app/                 entry point, Spring config, security, seeders
│   ├── controller/          REST controllers, @ControllerAdvice, request logging
│   ├── service/             business logic, DTOs, exceptions, OpenAI integration
│   ├── repository/          JPA entities, Spring Data repositories, MapStruct mappers
│   ├── model/               framework-free domain POJOs + enums
│   ├── docs/migrations/     hand-written SQL migrations
│   └── postman/             7 Postman collections (happy/sad path, auth, store)
├── frontend/                React 18 + TypeScript + Vite SPA
├── aws/                     architecture diagram, service rationale, setup script
└── docker-compose.yml       local PostgreSQL 17
```

Counts: **231 Java files**, **137 TSX files**. Backend ~136 JUnit test methods across 13 test
classes; frontend ~160 Vitest cases across 20 test files.

### 1.3 Tech stack with versions

| Layer | Technology | Version / notes |
|---|---|---|
| Language | Java | **25** (`<java.version>25</java.version>`) |
| Framework | Spring Boot | **4.0.3** (parent POM); `spring-boot-starter-webmvc` |
| Build | Maven (wrapper `mvnw`) | 5-module aggregator, `packaging: pom` |
| Persistence | Spring Data JPA / Hibernate 6 | PostgreSQL 17 (prod/dev), H2 in PostgreSQL mode (tests) |
| Mapping | MapStruct | 1.6.3, `componentModel = "spring"` |
| Boilerplate | Lombok | `@Builder`, `@Getter/@Setter`, `@Slf4j` |
| Security | Spring Security OAuth2 Resource Server + JOSE | JWT validation against AWS Cognito JWKS |
| AI | `com.openai:openai-java` | **2.1.0**; model `gpt-4.1-mini` (config), code default `gpt-5-nano` |
| Logging | SLF4J + Logback | per-layer rolling files, MDC correlation id, async in prod |
| Testing (BE) | JUnit 5, Mockito, AssertJ, Spring Boot Test | unit + DAL integration |
| Frontend | React 18.3.1, TypeScript, Vite 6, Tailwind 4, Radix UI, MUI 7, Recharts, axios | `aws-amplify` 6.x for Cognito |
| Testing (FE) | Vitest 2.1.9 + React Testing Library + jsdom | |

### 1.4 How it runs

```bash
# Local Postgres (host port 5431 -> container 5432)
docker compose up -d

# Backend, dev profile (default)
cd StarList-Backend && ./mvnw spring-boot:run -pl app

# Tests
./mvnw test                                  # all modules
./mvnw test -pl service -Dtest=HabitServiceTest

# Frontend
cd frontend && npm install && npm run dev
```

Spring profiles:

| Profile | Database | `ddl-auto` | Notes |
|---|---|---|---|
| `dev` (default) | PostgreSQL via `DOCKER_DB_*` env vars | `update` | SQL + bind params logged to file |
| `test` | H2 in-memory, `MODE=PostgreSQL` | `create-drop` | H2 console servlet registered |
| `prod` | PostgreSQL via `AWS_DB_*` env vars | `update` | async log appenders, WARN app loggers |

All profiles pin `hibernate.jdbc.time_zone: UTC`. Every secret is an env var — the YAML contains
only placeholders: `OPENAI_API_KEY`, `JWT_ISSUER_URI`, `AWS_DB_URL/USERNAME/PASSWORD`,
`S3_IMAGES_BASE_URL`, `DOCKER_DB_*`.

### 1.5 Deployment (AWS, us-east-1)

- **Elastic Beanstalk** — Spring Boot fat JAR, REST API on 8080.
- **RDS PostgreSQL** — private subnet, reached over JDBC from inside the VPC.
- **Cognito user pool** — sign-up/sign-in; issues the JWT the SPA sends as `Authorization: Bearer`.
- **Amplify** — hosts the built React SPA.
- **S3** — static cosmetic images; the backend only composes URLs from `S3_IMAGES_BASE_URL`
  (there is **no AWS SDK dependency** in the backend — see §6.3).
- **OpenAI API** — called server-side only; the key never reaches the browser.

CI: `.github/workflows/claude.yml` only wires up the Claude Code GitHub action. **There is no
build/test pipeline** — tests run locally (see §8.2).

---

## 2. Architecture

### 2.1 Module dependency chain

```
app  ->  controller  ->  service  ->  repository  ->  model
```

Each arrow is a real Maven dependency, so the compiler enforces the layering. `model` has **zero**
Spring/JPA dependencies — pure POJOs and enums — so the domain language is framework-free.

| Module | Package | Responsibility |
|---|---|---|
| `model` | `model.domain`, `model.enums` | Framework-free domain objects + 11 enums |
| `repository` | `repository.entity`, `repository.api`, `repository.mapper`, `repository.converter` | JPA entities, Spring Data interfaces, MapStruct entity↔domain mappers |
| `service` | `service`, `service.dto`, `service.exceptions` | Business rules, transactions, DTOs, OpenAI integration |
| `controller` | `controller`, `controller.logging` | HTTP surface, `@ControllerAdvice`, request-logging interceptor |
| `app` | `app`, `app.config` | `main()`, security, CORS, OpenAI client bean, data seeders |

Composition root — [`StarListApp.java`](StarList-Backend/app/src/main/java/app/StarListApp.java):

```java
@SpringBootApplication(scanBasePackages = {"app", "controller", "service", "repository"})
@EntityScan("repository.entity")
@EnableJpaRepositories("repository.api")
public class StarListApp {
    public static void main(String[] args) { SpringApplication.run(StarListApp.class, args); }
}
```

### 2.2 Request flow, end to end

Example: **`POST /tasks/{id}/complete`**

1. **Browser** — React calls axios; `setAuthToken()` has put the Cognito **idToken** on
   `Authorization: Bearer …` ([`frontend/src/services/api.ts`](frontend/src/services/api.ts)).
2. **Spring Security filter chain** — stateless; `NimbusJwtDecoder` validates the signature against
   the Cognito JWKS endpoint, plus default timestamp validators and a `JwtIssuerValidator`.
3. **`RequestLoggingInterceptor.preHandle`** — generates an 8-char `reqId`, puts it in **MDC**,
   logs `-> POST /tasks/7/complete`, stores `startTime`.
4. **Controller** — `@AuthenticationPrincipal Jwt jwt` → `userService.getUserByCognitoSub(jwt.getSubject())`
   maps the Cognito `sub` (UUID) to the internal `users.id`. Body DTOs are `@Valid`-ated here.
5. **Service** — `@Transactional`; loads the entity, enforces the rule, mutates, writes the coin
   transaction, updates the user balance, fires achievement checks.
6. **Repository** — Spring Data derived query or JPQL; Hibernate flushes at commit.
7. **Mapper** — MapStruct `Entity -> Domain`, then a `record` response DTO's static `from(...)`
   factory produces the JSON shape.
8. **`afterCompletion`** — logs `<- POST … | status=200 | 34ms`, clears MDC.
9. **On exception** — `GlobalExceptionHandler` converts it to an RFC-9457 `ProblemDetail`.

### 2.3 Key classes

| Class | Path | Responsibility |
|---|---|---|
| `SecurityConfig` | [app/…/config/SecurityConfig.java](StarList-Backend/app/src/main/java/app/config/SecurityConfig.java) | Stateless JWT resource server, JWKS decoder, public-route allowlist |
| `OpenAiConfig` | [app/…/config/OpenAiConfig.java](StarList-Backend/app/src/main/java/app/config/OpenAiConfig.java) | Singleton thread-safe `OpenAIClient` (OkHttp) |
| `WebConfig` | [app/…/config/WebConfig.java](StarList-Backend/app/src/main/java/app/config/WebConfig.java) | CORS origin patterns, interceptor registration, test-only H2 console |
| `CatalogSeeder` | [app/…/config/CatalogSeeder.java](StarList-Backend/app/src/main/java/app/config/CatalogSeeder.java) | Idempotent seed of 25 cosmetics (20 planets, 5 stars) on startup |
| `GlobalExceptionHandler` | [controller/…/GlobalExceptionHandler.java](StarList-Backend/controller/src/main/java/controller/GlobalExceptionHandler.java) | Exception → `ProblemDetail` mapping |
| `RequestLoggingInterceptor` | [controller/…/logging/RequestLoggingInterceptor.java](StarList-Backend/controller/src/main/java/controller/logging/RequestLoggingInterceptor.java) | Correlation id + latency logging |
| `TaskService` | [service/…/TaskService.java](StarList-Backend/service/src/main/java/service/TaskService.java) | Task CRUD, soft delete, completion + coin award, optimistic-lock handling |
| `HabitService` | [service/…/HabitService.java](StarList-Backend/service/src/main/java/service/HabitService.java) | 436 lines: habit CRUD, period-aware completion, streaks, month grid |
| `HabitPeriodCalculator` | [service/…/HabitPeriodCalculator.java](StarList-Backend/service/src/main/java/service/HabitPeriodCalculator.java) | Pure date math for 4 frequencies: current period, due date, days late, month periods |
| `HabitCoachNotices` | [service/…/HabitCoachNotices.java](StarList-Backend/service/src/main/java/service/HabitCoachNotices.java) | Package-private static policy: should this habit be nudged, and how |
| `CoinCalculator` | [service/…/CoinCalculator.java](StarList-Backend/service/src/main/java/service/CoinCalculator.java) | Difficulty → `[reward, penalty]`; streak multiplier tiers |
| `ZoneResolver` | [service/…/ZoneResolver.java](StarList-Backend/service/src/main/java/service/ZoneResolver.java) | Single place client IANA zone → `ZoneId`, UTC fallback |
| `AiService` | [service/…/AiService.java](StarList-Backend/service/src/main/java/service/AiService.java) | 561 lines: prompt construction, 9 tool definitions, agentic loop, persistence |
| `AchievementService` | [service/…/AchievementService.java](StarList-Backend/service/src/main/java/service/AchievementService.java) | 10 badge rules, idempotent unlock |
| `StoreService` | [service/…/StoreService.java](StarList-Backend/service/src/main/java/service/StoreService.java) | Purchase validation (available / not owned / affordable), coin debit, audit row |

### 2.4 HTTP surface

| Method | Path | Notes |
|---|---|---|
| `GET` | `/health` | public liveness |
| `POST` | `/users` | **public** — called right after Cognito confirmation |
| `GET` | `/users/cognito/{sub}` | lookup by Cognito sub |
| `PUT` / `DELETE` | `/users/me` | update display name / hard-delete account |
| `POST` `GET` | `/tasks` | create (201) / list own |
| `GET` `PUT` `DELETE` | `/tasks/{id}` | read / patch-style update / soft delete (204) |
| `POST` | `/tasks/{id}/complete` | award coins, unlock achievements |
| `DELETE` | `/tasks/{id}/due-date`, `/tasks/{id}/duration` | explicit field clears (see §8.1) |
| `POST` `GET` | `/habits` | create / list with `year`, `month`, `userTimezone` query params |
| `GET` `PUT` `DELETE` | `/habits/{id}` | |
| `POST` | `/habits/{id}/complete?userTimezone=` | period-aware completion |
| `GET` | `/store/items`, `/store/my-items` | catalog / owned |
| `POST` | `/store/buy/{itemId}` | purchase |
| `GET` | `/achievements` | all 10 badges, each `unlocked` true/false |
| `POST` | `/ai/chat` | agentic chat |
| `GET` | `/ai/briefing`, `/ai/history` | daily briefing / full history |

---

## 3. Data layer

### 3.1 Entities and relationships

Nine tables; `users` is the aggregate root. Every child points back with a lazy `@ManyToOne` and
a DB-level `ON DELETE CASCADE`.

```
users 1--* tasks            (ai_conversation_id -> ai_conversations, nullable)
users 1--* habits           1--* habit_completions
users 1--* habit_completions
users 1--* galaxy_items     *--1 item_catalog
users 1--* coin_transactions
users 1--* ai_conversations 1--* tasks
users 1--* achievements
```

Design notes worth saying out loud:

- **Three-layer object model.** `UserEntity` (JPA) ↔ `User` (domain POJO) ↔ `UserResponse`
  (API record). MapStruct generates the entity↔domain direction; DTO factories handle the rest.
- **Enums as strings** — `@Enumerated(EnumType.STRING)` everywhere, with explicit `length`.
  Readable rows and values that don't depend on declaration order (this choice has a sharp edge;
  see §3.5).
- **Soft delete** on `tasks` and `habits` (`deleted_at`), so AI-created history and coin audit
  rows stay meaningful. Every read path filters `deletedAtIsNull`.
- **Hard delete** for `DELETE /users/me`, relying on `@OnDelete(CASCADE)` at the FK level — the
  DB does the cascade, not Hibernate, so it is one statement rather than N.
- **Coin ledger.** `coin_transactions` is append-only (`amount` positive = earned, negative =
  spent) with `transaction_type` + `reference_type`/`reference_id`. `users.total_coins` is the
  denormalized spendable balance; `lifetime_coins_earned` is monotonic.
- **`scheduled_days_of_week`** is a `VARCHAR(20)` holding `"1,3,5"` via a custom
  `AttributeConverter`, justified in the converter's own JavaDoc: at most 7 elements, never queried
  by element, so a join table would be schema cost with no benefit.

### 3.2 Constraints and indexes

Declared on the entities (so Hibernate emits them under `ddl-auto`):

| Table | Unique | Indexes |
|---|---|---|
| `users` | `email`, `cognito_user_id` | `galaxy_reset_date`, `last_login` |
| `tasks` | — | `user_id`, `due_date`, `status`, `deleted_at`, `ai_conversation_id` |
| `habits` | — | `user_id`, `frequency`, `deleted_at` |
| `habit_completions` | **`(habit_id, completed_date)`** | `user_id`, `habit_id`, `completed_date` |
| `achievements` | **`(user_id, achievement_type)`** | `user_id` |
| `ai_conversations` | — | `user_id`, `conversation_type`, `created_at` |
| `item_catalog` | `item_name` | — |

The two composite uniques are load-bearing: they make "one completion per habit per day" and
"unlock each badge once" **database** invariants rather than application hopes.

### 3.3 Notable queries

Only one hand-written JPQL query exists; everything else is a derived method name.

```java
// TaskRepository — half-open interval on an indexed column, no function wrapping dueDate,
// so the idx_tasks_due_date index stays usable.
@Query("SELECT t FROM TaskEntity t WHERE t.user.id = :userId "
     + "AND t.dueDate >= :from AND t.dueDate < :to AND t.deletedAt IS NULL")
List<TaskEntity> findDueTodayByUserId(@Param("userId") Long userId,
                                      @Param("from") Instant from,
                                      @Param("to") Instant to);
```

The most interesting read is the month grid, which avoids an N+1 by fetching **all** completions
for **all** of the user's habits in one `IN` query and grouping in memory:

```java
// HabitCompletionService
@Transactional(readOnly = true)
public Map<Long, Set<LocalDate>> getCompletedDatesForHabits(List<Long> habitIds, YearMonth ym) {
    return habitCompletionRepository
            .findAllByHabit_IdInAndCompletedDateBetween(habitIds, ym.atDay(1), ym.atEndOfMonth())
            .stream()
            .collect(Collectors.groupingBy(
                    e -> e.getHabit().getId(),                       // FK id, no lazy load
                    Collectors.mapping(HabitCompletionEntity::getCompletedDate,
                                       Collectors.toSet())));
}
```

`GET /habits` therefore costs **2 queries** regardless of habit count: one for the habits, one for
the completions. All read services are marked `@Transactional(readOnly = true)`.

### 3.4 Pagination — the honest answer

**There is no pagination on any public endpoint.** `GET /tasks`, `GET /habits`,
`GET /store/my-items` and `GET /ai/history` return unbounded `List<T>`. The only use of
Spring Data paging in the codebase is internal, to bound the AI prompt:

```java
// AiService — keep the prompt from growing without limit
private static final int HISTORY_TURNS = 10;

private void appendHistory(ChatCompletionCreateParams.Builder paramsBuilder, Long userId) {
    List<AiConversationEntity> history = aiConversationRepository
            .findAllByUser_IdOrderByCreatedAtDesc(userId, PageRequest.of(0, HISTORY_TURNS));
    Collections.reverse(history);   // API wants newest-first; the model wants chronological
    ...
}
```

```java
// AiConversationRepository — same derived name, overloaded with and without Pageable
List<AiConversationEntity> findAllByUser_IdOrderByCreatedAtDesc(Long userId, Pageable pageable);
List<AiConversationEntity> findAllByUser_IdOrderByCreatedAtDesc(Long userId);
```

If asked how I'd add it: keyset (cursor) pagination on `(created_at, id)` for `/ai/history` —
`created_at` is already indexed and the natural sort is newest-first, so a cursor beats `OFFSET`,
which degrades linearly and can skip or duplicate rows when writes interleave.

### 3.5 Schema evolution — a real production incident

Migrations are **hand-written SQL** in `StarList-Backend/docs/migrations/`, applied manually
before deploys. No Flyway/Liquibase. One of the three files documents a genuine bug:

`HabitEntity.frequency` is `@Enumerated(EnumType.STRING)`. Hibernate 6 emits a
`CHECK (frequency IN (…))` constraint listing the enum values *that existed when the column was
created*. `ddl-auto=update` adds columns but **never widens an existing check constraint**, so
after `MULTI_DAY` was added to the enum, `POST /habits` returned 500 on every environment whose
`habits` table predated it:

```sql
-- 2026-09-02-multi-day-frequency-check-constraint.sql
ALTER TABLE habits DROP CONSTRAINT IF EXISTS habits_frequency_check;
ALTER TABLE habits
    ADD CONSTRAINT habits_frequency_check
        CHECK (frequency IN ('DAILY', 'WEEKLY', 'CUSTOM', 'MULTI_DAY'));
```

The file even carries a `CORRECTION` block retracting the wrong diagnosis from the previous
migration. This is the single best story in the repo: a schema-tool behaviour that is invisible in
dev (fresh `create-drop` databases always pass) and breaks only on long-lived databases.

---

## 4. Error handling, validation, logging

### 4.1 Exception strategy

A two-level exception hierarchy in `service.exceptions`, mapped centrally:

```
NotFoundException  (abstract, carries a `title`)
├── UserNotFoundException, TaskNotFoundException, HabitNotFoundException, ItemNotFoundException
ConflictException  (abstract, carries a `title`)
├── UserAlreadyExistsException, TaskAlreadyCompletedException,
├── HabitAlreadyCompletedTodayException, HabitNotScheduledTodayException,
└── InsufficientCoinsException, ItemAlreadyOwnedException, ItemNotAvailableException
```

Services throw domain exceptions and never touch HTTP types. `GlobalExceptionHandler`
(`@ControllerAdvice`) is the only place status codes are decided, and every response is an
RFC-9457 `ProblemDetail`:

| Exception | Status | Body |
|---|---|---|
| `NotFoundException` | 404 | title + detail + instance URI |
| `ConflictException` | 409 | title + detail + instance URI |
| `MethodArgumentNotValidException` | 400 | + `failures: [{field, message}]` |
| `ConstraintViolationException` | 400 | same shape (param validation) |
| `HttpMessageNotReadableException` | 400 | generic "body could not be parsed" |
| `com.openai.errors.RateLimitException` | **503** | "AI service temporarily unavailable" |
| `Exception` (catch-all) | 500 | generic message; stack trace logged, never returned |

```java
@ExceptionHandler(RateLimitException.class)
public ResponseEntity<ProblemDetail> handleOpenAiRateLimit(RateLimitException e,
                                                           HttpServletRequest request) {
    log.warn("OpenAI quota exceeded [uri={}]", request.getRequestURI());
    ProblemDetail problem = ProblemDetail.forStatus(HttpStatus.SERVICE_UNAVAILABLE);
    problem.setTitle("AI service unavailable");
    problem.setDetail("The AI service is temporarily unavailable due to quota limits. "
                    + "Please try again later.");
    problem.setInstance(URI.create(request.getRequestURI()));
    return ResponseEntity.status(HttpStatus.SERVICE_UNAVAILABLE).body(problem);
}
```

Translating a third-party 429 into a 503 with a user-safe message — rather than letting it fall
into the 500 bucket — is the detail to point at: a dependency failure is reported as a dependency
failure, and the internal error text never leaks.

### 4.2 Validation — four layers

1. **Bean Validation on request DTOs** (`@NotBlank`, `@Size`, `@NotNull`, `@PositiveOrZero`,
   `@Future`), triggered by `@Valid` in the controller:

   ```java
   @Builder
   public record AddTaskRequest(
           @NotBlank @Size(max = 120) String title,
           @Size(max = 1000) String description,
           @NotNull DifficultyLevel difficultyLevel,
           @PositiveOrZero Integer durationMinutes,
           Instant dueDate
   ) {}
   ```

2. **Query-param validation** via `@Validated` on the controller class plus `@Min`/`@Max`
   (`year >= 2000`, `1 <= month <= 12`).

3. **Business-rule validation in the service**, for cross-field rules Bean Validation cannot
   express — e.g. `WEEKLY`/`CUSTOM` require `scheduledDayOfWeek` in `[1,7]`, `CUSTOM` requires
   `customIntervalDays` in `{7,14,30}`, `MULTI_DAY` requires 2–6 weekdays. `updateHabit`
   **re-runs** these against the *post-merge* entity state, so a frequency change cannot leave an
   inconsistent row.

4. **Database constraints** as the last line: unique constraints, `nullable = false`, and the
   check constraints in the migration scripts.

The gap: service-layer rule violations throw plain `IllegalArgumentException`, which no handler
maps, so they land in the catch-all **500** instead of a 400. That is a genuine bug and a good
thing to volunteer before being asked (§8.2).

### 4.3 Logging

- **Correlation id** — `RequestLoggingInterceptor` puts an 8-char `reqId` into SLF4J **MDC**;
  the Logback pattern renders `[req=%X{reqId:-none}]` so every line of a request is greppable,
  and `MDC.clear()` in `afterCompletion` prevents leakage across pooled threads.
- **Latency** — `<- METHOD /uri | status=200 | 34ms` on every request.
- **Package-routed appenders** — `controller.logging` → `requests.log`, `controller` →
  `controllers.log`, `service` → `services.log`, everything ERROR → `errors.log`. The interceptor
  deliberately lives in a `controller.logging` **sub-package** purely so Logback can route it
  separately. `org.hibernate.SQL` + bind-param TRACE go to `hibernate.log` in dev only.
- **Rotation** — 10 MB files, 7 days / 200 MB cap for normal logs; 30 days / 500 MB for errors.
- **Prod** — every file appender is wrapped in an `AsyncAppender`
  (`queueSize 8192`, `discardingThreshold 0`, `neverBlock true`) so request threads never block on
  disk I/O; app loggers drop to `WARN` while request logs stay at `INFO` for latency/audit.

```java
MDC.put("reqId", UUID.randomUUID().toString().replace("-", "").substring(0, 8));
request.setAttribute("startTime", System.currentTimeMillis());
log.info("-> {} {}", request.getMethod(), request.getRequestURI());
```

Observability gap: logs are **local files on the Beanstalk instance**, not shipped to CloudWatch;
`spring-boot-starter-actuator` is on the classpath but no endpoints are exposed or configured, and
there are no metrics.

---

## 5. Testing

### 5.1 Types and frameworks

| Kind | Where | Framework | What it proves |
|---|---|---|---|
| Unit (mocked collaborators) | `service/src/test/java/service/` | JUnit 5 + **Mockito** (`@ExtendWith(MockitoExtension.class)`, `@Mock`, `@InjectMocks`) + AssertJ | business rules in isolation |
| Pure-function unit | same | JUnit 5 only, no Spring | date math, coin math, zone parsing, notice wording |
| DAL integration | `repository/src/test/java/repository/dal/` | `@SpringBootTest(webEnvironment = NONE)` + `@ActiveProfiles("test")` + `@Transactional`, H2 in PostgreSQL mode | derived queries, constraints, cascades |
| API smoke | `StarList-Backend/postman/` | 7 Postman collections (happy, sad, auth, store, month-completions) | manual end-to-end |
| Frontend | `frontend/src/**/__tests__/` | Vitest + React Testing Library + jsdom, ~160 cases | components, API clients, context, validation |

Backend totals: **~136 test methods / 13 classes**, concentrated where the logic is hardest —
`HabitServiceTest` 31 tests / 837 lines, `HabitPeriodCalculatorTest` 23, `TaskServiceTest` 14,
`HabitCoachNoticesTest` 12.

The DAL tests get their own minimal context, `DalTestApplication`, which mirrors only the
`@EntityScan`/`@EnableJpaRepositories` config — so repository tests boot without the security
filter chain, the OpenAI client bean, or the seeders.

### 5.2 Notable examples

**Mocked service test** — every collaborator injected, assertions on both the response and the
interaction:

```java
@ExtendWith(MockitoExtension.class)
class HabitServiceTest {
    @Mock HabitRepository habitRepository;
    @Mock HabitPeriodCalculator habitPeriodCalculator;
    @Mock CoinCalculator coinCalculator;
    // … 5 more
    @InjectMocks HabitService habitService;

    @Test
    void completeHabit_noPriorCompletion_streakStartsAtOne() {
        when(habitRepository.findById(7L)).thenReturn(Optional.of(habit));
        when(habitPeriodCalculator.currentPeriod(habit, today))
                .thenReturn(new LocalDate[]{today, today});
        when(habitCompletionService.existsToday(7L)).thenReturn(false);
        when(coinCalculator.computeHabitCompletionReward(DifficultyLevel.EASY, 1)).thenReturn(10);

        MarkHabitDoneResponse response = habitService.completeHabit(7L, null);
        assertThat(response.currentStreak()).isEqualTo(1);
    }
}
```

**Constraint test against the real engine** — the kind of assertion mocks cannot make:

```java
@Test
void save_duplicateHabitAndDate_throwsDataIntegrityViolationException() {
    // a second insert for the same (habit_id, completed_date)
    // must violate uq_habit_completion_per_day
    assertThrows(DataIntegrityViolationException.class, () -> { /* … */ });
}
```

That test is paired with the production path it protects: `HabitService.completeHabit` catches
`DataIntegrityViolationException` and rethrows it as the domain
`HabitAlreadyCompletedTodayException`, and `HabitServiceTest` uses `doThrow(...)` to drive that
branch deliberately.

**Testability as a design driver** — `HabitCoachNotices` is a package-private final class of
static methods *because* `AiService` cannot be constructed without an OpenAI client. Pulling the
nudge policy out made it unit-testable without touching the network, and its JavaDoc names the
contract the test enforces (every notice contains the title; an overdue notice contains the day
count; wording escalates after 3 days).

### 5.3 Gaps

- **No controller/web-layer tests** — no `@WebMvcTest`, so JSON shapes, status codes and the
  `ProblemDetail` mapping are only covered by Postman, run by hand.
- **No test for `AiService`** — the largest and most fragile class has zero automated coverage;
  the OpenAI client is never faked.
- **No security tests** — nothing asserts that an unauthenticated request is rejected, or that
  the public allowlist is exactly those three routes.
- **No CI** — `./mvnw test` is a local ritual, not a merge gate.
- `@Transactional` on DAL tests rolls back per test, which is fast and isolated, but means the
  tests never observe real commit-time flush ordering.

---

## 6. Integrations

### 6.1 Auth — Cognito + JWT (the full round trip)

**Frontend** (`aws-amplify/auth`): `signUp` → `confirmSignUp` (email code) → `signIn` →
`fetchAuthSession()`. Then `POST /users` creates the backend row, keyed on the token's `sub`:

```ts
getCognitoSub: async (): Promise<string | null> => {
    const session = await fetchAuthSession();
    return (session.tokens?.idToken?.payload?.sub as string) ?? null;
},
```

**Backend**: a stateless resource server. The decoder is built from the JWKS URI rather than by
OIDC discovery, with a comment explaining why — keys are fetched lazily on first validation, so
boot does not depend on a network call:

```java
@Bean
public JwtDecoder jwtDecoder() {
    NimbusJwtDecoder decoder = NimbusJwtDecoder
            .withJwkSetUri(issuerUri + "/.well-known/jwks.json")
            .build();
    decoder.setJwtValidator(new DelegatingOAuth2TokenValidator<>(
            JwtValidators.createDefault(),          // exp / nbf / iat
            new JwtIssuerValidator(issuerUri)));    // iss must be our pool
    return decoder;
}
```

```java
http.cors(Customizer.withDefaults())
    .csrf(AbstractHttpConfigurer::disable)                    // no cookies => no CSRF surface
    .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
    .authorizeHttpRequests(auth -> auth
        .requestMatchers(HttpMethod.POST, "/users").permitAll()    // sign-up, before user exists
        .requestMatchers(HttpMethod.GET, "/health").permitAll()
        .requestMatchers(HttpMethod.GET, "/images/**").permitAll() // plain <img>, no auth header
        .anyRequest().authenticated())
    .oauth2ResourceServer(oauth2 -> oauth2.jwt(jwt -> {}));
```

Every public-route exception carries a one-line justification in the JavaDoc. The identity bridge
is `cognito_user_id UUID UNIQUE` on `users`; controllers translate `jwt.getSubject()` → internal
id on each request. Password hashing, MFA, email verification and token refresh are entirely
Cognito's job — the backend stores no credential material at all.

**Known weaknesses** (see §8.2): the **idToken** is used as the API credential where Cognito
recommends the accessToken; there is no `aud` / `token_use` validation; and there is no
per-resource authorization check (§8.2, item 1).

### 6.2 OpenAI — function (tool) calling

This is the part of the repo closest to the role's "productionizing AI models" framing. Three
pieces: how tools are **defined**, how arguments are **validated and executed**, and how the
**loop** is bounded.

**Client** — one singleton bean, key from env, OkHttp transport (thread-safe, connection-pooled):

```java
@Bean
public OpenAIClient openAIClient() {
    return OpenAIOkHttpClient.builder().apiKey(apiKey).build();
}
```

**Tool definitions** — 9 tools, declared as JSON-Schema parameter objects built through small
helpers (`noParams()`, `params(properties, required)`), so each tool is one readable expression:

```java
tool("create_task", "Create a new task for the user",
        params(Map.of(
            "title",           Map.of("type", "string",  "description", "Task title (required)"),
            "difficultyLevel", Map.of("type", "string",
                                      "description", "NONE, EASY, MEDIUM, HARD, VERY_HARD, EXTREME"),
            "durationMinutes", Map.of("type", "integer", "description", "Duration in minutes"),
            "dueDate",         Map.of("type", "string",
                                      "description", "Local ISO-8601 datetime with the user's "
                                                   + "UTC offset. Must be in the future.")
        ), List.of("title", "difficultyLevel")))
```

Read tools: `get_tasks`, `get_habits`, `get_user_stats`. Write tools: `create`/`update`/`delete`
for tasks and habits. The `get_habits` description is defensive prompt engineering —
*"Trust those fields directly — never infer completion from lastCompletedDate"* — written after
the model kept telling users to complete habits they had already finished.

**The agentic loop** — bounded, and every tool result is fed back as a `tool` message:

```java
for (int iteration = 0; iteration < MAX_TOOL_ITERATIONS; iteration++) {   // = 5
    ChatCompletion completion = openAIClient.chat().completions().create(paramsBuilder.build());
    ChatCompletionMessage assistantMessage = completion.choices().get(0).message();
    paramsBuilder.addMessage(assistantMessage);

    List<ChatCompletionMessageToolCall> toolCalls =
            assistantMessage.toolCalls().stream().flatMap(Collection::stream).toList();
    if (toolCalls.isEmpty()) {                      // model answered in prose -> done
        finalResponse = assistantMessage.content()
                .filter(s -> !s.isBlank()).orElse(finalResponse);
        break;
    }
    for (ChatCompletionMessageToolCall toolCall : toolCalls) {
        Object result = dispatchTool(toolCall.function().name(), toolCall.function(), userId, …);
        paramsBuilder.addMessage(ChatCompletionToolMessageParam.builder()
                .toolCallId(toolCall.id())
                .content(objectMapper.writeValueAsString(result))
                .build());
    }
}
```

**Dispatch and validation** — a `switch` over the tool name; arguments are deserialized into
small typed POJOs (`CreateTaskArgs`, `UpdateTaskArgs`, …) and then handed to the *same*
`TaskService`/`HabitService` methods the REST controllers call, so all business validation and
transaction boundaries apply identically whether a human or the model initiated the action:

```java
case "create_task" -> {
    var args = objectMapper.readValue(fn.arguments(), CreateTaskArgs.class);
    var created = taskService.addTask(userId, AddTaskRequest.builder()
            .title(args.title)
            .difficultyLevel(parseDifficulty(args.difficultyLevel))   // unknown -> warn + MEDIUM
            .dueDate(args.dueDate != null
                     ? OffsetDateTime.parse(args.dueDate).toInstant() : null)
            .build());
    createdTaskIds.add(created.taskId());
    yield created;
}
```

Failure handling is **in-band**: a thrown exception is caught and returned to the model as
`{"error": "<message>"}` rather than propagating, so one bad tool call becomes a turn the model
can recover from instead of a 500. Unknown tool names are logged and answered the same way.

**Context construction** — the system prompt is assembled per request from live data: the user's
local time *and* UTC offset (so the model can reason about "tonight at 10pm"), coin totals, every
active task as `[id:7] "title" | status | difficulty | due:…`, every habit with explicit period
state, and up to **8** coach notices. The habit line spells out `period`, `due`,
`doneThisPeriod` and `OVERDUE by Nd` precisely so the model never has to derive them.

**Human-in-the-loop** — the prompt requires the model to describe any create/update/delete in
plain language and get explicit user approval *before* calling the tool, and forbids showing ISO
dates or timezone codes to the user.

**Persistence and attribution** — each turn is saved to `ai_conversations` with a
`ConversationType` classified from the set of tools actually used; tasks created in that turn are
then back-linked (`created_by_ai = true`, `ai_conversation_id`), and deliberately **not**
cascade-deleted with the conversation.

### 6.3 AWS services actually used by the backend code

| Service | How the backend touches it |
|---|---|
| Cognito | JWKS fetch + JWT validation (no SDK — plain OIDC/JOSE) |
| RDS PostgreSQL | JDBC, `AWS_DB_*` env vars |
| S3 | **URL composition only** — `CatalogSeeder` builds `{S3_IMAGES_BASE_URL}/Plantes/planet{n}.png` |
| Elastic Beanstalk | runtime host; env vars supply all config |
| Amplify | CORS origin pattern `https://*.amplifyapp.com` |

Worth being precise about: **there is no `software.amazon.awssdk` dependency anywhere in the
backend.** `aws/architecture-diagram.md` describes a presigned-URL upload flow
(`GET /upload-url` → S3 `PUT`) that **is not implemented** — no such endpoint exists. Say so
plainly if asked; claiming SDK experience this repo does not contain is the worst possible
outcome.

---

## 7. ML / model section — what this project actually is

**There is no trained model in this repository.** No Python, no notebooks, no dataset, no
`requirements.txt`, no serialized model artifact, no feature pipeline, no train/test split, no
offline metrics. The AI capability is **inference against a hosted third-party LLM**
(`gpt-4.1-mini`) with tool calling. Answer the question that way — do not manufacture an ML story.

What *is* transferable to "productionizing AI models", with the evidence to cite:

| Production concern | What exists here | Where |
|---|---|---|
| Model config not hard-coded | `@Value("${openai.model:gpt-5-nano}")`, per-profile YAML | `AiService`, `application-*.yml` |
| Secret management | API key only ever from `OPENAI_API_KEY`; never reaches the browser | `OpenAiConfig` |
| Client reuse | one singleton OkHttp-backed client, not per-request | `OpenAiConfig` |
| Bounded cost per call | `maxCompletionTokens(1024)`, `MAX_TOOL_ITERATIONS = 5`, `HISTORY_TURNS = 10`, `MAX_HABIT_NOTICES = 8` | `AiService` |
| Dependency-failure isolation | `RateLimitException` → 503 with a user-safe message | `GlobalExceptionHandler` |
| Tool-call safety | typed arg POJOs, enum parsing with a logged fallback, errors returned in-band | `AiService.dispatchTool` |
| Reuse of validated business logic | tools call the same services as the REST API — one set of invariants | `AiService.dispatchTool` |
| Human-in-the-loop for writes | prompt requires confirmation before any mutating tool call | `AiService.buildSystemPrompt` |
| Prompt-as-code, versioned | prompt built in Java, reviewed in PRs, with comments recording *why* each clause exists | `AiService` |
| Grounding over inference | period state computed in Java and handed to the model, not derived by the LLM | `HabitService.buildPeriodStatus` |
| Audit trail | every turn persisted with a tool-derived classification | `ai_conversations` |

What is **missing**, and the right answer to "how would you productionize this properly":

1. **No evals.** Nothing measures whether a prompt change makes behaviour better or worse. I would
   build a golden set of transcripts with expected tool calls and assert on the tool *sequence*
   (deterministic enough to test) rather than on prose.
2. **No fake/stub client**, so `AiService` is untested. Injecting an `OpenAIClient` test double
   would make the loop, the dispatch table and the error paths testable offline.
3. **No timeout, no retry, no circuit breaker** on the OpenAI call. A hung upstream call holds a
   servlet thread *and* an open DB transaction — `chat()` is annotated `@Transactional` around the
   whole network round trip, which is the single worst scalability flaw in the codebase.
4. **No token/latency/cost metrics.** Nothing records prompt or completion tokens, so per-user cost
   and prompt-size drift are invisible.
5. **No prompt-injection defence on write tools.** A malicious task title could carry instructions
   the model later reads back; the write tools take an id from model output with no ownership
   check (§8.2, item 1).
6. **No caching or batching**; no streaming, so the user waits for the full completion.
7. **No PII policy** — full task titles and chat text are sent to a third party, and the whole
   conversation is retained indefinitely.

---

## 8. Engineering decisions, trade-offs, and tech debt

### 8.1 Strongest decisions (lead with these)

1. **Compiler-enforced layering.** Separate Maven modules rather than packages in one jar, so
   `app -> controller -> service -> repository -> model` is checked at build time instead of by
   code review. The cost is POM ceremony and slower builds; the benefit is that the dependency rule
   cannot rot.

2. **Framework-free domain model.** `model` has no Spring and no JPA. Three representations —
   entity / domain / DTO — with MapStruct generating entity↔domain at compile time (no reflection,
   no runtime surprise). The trade-off is mapping boilerplate, consciously accepted to keep JPA
   concerns out of the business layer.

3. **Database-enforced invariants, not hopeful code.** `uq_habit_completion_per_day` and
   `uq_achievement_per_user` make correctness properties of the schema. `completeHabit` inserts the
   completion row *before* mutating habit fields, so a concurrent duplicate fails fast on the
   constraint and rolls the whole transaction back — and the `existsToday` pre-check exists only to
   give the non-racing case a friendly message. The code says exactly that in a comment.

4. **Optimistic locking where double-spend costs money.** `TaskEntity` carries `@Version`;
   `completeTask` catches `ObjectOptimisticLockingFailureException` and rethrows
   `TaskAlreadyCompletedException`, so two concurrent completions cannot award coins twice.

5. **Timezone correctness as a first-class concern.** "Today" decides whether a streak survives, so
   the client sends its IANA zone, `ZoneResolver` is the single conversion point with a UTC
   fallback, and storage is UTC everywhere (`hibernate.jdbc.time_zone: UTC`). The rejected
   alternative — server-local "today" — silently breaks streaks for anyone outside the server's
   zone.

6. **Date logic extracted into a pure component.** `HabitPeriodCalculator` has no DB and no Spring
   state: four frequencies × (current period, due date, days late, month grid). That is why 23
   tests could be written against it cheaply, and why `HabitService` can be unit-tested with it
   mocked.

7. **Scheduled job replaced by computation at read time.** A `HabitMissScheduler` was deleted and
   lateness is now derived on demand — no cron, no clock skew, no backfill when the server is
   down, no "did the job run?" failure mode. The `@EnableScheduling` removal is documented in a
   comment on `StarListApp` so the next person knows it was deliberate.

8. **One AI integration, two entry points.** `getDailyBriefing()` is literally `chat()` with a
   canned message, so briefings and chat cannot drift apart.

9. **Honest, reasoned comments.** The codebase explains *why*, not *what* — why the decoder uses
   JWKS directly, why `/images/**` must stay public, why `ESCALATE_AFTER_DAYS` is 3 and not 1, why
   a mid-period habit stays quiet. The `CORRECTION` block in a migration retracting a previous
   wrong diagnosis is the clearest signal of engineering honesty in the repo.

10. **Explicit `null` semantics in the API.** `UpdateTaskRequest` ignores `null` fields (patch
    semantics), so clearing a value gets its own endpoint — `DELETE /tasks/{id}/due-date`. Slightly
    unusual REST, but it removes the "is `null` *unset* or *clear it*?" ambiguity entirely.

### 8.2 Weaknesses an interviewer will find (be first to name them)

1. **Missing per-resource authorization — the big one.** `GET/PUT/DELETE /tasks/{id}`,
   `POST /tasks/{id}/complete`, and all `/habits/{id}` routes take the id straight from the path
   and never check that the row belongs to the authenticated user. `loadActiveTask(taskId)` filters
   only on `deletedAt`. Any authenticated user can read, modify, complete (and earn coins from) or
   delete **any other user's** tasks and habits — a textbook IDOR. The same hole exists on the AI
   side: `update_task`/`delete_task` take a `taskId` from *model output*. Fix: make ownership part
   of the query (`findByIdAndUser_Id`) and pass `userId` into every service method, which also
   closes the prompt-injection path.
2. **`@Transactional` wraps the OpenAI network call.** `AiService.chat()` holds a DB connection
   and an open transaction for the entire multi-second, up-to-5-round-trip LLM exchange. Under load
   the connection pool exhausts long before the CPU does. Fix: do the LLM work outside the
   transaction and persist in a short one at the end.
3. **No timeout / retry / circuit breaker** on OpenAI; only `RateLimitException` is handled
   specially. Everything else becomes a 500.
4. **`IllegalArgumentException` → 500.** Habit frequency validation throws it, no handler maps it,
   so a user error is reported as a server error. One `@ExceptionHandler` fixes it.
5. **`ddl-auto: update` in production**, plus manual SQL migration scripts applied by hand. No
   Flyway/Liquibase, no version table, no rollback, nothing stopping a deploy from reaching a
   database that was never migrated — exactly how the `habits_frequency_check` incident (§3.5)
   happened. This is the highest-value thing to fix and a good answer to "what would you do first?"
6. **No pagination anywhere** (§3.4) — unbounded lists grow with account age, and `/ai/history`
   returns every turn ever.
7. **Repository ownership violated.** `AchievementService` injects `TaskRepository`,
   `HabitRepository`, `HabitCompletionRepository` and `UserRepository`, breaking the project's own
   "one owning service per repository" rule and coupling badge logic to four aggregates. Its
   `checkCleanSweep` also runs an `existsByHabit_IdAndCompletedDate` **per habit** — an N+1 fired
   on *every* task and habit completion.
8. **Achievement checks are synchronous and inside the completion transaction**, so every
   completion pays for up to 10 badge evaluations plus those N+1 queries. These are natural domain
   events.
9. **idToken used as the API credential** where Cognito recommends the accessToken, and no
   validation of `aud` or `token_use`. A token minted for a different client of the same pool would
   pass today.
10. **No `@WebMvcTest`, no security tests, no `AiService` tests, no CI gate** (§5.3).
11. **Logs go to local disk on an ephemeral Beanstalk instance**; actuator is on the classpath but
    unconfigured; no metrics, no dashboards, no alerts.
12. **`DELETE /users/me` is a hard delete** relying on FK cascade — irreversible, and it destroys
    the coin ledger. Also worth a GDPR-flavoured discussion vs. anonymisation.
13. **Documentation drift.** `CLAUDE.md` says the service module is "not yet implemented" (it is,
    ~2,700 lines), claims `prod` uses `ddl-auto: validate` (it is `update`), describes
    `CascadeType.ALL + orphanRemoval` (the code uses DB-level `@OnDelete`), and cites a
    `/check/health` endpoint (the mapping is `/health`). `aws/architecture-diagram.md` documents an
    S3 presigned-upload flow that does not exist. Knowing which of your own docs lie is itself a
    good answer.
14. **Smaller things:** a user-facing error title reads *"Invalid request, you doofus!"*;
    `HabitCompletionService.existsToday` uses `LocalDate.now()` (server zone) while the rest of the
    habit flow is zone-aware; `findAllByHabit_IdInAndCompletedDateBetween` is called with a
    possibly-empty id list; a `console.log` of the API URL is left in
    `frontend/src/services/api.ts` behind a `// TODO - delete this`; `spring-boot-devtools` is a
    parent-POM dependency for every module; `frontend/package.json` is still named
    `@figma/my-make-file`.

---

## 9. Ten likely deep-dive questions

1. **"Walk me through what happens when a user marks a habit done."**
   Expect them to probe the ordering. Lead with: resolve the user's zone → compute the current
   period → a `null` period means not scheduled today (`MULTI_DAY`) → duplicate check (per-day for
   `DAILY`, per-period otherwise) → lateness breaks the streak and forfeits the multiplier →
   **insert the completion row first** so the unique constraint arbitrates races → then mutate
   streaks, write the ledger row, update the balance, check achievements. Name the trade-off:
   pre-check for the message, constraint for the correctness.

2. **"Why a 5-module Maven build instead of packages?"**
   Compile-time enforcement of the dependency direction, a framework-free `model`, and independent
   test scopes (H2 only in `repository`'s test scope). Cost: POM ceremony, slower builds, and
   `@SpringBootApplication(scanBasePackages = …)` has to list every package explicitly.

3. **"Three representations of a task — entity, domain, DTO. Justify it."**
   JPA concerns stay out of business logic; the wire format can change without touching the schema;
   MapStruct generates the mapping at compile time with no reflection. Then concede: for a project
   this size it is arguably over-engineered, and the `model` POJOs are mutable Lombok objects,
   which dilutes the benefit.

4. **"How do you prevent a user earning coins twice for one task?"**
   `@Version` optimistic locking on `TaskEntity`; the second writer's `UPDATE … AND version = ?`
   matches no rows, Spring throws `ObjectOptimisticLockingFailureException`, and the service
   translates it to `TaskAlreadyCompletedException`. Contrast with the habit path, which uses a DB
   unique constraint instead — two legitimate strategies, chosen per invariant. Volunteer that
   `users.total_coins` itself is *not* version-guarded, so concurrent completions of *different*
   tasks can still interleave on the balance.

5. **"How are OpenAI tool calls defined, validated and executed?"**
   JSON-Schema `FunctionParameters` built via helpers; 9 tools (3 read, 6 write); loop capped at 5
   iterations; arguments deserialized into typed POJOs; unknown enum values logged and defaulted;
   execution delegated to the same services the REST API uses, so validation and transactions are
   shared; errors returned to the model as `{"error": …}` in-band. Then volunteer the two holes:
   no ownership check on model-supplied ids, and the whole loop runs inside one transaction.

6. **"The AI kept telling users to do habits they'd already done. How did you fix it?"**
   Root cause: the model was inferring period membership from `lastCompletedDate`. Fix: compute the
   answer in Java (`buildPeriodStatus` → `periodStart`, `periodEnd`, `dueDate`,
   `completedThisPeriod`, `daysLate`), render it explicitly in the prompt, and tell the tool
   description to trust those fields. **Generalisable principle: never make an LLM derive something
   you can compute deterministically.** Note it costs no extra queries — it reuses the completion
   set already fetched for the month grid.

7. **"You run `ddl-auto: update` in production. Defend it, then tell me what you'd change."**
   Don't defend it. Explain the incident: Hibernate's `@Enumerated(STRING)` check constraint is
   never widened by `update`, so adding `MULTI_DAY` broke every pre-existing database while fresh
   dev databases passed. Then give the plan: Flyway with versioned migrations in the repo, a
   version table, `validate` in prod, migrations as a deploy step, and expand/contract for
   backwards-compatible rollout.

8. **"Where's your biggest security hole?"**
   The missing ownership check (§8.2 item 1) — name it before they do, explain the fix
   (`findByIdAndUser_Id`, `userId` threaded through every service method), and point out that the
   same fix closes the AI prompt-injection path. Then mention idToken-vs-accessToken and the absent
   `aud`/`token_use` validation.

9. **"How would you test `AiService`, which has no tests today?"**
   Inject a test double for `OpenAIClient` and drive it with canned completions: assert the loop
   terminates on an empty `toolCalls` list, that it stops at 5 iterations, that each tool result is
   appended with the matching `toolCallId`, that a throwing tool yields `{"error": …}` instead of
   propagating, that `classifyConversation` maps tool sets to `ConversationType`, and that
   `createdTaskIds` get back-linked. Then an eval suite over golden transcripts asserting the
   *tool sequence*, not the prose. Contrast with how `HabitCoachNotices` was already made testable
   by extracting it as pure static policy.

10. **"This gets 100× the traffic tomorrow. What breaks first, and what do you do?"**
    Order matters: (a) the connection pool, because of `@Transactional` around the OpenAI call;
    (b) unbounded list endpoints — add keyset pagination; (c) `AchievementService`'s N+1 on every
    completion — make badge checks asynchronous domain events; (d) local-disk logging on an
    ephemeral instance — ship to CloudWatch and expose actuator metrics; (e) `users.total_coins`
    contention — consider deriving the balance from the append-only ledger, or locking it
    explicitly. Close on observability: today there is no way to know which of these is actually
    hurting, so metrics come first.

---

## Appendix — numbers worth remembering

- Backend: 231 Java files, 5 Maven modules, ~2,700 lines of service code.
- Largest classes: `AiService` 561 lines, `HabitService` 436, `TaskService` 212.
- Tests: ~136 backend methods / 13 classes; ~160 frontend cases / 20 files.
- Domain: 9 tables, 11 enums, 13 exception types, 9 AI tools, 10 achievements, 25 seeded cosmetics.
- AI limits: 1,024 completion tokens, 5 tool iterations, 10 history turns, 8 coach notices.
- Coins: `EASY 10/5 · MEDIUM 25/10 · HARD 50/25 · VERY_HARD 100/50 · EXTREME 200/100`
  (reward/penalty); habit streak multiplier `×1.0 -> ×1.25 (>=7) -> ×1.5 (>=14)`.
