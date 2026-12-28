# BankingApp modernization tracker

[Original app and screenshots](README.md) · [banking-app-api](https://github.com/survi218/banking-app-api) · [banking-app-web](https://github.com/survi218/banking-app-web)

**Stage — Planning.** The first release targets the original banking workflows. Angular is the proposed client. MySQL stays in the first release so the team can check behavior against the original database model.

| Milestone | Status | Ready when |
| --- | --- | --- |
| 0 · [Baseline](#baseline) | In progress | Original flows have reproducible examples and expected results |
| 1 · [Accounts and transfers](#first-working-flow) | Planned | A transfer passes browser, API and database checks |
| 2 · [Remaining screens](#screen-inventory) | Planned | All 12 screens have verified replacements |
| 3 · [Release](#release) | Planned | Both builds pass CI and a clean deployment and rollback have been demonstrated |
| 4 · [Future enhancements](#future-enhancements) | Optional | Each proposal has an agreed use case and test plan |

**How to update this tracker** — Edit this file in GitHub. Change `[ ]` to `[x]` when the check passes, add a link to the merged PR or test run beside it and update the milestone status. Use **Blocked** with a short reason when work cannot proceed. For each screen, replace the dashes with API PR, UI PR and end-to-end test links. A dash means evidence is pending.

## Baseline

- [x] Create separate API and web repositories and document their connection to the original app.
- [x] Map [five controllers](src/main/java/com/vidiyalas/bank/controller) to [12 Thymeleaf screens](src/main/resources/templates) by inspecting the source.
- [ ] Run the original application in isolation with synthetic data. Document setup, schema, test users and expected balances.
- [ ] Record success and error cases for each screen. Flag unexpected behavior for review before making it a requirement.
- [ ] Evaluate [Dockerfile PR #1](https://github.com/survi218/BankingApp/pull/1) and [Compose PR #2](https://github.com/survi218/BankingApp/pull/2) from @KaranBhand for local reproduction. Record the review separately from the new builds.

## First working flow

Start with two accounts owned by one test user. Use a second user to verify access restrictions. The routes below are proposed.

```mermaid
sequenceDiagram
    actor U as Customer
    participant W as Web client
    participant A as Banking API
    participant D as MySQL
    U->>W: Review and confirm transfer
    W->>A: POST /api/v1/transfers with request key
    A->>A: Check identity and input
    A->>D: Check ownership, funds and request key in transaction
    alt Eligible new transfer
        A->>D: Commit debit, credit and transfer record together
        A-->>W: Transfer receipt
    else Previously completed request
        A-->>W: Original receipt for identical request
    else Rejected transfer
        A-->>W: Error with no balance change
    end
    W->>A: GET /api/v1/accounts
    A-->>W: Current balances
```

| Test | Expected result |
| --- | --- |
| Transfer $500 from primary ($5,000) to savings ($2,000) | After refresh, primary shows $4,500 and savings shows $2,500. Total remains $7,000. |
| Retry the same request with the same key | One transfer record and the same receipt |
| Reuse the key with a different amount | Conflict, with no second debit |
| Submit zero, negative, excessive or over-precision amounts | Clear validation error and unchanged balances |
| Attempt to debit another user's account | Access denied without exposing account details |
| Simulate failure after the debit | Both balances and transaction history roll back |
| Submit two simultaneous $80 withdrawals against $100 with no overdraft | Only one succeeds. Final balance is $20. |

## Screen inventory

Each source link opens the original template. The shared [header](src/main/resources/templates/common/header.html) becomes the web navigation component.

| Original screen | Proposed API responsibility | Web enhancement | API PR | UI PR | Test |
| --- | --- | --- | --- | --- | --- |
| [Sign in](src/main/resources/templates/index.html) | Session and identity | Accessible sign-in and session expiry | — | — | — |
| [Register](src/main/resources/templates/signup.html) | Registration and validation | Inline field errors | — | — | — |
| [Dashboard](src/main/resources/templates/userFront.html) | Account summaries | Responsive balance cards | — | — | — |
| [Primary account](src/main/resources/templates/primaryAccount.html) | Primary account history | Filter and page transactions | — | — | — |
| [Savings account](src/main/resources/templates/savingsAccount.html) | Savings account history | Reuse account detail view | — | — | — |
| [Internal transfer](src/main/resources/templates/betweenAccounts.html) | Atomic transfer and receipt | Review, confirm and refresh balances | — | — | — |
| [Deposit](src/main/resources/templates/deposit.html) | Record simulated credit | Show amount and receipt | — | — | — |
| [Withdrawal](src/main/resources/templates/withdraw.html) | Validate funds and record debit | Explain rejected withdrawals | — | — | — |
| [Recipients](src/main/resources/templates/recipient.html) | Manage owned recipients | Confirm changes and removal | — | — | — |
| [Recipient transfer](src/main/resources/templates/toSomeoneElse.html) | Validate recipient and record payment | Review recipient and amount | — | — | — |
| [Profile](src/main/resources/templates/profile.html) | Read and update own profile | Show validation and save status | — | — | — |
| [Appointment](src/main/resources/templates/appointment.html) | Validate and save booking | Show date, time zone and confirmation | — | — | — |

## Backend

Work in [banking-app-api](https://github.com/survi218/banking-app-api). Start with one Spring Boot application organized into account, transfer, recipient and appointment modules.

- [ ] Bootstrap Java 25, Spring Boot 4 and Maven. Publish a versioned OpenAPI contract for account summaries, transfers, receipts and errors.
- [ ] Use Spring Data JPA, MySQL and Flyway. Define decimal precision, currency and rounding rules. Reconcile balances before and after migration using synthetic fixtures.
- [ ] Configure Spring Security and document the browser session model, CSRF protection and allowed origins. Test ownership on every account and recipient operation.
- [ ] Implement transfers with BigDecimal, transaction boundaries, concurrency controls and request keys scoped to the user. Redact sensitive data in logs.
- [ ] Use JUnit Jupiter, Mockito and Testcontainers with MySQL to automate the first working flow, including rollback and retries.
- [ ] Complete the other screen contracts and link their tests in the inventory. Document any intentional differences from the original.

## Web UI

Work in [banking-app-web](https://github.com/survi218/banking-app-web). Keep the client independently buildable and deployable.

- [ ] Confirm Angular or React before scaffolding. The proposed Angular stack uses TypeScript, standalone components, Router, Signals, Reactive Forms and Tailwind CSS.
- [ ] Generate a typed client from OpenAPI. Use mock responses for development and check the client against the running API in CI.
- [ ] Build navigation, sign-in and the account dashboard. Cover loading, empty, error and expired-session states.
- [ ] Implement transfer review, duplicate-submit prevention, receipt display and balance refresh. Preserve the request key for retries.
- [ ] Complete the remaining screens. Compare with the original screenshots and test keyboard navigation, focus, form labels, contrast and mobile layouts.
- [ ] Run Playwright against both applications with seeded users. Link passing browser tests to each screen.

## Release

- [ ] Provide Docker builds and a Docker Compose setup for the API, web client and MySQL. Document a clean start with sample data.
- [ ] Configure GitHub Actions in each repository for builds, tests, dependency checks and OpenAPI compatibility. Run the browser suite against pinned versions of both projects.
- [ ] Rehearse a staging deployment using Terraform, AWS ECS Fargate, RDS and a static web build on S3 behind CloudFront. Store credentials in Secrets Manager.
- [ ] Instrument requests with OpenTelemetry and CloudWatch. Verify alerts for failed transfers and elevated latency using synthetic traffic.
- [ ] Demonstrate database restore, balance reconciliation and rollback to a compatible release. Record the tested API and web versions.

## Future enhancements

These proposals are outside the first release. Choose them individually after the original workflows pass.

<details>
<summary>Account security and customer experience</summary>

- [ ] Evaluate OpenID Connect and MFA for sign-in and step-up verification.
- [ ] Add downloadable statements with access controls, spending charts and optional dark mode.
- [ ] Test opt-in notifications through SQS and Amazon SES with duplicate event handling.

</details>

<details>
<summary>Events, performance and operations</summary>

- [ ] Evaluate Kafka with a transactional outbox for committed transfer events. Test replay and duplicate delivery.
- [ ] Benchmark Redis for rate limiting and non-sensitive reference data. Keep authoritative balances in MySQL.
- [ ] Evaluate Prometheus and Grafana dashboards and Resilience4j for external service failures.

</details>

<details>
<summary>Read-only AI assistant</summary>

- [ ] Prototype spending questions with Spring AI and Amazon Bedrock using synthetic transactions. Calculate totals in backend code.
- [ ] Evaluate policy search with retrieval-augmented generation, citations and a separate PostgreSQL/pgvector index for approved documents.
- [ ] Test access isolation, prompt injection, unsupported answers and sensitive-data leakage. Expose only read-only tools and keep payment execution outside the assistant.

</details>
