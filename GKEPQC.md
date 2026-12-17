# GKE PQC migration roadmap


**Goal:** protect long-lived data first, then move certificates and signing as vendor support arrives.

**Urgent:** Chrome plans to stop trusting public certificate chains with a P-256 CA key from **15 March 2027**.

| Phase and timing | GKE work | Exit criteria |
| --- | --- | --- |
| **0. Urgent fixes**, now to mid-Feb 2027 | Check public hostnames and SaaS certificate chains; replace affected ones | No public chain has a P-256 CA key |
| **1. Mobilize**, months 0–3 | Name owners; identify ingress type; check SSL policies and Ubuntu jump hosts | Owners and scope approved |
| **2. Discover**, months 1–6 | Inventory TLS secrets, certificates, KMS keys, images, CRDs, databases and vendors | Critical systems inventoried, gaps listed |
| **3. Pilot**, months 3–9 | Test hybrid TLS on one Go service, one Java service and one Kafka or database path | Performance and rollback accepted |
| **4. Protect transit**, months 6–24 | Roll out to ingress, jump hosts, internal services and data stores, highest risk first | Priority connections verified as hybrid |
| **5. Migrate trust**, months 12–36 | Pilot PQC PKI, image signing and identity; adopt as platforms support it | Priority trust chains migrated |
| **6. Retire and sustain**, year 3 onward | Remove classical-only options; monitor in CI/CD | Exceptions have owners and end dates |

**Owners to assign:** programme sponsor, platform (GKE), PKI, application teams, security, procurement.

**Measures:** critical systems inventoried; priority connections using hybrid; vendors with committed dates; open exceptions.

**Main risks:** unknown components, vendor readiness, older clients or proxies failing on larger handshakes, limited team capacity.

**Decisions needed now:** appoint the sponsor and owners, approve time for certificate fixes and discovery.
