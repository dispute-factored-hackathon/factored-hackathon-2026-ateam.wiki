# Application logs and traces

The deployed demo writes its operational logs to four CloudWatch log groups in `sa-east-1`:

- `/aws/lambda/dispute-factored-demo-sip` — voice agent, SIP/OpenAI webhook, Realtime events, transcripts, authentication, transaction search, Visa classification, complaints, card blocking, and human handoff;
- `/aws/lambda/dispute-factored-demo-web` — web application Lambda runtime and errors;
- `/aws/lambda/dispute-factored-demo-database-bootstrap` — Alembic migration, application-role grants, Izzy service-agent verification and MotherDuck seed execution.
- `/aws/lambda/dispute-factored-demo-judge-wake` — judge startup requests, web/data readiness, activity checks and egress shutdown.

Operational access should be read-only and scoped to the groups needed for the investigation. It does not require permission to change or delete logs, invoke Lambda functions, read application secrets, or inspect unrelated log groups. The previously issued restricted colleague credential covers its named application groups; the new judge-wake group requires project AWS access until that policy is extended.

Quick commands:

```bash
export AWS_PROFILE=dispute-factored-colleague
export AWS_REGION=sa-east-1

aws logs tail /aws/lambda/dispute-factored-demo-sip \
  --since 30m --format short

aws logs tail /aws/lambda/dispute-factored-demo-web \
  --since 30m --format short

aws logs tail /aws/lambda/dispute-factored-demo-database-bootstrap \
  --since 30m --format short

aws logs tail /aws/lambda/dispute-factored-demo-judge-wake \
  --since 30m --format short
```

Use `--follow` to observe a live reproduction and filter telephone events by `call_id`. The current retention period is three days. Complete synthetic call transcripts are logged for this demo and must still be treated as sensitive.

To inspect the application-controlled portion of voice cold starts, run this CloudWatch Logs Insights query against the SIP log group:

```text
fields @timestamp, @message
| filter @message like /sip.gateway.initialized|webhook.gateway.ready|aws.secret.loaded/
| sort @timestamp desc
| limit 100
```

Compare `webhook.gateway.ready` with `webhook.handler.started`, `sip.accept.completed`, `realtime.sideband.connected` and the first-response events. The deployed function keeps Lambda system logs at `WARN` to reduce log volume, so platform `REPORT` records and `@restoreDuration` are normally suppressed. Temporarily enabling `INFO` is appropriate for a dedicated platform benchmark, but is not needed for routine monitoring.

## Judge startup and idle shutdown

The public GitHub Pages entrypoint invokes the judge-wake Lambda. A normal sequence is `starting` while EC2 resumes, `warming` while the web/data runtime initializes, and `ready` before redirect. EventBridge invokes the same controller every five minutes with `action=idle_check`; it stops egress after 30 minutes without web or voice Lambda invocations. A CloudWatch metric lookup failure deliberately keeps egress running.

Always open the GitHub Pages address before testing a telephone call after a long idle period. If startup stalls, compare the judge-wake log with EC2 state, web Lambda errors and Aurora resume behavior.

## Web latency and cold-start monitoring

The web Lambda uses lazy PostgreSQL/chat initialization and 1,024 MB memory. The judge wake controller and deploy script invoke `{"warmup": true}` before reporting readiness. The former unconditional five-minute warm-up was removed so Aurora and the egress instance can sleep.

Use CloudWatch Metrics for `AWS/Lambda`, function `dispute-factored-demo-web`, and graph:

- `Duration` at p50, p95 and p99 rather than only Average;
- `Errors` and `Throttles` as counts;
- `ConcurrentExecutions` when diagnosing traffic bursts.

Before the optimization, observed cold `Duration` p99 was around 19–20.5 seconds while repeated warm HTTP requests were around 0.10–0.15 seconds. Treat a return of that shape as a cold dependency or lost warm environment, not as normal page rendering.

The post-deployment 20-request check on 4 October 2026 measured p95 of 132 ms for `/health`, 124 ms for `/login` and 106 ms for `/static/css/global.css`. Use these as a warm baseline, not as an SLA or proof that every future Lambda invocation will avoid a cold start.

From the repository, measure the user-visible public shell:

```bash
uv run python scripts/performance_smoke.py \
  https://dss4vbay7fkct4nmk2chl2eioa0lkaog.lambda-url.sa-east-1.on.aws \
  --runs 10 --max-p95-ms 1000
```

The JSON output reports p50, p95 and maximum latency independently for `/health`, `/login` and `/static/css/global.css`. If only the first request is slow, investigate Lambda/database/chat initialization. If every request is slow, investigate network routing, errors, throttling or downstream waits. Chat latency must be measured separately because it intentionally includes database and model work.

For a successful database release, the bootstrap invocation returns `status=ready` and `service_agent_id=AGENT-IZZY`. Treat a missing result or a migration/seed exception as a failed deployment; runtime Lambdas must not attempt owner-level repair.

The repository README and [Operational database and bootstrap](Operational-Database-and-Bootstrap) page document the current deployment and data flow. CloudFormation events, GitHub Actions, Twilio, LangSmith and OpenAI provider consoles provide the remaining operational evidence.
