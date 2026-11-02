# Lab 5 — RESTful Services (2026–2027)

The Lab 4 VROS application has been extended with the Lab 5 **Compulsory + Homework** requirements.

- **HTTP API:** http://localhost:8081/api/customers, /api/vehicles, /api/deliveries, /api/scenarios
- **Swagger UI:** http://localhost:8081/swagger-ui.html
- **Detailed requirement-by-requirement explanation:** [LAB5_REQUIREMENTS_CODE_MAP.md](LAB5_REQUIREMENTS_CODE_MAP.md)
- **Automatic real-HTTP test:** `python3 scripts/test_lab5_api.py` (application must be running)
- **Start application:** `mvn spring-boot:run` (requires the existing local PostgreSQL database)

The historical Lab 4 explanation is kept below for reference.

---

# Vehicle Routing Optimization System (VROS)

**UAIC Enterprise Architectures — Lab 4 (2026–2027)**  
Scope: **Compulsory (1p) + Homework (2p)**. No Advanced requirements implemented.

## Run on the Paradis laptop (Windows PowerShell)

Prerequisites: Java 21+, Maven, PostgreSQL. On this Paradis laptop, PostgreSQL 17 already runs as container `vros-lab4-postgres` inside **Arch Linux WSL's Docker engine** (not Docker Desktop).

```powershell
# In case WSL/Docker was stopped, start the existing database:
wsl -d archlinux -- bash -lc 'sudo systemctl start docker; docker start vros-lab4-postgres || true'
# The database should answer on Windows localhost:5434.
mvn clean test
mvn spring-boot:run '-Dspring-boot.run.arguments=--vros.demo.enabled=true'

# Optional: run the real PostgreSQL integration tests as well:
$env:RUN_PG_INTEGRATION_TESTS='true'
mvn test
Remove-Item Env:RUN_PG_INTEGRATION_TESTS
```

For other computers with Docker Compose installed, use `docker compose up -d --wait` from the project root instead. Avoid running both the WSL container and the Compose container simultaneously on port 5434.

The demo is a `CommandLineRunner` which inserts sample records on its first run, reports entity counts, and demonstrates both derived and JPQL queries. Data persists between runs. Without the demo flag, the application only validates its schema and starts (a non-web process that then exits). Connection defaults: `localhost:5434`, database `vros_lab4`, user `vros`, password `vros`. Override using `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`. Demo credentials are **local-development only**.

### What was implemented

| Lab requirement | Implementation |
| --- | --- |
| Spring Boot / Spring Data JPA / PostgreSQL | `pom.xml`, `application.properties`, `docker-compose.yml` |
| SQL-created tables, identity PK, FKs and constraints | `src/main/resources/schema.sql` |
| Depot 1:N Vehicle | `Depot.vehicles`, `Vehicle.depot` |
| Vehicle 0..1:0..1 Driver | `Vehicle.driver`, `Driver.vehicle` with **UNIQUE** `driver_id` |
| Customer 1:N Delivery | `Customer.deliveries`, `Delivery.customer` |
| All 5 entity repositories | `repository/*Repository.java` |
| All 5 services | `service/*Service.java` |
| Explicit JPQL | `DeliveryRepository.findDemandForCustomer` |
| Derived query | `VehicleRepository.findByAvailableTrueAndDepotId` |
| Transactional modifying JPQL | `VehicleRepository.updateAvailability` |
| CommandLineRunner smoke test | `DemoRunnerConfiguration` (opt in) |
| Automated tests | `src/test/java/` |

### Database relationships

```text
depots    (1) ---- (N) vehicles
drivers (0..1) -- (0..1) vehicles [vehicles.driver_id UNIQUE NULLABLE]
customers (1) ---- (N) deliveries
```

Each vehicle has one home depot; its route will start and end there in future VRP labs. There is no routing algorithm in Lab 4.

`Driver` and `Customer` **extend an abstract `@MappedSuperclass ContactPerson`**, reusing `id`, `name`, `email`, and `phone` mappings. They are separate entities and table identities, not a `SINGLE_TABLE` or `JOINED` inheritance hierarchy. A person can be a customer and driver independently; no cross-table person uniqueness is implied.

Coordinates are currently a non-empty WGS84 `latitude,longitude` string, not a geospatial PostgreSQL POINT/PostGIS column. This keeps the Lab 4 SQL/JPA mapping simple; the value can be migrated to a spatial type in a future optimization lab.

The `schema.sql` script is idempotent and PostgreSQL-specific. The application uses `spring.sql.init.mode=always` and `spring.jpa.hibernate.ddl-auto=validate` to avoid simultaneous Hibernate schema generation. All tables and indexes remain after process exit. Delete the named Docker volume only if you explicitly want to reset the demo database.

**Constraint notes:** positive vehicle capacity/delivery quantity; unique vehicle/depot names and emails within their respective tables; required depot/customer FKs; optional unique driver FK; restricted delete of referenced depot/customer; driver detaches on deletion.

### Manual acceptance checks

Run the enabled demo and look for `VROS DEMO OK`. Run it twice to verify no duplicate demo customers, vehicles, or deliveries. Verify a second vehicle cannot refer to an assigned driver (service validation + unique database FK), invalid capacity/quantity is rejected, and unknown vehicle availability updates fail.

The project deliberately does not expose REST endpoints yet: Lab 4 only requests persistence, query methods, services, and a startup test.

## Requirement-to-code walkthrough

See [LAB4_REQUIREMENTS_CODE_MAP.md](LAB4_REQUIREMENTS_CODE_MAP.md) for all 13 statement bullets, 46 exact code snippets with file/line locations, explanations, tests, and Advanced gaps.
