# Fraud detection and case review

**Planned · synthetic data only** · [Detector evaluation #11](https://github.com/survi218/BankingApp/issues/11) · [Live workflow #12](https://github.com/survi218/BankingApp/issues/12) · [Release ledger](RELEASES.md)

A customer sees a transfer they do not recognize. They can report it from transaction history even if no rule fired. An analyst reviews the evidence and an independent reviewer confirms the outcome. A report is neither a refund nor a formal dispute resolution.

## What happens to a transfer

```mermaid
flowchart TD
    A["Transfer and outbox committed together"] --> B["Kafka transfer event"]
    B --> C["Versioned risk rules"]
    C --> D{"Review needed?"}
    D -->|No| E["Record assessment"]
    D -->|Yes| F["Deduplicated alert"]
    F --> G["Analyst queue"]
    F --> H["Masked customer alert"]
    I["Customer report from history"] --> G
    H -->|Unrecognized| G
    G --> J["Independent review and audit"]
```

Detection runs **after commit**. It can alert quickly but cannot prevent the original transfer. Never let the detector, support agent or LLM move money, freeze an account or reverse a payment. A future pre-transfer challenge would require separate approval, transaction-bound confirmation, failure handling and new tests.

## Detection strategy

1. Begin with explainable rules for unusual amounts relative to prior history, rapid transfers and recently added recipients. Combine signals and record reason codes. Handle missing history explicitly. Keep thresholds in reviewed, versioned server configuration.
2. Use event time and only earlier observations. Compare rules with an anomaly model on chronological, held-out synthetic cases. Separate confirmed labels from unresolved reports. Include legitimate large payments, sparse histories and late events.
3. Report sample counts, precision, recall, false positives per 1,000 legitimate transfers, alerts per day and p95 commit-to-alert latency. Set release limits against the baseline before testing. Synthetic results cannot establish real-world effectiveness.
4. Run silently before enabling staff alerts, then pilot customer notifications. Require reviewed results and a rollback rehearsal at every step. Keep AI tools outside fraud data and decisions.

## Entitlements

Use separate customer and staff clients, audiences and sessions. Roles group permissions. The API checks the requested action, subject, resource, team, assignment and current case state on every request. Deny by default. An object ID or hidden button grants nothing.

| Principal | Example entitlement | Boundary |
| --- | --- | --- |
| Customer | `alerts:read:self`, `reports:create:self` | Own transactions only. Mask account details and omit scores, staff notes and rules. |
| Analyst | `cases:read:team`, `cases:claim`, `cases:recommend` | Minimal team queue. Full details only after assignment. Cannot finalize. |
| Reviewer | `cases:review` | Same team, different person from investigator. Require recent MFA and reason. |
| Auditor | `audit:read` | Read-only, masked records within approved scope. |
| Detector service | `assessments:write` | Dedicated workload identity with event and assessment access only. No ledger writes. |

## Identity and data protection

- Use Spring Security with a backend-for-frontend (BFF). Use OpenID Connect for sign-in and OAuth 2.0 authorization code with PKCE, exact redirect URIs, state and nonce. Keep access and refresh tokens on the server. Rotate session IDs at sign-in and invalidate on logout.
- Give Angular a Secure, HttpOnly, host-only session cookie with an appropriate SameSite policy. Require CSRF tokens on mutations, same-origin requests, TLS, restrictive CSP and no sensitive response caching.
- Protect APIs as resource servers. Verify JWT access-token signatures using trusted issuer keys, allowlisted algorithms, issuer, intended audience, expiration, not-before and scopes. Reject ID tokens as API credentials. Use short lifetimes, key rotation and live checks of revoked permissions for sensitive operations.
- Require phishing-resistant MFA for staff and fresh verification for sensitive decisions. Bind confirmation to the exact operation. Preserve a reporting path when a customer cannot complete verification. Rate-limit abuse without hiding support options.
- Encrypt records and backups, restrict secret access, minimize event payloads, review retention rules and record access and changes in tamper-evident audit storage. Never log tokens, full account numbers or free-text customer narratives. Review access grants and unusual staff activity.

## Release and recovery

| Target | Demonstration | Stop condition |
| --- | --- | --- |
| v0.26–0.27 · #11 | Offline comparison and evaluation dashboard | Leakage, missing labels or unreliable metrics |
| v0.28 · #12 | Shadow consumer and replay | Missing events, duplicates or excessive lag |
| v0.29 · #12 | Staff queue and assignment | Unauthorized reads or conflicting claims |
| v0.30 · #12 | Customer alert and report receipt | Sensitive notifications or lost reports |
| v0.31 · #12 | Independent review, audit and recovery | Self-approval, incomplete audit or failed rollback |

Disable publication first, preserve reports and event offsets, restore the previous compatible build and rule version, then replay and reconcile against committed transfers. Monitor lag, dead letters, report failures, queue age and duplicate alerts. Keep the reporting path available independently of detection.

[API design](https://github.com/survi218/banking-app-api/blob/main/FRAUD.md) · [UI design](https://github.com/survi218/banking-app-web/blob/main/FRAUD.md) · [OAuth security guidance](https://www.rfc-editor.org/rfc/rfc9700.html) · [Spring JWT validation](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html) · [OWASP authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
