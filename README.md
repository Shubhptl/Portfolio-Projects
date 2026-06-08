# Shubham Patel - Portfolio Projects

Welcome to my GitHub portfolio. This repository highlights selected projects focused on Kubernetes, cloud infrastructure, DevOps automation, observability, and site reliability engineering.

---

## Projects

### 1. Zero Trust Service Mesh on Kubernetes using Istio

**Tech Stack:** Kubernetes, Istio, AWS, Prometheus, Grafana, mTLS, SLI/SLO, Distributed Tracing

Built a zero-trust service mesh architecture on Kubernetes using Istio to improve service-to-service security, deployment safety, and platform reliability.

**Key Highlights:**

* Strengthened service-to-service security by implementing STRICT mTLS, identity-based authorization policies, and namespace-level default deny rules.
* Reduced lateral movement risks within the Kubernetes environment using zero-trust networking principles.
* Increased service availability by implementing timeouts, retries, circuit breakers, and outlier detection using Istio traffic policies.
* Enabled zero-downtime deployments through canary routing and weighted traffic splitting.
* Improved real-time visibility by integrating distributed tracing and observability dashboards within the service mesh telemetry pipeline.

**Project Link:**
[View Project](https://github.com/Shubhptl/Kubernetes)

---

### 2. Self-Healing Observability Platform

**Tech Stack:** Kubernetes, Prometheus, Grafana, Alertmanager, Loki, PromQL, Webhooks, SLI/SLO

Designed a Kubernetes-based observability and auto-remediation platform to monitor application health, detect incidents proactively, and reduce manual operational effort.

**Key Highlights:**

* Improved system reliability by monitoring Golden Signals, resource saturation metrics, and application health indicators.
* Developed SLI/SLO-driven Grafana dashboards with real-time error budget and burn rate tracking.
* Reduced MTTR by 40% through webhook-triggered auto-remediation workflows.
* Automated recovery for disk pressure, memory exhaustion, and stuck-service incidents.
* Created alerting strategies to minimize manual intervention and improve operational resilience.


---

### 3. GitOps-Based Cloud Infrastructure Automation

**Tech Stack:** AWS, Terraform, ArgoCD, GitHub Actions, IAM, CI/CD

Architected a PR-driven GitOps platform on AWS using Terraform, ArgoCD, and GitHub Actions to automate infrastructure delivery, reduce configuration drift, and improve cloud governance.

**Key Highlights:**

* Built a GitOps-based infrastructure automation workflow using Git as the single source of truth.
* Managed AWS infrastructure using Terraform and Infrastructure as Code principles.
* Implemented automated drift detection and continuous reconciliation pipelines.
* Restored deleted or misconfigured resources through automated reconciliation workflows.
* Strengthened cloud security using AWS IAM role assumption, least-privilege access controls, and CI/CD workflows.
* Improved auditability and reproducibility through version-controlled infrastructure pipelines.


---

## Contact

**Name:** Shubham Patel
**Location:** Toronto, Ontario
**LinkedIn:** [LinkedIn Profile](https://www.linkedin.com/in/shubhptl/)
