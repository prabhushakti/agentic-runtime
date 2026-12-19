![Sample React Backstage PQC Dashboard](prabhuIDP.jpg)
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
