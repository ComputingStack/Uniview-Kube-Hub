# Uniview Kube Hub

**Uniview Kube Hub** is a zero-overhead Kubernetes multi-tenancy and Zero-Trust access control platform. Built for enterprise platform teams and Cloud Service Providers (CSPs), it pairs an unmodified `kubectl` developer workflow with dual User/Admin consoles, cross-cluster metering, and automated GPU/Kubernetes billing.

This repository hosts the public deployment artifacts, manifests, and utilities needed to install, evaluate, and run Uniview Kube Hub in production.

* - Product page: https://www.computingstack.com/kubernetes-hub
* - Documentation: https://www.computingstack.com/docs/docs/kubehub/


## 📦 Editions & Licensing (Free Under 1,000 vCPUs)

Use the exact same deployment artifacts in this repository for evaluation trials, free production clusters, and large commercial fleets—**no reinstallation required when upgrading**:

* **Starter / Community Edition (Free):** Full production features included at **zero cost for fleets under 1,000 vCPUs**. Ideal for startups, internal platform teams, and proof-of-concept trials.
* **Enterprise / CSP Edition (Paid):** Built for deployments **exceeding 1,000 vCPUs** or organizations requiring commercial SLAs, custom branding, and dedicated engineering support. [Contact ComputingStack](https://computingstack.com) to obtain a commercial license key.

## ⚡ Quick Start (30-Second Local Trial)

Spin up a local instance of Uniview Kube Hub in seconds using Docker Compose:

```bash
git clone https://github.com/ComputingStack/Uniview-Kube-Hub.git
cd Uniview-Kube-Hub/quickstart
docker compose up -d
```

For production high-availability deployments, custom OIDC setup, and cluster onboarding instructions, see the [Installation Directory](./Install) or our [Official Documentation](https://computingstack.com).


## 🏗️ Architecture Overview

<p align="center">
  <table align="center" style="border: 1px solid #d0d7de; border-radius: 6px; padding: 10px;">
    <tr>
      <td>
        <img src="./images/uniview-framework.svg" alt="Uniview Framework" width="450">
      </td>
    </tr>
  </table>
</p>

## 🎯 Purpose-Built to Eliminate Legacy Bottlenecks

Engineered on cloud-native standards and Zero-Trust principles, Uniview Kube Hub removes the heavy cluster agents, CLI wrappers, and operational drift common in traditional Kubernetes management tools.

### 🔐 Access Control & RBAC Improvements

* **100% Native CLI Workflow:** Eliminates proprietary wrappers (like Teleport `tsh`) and clunky OIDC login loops—developers keep standard `kubectl`, `virtctl`, and Helm workflows with zero extra binaries.
* **Full Protocol & Streaming Support:** Battle-tested API broker supports HTTPS, persistent WebSockets (`exec`, `logs`, `port-forward`, `virtctl`), JSON/Protobuf payloads, and multi-version Kubernetes APIs.
* **Self-Service Machine Tokens:** Replaces fragile custom glue scripts with an **Enterprise Token Factory** that issues purpose-scoped CI/CD tokens with configurable lifespans, issuer accountability, and instant revocation.
* **Zero X.509 / PKI Plumbing:** Delivers browser-based OIDC/SSO out of the box without manual client-certificate minting or rotation overhead.
* **Instant Onboarding & Global Revocation:** Grant or revoke user access across hundreds of clusters in one click, backed by centralized audit trails for SOC 2 and GDPR compliance.

### 🏢 Comprehensive Multi-Tenancy Improvements

* **Zero In-Cluster Footprint:** External, agentless broker design installs zero pods, sidecars, or custom CRDs on your target clusters—leaving control planes 100% native and upgrade-safe.
* **Both Soft & Hard Multi-Tenancy:** Supports namespace-level grouping (like Capsule) and dedicated cluster isolation (like vCluster) in a single control plane without syncer bottlenecks.
* **Unblocked Workloads & CRDs:** Because no resource-syncing layer sits inside your clusters, workloads like **KubeVirt VMs**, **Knative**, and **NVIDIA GPU operators** run natively.
* **Dual End-User & Admin Consoles:** Gives tenants a clean, self-service workspace console separate from cluttered cluster-admin views.
* **Built-In Metering & Quote-to-Cash Billing:** Aggregates cross-cluster Prometheus metrics out of the box with rate cards, invoicing, and payment gateway integration.

## 🚀 How Uniview Compares

* **vs. vCluster (Zero Cluster Bloat):** Delivers isolated tenant workspaces and dedicated node mapping without nested API servers, syncer pods, or CRD version-skew blockers.
* **vs. Rancher Prime (Zero Lock-In):** Connects to any existing EKS, AKS, GKE, CAPI, or bare-metal cluster without forcing a proprietary Kubernetes distribution, while adding an end-user tenant console.
* **vs. Teleport (Unmodified UX):** Provides centralized OIDC SSO and instant revocation without custom CLI binaries or short-lived certificate headaches for CI/CD automation.
* **vs. Capsule (Pure Upstream Compatibility):** Enforces tenant boundaries externally without in-cluster webhooks or API interception that lag behind new Kubernetes features.

