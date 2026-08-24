# ReliableShop Platform

A production-style Kubernetes operations lab built on one Linux VM with k3d.

The goal is to practice the operational responsibilities expected from a DevOps / SRE engineer: Linux administration, Docker, Kubernetes, automation, CI/CD, observability, data recovery, and incident response.

## Lab constraints

- One VM
- 4 GB RAM
- 29 GB disk
- k3d will simulate multiple Kubernetes nodes
- This is a lab, not physically redundant production infrastructure

Because all k3d nodes share one VM, kernel, disk, and failure domain, this project will document simulated high availability honestly. A later stage can repeat the design across separate VMs.

## Planned platform

- `web`: stateless frontend
- `api`: HTTP service
- `worker`: background job processor
- Redis: cache and queue
- PostgreSQL: persistent application data
- Traefik or NGINX Ingress: HTTP routing and TLS
- Prometheus, Grafana, and Alertmanager: metrics and alerting
- Loki: lightweight centralized logging for this VM
- Argo CD: GitOps deployment
- Ansible: VM and dependency automation
- GitHub Actions: test, build, scan, and publish pipeline

## Repository layout

```text
apps/             Application source and Dockerfiles
charts/           Helm charts
clusters/         k3d cluster configuration
deploy/           Kubernetes base manifests and environment overlays
docs/             Architecture, runbooks, and lab evidence
gitops/            Argo CD application definitions
infrastructure/   Ansible automation for the VM
observability/    Dashboards, alerts, and monitoring configuration
```

## Stages

1. Build and document the VM foundation.
2. Create the k3d cluster and verify node networking.
3. Containerize and deploy the application.
4. Add production workload controls and ingress.
5. Add CI/CD and GitOps.
6. Add monitoring, dashboards, logs, and alerts.
7. Add backups, restore tests, security controls, and failure drills.
8. Publish evidence and repeat the design on separate VMs when possible.

## Resource policy

This lab must remain usable on a 4 GB VM. Components will be added progressively. Heavy services such as Elasticsearch will not be installed by default; Loki is the initial logging choice. Every workload should define CPU and memory requests and limits.

## First milestone

The first milestone is repository initialization and a reproducible directory layout. No cluster changes are made by this commit.
