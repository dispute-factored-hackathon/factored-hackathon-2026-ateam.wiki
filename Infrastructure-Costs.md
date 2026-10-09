# Infrastructure costs

This page estimates the cost of the deployed Factored dispute demo. It is a planning model, not an invoice. Prices are in **US dollars**, exclude taxes and exchange-rate effects, and should be checked again before a production decision.

**Estimate date:** 8 October 2026
**AWS region:** South America (São Paulo), `sa-east-1`

## Executive view

| Cost layer | Expected cost | What drives it |
|---|---:|---|
| AWS sleeping baseline | **About USD 10–11/month** | Egress disk and public IPv4, six secrets, voice SnapStart cache and small ECR/log/storage balances |
| Judge session compute | **About USD 0.0134 per active EC2 hour**, plus Aurora time | Egress starts from GitHub Pages and stops after 30 minutes without web or voice activity; Aurora auto-pauses after five idle minutes |
| Twilio fixed | **USD 4.25/month** | One Brazilian local number |
| One 10-minute automated call | **About USD 0.47–0.67** in known variable charges | OpenAI Realtime audio/text, transcription, Twilio origination and Lambda worker time |
| Human transfer | **Add USD 0.10 per SIP REFER**, then approximately **USD 0.0623/minute** to a Brazilian mobile | Transfer attempt and outbound mobile leg |
| Web traffic and chat | Usually low for the hackathon | Lambda duration, Aurora active time and `gpt-4.1-mini` tokens |

For a quiet judges-only month, a practical budget is now **USD 15–25 before AI/telephone call volume**. At **100 successful calls of about 10 minutes**, a planning range is roughly **USD 65–100/month**, excluding Jev, LangSmith and MotherDuck plan charges. The range is deliberately conservative because Realtime text context grows across turns and callers do not speak for exactly the same proportion of each call.

## AWS fixed baseline

The estimate below is calculated from the deployed CloudFormation configuration and the AWS Price List API for São Paulo. A month is treated as 730 hours.

| Resource | Deployed configuration | Unit price used | Estimated monthly cost |
|---|---|---:|---:|
| EC2 egress instance | `t4g.micro`, stopped while idle | USD 0.0134/active hour | **USD 0 when fully idle**; about USD 0.40 for 30 active hours |
| EBS for egress instance | 8 GB `gp3` | USD 0.152/GB-month | **USD 1.22** |
| Public IPv4 | One Elastic IP | USD 0.005/hour | **USD 3.65** |
| Secrets Manager | Six project secrets, including the RDS-managed owner secret | USD 0.40/secret-month, plus API calls | **About USD 2.40** |
| Voice Lambda SnapStart cache | One active 512 MB published version | Current project estimate from the Lambda price list | **About USD 2.57** |
| ECR | At most three immutable images | USD 0.10/GB-month; actual image size varies | **About USD 0.10–0.50** |
| CloudWatch, S3 and EventBridge | Three-day logs, versioned DuckDB bucket and five-minute idle check | Usage based; often within low/free-tier volumes | **About USD 0–1** at demo scale |
| **Sleeping AWS subtotal** | Before active EC2/Aurora time and Lambda traffic | | **About USD 10–11/month** |

AWS publishes the public IPv4 rate on the [Amazon VPC pricing page](https://aws.amazon.com/vpc/pricing/), Secrets Manager pricing on the [Secrets Manager pricing page](https://aws.amazon.com/secrets-manager/pricing/), and ECR storage examples on the [ECR pricing page](https://aws.amazon.com/ecr/pricing/). The regional EC2, EBS, Aurora and Lambda values were checked through the [AWS Price List API](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/using-the-aws-price-list-query-api.html).

### On-demand judge environment

The private Lambdas need outbound access to OpenAI, Jev, LangSmith, MotherDuck and AWS APIs. The stack uses one small `t4g.micro` forwarding instance instead of a managed NAT Gateway, with no inbound application rule. It no longer runs continuously:

1. the public GitHub Pages address calls a small wake Lambda outside the private network;
2. that controller starts the egress instance and warms the web/data runtime;
3. the page shows a multilingual 30–90 second startup state and redirects when ready;
4. EventBridge checks web and voice activity every five minutes;
5. the controller stops egress after 30 minutes without either channel.

Judges should open the GitHub Pages address before testing the website or telephone agent. Lookup failures fail safe by leaving egress running, so an observability problem does not interrupt an active evaluation.

## Aurora PostgreSQL

Aurora Serverless v2 is configured for **0–1 ACU** and attempts to pause after five idle minutes. While it is paused, instance compute is not charged; storage and I/O still are. AWS notes that resuming normally takes around 15 seconds and can take longer after extended idle time. See [Aurora Serverless v2 auto-pause](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html).

Regional prices used:

- compute: **USD 0.25 per ACU-hour**;
- standard Aurora storage: **USD 0.19 per GB-month**;
- standard Aurora I/O: **USD 0.28 per million requests**.

| Monthly behavior | Example ACU use | Compute estimate |
|---|---:|---:|
| Very light demo | 1 active hour/day at average 0.5 ACU = 15 ACU-hours | **USD 3.75** |
| Team testing | 4 active hours/day at average 0.5 ACU = 60 ACU-hours | **USD 15.00** |
| Busy demonstration | 12 active hours/day at average 1 ACU = 360 ACU-hours | **USD 90.00** |
| Worst case at configured maximum | 1 ACU continuously = 730 ACU-hours | **USD 182.50** |

The former unconditional five-minute web warm-up was removed because it could repeatedly resume Aurora. The wake page now performs a deliberate warm-up only when a judge starts a session. Monitor `ServerlessV2Usage` to confirm that Aurora returns to zero after use.

## Cost per telephone call

The media path is Twilio → OpenAI Realtime. AWS controls tools and state through a 512 MB Lambda worker but does not proxy the audio.

### OpenAI

The deployed voice model is `gpt-realtime-2.1`. Current official rates are:

- audio input: **USD 32 per million tokens**;
- cached audio input: **USD 0.40 per million tokens**;
- audio output: **USD 64 per million tokens**;
- text input/output: **USD 4 / USD 24 per million tokens**;
- `gpt-transcribe`: **USD 0.0045 per audio minute**.

OpenAI documents approximately one input audio token per 100 ms and one output audio token per 50 ms. A 10-minute call with about four minutes of customer speech and four minutes of Izzy speech therefore has an audio-plus-transcription floor near **USD 0.40**. Text context, uncached instructions and variation in speaking time raise the planning estimate to roughly **USD 0.40–0.60 per call**. Later turns can cost more because conversation context grows. See [OpenAI API pricing](https://platform.openai.com/pricing) and [voice cost optimization](https://developers.openai.com/api/docs/guides/voice-latency-cost).

### Twilio

For a Brazilian Elastic SIP Trunk, the current public prices are:

- local number: **USD 4.25/month**;
- local SIP origination: **USD 0.006/minute**;
- Brazilian mobile termination: **from USD 0.0623/minute**;
- programmable SIP REFER: **USD 0.10 per transfer** where that rate applies.

A 10-minute inbound call therefore adds about **USD 0.06** before any human-transfer leg. See [Twilio SIP Trunking pricing for Brazil](https://www.twilio.com/en-us/sip-trunking/pricing/br) and [Twilio Voice pricing for Brazil](https://www.twilio.com/en-us/voice/pricing/br).

### AWS Lambda

The voice worker uses 512 MB for the duration of the call. At the first Lambda duration tier, a 10-minute worker consumes 300 GB-seconds, approximately **USD 0.005**, plus two negligible request charges. The web and bootstrap Lambdas are shorter lived. Lambda is therefore not the principal per-call cost in this architecture; OpenAI audio is.

### Per-call planning table

| Successful automated call | OpenAI estimate | Twilio inbound | Lambda | Known total |
|---|---:|---:|---:|---:|
| 5 minutes | USD 0.20–0.30 | USD 0.03 | ~USD 0.003 | **USD 0.23–0.34** |
| 10 minutes | USD 0.40–0.60 | USD 0.06 | ~USD 0.005 | **USD 0.47–0.67** |
| 12 minutes | USD 0.50–0.75 | USD 0.072 | ~USD 0.006 | **USD 0.58–0.83** |

These examples exclude Jev, LangSmith and MotherDuck subscription or overage charges because the repository does not encode their account plans. They also exclude taxes and the mobile minutes after a human transfer.

## Example monthly scenarios

| Scenario | AWS platform | Twilio number | Calls | Estimated total |
|---|---:|---:|---:|---:|
| Idle/occasional demo | USD 10–18 | USD 4.25 | 0–10 short calls: USD 0–3 | **About USD 14–25** |
| Hackathon testing | USD 20–35 | USD 4.25 | 100 × 10-minute calls: USD 47–67 | **About USD 71–106** |
| 1,000 calls/month | USD 50–120 depending on Aurora activity | USD 4.25 | 1,000 × 10-minute calls: USD 470–670 | **About USD 524–794** |

The table is a capacity-planning illustration, not a volume commitment. It does not include human-transfer minutes or vendor plans without public project-specific pricing.

## What is free or close to free

- IAM roles, policies and GitHub OIDC do not have a separate hourly charge.
- CloudFormation does not add a charge for the AWS resources used here.
- Lambda Function URLs avoid API Gateway and load-balancer fixed costs.
- EventBridge's low-volume idle checks and wake Lambda requests may remain inside account free-tier allowances.
- GitHub Pages hosts the static startup experience without AWS web-hosting compute.
- ECR-to-Lambda transfer in the same AWS region is free; image storage remains billable.

Free-tier credits are not included in the estimates because they expire and vary by account.

## Cost controls already implemented

- Aurora scales to zero and auto-pauses after five idle minutes.
- The outbound EC2 instance starts only for a judge session or deployment and stops after 30 minutes without web or voice activity.
- Application compute is Lambda on demand; there is no provisioned concurrency.
- The unconditional five-minute web warm-up was removed.
- The voice Lambda uses SnapStart rather than continuously billed provisioned concurrency.
- ECR retains only the three newest tagged images.
- CloudWatch application logs have short retention.
- The voice worker stops before Lambda's 15-minute limit.
- Transaction searches are customer-scoped and bounded.
- The architecture avoids API Gateway, ALB, ECS/Fargate and a managed NAT Gateway.

## Recommended controls

1. Add AWS Budgets alerts at **USD 25, USD 50 and USD 100**.
2. Activate the `Project=dispute-factored` cost-allocation tag. Cost Explorer currently cannot reliably isolate this project because not every resource exposes an activated billing tag.
3. Monitor Aurora `ServerlessV2Usage`, Lambda `Duration`, OpenAI token usage and Twilio call minutes weekly.
4. Create a per-call cost record from Realtime usage, transcription duration, Lambda billed duration and Twilio Call SID data.
5. Alert on unusually long calls, repeated failed calls and transfer loops.
6. Delete obsolete retained secrets, snapshots and S3 object versions after the hackathon.
7. Keep the GitHub Pages wake address as the public entrypoint; avoid sharing the raw Lambda URL as the normal judge route.

## Measurement boundary

The AWS account also contains resources unrelated to this project. Account-wide Cost Explorer totals must not be presented as the cost of Factored disputes. Until cost-allocation tags are activated and consistently applied, this page uses resource-level configuration and public unit prices. Actual invoices can differ because of free-tier credits, taxes, data transfer, maintenance wake-ups, retries and provider-plan discounts.

Related pages: [Solution architecture and technology stack](Solution-Architecture-and-Technology-Stack) · [Application logs and traces](Application-Logs-and-Traces) · [Call agent capabilities](Call-Agent-Capabilities)
