# Gateway App Explained for a Beginner

This document explains the `gateway/` project as if you are reading your first real production-style Node.js codebase.

The goal is not only to tell you what each file does, but to help you build the mental model you need to understand why the project is shaped this way, what makes it "production grade", and what you should pay attention to if you were asked to build something similar yourself.

This gateway is an AI middleware system. It sits between a client and multiple LLM providers, adds validation, routing, caching, guardrails, logging, configuration, and an operations UI.

## 1. First Principles: What You Need to Understand Before Reading the Code

### What Node.js is

Node.js is a JavaScript runtime. Browsers run JavaScript for frontend code. Node.js runs JavaScript on the server.

That means with Node.js you can:

- listen for HTTP requests
- call external APIs like OpenAI or Anthropic
- read and write files
- talk to databases
- schedule jobs
- run build and deployment tooling

Node.js is very good at I/O-heavy work. I/O-heavy means tasks like network calls, database calls, file reads, and cloud API calls. This gateway is mostly I/O-heavy, so Node.js is a reasonable fit.

### What TypeScript is

This project is not plain JavaScript. It is TypeScript.

TypeScript is JavaScript plus types.

Types help catch mistakes before runtime, for example:

- passing a number where a string is expected
- forgetting a field in an object
- calling a method that does not exist
- mixing provider names and model names incorrectly

You can think of TypeScript as a safety layer on top of JavaScript. The code you write is checked by the TypeScript compiler and then turned into JavaScript that Node.js can actually run.

### What npm is

`npm` is the Node package manager.

You rarely build a serious application from scratch with zero libraries. Instead, you declare dependencies in `package.json`, and `npm install` downloads them.

Examples from this project:

- `zod` validates request payloads
- `axios` makes HTTP calls
- `aws-cdk-lib` defines AWS infrastructure
- `@aws-sdk/*` talks to AWS services
- `jest` runs tests
- `token.js` abstracts LLM provider calls

### What async and await mean

Most interesting backend work is asynchronous.

When this gateway calls:

- DynamoDB
- S3
- OpenSearch
- Secrets Manager
- an LLM provider

it cannot get the answer instantly. It must wait for the network.

In Node.js, you usually represent that wait using `Promise`, `async`, and `await`.

This is one of the biggest mindset shifts for beginners:

- synchronous code means "do one thing completely, then do the next"
- asynchronous code means "start work, wait efficiently, resume later"

Because of that, production Node.js code is full of `async` functions.

### What serverless means in this project

This gateway is built with AWS serverless services.

That means the backend is not one long-running Node server like an Express app on a VPS. Instead, it is a set of AWS Lambda functions invoked on demand.

In this design:

- API Gateway receives HTTP traffic
- Lambda runs the code for each request
- DynamoDB stores operational data
- S3 stores files and longer-lived data
- Athena queries archived logs
- OpenSearch Serverless stores vector embeddings

This matters because serverless changes how you think about code:

- instances are short-lived
- you should avoid assuming local state stays around
- cold starts can exist
- configuration and secrets must be externalized
- storage must live outside the function process

### What "production grade" should mean

People use this phrase loosely. In practice, production-grade backend code usually tries to solve these problems:

- invalid input
- secret handling
- observability
- retries and transient failures
- cost control
- scaling
- deployment repeatability
- testing
- safe configuration changes
- operational tooling for debugging

This codebase addresses many of those concerns, even though it still has areas that should be hardened further before I would call it fully mature.

## 2. What This Gateway Actually Does

At a high level, the gateway takes an incoming prompt and decides how to handle it.

Possible steps include:

1. Validate the request shape.
2. Load routing and guardrail configuration.
3. Extract user identity and metadata.
4. Load prior message history if a thread already exists.
5. Check simple cache.
6. Check semantic cache.
7. Choose a provider and model.
8. Call the LLM.
9. Run guardrail checks on the response.
10. Save the conversation history.
11. Log metadata, latency, success/failure, and cost.
12. Return the response to the client.

That is why this codebase has many files. A real system needs more than "call OpenAI and print the answer".

## 3. Top-Level Map of the `gateway/` Folder

Think of the project as four layers.

### Layer 1: Tooling and project configuration

These files define how the project is built, tested, and deployed.

- `package.json`
- `tsconfig.json`
- `jest.config.js`
- `cdk.json`

### Layer 2: Infrastructure as code

These files define the AWS resources.

- `bin/ai-gateway.ts`
- `lib/ai-gateway-stack.ts`

### Layer 3: Runtime backend logic

These are the Lambda handlers and shared utilities.

- `lambda/router.ts`
- `lambda/logs.ts`
- `lambda/migrateLogs.ts`
- `lambda/vectorIndex.ts`
- `lambda/guardrailsAPIHandler.ts`
- `lambda/presignedUrlConfig.ts`
- `lambda/util/*`

### Layer 4: Operations frontend

This is the React UI used to inspect logs, manage config, and manage guardrails.

- `frontend-ui/*`

## 4. The Important Configuration Files and Why They Exist

### `package.json`

This is the most important metadata file in a Node.js app.

It answers these questions:

- What is this project called?
- Which packages does it depend on?
- Which commands should developers run?
- Which file acts as the package binary entry?

In this project:

- `name` is `ai-gateway`
- `version` is `0.1.0`
- `bin` points to `bin/ai-gateway.js`
- `scripts` defines common tasks

#### What the scripts mean

- `build`: runs `tsc`, which compiles TypeScript
- `watch`: runs `tsc -w`, which recompiles on file changes
- `test`: runs Jest
- `cdk`: runs the AWS CDK CLI
- `deploy`: runs `cdk deploy`
- `deploy-hotswap`: builds the frontend and does a CDK hotswap deployment

#### Why this file matters in production

`package.json` becomes the contract for local development, CI, and deployment automation. If your scripts are messy or inconsistent, every developer and every CI job has to guess how to build the project.

#### Dependency categories in this project

Infrastructure and AWS:

- `aws-cdk-lib`, `constructs`, `@aws-cdk/aws-lambda-nodejs`
- many `@aws-sdk/*` packages for DynamoDB, S3, Athena, Bedrock, Secrets Manager, Scheduler, and OpenSearch

AI and LLM integration:

- `openai`
- `@anthropic-ai/sdk`
- `token.js`

Validation and utility:

- `zod`
- `axios`
- `sentence-splitter`
- `json2csv`
- `parquets`
- `dotenv`

Tooling:

- `typescript`
- `ts-node`
- `jest`
- `ts-jest`
- `esbuild`
- `@types/*`

#### Alternatives to `package.json`

There is no real alternative to having a package manifest in Node.js, but you do have ecosystem choices.

- package manager alternatives: `pnpm`, `yarn`, `bun`
- runtime alternative: `Deno` or `Bun`
- scripting alternatives: `Makefile`, `justfile`, task runners, or CI scripts

For most backend Node.js teams, `package.json` is still the center of gravity.

### `tsconfig.json`

This file configures the TypeScript compiler.

Important settings in this project:

- `target: ES2020`: compile to JavaScript features supported by modern runtimes
- `module: commonjs`: output CommonJS modules for the backend
- `lib: ["es2020", "dom"]`: include standard library type definitions
- `outDir: dist`: compiled output goes to `dist/`
- `declaration: true`: emit `.d.ts` type declarations
- `strict: true`: enable stricter type checking
- `noImplicitAny: true`: do not allow silent `any`
- `strictNullChecks: true`: force null/undefined awareness
- `noImplicitReturns: true`: catch code paths that forget to return
- `resolveJsonModule: true`: allow importing JSON files directly
- `esModuleInterop: true`: smooth interop with CommonJS libraries

#### Why this matters

If `tsconfig.json` is too loose, you lose the safety benefits of TypeScript.

If it is too strict for the team, development can become frustrating.

This project leans fairly strict, which is a good sign for production-oriented code.

#### Alternatives

- plain JavaScript with JSDoc types
- build with `swc` or `esbuild` and use TypeScript only for type-checking
- use ESM instead of CommonJS in the backend

### `jest.config.js`

This config tells Jest how to run tests.

In this project:

- environment is Node
- tests live under `test/`
- test files match `**/*.test.ts`
- `ts-jest` transforms TypeScript test files

#### Why this matters

Without test configuration, CI and local developers cannot run a consistent test suite.

#### Alternatives

- `Vitest`
- `Mocha` plus assertion libraries
- Node's built-in test runner

Today, many TypeScript projects prefer Vitest for speed, but Jest is still common.

### `cdk.json`

This file tells AWS CDK how to run the app that defines infrastructure.

The most important line is:

- `app: npx ts-node --prefer-ts-exts bin/ai-gateway.ts`

That means CDK should execute the TypeScript entry point directly using `ts-node`.

It also contains many CDK context flags. Those flags are AWS CDK feature toggles and behavior switches. You usually do not memorize them. The important beginner idea is this: infrastructure tools also need configuration, just like application code.

#### Alternatives

- Terraform
- Pulumi
- Serverless Framework
- AWS SAM
- manual console setup, which is not recommended for serious work

### `bin/ai-gateway.ts`

This is the CDK app entry point.

Its job is simple:

- create a `cdk.App()`
- instantiate `AiGatewayStack`

This file is small because the real infrastructure definition lives in the stack file.

### `lib/ai-gateway-stack.ts`

This is the most important infrastructure file in the project.

It defines almost everything AWS should create:

- S3 buckets for logs, config, guardrails, and frontend assets
- DynamoDB tables for messages, logs, and cache
- Secrets Manager secret for provider keys
- OpenSearch Serverless collection for vector search
- Lambda functions for routing, logs, migration, config, guardrails, and index creation
- API Gateway routes
- scheduled log migration rule
- CloudFront distribution for the frontend

This file matters because it is the deployment blueprint. In production, repeatable infrastructure is a huge advantage.

#### Alternatives

- break the stack into multiple stack files for maintainability
- use Terraform or Pulumi instead of CDK
- for non-AWS hosting, use Docker Compose, Terraform, Bicep, Azure Container Apps config, Kubernetes manifests, or DigitalOcean App Platform config

### Frontend config files

The React admin UI has its own config files because the frontend is effectively a separate application.

#### `frontend-ui/package.json`

Defines frontend dependencies and scripts.

- `dev`: Vite dev server
- `build`: TypeScript build plus Vite bundle
- `lint`: ESLint
- `preview`: preview built files locally

#### `frontend-ui/vite.config.ts`

Vite is the frontend build tool and dev server.

Here it is minimal: it just enables the React plugin.

Alternatives:

- Next.js
- Parcel
- Webpack
- Remix

#### `frontend-ui/eslint.config.js`

ESLint checks code quality and common mistakes.

This config enables:

- base JS lint rules
- TypeScript linting
- React hooks rules
- React refresh compatibility rules

Alternatives:

- Biome
- Rome, historically
- no linter, which is a bad idea on team projects

#### `frontend-ui/tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json`

Frontend builds often split TypeScript config by concern.

- `tsconfig.json` is the root references file
- `tsconfig.app.json` is for browser-side app code
- `tsconfig.node.json` is for Node-side tooling code like the Vite config

This split is common because browser code and Node build-tool code run in different environments and need different compiler assumptions.

## 5. The Runtime Architecture of the Gateway

The easiest way to understand the backend is to follow one request.

### Request lifecycle

1. A client calls the `/route` API Gateway endpoint.
2. API Gateway invokes the `router.ts` Lambda.
3. `router.ts` loads runtime config from S3 by calling `initConfig()`.
4. The request is validated with Zod.
5. Request fields like `threadID`, `prompt`, `provider`, `model`, and `userId` are extracted.
6. Metadata headers are extracted for rule-based routing.
7. Previous conversation history is loaded from DynamoDB.
8. Routing logic decides whether to use a specified model, a rule-based weighted model, or the default model.
9. Before calling the LLM, the system checks caches.
10. If semantic cache is enabled, it generates an embedding and queries OpenSearch.
11. If there is no usable cache hit, the gateway calls the LLM provider.
12. The LLM response is checked against guardrails.
13. User and assistant messages are saved to the message table.
14. A structured log is written to the logs table.
15. The response is returned with cache-hit headers.

That lifecycle is the heart of the whole application.

## 6. The AWS Resources and Why They Exist

### DynamoDB tables

The stack creates three DynamoDB tables.

#### Message table

Purpose:

- stores conversation history by `threadID`
- lets follow-up prompts include prior context

Why not keep messages in memory?

- Lambda instances are disposable
- there may be many instances
- you need durable storage between requests

#### Logs table

Purpose:

- stores short-term operational logs quickly
- supports recent-log UI queries

Why not log directly only to S3?

- S3 is good for storage, not low-latency operational querying
- DynamoDB gives fast reads and writes for recent data

#### Cache table

Purpose:

- stores simple key-value cache entries
- uses TTL to expire entries automatically

Why this helps:

- avoids repeated LLM calls for identical requests
- reduces cost and latency

### S3 buckets

The stack creates several buckets, each with a different responsibility.

#### Log bucket

- stores archived Parquet logs
- stores Athena query results

#### Config bucket

- stores runtime JSON config
- lets the frontend update the configuration through presigned URLs

#### Guardrails bucket

- stores the initial guardrail utterances JSON file

#### Frontend bucket

- hosts the built React app as a static website

### OpenSearch Serverless vector collection

Purpose:

- store embeddings for semantic cache and guardrails
- support nearest-neighbor searches

Why vectors matter:

- exact string matching only catches identical text
- embeddings let the system reason about semantic similarity
- that enables "this prompt is similar to something we have seen before"

### Secrets Manager

Purpose:

- store provider API keys
- avoid hardcoding secrets in source control

### Athena and Glue

Purpose:

- query archived Parquet logs in S3 using SQL-like queries
- keep long-term analytics cheaper than keeping everything in DynamoDB

### API Gateway

Purpose:

- provide public HTTP endpoints
- apply API keys and throttling
- handle CORS and access logging

Routes created by the stack include:

- `POST /route`
- `GET /logs`
- `GET /config`
- `GET /guardrails`
- `POST /guardrails`
- `DELETE /guardrails/{id}`

### CloudFront plus S3 for frontend hosting

Purpose:

- serve the React UI
- expose an injected `window.API_ENDPOINT` pointing to the API Gateway base URL

This is how the frontend learns where the backend lives without hardcoding it at build time.

## 7. File-by-File Backend Walkthrough

### `lambda/router.ts`

This is the primary request handler.

Responsibilities:

- initialize config
- create a logger
- validate the request
- extract request data and metadata
- load conversation history
- call the routing layer
- save messages
- write success or error logs
- return the final HTTP response

Why it exists:

- it is the orchestration point for the main user-facing path

Good design signal:

- it does not contain every detail itself
- it delegates to utilities instead of becoming one giant file

### `lambda/util/validateRequest.ts`

This file validates the incoming event and request body.

Why it matters:

- never trust input from the network
- invalid data should be rejected early
- runtime bugs become harder to reason about if garbage input is allowed through

It uses Zod schemas defined in `lambda/util/schemas/requestSchema.ts`.

That schema ensures things like:

- `prompt` must be a non-empty string
- `provider` must be one of the supported providers
- `model` must be one of the supported model names
- if `model` is provided, `provider` must also be provided

### `lambda/util/extractRequestData.ts`

This file converts validated input into the internal shape the gateway wants.

It also creates a new UUID thread ID if the request does not already provide one.

Why this separation is good:

- validation answers "is the payload valid?"
- extraction answers "which fields do we actually want to carry forward?"

### `lambda/util/getAndSaveMessages.ts`

This file reads and writes conversation history from DynamoDB.

Main functions:

- `getMessageHistory`
- `saveMessage`
- `saveMessages`

Why it exists:

- conversation persistence is a separate concern from routing and model calls
- keeping data access code isolated makes it easier to test and later replace

### `lambda/util/routeRequest.ts`

This file contains the routing decision logic.

It answers the question:

- which provider and model should handle this request?

Possible cases:

- caller explicitly requested a provider/model
- request metadata matches a routing condition
- otherwise use default model
- if the selected call fails with certain status codes, route to a fallback model

This is a very important production concept: you do not always want routing decisions hardcoded. Business rules often change faster than code deployment cycles.

### `lambda/util/retryWithBackoff.ts`

This wraps unstable operations with retries and increasing delays.

Why it matters:

- cloud services fail transiently
- networks timeout
- providers rate-limit you
- retrying immediately in a tight loop is usually wrong

This file is small, but the idea is extremely important for production systems.

### `lambda/util/callLLM.ts`

This is where the actual LLM call path is assembled.

Responsibilities:

- check simple cache
- check semantic cache
- load provider API keys from Secrets Manager
- call the provider through `token.js`
- apply system prompt and message history
- run guardrail checks on the response
- optionally retry with a safer prompt if guardrails are violated
- write new results into cache
- calculate cost

This is one of the core files of the application.

Why it is important architecturally:

- it centralizes AI-call concerns that should not be duplicated across multiple handlers

### `lambda/util/getConfig.ts`

This file loads runtime config from S3 and falls back to a bundled default JSON file.

Why this is useful:

- not every behavior change should require a redeploy
- routing conditions, cache settings, guardrail settings, and system prompt can be adjusted as data

The default config lives in `lambda/util/defaultConfig/config.json`.

That config includes:

- default provider/model
- fallback provider/model
- retry count
- cache enable flags and TTLs
- guardrail threshold and sensitivity
- blocked response text
- system prompt

### `lambda/util/simpleCache.ts`

This file handles exact-match caching in DynamoDB.

Conceptually:

- if the exact same prompt, provider, model, and user scope were seen recently
- return the saved result instead of paying for another LLM call

This is the cheaper and simpler cache layer.

### `lambda/util/semanticCache.ts`

This file handles similarity-based caching using embeddings and vector search.

It does not require the prompt text to be identical. It only needs to be close in meaning.

Why this exists:

- users often ask the same thing using slightly different wording
- exact cache misses still waste cost if the semantic meaning is unchanged

It also schedules deletion of semantic cache documents after a TTL using EventBridge Scheduler and a delete Lambda.

### `lambda/util/vectorSearch.ts`

This file deals with embeddings and signed OpenSearch requests.

Responsibilities:

- call Bedrock Titan Embeddings
- create signed OpenSearch requests
- search KNN vectors
- index documents

This file is AWS-specific and is one of the biggest reasons a Java rewrite without AWS will need a new implementation strategy.

### `lambda/util/checkGuardrails.ts`

This file applies two levels of guardrails.

Level 1:

- string matching against restricted words

Level 2:

- semantic similarity search against known forbidden utterances

Why this design is useful:

- level 1 is cheap and fast
- level 2 is more expensive but catches meaning rather than exact text

### `lambda/util/calculateCost.ts`

This file maps provider/model token usage to dollar cost.

This matters operationally because LLM systems are not only about correctness. They are also about spend.

### `lambda/util/constants.ts`

Contains supported providers, supported models, default system prompt, and fallback HTTP statuses.

Why this matters:

- central constants reduce duplication
- provider/model validation becomes easier

### `lambda/util/types.ts`

This file is your shared vocabulary.

It defines the internal types used across the backend, such as:

- request payload shapes
- routing config
- guardrail config
- cache config
- provider/model unions
- log event types

In TypeScript projects, good shared types are part of the architecture, not just optional decoration.

### `lambda/util/routingLog.ts`

This file builds a structured event trail describing why the router made certain decisions.

That is useful when debugging questions like:

- why did this request go to Anthropic instead of OpenAI?
- why did fallback happen?
- was there a cache hit?
- did guardrails trigger?

### `lambda/logs.ts`

This handler powers the operations UI for logs.

It supports two modes:

- recent logs from DynamoDB
- older archived logs from Athena

This is a good example of storage tiering:

- fast store for operational access
- cheaper analytical store for historical access

### `lambda/migrateLogs.ts`

This scheduled job moves older logs from DynamoDB into Parquet files in S3.

The job:

1. scans old items
2. groups them into partitions
3. writes Parquet files to temp storage
4. uploads them to S3
5. deletes migrated DynamoDB items

This is the kind of operational housekeeping code real systems often need.

### `lambda/vectorIndex.ts`

This file is used as a custom resource handler during infrastructure provisioning.

It creates vector indexes in OpenSearch and can seed the guardrails index.

This teaches an important lesson: production systems often need provisioning code in addition to request-serving code.

### `lambda/deleteDocument.ts`

This deletes semantic cache documents from OpenSearch when TTL schedules fire.

It exists because vector cache entries are not stored in DynamoDB with native TTL in this design.

### `lambda/presignedUrlConfig.ts`

This handler returns presigned S3 URLs for reading or updating the runtime config JSON.

Why this is useful:

- frontend can update config without directly holding AWS credentials
- backend does not need to proxy the entire file body itself

### `lambda/guardrailsAPIHandler.ts`

This is the CRUD-style API for guardrail entries.

It supports:

- `GET` guardrails
- `POST` a new guardrail phrase
- `DELETE` a guardrail by ID

This is an admin-oriented Lambda, not the main user request path.

## 8. How the Frontend Works

The frontend is a React app built with Vite.

Its purpose is operations, not the core prompt-serving path.

### `frontend-ui/src/App.tsx`

This is the main UI shell.

It manages:

- switching between short-term and long-term logs
- pagination state
- modal state
- opening config and guardrail management views

### `frontend-ui/src/services/logs.service.ts`

This file calls the `/logs` API.

It reads `window.API_ENDPOINT`, which is injected during deployment from CDK.

That deployment-time injection is important because frontend builds often need to know backend URLs.

### `frontend-ui/src/services/config.service.ts`

This file requests presigned URLs, then uses them to read or update the config file in S3.

### `frontend-ui/src/services/guardrails.service.ts`

This file talks to the `/guardrails` endpoints to fetch, create, and delete guardrails.

## 9. What This Project Teaches You About Production Node.js

If you want to learn production Node.js from this codebase, pay attention to these lessons.

### Lesson 1: Most backend code is integration code

A lot of student projects focus on algorithms. Real backend work often focuses on connecting systems reliably.

This gateway spends much of its complexity on:

- cloud services
- config
- retries
- validation
- persistence
- monitoring
- admin workflows

### Lesson 2: Good architecture is separation of concerns

This codebase separates:

- infrastructure definition
- request handlers
- validation
- routing logic
- persistence helpers
- guardrails
- caching
- frontend services

That separation is what keeps the code from becoming impossible to change.

### Lesson 3: Runtime config is powerful

Hardcoding behavior means every change needs a deployment.

This project stores a JSON config in S3 and lets the admin UI update it. That is operationally flexible.

### Lesson 4: Observability is part of the product

Logs, routing traces, cost calculations, and the admin UI are not optional extras. They are part of how you operate the system safely.

### Lesson 5: Reliability features cost code

Retries, fallbacks, cache layers, and guardrails all add code. Production systems are often bigger than demo systems because they are handling failure, not just the happy path.

## 10. What I Would Test in This Project

The current repository has only an example commented-out CDK test, which means the testing story is far from complete.

If you were improving this project, I would test at several levels.

### Unit tests

Test pure logic without real AWS calls.

Examples:

- request schema validation
- `isValidModelForProvider`
- routing condition evaluation
- weighted provider selection
- fallback trigger logic
- cost calculation
- retry/backoff behavior

### Integration tests

Test how multiple pieces work together.

Examples:

- router with mocked DynamoDB, S3 config, and provider call
- config load fallback when S3 is unavailable
- cache hit versus miss behavior
- guardrail pass versus block behavior

### Contract/API tests

Examples:

- `POST /route` valid request
- `POST /route` invalid body
- `GET /logs` with pagination
- `POST /guardrails` and `DELETE /guardrails/{id}`
- `GET /config?method=get` and `GET /config?method=put`

### Frontend tests

Examples:

- log table renders data
- pagination works
- config modal fetches and submits JSON
- guardrails list refreshes after add/delete

### Performance and operational tests

Examples:

- burst traffic through `/route`
- repeated cacheable prompts to confirm latency drop
- failure injection for provider outages
- long-running log migration with realistic log volume

## 11. Specific Things I Would Review Before Calling This Truly Production Ready

This section is intentionally honest. The project is serious enough to teach from, but I would still review these items carefully.

### Visible review points from the code

- `callLLM.ts` hardcodes `SECRET_NAME = 'llm-provider-api-keys'` instead of reading the environment variable. That reduces flexibility.
- `router.ts` extracts `userId` but does not pass it into `routeRequest`, which means user-scoped caching and routing metadata may not behave as intended.
- `getConfig.ts` has config caching intentionally disabled by a commented-out early return, which is useful for testing but increases runtime S3 reads.
- `checkGuardrails.ts` appears to push chunks twice in `chunkTextBySentences`, which can increase embedding calls and cost.
- there is essentially no meaningful automated test suite yet
- several resources are configured very openly, which is convenient for demo speed but deserves stricter production security review

Do not read that as "the project is bad". Read it as an example of the difference between "works" and "operationally hardened".

## 12. If You Wanted to Build a Similar Node.js App Yourself

The minimum concepts you should understand are:

1. JavaScript fundamentals
2. asynchronous programming with `Promise`, `async`, and `await`
3. TypeScript types, interfaces, unions, and narrowing
4. package management with npm
5. request validation
6. environment variables and secrets
7. HTTP clients and API design
8. databases and cache layers
9. testing strategy
10. deployment automation

If you skip those basics and jump straight into cloud code, the project will feel like magic. It is not magic. It is just many small concepts layered together.

## 13. Recommended Reading and Learning Links

I recommend reading in this order.

### Node.js and TypeScript fundamentals

- Node.js official learning: https://nodejs.org/en/learn
- Node.js docs: https://nodejs.org/api/
- npm docs: https://docs.npmjs.com/
- TypeScript handbook: https://www.typescriptlang.org/docs/
- TSConfig reference: https://www.typescriptlang.org/tsconfig/

### Backend API and validation

- MDN HTTP overview: https://developer.mozilla.org/en-US/docs/Web/HTTP
- Zod docs: https://zod.dev/
- Axios docs: https://axios-http.com/docs/intro

### Testing

- Jest getting started: https://jestjs.io/docs/getting-started
- Testing JavaScript applications from Node.js Learn: https://nodejs.org/en/learn/test-runner/introduction-to-the-test-runner

### AWS concepts used in this repo

- AWS CDK guide: https://docs.aws.amazon.com/cdk/v2/guide/home.html
- AWS Lambda docs: https://docs.aws.amazon.com/lambda/latest/dg/welcome.html
- API Gateway docs: https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html
- DynamoDB docs: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html
- S3 docs: https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html
- Athena docs: https://docs.aws.amazon.com/athena/latest/ug/what-is.html

### Frontend tooling used in this repo

- React docs: https://react.dev/learn
- Vite guide: https://vite.dev/guide/
- ESLint docs: https://eslint.org/docs/latest/

### High-quality books

- Node.js Design Patterns by Mario Casciaro and Luciano Mammino
- Designing Data-Intensive Applications by Martin Kleppmann
- Accelerate by Nicole Forsgren, Jez Humble, and Gene Kim

## 14. Final Mental Model to Keep in Your Head

The simplest correct summary of this project is:

"This is a TypeScript Node.js AI gateway deployed with AWS CDK. It receives prompts, validates them, loads config, optionally uses cache, routes to an LLM, applies guardrails, persists conversation and logs, archives older logs for analytics, and exposes a small admin UI to operate the system."

If you can explain that sentence and then walk through the request lifecycle step by step, you already understand the project at a solid beginner-to-intermediate level.

The next step after reading this file is to open the code and trace one path yourself:

`POST /route` -> `router.ts` -> `validateRequest.ts` -> `routeRequest.ts` -> `callLLM.ts` -> `logger.ts`

That one path will teach you more than passively reading files in random order.
