# Uniview Kube Hub

Uniview Kube Hub is comprehensive multi-tenant and access control Kubernetes platform that enables enterprise to share Kubernetes infrastures within the organization or to external clients easily and consistently.  Paired with syntax-rigorous Kubernetes Dashboards, cross-cluster metering, and integrated billing, it is an elegant, practical, and modern platform that turns raw Kubernetes, bare-metal, and GPU clusters into business-ready services.
The current repo is for public pullable artifacts and utilities for successful deploy, manage, and customize of Uniview Kube Hub.  It complements the official documentation of Uniview official website below. 

For further details, refer to: 
- Product page: https://www.computingstack.com/uniview-kube-hub
- Documentation: https://www.computingstack.com/docs/docs/kubehub/


## 🏗️ Quick Architecture Conception of Uniview Kube Hub
The quick architecture view of Uniview Kube Hub:

<p align="center">
  <table align="center" style="border: 1px solid #d0d7de; border-radius: 6px; padding: 10px;">
    <tr>
      <td>
        <img src="./images/uniview-framework.svg" alt="Uniview Framework" width="450">
      </td>
    </tr>
  </table>
</p>


## 🎯 Purpose-Built to Avoid Known Flaws

Uniview Kube Hub is built on proven cloud-native standards and modern zero-trust architecture, engineered specifically to eliminate the operational overhead, security gaps, and architectural compromises found in legacy Kubernetes management and multi-tenancy tools.

### 🔐 Access Control & RBAC Improvements

> | Market Challenges | The Uniview Kube Hub Solution |
> | :--- | :--- |
> | **Complicated CLI & login friction** *(Teleport `tsh`, Rancher, Capsule)* | Seals auth complexity inside the API broker and token lifecycle—preserving 100% native `kubectl` workflows with zero extra binaries or in-place impersonation. |
> | **Incomplete protocol & streaming support in access proxies** *(Teleport, vCluster on `virtctl`, WebSockets)* | Engineered with a thoroughly tested API broker supporting full HTTPS, persistent WebSockets (`exec`, `logs`, `port-forward`, `virtctl`), JSON/Protobuf data formats, and multi-version Kubernetes APIs. |
> | **Rough support for machine access (e.g. CI/CD) lacking purpose-built fluency, driving up in-place engineering costs** | Provides a purpose-built, self-service machine token workflow with scoped permissions, automated rotation, and instant revocation—eliminating custom glue scripts and ongoing DevOps maintenance. |
> | **Complex X.509 & PKI setups requiring heavy infrastructure (e.g. a K8s cluster) and rough UX** | Eliminates manual client-certificate generation and custom PKI plumbing—delivering clean, browser-driven OIDC/SSO access out of the box alongside an **Enterprise Token Factory** that issues purpose-scoped static machine tokens with configurable lifespans and immediate revocation, and accoubtabe to the issuers. |
> | **Abstract, clunky user onboarding and manual access setup** *(Rancher Auth)* | Simplifies user onboarding and tenant access delegation into a fluent, one-click workflow with instant revocation across hundreds of clusters. |
> | **Deeply modified user experience** *(proprietary wrappers & custom flows)* | Preserves a 100% generic, upstream-identical Kubernetes workflow across `kubectl`, Helm, and CI/CD pipelines so developers face zero learning curve. |
> | **Insecure subject cluster integration** *(observed in KCP & proxy tools)* | Reinforced with centralized OIDC/SSO, scoped session boundaries, and 100% audit traceability for SOC 2 and GDPR compliance. |
> | **Narrow, single-purpose access tools with limited platform scope** *(point-solution proxies & CLI wrappers)* | Built on a zero-trust access control foundation that naturally and optionally extends into **Comprehensive Multi-Tenancy**, developer workspaces, application portfolios, self-service consoles, and other high-demand enterprise capabilities as you grow. |



### 🏢 Comprehensive Multi-Tenancy Improvements

> | Market Challenges | The Uniview Kube Hub Solution |
> | :--- | :--- |
> | **Bloated in-cluster agents & control planes** *(vCluster, Capsule)* | External, agentless architecture leaves zero footprint or CPU/memory drain on workload clusters. |
> | **High Total Cost of Ownership (TCO) & maintenance burden** | Eliminates per-cluster control plane upgrades, agent troubleshooting, and ongoing infrastructure overhead—keeping Day-2 operations lean and sustainable. |
> | **Lengthy setup & disruptive integration** | Plug-and-play onboarding connects to existing clusters in minutes with nothing to install, modify, or restart on your target clusters. |
> | **New services & CRDs blocked** *(vCluster sync limitations)* | Uses zero resource-syncing layers—allowing workloads like **KubeVirt VMs**, **Knative**, and GPU operators to run natively without friction. |
> | **Missing native multi-cluster & billing readiness** *(Capsule, vCluster, OpenCost)* | Supports multi-cluster fleet sharing, cross-cluster Prometheus metering, and integrated payment gateways out of the box. |
> | **Supports only ene either Soft or Hard Multi-Tenancy, barely both** *(Capsule soft-only vs. vCluster hard-only)* | Comprehensive both **soft multi-tenancy** (namespace & user grouping) and **hard multi-tenancy** (dedicated cluster sharing) in a single platform. |
> | **Admin-heavy UIs lacking a single-pane, user-oriented deep console** *(Rancher, vCluster)* | Delivers a dedicated, syntax-rigorous **User Console** alongside the Admin Console—giving tenants full Kubernetes object depth, dynamic cluster views, and guided workflows without infrastructure clutter. |
> | **Lack of cross-cluster identity, making business scaling difficult** | Provides a unified global identity layer across hundreds of clusters—allowing internal teams and external clients to authenticate once and scale seamlessly across fleets. |

## 🚀 Why Uniview Kube Hub
Uniview has many unique features that make it a good option for different use cases. 

If you like how **vCluster** helps share a cluster within an organization, but worry that its **bloated in-cluster objects** make production env hard to maintain, **Uniview Kube Hub** is the ideal alternative. Uniview introduces **zero overhead**—requiring **no binaries or pods to run**—and relies only on a fraction of static tenant policies. It is natively high available for production workload, seamlessly shares namespaces and enables **dedicated nodes** to eliminate **noisy-neighbour** issues. For users requiring custom operators or cluster level permission, Uniview is a mutli-cluster platform that can securely grant user to access a cluster  for the purpose.

If you like how **Rancher Prime** manages many clusters, hundreds of users, dozens of tenant, through a single broker and unified sign-in, but worry about its **massive overhead and complexity**, Uniview is the perfect alternative. Rancher Prime was originally designed for an end-to-end ecosystem tailored to its own Kubernetes distribution (**RKE2**) and provisioning system. If you are concerned that your custom provisioning engine—whether **CAPI** or another tool—cannot be easily integrated into Rancher Prime, Uniview fits right in. Uniview Kube Hub works with any **"Bring Your Own Cluster" (BYOC)**  and **"Bring Your Own Ecosystem"** model and any existing provisioning engine. It is not designed to replace your infrastructure; instead, it seamlessly complements your existing ecosystem. Furthermore, you will find Uniview’s access control to be far more effective, scalable, and repeatable as a **Tenant-as-a-Service** model compared to Rancher Prime, which relies on **internal tenancy** across separate target clusters and struggles to scale to a huge user base.

If you like how **Teleport** manages access to multiple clusters with a single sign-in and a decoupled architecture, but worry that Teleport’s **short-lived access certificates** may break standard ecosystem workflows—such as **machine-based authentication**—Uniview Kube Hub is an excellent alternative. If you also feel Teleport lacks a true platform experience for user management, cost optimization, and service support, Uniview fills that gap. It is designed **natively for Kubernetes** and securely satisfies access requirements for both **humans and machines** across hundreds of clusters.

If you like how **Capsule** implements tenant grouping and uses an API proxy to route and vet user requests, but worry that its **complex kubectl setup** alters native Kubernetes behavior, Uniview Kube Hub is the best alternative. You may also be concerned that Capsule remains a **CNCF Sandbox** project after many years, introducing investment uncertainty. Uniview delivers the same tenant grouping capabilities but handles them **externally outside of the cluster**. It provides a generic, **upstream Kubernetes user experience** with minimal modifications, making the platform layer completely transparent to the user. Uniview relies exclusively on **CNCF-graduated artifacts** and proven, primitive technologies rather than unproven sandbox techniques.

If you like the enterprise-grade management provided by **Rancher Prime** or the **OpenShift OIDC** management framework, but realize that don't have granular namespace management with global access, Uniview is the perfect alternative. Uniview allows you to manage infrastructure cleanly at **both the cluster level and the namespace level** simultaneously. For shared clusters, **namespace-level resource access control** in Uniview is a first-class feature, delivering identical elite management capabilities across any boundary you define.

If you like vCluster, or Capsule tenancy implementation, but also aware the syncer and API interception may not naturally supports all services, until the vendor gets their development roadmap, Uniview Kube Hub can be an ideal pattern, as it respect the cluster integrity, and doesn't have syncer etc that may not work with certain service or new services. 

For cloud service providers, Uniview has comprehensive features out of box ready for selling namespace level resource, node level or a cluster level, user onboarding from public, invoice and payment gateway and public facing user consoles etc. 

## 🚀 Get Started & Connect

**Uniview Kube Hub** bridges a critical market gap with refined zero-trust access control and comprehensive multi-tenancy. While stitching together an equivalent stack from fragmented open-source tools is possible, achieving production usability and enterprise compliance often takes months—or even years—of complex engineering. Uniview Kube Hub delivers a proven, out-of-the-box foundation ready for the majority of enterprise and CSP use cases, giving you the agility to build your differentiation and lead in your market.

* **Request a Demo, Trial, or Partnership:** Reach out to our team at [ComputingStack Contact](https://www.computingstack.com/contact) (or call us ) for quotes, live walkthroughs, or consultancy.
* **Questions & Feedback:** Open an issue or start a discussion right here in this repository—our engineering team responds promptly.
