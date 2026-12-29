# Docker and Kubernetes

[Issue #13](https://github.com/survi218/BankingApp/issues/13) · [Operations](OPERATIONS.md) · [Product releases](RELEASES.md)

**Status** — The [API preview](https://github.com/survi218/banking-app-api/pull/1) includes a Dockerfile and Compose configuration. The [web preview](https://github.com/survi218/banking-app-web/pull/1) includes a multi-stage Angular and Nginx build. Full container verification is pending. Kubernetes manifests, charts and clusters are planned.

## Deployment decision

**Accepted · December 28, 2026** — Maintain two independent deployment options for the same application. Use Docker Compose for daily development. Neither deployment requires the other to be running.

| Option | Deployment boundary | Verification |
| --- | --- | --- |
| [ECS Fargate · #7](https://github.com/survi218/BankingApp/issues/7) | ECS service behind an ALB, with the web bundle on S3 and CloudFront | Verify target health, a controlled traffic shift and rollback to the previous task definition and web bundle. |
| [Kubernetes · #13](https://github.com/survi218/BankingApp/issues/13) | API and web Deployments on kind or Minikube first, followed by a separately approved EKS rehearsal | Verify Ingress routing, Pod replacement, autoscaling, rolling updates and GitOps rollback. |

Use the same API image digest, web source revision and synthetic fixtures for both trials. Run the same account summary and retry tests. Record setup time, recovery time, errors and operational differences in separate [deployment ledger](RELEASES.md#deployment-ledger) entries.

## Choose the environment

```mermaid
flowchart TD
    A["Reviewed API and web builds"] --> B["Local Docker Compose"]
    A --> C["Local Kubernetes"]
    A --> D["AWS deployment options"]
    C --> E["kind or Minikube"]
    D --> F["ECS Fargate API and static web"]
    D --> G["EKS API and web workloads"]
```

Use Compose for everyday feature work. Use a local cluster to test scheduling, service discovery, configuration and recovery. Compare ECS and EKS independently using the same API digest. Keep existing ECS delivery checks in issue #7. EKS is a separate exercise and can remain pending without blocking local development.

## Release checks

These are product targets. Verify Compose as soon as the preview branches are ready. Record existing evidence again at the milestone only if the artifacts change.

| Target | Exercise | Acceptance evidence |
| --- | --- | --- |
| v0.32.0 | Compose baseline | Build both multi-stage Docker images from pinned commits. Start PostgreSQL, API and web with Compose. Verify the dashboard shows $7,000, restart, and confirm the seed runs once. |
| v0.33.0 | Local Kubernetes | Use kind or Minikube. Deploy the API and web as separate Deployments with ClusterIP Services. Verify Ingress routing and replace a Pod without losing data. |
| v0.34.0 | Configuration and health | Exercise ConfigMaps, Secret references, restricted service accounts, resource requests and limits, startup, readiness and liveness probes. Confirm an unhealthy replica receives no traffic. |
| v0.35.0 | Packaging and GitOps | Validate Helm charts and Kustomize overlays. Use Argo CD to sync a reviewed revision. Demonstrate drift detection and a Git revert. |
| v0.36.0 | Scaling and recovery | Test HPA under synthetic load, watch Prometheus and Grafana, then demonstrate a rolling update, failed rollout and recovery to the previous image digests. |
| v0.37.0 | EKS rehearsal | After separate approval, provision a temporary Amazon EKS environment with Terraform. Compare the same API image on ECS Fargate and EKS, verify the client, capture sanitized evidence and verify teardown. |

## Workload design

- **Routing** — Use a local Ingress controller with a private demo hostname. Route `/api` to the API Service and `/` to the web Service. Configure Nginx for Angular deep links. Replace the Compose-specific DNS resolver in the Kubernetes configuration.
- **Data** — Use a disposable PostgreSQL instance with a persistent volume for synthetic data locally. Keep the database internal. Run Flyway once per release before scaling API replicas. Verify an older API can use the migrated schema before rollout.
- **Configuration** — Keep non-sensitive settings in ConfigMaps. Reference externally supplied Secrets and never commit their values. Use namespace-scoped permissions, non-root containers and a dedicated identity per workload. Keep the demo profile local.
- **Health and scaling** — Use startup probes to allow initialization, readiness to control traffic and liveness to detect a stuck process. Avoid restarting all replicas during a database outage. Set requests and limits. Install a resource metrics provider for CPU-based HPA and record minimum, peak and recovered replica counts.
- **GitOps** — Each component owns its Helm chart. Keep shared environment configuration in a dedicated directory in the API repository. Use Kustomize for namespace policies and Argo CD Application resources. Render each workload once with Helm and pin chart revisions and image digests in Git.
- **Recovery** — Test with multiple ready replicas and synthetic requests. Compare errors and latency before and during rollout. Revert the desired revision in Git so Argo CD retains the rollback. Verify both account balances, database compatibility and service health. Preserve evidence before deleting temporary resources.

## Interview demo

Show a browser request reaching a Pod, take a replica out of service, and demonstrate recovery. Explain which responsibilities Compose, ECS and Kubernetes take on, where state lives and how the release can be reversed.
