# agentic-runtime-comparesion
# Governed agent runtimes: kora and alternatives

I have written for anyone choosing how to run AI agents (coding agents or custom agents) safely on any kubernetes clusters (
mostly managed Kubernetes on Google Cloud (GKE) and Azure (AKS)).


Sections: [1 Overview](#1-overview) · [2 Use cases](#2-use-cases) · [3 Deployment on GKE and AKS](#3-deployment-on-gke-and-aks) ·
[4 Pros and cons](#4-pros-and-cons-for-a-gke--aks-estate) · [5 Which to pick](#5-which-to-pick) ·
 [6 Open questions](#6-open-questions) · [Sources](#sources)

## 1. Overview

| Option | What it is | Runs | Isolation | Credentials and policy | Licence, latest release, stars |
|---|---|---|---|---|---|
| **kora** (runkora) | "The open source control plane for agent factories" | Any number of agent types (identity `autonomous` or `delegated`, instructions, model, MCP tools, connections, egress, budgets). Each runs on one of three harnesses through ACP: Claude Code, Codex or OpenCode; more harnesses are a stated non-goal. Custom sandbox images (`SandboxImage`) | The harness runs in an agent pod confined by Landlock; commands run in a per-run sandbox pod (non-root, restricted Pod Security, read-only root, no capabilities, no service-account token). No gVisor or Kata | SPIFFE/SPIRE identity exchanged for a 15-minute platform JWT; people sign in with OIDC. Inference, egress and MCP tool gateways add credentials just in time. OPA at the Istio ingress, in a sidecar per pod and in-service (default-deny). Budgets per tenant, role, person, agent and run. Triggers (webhooks, queues, schedules, Alertmanager, chat) and graders | Apache-2.0; v0.13.0 (2026-11-29), signed Helm charts; 102 stars |
| **kars** (Azure/kars) | Microsoft's "Agent Reference Stack for Kubernetes" (announced 2026-07-01). "Not an officially supported Microsoft product" | Eight framework adapters: OpenClaw (default), Hermes, LangGraph, LangGraph.js, Claude Agent SDK, OpenAI Agents SDK, Microsoft Agent Framework (Python), Pydantic-AI; or your own image. Not Claude Code or Codex | One pod per agent: the agent (UID 1000) has no network; a Rust router (UID 1001) holds credentials; an iptables `egress-guard` plus NetworkPolicy enforce it. Levels: standard, enhanced (seccomp, default), confidential (Kata via AKS Pod Sandboxing, optional AMD SEV-SNP) | Router exchanges workload identity for Entra tokens; optional Entra Agent ID per sandbox. 12 CRDs incl. `ToolPolicy` (approvals, rate limits), `InferencePolicy` (token budgets), `EgressApproval`, `McpServer`, `A2AAgent`, `KarsMemory`, `KarsEval`. Hash-chained audit; MCP and A2A gateways. Egress defaults to "Learn" mode (records, does not block) | MIT; v0.1.27 (2026-11-20), v0.2.0-beta.6 pre-release; 46 stars |
| **kagent + Agent Substrate** | kagent (created at Solo.io) defines agents as Kubernetes resources (`Agent`, `Harness`, `ModelConfig`, `RemoteMCPServer`, `EgressPolicy`, … `v1alpha3`). Substrate (created at Google) runs them as snapshot-able actors on worker pools. kagent 1.0 runs every agent on Substrate | kagent harnesses: `kagent` (Go ADK), `claude` (Claude Code), `codex`, `byo` (any image that implements kagent's A2A contract). Substrate alone runs any container image | gVisor (Substrate's own) or Cloud Hypervisor microVM; plain containers are not supported | SPIFFE certificate per actor; the egress gateway swaps placeholders for real secrets outside the sandbox; default-deny networking; `requireApproval` on MCP tools; gRPC, A2A and MCP APIs. Resume from snapshot in under 500 ms | Apache-2.0, both CNCF Sandbox. kagent v1.0.1 (2026-11-12), 4.6k stars; Substrate v1.0.1 (2026-11-20), 8.6k stars |
| **OpenHands Agent Canvas** | "The self-hosted developer control center for coding agents and automations" | OpenHands, Claude Code, Codex, Gemini, Pi, OpenCode, any ACP agent | Open source: a Docker container per conversation. Enterprise: a pod per conversation (Sysbox nodes) | Open source is single-user. Teams ($500/month for 10 users) and Enterprise add RBAC, SSO/SAML, budgets, audit logs and policy | MIT core; Enterprise code is source-available (Polyform Free Trial); v1.47.0 (2026-11-29); 94.6k stars |
| **Coder** | Self-hosted developer workspaces (Terraform templates) plus "Coder Agents" (the agent loop runs in Coder's control plane, so workspaces can be fully offline) | Claude Code and Codex (registry modules), IDE agents (Cursor, Devin Desktop, Zed), Agent Relay (beta) | Workspace pods or VMs | "AI Governance" (Premium): **AI Gateway** (formerly AI Bridge: auth, audit of prompts and tool calls, policy) and **Agent Firewall** (formerly Agent Boundaries: process-level network and command policy) | AGPL-3.0 core, commercial `enterprise/`; v2.39.5 mainline (2026-11-24), v2.38.11 stable; 17.5k stars |
| **kubernetes-sigs/agent-sandbox** | Sandbox orchestration only: `Sandbox` (`agents.x-k8s.io/v1beta1`), `SandboxTemplate`, `SandboxClaim`, `SandboxWarmPool` | Any container image; one pod per sandbox (full PodSpec, GPUs/TPUs) | Optional RuntimeClass: gVisor (GKE Sandbox) or Kata (AKS Pod Sandboxing); warm pools | No credential broker or egress proxy. The controller creates a default-deny NetworkPolicy per template; docs give FQDN-egress and scoped-token recipes | Apache-2.0 (Kubernetes SIG Apps); v1.0.12 (2026-11-20), v1.0.0 on 2026-08-28; 4.8k stars |
| **OpenSandbox** | Sandbox runtime for agents; created at Alibaba, moved to the Linux Foundation's Agentic AI Foundation (2026-10-22) | Any (SDKs in five languages) | gVisor, Kata (default) or Firecracker (Kubernetes only) | Per-sandbox outbound policy or upstream proxy; a credential vault injects outbound TLS credentials. Egress policy does not work with gVisor | Apache-2.0; release-1.3.0 (2026-11-30); 18.0k stars |
| **NVIDIA OpenShell** | Policy-governed sandbox runtime for agents; created by NVIDIA, CNCF Sandbox since 2026-11-10 | Coding agents (OpenCode, Claude Code, Codex, Copilot CLI) and others | Docker, Podman, microVM (libkrun) or Kubernetes driver; Landlock and seccomp | A policy per sandbox (filesystem and process fixed at start, network changeable live); request-level egress with credential injection; policy language moving to Cedar | Apache-2.0; v0.1.10 (2026-11-24); 22.1k stars |
| **AWS Bedrock AgentCore** | Managed agent platform: Runtime, Gateway, Identity, Policy, Memory, Observability, Evaluations, Code Interpreter, Browser and more | Any framework and model; AWS shows it hosting Claude Code, Codex and other coding agents | A dedicated microVM per session (up to 8 hours) | Identity; Policy (GA 2026-03-03, Cedar, enforced at the Gateway); Gateway $0.005 per 1,000 invocations | Managed service (core GA 2025-10-13) |
| **Microsoft Foundry Agent Service + Entra Agent ID** | Managed agent platform (renamed from "Azure AI Foundry Agent Service"); hosted agents GA 2026-07-09 | Your container: Microsoft Agent Framework, LangGraph/LangChain, OpenAI Agents SDK, Anthropic Agent SDK, Copilot SDK, custom. Python and C# only, linux/amd64 | A VM-isolated sandbox per session | Entra Agent ID (GA, 2026-06-02): every hosted agent gets one. Conditional Access for agents needs a Microsoft Agent 365 licence. VNet integration, egress controls | Managed service |
| **Google Agent Runtime** (Gemini Enterprise Agent Platform) | Managed agent runtime, renamed 2026-04-22 from "Vertex AI Agent Engine" | ADK, LangChain, LangGraph, AG2, LlamaIndex, CrewAI, custom, or your own container | Managed runtime; gVisor code-execution sandbox; Computer Use and Shell sandboxes (GA 2026-09-09) | Agent Identity (SPIFFE-based principal per agent, GA on Agent Runtime); Agent Gateway (GA 2026-06-18); IAM, VPC Service Controls | Managed service |
| **Ona** (formerly Gitpod) | Commercial coding-agent platform. OpenAI agreed to acquire it (2026-06-11) | Ona Agent and Codex; Claude Code inside environments | A VM per environment (EC2 or Compute Engine); no Kubernetes | "Veto" kernel-level program blocking (early access), RBAC, SSO, audit, scoped credentials | Commercial (Free, Core, Enterprise) |
| **Qovery** | Commercial platform: Qovery-hosted control plane, workloads on your Kubernetes | Qovery Agent (your Claude Code, Codex, Cursor, Gemini, OpenCode); Agent Tasks (Claude) | A cloned or ephemeral environment on your cluster, one workspace container per agent | Egress allowlist through a proxy (docs, since 2026-11-18); Rego API policy tokens with audit. DLP, kill switch and approval queue are in its blog only | Commercial; free tier (3 users, 1 cluster) |
| **Okteto** | Commercial, self-hosted platform for dev environments and coding agents on Kubernetes | Built-in orchestrator for Claude Code, Codex or your own agents | Unprivileged agent container; a short-lived namespace per agent | Scoped credentials, NetworkPolicies, quotas, audit events; RBAC on paid tiers | Commercial; free Starter tier (5 users) |
| **Hosted coding agents**: GitHub Copilot cloud agent, OpenAI Codex Cloud, Claude Code in the cloud, Cursor Cloud Agents, Devin, Factory Droids | The vendor runs the control plane and the agent loop | The vendor's agent (Copilot also hosts Claude and Codex agents) | Vendor sandboxes or VMs by default | Egress allowlists, network secrets, org policies, audit | Commercial |

**Gateways** (add-ons for model and MCP traffic, usable with any option above):

| | agentgateway | ToolHive | Agent Router (formerly Envoy AI Gateway) | LiteLLM |
|---|---|---|---|---|
| Owner | Agentic AI Foundation (Linux Foundation); Solo.io enterprise edition | Stacklok | Agentic AI Foundation (since 2026-09-10) | BerriAI |
| Traffic | Models, MCP and A2A | MCP only | Models and MCP | Models and MCP |
| Per-tool MCP rules | Yes (CEL rules) | Yes (Cedar) | Yes | Yes |
| Budgets, rate limits | Per-key USD or token budgets | Per-user and per-tool call limits | Per-agent token budgets | Per-key budgets (more in Enterprise) |
| Paid-only features | Enterprise edition | SSO, central audit, console, model gateway | None found | Audit logs, JWT auth, SSO over 5 users |
| Licence, latest | Apache-2.0, v1.7.0 (2026-10-27) | Apache-2.0, v0.70.1 (2026-11-28) | Apache-2.0, v1.3.0 (2026-11-18) | MIT except `enterprise/`, v1.111.1 (2026-11-29) |
| GKE / AKS | Helm (Gateway API controller) | Helm (operator) | Helm, on Envoy Gateway | Helm |

## 2. Use cases

| Option | Use cases it targets |
|---|---|
| kora | PR review agents; bug-hunting and autofix; incident and SRE triage; fleet-wide PRs or features from one request |
| kars | Governed OpenClaw agents on AKS; several agent frameworks under one policy; agent-to-agent federation across organisations; an SRE operator agent |
| kagent + Agent Substrate | Kubernetes and DevOps operations agents (MCP tools for Kubernetes, Istio, Helm, Argo, Prometheus); Claude Code or Codex with a persistent workspace that sleeps between prompts; throwaway sandboxes for untrusted code |
| OpenHands Agent Canvas | Scheduled or webhook automations (reports, splitting issues into tasks); a shared team server for code review and dependency updates; interactive multi-agent coding |
| Coder | Standard developer workspaces; background agent jobs and prototyping; Claude Code or Codex isolated in workspaces; governing LLM traffic |
| agent-sandbox | Code execution; coding agents; computer use; CI/CD; reinforcement-learning environments; self-hosted sandboxes for managed agent services |
| OpenSandbox | Coding-agent sandboxes; code interpreter and data analysis; browser and desktop automation; agent evaluation and RL |
| NVIDIA OpenShell | Least-privilege coding agents; model and API access without credentials in the sandbox; always-on assistants |
| AWS Bedrock AgentCore | Support and workflow agents; APIs and Lambda functions as MCP tools; internal agent platforms; remote coding agents |
| Microsoft Foundry Agent Service | Chat assistants; webhook-driven agents (GitHub, ticketing); batch extraction; voice agents; agents in Teams and Microsoft 365 |
| Google Agent Runtime | Long-running agents (up to 7 days); multi-agent A2A systems (preview); data-science and finance code execution |
| Ona | Background agents ("task in, PR out"); automations from PRs, schedules or webhooks; standardising how teams adopt coding agents |
| Qovery | A preview environment per agent PR; ticket-to-PR agents; scheduled operations tasks |
| Okteto | Ticket-to-PR; preview environments for reviewers; pair debugging |
| Hosted coding agents | Issue to PR; applying review feedback; background and scheduled coding tasks |

## 3. Deployment on GKE and AKS

| Option | How it installs | GKE | AKS | Needs on the cluster | Managed offering |
|---|---|---|---|---|---|
| kora | Two signed Helm charts + operator; local trial on k3d | Not named in docs. Standard should work; Autopilot unlikely (privileged node agents) | Not named in docs; same as GKE | Kubernetes 1.34+; **its own Istio 1.30/1.31** in sidecar mode with Istio CNI (managed meshes not documented); SPIRE + SPIFFE CSI driver; external PostgreSQL 14+ and Redis 6.2+ (Cloud SQL / Azure Database for PostgreSQL, Memorystore / Azure Cache should work, not named); NetworkPolicy CNI; kernel 5.19+ | None |
| kars | `kars up` (creates AKS, ACR, Key Vault, Workload Identity, Foundry) or Helm into an existing AKS; kind, Docker | **Not documented or validated** ("help wanted"); no gVisor option | **First-class**; Kata via AKS Pod Sandboxing (Azure Linux node pool) | No mesh, SPIRE or database (state in CRDs); init container needs `NET_ADMIN` | None |
| kagent + Agent Substrate | `kagent install` (evaluation) or six Helm charts; GKE installer `ai-on-gke/substrate-gke` | **Standard only, Kubernetes 1.37+**; Substrate GA on GKE (you install it); no Autopilot; do not enable GKE Sandbox on its pools; microVMs need nested-virtualisation nodes (C3/C4/N2/N4) | **Not documented** by the projects or Microsoft; community fork only; needs 1.37+ | `atelet` DaemonSet runs as root with host paths (fails Pod Security baseline); PostgreSQL 15+ for kagent in production; no upgrade from kagent 0.10 | None |
| OpenHands | Docker (open source); Enterprise Helm chart | Enterprise guide; sandbox nodes need Sysbox (Autopilot likely out) | Enterprise guide; Sysbox | Open-source Helm chart is experimental (no login, single tenant); gVisor/Kata not documented | OpenHands Cloud (SaaS) |
| Coder | Helm chart `coder-v2/coder` | Yes (any Kubernetes ≥1.19) | Yes | External PostgreSQL (Cloud SQL / Azure Database for PostgreSQL); control plane unprivileged; Agent Firewall needs `CAP_NET_ADMIN` or kernel 6.7+ | None (self-hosted) |
| agent-sandbox | `kubectl apply` or Helm (controller you upgrade yourself) | **GA** ("GKE Agent Sandbox", 2026-05-20); Standard (gVisor node pool) and **Autopilot** (regional) | **"Agent Sandbox" cluster extension, preview** (2026-11-18; managed, auto-upgrade; Kubernetes 1.35+, Azure Linux, Kata `kata-vm-isolation-v2`), or self-install with GA Kata Pod Sandboxing | Kubernetes 1.25+ (1.29+ recommended); no privileged DaemonSet | AKS extension (preview) |
| OpenSandbox | Docker, or an umbrella Helm chart built from source | Works; **with GKE Sandbox (gVisor) its egress policy fails** (use Kata or Cilium FQDN policies) | Kata runtime class configurable; AKS Pod Sandboxing not documented | Kubernetes 1.22+; ingress gateway; Firecracker needs bare-metal KVM | None |
| NVIDIA OpenShell | Helm chart (Kubernetes driver), or Docker/Podman/microVM on hosts | Generic Kubernetes (tested on 1.33); enable network policy (Dataplane V2) | Generic Kubernetes; enable network policy | CNI must enforce NetworkPolicy; telemetry on by default | None |
| AWS Bedrock AgentCore | Managed (AWS regions) | No; callable over HTTPS with OIDC tokens; private access needs VPN or interconnect | No; same as GKE | — | Yes, AWS only |
| Microsoft Foundry Agent Service | Managed (31 Azure regions); VNet integration | No | **Hosted agents on your own AKS: limited preview** (public preview expected early December 2026), each session a sandboxed pod | — | Yes, Azure |
| Google Agent Runtime | Managed (23 regions + multi-regions) | **Agent Gateway for GKE: preview** (2026-11-12, two regions); Agent Identity on GKE: preview | **Agent Gateway cross-cloud (incl. AKS): limited preview** (2026-11-11) | — | Yes, Google Cloud |
| Ona | Ona Cloud, or runners in your AWS or GCP account (Enterprise, Terraform) | VMs in your GCP project, not on GKE | No (no Azure) | — | Ona Cloud |
| Qovery | Qovery control plane + agent on your cluster | Yes (new Operator install, preview) | Yes (older CLI install) | Kubernetes 1.31+ | Control plane is Qovery-hosted |
| Okteto | Self-hosted only | Yes (install guide) | Yes (install guide) | Wildcard DNS and certificates | None |
| Hosted coding agents | Vendor cloud | Customer workers possible: Copilot (Actions on self-hosted ARC runners), Claude Code (self-hosted environments, beta, Kubernetes recipes), Cursor (Self-Hosted Machines, Helm), Devin (Outposts, Kubernetes reference), Factory (your own machines). Codex Cloud: OpenAI-hosted only | Same as GKE | Outbound access to the vendor; the control plane and transcripts stay with the vendor | Yes (the default) |

## 4. Pros and cons for a GKE + AKS estate

| Option | Pros | Cons |
|---|---|---|
| kora | Governs Claude Code, Codex and OpenCode directly; layered controls (SPIRE, three OPA points, just-in-time credentials, budgets); neutral on models (Vertex, Azure OpenAI, our vLLM via `compatible`) and on clouds | Heavy prerequisites (own Istio at exact versions, SPIRE, privileged node agents); no gVisor or VM isolation; small and young (102 stars, pre-1.0) |
| kars | AKS-native (Kata/confidential pods, Entra Agent ID, Foundry); few dependencies; many frameworks, including LangGraph | Azure-only in practice, GKE unvalidated; no Claude Code or Codex; officially unsupported, egress not enforced by default |
| kagent + Agent Substrate | Governance built in (SPIFFE identity, credential-injecting egress, default-deny, approvals); runs Claude Code and Codex; high density, fast resume; CNCF | GKE Standard on Kubernetes 1.37+ only, AKS unofficial; root DaemonSet with host paths; very young, alpha APIs, mostly one vendor's maintainers |
| OpenHands | Widest choice of agents plus automations; Enterprise has GKE and AKS guides | Open source is single-user with an experimental chart; governance is paid; Sysbox on sandbox nodes |
| Coder | Mature Helm chart, unprivileged, managed Postgres; strongest built-in governance (Gateway + Firewall); same install on GKE and AKS | Governance needs Premium; a full developer-environment platform, heavy if you only want agents; Agent Firewall needs `NET_ADMIN` or kernel 6.7+ |
| agent-sandbox | **Official on both clouds** (GKE GA incl. Autopilot, AKS extension in preview); plain Kubernetes, stable `v1beta1` API, SIG Apps; GPU/TPU support | You add identity, egress control, credentials and approvals yourself; one pod per agent (lower density); AKS extension is preview with SKU and OS limits |
| OpenSandbox | Kubernetes-native resources, pause/resume, credential vault; vendor-neutral foundation | Egress policy does not work with GKE Sandbox; no published Helm chart, signing gap admitted; Firecracker needs bare metal |
| NVIDIA OpenShell | Fine-grained egress and credential injection; Kubernetes driver; CNCF | 0.1.x and experimental; policy language migration pending; no RBAC/SSO story seen |
| AWS Bedrock AgentCore | Most complete managed governance (Policy, Identity, Evaluations); microVM per session; runs coding agents | Adds a third cloud; cross-cloud latency and egress; no private path to GKE/AKS without interconnect |
| Microsoft Foundry Agent Service | Native Entra identity; can run hosted agents on your AKS (preview); one MCP endpoint for tools | Python/C# and amd64 only; Agent 365 licence for agent security features; AKS mode still preview; nothing for GKE |
| Google Agent Runtime | Agent Identity and Agent Gateway reach into GKE (preview) and AKS (limited preview); wide framework support | 2026 rename brought SDK churn; many governance pieces still preview |
| Ona | Runners in your own GCP project with internal-only traffic; kernel-level enforcement | No Azure; VMs beside GKE rather than on it; roadmap tied to OpenAI |
| Qovery | Free tier on an existing GKE cluster; egress proxy and Rego policy built in | AKS on the older install path; DLP and kill switch not in the docs |
| Okteto | Runs on both GKE and AKS; reuses our NetworkPolicy and Pod Security setup | We operate it (DNS, certificates); no documented egress DLP or kill switch |
| Hosted coding agents | Nothing to operate; most offer workers on our own clusters | Control plane, transcripts and often inference stay with the vendor; a different policy model per vendor |

## 5. Which to pick

| If you want | Pick |
|---|---|
| **One base that is official on both GKE and AKS today** | agent-sandbox (GKE GA, AKS extension in preview), plus a gateway (agentgateway or Agent Router) for model and MCP traffic, plus our own identity and credential pieces (Workload Identity, OpenBao) |
| Claude Code or Codex with governance built in, on GKE | kagent + Agent Substrate (GKE Standard, Kubernetes 1.37+); not yet an AKS answer |
| Factories of coding agents with the most complete identity and credential design, cloud-neutral | kora, if running Istio and SPIRE ourselves is acceptable |
| Custom-framework agents on AKS | Microsoft Foundry hosted agents on our AKS (preview), or kars (unsupported reference stack) |
| Developer-facing coding agents, self-hosted on both clusters | Coder (Premium for governance), Okteto, or OpenHands Enterprise |
| Managed, but reaching into our clusters | Microsoft Foundry (AKS, preview) or Google Agent Runtime + Agent Gateway (GKE preview, AKS limited preview) |

## 7. Open questions

- Qovery's DLP, kill switch and approval queue appear in its blog, not its docs.
- Whether OpenAI's acquisition of Ona has closed (OpenAI's page says "to acquire"; Ona's site says "Part of OpenAI").
- Whether AKS offers Kubernetes 1.37 yet (needed for Agent Substrate); AKS details for Substrate come from community
  sources only.
- OpenHands' Enterprise Helm chart is moving registries (to `oci://ghcr.io/openhands/helm-charts/openhands`).

## Sources

- **kora:** https://github.com/runkora/kora (README; docs/architecture/agent-execution.md, sandboxes.md,
  identity.md, connectivity.md, policy-plane.md; docs/guides/create-an-agent.md, create-an-environment.md,
  prepare-your-cluster.md, install-on-kubernetes.md, register-inference-provider.md, set-budgets.md;
  docs/adr/2026-11-07-acp-agent-harness-protocol.md); releases: https://github.com/runkora/kora/releases
- **kars:** https://github.com/Azure/kars (README, docs/runtimes.md, docs/architecture.md, CHANGELOG.md);
  https://github.com/Azure/kars/releases ; https://techcommunity.microsoft.com/blog/linuxandopensourceblog/introducing-kars---an-agent-reference-stack-for-kubernetes/4529800
- **kagent:** https://github.com/kagent-dev/kagent/releases ; https://kagent.dev/docs/kagent/latest/agents/agent-harness.md ;
  https://www.cncf.io/projects/kagent/ ; https://www.solo.io/blog/announcing-kagent-1-0-ga
- **Agent Substrate:** https://github.com/agent-substrate/substrate ; https://www.cncf.io/projects/agent-substrate/ ;
  https://cloud.google.com/blog/products/containers-kubernetes/agent-substrate-available-on-gke ;
  https://docs.cloud.google.com/kubernetes-engine/ai-ml/about-agent-substrate
- **agent-sandbox:** https://github.com/kubernetes-sigs/agent-sandbox/releases ;
  https://docs.cloud.google.com/kubernetes-engine/docs/concepts/machine-learning/agent-sandbox ;
  https://cloud.google.com/blog/products/containers-kubernetes/bringing-you-agent-sandbox-on-gke-and-agent-substrate
- **OpenHands:** https://github.com/OpenHands/OpenHands ; https://github.com/OpenHands/enterprise ;
  https://openhands.dev/pricing ; https://docs.openhands.dev/enterprise/overview
- **Coder:** https://coder.com/docs/ai-coder ; https://coder.com/changelog/coder-2-32 ; https://coder.com/pricing ;
  https://coder.com/docs/install/kubernetes ; https://github.com/coder/coder
- **OpenSandbox:** https://github.com/opensandbox-group/OpenSandbox ;
  https://aaif.io/news/agentic-ai-foundation-announces-four-new-projects
- **NVIDIA OpenShell:** https://github.com/ai-openshell/openshell ; https://docs.nvidia.com/openshell/about/support-matrix ;
  https://www.cncf.io/blog/2026/11/10/welcoming-openshell-to-the-cncf
- **AWS Bedrock AgentCore:** https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html ;
  https://aws.amazon.com/bedrock/agentcore/pricing/ ;
  https://aws.amazon.com/about-aws/whats-new/2026/03/policy-amazon-bedrock-agentcore-generally-available/
- **Microsoft Foundry and Entra Agent ID:** https://learn.microsoft.com/en-us/azure/foundry/agents/overview ;
  https://learn.microsoft.com/en-us/entra/agent-id/whats-new-agent-id ;
  https://devblogs.microsoft.com/foundry/hosted-agents-foundry-agent-service-ignite-2026/
- **Google Agent Runtime:** https://docs.cloud.google.com/gemini-enterprise-agent-platform/vertex-ai-name-changes ;
  https://cloud.google.com/blog/products/identity-security/whats-new-in-iam-security-governance-and-runtime-defense
- **Ona:** https://ona.com/stories/gitpod-is-now-ona ; https://openai.com/index/openai-to-acquire-ona/ ;
  https://ona.com/docs/ona/runners/overview
- **Qovery:** https://www.qovery.com/docs/configuration/agent-tasks/overview ; https://www.qovery.com/changelog/2026-11-18 ;
  https://www.qovery.com/blog/coding-agents-broken-loop
- **Okteto:** https://www.okteto.com/agents-on-kubernetes/ ; https://www.okteto.com/pricing/
- **Hosted coding agents:** https://github.blog/changelog/2026-04-01-research-plan-and-code-with-copilot-cloud-agent/ ;
  https://github.blog/changelog/2025-10-28-copilot-coding-agent-now-supports-self-hosted-runners/ ;
  https://help.openai.com/en/articles/20001545-using-codex-cloud ; https://code.claude.com/docs/en/self-hosted-environments ;
  https://code.claude.com/docs/en/github-actions ; https://cursor.com/docs/cloud-agent/self-hosted ;
  https://docs.devin.ai/enterprise/deployment/overview ; https://docs.factory.ai/enterprise
- **Gateways:** https://github.com/agentgateway/agentgateway ; https://github.com/stacklok/toolhive ;
  https://github.com/theagentrouter/agent-router ; https://github.com/BerriAI/litellm
