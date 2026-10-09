# Solution architecture and technology stack

This page describes the implemented hackathon solution, the cloud resources that are currently deployed, and the boundary between working components and planned infrastructure. It is written for engineers who are new to card disputes and banking.

## Solution at a glance

The project has web and telephone interfaces over one issuer-side dispute domain:

- **Factored Bank web application and Izzy chat:** customers can sign in to a synthetic profile, view cards and transactions, inspect complaints, edit a profile, use the Shady Business purchase simulator and open a streaming dispute chat from the Izzy tab or a transaction.
- **Izzy telephone agent:** a registered phone loads the saved language/accent while an unknown phone confirms an inferred language; the caller then chooses registered-phone lookup or Factored ID, describes a card transaction, confirms a ranked result, confirms unauthorized or duplicate processing, and receives a synthetic complaint reference and Visa condition code. Unauthorized use can block the linked synthetic card; defined cases can transfer through SIP REFER to a fixed human destination.

The language model interprets speech and proposes structured tool calls. The backend remains authoritative for identity, customer scope, transaction access, ranking, Visa mapping, card state, complaint persistence and handoff destination.

```mermaid
flowchart LR
    Caller[Mobile caller] -->|telephone call| Twilio[Twilio SIP trunk]
    Twilio -->|TLS/SRTP SIP media| Realtime[OpenAI Realtime API]
    Realtime -->|signed incoming-call webhook| VoiceURL[AWS Lambda Function URL]
    VoiceURL --> VoiceWorker[Voice Lambda worker]
    VoiceWorker <-->|private sideband WebSocket| Realtime
    VoiceWorker --> Jev[Jev typed decisions]
    VoiceWorker --> Domain[Server-owned dispute workflow]

    Browser[Browser customer] --> Pages[GitHub Pages wake screen]
    Pages --> Wake[Judge wake Lambda]
    Wake -->|start on demand| Egress[Outbound EC2]
    Wake -->|ready| WebURL[Web Lambda Function URL]
    WebURL --> FastAPI[FastAPI API and static frontend]
    Schedule[EventBridge every 5 minutes] -->|idle check| Wake
    FastAPI --> Domain

    Domain --> Repositories[Repository contracts]
    Repositories --> Postgres[(Shared PostgreSQL)]
    Lakehouse[(MotherDuck lakehouse.silver)] -->|read-only seed and mapping| Postgres

    VoiceWorker --> CW[CloudWatch JSON logs]
    VoiceWorker --> LS[LangSmith traces]
    FastAPI --> CW
    GH[GitHub Actions via OIDC] -->|build and deploy| AWS[AWS CloudFormation, ECR and Lambda]
```

## Responsibility boundaries

| Layer | Responsibilities | Must not decide |
|---|---|---|
| Channel | Browser UI or telephone audio, language interaction and user input | Customer identity, transaction ownership or dispute eligibility |
| AI interpretation | Speech recognition/generation, bounded classification, question generation and structured extraction | Direct database access, card blocking, complaint creation or transfer destination |
| Domain services | State machine, confidence gates, transaction retrieval/ranking, Visa mapping and action preconditions | Facts that were not confirmed by customer or authoritative data |
| Repository layer | Customer-scoped reads and validated writes | Business meaning or conversational policy |
| Infrastructure | Runtime, secrets, logs, deployment and network endpoints | Banking decisions |
| Human handoff | Receive preserved context when automation abstains or exhausts attempts | The prototype does not provide a full contact-center desktop or agent whisper |

## Main runtime flows

### Telephone dispute flow

1. Twilio sends the call to the OpenAI project SIP URI.
2. OpenAI sends a signed `realtime.call.incoming` webhook to the voice Lambda Function URL.
3. The short ingress invocation validates the signature and invokes the same Lambda asynchronously as a call worker.
4. The worker accepts the Realtime call and opens a private sideband WebSocket. Audio stays between the SIP provider and OpenAI; AWS controls state and tools, not the media path.
5. A known phone uses the saved profile locale; an unknown phone confirms the country-code language hint. The caller then chooses automatic registered-phone lookup or keypad entry of the six-digit Factored ID. This is a synthetic demo mechanism, not secure banking authentication.
6. Izzy gathers transaction clues. Trusted code retrieves only the authenticated customer's transactions, reranks them and presents the top result for explicit confirmation.
7. Jev handles high-confidence bounded choices; ambiguous or open-ended turns fall back to OpenAI Realtime.
8. Deterministic code validates unauthorized-card or duplicate-processing evidence and maps it to Visa 10.3, 10.4 or 12.6.1.
9. The backend may block the synthetic card, file the synthetic complaint, persist interaction/transcript/CSAT data, or request a fixed SIP transfer.

### Web and Shady Business flow

1. FastAPI serves both the REST API and the static browser application.
2. Cookie-based synthetic sessions scope all customer reads and writes.
3. The customer views cards, transaction metadata and complaints through API services and repository contracts.
4. Shady Business validates the selected card and authoritative catalog price, then writes a normal purchase and one training anomaly: a duplicate charge or an unrelated high-value foreign transaction.
5. The resulting transaction is visible in Factored Bank and can later enter the dispute journey.

### Transaction retrieval: structured RAG without a vector database

The call agent uses a small retrieval-and-reranking pipeline rather than embeddings:

1. **Retrieve:** parameterized SQL reads recent transactions for the trusted `customer_id`.
2. **Rerank:** deterministic code scores merchant similarity, approximate amount, date, location, currency, channel and transaction type.
3. **Top-1:** only one candidate is spoken during a telephone call.
4. **Refine:** new or corrected details repeat retrieval and reranking; rejected candidates remain excluded.

There is no vector database, embedding model or unconstrained model-generated SQL in this path.

## Cloud infrastructure

The AWS region is **South America (São Paulo), `sa-east-1`**. CloudFormation is the source of truth for infrastructure.

| Component | Purpose | Cost/control choice |
|---|---|---|
| Web, voice, bootstrap and judge-wake Lambdas | Separate browser requests, long voice workers, privileged database setup and public environment activation | On demand; no continuously running application compute |
| Web Lambda lazy runtime and 1,024 MB memory | Serve HTML/static assets without waiting for PostgreSQL, LangGraph or OpenAI; give initialization more CPU | Dependencies initialize only for their API path |
| GitHub Pages wake screen | Explain that the environment is starting, poll readiness and redirect the judge | Static, multilingual and free to host at project scale |
| Judge wake Lambda | Start egress, warm the web/data runtime and report readiness | Outside the VPC so it can run while private egress sleeps |
| EventBridge idle controller | Check web and voice activity every five minutes and stop egress after 30 idle minutes | Fails safe by keeping egress running if metrics cannot be read |
| Voice Lambda SnapStart and `live` alias | Restore the SIP webhook and worker from an optimized Python 3.12 snapshot | About USD 2.57/month for a 512 MB snapshot in São Paulo, based on the [AWS Lambda public price list](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSLambda/current/index.json); no provisioned concurrency |
| Lambda Function URLs | Public web endpoint and signed OpenAI webhook endpoint | Avoids API Gateway and load-balancer infrastructure for the demo |
| Amazon ECR | Stores the immutable Python Lambda container image | Scan on push; retain only the three newest tagged images |
| AWS Secrets Manager | Stores server-side OpenAI, webhook, Jev and LangSmith credentials | Retrieved by the authorized Lambda role, never sent to the browser |
| CloudWatch Logs | JSON platform/application logs for web and SIP workers | Current deployed retention is three days |
| Aurora PostgreSQL Serverless v2 | Shared operational state for web, chat and voice | Private, encrypted, 0–1 ACU and auto-pauses after five idle minutes |
| Database bootstrap Lambda | Runs migrations, grants and synthetic seed after deployment | Owner credential is isolated from runtime Lambdas; advisory lock makes retries safe |
| `t4g.micro` egress instance | Outbound access from private Lambdas to OpenAI, MotherDuck and AWS APIs | Starts for judges/deployments and stops while idle; no inbound rule |
| IAM roles and policies | Separate Lambda runtime, GitHub deploy and colleague database/log permissions | Least privilege and named-resource scope |
| GitHub Actions OIDC | Obtains short-lived AWS deployment credentials | No long-lived AWS key in GitHub Actions |
| Docker/BuildKit | Produces one reproducible Linux `x86_64` Lambda image | Same image, different Lambda commands for web and voice |
| CloudFormation | Creates ECR/secrets bootstrap and application runtime stacks | Repeatable deployment and reviewable changes |

The cost-conscious stack deliberately does not create ECS/Fargate, App Runner, API Gateway, an Application Load Balancer, a managed NAT Gateway, Route 53 or ACM. Web, voice, database and outbound compute are now on demand; only storage, secrets, the public IPv4 allocation and the voice SnapStart cache remain as material sleeping-state AWS costs.

The current sleeping AWS baseline is approximately **USD 10–11/month** before active EC2/Aurora time and request traffic. A quiet judges-only demo is expected to cost roughly **USD 15–25/month before AI and telephone usage**. See [Infrastructure costs](Infrastructure-Costs) for the resource-level calculation, per-call estimate, volume scenarios and measurement limitations.

### Verified deployment state — 8 October 2026

| Capability | State |
|---|---|
| Web Lambda, voice Lambda, Function URLs, ECR, secret and CloudWatch groups | Deployed |
| Judge wake Lambda, GitHub Pages startup screen and activity-based egress shutdown | **Deployed and end-to-end tested** |
| Voice published version, stable `live` alias and SnapStart optimization | **Deployed and verified `On`** |
| LangSmith runtime project configuration | Deployed for the voice worker |
| Private Aurora PostgreSQL stack `dispute-factored-database` | **Deployed and connected to web, chat and voice** |
| Database bootstrap Lambda | **Deployed; migrations, grants, Izzy and lakehouse seed verified** |
| Synthetic operational sample | 100 customers, 159 cards, 1,925 transactions and 56 complaints at verification time |
| Izzy service-agent record | **Verified as `AGENT-IZZY`** |
| DuckDB | Optional local analytics only; not part of the deployed request path |

PostgreSQL is now the deployed operational store for the web application, Izzy web chat and Izzy voice workflow. MotherDuck remains the read-only source for the initial synthetic sample. New Shady Business purchases, complaints, interactions, transcripts and ratings are written to PostgreSQL and are immediately available to the other channels. The database is private; runtime Lambdas use the restricted `factored_app` role, while the dedicated bootstrap Lambda alone can access the owner credential.

The stack does not use provisioned concurrency or an always-on application container. Judges deliberately see a startup page while egress and Aurora resume; Lambda may still recycle or scale environments. SnapStart reduces voice runtime initialization but does not remove SIP routing, OpenAI call acceptance, Secrets Manager, database or first-model-response latency. Use the event timestamps and percentile metrics in [Application logs and traces](Application-Logs-and-Traces) to distinguish those stages.

## Backend technologies

| Technology | Use in the solution |
|---|---|
| Python 3.11+ / Python 3.12 Lambda image | Application language and AWS runtime |
| FastAPI | REST routes, dependency injection, health endpoint and static page routing |
| Mangum | Adapts FastAPI/ASGI to AWS Lambda events |
| Uvicorn | Local ASGI development server |
| Pydantic and pydantic-settings | API/domain validation, typed model contracts, structured AI schemas and environment configuration |
| PostgreSQL 16 | Shared operational store for customers, sessions, cards, transactions, complaints and call-center telemetry |
| psycopg 3 and psycopg-pool | Parameterized SQL, transactions and pooled connections; no application ORM |
| Alembic | Versioned PostgreSQL schema migrations |
| Repository interfaces | Replaceable persistence boundary used by web and voice services |
| Service layer | Authentication, localization, product/card actions, complaints, transaction views, store checkout and call telemetry |
| OpenAI Python SDK, WebSockets and HTTPX | Realtime call control, sideband transport and external API clients |
| SQLite adapter | Isolated transaction-search tests and fixtures, not the production/demo operational store |
| `uv` | Dependency locking, virtual environments, scripts and reproducible CI installation |

The backend follows a layered design: API routes → services/domain workflow → repository contracts → PostgreSQL. Consequential writes remain in services and repositories rather than model prompts or browser code.

## Frontend technologies

The browser experience intentionally uses a small, framework-free stack:

- semantic HTML pages served by FastAPI;
- custom CSS design tokens, shared components and responsive page styles;
- vanilla JavaScript ES modules;
- the Fetch API through one error-normalizing API client;
- cookie-based same-origin sessions;
- JSON locale catalogs for English, Brazilian Portuguese and Spanish;
- `Intl.NumberFormat` and `Intl.DateTimeFormat` for locale-aware values;
- `MutationObserver`-based translation for dynamic content;
- browser-side cart interaction, guided onboarding overlays and responsive bottom navigation;
- separate Factored Bank and Shady Business themes and favicons.

There is no React, Vue, Angular, Tailwind, Node package manager or frontend build step. The same Lambda image serves static assets and the API, which keeps the hackathon deployment simple but limits independent frontend scaling and caching.

## Observability layers

| Layer | What it shows | Correlation |
|---|---|---|
| CloudWatch Lambda platform logs | Invocation start/end/report, duration, memory and runtime failures | Request/log stream and timestamp |
| Structured application telemetry | Webhook, worker, Realtime, language, authentication, transaction search, classification, complaint, card block and handoff events | `call_id`, event name and timestamp |
| Demo transcript telemetry | Completed customer and Izzy utterances | `call_id`, speaker, item/response ID |
| LangSmith | Nested agent/model/tool spans, inputs, outputs and latency | Project `dispute-factored`, workflow/group metadata |
| PostgreSQL interaction records | Service agent, interaction state, transcript, duration, escalation, resolution and CSAT | Customer, interaction and deterministic call-derived IDs |
| Twilio call logs | PSTN/SIP status, duration, routing and provider errors | Call SID and timestamp |
| OpenAI project activity | Realtime/API project usage and service-level activity | Project and approximate time |
| GitHub Actions | Tests, lint, security scans, build, deploy and smoke tests | Commit, PR and workflow run |
| Health/smoke tests | `/health`, login page and rejected unsigned webhook | Deployment revision |
| Performance regression tests | Fresh import budget, public-shell dependency isolation, local warm p95 and deployed HTTP p50/p95/max | Test run and deployment revision |

See [Application logs and traces](Application-Logs-and-Traces) for commands and access boundaries.

Current limitations: the demo has no alerting policy, SLO dashboard, OpenTelemetry collector, cross-service trace ID propagated through Twilio/OpenAI/AWS, or production transcript redaction. Full transcript logging is enabled only because the data and calls are synthetic.

## Tools used for AI engineering

| Tool/pattern | Implemented use |
|---|---|
| OpenAI Realtime API | Live speech recognition, contextual conversation, audio generation and schema-constrained tool calls |
| `gpt-realtime-2.1` and Cedar voice | Deployed real-time conversation model and male voice configuration |
| `gpt-transcribe` | Completed customer-turn transcription with regional context |
| TypeSafe Jev | Bounded probabilistic decisions for abuse, human request, language, authentication choice, transaction confirmation, fraud/duplicate class, environment and CSAT |
| LangGraph | Explicit state graph for the text/CLI authentication agent |
| LangChain OpenAI | Pydantic/JSON-schema structured output for multilingual text turns and scoped questions |
| Pydantic schemas | Closed labels, typed tool parameters and validation at model boundaries |
| Deterministic tools and policies | Customer lookup, transaction access, ranking, Visa mapping, writes and handoff remain server-owned |
| LangSmith | Trace inspection plus versioned evaluation datasets and experiments |
| Local evaluation harness | Intent, language, abuse, name extraction, answer presence, latency and complete-example metrics |
| Pytest/model doubles | Regression coverage without consuming model credits in the normal CI suite |

The hybrid rule is deliberate: use AI for language and ambiguity; use code and authoritative data for access, policy, state changes and auditability. Low confidence abstains or falls back instead of silently taking a consequential action.

## Tools used for data engineering

```mermaid
flowchart LR
    Synthetic[Synthetic hackathon tables] --> Silver[MotherDuck lakehouse.silver]
    Silver -->|read-only PostgreSQL endpoint| Seed[Python seed pipeline]
    Seed --> Map[Pydantic mapping and validation]
    Map -->|chunked, idempotent inserts| Operational[(PostgreSQL 16)]
    Operational --> Web[Factored Bank and Shady Business]
    Operational --> Voice[Izzy call workflow]
    Operational --> Telemetry[Interactions, transcripts and CSAT]
    Silver -. optional analytics .-> Duck[DuckDB / pandas]
```

| Tool/pattern | Implemented use |
|---|---|
| MotherDuck | Read-only access to the synthetic `lakehouse.silver` source through its PostgreSQL endpoint |
| Python seed pipeline | Stable customer sampling, chunked extraction, transformation and loading into PostgreSQL |
| Pydantic mapping models | Schema normalization and rejection counts for malformed rows |
| Privacy-preserving SQL | Selects only needed columns and masks card numbers before they leave the lakehouse query |
| PostgreSQL 16 | Operational relational store shared by web and voice |
| psycopg | Source/target connectivity, bound parameters and transactional batch inserts |
| Alembic | Repeatable schema evolution, including call-center telemetry tables |
| Docker Compose | Reproducible local PostgreSQL environment and persistent local volume |
| DuckDB | Optional local analytical engine and portable artifact target; not a deployed runtime service |
| pandas, Matplotlib, Seaborn and WordCloud | Optional notebook/analytics dependency group for exploration and charts; not in the runtime image |
| Repository contracts and test fakes | Deterministic tests across persistence implementations without shipping in-memory production data |

The seed is idempotent (`ON CONFLICT DO NOTHING`), supports dry runs, refuses remote writes unless explicitly allowed, clears duplicate phone conflicts, preserves UTC and warns when the demo has too few transactions. New Shady Business purchases and call-created complaints write only to PostgreSQL; there is no reverse synchronization into MotherDuck yet.

Not present: dbt, Airflow, Kafka, Spark, a feature store, a vector database or a production CDC pipeline. These should not be claimed as part of the solution.

## Engineering quality and delivery

- **Testing:** Pytest, unittest-compatible tests, integration gates, synthetic fixtures, full Izzy chat/workflow tests and explicit performance budgets.
- **Code quality:** Ruff formatting/linting, Coverage.py, Radon and optional SonarQube Cloud.
- **Security:** Semgrep SAST, optional Gitleaks history scan, least-privilege IAM and signed webhook validation.
- **Delivery:** GitFlow-style branches and pull requests; GitHub Actions validates PRs and deploys merged `main` revisions/releases/manual `main` runs.
- **Packaging:** `uv.lock`, multi-stage Docker build and immutable ECR tags.
- **Smoke checks:** web health/login/static latency, post-deploy runtime warm-up and rejection of unsigned OpenAI webhooks after deployment.

## Performance baseline and verification

Before the lazy-runtime change, CloudWatch showed web cold invocations around **19–20.5 seconds**, despite warm external requests completing in roughly **0.10–0.15 seconds**. A fresh local application import measured about **5.16 seconds**. Deferring PostgreSQL, LangGraph and OpenAI initialization until their routes need them reduced that import to approximately **1.02–1.07 seconds**—about an 80% reduction—and keeps the login/static path independent of those systems.

After the 4 October 2026 deployment, a 20-request external run measured p95 of **132 ms** for `/health`, **124 ms** for `/login` and **106 ms** for the global CSS asset. The web Lambda remains at 1,024 MB. On 8 October, the periodic web target was replaced by the judge-wake idle controller so those warm figures remain a useful post-start baseline without imposing continuous database/egress cost.

Run focused local regression coverage:

```bash
uv run pytest tests/performance tests/webapp/test_app_startup.py \
  tests/webapp/test_izzy_chat.py tests/webapp/test_web_aws_lambda.py -q
```

Run the dependency-free deployed smoke benchmark:

```bash
uv run python scripts/performance_smoke.py \
  https://YOUR-WEB-FUNCTION-URL --runs 10 --max-p95-ms 1000
```

These thresholds are regression budgets, not an SLA. Monitor public-shell latency, first data request and first chat turn independently; collapsing them into one average hides exactly the cold dependency that needs attention.

## Key constraints

- All banking data and identity mechanisms are synthetic and insecure by production standards.
- Only unauthorized-card and duplicate-processing scenarios currently reach Visa codes.
- Visa, merchant, acquirer and core-banking integrations are mocked.
- The system creates a synthetic issuer complaint, not a Visa chargeback or refund.
- The `/agent` browser chat and telephone agent share the same domain and PostgreSQL data, but only the telephone channel currently supports live SIP human transfer.
- PostgreSQL is deployed and shared across channels; DuckDB remains optional and outside the application request path.

Related pages: [Operational database and bootstrap](Operational-Database-and-Bootstrap) · [System data and controls](System-Data-and-Controls) · [Functional and non-functional requirements](Functional-and-Nonfunctional-Requirements) · [Visa classification](Visa-Classification-and-Codes) · [Metrics and prototype](Metrics-and-Prototype) · [Application logs](Application-Logs-and-Traces)
