# BankingApp modernization tracker

[Original app and screenshots](README.md) · [banking-app-api](https://github.com/survi218/banking-app-api) · [banking-app-web](https://github.com/survi218/banking-app-web)

**Current focus** · [Baseline and regression suite #3](https://github.com/survi218/BankingApp/issues/3) · [Open work](https://github.com/survi218/BankingApp/issues?q=is%3Aissue%20is%3Aopen%20Modernization) · [Closed work](https://github.com/survi218/BankingApp/issues?q=is%3Aissue%20is%3Aclosed%20Modernization)

The first demo is a transfer between two accounts. The assistant demo adds a read-only AI assistant that can explain spending and cite policy documents. All eleven areas are in scope. The diagram shows dependencies, not completion.

```mermaid
flowchart TD
    A["Baseline and regression tests"] --> B["API and identity"]
    B --> C["Account transfer demo"]
    C --> D["All 12 screens"]
    D --> E["Delivery and observability"]
    E --> K["Kubernetes and GitOps"]
    E --> F["Events and resilience"]
    E --> G["Read-only AI tools"]
    G --> H["Policy search and support"]
    F --> I["Anomaly evaluation"]
    I --> J["Fraud alerts and case review"]
```

## Work tracker

GitHub Issues holds the checklists and completion status. This page maps the work to demos and records screen-level evidence. The issue links above filter live status. Markdown tables are maintained manually.

| Work area | Evidence to show |
| --- | --- |
| [Baseline and regression suite #3](https://github.com/survi218/BankingApp/issues/3) | Which behavior did the baseline uncover that a context-load test would miss? |
| [Spring Boot API and transaction integrity #5](https://github.com/survi218/BankingApp/issues/5) | Demonstrate a retry and a rollback. Explain transaction boundaries and the database locking tradeoff. |
| [Identity, authorization and MFA #4](https://github.com/survi218/BankingApp/issues/4) | Show where authentication ends and resource authorization begins. |
| [Angular client and screen parity #6](https://github.com/survi218/BankingApp/issues/6) | Walk through the move from server-rendered forms to an independent typed client and compare one screen before and after. |
| [Delivery, AWS and observability #7](https://github.com/survi218/BankingApp/issues/7) | Demonstrate how a failed transfer can be diagnosed without exposing customer data. |
| [Events, notifications and resilience #9](https://github.com/survi218/BankingApp/issues/9) | Explain the failure between committing a transfer and notifying the recipient. Show how recovery works. |
| [AI banking assistant and spending analysis #8](https://github.com/survi218/BankingApp/issues/8) | Show which numbers came from code and which words came from the model. Demonstrate a denied request. |
| [AI policy search and support agents #10](https://github.com/survi218/BankingApp/issues/10) | Trace a policy answer to its source and demonstrate when the agent declines to answer. |
| [Suspicious transaction insights #11](https://github.com/survi218/BankingApp/issues/11) | Explain the cost of false positives and how the evaluation set was constructed. |
| [Fraud detection #12](https://github.com/survi218/BankingApp/issues/12) | Trace a transfer through [detection and independent review](FRAUD.md). Demonstrate duplicate suppression and access denial. |
| [Docker and Kubernetes #13](https://github.com/survi218/BankingApp/issues/13) | [Demonstrate service discovery, autoscaling and recovery](KUBERNETES.md) during a rolling deployment. |

## Working agreement

[Feature versions and promotion rules](RELEASES.md) · [Deployment ledger](RELEASES.md#deployment-ledger)

1. Pick the first unchecked task in the active issue. Add a comment with the owner, intended demo and any blocker.
2. Create a short branch such as `feature/5-transfer-retry` in the API or web repository. Link the PR with `Refs survi218/BankingApp#5` so one PR does not close an entire work area.
3. Check off the task in the issue after verification. Link the merged PR and CI run. Add screen evidence below for UI changes.
4. Close the issue once its acceptance checks, release evidence and interview demo are complete. Update the current focus here. Reopen it if a regression invalidates the evidence.

## Baseline

[Baseline and regression suite #3](https://github.com/survi218/BankingApp/issues/3) covers the original [controllers](src/main/java/com/vidiyalas/bank/controller), [templates](src/main/resources/templates), database fixtures and regression suite. Review [Dockerfile #1](https://github.com/survi218/BankingApp/pull/1) and [Compose #2](https://github.com/survi218/BankingApp/pull/2) from @KaranBhand separately.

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

[Spring Boot API and transaction integrity #5](https://github.com/survi218/BankingApp/issues/5) and [Identity, authorization and MFA #4](https://github.com/survi218/BankingApp/issues/4) cover the Java 25, Spring Boot 4 modular monolith. Start with MySQL and Flyway. Keep PostgreSQL with pgvector separate for document retrieval. Extract services only when independent deployment or scaling justifies the operational cost.

The new repository can start directly on the target stack. If porting legacy code requires an incremental upgrade, use isolated checkpoints through Boot 1.5, 2.7 and 3.x before 4.x. Compile and run regression checks at each checkpoint. Keep the original application intact.

## Web UI

[Angular client and screen parity #6](https://github.com/survi218/BankingApp/issues/6) covers the proposed Angular client, TypeScript, Reactive Forms, Signals, Tailwind CSS and Playwright. Confirm the framework before scaffolding. Use the inventory above to compare each replacement with the original screen.

## Distributed systems

Connect #5, #9 and #13. Retry a simulated transfer after a lost response, replay the resulting Kafka event and restart a replica. Verify one debit, one credit and one notification. Trace the request across services and explain where eventual consistency is acceptable.

## Release

[Delivery and operations](OPERATIONS.md) defines the 17 acceptance checks and staging incident runbook. Record sign-off in issue #7.

[Delivery, AWS and observability #7](https://github.com/survi218/BankingApp/issues/7) and [Events, notifications and resilience #9](https://github.com/survi218/BankingApp/issues/9) cover Docker, CI, AWS infrastructure, monitoring, events and recovery. The release gate is a clean deployment, a verified rollback and reconciliation of balances on synthetic data.

## Future enhancements

AI is a planned delivery phase. Keep financial actions in the authenticated application with explicit confirmation. The assistant has read-only tools.

- [AI banking assistant and spending analysis #8](https://github.com/survi218/BankingApp/issues/8) — Spring AI, Bedrock, chat history, tool calling, structured output and statement summaries.
- [AI policy search and support agents #10](https://github.com/survi218/BankingApp/issues/10) — embeddings, pgvector, RAG, citations, MCP, support agents, guardrails and evaluation.
- [Suspicious transaction insights #11](https://github.com/survi218/BankingApp/issues/11) — anomaly detection with measured false positives and human review.

## Interview evidence

Copy this template into the closing comment for each issue. Use only observed results and public-safe synthetic examples.

| Prompt | What to record |
| --- | --- |
| Problem | Original behavior, business risk and a reproducible example |
| Decision | Alternatives considered and the tradeoff behind the choice |
| Implementation | Personal contribution, assistance used and links to reviewed code |
| Verification | Test run, failure case, before and after measurements with sample size |
| Demo | Short recording or steps to reproduce with fixtures |
| Limitation | Remaining risk and the next improvement |

**Example AI demo** — Ask how restaurant spending changed across two consecutive three-month periods. Compare the answer with independently calculated fixture totals, show the authorized tool trace and repeat with another user's account. The second request must be denied. Record the actual outcome before describing it as a completed feature.

## Effort planning

The initial estimate of 5–10 weeks assumed 2–3 hours daily and a smaller AI prototype. Re-estimate the expanded scope after the baseline. Track actual hours and remaining work in each issue. Tool comparisons are development notes, not release requirements.
