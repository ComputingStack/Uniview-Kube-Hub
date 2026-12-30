# Uniview Kube Hub

**Uniview Kube Hub** is a **100% self-hosted** Kubernetes multi-tenancy, Zero-Trust RBAC, and GPU/AI monetization control plane deployed **inside your own VPC, on-prem data center, or air-gapped enterprise perimeter**. Built for platform teams with DevSecOps Zero trust Access facilitated and Cloud Service Providers (CSPs) needing a complete billing pipeline, it connects to your EKS, AKS, GKE, OpenShift, and bare-metal clusters via an outbound, stateless reverse tunnel with **zero secrets in transit**—giving engineers an unmodified `kubectl` and Headlamp-alternative visual workflow while giving tenants a self-service web console. Engineered with Go, Python, and Node.js, it is built secure for SOC 2 and GDPR, running efficiently with low developer friction and near-zero maintenance.




> **Self-Hosted Enterprise Perimeter Deployment (Not a Hosted SaaS):** Uniview Kube Hub runs entirely on your own infrastructure with zero external SaaS dependencies or outbound cluster telemetry. This repository hosts the deployment manifests, Compose files, and installation artifacts. While the core engine source code is maintained privately, **pre-built production container images are published in a public registry (`computingstack/uniview-kube-hub`) and can be pulled immediately**—with no sign-up, sales gate, or license key required for fleets under **1,000 vCPUs**.

* **Product Overview:** [https://www.computingstack.com/uniview-kube-hub](https://www.computingstack.com/uniview-kube-hub)
* **Documentation:** [https://www.computingstack.com/docs](https://www.computingstack.com/docs)

---

## 🖥️ Console Previews

| Cluster Fleet & Governance Hub | Isolated Tenant Namespace Hub |
| :---: | :---: |
| <img src="./images/cluster-hub.png" alt="Cluster Fleet and Governance Hub" width="100%"> | <img src="./images/namespace-hub.png" alt="Isolated Tenant Namespace Console" width="100%"> |
| *Onboard EKS, AKS, GKE & bare-metal fleets, configure centralized OIDC, and govern RBAC and metering* | *Self-service tenant workspace to launch vLLM/Jupyter GPU pods, KubeVirt VMs, and track live spend* |

---

## 📦 Editions & Free Tier (Up to 1,000 vCPUs)

The exact same self-hosted deployment artifacts in this repository work for local trials, free production fleets, and commercial deployments—with no reinstallation needed when scaling up:

* **Community / Starter Edition (Free):** Full self-hosted production feature set at **zero cost for clusters totaling under 1,000 vCPUs**.
* **Enterprise / CSP Edition (Paid):** Designed for fleets above **1,000 vCPUs** or operators requiring white-label branding, custom billing integrations, and commercial SLAs. Contact [ComputingStack](https://www.computingstack.com) for licensing.

---

## ⚡ Quick Start (Self-Hosted Trial)

Deploy a local instance inside your own environment using Docker Compose (check the [`./Install`](./Install) folder for production manifests and HA setup):

```bash
git clone https://github.com/ComputingStack/Uniview-Kube-Hub.git
cd Uniview-Kube-Hub/Install
docker compose up -d
```

---

## 🏗️ Architecture & How It Works

<p align="center">
  <img src="./images/uniview-arch.jpeg" alt="Uniview Kube Hub Architecture" width="520">
</p>

1. **Decoupled Self-Hosted Auth IDP (Token Factory):** Built on a customized OpenStack Keystone core, the identity engine deploys as a dedicated management service **inside your enterprise network—external to your workload Kubernetes clusters** so target control planes remain untouched. It federates with your existing OIDC provider (Keycloak, Okta, Entra ID) once—issuing short-lived tokens for human engineers and revocable long-lived tokens for CI/CD pipelines like Argo CD or Flux.
2. **Perimeter Kubernetes API Broker:** Runs inside your firewall as a unified gateway in front of all onboarded clusters. It authenticates every call and forwards requests downstream using standard Kubernetes OIDC group and user impersonation headers (`Impersonate-User`, `Impersonate-Group`), enforcing static RBAC boundaries natively without touching `kube-apiserver` flags or sending credentials outside your perimeter.
3. **High-Security, Stateless, Maintenance-Free Tunnel Agent:** Establishes an outbound-only tunnel that hides your internal cluster topology from external exposure—integrating clusters in private networks effortlessly with **zero cluster secrets in transit** and zero credentials ever leaving your perimeter.
4. **3-Stage Private Billing Pipeline:** Collects standard Prometheus metrics across your internal clusters, applies flexible rate cards in a rating engine, and connects to payment gateways for automated invoicing or internal showback.

---

### 🚀 Built for Neoclouds & Sovereign AI Clouds
* **High-Efficiency GPU Sharing:** Pack 1-to-8 GPU workloads, NVIDIA MIG slices, and KubeVirt VMs tightly across shared GPU clusters—maximizing hardware utilization without stranding expensive accelerators in idle silos.
* **Noisy-Neighbor & Compliance Guardrails:** Enforce strict compute, network, and storage boundaries alongside centralized RBAC, audit trails, and one-click revocation to satisfy **SOC 2** and **GDPR** requirements.
* **Decoupled Provisioning & Day-2 Operations:** Bring any cluster provisioned via **Cluster API (CAPI)**, Terraform, or bare-metal automation—separating infrastructure lifecycle from Day-2 multi-tenant onboarding, governance, and billing.

### 🔐 Zero-Trust Access Control & Unmodified CLI
* **Pure Native CLI Experience:** Engineers download a standard `kubeconfig` (with long-lived machine tokens) and keep using unmodified `kubectl`, `virtctl`, and Helm—eliminating custom CLI wrappers (like Teleport `tsh`), repeated OIDC browser loops, and X.509 certificate rotation headaches.
* **Full Streaming & Protocol Support:** Proxies HTTPS, JSON/Protobuf payloads, and persistent WebSockets (`exec`, `logs`, `port-forward`, `noVNC`) across multi-version clusters.
* **Cross-Cluster Federation:** Unify identity, RBAC, and tenant workspaces across distributed bare-metal, private, and cloud Kubernetes clusters from a single control plane.

### 🏢 Agentless Cross-Cluster, Storage & Hybrid Stack Multi-Tenancy
* **Zero In-Cluster Overhead:** Leaves target control planes 100% untouched—no syncer pods, admission webhooks, or custom CRDs to break Kubernetes upgrades.
* **Unified AI Workload Tenancy (Data + GPU + Compute):** Modern AI workloads span more than a single cluster. Bind **Kubernetes namespaces/clusters**, **Ceph storage** (datasets, checkpoints, S3 buckets, PVCs), and **OpenStack VMs/networks** (when bare-metal or legacy VM workloads are needed) into one cohesive tenant workspace.
* **Cross-Cluster Federation Without Silos:** Span a single tenant seamlessly across multiple clusters, regions, or GPU tiers (e.g., shared inference cluster + dedicated training cluster) under one unified RBAC, quota, and billing plane—no per-cluster user duplication.
* **Soft-to-Hard Isolation Continuum:** Graduate tenants effortlessly from shared namespaces to dedicated GPU node pools or full clusters as their AI workloads scale, without changing their workflow or tooling.
* **Parallel Coexistence:** Runs safely alongside existing tools like Rancher or OpenShift with zero cross-interference during migration.


### 🖥️ Unified Console, KubeVirt VMs & Full-Object Management
* **Namespace Hub & Cluster Hub:** Manage both soft multi-tenancy (isolated tenant namespaces on shared clusters) and hard multi-tenancy (dedicated full-cluster access) from a single pane of glass—with one-click sharing and instant access revocation.
* **KubeVirt VM Support via API Broker:** Provision and manage KubeVirt virtual machines directly through the API Broker and Web Console with SSH key management and browser-based **noVNC** consoles.
* **Full Kubernetes Object & WebSocket Coverage:** Complete user and admin consoles covering core and workload resources (`Deployments`, `StatefulSets`, `DaemonSets`, `Jobs`, `CronJobs`, `Services`, `PVCs`) alongside native browser `exec`, live `logs`, and `port-forward` over WebSockets.

### 🌐 CAPI Cluster-as-a-Service & Cross-Cluster Metering
* **Visual Cluster API (CAPI) Lifecycle:** Connect a CAPI management cluster to provision, troubleshoot, auto-onboard, and monetize workload clusters from one UI.
* **Minute-by-Minute GPU, Storage & Resource Metering:** Tracks vCPU, RAM, Ceph storage, and GPU consumption across every cluster using standard Prometheus metrics—displaying both raw resource units and dollar spend.
---

## 🚀 How Uniview Kube Hub Compares

* **vs. vCluster & Capsule (Zero Cluster Bloat):** Enforces tenant isolation externally via API brokering and native RBAC—eliminating nested API servers, syncer pods, webhook bottlenecks, and CRD version skew.
* **vs. Rancher Prime & OpenShift (Zero Lock-In & Tenant UX):** Works across any existing upstream or managed Kubernetes distribution without forcing an opinionated OS/distro, while separating clean self-service tenant workspaces from admin consoles.
* **vs. Teleport (100% Native CLI):** Delivers centralized OIDC SSO and instant global revocation without custom client binaries or short-lived certificate plumbing.
* **vs. OpenCost / Kubecost (Fleet-Wide Quote-to-Cash):** Aggregates multi-cluster GPU and compute usage out of the box with built-in rate cards, invoicing, and payment gateway settlement.
