As a DevOps or SRE Engineer, you can broadly classify production errors into 12 major categories based on where the failure originates.

### 1\. Production error classification

### 2\. Types of errors with real-world examples

| Error category | Possible errors                                                     | Troubleshooting tools                   |
| -------------- | ------------------------------------------------------------------- | --------------------------------------- |
| Client         | Invalid request, browser issue, expired session, incorrect URL      | Browser DevTools, curl                  |
| Networking     | DNS failure, packet loss, connection timeout, port blocked          | ping, dig, ss, tcpdump                  |
| Application    | Code bug, unhandled exception, thread exhaustion, memory leak       | Splunk, Dynatrace, application logs     |
| Infrastructure | EC2 failure, worker node down, AZ outage, hardware failure          | CloudWatch, kubectl                     |
| Database       | Slow queries, deadlocks, connection exhaustion, replication lag     | RDS metrics, SQL, DB logs               |
| Security       | Expired certificate, invalid JWT, IAM access denied, WAF blocking   | CloudTrail, ACM, OpenSSL                |
| Configuration  | Incorrect environment variables, secrets, ports, routing rules      | ConfigMaps, Secrets, configuration logs |
| Deployment     | Faulty release, incorrect image, failed rollout                     | Jenkins, Argo CD, Git                   |
| Dependency     | Third-party API failure, Redis failure, downstream service timeout  | Tempo, Jaeger, Dynatrace                |
| Resource       | High CPU, OOMKilled, disk full, CPU throttling                      | Prometheus, Grafana, Linux              |
| Storage        | PVC Pending, volume attachment failure, permission issues           | CSI logs, kubectl, df                   |
| Scaling        | HPA failure, insufficient nodes, traffic overload, quota exhaustion | HPA, Karpenter, CloudWatch              |

### 3\. Detailed errors by category

### Client-side errors

* Invalid request parameters.

* Incorrect URL or endpoint.

* Expired authentication token.

* Browser cache or cookie issues.

* CORS errors.

* Unsupported request method.

* Client internet connectivity failure.

### Network-side errors

* DNS resolution failure.

* Connection refused.

* Connection timeout.

* Packet loss.

* Security Group or NACL blocking traffic.

* Incorrect routing table.

* TLS handshake failure.

* Load balancer connectivity failure.

### Application-side errors

* Application process crash.

* Unhandled exceptions.

* Memory leaks.

* Thread pool exhaustion.

* Incorrect business logic.

* Application deadlock.

* Incorrect health check response.

* Backend processing timeout.

### Infrastructure-side errors

* EC2 instance failure.

* Kubernetes worker node NotReady.

* Kubelet failure.

* Container runtime failure.

* Kubernetes API server unavailable.

* Availability Zone outage.

* Cloud service disruption.

* Infrastructure service quota exhaustion.

### Database-side errors

* Maximum connections reached.

* Slow SQL queries.

* Database deadlocks.

* Database storage full.

* Replication lag.

* Database authentication failure.

* Database failover failure.

* Connection pool exhaustion.

### Security-side errors

* SSL/TLS certificate expiration.

* IAM permission denied.

* Invalid API key.

* Expired JWT token.

* Incorrect RBAC permissions.

* NetworkPolicy blocking communication.

* WAF blocking legitimate requests.

* Istio mTLS authentication failure.

### Configuration-side errors

* Incorrect ConfigMap values.

* Incorrect Kubernetes Secrets.

* Wrong environment variables.

* Service selector mismatch.

* Incorrect targetPort.

* Incorrect Ingress routing.

* Wrong readiness or liveness probe.

* Incorrect database connection string.

### Deployment-side errors

* Failed CI/CD pipeline.

* Incorrect Docker image tag.

* ImagePullBackOff.

* Failed Helm deployment.

* Argo CD synchronization failure.

* Incompatible application version.

* Failed database migration.

* Terraform configuration changes causing disruption.

### Dependency-side errors

* Third-party API unavailable.

* Downstream microservice failure.

* Redis cache unavailable.

* Kafka broker failure.

* Message queue backlog.

* External authentication service failure.

* Cascading service failures.

* Retry storms.

### Resource-side errors

* High CPU utilization.

* CPU throttling.

* High memory utilization.

* OOMKilled.

* Disk full.

* Inode exhaustion.

* File descriptor exhaustion.

* High disk I/O latency.

### Storage-side errors

* PVC stuck in Pending.

* Volume attachment failure.

* CSI driver failure.

* Filesystem corruption.

* Read-only filesystem.

* Storage permission denied.

* Availability Zone mismatch.

* Storage capacity exhaustion.

### Scaling and capacity errors

* HPA not scaling.

* Metrics Server unavailable.

* Insufficient worker nodes.

* Pods stuck in Pending.

* Sudden traffic spike.

* IP address exhaustion.

* Cloud resource quota exceeded.

* Incorrect resource requests and limits.

### 4\. HTTP errors and their possible origins

| HTTP error                | Client | Network / Gateway | Application | Infrastructure |
| ------------------------- | ------ | ----------------- | ----------- | -------------- |
| 400 Bad Request           | ✓      | ✓                 | ✓           |                |
| 401 Unauthorized          | ✓      | ✓                 | ✓           |                |
| 403 Forbidden             | ✓      | ✓                 | ✓           | ✓              |
| 404 Not Found             | ✓      | ✓                 | ✓           |                |
| 429 Too Many Requests     | ✓      | ✓                 | ✓           |                |
| 500 Internal Server Error |        | ✓                 | ✓           | ✓              |
| 502 Bad Gateway           |        | ✓                 | ✓           | ✓              |
| 503 Service Unavailable   |        | ✓                 | ✓           | ✓              |
| 504 Gateway Timeout       |        | ✓                 | ✓           | ✓              |

An HTTP status code indicates the type of failure, but it does not necessarily identify the root cause.

### 5\. Troubleshooting tools by error category

| Category       | Primary investigation                                 |
| -------------- | ----------------------------------------------------- |
| Client         | Browser DevTools, curl                                |
| Network        | dig, ping, nc, ss, tcpdump                            |
| Application    | Splunk, Loki, application logs                        |
| Infrastructure | CloudWatch, kubectl, Linux                            |
| Database       | RDS Performance Insights / Database Insights, DB logs |
| Security       | CloudTrail, OpenSSL, IAM                              |
| Configuration  | kubectl describe, Git                                 |
| Deployment     | Jenkins, Argo CD                                      |
| Dependencies   | Distributed tracing                                   |
| Resources      | Prometheus, Grafana                                   |
| Storage        | CSI logs, PV, PVC                                     |
| Scaling        | HPA, Karpenter, metrics                               |

### 6\. SRE troubleshooting mindset

Whenever you receive a production incident, ask these five questions:

* What failed? — Check metrics and alerts.

* Where did it fail? — Identify the affected layer.

* Why did it fail? — Investigate logs, traces and events.

* What changed? — Check deployments and configuration changes.

* How can we recover? — Rollback, scale, failover or fix the affected component.

Your objective as an SRE is to isolate which of these 12 categories is responsible for the production failure before applying any fix.
