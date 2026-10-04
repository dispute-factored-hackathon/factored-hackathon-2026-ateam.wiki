# Application logs and traces

The deployed demo writes its operational logs to three CloudWatch log groups in `sa-east-1`:

- `/aws/lambda/dispute-factored-demo-sip` — voice agent, SIP/OpenAI webhook, Realtime events, transcripts, authentication, transaction search, Visa classification, complaints, card blocking, and human handoff;
- `/aws/lambda/dispute-factored-demo-web` — web application Lambda runtime and errors;
- `/aws/lambda/dispute-factored-demo-database-bootstrap` — Alembic migration, application-role grants, Izzy service-agent verification and MotherDuck seed execution.

Operational access should be read-only and scoped to these three groups. It does not require permission to change or delete logs, invoke Lambda functions, read application secrets, or inspect unrelated log groups.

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

For a successful database release, the bootstrap invocation returns `status=ready` and `service_agent_id=AGENT-IZZY`. Treat a missing result or a migration/seed exception as a failed deployment; runtime Lambdas must not attempt owner-level repair.

The repository README and [Operational database and bootstrap](Operational-Database-and-Bootstrap) page document the current deployment and data flow. CloudFormation events, GitHub Actions, Twilio, LangSmith and OpenAI provider consoles provide the remaining operational evidence.
