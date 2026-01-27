# Innovate Inc. — Cloud Architecture Design (AWS-first, GCP equivalent included)

**Workload**: React single-page app (SPA) + Flask REST API + PostgreSQL, handling sensitive user data.  
**Goals**: secure-by-default, scalable to millions of users, cost-efficient at low traffic, CI/CD friendly.

This document proposes an **AWS-first** reference architecture using **Amazon EKS** and managed services, and provides a **GCP mapping** (GKE + Cloud SQL) so Innovate Inc. can choose either provider.

---

## 1. Cloud environment structure (accounts / projects)

### AWS (recommended): 4 accounts to start

Use **AWS Organizations** best practices for a multi-account environment to reduce blast radius, improve isolation, and separate billing and access boundaries.

1. **Management / Root**
   - Org management, consolidated billing.
   - Break-glass only; no workloads.
2. **Security**
   - Central security services: CloudTrail org trail, GuardDuty, Security Hub, IAM Access Analyzer, AWS Config.
3. **Shared Services**
   - Central logging/observability tooling (optional at early stage), private container registry policies, DNS zones.
4. **Workloads** (split by environment)
   - **Dev** and **Prod** in separate accounts (minimum); add **Stage** when you have a dedicated pre-prod pipeline.

#### **Why this is “optimal” for a startup**

- You keep the structure small (4 accounts), but still follow the patterns that scale to enterprise.
- Dev is free to experiment; Prod is locked down.
- Costs are easy to attribute per environment.

### GCP equivalent: 3–4 projects

- **org / folder**: `innovate` (root)
- projects:
  - `innovate-shared` (logging, artifacts, DNS)
  - `innovate-dev`
  - `innovate-prod`
  - optional `innovate-security` (if you centralize security controls)

---

## 2. Network design

### AWS VPC layout (per environment)

A VPC per environment/account. Follow EKS networking guidance for VPC/subnet planning and ensure subnets span **at least 2 AZs**.

**Suggested CIDR** (example): `10.20.0.0/16`

**Subnets (3 AZs recommended if the region supports it):**

- **Public subnets** (one per AZ)
  - Internet Gateway attached
  - Public Load Balancer(s) only (ALB/NLB)
- **Private subnets** (one per AZ)
  - EKS worker nodes and pods
  - Outbound via NAT Gateway
- **Isolated / DB subnets** (optional)
  - RDS subnets (no route to IGW)

#### **Ingress and egress**

- Ingress: **ALB Ingress Controller** (or AWS Load Balancer Controller) terminates TLS and routes to services.
- Egress: NAT Gateway + strict egress security groups + optional AWS Network Firewall for later.

### Network security controls (AWS)

- **Private EKS nodes** (no public IPs). Use SSM Session Manager (preferred) or a locked-down bastion.
- **Security groups** as primary micro-perimeter:
  - ALB SG: allow 443 from internet (or CloudFront only).
  - Node SG: allow only from ALB SG to NodePort/target group ports.
  - RDS SG: allow only from node/pod SGs.
- **Kubernetes network policies** (Calico/Cilium) to restrict pod-to-pod traffic.
- **TLS everywhere**:
  - internet → ALB (ACM cert)
  - ALB → pods (mTLS optional later)
  - app → RDS (require SSL)
- **WAF** on the edge (ALB or CloudFront) for OWASP protections.

### GCP networking equivalent

Use **VPC-native** GKE networking best practices, especially if connecting to managed databases with private connectivity.

---

## 3. Compute platform (managed Kubernetes)

### AWS: Amazon EKS

- Control plane is managed by AWS.
- Worker nodes in private subnets.

#### Node groups, scaling, and resource allocation

##### **Start small (low traffic)**

- 1 managed node group (on-demand) across 2–3 AZs
- Instance type example: `m6i.large` (adjust after load tests)
- Minimum 2 nodes (spread across AZs)

##### **Scale up (growth phase)**

- Add a second node group (spot) for stateless workloads.
- Add **Cluster Autoscaler** or **Karpenter** for efficient scaling.
- Use **HPA** (Horizontal Pod Autoscaler) for API pods.

##### **Resource allocation**

- Set pod **requests/limits**.
- Use namespaces for `frontend`, `backend`, `platform`.
- Use PodDisruptionBudgets and readiness/liveness probes.

#### Containerization & deployment workflow

- Build two container images:
  - `innovate-api` (Flask)
  - `innovate-web` (React: either static + Nginx container, or deploy static assets to S3 + CloudFront)
- Image registry:
  - **AWS ECR** (private)
- Release strategy:
  - GitOps preferred: **Argo CD** watches a `deploy` repo or a folder in this repo.
  - Progressive delivery optional later: Argo Rollouts / canary.

#### **CI/CD (baseline)**

1. PR → run tests + security scans.
2. Main branch merge → build images → push to registry → update deployment manifests (or tag image) → ArgoCD sync.

---

## 4. Database (PostgreSQL)

### AWS recommendation: Amazon RDS for PostgreSQL (Multi-AZ)

#### **Why**

- Managed backups and point-in-time recovery.
- Managed Multi-AZ option for higher availability.

RDS supports automated backups and **point-in-time recovery (PITR)** during the configured retention window.

#### **High availability**

- Use **Multi-AZ** deployment (synchronous standby) for production.
- Keep DB in private/isolated subnets with SG-only access.

#### **Backups**

- Enable automated backups (7–35 days depending on requirements).
- Use AWS Backup for centralized backup policies if desired.

#### **Disaster recovery**

- *Baseline*: daily snapshots + PITR; infra rebuild via IaC.
- *Enhanced*: cross-region read replica / snapshot copy + tested restore runbook.

### GCP equivalent: Cloud SQL for PostgreSQL

Cloud SQL is Google’s fully managed relational database service for PostgreSQL.
For GKE → Cloud SQL private connectivity, Google documents the requirements (VPC-native clusters, etc.).

---

## 5. High-level diagram (HDL)

### AWS reference (Mermaid)

```mermaid
flowchart TB
  U[Users] --> CF["CloudFront CDN (optional)"]
  CF --> WAF[WAF]
  WAF --> ALB["ALB Ingress (TLS)"]

  subgraph AWS_Account["AWS Account: Workload (Prod)"]
    subgraph VPC[VPC: 10.20.0.0/16]
      subgraph Public["Public Subnets (3 AZs)"]
        ALB
      end
      subgraph Private["Private Subnets (3 AZs)"]
        EKS[EKS Cluster]
        API[Flask API Pods]
        WEB["React (Nginx) Pods"]
      end
      subgraph DB[Isolated DB Subnets]
        RDS[(RDS PostgreSQL Multi-AZ)]
      end
      EKS --> API
      EKS --> WEB
      API --> RDS
    end
  end

  CI["CI/CD (GitHub Actions)"] --> ECR[ECR]
  CI --> Argo[Argo CD]
  ECR --> EKS
  Argo --> EKS

  Secrets[Secrets Manager] --> EKS
  Logs[CloudWatch/Prometheus] --> EKS
```

A copy of this diagram is also in `architecture.mmd`.

---

## 6. Security checklist (pragmatic, startup-friendly)

### **Identity & access**

- SSO (AWS IAM Identity Center / GCP IAM), MFA required.
- Least privilege: separate roles for CI, platform, developers.
- Short-lived access tokens; no long-lived keys in CI.

### **Cluster hardening**

- Private nodes; restrict API server access.
- Pod security standards + admission controls (Kyverno/Gatekeeper) when you mature.
- Secrets via External Secrets Operator (Secrets Manager) or Sealed Secrets.

### **Data protection**

- Encrypt at rest (EBS, RDS, ECR) with KMS.
- Encrypt in transit (TLS).
- Tokenize/avoid storing unnecessary sensitive data.

### **Observability & audit**

- Central CloudTrail logs in Security account.
- Application logs + metrics + traces (OpenTelemetry) to a central backend.

---

## 7. Cost strategy (start small, scale safely)

- Dev cluster: 1–2 small nodes + autoscaling.
- Prod: baseline on-demand node group + additional spot node group for stateless workloads.
- Use HPA + cluster autoscaling to avoid idle capacity.
- Prefer managed services (RDS/Cloud SQL) over self-managed DB.

---
