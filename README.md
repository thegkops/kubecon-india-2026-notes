# KubeCon + CloudNativeCon India 2026 — Takeaways

**Event:** KubeCon + CloudNativeCon India 2026 · Mumbai  
**Attendee:** [Gaurav Kumar](https://thegkops.github.io) — Cloud Architect & Platform Engineering Leader  
**Sessions covered:** 12 sessions across 2 days

> Personal takeaways, action items, and architecture notes from sessions attended. Focused on AI infrastructure, platform engineering, cost visibility, networking, and security.

---

## Sessions

| # | Topic | Key Tools |
|---|---|---|
| 1 | [AI/LLM Inference Reference Architecture](#1-aillm-inference-on-kubernetes--reference-architecture) | llm-d, vLLM, KAITO, Volcano, Fluid |
| 2 | [KitOps — ML Model Packaging](#2-kitops--ml-model-packaging-as-oci-artifacts) | KitOps, OCI, ECR |
| 3 | [Real-World Scale: ICC T20 WC 2026](#3-real-world-scale-icc-t20-wc-2026--72-million-fans) | KEDA, Envoy, OpenTelemetry |
| 4 | [OpenCost + VictoriaMetrics](#4-opencost--victoriametrics--kubernetes-cost-visibility) | OpenCost, VictoriaMetrics, Grafana |
| 5 | [AI Agent Architecture](#5-ai-agent-architecture--self-contained-vs-hub-and-spoke) | DuckDB, chDB |
| 6 | [Knative — Serverless with Zero Traffic Loss](#6-knative--serverless-on-kubernetes-with-zero-traffic-loss) | Knative Serving, Eventing |
| 7 | [Network Isolation with NGINX](#7-network-isolation-with-dedicated-nginx-ingress-controller) | NGINX Ingress |
| 8 | [Cilium — eBPF Networking](#8-cilium--ebpf-powered-networking-security--observability) | Cilium, Hubble, WireGuard |
| 9 | [Motorola Solutions — Life-Critical Workloads](#9-motorola-solutions--life-critical-workloads-at-scale) | Cilium, Kyverno, KEDA, ArgoCD |
| 10 | [LitmusChaos — Chaos Engineering](#10-litmusChaos--chaos-engineering-in-production) | LitmusChaos |
| 11 | [Kyverno — Policy as Code](#11-kyverno--policy-as-code) | Kyverno |
| 12 | [Kubestronaut Certification Path](#12-kubestronaut-certification-path) | CKA, CKS, CKAD |

---

## 1. AI/LLM Inference on Kubernetes — Reference Architecture

A complete reference architecture for running LLM workloads on Kubernetes was presented with two cluster types:

**Fabric Cluster** (control + orchestration): ArgoCD, Helm, cert-manager, OpenBao, Grafana, Prometheus, CloudWatch

**GPU Cluster** (inference, 100+ GPUs):
- **vLLM** — open-source LLM inference engine
- **TRT-LLM** — TensorRT-optimised inference for NVIDIA GPUs
- **llm-d** — Kubernetes-native LLM load balancer with KV-cache-aware routing
- 3 model serving patterns: ADR (adaptive), LLP (low-latency), TTL (throughput-optimised)

**Four complementary AI tools on Kubernetes:**
| Tool | Role |
|---|---|
| **KAITO** | Automated LLM model provisioning on GPU nodes |
| **KitOps** | Packaging AI models as OCI artifacts |
| **Fluid** | Distributed dataset caching, eliminates cold-start latency |
| **Volcano** | Batch/gang scheduling for AI/ML jobs |

> **Action:** Adopt this stack on AI Zone EKS — KAITO for model provisioning, Volcano for scheduling, llm-d as the inference gateway layer.

---

## 2. KitOps — ML Model Packaging as OCI Artifacts

KitOps packages ML models the same way software is packaged — versioned, portable, deployable via standard container registries.

A **ModelKit** bundles model weights + code + config + datasets into a single OCI artifact:

```bash
kit pack ./my-model -t registry.example.com/my-model:v1.2
kit push registry.example.com/my-model:v1.2
kit pull registry.example.com/my-model:v1.2   # on any k8s node
```

**Full AI stack:**
| Tool | Role |
|---|---|
| **KitOps** | Package & version the model as an OCI artifact |
| **KAITO** | Pull the ModelKit and provision on GPU nodes |
| **Fluid** | Cache model weights across nodes |
| **Volcano** | Schedule GPU batch jobs with gang scheduling |

> **Action:** Version LLMs as OCI artifacts in ECR. Reference from KAITO workspace definitions — closes the model reproducibility gap.

---

## 3. Real-World Scale: ICC T20 WC 2026 — 72 Million Fans

Every viewer during ICC T20 World Cup 2026 was served by a cloud-native stack:

| Tool | Role | Key Result |
|---|---|---|
| **Kubernetes** | Container orchestration | Dozens of clusters, Multi-AZ, cross-region failover |
| **KEDA** | Just-in-time node autoscaling | EC2 nodes in **<30 seconds**; 5x faster scale-in |
| **Envoy** | Edge traffic shaping | Rate-limiting, circuit-breaking, canary — no restarts |
| **OpenTelemetry** | Unified observability | Traces + metrics + logs across 400+ microservices |

**Key insight:** KEDA provisioned EC2 nodes in under 30 seconds during match-start spikes. Traditional HPA cannot do this. The 5x faster post-event scale-in also directly reduces cost.

> **Action:** Replace HPA with KEDA for spiky workloads — RAG inference pipeline and API gateway are immediate candidates.

---

## 4. OpenCost + VictoriaMetrics — Kubernetes Cost Visibility

Live demo of the exact architecture:

```
Workload Cluster
└── OpenCost (namespace: opencost)
    └── vmagent (namespace: observability) → scrapes /metrics
        └── Prometheus query → external VictoriaMetrics URL

Platform Cluster (central)
└── vmagent (cluster=platform)
    └── vmsingle — central VictoriaMetrics
        ├── remote_write ← from all workload clusters
        └── Grafana → fleet + per-tenant dashboards
```

- OpenCost exposes an **MCP endpoint (:8081)** — AI agents can query cost data via PromQL directly
- Access ports: OpenCost :9091 | Platform :9090 | MCP :8081 | Grafana :3000

> **Action:** Deploy across 5 EKS clusters — one VictoriaMetrics central, vmagent + OpenCost per workload cluster.

---

## 5. AI Agent Architecture — Self-Contained vs Hub-and-Spoke

Critical insight on the latency bottleneck that breaks agentic reasoning loops:

| Pattern | Flow | Latency |
|---|---|---|
| **Hub-and-Spoke (slow)** | Agent → network → Snowflake/BigQuery → execute → download → back | Seconds to minutes |
| **Self-Contained (fast)** | Compute Engine + embedded DuckDB/chDB inside the container | **Milliseconds** |

> Round-trip kills the agentic loop. Embedding a lightweight OLAP engine (DuckDB or chDB) inside the agent container eliminates network latency entirely.

> **Action:** Evaluate embedding DuckDB for metadata/context lookups in the RAG inference container.

---

## 6. Knative — Serverless on Kubernetes with Zero Traffic Loss

Knative provides two control planes:
- **Serving** — request-driven compute with scale-to-zero
- **Eventing** — asynchronous event routing

**Zero traffic loss when scaling from zero:**
1. Request arrives → Ingress (Istio/Envoy) → Knative Route → **Activator**
2. Activator **buffers the HTTP request in memory** while signalling the Autoscaler to spin up a pod
3. Pod becomes ready → Activator proxies the buffered request → **client never sees a dropped packet**
4. Activator steps out of the data path → traffic flows directly to pod

> **Action:** Evaluate Knative Serving for LLM inference scale-to-zero — eliminates idle GPU costs during off-hours.

---

## 7. Network Isolation with Dedicated NGINX Ingress Controller

Pattern: **dedicated NGINX Ingress Controller per tenant** — each tenant gets its own ingress controller in its own namespace, preventing cross-tenant traffic bleed at the network layer.

> **Action:** For healthcare SaaS with PHI isolation, move to dedicated ingress controllers per zone (PHI Zone vs AI Zone) — strengthens HIPAA network segmentation compliance.

---

## 8. Cilium — eBPF-Powered Networking, Security & Observability

Built on Linux **eBPF**, Cilium replaces iptables-based networking with kernel-level programmable packet processing. Validated at Motorola Solutions (60+ products, 3 clouds).

| Capability | VPC CNI / Calico | Cilium |
|---|---|---|
| Network policy | L3/L4 only | **L3/L4 + L7** (HTTP paths, gRPC, Kafka) |
| kube-proxy | Required | **Replaced** — eBPF-based load balancing |
| Observability | VPC Flow Logs | **Hubble** — real-time flows, service map |
| Encryption | Needs tooling | **WireGuard** — transparent, zero config |
| Multi-cluster | Complex VPN | **Cluster Mesh** — transparent service discovery |

**Hubble** — built-in observability:
- Real-time network flow visibility across all pods
- Auto-generated service dependency map
- Drops, retries, errors — no app changes needed

> **Action:** Evaluate Cilium on non-prod EKS for L7 policy in PHI Zone + Hubble for east-west traffic visibility.

---

## 9. Motorola Solutions — Life-Critical Workloads at Scale

*"Unity in Diversity: Architecting Shared-First Kubernetes Platforms for Life-Critical Workloads"*

**Scale:** 60+ products · 4,000+ microservices · 3 public clouds (AWS, Azure, GCP)  
**Stack:** Kubernetes · Cilium · Kyverno · KEDA · cert-manager · ExternalDNS

| Problem | Solution |
|---|---|
| Multi-region DR | Centralised CI/CD via ArgoCD |
| Container security | Internal Docker registry + lifecycle management |
| Observability | VictoriaMetrics + Grafana + Alertmanager (Slack, OpsGenie) |
| Feature environments | Custom k8s Cloner with Cohorts |
| CI runners | Custom k8s-based GitHub runners with build cache |
| AI Agents | Natively designed and managed via Kubernetes |

> *"We built a platform that turned regulation, security, observability and reliability into defaults."*

---

## 10. LitmusChaos — Chaos Engineering in Production

LitmusChaos (CNCF) was demonstrated with a real-world case study — running pod failures, network partitions, and node terminations as **standard CI/CD pipeline gates** before production promotion.

> **Action:** Introduce LitmusChaos on UAT cluster. Start with pod kill + network latency experiments. Gate prod promotion on chaos experiment pass rate.

---

## 11. Kyverno — Policy as Code

Kyverno (CNCF) validated at Motorola Solutions — 4,000+ microservices, life-critical public safety workloads, zero-downtime regulated environments.

- Policies are native Kubernetes resources — no Rego/OPA learning curve
- Enforces at admission time — requests rejected before reaching the cluster
- Runs in audit mode (report only) or enforce mode

> **Action:** Deploy Kyverno across all EKS clusters. Audit mode 2 weeks → enforce. Priority: image registry allowlist, required resource limits, no `latest` tags.

---

## 12. Kubestronaut Certification Path

| # | Certification | Prep Time | Level |
|---|---|---|---|
| 1 | KCNA — Kubernetes & Cloud Native Associate | 2–4 weeks | Beginner |
| 2 | KCSA — Kubernetes & Cloud Security Associate | 2–3 weeks | Beginner/Intermediate |
| 3 | CKAD — Certified Kubernetes Application Developer | 4–6 weeks | Intermediate |
| 4 | **CKA — Certified Kubernetes Administrator** | 8–12 weeks | Advanced |
| 5 | CKS — Certified Kubernetes Security Specialist | 6–10 weeks | Expert |
| 🏆 | **Kubestronaut** — all 5 certs | 6–9 months | Elite |
| 👑 | Golden Kubestronaut — Kubestronaut + additional CNCF | 9–18+ months | Legendary |

---

## Action List by Priority

| Priority | Action |
|---|---|
| 🔴 High | Deploy Kyverno in audit mode across all EKS clusters |
| 🔴 High | Deploy OpenCost + VictoriaMetrics across 5 EKS clusters |
| 🔴 High | Replace HPA with KEDA for spiky workloads |
| 🟡 Medium | Evaluate Cilium on non-prod EKS — L7 policy + Hubble |
| 🟡 Medium | Adopt KitOps to version LLMs as OCI artifacts in ECR |
| 🟡 Medium | Evaluate KAITO + Volcano for GPU workloads on AI Zone EKS |
| 🟡 Medium | Evaluate Knative Serving for LLM inference scale-to-zero |
| 🟡 Medium | Embed DuckDB in RAG inference container |
| 🟡 Medium | Introduce LitmusChaos on UAT, gate prod on chaos pass rate |
| 🟡 Medium | Move to dedicated NGINX Ingress per zone (PHI / AI) |
| 🟢 Low | Evaluate llm-d + Fluid for full AI inference stack |
| 🟢 Low | Team CKA path → Kubestronaut programme |

---

*Prepared by [Gaurav Kumar](https://thegkops.github.io) · KubeCon + CloudNativeCon India 2026 · Mumbai*
