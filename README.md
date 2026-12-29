# BankingApp

[Fraud detection and case review](FRAUD.md) · Planned in [#12](https://github.com/survi218/BankingApp/issues/12)
Banking Application with Primary and Savings account.

## Modernization roadmap

[Delivery and operations](OPERATIONS.md) · [Feature releases](RELEASES.md) · [Deployment ledger](RELEASES.md#deployment-ledger)

**Planning** · [Open the progress tracker](ROADMAP.md) · [Backend](ROADMAP.md#backend) · [Web UI](ROADMAP.md#web-ui) · [AI roadmap](ROADMAP.md#future-enhancements) · [Interview evidence](ROADMAP.md#interview-evidence)

[Open implementation checklists](https://github.com/survi218/BankingApp/issues?q=is%3Aissue%20is%3Aopen%20Modernization) · [Start with the baseline](https://github.com/survi218/BankingApp/issues/3)

The plan includes a read-only Spring AI assistant, spending analysis, policy search with citations and suspicious transaction insights. Each work area has acceptance tests and a demo prompt.

This repository preserves the original application and its screenshots. The two new repositories have read-only account previews under review. The first working milestone will let a user view primary and savings balances, transfer money between them and verify both balances after refreshing.

| Project | Proposed technologies | First deliverable |
| --- | --- | --- |
| [banking-app-api](https://github.com/survi218/banking-app-api) | Java 25, Spring Boot 4, Spring Security, JPA, PostgreSQL, Flyway | A documented REST API with transaction tests |
| [banking-app-web](https://github.com/survi218/banking-app-web) | Angular, TypeScript, Reactive Forms, Signals, Tailwind CSS | A responsive dashboard and transfer flow tested with Playwright |

### Distributed systems and deployment

[Docker and Kubernetes plan](KUBERNETES.md) · [Issue #13](https://github.com/survi218/BankingApp/issues/13)

The [API](https://github.com/survi218/banking-app-api/pull/1) and [web](https://github.com/survi218/banking-app-web/pull/1) previews include Docker builds. The next exercises cover local orchestration, rolling upgrades, safe retries and duplicate event handling. ECS Fargate and EKS are separate deployment options.

### Proposed architecture

```mermaid
flowchart TD
    Web["Angular web client"] -->|"HTTPS · JSON"| API["Spring Boot REST API"]
    API --> Security["Authentication and account access"]
    Security --> Services["Account and transfer services"]
    Services --> DB[("PostgreSQL")]
```

[Compare the 12 original screens with the migration plan](ROADMAP.md#screen-inventory)

# Technical Stack used to develop this app:
 - Spring-Boot
 - SpringWebMVC
 - Spring-data-jpa
 - Spring-security
 - Spring REST
 - Thymeleaf-template-engine
 - Bootstrap
 - MySQL
 
 # Screenshots of the BankingApp

![bankingapp](https://user-images.githubusercontent.com/26367602/35301505-53ee7fee-0051-11e8-9e35-0d558c65119c.png)

![bankingapp1](https://user-images.githubusercontent.com/26367602/35301637-a7bdc6ac-0051-11e8-89b6-83b7044f6b52.png)

![bankingapp2](https://user-images.githubusercontent.com/26367602/35301724-e8fff7b6-0051-11e8-9a77-8b9d125054db.png)

