# Architecture

## Local Prototype Architecture

Local validation is implemented using Docker Compose and Nginx reverse proxy.

```text
localhost
    |
 nginx
 /      \
bran    hodr
```

Routing:

```text
/bran/*  -> bran

/hodor/* -> hodr
```

Components:

- Docker Compose
- Nginx reverse proxy
- Bran container
- Hodr container


Reasoning:

Docker Compose was selected to provide a functional local prototype while demonstrating routing requirements and service orchestration.


---

## Production Architecture

Production deployment target:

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


Traffic flow:

```text
Internet
    |
AWS ALB
    |
Ingress
    |
Services
    |
Pods
```

Deployment flow:

```text
Developer Push
      |
GitHub Actions
      |
Build Images
      |
Push ECR
      |
Deploy EKS
```


---

## Observability Architecture

Metrics and traces:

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


---

## Design Decisions

Local:

Docker Compose + Nginx

Production:

Kubernetes + Ingress

Reasoning:

- Native autoscaling
- Rolling deployments
- Service discovery
- Network isolation
- Managed control plane
- Production scalability
