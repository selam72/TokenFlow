# Jira Ticket Plan for Rebuilding the Gateway in Java

This file breaks the Java rewrite into small, teachable tickets from project setup to deployment.

The goal is not only to list tasks. The goal is to reduce the chance that you get blocked.

Assumptions for this ticket plan:

- backend framework: Spring Boot
- build tool: Maven
- database: PostgreSQL
- vector storage: PostgreSQL with `pgvector`
- local environment: Docker Compose
- deployment target: either Azure Container Apps/App Service or a DigitalOcean Droplet
- frontend: reuse the existing React admin UI after backend APIs are ready

Recommended ticket size:

- each ticket should be doable in roughly half a day to one and a half days
- if a ticket feels bigger than that, split it again before starting

## Epic 1: Project Setup and Foundations

### JG-001: Choose the target architecture and write it down

Goal:

- make one clear architecture decision before coding so you do not keep changing direction

Why this matters:

- beginners often lose time by mixing too many options at once
- a written architecture note keeps later tickets consistent

Detailed steps:

1. Decide whether your first deployment target is DigitalOcean or Azure.
2. Decide whether you will use only PostgreSQL first or PostgreSQL plus Redis.
3. Decide whether semantic search will use `pgvector` first or a dedicated vector DB.
4. Write a one-page architecture note in the new Java repo.
5. Include the main components, data stores, external APIs, and deployment target.

Definition of done:

- architecture note exists in the repo
- team can answer "what are we building and where will it run?"

Common blocker:

- trying to keep all cloud options open forever; choose one primary path first

### JG-002: Install and verify the local toolchain

Goal:

- make sure your machine can build and run modern Java projects

Detailed steps:

1. Install Java 21 JDK.
2. Install Maven.
3. Install Docker and Docker Compose.
4. Install an IDE such as IntelliJ IDEA Community Edition or VS Code with Java extensions.
5. Run `java -version`, `mvn -version`, and `docker --version`.
6. Save the expected tool versions in the README.

Definition of done:

- all commands run successfully
- tool versions are documented

Education note:

- if this step is shaky, every later step becomes harder to debug

### JG-003: Scaffold the Spring Boot project

Goal:

- create a clean Java application skeleton instead of adding files randomly

Detailed steps:

1. Use Spring Initializr.
2. Choose Maven, Java 21, Spring Boot 3.x.
3. Add dependencies: Spring Web, Validation, Spring Data JPA, PostgreSQL Driver, Flyway, Actuator, Spring Boot Test.
4. Generate the project.
5. Choose a stable Java package name, for example `com.yourname.gateway`.
6. Commit the untouched scaffold as its own baseline commit.

Definition of done:

- `mvn test` runs
- `mvn spring-boot:run` starts the app

Common blocker:

- changing the Java package name later is annoying; decide it early

### JG-004: Establish project structure and coding conventions

Goal:

- create a predictable place for every kind of code

Detailed steps:

1. Create packages for `controller`, `service`, `repository`, `entity`, `dto`, `config`, `client`, `exception`, and `job`.
2. Add a short architecture section to the README explaining what belongs in each package.
3. Decide on formatting and style tools.
4. Add `.gitignore`, `.env.example`, and a short local setup section.
5. Agree that controllers should stay thin and services should hold business logic.

Definition of done:

- package structure exists
- README explains where new code should go

### JG-005: Add environment configuration and profile support

Goal:

- make the app configurable without editing source code

Detailed steps:

1. Create `application.yml` for base config.
2. Create `application-local.yml` for local overrides.
3. Add config keys for database URL, DB username, DB password, provider API keys, and server port.
4. Make sure secrets are read from environment variables.
5. Document how to start the app with the local profile.

Definition of done:

- app starts using environment variables and profile-specific config

Education note:

- this is the Java equivalent of not hardcoding runtime config in Node.js

### JG-006: Start local PostgreSQL with Docker Compose

Goal:

- create a reproducible local database environment for everyone

Detailed steps:

1. Add `docker-compose.yml`.
2. Use a PostgreSQL image that supports `pgvector`, such as `pgvector/pgvector:pg16`.
3. Expose port `5432`.
4. Add a named volume so data survives container restarts.
5. Set local username, password, and database name.
6. Confirm you can connect from the Spring app.

Definition of done:

- `docker compose up -d` works
- Spring Boot connects successfully

## Epic 2: Database and Core App Skeleton

### JG-007: Add Flyway migrations and initial schema baseline

Goal:

- manage schema changes safely under version control

Detailed steps:

1. Add the first Flyway migration.
2. Create a simple test table or app metadata table to prove migrations run.
3. Ensure migration runs automatically on app startup in local development.
4. Document how to reset the local database when needed.

Definition of done:

- Flyway migration history table appears in PostgreSQL
- app starts cleanly with migrations applied

### JG-008: Add a health endpoint and smoke test

Goal:

- confirm the backend is actually reachable before adding domain logic

Detailed steps:

1. Enable Spring Boot Actuator health endpoint.
2. Add a basic custom endpoint such as `/api/v1/health` if desired.
3. Return app version and environment name.
4. Test locally with `curl` or Postman.

Definition of done:

- health endpoint returns 200
- README includes one example request

### JG-009: Create the request and response DTOs for routing

Goal:

- define the API contract before implementing business logic

Detailed steps:

1. Create `RouteRequest` DTO.
2. Include fields such as `prompt`, `threadId`, `provider`, `model`, `userId`, and metadata if needed.
3. Create `RouteResponse` DTO.
4. Add validation annotations like `@NotBlank`.
5. Add enums or validation strategy for supported providers and models.

Definition of done:

- DTOs compile
- request contract is documented

### JG-010: Add request validation and global exception handling

Goal:

- reject bad input cleanly and consistently

Detailed steps:

1. Use Bean Validation on request DTOs.
2. Create `@ControllerAdvice` for API error handling.
3. Return consistent JSON error responses.
4. Include error code, message, and timestamp.
5. Test invalid payloads manually.

Definition of done:

- invalid requests return clean 400 responses
- stack traces are not leaked to clients

### JG-011: Create the main `GatewayController` with a mock response path

Goal:

- establish the main route shape without external dependencies yet

Detailed steps:

1. Add `POST /api/v1/route`.
2. Accept `RouteRequest` using `@Valid`.
3. Return a mock response that includes the input prompt and a fake provider/model.
4. Add one controller test.
5. Verify local JSON request/response flow.

Definition of done:

- endpoint responds correctly without touching a real LLM

## Epic 3: Persistence and Domain Modeling

### JG-012: Model and persist conversation messages

Goal:

- support threaded chat history like the Node gateway does

Detailed steps:

1. Create `ConversationMessage` entity.
2. Add fields: `id`, `threadId`, `role`, `content`, `createdAt`.
3. Create repository methods to fetch messages ordered by time.
4. Create `ConversationService` with `saveUserMessage`, `saveAssistantMessage`, and `getThreadHistory`.
5. Add tests for saving and loading a thread.

Definition of done:

- messages round-trip correctly through the database

### JG-013: Model and persist request logs

Goal:

- record cost, latency, provider, and outcome for each request

Detailed steps:

1. Create `RequestLog` entity.
2. Include fields such as request ID, thread ID, user ID, prompt, response summary, provider, model, cost, latency, cache hit type, success flag, error reason, and created time.
3. Create repository and service classes.
4. Add one integration test that persists a sample log.

Definition of done:

- logs are stored with enough fields to debug production behavior

### JG-014: Create runtime configuration storage model

Goal:

- move dynamic gateway behavior out of hardcoded Java classes

Detailed steps:

1. Decide whether runtime config lives in a DB table or versioned JSON file plus admin API.
2. Create a schema that can store default model, fallback model, retry count, cache settings, guardrail settings, and system prompt.
3. Create `RuntimeConfigService` to load active config.
4. Seed one default config record via migration or startup initializer.

Definition of done:

- application can load one active runtime configuration

## Epic 4: Provider Integration

### JG-015: Define provider abstractions before implementing any provider

Goal:

- prevent provider-specific code from leaking everywhere

Detailed steps:

1. Create `LlmProviderClient` interface.
2. Define a request object and response object used internally by the app.
3. Decide how token usage and cost metadata will be returned.
4. Add enums for provider names.
5. Add unit tests for provider selection logic if possible.

Definition of done:

- there is one stable abstraction all provider clients must implement

### JG-016: Implement the first real provider client, OpenAI

Goal:

- make one provider work end to end before adding more

Detailed steps:

1. Create `OpenAiClient` implementing `LlmProviderClient`.
2. Read API key from environment variables.
3. Use Java `HttpClient`, Spring `RestClient`, or `WebClient`.
4. Map provider JSON into internal response objects.
5. Handle non-200 responses cleanly.
6. Write tests with a mocked provider server.

Definition of done:

- backend can call OpenAI and return a real answer locally

Common blocker:

- trying to support multiple providers before the first one is stable

### JG-017: Add provider fallback and retry strategy

Goal:

- keep the gateway resilient when a provider fails or rate-limits

Detailed steps:

1. Add configurable retry count.
2. Implement exponential backoff or a simple linear backoff first.
3. Define which status codes trigger retries.
4. Define which status codes trigger provider/model fallback.
5. Log when retries and fallbacks happen.

Definition of done:

- provider failures are handled by policy instead of ad hoc `try/catch`

## Epic 5: Routing and Main Flow

### JG-018: Implement the core `GatewayService`

Goal:

- move orchestration logic out of the controller

Detailed steps:

1. `GatewayController` should call `GatewayService`.
2. `GatewayService` should load config, get conversation history, select model, call provider, save messages, and save logs.
3. Return one clean `RouteResponse`.
4. Keep controller thin.
5. Add service-level tests with mocked dependencies.

Definition of done:

- main request path works through service orchestration

### JG-019: Implement routing rules and default model selection

Goal:

- reproduce the config-driven routing behavior from the Node gateway

Detailed steps:

1. Create `RoutingService`.
2. Implement three cases: explicitly requested model, metadata-based rule, default route.
3. Add support for weighted choices later if needed.
4. Record routing decisions in a structured form for logs.
5. Write unit tests covering each route case.

Definition of done:

- routing reason is explainable for every request

### JG-020: Add cost calculation and response metadata

Goal:

- measure how expensive requests are and return useful metadata

Detailed steps:

1. Create a cost calculator service.
2. Map token usage from provider responses into cost.
3. Save calculated cost to logs.
4. Include cache hit metadata in the route response where useful.

Definition of done:

- each successful request can be tied to an approximate cost

## Epic 6: Caching

### JG-021: Add exact-match cache table and service

Goal:

- avoid paying for repeated identical prompts

Detailed steps:

1. Create a `SimpleCacheEntry` entity.
2. Include prompt hash or cache key, provider, model, user scope, response payload, created time, and expiry time.
3. Add lookup and write methods.
4. Check the exact cache before calling the provider.
5. Add tests for cache hit, miss, and expiry.

Definition of done:

- repeated identical prompts return cached results when valid

### JG-022: Decide whether exact cache should stay in PostgreSQL or move to Redis

Goal:

- make a conscious performance decision instead of guessing

Detailed steps:

1. Measure latency of exact cache lookup in PostgreSQL.
2. Estimate expected traffic.
3. If latency is acceptable, stay with PostgreSQL for version 1.
4. If not, create a follow-up ticket to introduce Redis.
5. Record the decision and reasoning in the README.

Definition of done:

- the team has a written cache-store decision

## Epic 7: Semantic Search and Guardrails

### JG-023: Enable `pgvector` and create embedding tables

Goal:

- prepare the database for semantic similarity features

Detailed steps:

1. Add a Flyway migration that enables the `vector` extension.
2. Create tables for semantic cache entries and guardrail embeddings.
3. Add the required indexes if appropriate.
4. Verify the migration on a fresh database.

Definition of done:

- `pgvector` is active and tables exist

### JG-024: Implement embedding generation service

Goal:

- turn text into vectors for similarity search

Detailed steps:

1. Choose the embedding provider, for example OpenAI embeddings.
2. Create `EmbeddingService`.
3. Add a method that takes text and returns a float array or list.
4. Add tests around response parsing and failure handling.
5. Store provider and model metadata for future auditing.

Definition of done:

- app can generate embeddings for sample text

### JG-025: Implement semantic cache lookup and storage

Goal:

- reuse responses for semantically similar prompts, not only identical prompts

Detailed steps:

1. Define similarity threshold in runtime config.
2. Embed the incoming prompt.
3. Query the semantic cache table using vector similarity.
4. If similarity exceeds threshold, return cached response.
5. Otherwise call the provider and store the new embedding and response.

Definition of done:

- semantically similar prompts can hit the cache under controlled conditions

### JG-026: Implement level 1 guardrails using restricted words or phrases

Goal:

- get a cheap first protection layer working early

Detailed steps:

1. Create a guardrail rules table or config structure for restricted terms.
2. Add a service that checks prompt and response text against those rules.
3. Decide whether violation means block, redact, or regenerate.
4. Log every guardrail hit.

Definition of done:

- obvious restricted phrases are blocked or handled consistently

### JG-027: Implement semantic guardrails using embeddings

Goal:

- catch near-matches and paraphrases that string matching misses

Detailed steps:

1. Create admin logic to store guardrail example utterances.
2. Generate embeddings for each example utterance.
3. Compare prompt or response embeddings against guardrail embeddings.
4. Use a configurable threshold.
5. Add tests and manual examples to tune the threshold.

Definition of done:

- guardrail checks can block semantically similar unsafe content examples

## Epic 8: Admin APIs

### JG-028: Add logs query API for the admin UI

Goal:

- let operators inspect recent requests and failures

Detailed steps:

1. Create `LogsController`.
2. Add pagination.
3. Add simple filters such as date, provider, success flag, and user ID.
4. Return data shaped for the frontend.
5. Add one controller test and one repository test.

Definition of done:

- admin can fetch paginated logs from the backend

### JG-029: Add runtime config admin APIs

Goal:

- let operators view and change active routing and guardrail config safely

Detailed steps:

1. Add `GET /api/v1/admin/config`.
2. Add `PUT /api/v1/admin/config`.
3. Validate config updates before saving.
4. Keep an audit trail of who changed what and when if possible.
5. Prevent malformed config from breaking the app.

Definition of done:

- active config can be read and updated without redeploying

### JG-030: Add guardrail admin APIs

Goal:

- support the same operational ability the Node UI has for guardrails

Detailed steps:

1. Add `GET /api/v1/admin/guardrails`.
2. Add `POST /api/v1/admin/guardrails`.
3. Add `DELETE /api/v1/admin/guardrails/{id}`.
4. Regenerate embeddings when new semantic guardrail examples are added.
5. Return clear validation errors on bad input.

Definition of done:

- admin can manage guardrails through API endpoints

## Epic 9: Frontend Integration

### JG-031: Point the existing React frontend at the Java backend

Goal:

- reuse the current admin UI instead of rebuilding one immediately

Detailed steps:

1. Inventory the endpoints the frontend currently expects.
2. Match those endpoints in the Java backend, or document intentional differences.
3. Add environment-based API base URL handling.
4. Run the frontend locally against the Java backend.
5. Fix response shape mismatches one by one.

Definition of done:

- logs, config, and guardrails UI screens work against the Java backend locally

### JG-032: Add a minimal manual QA checklist for the UI

Goal:

- avoid shipping obvious broken workflows

Detailed steps:

1. Write a checklist covering logs view, config edit, guardrail add/delete, and route request test.
2. Verify loading and error states.
3. Test both happy path and invalid input path.

Definition of done:

- one repeatable checklist exists for manual verification

## Epic 10: Testing and Quality

### JG-033: Add unit tests for routing, cost, and guardrail logic

Goal:

- lock down pure logic before system complexity grows further

Detailed steps:

1. Test provider/model validation.
2. Test route selection.
3. Test fallback eligibility.
4. Test exact guardrail matches.
5. Test cost calculation.

Definition of done:

- core pure logic has good unit coverage

### JG-034: Add integration tests with Testcontainers

Goal:

- prove that the app works with a real PostgreSQL instance, not just mocks

Detailed steps:

1. Add Testcontainers dependency.
2. Start PostgreSQL in tests.
3. Run Flyway migrations in the test environment.
4. Test repositories and a realistic request flow.
5. Add one end-to-end service integration test.

Definition of done:

- tests pass against a real containerized PostgreSQL instance

### JG-035: Add mocked provider integration tests

Goal:

- test provider failure and success behavior without real API spend

Detailed steps:

1. Use WireMock or MockWebServer.
2. Simulate successful provider responses.
3. Simulate timeouts, rate limits, and 5xx errors.
4. Verify retry and fallback behavior.

Definition of done:

- provider client logic is tested without live external dependencies

## Epic 11: Packaging and Delivery

### JG-036: Containerize the Spring Boot application

Goal:

- make the app deployable in a consistent way across environments

Detailed steps:

1. Add a `Dockerfile`.
2. Use a stable JDK/JRE base image such as Eclipse Temurin.
3. Build the jar with Maven.
4. Copy the jar into the runtime image.
5. Start the app with `java -jar`.
6. Test the image locally.

Definition of done:

- app runs from Docker locally

### JG-037: Add Docker Compose for local full-stack development

Goal:

- run backend plus database together locally with one command

Detailed steps:

1. Add the Java API service to `docker-compose.yml`.
2. Wire it to PostgreSQL.
3. Expose backend and DB ports.
4. Confirm logs show successful startup.
5. Document one-command local startup.

Definition of done:

- local stack starts with Docker Compose

### JG-038: Add CI pipeline in GitHub Actions

Goal:

- automatically build and test the app on every push or pull request

Detailed steps:

1. Add a GitHub Actions workflow.
2. Set up Java and Maven.
3. Run unit tests.
4. Run integration tests if feasible.
5. Build the jar.
6. Optionally build the Docker image.

Definition of done:

- pull requests get automatic build feedback

## Epic 12: Deployment

### JG-039: Choose and document the first staging deployment target

Goal:

- avoid vague deployment work later

Detailed steps:

1. Decide whether staging will be Azure or DigitalOcean.
2. Document how the app, DB, secrets, and DNS will be handled.
3. Record rough monthly cost expectations or student-credit impact.

Definition of done:

- there is a written staging deployment plan

### JG-040: Deploy the app to staging

Goal:

- prove the app runs outside your laptop

Detailed steps:

1. Provision the target service or VM.
2. Set environment variables and secrets.
3. Deploy the backend container.
4. Connect to the staging PostgreSQL instance.
5. Verify health endpoint and one route call.
6. Record the deployment steps exactly.

Definition of done:

- staging backend is reachable and functional

### JG-041: Deploy the frontend admin UI to staging

Goal:

- make the operational UI usable in the deployed environment

Detailed steps:

1. Build the frontend.
2. Set the Java backend base URL.
3. Deploy static files to your chosen host.
4. Verify logs, config, and guardrails screens against staging backend.

Definition of done:

- frontend works against the staging backend

## Epic 13: Production Hardening

### JG-042: Add security and operational hardening

Goal:

- reduce the gap between a demo and a production service

Detailed steps:

1. Add rate limiting or gateway protection if feasible.
2. Tighten CORS to known origins.
3. Make sure secrets are not logged.
4. Add request IDs for tracing.
5. Review dependency versions and patching plan.
6. Add backup strategy for PostgreSQL.

Definition of done:

- a hardening checklist exists and major obvious gaps are closed

### JG-043: Add observability dashboards or at least documented metrics

Goal:

- make it possible to operate the system once users rely on it

Detailed steps:

1. Decide what metrics matter most.
2. Expose them with Actuator or another metrics path.
3. Add a dashboard or, at minimum, a runbook section describing where to look.
4. Include error rate, latency, request count, cache hit rate, and provider cost.

Definition of done:

- operator can answer "is the service healthy?" with evidence

### JG-044: Write deployment and incident runbooks

Goal:

- reduce panic when something breaks in production

Detailed steps:

1. Write a deployment checklist.
2. Write rollback steps.
3. Write common incident checks, for example database down, provider outage, bad config, or expired secrets.
4. Write backup restore notes.

Definition of done:

- the repo contains a usable operator runbook

## Epic 14: Production Release

### JG-045: Production readiness review

Goal:

- verify the app is good enough to expose to real users

Detailed steps:

1. Review open bugs.
2. Review test coverage for critical paths.
3. Review secrets handling.
4. Review backup and recovery plan.
5. Review staging test results.
6. Decide go or no-go.

Definition of done:

- a conscious release decision is recorded

### JG-046: Deploy production version 1

Goal:

- ship the first usable production Java gateway

Detailed steps:

1. Provision or confirm production infrastructure.
2. Apply database migrations.
3. Deploy backend.
4. Deploy frontend.
5. Run smoke tests.
6. Monitor logs and metrics closely after release.

Definition of done:

- production is live and smoke tested

### JG-047: Post-release review and backlog creation

Goal:

- turn the first deployment into learning instead of just moving on

Detailed steps:

1. Write down what went well.
2. Write down what was confusing.
3. List performance issues, code smells, and missing features.
4. Create follow-up tickets for version 2.

Definition of done:

- a realistic backlog exists for future improvements

## Suggested Execution Order

Start in this order if you want the least blocking path:

1. JG-001 to JG-011
2. JG-012 to JG-020
3. JG-021 to JG-027
4. JG-028 to JG-032
5. JG-033 to JG-038
6. JG-039 to JG-047

## Final Advice for Using These Tickets

If you are working alone and feel lost, do not pick tickets by what looks exciting.

Pick tickets by dependency order.

For example:

- do not build semantic cache before the normal route request works
- do not build frontend integration before the backend API is stable
- do not deploy production before staging works and you have at least basic tests

That discipline is one of the most important habits in production software work.
