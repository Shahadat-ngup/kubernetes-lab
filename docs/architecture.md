# Architecture

## Current target

A single Linux VM runs Docker and a k3d cluster. The cluster contains three server containers and two agent containers only when the VM can support them. The initial implementation will begin smaller and scale after resource measurements.

```text
Internet or local client
          |
       Ingress
          |
       web / api
          |
   worker -- Redis -- PostgreSQL
          |
 Prometheus / Grafana / Alertmanager / Loki
```

## Reliability boundaries

The application will use multiple replicas for stateless services, health probes, rolling updates, resource limits, and disruption budgets. PostgreSQL and Redis will have explicit backup, persistence, and recovery documentation.

The VM remains a single failure domain. Node replication in k3d demonstrates Kubernetes scheduling and recovery mechanics, but does not provide physical host high availability.

## Evidence to collect

- Cluster and node status
- Successful rolling deployment
- Pod recovery after deletion
- Failed release and rollback
- Alert firing and resolution
- Backup restoration
- Resource usage under load
- Incident notes with impact, detection, root cause, and corrective action
