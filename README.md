# SRE Learning Lab Dynamic & Continuous Labs.

[![week-12 CI](https://github.com/Chrisstilez/sre-learning-lab/actions/workflows/week-12-ci.yml/badge.svg)](https://github.com/Chrisstilez/sre-learning-lab/actions/workflows/week-12-ci.yml)

A hands-on, 17-week Site Reliability Engineering programme run on local Kubernetes (Kind) clusters. It covers how I schedule, secure, observe, provision, package, ship and troubleshoot workloads. Each week is a self-contained lab with its own README: what I built, the commands, and what I learned.

Built alongside my day job as a Cloud Core Design Engineer (Kubernetes on Ericsson CCD, telco-grade 5G core).

## Stack

Kubernetes (Kind) · Terraform · Ansible (roles, Vault) · Helm · Docker · Prometheus · Grafana · Loki/Promtail · Linkerd · NGINX Ingress · Python (Flask) · Bash · Make

## Highlights

| Lab | What it demonstrates |
|-----|----------------------|
| [Week 10 — Full stack](week-10-full-stack) | `make all` provisions a Kind cluster with **Terraform** (dynamic worker nodes), configures it with **Ansible** roles (Vault-encrypted secrets), and deploys apps plus Prometheus/Grafana via **Helm**. `make destroy` tears it all down. |
| [Week 12 — CI/CD](week-12-cicd) | Four-stage pipeline: test → build (image tagged with git SHA) → push → rolling deploy with readiness probes. A deliberately broken build is stopped at the test stage. Layer caching cut builds from 25s to 2.6s. |
| [Week 14 — Observability](week-14-observability) | All three pillars: Prometheus metrics, Loki/Promtail logs (LogQL), and 5 custom Prometheus alert rules across 3 groups. |
| [Week 13 — Service mesh](week-13-service-mesh) | Linkerd with automatic mTLS, golden metrics (success rate, RPS, P50/P95/P99), and a canary rollout via traffic splitting. |
| [Week 17 — Troubleshooting](week-17-troubleshooting) | Broken-cluster challenges across 5 core failure categories, including CrashLoopBackOff and "Running isn't healthy". |

## All labs

| # | Lab | Focus |
|---|-----|-------|
| 01 | [Multi-node scheduling](week-01-multi-node-scheduling) | 3-node Kind cluster, nodeSelector, affinity/anti-affinity, pod spreading |
| 02 | [ConfigMaps & Secrets](week-02-configmaps-secrets) | Env/file config, mounted ConfigMap hot reload |
| 03 | [StatefulSets & storage](week-03-statefulsets-storage) | PostgreSQL StatefulSet, persistent volumes |
| 04 | [Networking](week-04-networking) | Services, NGINX Ingress path routing, NetworkPolicy |
| 05 | [RBAC & security](week-05-rbac-security) | Namespaced Roles, ServiceAccounts, non-root / read-only containers |
| 06 | [Observability](week-06-observability) | Prometheus + Grafana via Helm, custom app metrics |
| 07 | [Ansible fundamentals](week-07-ansible-fundamentals) | Idempotent playbooks, cluster rebuild |
| 08 | [Ansible + Kubernetes](week-08-ansible-kubernetes) | 5-role project, Vault secrets, one-command deploy |
| 09 | [Terraform](week-09-terraform) | Full init/plan/apply/destroy lifecycle, variables, outputs |
| 10 | [Full stack](week-10-full-stack) | Terraform + Ansible + Kubernetes, Makefile orchestration |
| 11 | [Helm](week-11-helm) | Chart from scratch, dev/prod values, upgrade and rollback |
| 12 | [CI/CD](week-12-cicd) | Test → build → push → deploy pipeline |
| 13 | [Service mesh](week-13-service-mesh) | Linkerd mTLS, traffic split canary |
| 14 | [Observability II](week-14-observability) | Loki/Promtail logging, alert rules |
| 15 | [Cluster admin](week-15-cluster-admin) | Control-plane internals, static pods, etcd backup, drain/uncordon |
| 16 | [Resource management](week-16-resource-management) | ResourceQuota, LimitRange, PriorityClass preemption, PDBs, HPA |
| 17 | [Troubleshooting](week-17-troubleshooting) | Failure-diagnosis challenges |
| — | [Grafana upgrade](grafana-upgrade-lab) | Helm-based Grafana upgrade with rollback validation |

## Running a lab

Requirements: Docker, Kind, kubectl, and per lab Helm, Terraform or Ansible. Each lab's README has its exact commands.

> Credentials in these labs (e.g. `secret.yaml`) are throwaway demo values for local clusters only. Ansible secrets are Vault-encrypted.
