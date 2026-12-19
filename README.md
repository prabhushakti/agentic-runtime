+----------------------------------+      +----------------------------------+
|           GITHUB SAAS            |      |         ARTIFACTORY SAAS         |
| - Backstage & App Source Code    |      | - Backstage Container Images     |
| - Architecture Markdown (.md)    |      | - App Images & Binary Artifacts  |
| - GitHub Actions (CI/CD + Cron)  |      | - Image Crypto/Dependency Meta   |
+--------+----------------+--------+      +--------+----------------+--------+
         |                |                        ^                |
    (1) Clone        (4) Trigger/Sync              | (2) Push       | (4b) Scan
         |                |                        | Image          | Images
         v                |                        |                v
+-------------------------+------------------------+-------------------------+
| GCP PRIVATE VPC (Zero External LLM Traffic)                                |
|                                                                            |
|  +----------------------------------------------------------------------+  |
|  | GCP JUMP HOST (Compute Engine VM - IAP Access Only)                  |  |
|  |  [Backstage Builder] ---> Builds image, pushes to Artifactory,       |  |
|  |                           deploys to GKE private control plane       |  |
|  |  [Env & gcloud Scanner] -> Runs gcloud/GKE/OS/TLS crypto audits,     |  |
|  |                            merges Artifactory/Code scans -> CBOM     |  |
|  +----------------------------------+-----------------------------------+  |
|                                     | (3) Deploy & (5) Push Live CBOM      |
|                                     v                                      |
|  +----------------------------------------------------------------------+  |
|  | GKE CLUSTER                                                          |  |
|  |                                                                      |  |
|  |  +--[ General CPU Node Pool ]-------------------------------------+  |  |
|  |  |  +-------------------+   +----------------+   +--------------+ |  |  |
|  |  |  |  Backstage UI     |   |   TechDocs     |   |  CBOM API &  | |  |  |
|  |  |  | - PQC Dashboard   |<--| (Renders .md   |<--|  Postgres DB | |  |  |
|  |  |  | - Risk & Bot Chat |   |  from GitHub)  |   +------+-------+ |  |  |
|  |  |  +---------+---------+   +-------+--------+          |         |  |  |
|  |  |            |                     |                   |         |  |  |
|  |  |            |                     +---------+---------+         |  |  |
|  |  |            |                               v                   |  |  |
|  |  |            |                   +-----------------------+       |  |  |
|  |  |            |                   | Hybrid RAG Index      |       |  |  |
|  |  |            |                   | (TechDocs + CBOMs)    |       |  |  |
|  |  |            |                   +-----------+-----------+       |  |  |
|  |  +------------|-------------------------------|-------------------+  |  |
|  |               | (7) Internal VPC Calls        | (9) Context          |  |
|  |               v                               v                      |  |
|  |  +--[ Dedicated TPU Node Pool (v5e / v6e) ]-----------------------+  |  |
|  |  |  +--------------------+    +--------------------------------+  |  |  |
|  |  |  | AI Gateway         |--->| Agent Control Plane (Runkora)  |  |  |  |
|  |  |  | - AuthZ / RBAC     |    | - PQC Risk Scoring Agent       |  |  |  |
|  |  |  | - Guardrails       |    | - Architecture Q&A Bot         |  |  |  |
|  |  |  | - Audit Logging    |    +---------------+----------------+  |  |  |
|  |  |  +---------+----------+                    | (10) Inference    |  |  |
|  |  |            |                               v                   |  |  |
|  |  |            |               +--------------------------------+  |  |  |
|  |  |            +-------------->| Self-Hosted LLM (vLLM on TPU)  |  |  |  |
|  |  |                            +---------------+----------------+  |  |  |
|  |  |                                            |                   |  |  |
|  |  |                            [Prometheus / Grafana / Traces]     |  |  |
|  |  +----------------------------------------------------------------+  |  |
|  +----------------------------------------------------------------------+  |
+----------------------------------------------------------------------------+

# in mermaid

flowchart TB
    %% External SaaS Layer
    subgraph SAAS["External SaaS Plane"]
        GH["GitHub SaaS<br/>(Code, Docs .md, GitHub Actions)"]
        ART["Artifactory SaaS<br/>(Container Images & Artifacts)"]
    end

    %% GCP Private VPC Boundary
    subgraph GCP["GCP Private VPC (Zero Public LLM Egress)"]
        
        %% Jump Host / Bastion
        subgraph JUMP["GCP Jump Host (IAP Tunnel / IAM Service Account)"]
            BUILD["Local Backstage Build &<br/>Helm/Kubectl Deployer"]
            SCAN["Central Scanner Engine<br/>(gcloud, GKE, OS, TLS/Cert Scans)"]
        end

        %% GKE General Node Pool
        subgraph GKE_CPU["GKE General Node Pool (CPU)"]
            BS["Backstage Core<br/>(Catalog + PQC Readiness UI)"]
            TD["TechDocs Engine<br/>(Pulls & Renders .md Files)"]
            CBOM_API["CBOM Ingestion API &<br/>PostgreSQL / Inventory DB"]
            RAG_IDX["Markdown & CBOM Indexer<br/>(Vector + BM25 Hybrid Store)"]
        end

        %% GKE Dedicated TPU Node Pool
        subgraph GKE_TPU["GKE Dedicated TPU Node Pool (v5e / v6e)"]
            GW["AI Gateway & Guardrails<br/>(Auth, PII/Secret Scrub, Audit)"]
            CP["Agent Control Plane<br/>(Runkora / Autonomous Agents)"]
            LLM["Self-Hosted LLM Runtime<br/>(vLLM / JetStream on TPU)"]
            MON["AI Observability<br/>(Prometheus / Grafana / Traces)"]
        end
    end

    %% Build & Deploy Flows
    GH -- "1. Clone Source & Config" --> BUILD
    BUILD -- "2. Push Backstage Image" --> ART
    BUILD -- "3. Deploy Manifests (Private Endpoint)" --> BS

    %% Discovery & CBOM Flows
    GH -- "4. GitHub Actions (Self-Hosted Runner / OIDC)" --> SCAN
    ART -- "Artifact SBOM/Crypto Scan" --> SCAN
    SCAN -- "5. Execute gcloud & Env Crypto Discovery" --> CBOM_API
    CBOM_API --> BS

    %% TechDocs & RAG Flows
    GH -- "6. Sync Architecture .md Files" --> TD
    TD --> RAG_IDX
    CBOM_API --> RAG_IDX

    %% Private AI & Agent Flows
    BS -- "7. Risk Analysis & Bot Queries (Internal VPC)" --> GW
    GW --> CP
    CP -- "8. Query Inventory / Trigger Scans" --> CBOM_API
    CP -- "9. Retrieve Docs & CBOM Context" --> RAG_IDX
    CP <-- "10. Private Inference" --> LLM
    GW -. "Metrics & Guardrail Logs" .-> MON
    LLM -. "TPU Telemetry" .-> MON
