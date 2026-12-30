## 🚀 Deploying Uniview Kube Hub

**Uniview Kube Hub** runs 100% self-hosted inside your own enterprise perimeter—giving you complete flexibility over where and how you deploy the control plane. Whether you are evaluating on a single virtual machine or rolling out a multi-region Cloud Service Provider (CSP) environment, Uniview supports three deployment topologies:

* **Virtual Machines (VMs):** Deploy rapidly on Linux VMs using Docker Compose or Ansible—ideal for single-node evaluations or multi-node High-Availability (HA) clusters behind HAProxy or Nginx.
* **Bare-Metal Servers:** Run directly on dedicated physical Linux hosts for maximum network throughput, predictable I/O, and high-concurrency API brokering across large GPU and Kubernetes fleets.
* **Inside Kubernetes:** Deploy the Uniview control plane natively onto a management Kubernetes cluster using standard container manifests alongside your existing ingress controller and managed database.

### Choose Your Installation Path

| Deployment Goal | Recommended Architecture | Documentation |
| :--- | :--- | :--- |
| **Evaluation, POC & Lab Testing** | Single Linux VM (4 vCPUs, 8 GB RAM) running Docker Compose + local MySQL/MariaDB | [Quick Start Guide](https://computingstack.com) |
| **Production, Enterprise & CSP Fleets** | 2+ redundant nodes (bare-metal, VM, or Kubernetes) behind a TLS-terminating load balancer with clustered MySQL/Galera | [Production HA & Security Installation Guide](https://computingstack.com) |

> **Production Security & High Availability:** For production environments, always deploy across **two or more redundant nodes** and terminate **HTTPS/TLS** at your load balancer (HAProxy, Nginx, or Kubernetes Ingress) so all web console traffic, `kubectl` API calls, and outbound tunnel agent handshakes are encrypted in transit.
