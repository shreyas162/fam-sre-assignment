# Deployment Strategy

## CI/CD Flow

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

Workflow:

```text
.github/workflows/deploy.yaml
```


---

## Image Strategy

Images use immutable tagging:

```text
hodr:<commit_sha>

bran:<commit_sha>
```

Benefits:

- Traceability
- Version control
- Easy rollback


---

## Deployment Strategy

Deployment type:

Rolling Update

Benefits:

- Controlled rollout
- Reduced deployment risk
- Zero downtime deployment


Deployment flow:

```text
Old Pods
   |
Rolling update
   |
New Pods
```


---

## Rollback Strategy

Rollback commands:

```bash
kubectl rollout undo deployment/hodr

kubectl rollout undo deployment/bran
```

Rollback scenarios:

- Deployment failure
- Increased errors
- Application instability


---

## Assumptions

Production environment assumes:

- EKS cluster available
- ECR repositories available
- AWS Load Balancer Controller installed
- Metrics server available
- External Secrets Operator installed
