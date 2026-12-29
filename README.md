![Sample React Backstage PQC Dashboard](prabhuIDP.jpg)
```text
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



+---------------------------------------------------------------------------------------------------+
|                             1. MULTI-SOURCE DISCOVERY & SCANNERS                                  |
|                                                                                                   |
|  +------------------------+      +---------------------------+      +--------------------------+  |
|  | Code Scanners          |      | Container & Image Scans   |      | GKE & TLS Runtime Scans  |  |
|  | (Semgrep / SonarQube / |      | (Syft / Trivy scanning    |      | (Jump Host gcloud, GKE,  |  |
|  |  CodeQL via GH Actions)|      |  Artifactory SaaS images) |      |  testssl.sh, Cert-Mgr)   |  |
|  +-----------+------------+      +-------------+-------------+      +------------+-------------+  |
+--------------|---------------------------------|---------------------------------|----------------+
               |                                 |                                 |
               +---------------------------------+---------------------------------+
                                                 |
                                    POST /api/v1/cbom/ingest
                                                 |
                                                 v
+---------------------------------------------------------------------------------------------------+
|                           2. CBOM INGESTOR & NORMALIZER (FastAPI / Go)                            |
|                                                                                                   |
|  +------------------------+      +---------------------------+      +--------------------------+  |
|  | Schema Mapper          |----->| Asset & Crypto            |----->| PQC Policy Evaluator     |  |
|  | (Converts raw outputs  |      | Deduplicator              |      | (Compares algo + keylen  |  |
|  |  to CycloneDX 1.6 CBOM)|      | (Maps to Backstage ID)    |      |  against NIST/PQC rules) |  |
|  +------------------------+      +-------------+-------------+      +------------+-------------+  |
+------------------------------------------------|---------------------------------|----------------+
                                                 |                                 ^
                                    Stores Raw   |                    Evaluates    | Reads Rules
                                    CBOM JSONB   |                    Findings     |
                                                 v                                 |
+---------------------------------------------------------------------------------------------------+
|                             3. HOMEGROWN CBOM REGISTRY (PostgreSQL)                               |
|                                                                                                   |
|  +------------------------+      +---------------------------+      +--------------------------+  |
|  | cbom_snapshots         |      | crypto_findings           |      | pqc_algorithm_policy     |  |
|  | (Full CycloneDX 1.6    |      | (Indexed relational rows: |      | (GitOps-managed lookup:  |  |
|  |  JSONB audit history)  |      |  algo, key_bits, OID,     |      |  ML-KEM=100, RSA-2048=20,|  |
|  |                        |      |  exposure, score, status) |      |  SHA-1=0, remediation)   |  |
|  +-----------+------------+      +-------------+-------------+      +--------------------------+  |
+--------------|---------------------------------|--------------------------------------------------+
               |                                 |
               | Full Context                    | Fast SQL KPIs & Filtered Tables
               |                                 |
               v                                 v
+---------------------------------------------------------------------------------------------------+
|                                      4. CONSUMPTION LAYER                                         |
|                                                                                                   |
|  +----------------------------------------------+  +-------------------------------------------+  |
|  | Backstage Wiz-Style PQC Dashboard            |  | Runkora Agent Plane + TPU LLM (Private)   |  |
|  | - PQC Readiness Score & Algorithm Donuts     |  | - Explains specific CBOM vulnerabilities    |  |
|  | - Searchable Findings Table & Right Drawer   |  | - Generates migration steps with TechDocs |  |
|  +----------------------------------------------+  +-------------------------------------------+  |
+---------------------------------------------------------------------------------------------------+



######################################### CONCEPUTUAL CRYPTO AGILITY  #############################################
====================================================================================================
                     CRYPTO-AGILE LANGGRAPH AI AGENT ARCHITECTURE & FLOW
====================================================================================================

  [ USER ]
     │  "Check balance, PAN: ABCDE1234F"
     ▼
+--------------------------------------------------------------------------------------------------+
| 1. RUNTIME INJECTION BOUNDARY                                                                    |
|    RunnableConfig = { thread_id, crypto_manager, encrypted_api_token: "v1-aes256:..." }          |
+--------------------------------------------------------------------------------------------------+
     │                                              │
     ▼                                              │ (Injected via config, never in AgentState)
+----------------------------------------------+    │
| 2. LANGGRAPH RUNTIME (Crypto-Agnostic)       |    │
|                                              |    │
|  [PII Guard Node]                            |    │
|   ├─ Detects PAN "ABCDE1234F"                |    │
|   ├─ Calls protect_pii() ────────────────────┼────┼───┐
|   └─ Replaces with "[ENCRYPTED_PAN_REF]"     |    │   │
|          │                                   |    │   │
|          ▼ (Sanitized Prompt: Zero Raw PII)  |    │   │
|  [Agent Node (LLM)] <────────────────────────┼────┼───┼──> [External LLM API]
|   │      ▲                                   |    │   │     (Sees only redacted text)
|   │      │ (Tool Result)                     |    │   │
|   ▼      │                                   |    │   │
|  [ToolNode: fetch_balance()] <───────────────┼────┘   │
|   ├─ Calls reveal_pii(encrypted_api_token) ──┼────────┤
|   └─ Uses raw token in volatile memory ──────┼────────┼──> [External Enterprise API]
|          │                                   |        │
|          ▼ (Turn Complete: Save State)       |        │
|  [Checkpointer Interface] ───────────────────┼────────┤
+----------------------------------------------+        │
                                                        ▼
+--------------------------------------------------------------------------------------------------+
| 3. CRYPTO-AGILITY ABSTRACTION LAYER (Decoupled from Graph & Tools)                               |
|                                                                                                  |
|   +------------------------------------------------------------------------------------------+   |
|   |  CryptoAgileSerializer (wraps AgentState JSON)   &   CryptoManager (protect / reveal)    |   |
|   +------------------------------------------------------------------------------------------+   |
|                    │                                                        │                    |
|        [ READ / DECRYPT PATH ]                                  [ WRITE / ENCRYPT PATH ]         |
|   Inspects Envelope Prefix ("v1:..." vs "v2:...")        Always Uses Active Policy ("v2-pqc")    |
|          │                                                                  │                    |
|          ├─── Prefix == "v1-aes256" ────> [ LegacyAESProvider (v1) ]        │                    |
|          │                                        │                         ▼                    |
|          └─── Prefix == "v2-pqc-hybrid" ─> [ ModernPQCProvider (v2) ] <─────┘                    |
|                                                   │                                              |
+---------------------------------------------------┼----------------------------------------------+
                                                    │
                    ┌───────────────────────────────┴───────────────────────────────┐
                    ▼                                                               ▼
+---------------------------------------+                       +----------------------------------+
| 4A. PERSISTENCE (Lazy Migration)      |                       | 4B. EXTERNAL KEY INFRASTRUCTURE  |
|                                       |                       |                                  |
|  [Postgres / Redis Checkpointer DB]   |                       |  [AWS KMS / HashiCorp Vault /     |
|   - Old rows: "v1-aes256:<cipher>"    |                       |   Google Tink Keysets]           |
|   - New rows: "v2-pqc-hybrid:<cipher>"|                       |   (Root keys never enter app)    |
+---------------------------------------+                       +----------------------------------+

====================================================================================================
KEY INVARIANTS:
  1. Zero Key Exposure : LLM & graph nodes never see raw keys, algorithms, or unencrypted PII.
  2. Lazy Migration    : Resuming a "v1" thread decrypts with v1 and re-saves automatically as "v2".
  3. Hot-Swappable     : Upgrading algorithms requires only a config change to `active_provider_id`.
====================================================================================================

========================
Data Processing
==========================
+-------------------------------------------------------------------------------------------------------------+
|                         1. ENTERPRISE DISCOVERY & COLLECTION (FEDERATED SPOKES)                             |
|                                                                                                             |
|  [MULTI-CLOUD APIs]          [K8s & MICROSERVICES]        [AI / LLM PLATFORMS]        [HYBRID & LEGACY]     |
|  +-----------------------+   +-----------------------+    +----------------------+    +------------------+  |
|  | GCP / AWS / Azure     |   | GKE / EKS / AKS       |    | Model Registries /   |    | On-Prem VMs /    |  |
|  | Cloud Asset, KMS, ACM,|   | Service Mesh (Istio), |    | Vector DBs / GPU     |    | Bare Metal / HSM |  |
|  | KeyVault, AppGW, GLB  |   | Cert-Manager, Ingress |    | Inference Gateways   |    | (Agentless SSH / |  |
|  +-----------+-----------+   +-----------+-----------+    +----------+-----------+    | OSQuery / Nmap)  |  |
|              |                           |                           |                +--------+---------+  |
|  [CI/CD & ARTIFACTS]         [EXTERNAL PERIMETER]         [VENDOR & CLIENT DELIVERY]           |            |
|  +-----------------------+   +-----------------------+    +----------------------------------+ |            |
|  | JFrog Xray / Syft /   |   | External Attack       |    | Vendor TPRM Portal / CBOM Intake | |            |
|  | IBM CBOMkit (Source,  |   | Surface Mgmt (EASM) / |    | & Backstage Scaffolder (SaaS,    | |            |
|  | Containers, Python/Go)|   | testssl.sh Probes     |    | Client Enclaves, Appliances)     | |            |
|  +-----------+-----------+   +-----------+-----------+    +----------------+-----------------+ |            |
+--------------|---------------------------|---------------------------------|-------------------|------------+
               |                           |                                 |                   |
               +---------------------------+----------------+----------------+-------------------+
                                                            |
                                                            v  (OAuth / mTLS / Signed Upload)
+-------------------------------------------------------------------------------------------------------------+
|                               2. CENTRAL INGESTION & GOVERNANCE GATEWAY                                     |
|                                                                                                             |
|   +---------------------------------------+      +------------------------------------------------------+   |
|   | Multi-Cloud Landing Zone              | ---> | Schema Validator & Dead-Letter Queue (DLQ)           |   |
|   | (GCS / S3 Staging partitioned by:     |      | (Rejects malformed vendor/scanner files; tags        |   |
|   |  /bu-or-client/env/source/YYYY-MM-DD) |      |  source provenance & trust level)                    |   |
|   +---------------------------------------+      +--------------------------+---------------------------+   |
+-----------------------------------------------------------------------------|-------------------------------+
                                                                              |  Event-Driven (Pub/Sub / SQS)
                                                                              v
+-------------------------------------------------------------------------------------------------------------+
|                           3. ENTERPRISE DATA PROCESSOR (STATELESS WORKER POOL)                              |
|                                                                                                             |
|   +-------------------------+    +--------------------------------------+    +--------------------------+   |
|   | 1. Adapter Registry     | -> | 2. CMDB & Catalog Identity Resolver  | -> | 3. Cross-Layer Correlator|   |
|   | (Cloud, K8s, Legacy,    |    | (Maps IP/ARN/URI -> Backstage Entity,|    | (Links Code Repo -> Image|   |
|   |  AI/LLM, Vendor CBOMs)  |    |  ServiceNow CMDB, Practice/Client BU)|    |  -> Pod/VM -> Public LB) |   |
|   +-------------------------+    +--------------------------------------+    +------------+-------------+   |
|                                                                                           |                 |
|                                                                                           v                 |
|                                                                              +--------------------------+   |
|                                                                              | 4. Consultancy Risk      |   |
|                                                                              |    Scoring Engine        |   |
|                                                                              | (HNDL Data Shelf-Life +  |   |
|                                                                              |  Client SLA + Exposure)  |   |
|                                                                              +------------+-------------+   |
+-------------------------------------------------------------------------------------------|-----------------+
                                                                                            |
                                             +----------------------------------------------+
                                             |                                              |
                                             v                                              v
+-------------------------------------------------------------------------------------------------------------+
|                                   4. DUAL-PERSISTENCE ENTERPRISE STORAGE                                    |
|                                                                                                             |
|   +---------------------------------------------------+   +---------------------------------------------+   |
|   | Immutable CBOM Data Lake (GCS / Object Storage)   |   | Enterprise Inventory DB (PostgreSQL)        |   |
|   | - Canonical CycloneDX v1.6 JSON                   |   | - Multi-Tenant (Practice / Client / BU)     |   |
|   | - Cryptographically Signed for Client Audits &    |   | - Cryptographic Asset Graph & Lineage       |   |
|   |   Regulatory Compliance (DORA, NIST, CNSA 2.0)    |   | - Remediation SLA & Trend Analytics         |   |
|   +---------------------------------------------------+   +----------------------+----------------------+   |
+----------------------------------------------------------------------------------|--------------------------+
                                                                                   |
                       +-----------------------------------------------------------+
                       |                           |                               |
                       v                           v                               v
+-------------------------------------------------------------------------------------------------------------+
|                                  5. CONSUMPTION, GOVERNANCE & REMEDIATION                                   |
|                                                                                                             |
|   +---------------------------------+   +---------------------------------+   +-------------------------+   |
|   | Backstage Developer Portal      |   | CISO / Practice Leadership BI   |   | Automated Action & GRC  |   |
|   | - Service Owner PQC Tab         |   | - Readiness by Cloud/BU/Client  |   | - ServiceNow / Jira     |   |
|   | - AI/LLM & Microservice Bombs   |   | - Legacy Tech-Debt Heatmap      |   | - Vendor Contract TPRM  |   |
|   | - Self-Service PQC Cert/KMS     |   | - Audit Export (CycloneDX)      |   | - CI/CD Policy Gates    |   |
|   +---------------------------------+   +---------------------------------+   +-------------------------+   |
+-------------------------------------------------------------------------------------------------------------+
