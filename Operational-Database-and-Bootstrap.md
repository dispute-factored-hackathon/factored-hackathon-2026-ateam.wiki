# Operational database and bootstrap

The deployed Factored demo uses one shared operational database for the web application, Izzy web chat and Izzy telephone agent. This page distinguishes the live application store from the read-only synthetic source and explains how the schema and seed are maintained.

## Runtime topology

```mermaid
flowchart LR
    MD[(MotherDuck lakehouse.silver)] -->|read-only seed| Bootstrap[Database bootstrap Lambda]
    Bootstrap -->|Alembic + idempotent seed| PG[(Private Aurora PostgreSQL)]
    Web[Web Lambda] -->|factored_app role| PG
    Voice[Voice Lambda] -->|factored_app role| PG
    PG --> Bank[Factored Bank]
    PG --> Chat[Izzy web chat]
    PG --> Call[Izzy telephone workflow]
```

The AWS database stack is `dispute-factored-database` in `sa-east-1`. It contains:

- a private encrypted Aurora PostgreSQL 16.8 cluster;
- one Serverless v2 instance limited to 0–1 ACU;
- automatic pause after five idle minutes;
- private subnets and a security group that accepts PostgreSQL only from the application Lambdas;
- an AWS-managed owner credential and a generated least-privilege `factored_app` credential in Secrets Manager;
- a retained MotherDuck runtime secret;
- a small `t4g.micro` outbound gateway because the private Lambdas need OpenAI, MotherDuck and AWS API access without the cost of a managed NAT Gateway.

The database is not publicly accessible. Runtime Lambdas use only `factored_app`; only the bootstrap Lambda can read the owner credential.

## Source of each kind of data

| Data | Source and behavior |
|---|---|
| Customers, cards, historical transactions and initial complaints | Read from the synthetic `lakehouse.silver` dataset in MotherDuck and loaded into PostgreSQL |
| New customer profiles and sessions | Written by the Factored Bank demo to PostgreSQL |
| Shady Business purchases and injected anomalies | Written to PostgreSQL and immediately visible in Factored Bank and Izzy |
| Dispute complaints | Written by the server-owned complaint service after customer confirmation |
| Service agents | Created by Alembic and guaranteed by the bootstrap service |
| Call/chat interactions, transcripts and surveys | Created and updated throughout each interaction |
| DuckDB | Optional local analytical engine; it is not a deployed application database |

There is currently no reverse synchronization from PostgreSQL to MotherDuck.

## Migration and seed sequence

For local development:

```bash
docker compose up -d db
uv run dispute-db-migrate
uv run dispute-db-seed-lakehouse
```

For AWS, `./infra/aws/deploy.sh application` invokes the dedicated database bootstrap Lambda after updating the application stack. The bootstrap:

1. acquires a PostgreSQL advisory lock so retried invocations cannot migrate concurrently;
2. runs every Alembic migration with the owner role;
3. refreshes the grants for the restricted `factored_app` role;
4. guarantees the canonical Izzy service-agent record;
5. imports a stable 100-customer synthetic sample from MotherDuck with idempotent inserts;
6. returns `status=ready` only when every step succeeds.

The application deployment fails rather than advertising success when bootstrap fails.

## Izzy as a service agent

Izzy is stored in `service_agents`, not represented only in prompt text:

| Field | Value |
|---|---|
| `agent_id` | `AGENT-IZZY` |
| `employee_code` | `IZZY-AI-001` |
| Name | Izzy Factored |
| `agent_type` | `Hybrid` |
| `experience_level` | `Specialist` |
| Languages | English, Portuguese, Spanish |
| Specialty | Card Disputes |
| Status / shift | Active / Always-on |

Migration `0002` creates the initial row. `seed_izzy_agent()` then provides a repair-safe guarantee during AWS bootstrap and telemetry initialization. If the row already exists it is returned unchanged, preserving `avg_csat` and `total_monthly_interactions`; if it is missing it is recreated.

Every call or web-chat interaction references `AGENT-IZZY`. The interaction service incrementally updates:

- `call_center_interactions` for channel, duration, resolution, follow-up and escalation state;
- `call_transcripts` as customer and agent turns arrive;
- `satisfaction_surveys` when the customer provides a 1–5 score;
- `service_agents.total_monthly_interactions` when an interaction is created;
- `service_agents.avg_csat` after a valid rating.

## Verified deployed state

On 4 October 2026, the AWS bootstrap completed successfully and returned:

```json
{
  "status": "ready",
  "service_agent_id": "AGENT-IZZY"
}
```

The seeded operational sample contained 100 customers, 159 cards, 1,925 transactions and 56 complaints. These are synthetic snapshot counts, not business KPIs; live demo purchases and disputes increase them.

## Boundaries

- The data, identity checks, card state and complaints are synthetic.
- PostgreSQL persistence is real within the demo, but no complaint is submitted to Visa/VROL and no real card or money is affected.
- MotherDuck is a source for the synthetic seed, not the authority for new application activity.
- DuckDB is useful for portable analysis but is not required by the deployed request path.
- The language model never receives database credentials or executable SQL authority. Repository services scope reads to the authenticated synthetic customer and perform parameterized writes.

Related pages: [Solution architecture and technology stack](Solution-Architecture-and-Technology-Stack) · [Izzy call-agent capabilities](Call-Agent-Capabilities) · [Application logs and traces](Application-Logs-and-Traces) · [System data and controls](System-Data-and-Controls)
