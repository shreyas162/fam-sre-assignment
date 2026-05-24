# FamPay SRE Assignment

## Overview

This repository demonstrates deployment and orchestration strategy for two services:

- **Hodr** – Go application
- **Bran** – Django application

Objectives covered:

- Production containerization
- Reverse proxy routing
- Horizontal scaling
- Secure communication
- Secrets management
- CI/CD automation
- Observability
- Production deployment strategy

---

# Repository Structure

```text
.
├── .github/
│   └── workflows/
│       └── deploy.yaml
│
├── bran/
│   └── Dockerfile
│
├── hodr/
│   └── Dockerfile
│
├── docs/
│   ├── architecture.md
│   ├── deployment.md
│   ├── observability.md
│   ├── scaling.md
│   └── security.md
│
├── k8s/
│   ├── bran-deployment.yaml
│   ├── hodr-deployment.yaml
│   ├── services.yaml
│   ├── ingress.yaml
│   ├── networkpolicy.yaml
│   ├── bran-hpa.yaml
│   ├── hodr-hpa.yaml
│   └── secrets.yaml
│
├── nginx/
│   └── nginx.conf
│
├── docker-compose.yml
└── README.md
```

---

# Local Prototype

Local validation uses Docker Compose and Nginx.

Architecture:

```text
localhost
    |
 nginx
 /      \
bran    hodr
```

Routing:

```text
http://localhost/bran/*
http://localhost/hodor/*
```

Run:

```bash
docker compose up
```

Endpoints:

```text
http://localhost/bran/

http://localhost/hodor/
```

---

# Production Architecture

Production target architecture:

```text
Internet
    |
AWS ALB
    |
Ingress
   /      \
bran     hodr
    |
HPA
```

Platform components:

- Amazon EKS
- AWS ECR
- GitHub Actions
- AWS Secrets Manager
- External Secrets Operator

---

# Kubernetes Components

Deployments:

- bran-deployment.yaml
- hodr-deployment.yaml

Features:

- Replicas
- Resource requests / limits
- Readiness probes
- Liveness probes

Services:

```text
Ingress
   |
Services
   |
Pods
```

Ingress routing:

```text
/bran/* -> bran

/hodor/* -> hodr
```

---

# Scaling Strategy

Horizontal Pod Autoscaler enabled for both services.

Configuration:

```text
Min replicas : 2

Max replicas : 10

CPU target : 70%
```

Scaling flow:

```text
Traffic increase
      |
CPU increase
      |
HPA
      |
More pods
```

Future improvements:

- KEDA
- Custom metrics scaling

---

# Network Isolation

Requirement:

```text
Bran -> Hodr

Hodr -> Bran (blocked)
```

Implemented using Kubernetes NetworkPolicy.

```text
bran -----> hodr   allowed

others -> hodr     denied
```

---

# Secrets Management

Production approach:

```text
AWS Secrets Manager
        |
External Secrets Operator
        |
Kubernetes Secret
        |
Pods
```

Secrets:

Bran:

- SECRET_KEY

Hodr:

- APP_ENV

---

# CI/CD

Pipeline:

```text
Developer Push
      |
GitHub Actions
      |
Build Images
      |
Push to ECR
      |
Deploy to EKS
```

Workflow:

```text
.github/workflows/deploy.yaml
```

Image versioning:

```text
hodr:<commit_sha>

bran:<commit_sha>
```

---

# Observability

Metrics / Traces:

```text
Applications
      |
OTEL Collector
      |
Chronosphere
```

Logs:

```text
Applications
      |
OTEL Collector
      |
Splunk
```

Metrics collected:

Application:

- Request count
- Error rate
- Latency
- HTTP 5xx

Infrastructure:

- CPU
- Memory
- Pod restart count
- Node utilization

Alerts:

- CPU > 80%
- Memory > 85%
- Increased latency
- Increased 5xx rate
- Pod restart threshold

---

# Failure Handling Strategy

Pod failure:

- Liveness probe restarts unhealthy pods

Startup delay:

- Readiness probe prevents traffic routing

Traffic spike:

- HPA scales replicas

Secrets updates:

- External Secrets Operator syncs updates

Observability:

- OTEL → Chronosphere
- OTEL → Splunk

---

# Assumptions

- EKS cluster exists
- AWS Load Balancer Controller installed
- External Secrets Operator installed
- Metrics server available
- ECR repositories available

---


