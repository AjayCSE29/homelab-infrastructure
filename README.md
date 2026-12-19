# Homelab Infrastructure

A distributed, multi-architecture DevOps and infrastructure
engineering environment.

## Architecture

Three independent responsibilities:

- Development workstation: Ryzen laptop
- Primary infrastructure node: Fedora x86-64
- Secondary worker node: Debian ARM64 (Arduino UNO Q)

## Technology Stack

### Infrastructure
- Linux
- Ansible
- Terraform

### Containerization and Orchestration
- Docker
- Docker Compose
- Kubernetes / K3s
- Helm
- Argo CD

### Data Infrastructure
- PostgreSQL
- Apache Kafka
- Valkey

### CI/CD
- Git
- GitHub Actions
- Docker Buildx
- GitHub Container Registry

### Observability
- Grafana
- Prometheus
- Loki
- Tempo
- OpenTelemetry

### Application
- OpenTelemetry Demo (Astronomy Shop)

## Objectives

- Build an automated deployment pipeline.
- Operate heterogeneous x86-64 and ARM64 nodes.
- Deploy and manage distributed applications.
- Establish centralized observability.
- Benchmark infrastructure performance.
- Test failure recovery and reliability.

## Project Status

M1 - Infrastructure Foundation

- [x] Primary node inventory
- [x] Secondary node inventory
- [x] SSH connectivity
- [x] Ansible installed on primary node
- [x] Ansible connectivity to secondary node
- [X] Infrastructure repository deployment
- [X] Initial automated system audit

## Documentation

Architecture, engineering decisions, operational
procedures and benchmark reports are maintained
in this repository.
