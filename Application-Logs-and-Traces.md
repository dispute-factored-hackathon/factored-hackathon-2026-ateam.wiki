# Application logs and traces

The deployed demo writes its operational logs to two CloudWatch log groups in `sa-east-1`:

- `/aws/lambda/dispute-factored-demo-sip` — voice agent, SIP/OpenAI webhook, Realtime events, transcripts, authentication, transaction search, Visa classification, complaints, card blocking, and human handoff;
- `/aws/lambda/dispute-factored-demo-web` — web application Lambda runtime and errors.

The restricted colleague credential can read and query only these two groups. It cannot change or delete logs, invoke Lambda functions, read application secrets, or inspect unrelated log groups.

Quick commands:

```bash
export AWS_PROFILE=dispute-factored-colleague
export AWS_REGION=sa-east-1

aws logs tail /aws/lambda/dispute-factored-demo-sip \
  --since 30m --format short

aws logs tail /aws/lambda/dispute-factored-demo-web \
  --since 30m --format short
```

Use `--follow` to observe a live reproduction and filter telephone events by `call_id`. The current retention period is three days. Complete synthetic call transcripts are logged for this demo and must still be treated as sensitive.

To compare ordinary Lambda initialization with SnapStart restoration, run this CloudWatch Logs Insights query against the SIP log group:

```text
fields @timestamp, @type, @duration, @initDuration, @restoreDuration, @billedDuration, @memorySize
| filter @type = "REPORT"
| sort @timestamp desc
| limit 100
```

Compare the platform duration with `webhook.handler.started`, `sip.accept.completed`, `realtime.sideband.connected` and the first-response events. This separates Lambda restoration from SIP, OpenAI, application initialization and model latency.

The complete colleague-facing guide, including CloudFormation events, GitHub Actions, Twilio, LangSmith, OpenAI, local logs, filters, and an investigation checklist, is maintained in [`APPLICATION_LOGS.md`](https://github.com/dispute-factored-hackathon/dispute-factored-hackathon/blob/dev/APPLICATION_LOGS.md).
