# Minecraft Infrastructure Platform

A production-style Minecraft server deployment built as a DevOps learning project.

## Architecture

- Oracle Cloud Infrastructure
- Ubuntu 24.04 ARM64
- Terraform
- Ansible
- Docker
- Docker Compose
- GitHub Actions
- Prometheus
- Grafana
- OCI Object Storage

## Goals

- Infrastructure as Code
- Automated server configuration
- Containerized Minecraft server
- CI/CD deployment
- Monitoring and observability
- Automated backups
- Disaster recovery
- Secure remote administration

## Architecture

```text
GitHub
   │
   ▼
GitHub Actions
   │
   ├── Terraform
   │
   └── Deployment
          │
          ▼
     OCI Compute
          │
          ▼
       Docker
          │
          ▼
     Minecraft
          │
     ┌────┴────┐
     ▼         ▼
Monitoring   Backups
