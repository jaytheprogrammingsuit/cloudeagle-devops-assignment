# Infrastructure Design - sync-service on GCP

## Compute - Cloud Run

After looking at the three options, I'd go with **Cloud Run** for this service.

**Why not Compute Engine:**  
We'd be managing VMs manually - scaling, patching, monitoring instance health. For a startup that needs to move fast, that's too much overhead for one service.

**Why not GKE:**  
GKE makes sense when you're running many services and need fine-grained control. For a single Spring Boot service right now, it's expensive (~$200-300/month minimum) and operationally heavy. We'd be spending more time managing Kubernetes than building product.

**Why Cloud Run:**  
Cloud Run is Google's managed container platform - you deploy a Docker image and it handles scaling, availability, and infrastructure. Since the service is already containerized (from Part 1), this fits naturally.

- Scales to zero when idle, scales up automatically under load
- Pay only for actual request processing time - much cheaper for a startup
- No servers to manage
- Handles HTTPS, custom domains, and traffic splitting out of the box

The one concern with Cloud Run is cold starts. For a sync service, the first request after idle periods might be slightly slower (~1-2 seconds). This is acceptable for most B2B SaaS use cases but worth monitoring. If it becomes a problem, setting `min-instances: 1` on prod keeps one instance always warm.

One more note: once this architecture is reviewed and approved, the infrastructure will be provisioned using **Terraform** to keep everything version-controlled and repeatable.

---

## MongoDB - Atlas M10

Not going to self-host this. Managing a MongoDB replica set on GCE (backups, failover, patching) is a significant operational burden that isn't worth it at this stage.

**MongoDB Atlas M10** (~$57/month):
- Fully managed, 3-node replica set with automatic failover
- Daily backups, 7-day point-in-time recovery
- Connects to GCP via **VPC peering** - no public internet exposure
- Same region (`us-central1`) as Cloud Run to keep latency low
- Can scale vertically with one click when needed

---

## Networking

When a request comes in from a user or API client, it hits Cloud Run's HTTPS endpoint directly - Google manages the load balancing and SSL cert, so there's nothing extra to configure. The custom domain (`api.cloudeagle.io`) is mapped in Cloud Run settings and the cert auto-renews.

For the MongoDB connection, Cloud Run uses a **Serverless VPC Access connector** to reach Atlas over a private network. Atlas has no public IP - it only accepts connections from the peered VPC. So database traffic never touches the open internet.

Security-wise it's fairly straightforward - only HTTPS is exposed publicly, MongoDB is fully internal, and since Cloud Run is fully managed there are no VMs or SSH access to worry about.

---

## Secrets & IAM

All secrets live in **GCP Secret Manager** - MongoDB URI, API keys, nothing hardcoded.

Cloud Run has native Secret Manager integration. You reference a secret in the service config and Cloud Run injects it as an environment variable at startup. No custom code needed.

Each Cloud Run service runs as a dedicated GCP service account (`sync-service-sa`). That account is given only the permissions it actually needs - read access to its own secrets and permission to write metrics. Nothing more.

IAM follows least privilege across the board. The Jenkins agent SA can push images and trigger Cloud Run deploys but can't touch secrets. Developers get read-only access to logs and metrics in prod - no deploy access.

---

## Logging & Monitoring

**Logs:**  
Cloud Run automatically sends all stdout/stderr to Cloud Logging. No agent or extra config needed. The app logs in JSON format (via Logback) so logs are structured and easy to filter/query.

**Metrics:**  
Cloud Run publishes built-in metrics to Cloud Monitoring - request count, latency, instance count, error rate. Spring Boot Actuator + Micrometer pushes JVM-level metrics (heap, GC, DB pool) on top of that.

**Alerts:**

| Alert | Condition | Where |
|---|---|---|
| High error rate | 5xx > 5% for 5 mins | Slack + PagerDuty |
| High latency | P99 > 2s for 5 mins | Slack |
| Instance count spike | > 6 instances sustained | Slack (unexpected load) |
| Health check failing | /actuator/health not 200 | Slack + PagerDuty (prod) |

---

## Cost Estimate
 
| Component | Config | ~Monthly |
|---|---|---|
| Cloud Run | pay-per-request, ~moderate traffic | ~$20–40 |
| MongoDB Atlas | M10 dedicated | ~$57 |
| Artifact Registry | Docker images ~15GB | ~$2 |
| Secret Manager + Logging | low usage | ~$5 |
| VPC connector | for Atlas private connection | ~$10 |
| **Total** | | **~$95–115/month** |

Significantly cheaper than GKE and scales with actual usage. As traffic grows, Cloud Run costs scale linearly - no idle node cost.