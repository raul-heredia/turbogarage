# 🏎️ TurboGarage API

> ⚠️ **AI-Assisted Skeleton — Personal Project**
> The architecture, project structure and task breakdown of this project were designed with the help of [Claude](https://claude.ai) (Anthropic). All implementation code is written from scratch by the developer as a hands-on learning exercise. This is not a production system.

---

## The Story

**RevMasters** is a fictitious tuning shop based in Barcelona. They specialise in performance modifications — engine remaps, suspension setups, brake upgrades, and full livery wraps for track-day enthusiasts.

For years they managed everything with spreadsheets and WhatsApp. Customers would call in, a mechanic would scribble a note, and somehow cars got worked on. But RevMasters is growing. They now have three workshop bays, five mechanics, and a waiting list of clients with increasingly complex builds.

They need a system that can:

- Register customer vehicles with their current spec and modification history
- Create and track workshop orders with parts, labour, and status
- Know which mechanic is assigned to which job and when it's due
- Give clients visibility into the progress of their build

**TurboGarage API** is that system. A clean, domain-driven REST API that RevMasters can eventually plug a front-end into — built properly, with hexagonal architecture, TDD, and no shortcuts.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 25 |
| Framework | Spring Boot 4.0.3 |
| Build tool | Gradle 9.1.0 (Kotlin DSL) |
| Kotlin | 2.3.10 |
| Database | MongoDB |
| Test DB | Flapdoodle Embedded MongoDB |
| Testing | JUnit 5 + Spring Boot Test |
| Coverage | JaCoCo |
| CI | GitHub Actions |

---

## Architecture: Hexagonal (Ports & Adapters)

The domain knows nothing about MongoDB, Spring, or HTTP. All framework concerns live in the infrastructure layer and talk to the domain through port interfaces.

```
src/main/java/com/turbogarage/
│
├── domain/                          # Pure business logic — zero framework dependencies
│   ├── model/                       # Aggregates, entities, value objects
│   └── exception/                   # Domain exceptions (created as needed during development)
│
├── application/                     # Use case orchestration
│   ├── port/
│   │   ├── in/                      # Input ports — what the app can do (use case interfaces)
│   │   └── out/                     # Output ports — what the app needs (repository interfaces)
│   └── service/                     # Use case implementations (@Service)
│
└── infrastructure/                  # The outside world
    ├── adapter/
    │   ├── in/
    │   │   └── rest/                # REST controllers (driving adapters)
    │   └── out/
    │       └── persistence/         # MongoDB adapters (driven adapters)
    │           ├── document/        # MongoDB @Document classes (≠ domain models)
    │           └── repository/      # Spring Data MongoDB repositories
    └── config/                      # Spring @Configuration classes
```

### Rules to keep the architecture honest

- The **domain** layer has **zero** Spring or framework imports. Ever.
- The **application** layer imports domain + port interfaces only. Never infrastructure.
- **Infrastructure** adapters implement port interfaces and own the Spring annotations.
- MongoDB documents live in `infrastructure` — they are **not** domain models. Map explicitly.
- Input ports (`port/in`) are use case contracts: `RegisterVehicleUseCase`, `CreateWorkOrderUseCase`.
- Output ports (`port/out`) are what the app needs: `VehicleRepository`, `WorkOrderRepository`.
- Domain exceptions are created incrementally as real business rules emerge — not upfront.

---

## Getting Started

### Prerequisites

- Java 25 (`sdk install java 25-open` via [SDKMAN](https://sdkman.io))
- MongoDB running locally or via Docker

### Run locally

```bash
./gradlew bootRun
```

### Run tests + coverage

```bash
./gradlew test
# HTML report: build/reports/jacoco/test/html/index.html
```

### Docker — MongoDB

```bash
docker run --name turbogarage-mongo \
  -e MONGO_INITDB_DATABASE=turbogarage \
  -p 27017:27017 \
  -d mongo:8
```

### Environment variables

| Variable | Default | Description |
|---|---|---|
| `MONGO_URI` | `mongodb://localhost:27017/turbogarage` | MongoDB connection string |

---

## CI Pipeline

The pipeline runs on every push and pull request to `main` and `develop`.

**What it does:**
1. Checks out the code and sets up Java 25 (Temurin)
2. Runs all tests via `./gradlew test`
3. Generates the JaCoCo XML + HTML report
4. Posts a coverage summary as a comment on the PR
5. Uploads the full HTML report as a workflow artifact (14-day retention)
6. Writes a coverage table to the GitHub Actions job summary

Coverage thresholds: **60% overall**, **60% changed files**. Both are soft gates (won't block merge by default — tighten as the project matures).

---

## GitHub Issues — Scrum Backlog

All tasks below follow **TDD: write the failing test first (red), make it pass (green), then refactor**. Unit tests are not separate issues — they are part of every implementation task.

---

### 🏗️ Epic 1 — Project Setup & Infrastructure

**Issue 1 — Verify bootRun and CI green on first commit**
```
As a developer, I want the skeleton to boot and CI to pass from commit one
so that I have a clean baseline before writing any domain code.

Acceptance criteria:
- ./gradlew bootRun starts without errors
- /actuator/health returns {"status":"UP"}
- GitHub Actions CI runs and passes (tests + coverage report generated)
- Coverage comment appears on PR
```

**Issue 2 — Verify embedded MongoDB wires up in test profile**
```
As a developer, I want integration tests to use Flapdoodle embedded MongoDB
so that no real database is needed in CI.

Acceptance criteria:
- A smoke @SpringBootTest with @ActiveProfiles("test") loads the context
- Flapdoodle starts and stops automatically
- Test passes in CI
```

---

### 🚗 Epic 2 — Vehicle Domain

**Issue 3 — [TDD] Implement Vehicle domain model**
```
As a developer, I want a Vehicle aggregate in the domain layer
so that the core business concept is modelled with its rules.

TDD steps:
- RED: write tests for valid vehicle creation, plate format validation,
  modification list behaviour (add mod, cannot add duplicate, etc.)
- GREEN: implement Vehicle to pass all tests
- REFACTOR: clean up

Acceptance criteria:
- Vehicle lives in domain/model/, zero Spring imports
- Plate format validated (domain rule, not Bean Validation)
- Tests are pure unit tests, no Spring context
```

**Issue 4 — [TDD] Implement RegisterVehicleUseCase**
```
As a RevMasters employee, I want to register a new customer vehicle
so that it can be tracked in the workshop system.

TDD steps:
- RED: test that service calls the output port, throws if plate already exists
- GREEN: implement RegisterVehicleService
- REFACTOR

Acceptance criteria:
- Input port interface: RegisterVehicleUseCase (port/in)
- Output port interface: VehicleRepository (port/out) with save + existsByPlate
- Service in application/service/ implements input port, injects output port
- Unit-tested with Mockito (no Spring context, no MongoDB)
```

**Issue 5 — [TDD] Implement FindVehicleUseCase**
```
As a RevMasters employee, I want to look up a vehicle by its plate
so that I can view its details and modification history.

TDD steps:
- RED: test happy path + not-found case (domain exception expected)
- GREEN: implement FindVehicleService
- REFACTOR

Acceptance criteria:
- Input port: FindVehicleUseCase
- Throws a domain exception when plate not found
- Unit-tested
```

**Issue 6 — [TDD] Vehicle REST controller**
```
As a client of the API, I want endpoints to register and retrieve vehicles
so that I can interact with the system over HTTP.

TDD steps:
- RED: MockMvc tests for POST /vehicles (201, 409 conflict) and GET /vehicles/{plate} (200, 404)
- GREEN: implement VehicleController in infrastructure/adapter/in/rest/
- REFACTOR

Acceptance criteria:
- Controller injects input port interfaces (not service classes)
- Uses request/response DTOs, not domain models
- @ControllerAdvice maps domain exceptions to correct HTTP codes
```

**Issue 7 — [TDD] Vehicle MongoDB persistence adapter**
```
As a developer, I want a MongoDB adapter that implements VehicleRepository
so that vehicles are actually persisted.

TDD steps:
- RED: integration test with Flapdoodle — save a vehicle, find it by plate, check not-found
- GREEN: implement VehiclePersistenceAdapter
- REFACTOR

Acceptance criteria:
- VehicleDocument in infrastructure/adapter/out/persistence/document/
- Adapter maps between VehicleDocument ↔ Vehicle domain model
- Implements VehicleRepository output port
- Integration-tested with embedded MongoDB
```

---

### 🔧 Epic 3 — Work Order Domain

**Issue 8 — [TDD] Implement WorkOrder domain model**
```
As a developer, I want a WorkOrder aggregate
so that workshop jobs have a well-defined lifecycle.

TDD steps:
- RED: tests for creation, status transitions (PENDING → IN_PROGRESS → DONE),
  invalid transitions must throw domain exceptions
- GREEN: implement WorkOrder
- REFACTOR

Acceptance criteria:
- WorkOrder in domain/model/, zero Spring imports
- Status transitions enforced as domain rules
- Domain exceptions thrown on invalid transitions (created as needed)
- Pure unit tests
```

**Issue 9 — [TDD] Implement CreateWorkOrderUseCase**
```
As a RevMasters mechanic, I want to create a work order linked to a vehicle
so that I can track what needs to be done on a specific car.

TDD steps:
- RED: test service creates and persists the order, test vehicle-not-found case
- GREEN: implement CreateWorkOrderService
- REFACTOR

Acceptance criteria:
- Input port: CreateWorkOrderUseCase
- Output ports: WorkOrderRepository (save), VehicleRepository (findByPlate check)
- Unit-tested with Mockito
```

**Issue 10 — [TDD] Implement UpdateWorkOrderStatusUseCase**
```
As a mechanic, I want to update the status of a work order
so that clients can see real-time progress on their build.

TDD steps:
- RED: test valid and invalid status transitions
- GREEN: implement
- REFACTOR

Acceptance criteria:
- Domain exception thrown on invalid transition
- Use case unit-tested
```

**Issue 11 — [TDD] Work Order REST controller**
```
Acceptance criteria:
- POST /work-orders (201)
- GET /work-orders/{id} (200, 404)
- PATCH /work-orders/{id}/status (200, 422 for invalid transition)
- MockMvc tested
```

**Issue 12 — [TDD] Work Order MongoDB persistence adapter**
```
Acceptance criteria:
- WorkOrderDocument + mapper
- Implements WorkOrderRepository output port
- Integration-tested with Flapdoodle
```

---

### 👨‍🔧 Epic 4 — Mechanic Assignment

**Issue 13 — [TDD] Assign mechanic to work order**
```
As a workshop manager, I want to assign a mechanic to a work order
so that accountability and scheduling are clear.

Acceptance criteria:
- AssignMechanicUseCase input port
- Domain rule: cannot assign to a DONE order (domain exception)
- Unit-tested
- REST endpoint: PATCH /work-orders/{id}/mechanic
```

---

### ✅ Epic 5 — Quality & DevOps

**Issue 14 — Add Mongock for MongoDB migrations**
```
As a developer, I want database migrations managed by Mongock
so that collection structure and indexes are versioned alongside the code.

Acceptance criteria:
- Mongock dependency added
- First changelog class creates the vehicles collection index on plate (unique)
- Runs on startup without errors
```

**Issue 15 — Add Detekt for Kotlin static analysis**
```
Acceptance criteria:
- Detekt configured in build.gradle.kts
- Runs on ./gradlew check
- No violations on the skeleton
- CI fails if Detekt finds issues
```

**Issue 16 — Tighten coverage thresholds in CI**
```
As the project matures, raise minimum coverage gates in ci.yml
from 60% to 80% overall and 80% changed files.

Acceptance criteria:
- Thresholds updated in .github/workflows/ci.yml
- CI verifies all existing tests still meet the bar
```

---

## Project Structure (full)

```
turbogarage/
├── build.gradle.kts
├── settings.gradle.kts
├── .gitignore
├── README.md
├── .github/
│   └── workflows/
│       └── ci.yml                   ← runs on every push and PR
├── gradle/
│   └── wrapper/
│       └── gradle-wrapper.properties
└── src/
    ├── main/
    │   ├── java/com/turbogarage/
    │   │   ├── TurboGarageApplication.kt
    │   │   ├── domain/
    │   │   │   ├── model/           ← Vehicle, WorkOrder, value objects
    │   │   │   └── exception/       ← domain exceptions (created as needed)
    │   │   ├── application/
    │   │   │   ├── port/
    │   │   │   │   ├── in/          ← use case interfaces
    │   │   │   │   └── out/         ← repository/external port interfaces
    │   │   │   └── service/         ← use case implementations
    │   │   └── infrastructure/
    │   │       ├── adapter/
    │   │       │   ├── in/rest/     ← REST controllers + DTOs
    │   │       │   └── out/persistence/
    │   │       │       ├── document/     ← MongoDB @Document classes
    │   │       │       └── repository/   ← Spring Data Mongo repositories
    │   │       └── config/          ← Spring @Configuration classes
    │   └── resources/
    │       └── application.yml
    └── test/
        ├── java/com/turbogarage/    ← unit + integration tests
        └── resources/
            └── application-test.yml
```
