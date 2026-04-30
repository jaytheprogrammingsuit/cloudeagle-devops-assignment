# CI/CD Pipeline Design - sync-service

## Branching Strategy

I'm going with a straightforward GitFlow-ish approach:

```
feature/*  ->  develop  ->  release/*  ->  main
```

- `feature/*` - dev branches, no auto deploy
- `develop` - auto deploys to QA on merge
- `release/*` - auto deploys to staging on merge
- `main` - deploys to prod, but only after manual approval

**Protecting prod from accidental deploys:**  
Main branch is protected - no direct pushes, needs at least one PR approval and green CI before merge. The Jenkins prod stage also has a manual input step, so even if something slips through the PR process, there's a human gate before it hits prod.

---

## Jenkins Pipeline

### Stages

```
Checkout -> Build -> Test -> Docker Build & Push -> Deploy -> Health Check
```

- **PR opened** - runs Checkout, Build, Test only. No deploy.
- **Merge to develop** - full pipeline, deploys to QA
- **Merge to release/*** - full pipeline, deploys to staging
- **Tag push (v*) on main** - full pipeline + manual approval, deploys to prod

### Rollback

Each Docker image is tagged with the git commit SHA. After a successful deploy, the pipeline saves the previous image tag. If the health check fails post-deploy, Jenkins automatically re-runs the deploy with the last known good tag.

For manual rollback there's a separate parameterized job where you just pass the image tag you want and the environment.

---

## Config & Secrets Management

Environment configs live outside the app repo. Each env has its own file with values like MongoDB URI, log level, connection pool size etc.

```
qa.env.example
staging.env.example
prod.env.example
```

Actual `.env` files are never committed. Secrets (MongoDB credentials, API keys) are stored in GCP Secret Manager. The GCP VM/pod fetches them at runtime using its attached service account - no key files floating around.

```bash
export MONGODB_URI=$(gcloud secrets versions access latest --secret=mongodb-uri-prod)
```

Jenkins credentials store is used for things like Docker registry login and SSH keys.

---

## Deployment Strategy

| Environment | Strategy | Why |
|---|---|---|
| QA | Recreate | Downtime is fine here, just want it simple and fast |
| Staging | Recreate | Same as QA - staging exists to test the app, not the deploy process |
| Prod | Blue/Green | Zero downtime, instant rollback by flipping nginx |

### Blue/Green for Prod

Two containers run on the same VM - blue (currently live on port 8080) and green (new version on port 8081). The Jenkinsfile starts the green container, health checks it, then flips the nginx config to route traffic to port 8081. Once traffic is shifted, blue drains for 15 seconds and stops. If the green health check fails before the nginx flip, nothing changes and the deploy fails safely.

Spring Boot graceful shutdown is enabled so in-flight requests finish before the old container stops.