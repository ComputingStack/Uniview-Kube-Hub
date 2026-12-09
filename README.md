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

## 🚀 Why Uniview Kube Hub?

Uniview Kube Hub delivers lightweight multi-tenancy, unified fleet management, and native access control without the operational overhead, ecosystem lock-in, or cluster modifications of traditional platforms.

### Zero-Overhead Multi-Tenancy (vs. vCluster)
Need **vCluster-style** cluster sharing across your organization without **bloated in-cluster objects** making production hard to maintain? **Uniview Kube Hub** delivers that capability natively with zero cluster bloat:
* **Zero in-cluster overhead:** Requires **no binaries or pods to run**, relying only on a fraction of static tenant policies.
* **Production-ready isolation:** Natively high-available for production workloads, seamlessly sharing namespaces while enabling **dedicated nodes** to eliminate **noisy-neighbour** issues.
* **Flexible cluster-level access:** Safely grants cluster-level permissions within a multi-cluster architecture for teams requiring custom operators.

### Zero-Lock-In Fleet Management (vs. Rancher Prime)
Want to manage many clusters, hundreds of users, and dozens of tenants through a single broker and unified sign-in like **Rancher Prime**, without **massive overhead, complexity, and ecosystem lock-in**? **Uniview Kube Hub** fits right into your existing stack:
* **Bring Your Own Cluster & Ecosystem (BYOC):** Unlike Rancher Prime—which is built around its own Kubernetes distribution (**RKE2**) and provisioning system—Uniview seamlessly complements any existing infrastructure or provisioning engine (including **CAPI**) without replacing it.
* **Scalable Tenant-as-a-Service:** Uses externalized, repeatable access control rather than managing **internal tenancy** across separate target clusters, scaling effortlessly to massive user bases.
* Unlike Rancher Prime is administrator oriened Console, Uniview provides both end user(tenant) console and administrator console, that makes it ideal for infrastructure providers too.

### Unmodified Access Control (vs. Teleport)
Looking for **Teleport-style** decoupled multi-cluster access with single sign-in, without **short-lived access certificates** breaking standard ecosystem workflows like **machine-based authentication**? **Uniview Kube Hub** keeps your workflows completely intact:
* **Zero `tsh` or custom CLI friction:** Unlike Teleport's `tsh` kubeconfig dependencies, Uniview delivers a **totally unmodified, native Kubernetes experience** for both human and machine access across hundreds of clusters.
* **Complete platform experience:** Fills the gap beyond raw connectivity with built-in user management, cost optimization, and service support.

### Pure Upstream Compatibility (vs. Capsule & Sync-Based Tools)
Need **Capsule-style** tenant grouping without **complex `kubectl` setups, syncers, or API interception** altering native Kubernetes behavior and lagging behind new services? **Uniview Kube Hub** protects your cluster integrity:
* **Externalized control plane:** Handles tenant grouping **outside the cluster** with no syncers or API proxies that break compatibility with existing or newly released services while waiting on a vendor's roadmap.
* **Transparent upstream UX:** Provides a generic, **upstream Kubernetes user experience** with no modifications so the platform layer remains invisible to end users.
* **Battle-tested foundation:** Relies exclusively on **CNCF-graduated artifacts** and proven primitives rather than **CNCF Sandbox** projects that carry long-term investment uncertainty.

### Granular Cluster & Namespace Governance (vs. Rancher Prime & OpenShift OIDC)
Want the enterprise-grade management of **Rancher Prime** or **OpenShift OIDC**, plus **granular namespace management with global access**? **Uniview Kube Hub** treats every boundary as a first-class citizen:
* **Dual-level control:** Manage infrastructure cleanly at **both the cluster level and the namespace level** simultaneously.
* **First-class namespace RBAC:** Delivers identical enterprise-grade resource access control across shared cluster namespaces and dedicated clusters alike.

### Full Dashboard & Advanced Application Console: Serverless, KubeVirt VMs, and Beyond
Uniview provides a single pane of glass for managing all Kubernetes objects, paired with critical add-ons like Serverless, KubeVirt VMs, and a built-in noVNC console—delivering a complete, enterprise-ready platform.  It also delivers Pod-as-a-Service with rapid GPU workload provisioning—empowering AI developers to deploy instantly without mastering Kubernetes DevOps—for a complete, enterprise-ready platform.


### Built-In Monetization for Cloud Service Providers
Launching a commercial Kubernetes service? **Uniview Kube Hub** ships out of the box with everything needed to package and sell infrastructure at the **namespace, node, or cluster level**—including public user onboarding, self-service user consoles, invoicing, and payment gateway integration.


## 🚀 Get Started & Connect

**Uniview Kube Hub** bridges a critical market gap with refined zero-trust access control and comprehensive multi-tenancy. While stitching together an equivalent stack from fragmented open-source tools is possible, achieving production usability and enterprise compliance often takes months—or even years—of complex engineering. Uniview Kube Hub delivers a proven, out-of-the-box foundation ready for the majority of enterprise and CSP use cases, giving you the agility to build your differentiation and lead in your market.

* **Request a Demo, Trial, or Partnership:** Reach out to our team at [ComputingStack Contact](https://www.computingstack.com/contact) (or call us ) for quotes, live walkthroughs, or consultancy.
* **Questions & Feedback:** Open an issue or start a discussion right here in this repository—our engineering team responds promptly.

Other Resources:
Visit Uniview Kube Hub official pages: https://www.computingstack.com/uniview-kube-hub
