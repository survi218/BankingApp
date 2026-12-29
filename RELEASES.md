# BankingApp release plan

[Roadmap](ROADMAP.md) · [API releases](https://github.com/survi218/banking-app-api/releases) · [Web releases](https://github.com/survi218/banking-app-web/releases) · [Deployment ledger](#deployment-ledger)

**Next milestone** — [#3](https://github.com/survi218/BankingApp/issues/3), reproduce the original app and capture regression results. All versions below are targets. Publishing a GitHub Release and deploying to an environment are separate events.

## Feature train

Each issue can span several releases. Ship one independently testable feature at a time. The last version in each row is the issue milestone. Split further when needed and revise only unpublished targets. The original repository holds the plan and evidence. Application changes belong in the new repositories.

| Issue | Product target | Feature sequence | Scope |
| --- | --- | --- | --- |
| [#3](https://github.com/survi218/BankingApp/issues/3) | baseline-v0.1.0 | Reproducible legacy build, synthetic data and regression results | Reference only |
| [#5](https://github.com/survi218/BankingApp/issues/5) | v0.1.0–v0.3.0 | 0.1 account summaries · 0.2 internal transfers with retry protection · 0.3 transaction history and concurrency checks | API |
| [#4](https://github.com/survi218/BankingApp/issues/4) | v0.4.0–v0.5.0 | 0.4 OIDC sign-in and session controls · 0.5 step-up MFA and access tests | API |
| [#6](https://github.com/survi218/BankingApp/issues/6) | v0.6.0–v0.11.0 | 0.6 dashboard and history · 0.7 transfer review and receipts · 0.8 deposits and withdrawals · 0.9 recipients and payments · 0.10 registration, profile and appointments · 0.11 charts, themes and accessibility | Web + API as needed |
| [#7](https://github.com/survi218/BankingApp/issues/7) | v0.12.0–v0.14.0 | [0.12 CI, scans and ECR · 0.13 AWS, migrations and traffic shifting · 0.14 telemetry, incidents and rollback](OPERATIONS.md) | Delivery |
| [#9](https://github.com/survi218/BankingApp/issues/9) | v0.15.0–v0.19.0 | 0.15 Kafka outbox · 0.16 notifications and live updates · 0.17 statement downloads · 0.18 Redis · 0.19 resilience drills | API + web |
| [#8](https://github.com/survi218/BankingApp/issues/8) | v0.20.0–v0.22.0 | 0.20 read-only chat · 0.21 spending comparisons · 0.22 statement summaries | API + web |
| [#10](https://github.com/survi218/BankingApp/issues/10) | v0.23.0–v0.25.0 | 0.23 document ingestion · 0.24 cited policy answers · 0.25 MCP support agent and escalation | API + web |
| [#11](https://github.com/survi218/BankingApp/issues/11) | v0.26.0–v0.27.0 | 0.26 offline anomaly evaluation · 0.27 advisory review UI | API + web |
| [#12](https://github.com/survi218/BankingApp/issues/12) | v0.28.0–v0.31.0 | 0.28 shadow detection · 0.29 analyst queue · 0.30 customer reporting · 0.31 independent review and recovery | API + web |
| [#13](https://github.com/survi218/BankingApp/issues/13) | v0.32.0–v0.37.0 | [0.32 Compose · 0.33 local Kubernetes · 0.34 probes and configuration · 0.35 GitOps · 0.36 scaling and rollback · 0.37 EKS rehearsal](KUBERNETES.md) | API + web + platform |

[Fraud release gates and rollback](FRAUD.md#release-and-recovery) · #12 depends on identity, transactions, event delivery and #11 evaluation.

**Dependencies** — Establish PR checks, reproducible builds, minimal authentication and ownership checks with the first API slice. Use isolated environments and synthetic data until deployment controls are proven. #4 expands identity controls. #7 adds cloud delivery. Track #6 live updates and statement downloads through #9 before closing #6. Apply AI access controls and evaluation from the first assistant feature.

## Version rules

- Product versions identify a tested combination in the ledger. Each deployable repository maintains independent Git tags and GitHub Releases. Tag only changed components. The legacy baseline is a separate evidence snapshot, never an application deployment.
- Start each component at `v0.1.0`. Bump minor for a new compatible feature and reset patch. Bump patch for a compatible fix. Before 1.0, flag breaking changes explicitly, bump minor and supply migration steps. After 1.0, bump major for incompatible public changes. Keep API route versions separate.
- Example only — product `v0.6.0` could pair API `v0.5.0` with the first web build `v0.1.0`. A web-only fix becomes product `v0.6.1` and web `v0.1.1`. The API stays pinned. Documentation-only changes need no application bump.
- Use `-rc.1`, `-rc.2` for candidates. Never move a published tag. Serialize promotions and verify the latest released version before choosing the next one. For an urgent fix, branch from the deployed tag, run checks and bring the fix back to main.
- Reserve `v1.0.0` for an explicit stable release review covering compatibility, regression results, security review, restore drills, operating procedures and agreed service objectives. A version number alone does not establish readiness for real customer data.

## Promotion process

```mermaid
flowchart TD
    PR["Feature PR and version proposal"] --> CI["Review and required tests"]
    CI --> Build["Build once from merged commit"]
    Build --> Stage["Deploy pinned artifact to staging"]
    Stage --> Gate{"Acceptance checks and approval?"}
    Gate -->|No| Hold["Hold and fix"]
    Gate -->|Yes| Rollout["Promote the same artifact gradually"]
    Rollout --> Health{"Healthy and reconciled?"}
    Health -->|Yes| Record["Record release and evidence"]
    Health -->|No| Undo["Stop rollout and restore previous pair"]
```

1. Link the parent issue with `Refs survi218/BankingApp#5` for example. Use one PR per component per slice. Describe the user-visible change, bump, dependencies, feature flag and rollback. Avoid auto-closing the whole issue.
2. Require review and passing checks. Run unit, integration, contract, dependency and secret checks. Add Playwright for UI changes, ledger reconciliation for money movement and grounded-answer and access tests for AI. Test the old client against the new API before deploying the client.
3. Build once in GitHub Actions. Record commit, artifact digest, dependency inventory, schema revision and configuration version. Promote the same immutable artifact. Apply additive database migrations first and delay destructive cleanup until the rollback window closes.
4. Publish a prerelease for the tested candidate. Record the actual environment. Before cloud infrastructure exists, use local/test evidence only. For production require an approved staging run, named approver, previous known-good pair, monitoring window and error and latency limits agreed before rollout.
5. Start with a limited audience. Stop immediately on balance mismatch, duplicate debit or unauthorized access. On failure disable the flag, pause affected writes if needed, restore compatible artifacts and reconcile the ledger. Never blindly reverse financial data. Record the failure and recovery checks.
6. Publish final component release notes for the accepted build. Append an environment record below for every promotion or rollback. Close an issue only after all checks, linked releases, deployment or test evidence and the interview demo are complete. A production claim requires an actual verified production record.

## Deployment ledger

No deployments recorded yet. Append a row per event. Keep previous rows and use UTC. Link to release notes containing the full evidence below.

| UTC | Product | Issue | API tag | Web tag | Environment | Result | Evidence | Rollback target |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

## Release record template

Copy into GitHub Release notes or a baseline issue comment. Use synthetic examples and omit credentials and private data.

```text
Product version / issue / user-visible change
Component tags / commits / artifact digests / PRs
Environment / UTC / approver / rollout scope
Schema and config revisions / compatibility / flags
CI run / acceptance results / demo
Before and after metrics / observation window / outcome
Rollback target / steps / recovery verification
Known limitations / interview tradeoff / next slice
```

This is a manual release process until CI, environment controls and automated publishing are implemented and tested.
