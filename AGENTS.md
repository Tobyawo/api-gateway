# AGENTS.md

## Cursor Cloud specific instructions

### Service overview
This repo is a single Spring Boot service: **`ea-api-gateway`** (Spring Cloud Gateway, Java 17, Maven). It is a stateless reactive (WebFlux) API gateway that authenticates requests via a custom JWT `WebFilter` (`JWTFilter`) and routes to three downstream microservices whose source lives in **separate repos not present here** (`customer-service` → :8098, `account-service` → :8999, `user-service` → :8087). There is no database.

### Build / test / run (use the committed Maven wrapper `./mvnw`)
- Build (runs tests): `./mvnw -B clean package` → produces `target/ea-api-gateway.jar` (`finalName` is fixed to `ea-api-gateway`).
- Test only: `./mvnw -B test` (the only test is `EaApiGatewayApplicationTests.contextLoads`, a Spring context smoke test with no external deps).
- Run (dev): `./mvnw spring-boot:run` **or** `java -jar target/ea-api-gateway.jar`. The gateway listens on **port 8181**.
- Lint: there is no configured linter (no Checkstyle/Spotless/PMD); "lint" is effectively the compile step in `./mvnw package`.

### Non-obvious caveats
- **JDK:** only JDK 21 is installed on the VM. The project sets `java.version=17`, so JDK 21 compiles/runs it fine (Spring Boot 3.3.5 supports 21). No JDK 17 is required.
- **Downstream services are not in this repo.** Requests to `/customers/**`, `/account-service/**`, `/gm-user/**` with a *valid* JWT will pass auth and then fail with `500` / `Connection refused` because the downstream targets are not running. This is expected here; it still proves auth + routing work. Full end-to-end routing requires cloning/running those separate services.
- **JWT contract** (see `JWTUtil`): tokens must be HMAC256-signed with the `jwt-secret` (default `somerandomsecret`), have subject `User Details`, issuer `get4me`, and an `email` claim. Public paths that bypass auth: `/actuator/**` and `/customers/sign-up`.
- **Docker Compose is not usable as-is in the VM without extra setup:** `docker-compose.yml` requires two pre-existing external Docker networks (`gm-services-docker-network`, `ea-services-docker-network`) and expects `target/ea-api-gateway.jar` to be built first (the `Dockerfile` just `ADD`s the prebuilt jar). For local dev, prefer `./mvnw spring-boot:run` over Docker.
- The local `application.properties` routes point at `localhost:8098/8999/8087`; `docker-compose.yml` overrides them to container hostnames via env vars.
