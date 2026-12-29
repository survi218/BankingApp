# Delivery and operations

**Planned** · [Live checklist #7](https://github.com/survi218/BankingApp/issues/7) · [Release ledger](RELEASES.md#deployment-ledger) · [Roadmap](ROADMAP.md)

Use the numbered checks in issue #7 for status. Each capability gets a focused PR and evidence. Introduce basic CI, authentication, migration checks and telemetry with the first working slice. The three product releases below demonstrate the complete delivery process. Record candidate builds and test runs separately from deployments.

```mermaid
flowchart TD
    PR["API or web PR"] --> CI["Tests, quality and scans"]
    CI --> Build["Trusted build and immutable artifacts"]
    Build --> Stage["Staging and smoke tests"]
    Stage --> Gate{"Approved and healthy?"}
    Gate -->|Yes| Roll["Blue-green or canary rollout"]
    Gate -->|No| Hold["Hold release"]
    Roll --> Watch{"Metrics and balances healthy?"}
    Watch -->|Yes| Log["Record verified release"]
    Watch -->|No| Back["Restore previous release and reconcile"]
```

## v0.12.0 · Build and supply chain

| ID | Capability | Scope | Acceptance evidence |
| --- | --- | --- | --- |
| O01 | GitHub Actions | API + web | Run builds, tests and OpenAPI checks on PRs. Pass Playwright against a pinned API/web pair. Demonstrate a failing check stops promotion. |
| O02 | SonarQube Cloud (SonarCloud) | API + web | Publish analysis for both projects and show a failed new-code quality gate holding a PR. Record the agreed thresholds. |
| O03 | Dependabot | API + web | Configure Maven, npm, Docker and Actions updates where applicable. Link a reviewed dependency PR and passing compatibility tests. |
| O04 | Trivy | API + web | Scan built images and infrastructure definitions. Block unresolved critical findings unless an approved exception has an owner and expiry. |
| O05 | Amazon ECR | API + web | Publish scanned container images from trusted builds. Record immutable digests, commit and build provenance. Pin the separate static web bundle by checksum. |

## v0.13.0 · AWS staging and controlled rollout

| ID | Capability | Scope | Acceptance evidence |
| --- | --- | --- | --- |
| O06 | Terraform | Platform | Review a staging plan for networking, ALB, ECS, RDS, S3 and CloudFront. Verify a repeat plan has no unexpected changes and rehearse cleanup. |
| O07 | ECS on Fargate | API | Deploy the API by digest behind an ALB. Verify readiness, least-privilege task roles and secret retrieval. Serve the versioned web bundle through S3 and CloudFront. |
| O08 | Flyway | API | Run migrations once per environment. Test a clean install and an upgrade from the previous schema with both app versions. Verify restore and balance reconciliation. |
| O09 | AWS AppConfig | API + web | Roll out a disabled-by-default feature to a test cohort. Verify the kill switch and safe defaults on config failure. Keep authorization in the API. |
| O10 | Blue-green deployment | API | Use ECS deployment controls and separate ALB target groups. Smoke-test green before switching traffic. Rehearse switching back to blue. |
| O11 | Canary release | API | Route a small share to the candidate, measure errors and latency by revision and stop on an alarm. Show successful promotion and an aborted rollout in staging. |

## v0.14.0 · Observability and incident drills

| ID | Capability | Scope | Acceptance evidence |
| --- | --- | --- | --- |
| O12 | CloudWatch | Platform | Publish redacted structured logs and alarms for failed transfers, elevated latency and consumer lag. Verify a synthetic failure produces a usable alert. |
| O13 | OpenTelemetry | API + web | Trace a synthetic browser request through the API to MySQL. Verify correlation across boundaries without recording tokens, account details or raw query values. |
| O14 | Prometheus | API | Collect request rate, errors, duration and pool saturation. Check label cardinality and exclude customer identifiers. |
| O15 | Grafana | Platform | Save a versioned dashboard comparing revisions under identical synthetic load. Record p95 latency, error rate, sample count and test window. |
| O16 | Incident management | Platform | Run a simulated outage using the runbook below. Capture detection and recovery times, a sanitized timeline and follow-up issues with owners. |
| O17 | Immutable rollback | API + web | Restore the previous API digest, web bundle and compatible configuration without rebuilding. Verify schema compatibility, smoke tests, balances and duplicate counts. |

## Distributed systems and Kubernetes

[Issue #13](https://github.com/survi218/BankingApp/issues/13) extends the [deployment exercises](KUBERNETES.md) with an independent Kubernetes track. During replica replacement, capture readiness changes, retries, duplicate event counts and ledger reconciliation alongside the O12–O17 evidence. Keep the ECS rollout checks in #7.

## Promotion controls

- Keep untrusted PR checks separate from publishing. Use minimal GitHub permissions, reviewed action revisions and short-lived AWS credentials via OIDC restricted to the intended repository and environment. Require approval for privileged deployments. Never place secrets in Terraform outputs or public logs.
- Keep the previous compatible API and web pair available. Establish rollback and basic alarms before the first traffic shift in v0.13.0. The v0.14.0 drill verifies recovery across both repositories. Defer destructive schema changes until the rollback window closes.
- Before each canary, record the cohort, minimum sample size, observation window, thresholds and approver. Pause on insufficient data. A duplicate debit, balance discrepancy or unauthorized disclosure stops promotion immediately. No production rollout is authorized by this plan.

## Staging incident runbook

1. Seed synthetic accounts and record opening balances, release identifiers and dashboard links. Identify the incident lead and rollback operator.
2. In staging, simulate a dependency timeout. Record UTC detection time, alarm, trace ID, impacted revision and scope. Verify alerts without exposing private information.
3. Stop promotion. Disable the affected flag or shift traffic to the healthy revision. Pause affected writes if ledger integrity is uncertain. Preserve evidence and event offsets.
4. Restore the pinned artifacts and configuration. Check health, login, one transfer and an idempotent retry. Reconcile balances and event counts before resuming writes. Escalate unresolved mismatches for manual investigation.
5. Record recovery time, impact, contributing causes, corrective actions and owners. Link the sanitized incident report and deployment ledger entry in issue #7. Never label a simulation as a production incident.
