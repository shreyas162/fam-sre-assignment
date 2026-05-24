# Security Strategy

## Secrets Management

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


Reasoning:

Centralized secrets management with support for rotation and reduced hardcoded configuration.


---

## Network Isolation

Requirement:

```text
Bran -> Hodr

Hodr -> Bran blocked
```

Implemented using Kubernetes NetworkPolicy.

Flow:

```text
bran -----> hodr   allowed

others -> hodr     denied
```


---

## Container Security

Container strategy:

- Minimal images
- Non-root execution
- Reduced attack surface

Benefits:

- Smaller image size
- Reduced vulnerabilities
- Better runtime security


---

## Future Improvements

Future security enhancements:

- OPA policies
- Image scanning
- Runtime security
- Admission controllers
- Policy enforcement
