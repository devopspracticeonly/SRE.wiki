### SRE (Site Reliability Engineering) – End-to-End Notes

From fundamentals to advanced production support, with AWS, Kubernetes, Linux, monitoring, automation and real-world incident troubleshooting.

These notes are designed for your experience level of 4+ years in DevOps and your preparation for SRE, EKS and Platform Engineer interviews.

### 1\. Introduction to SRE

Site Reliability Engineering is an engineering approach to IT operations that uses software engineering, automation and monitoring to maintain reliable, scalable and highly available applications.

Google introduced the SRE approach to manage large-scale production systems.

### Responsibilities of an SRE

* Maintain application availability and reliability.

* Monitor infrastructure and application performance.

* Handle production incidents and on-call support.

* Automate repetitive operational activities.

* Perform root cause analysis (RCA).

* Manage application capacity and scalability.

* Maintain SLI, SLO, SLA and error budgets.

* Perform disaster recovery and failover activities.

* Reduce operational toil.

* Support reliable and zero-downtime deployments.

### DevOps vs SRE

| Parameter     | DevOps                                   | SRE                                    |
| ------------- | ---------------------------------------- | -------------------------------------- |
| Primary focus | Development and operations collaboration | Application reliability                |
| Deployment    | CI/CD automation                         | Safe and reliable deployments          |
| Monitoring    | Infrastructure and application           | Customer experience and reliability    |
| Metrics       | Deployment frequency, lead time          | SLI, SLO, error budget                 |
| Incidents     | Troubleshooting                          | Incident management and prevention     |
| Automation    | Build and deployment                     | Operational activities                 |
| Objective     | Faster delivery                          | Balance reliability and delivery speed |

### 2\. End-to-end production architecture

Example AWS and Kubernetes production architecture. Actual traffic paths depend on the deployment design.

An SRE should understand every component in this architecture because failure at any layer can impact customer experience.

### 3\. SLI, SLO and SLA

These are the most important fundamentals of SRE.

| Concept      | Full form               | Meaning                       | Example              |
| ------------ | ----------------------- | ----------------------------- | -------------------- |
| SLI          | Service Level Indicator | Actual measured performance   | 99.95% availability  |
| SLO          | Service Level Objective | Internal reliability target   | 99.9% availability   |
| SLA          | Service Level Agreement | Customer-facing commitment    | 99.5% availability   |
| Error Budget | Allowed unreliability   | Acceptable failure within SLO | 0.1% failed requests |

### Real-world example

An application receives 1,000,000 valid requests in one month, and 999,500 requests are successful.

* SLI: 99.95%

* SLO: 99.9%

* SLA: 99.5%

* Allowed failed requests: 1,000

* Actual failed requests: 500

* Remaining error budget: 500 requests

Error budget consumption

### 50% remaining

500 failures consumed

500 remaining

When the error budget is exhausted, teams may restrict risky deployments and prioritize reliability improvements according to their error budget policy.

### Availability and downtime calculator

Availability target

99%

99.9%

99.95%

99.99%

99.999%

Measurement period

1 day30 days1 year

Allowed downtime

### 43.20 minutes

For a time-based availability SLO.

### 4\. Four golden signals of SRE

Latency

### 250 ms

Application response time

Traffic

### 1,000 RPS

Incoming request volume

Errors

### 2%

Failed request percentage

Saturation

### 95%

Resource capacity pressure

Illustrative monitoring values.

### RED and USE methods

| Method         | Metrics                              | Used for                  |
| -------------- | ------------------------------------ | ------------------------- |
| RED            | Rate, Errors, Duration               | Microservices and APIs    |
| USE            | Utilization, Saturation, Errors      | Infrastructure resources  |
| Golden Signals | Latency, Traffic, Errors, Saturation | End-to-end service health |

### 5\. Observability and monitoring

Observability helps understand what is happening inside a production system using telemetry.

Metrics

What is happening?

Prometheus, CloudWatch

Logs

What events occurred?

Splunk, Loki

Traces

Where is the delay?

Tempo, Jaeger

### Important monitoring tools

| Tool               | Purpose                                  |
| ------------------ | ---------------------------------------- |
| Prometheus         | Metrics collection                       |
| Grafana            | Dashboards                               |
| Alertmanager       | Alert notification and routing           |
| Splunk             | Log analysis                             |
| Loki               | Centralized logging                      |
| Tempo              | Distributed tracing                      |
| OpenTelemetry      | Telemetry instrumentation and collection |
| CloudWatch         | AWS monitoring                           |
| CloudTrail         | AWS API activity auditing                |
| Dynatrace          | Application performance monitoring       |
| AppDynamics        | Application performance monitoring       |
| Blackbox Exporter  | Endpoint availability monitoring         |
| Node Exporter      | Linux infrastructure metrics             |
| kube-state-metrics | Kubernetes object status metrics         |

### Monitoring types

| Type                 | Explanation                                            |
| -------------------- | ------------------------------------------------------ |
| Black-box monitoring | Checks application behaviour from the outside          |
| White-box monitoring | Checks internal application and infrastructure metrics |
| Synthetic monitoring | Simulates customer transactions                        |
| Real User Monitoring | Measures actual customer experience                    |
| APM                  | Monitors application performance and dependencies      |

### 6\. Linux production troubleshooting

An SRE must be comfortable troubleshooting Linux servers.

| Area             | Common issues               | Commands               |
| ---------------- | --------------------------- | ---------------------- |
| CPU              | High CPU, load average      | top, mpstat, uptime    |
| Memory           | Memory leak, OOM            | free -m, vmstat, top   |
| Disk             | Disk full, inode exhaustion | df -h, df -i, du       |
| Disk I/O         | High read/write latency     | iostat -xz 1, iotop    |
| Processes        | Hung or zombie processes    | ps -ef, pstree         |
| Network          | Connection failure          | ss, curl, ping         |
| DNS              | Resolution failure          | dig, nslookup          |
| Services         | Service stopped             | systemctl status       |
| Logs             | Application or OS errors    | journalctl, tail, grep |
| Kernel           | Hardware and OOM events     | dmesg                  |
| File descriptors | Too many open files         | ulimit -n, lsof        |

### Basic server health check

```bash
uptime
top
free -m
df -h
df -i
vmstat 1 5
iostat -xz 1 5
ss -s
journalctl -p err --since "1 hour ago"
```

Some commands require additional Linux packages or elevated permissions.

### 7\. Networking and connectivity

### Important networking concepts

| Concept         | Purpose                                    |
| --------------- | ------------------------------------------ |
| TCP             | Reliable connection-oriented communication |
| UDP             | Connectionless communication               |
| DNS             | Domain name to IP resolution               |
| HTTP/HTTPS      | Application communication                  |
| TLS             | Encrypted communication                    |
| NAT             | Network address translation                |
| Firewall        | Traffic access control                     |
| Load Balancer   | Distributes incoming traffic               |
| Proxy           | Intermediate communication component       |
| Connection Pool | Reuses established connections             |
| CIDR            | IP address range definition                |
| MTU             | Maximum transmission unit                  |

### Networking troubleshooting commands

| Command          | When to use                    |
| ---------------- | ------------------------------ |
| ping             | Basic IP reachability          |
| curl -v          | HTTP connectivity and response |
| ss -tulnp        | Check listening ports          |
| dig              | DNS record resolution          |
| traceroute       | Network path investigation     |
| nc -vz           | TCP port connectivity          |
| tcpdump          | Packet-level investigation     |
| ip route         | Routing table                  |
| openssl s_client | TLS certificate and handshake  |

### Troubleshooting application connectivity

```bash
dig app.example.com

curl -vk https://app.example.com

nc -vz app.example.com 443

traceroute app.example.com

openssl s_client \
  -connect app.example.com:443 \
  -servername app.example.com
```

Use `curl -k` only for diagnosis because it disables certificate verification.

### 8\. HTTP status codes

| Code | Meaning               | Troubleshooting area       |
| ---- | --------------------- | -------------------------- |
| 200  | OK                    | Successful request         |
| 201  | Created               | Resource created           |
| 301  | Permanent redirect    | Redirect configuration     |
| 400  | Bad request           | Request parameters         |
| 401  | Unauthorized          | Authentication             |
| 403  | Forbidden             | Authorization, WAF         |
| 404  | Not found             | Routing, endpoint          |
| 408  | Request timeout       | Client/request timing      |
| 429  | Too many requests     | Rate limiting              |
| 500  | Internal server error | Application                |
| 502  | Bad gateway           | Invalid upstream response  |
| 503  | Service unavailable   | Backend health or capacity |
| 504  | Gateway timeout       | Backend response delay     |

### 9\. Kubernetes production support

### Kubernetes architecture

### Important Kubernetes concepts for SRE

| Category      | Topics                                           |
| ------------- | ------------------------------------------------ |
| Workloads     | Deployment, StatefulSet, DaemonSet, Job, CronJob |
| Networking    | Service, Ingress, Gateway API, CNI, CoreDNS      |
| Scheduling    | Affinity, Taints, Tolerations, Topology Spread   |
| Scaling       | HPA, VPA, Karpenter, Cluster Autoscaler          |
| Availability  | PDB, replicas, probes                            |
| Storage       | PV, PVC, CSI, StorageClass                       |
| Security      | RBAC, NetworkPolicy, SecurityContext             |
| Resources     | Requests, Limits, Quota, QoS                     |
| Extensibility | CRD, Operators, Controllers                      |
| Maintenance   | Node drain, cordon, cluster upgrade              |

### Common Kubernetes incidents

| Incident            | Possible root cause                            |
| ------------------- | ---------------------------------------------- |
| CrashLoopBackOff    | Application crash, incorrect configuration     |
| ImagePullBackOff    | Image unavailable, registry permissions        |
| Pod Pending         | Insufficient resources, scheduling constraints |
| OOMKilled           | Memory limit exceeded                          |
| Node NotReady       | Kubelet, networking, resource pressure         |
| Pod Evicted         | Memory or disk pressure                        |
| PVC Pending         | Storage provisioning failure                   |
| Service unavailable | Incorrect selector or unhealthy endpoints      |
| DNS failure         | CoreDNS or network issue                       |
| Pod terminating     | Finalizer or node connectivity issue           |
| CPU throttling      | Container CPU limit reached                    |

### Kubernetes health check commands

```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl top nodes
kubectl top pods -A
kubectl get deployments -A
kubectl get events -A --sort-by=.lastTimestamp
kubectl get svc -A
kubectl get endpointslices -A
kubectl get hpa -A
kubectl get pdb -A
kubectl get pvc -A
```

### Pod troubleshooting

```bash
kubectl describe pod <pod> -n <namespace>

kubectl logs <pod> -n <namespace>

kubectl logs <pod> -n <namespace> --previous

kubectl exec -it <pod> -n <namespace> -- sh
```

### 10\. AWS production support

| AWS service     | SRE troubleshooting activities         |
| --------------- | -------------------------------------- |
| EC2             | CPU, memory, disk, instance status     |
| EKS             | Nodes, Pods, networking, upgrades      |
| ALB/NLB         | Target health, routing, latency        |
| RDS             | Connections, CPU, storage, replication |
| S3              | Bucket policies, access, availability  |
| Route 53        | DNS records, health checks             |
| VPC             | Subnets, routes, SG, NACL              |
| IAM             | Access denied, roles, permissions      |
| Lambda          | Timeout, concurrency, errors           |
| API Gateway     | 4xx, 5xx, throttling                   |
| ElastiCache     | Memory, evictions, connections         |
| CloudWatch      | Metrics, logs, alarms                  |
| CloudTrail      | Infrastructure change auditing         |
| Secrets Manager | Secret access and rotation             |
| ACM             | TLS certificates                       |
| SQS             | Queue depth, message processing        |

### AWS important production metrics

| Service     | Metrics                                                           |
| ----------- | ----------------------------------------------------------------- |
| EC2         | CPUUtilization, StatusCheckFailed                                 |
| ALB         | HealthyHostCount, TargetResponseTime, HTTPCode_Target_5XX_Count   |
| RDS         | DatabaseConnections, FreeStorageSpace, CPUUtilization             |
| Lambda      | Errors, Duration, Throttles                                       |
| SQS         | ApproximateAgeOfOldestMessage, ApproximateNumberOfMessagesVisible |
| API Gateway | Latency, IntegrationLatency, 4XXError, 5XXError                   |

### 11\. Load balancer troubleshooting

When an application is not accessible through ALB, investigate each layer.

* Check DNS resolution.

* Check ALB listener and certificate.

* Verify listener routing rules.

* Check target group health.

* Verify security groups and network connectivity.

* Check Kubernetes Service and EndpointSlices.

* Check Pod readiness and application port.

* Review ALB metrics, access logs and application logs.

Common issues include incorrect health check paths, unhealthy targets, port mismatch, expired certificates, backend timeout and security group restrictions.

### 12\. API Gateway and Service Mesh

| Feature        | API Gateway                | Service Mesh                       |
| -------------- | -------------------------- | ---------------------------------- |
| Communication  | Mainly external-to-service | Mainly service-to-service          |
| Traffic        | North-South                | East-West                          |
| Authentication | API Key, JWT, OAuth        | Workload identity, mTLS            |
| Routing        | Host, path, method         | Service, version, weighted routing |
| Tools          | Kong, AWS API Gateway      | Istio, Linkerd                     |

### Advanced concepts

| Concept             | Purpose                                   |
| ------------------- | ----------------------------------------- |
| Rate limiting       | Protect backend from excessive requests   |
| Circuit breaker     | Prevent cascading failures                |
| Timeout             | Limit request waiting time                |
| Retry               | Recover from temporary failures           |
| Exponential backoff | Reduce repeated retry pressure            |
| mTLS                | Mutual authentication and encryption      |
| Canary routing      | Gradually introduce a new version         |
| Fault injection     | Test application resilience               |
| Load shedding       | Reject excess traffic to protect services |
| Bulkhead            | Isolate resources to contain failures     |

Avoid unlimited retries because they can increase backend load and worsen an ongoing incident.

### 13\. Database and cache troubleshooting

Even when Kubernetes Pods are healthy, the application can fail because of database issues.

| Problem               | Investigation                       |
| --------------------- | ----------------------------------- |
| High database CPU     | Expensive queries                   |
| Connection exhaustion | Connection pool and max connections |
| Slow queries          | Query execution plan, indexes       |
| Deadlocks             | Concurrent transactions             |
| Storage full          | Database storage utilization        |
| Replication lag       | Replica workload and connectivity   |
| Database unreachable  | DNS, network, credentials           |
| Redis memory full     | Memory limit, eviction policy       |
| Cache miss spike      | Cache expiry or invalidation        |

### Database troubleshooting approach

Check application error logs, database connections, query latency, CPU, memory and storage. Identify expensive queries or connection leaks, mitigate the issue and verify application response time.

### 14\. Incident management

An incident is an unplanned event that impacts application availability, performance or functionality.

### Incident severity levels

| Severity  | Description              | Example                            |
| --------- | ------------------------ | ---------------------------------- |
| P1 / SEV1 | Critical business impact | Entire production application down |
| P2 / SEV2 | Major degradation        | Payment service unavailable        |
| P3 / SEV3 | Limited impact           | Non-critical functionality failing |
| P4 / SEV4 | Minor impact             | Cosmetic issue                     |

Severity definitions vary between organizations.

### Incident management lifecycle

### Important incident roles

| Role                  | Responsibility               |
| --------------------- | ---------------------------- |
| Incident Commander    | Coordinates the incident     |
| On-call Engineer      | Investigates and mitigates   |
| Communication Lead    | Provides stakeholder updates |
| Subject Matter Expert | Provides technical expertise |
| Scribe                | Records incident timeline    |

### Important incident metrics

| Metric | Meaning                         |
| ------ | ------------------------------- |
| MTTD   | Mean Time to Detect             |
| MTTA   | Mean Time to Acknowledge        |
| MTTR   | Mean Time to Recover or Restore |
| MTBF   | Mean Time Between Failures      |
| MTTF   | Mean Time to Failure            |

### 15\. Root Cause Analysis (RCA)

RCA identifies why an incident happened and how to prevent recurrence.

### RCA techniques

| Technique            | Purpose                                       |
| -------------------- | --------------------------------------------- |
| 5 Whys               | Identify underlying causes                    |
| Fishbone diagram     | Identify contributing factors                 |
| Timeline analysis    | Correlate changes and failures                |
| Fault tree analysis  | Analyze failure relationships                 |
| Blameless postmortem | Improve systems rather than blame individuals |

### Real-world RCA example

| Field                  | Details                                |
| ---------------------- | -------------------------------------- |
| Incident               | Application returning HTTP 503         |
| Impact                 | Customers unable to access application |
| Duration               | 25 minutes                             |
| Root cause             | Incorrect readiness probe path         |
| Trigger                | New application deployment             |
| Immediate action       | Rollback to previous version           |
| Permanent fix          | Correct readiness probe                |
| Preventive action      | Automated health checks in CI/CD       |
| Monitoring improvement | Alert on unavailable replicas          |

### 16\. Alerting and alert management

An SRE should create actionable alerts rather than generating alerts for every abnormal metric.

### Example alert thresholds

| Metric             | Warning | Critical |
| ------------------ | ------- | -------- |
| CPU utilization    | 80%     | 95%      |
| Memory utilization | 80%     | 95%      |
| Disk utilization   | 80%     | 90%      |
| Error rate         | 1%      | 5%       |
| P95 latency        | 500 ms  | 1,000 ms |
| Healthy targets    | Reduced | Zero     |

These are illustrative thresholds. Production thresholds should be based on application baselines, capacity, SLOs and business impact.

### Alert fatigue management

Alert grouping, deduplication, inhibition, maintenance silences, appropriate severity levels, SLO burn-rate alerting and actionable runbooks help reduce unnecessary alerts.

### Prometheus alert example

```yaml
groups:
  - name: application-alerts
    rules:
      - alert: HighApplicationErrorRate
        expr: |
          (
            sum(rate(http_requests_total{status=~"5.."}[5m]))
            /
            sum(rate(http_requests_total[5m]))
          ) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Application error rate above 5%"
```

Metric names and labels must match your application instrumentation.

### 17\. Important PromQL queries

CPU utilization

```promql
100 * (1 - avg by (instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
))
```

Memory utilization

```promql
100 * (
  1 - node_memory_MemAvailable_bytes
  / node_memory_MemTotal_bytes
)
```

Disk utilization

```promql
100 * (
  1 - node_filesystem_avail_bytes
  / node_filesystem_size_bytes
)
```

Application traffic

```promql
sum(rate(http_requests_total[5m]))
```

HTTP error percentage

```promql
100 *
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```

P95 latency

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)
```

Container restarts

```promql
increase(
  kube_pod_container_status_restarts_total[15m]
)
```

Unavailable deployments

```promql
kube_deployment_status_replicas_unavailable > 0
```

### 18\. High availability and disaster recovery

### Important concepts

| Concept           | Meaning                                       |
| ----------------- | --------------------------------------------- |
| High Availability | Minimize application downtime                 |
| Fault Tolerance   | Continue operating despite component failures |
| Disaster Recovery | Recover after major infrastructure failure    |
| RTO               | Maximum targeted recovery time                |
| RPO               | Maximum targeted data loss measured in time   |
| Failover          | Switch to a healthy secondary system          |
| Failback          | Return to the primary system                  |
| Backup            | Recoverable copy of data                      |

### Disaster recovery strategies

Backup and Restore

Lowest relative cost; slower recovery

Pilot Light

Core components available in recovery region

Warm Standby

Reduced-capacity environment already running

Multi-Site Active-Active

Multiple active environments; higher complexity

Illustrative relative recovery readiness, not measured recovery times.

### High availability techniques

Multi-AZ infrastructure, multiple application replicas, load balancing, database failover, Pod anti-affinity, topology spread constraints, Pod Disruption Budgets and health checks.

### 19\. Capacity planning and autoscaling

Capacity planning ensures sufficient infrastructure resources are available to handle expected traffic.

| Concept            | Purpose                                    |
| ------------------ | ------------------------------------------ |
| HPA                | Scale Pod replicas                         |
| VPA                | Adjust Pod resource requests               |
| Cluster Autoscaler | Scale node groups                          |
| Karpenter          | Provision suitable worker nodes            |
| KEDA               | Event-driven application scaling           |
| Load testing       | Measure application capacity               |
| Right-sizing       | Optimize allocated resources               |
| Resource requests  | Scheduler resource requirements            |
| Resource limits    | Maximum permitted container resource usage |

### Load testing types

| Type           | Purpose                       |
| -------------- | ----------------------------- |
| Load testing   | Expected production traffic   |
| Stress testing | Beyond normal capacity        |
| Spike testing  | Sudden traffic increase       |
| Soak testing   | Sustained traffic over time   |
| Chaos testing  | Controlled component failures |

Tools include k6, JMeter, Locust and Apache Bench.

### 20\. Deployment reliability and change management

Rolling update

Step 1

Step 2

Step 3

Step 4

Gradually replace old Pods with new Pods.

Blue-Green deployment

Blue v1

Standby

Green v2

Active

Switch traffic to the validated new environment.

Canary deployment

90% old version

10%

Gradually shift traffic based on reliability metrics.

### Production change process

Change request → Impact analysis → Risk assessment → Approval → Implementation → Validation → Closure.

Every critical production change should have a rollback plan, monitoring plan and defined success criteria.

### Kubernetes rollback commands

```bash
kubectl rollout status deployment/web-app

kubectl rollout history deployment/web-app

kubectl rollout undo deployment/web-app
```

For Argo CD-managed applications with automatic synchronization, normally revert the Git commit and synchronize the desired state. A manual rollback can otherwise be overwritten by GitOps reconciliation.

### 21\. SRE automation and toil reduction

Toil is repetitive, manual, automatable operational work that provides little enduring improvement.

Google SRE promotes limiting operational work so engineers have time for reliability engineering.

| Manual activity             | Automation solution              |
| --------------------------- | -------------------------------- |
| Daily health checks         | Python and scheduled jobs        |
| Infrastructure provisioning | Terraform                        |
| Application deployment      | Jenkins, GitHub Actions, Argo CD |
| Configuration management    | Ansible                          |
| Certificate monitoring      | Automated expiry alerts          |
| Backup verification         | Scheduled recovery validation    |
| Incident ticket creation    | REST API integration             |
| Resource cleanup            | Python, Boto3                    |
| Compliance checks           | Kyverno, OPA                     |
| Log analysis                | Python, Splunk queries           |
| Operational remediation     | Automated runbooks               |

### Automation example: Application health check

```python
import requests

url = "https://app.example.com/health"

try:
    response = requests.get(url, timeout=5)

    if response.status_code == 200:
        print("Application is healthy")
    else:
        print(f"Application unhealthy: {response.status_code}")

except requests.RequestException as error:
    print(f"Connectivity failure: {error}")
```

Production automation should include logging, retries where appropriate, permissions, error handling and safeguards.

### 22\. Security and compliance

| Area                   | Important concepts                      |
| ---------------------- | --------------------------------------- |
| Identity               | IAM, RBAC, least privilege              |
| Kubernetes             | ServiceAccounts, Pod Security Standards |
| Network                | Security Groups, NACL, NetworkPolicy    |
| Encryption             | TLS, KMS, mTLS                          |
| Secrets                | AWS Secrets Manager, Vault              |
| Container security     | Image scanning, non-root containers     |
| Compliance             | Audit logs, policy enforcement          |
| Runtime security       | Falco                                   |
| Policy as code         | Kyverno, OPA Gatekeeper                 |
| Vulnerability scanning | Trivy, Snyk                             |
| Supply chain           | Image signing, SBOM                     |

Common security-related production incidents include certificate expiry, secret rotation failure, expired tokens, access denied errors and incorrect firewall rules.

### 23\. Chaos engineering

Chaos engineering tests whether a system can withstand controlled failures.

| Experiment                   | Expected behaviour                     |
| ---------------------------- | -------------------------------------- |
| Delete application Pod       | Deployment recreates Pod               |
| Stop worker node             | Workloads recover on healthy nodes     |
| Increase application traffic | Autoscaling responds                   |
| Simulate backend latency     | Timeout and circuit breaker work       |
| Simulate database failure    | Failover or graceful degradation       |
| Block network communication  | Application handles dependency failure |

Tools include Chaos Mesh, LitmusChaos and AWS Fault Injection Service.

Perform experiments in a controlled environment with clear stop conditions and recovery procedures.

### 24\. Real-world SRE troubleshooting scenarios

| Scenario                  | First investigation            | Possible mitigation            |
| ------------------------- | ------------------------------ | ------------------------------ |
| Application down          | DNS, ALB, Pod health           | Restore failing component      |
| High CPU                  | Process and container metrics  | Scale or optimize              |
| Memory leak               | Memory trends, OOM events      | Rollback or controlled restart |
| Disk full                 | Filesystem and inode usage     | Safe cleanup or expansion      |
| HTTP 503                  | Target health, endpoints       | Restore healthy backends       |
| HTTP 504                  | Backend latency                | Resolve slow dependency        |
| HTTP 429                  | Rate limits, traffic           | Adjust capacity or limits      |
| Pod Pending               | Scheduler events               | Resolve resource constraints   |
| Node NotReady             | Kubelet and node health        | Recover or replace node        |
| DNS failure               | CoreDNS logs and resolution    | Fix DNS configuration          |
| Database connections full | Connection pool                | Resolve connection leak        |
| Failed deployment         | Rollout history, logs          | Rollback                       |
| Certificate expired       | Certificate validity           | Renew certificate              |
| HPA not scaling           | Metrics API, resource requests | Fix scaling configuration      |
| Istio 503                 | Envoy, endpoints, mTLS         | Correct mesh configuration     |
| AWS AccessDenied          | IAM and CloudTrail             | Correct required permissions   |
| PVC failure               | StorageClass, CSI logs         | Restore storage provisioning   |
| Redis unavailable         | Cache health and connections   | Failover or recover cache      |
| External API timeout      | Dependency latency             | Circuit breaker or fallback    |
| Traffic spike             | Request rate and saturation    | Scale and protect backend      |

### 25\. Daily activities of an SRE

| Frequency        | Activities                                                |
| ---------------- | --------------------------------------------------------- |
| Daily            | Health checks, alerts, incident tickets, dashboard review |
| Weekly           | Capacity review, recurring incident analysis, automation  |
| Monthly          | SLO review, patching, access review, backup validation    |
| Quarterly        | DR testing, resilience testing, reliability planning      |
| During incidents | Triage, mitigation, communication, recovery               |
| After incidents  | RCA, postmortem, preventive actions                       |

### 26\. SRE documentation

| Document             | Purpose                                     |
| -------------------- | ------------------------------------------- |
| SOP                  | Standard Operating Procedure                |
| Runbook              | Step-by-step operational instructions       |
| Playbook             | Scenario-based response guidance            |
| RCA                  | Incident root cause analysis                |
| Postmortem           | Incident learning and improvement           |
| Architecture diagram | Infrastructure and application dependencies |
| DR plan              | Disaster recovery procedures                |
| Change request       | Production change approval                  |
| On-call handover     | Pending incidents and operational status    |
| SLO document         | Reliability objectives                      |

### 27\. Complete SRE hands-on learning roadmap

You can use your existing Kind, Jenkins, Argo CD, Kong, Prometheus and Grafana environment for most of these practical activities.

### SRE mastery tracker

0/46

### 0%

1. SRE fundamentals

0/3

SLI, SLO, SLA and error budget

Golden signals, RED and USE

MTTR, MTTD and incident severity

2. Linux and networking

0/6

CPU troubleshooting

Memory leak troubleshooting

Disk and inode troubleshooting

Process and service management

DNS failure

TCP connectivity and TLS troubleshooting

3. Kubernetes

0/10

CrashLoopBackOff

OOMKilled

ImagePullBackOff

Pod Pending

Node NotReady

Service and EndpointSlice failure

CoreDNS failure

PVC Pending

HPA and resource limits

PDB and node maintenance

4. Monitoring and observability

0/7

Prometheus metrics collection

Grafana dashboards

PromQL queries

Alertmanager notifications

Centralized logs

Distributed tracing

SLO burn-rate alerts

5. API Gateway and Istio

0/7

Path and host-based routing

Authentication and rate limiting

HTTP 502, 503 and 504 troubleshooting

mTLS

Retries and timeouts

Circuit breaker

Canary traffic routing

6. Reliability engineering

0/7

Load and stress testing

Blue-Green deployment

GitOps rollback

Chaos engineering

Backup and restore

Incident management and RCA

Python operational automation

7. AWS production support

0/6

ALB target health

EKS node and cluster upgrades

RDS connection troubleshooting

IAM permission troubleshooting

CloudWatch and CloudTrail

Multi-AZ failover and DR

AWS-specific exercises require an AWS environment. For your resource-constrained local Kind cluster, run heavier monitoring and service mesh exercises separately to avoid exhausting laptop resources.

### 28\. Most important SRE interview questions

* What is SRE, and how is it different from DevOps?

* What are the four golden signals of SRE?

* Explain SLI, SLO, SLA and error budget.

* What is toil, and how do you reduce it?

* How do you handle a P1 production incident?

* How do you troubleshoot an application returning 503?

* How do you troubleshoot high CPU and memory utilization?

* How do you troubleshoot a Kubernetes node in NotReady state?

* What will you do if a Pod is running but the application is not accessible?

* How do you troubleshoot an ALB with unhealthy targets?

* What is the difference between metrics, logs and traces?

* How do you reduce alert fatigue?

* How do you troubleshoot database connection exhaustion?

* How do you perform a zero-downtime EKS upgrade?

* What is the difference between RTO and RPO?

* How do you perform root cause analysis?

* How do you handle sudden production traffic spikes?

* What are circuit breakers, retries and timeouts?

* How do you automate repetitive production support activities?

* How do you handle a failed production deployment?

* What is chaos engineering?

* What is SLO burn rate?

* How do you perform capacity planning?

* How do you troubleshoot Istio service-to-service connectivity?

* What are your daily responsibilities as an SRE?

### 29\. Recommended SRE learning resources

These are freely accessible Google SRE books.

| Resource                             | Focus                           |
| ------------------------------------ | ------------------------------- |
| Site Reliability Engineering         | SRE fundamentals and principles |
| The Site Reliability Workbook        | Practical implementation        |
| Building Secure and Reliable Systems | Security and reliability        |
| Kubernetes Documentation             | Kubernetes operations           |
| Prometheus Documentation             | Monitoring and alerting         |
| AWS Reliability Pillar               | AWS reliability architecture    |

The most important mindset of an SRE:

Do not just learn how to deploy an application. Learn how to detect its failure, identify the failing component, restore the service, find the root cause and prevent the same incident from happening again.
