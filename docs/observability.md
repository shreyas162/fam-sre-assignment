# Observability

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

Architecture:

```text
bran + hodr
      |
OTEL Collector
   /         \
Chronosphere  Splunk
```

---

## Metrics Collection

Application metrics:

- Request count
- Error rate
- Latency
- HTTP 5xx
- Request duration

Infrastructure metrics:

- CPU utilization
- Memory utilization
- Pod restart count
- Node utilization

Purpose:

- Capacity planning
- Performance analysis
- Failure detection

---

## Logging

Logs collected:

Application:

- Request logs
- Error logs
- Runtime logs

Infrastructure:

- Container logs
- Kubernetes events
- Pod failures

Flow:

```text
Applications
      |
OTEL Collector
      |
Splunk
```

---

## Alerting Strategy

Alerts:

CPU:

```text
CPU > 80%
```

Memory:

```text
Memory > 85%
```

Application:

```text
Increased latency

HTTP 5xx threshold breach

Pod restart threshold
```

