# Scaling Strategy

## Application Scaling

Horizontal Pod Autoscaler is enabled for:

- Bran
- Hodr

Configuration:

```text
Minimum replicas : 2

Maximum replicas : 10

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
More replicas
```

Current scaling metric:

CPU utilization


---

## Node Scaling

Production enhancement:

Cluster Autoscaler

Flow:

```text
Pods pending
      |
Cluster Autoscaler
      |
Add worker nodes
```

Purpose:

- Prevent pod scheduling failures
- Support increased workloads
- Reduce manual operations


---

## Future Improvements

Future scaling improvements:

- KEDA
- Request based scaling
- Queue based scaling
- Custom metrics scaling
- Event driven autoscaling
