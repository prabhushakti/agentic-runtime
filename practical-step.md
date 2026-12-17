**PQC migration then is about replacing the places where you rely on RSA, Diffie-Hellman or elliptic curves.** You aren't migrating workloads or rewriting apps wholesale. You're changing how connections are set up, how identities are proven and how things are signed.

**The scope test:** does it encrypt a connection, hold a certificate or key, or sign or verify something? If yes, it's in.

| Area | In Our setup | What migration means |
|---|---|---|
| Connections coming in | Load balancers, ingress | Hybrid key exchange |
| Connections inside | Service to service, Kafka, ELK, MongoDB, databases | TLS 1.3 with hybrid; flag anything unencrypted |
| Connections going out | Apps and agents calling APIs, Dynatrace, ThousandEyes, GitHub | Upgrade the client or ask the vendor |
| Admin access | Ubuntu jump hosts, SSH keys | Hybrid key exchange first, new key types later |
| Certificates and CAs | TLS Secrets, cert-manager, CRD webhooks | Fix P-256 chains now, PQC certificates later |
| Signing and identity | Images in Artifactory, CI/CD, JWTs, service accounts | PQC signatures when tools support them |
| Stored data | Disks, backups, KMS keys | Check keys that wrap or exchange other keys |

**Mostly out of scope:** AES-256 encryption, password hashing and application logic. A CRD or app with no cryptography of its own needs nothing beyond what the platform does.

## How to start

1. **Pick a small first scope:** one production cluster, its public endpoints and the jump hosts.
2. **Name one owner** and a contact each from platform, security and one app team.
3. **Run these read-only checks:**

```bash
# How traffic gets in
kubectl get ingressclass
kubectl get ingress,gateway,frontendconfig -A
kubectl get svc -A | grep LoadBalancer

# Certificates
kubectl get secrets -A --field-selector type=kubernetes.io/tls
kubectl get certificates.cert-manager.io -A
gcloud compute ssl-certificates list
gcloud certificate-manager certificates list

# TLS settings
gcloud compute ssl-policies list
```

An error for a resource type usually means it isn't installed or enabled, or you lack access.

4. **Put results in one sheet:** system, connection or key, current algorithm, data lifetime, owner, vendor, next action.
5. **Check every public hostname** for P-256 CA chains, using the script I gave earlier.

**Our first milestone, in about two weeks:** you know what's public, which certificates need replacing and who owns each item. You don't need to resolve every unknown first; list them as rows with an owner.

Run step 3 and paste the output, with hostnames and project names redacted and no key material. I'll help you turn it into the first inventory.


"In scope" here means it does cryptography or provides the library that does. "Check" means it depends on what you find.

| Area | Set up | Purpose | Migration steps | Scope |
|---|---|---|---|---|
| Edge | GKE Ingress, Gateway, load balancers, SSL policies | Public and internal entry | Verify TLS 1.3 and hybrid; fix certificate chains | In |
| In-cluster ingress | NGINX or similar, if used | Route traffic | Upgrade TLS library; configure hybrid | Check |
| Service mesh | Istio or Cloud Service Mesh, if present | Service-to-service mTLS | Check version and hybrid negotiation; plan PQC certificates later | Check |
| GKE platform | Control plane, nodes, node OS | Run workloads | Keep versions current; confirm Google's PQC support per connection | Check |
| Containers | Base images, runtimes, TLS libraries | Supply application cryptography | Inventory versions; upgrade shared base images; test | In |
| Applications | Polyglot, agent, DevSecOps and Angular/Go apps | Business functions and API calls | Find TLS clients, token signing and hardcoded algorithms; fix per runtime | In |
| Messaging and logs | Kafka, ELK | Data streams and search | Check client, broker and node TLS; pilot hybrid | In |
| Data stores | MongoDB, other databases | Store and serve data | Check TLS, replication, backups and key wrapping | In |
| Linux hosts and OS | Ubuntu jump hosts, other VMs | Admin access | Upgrade OpenSSH and OS; verify negotiated key exchange; inventory keys | In |
| Admin clients | Laptops, SSH, kubectl, CI runners | Initiate connections | Update clients; check VPNs and proxies | In |
| PKI | cert-manager, CAs, TLS Secrets, webhooks, CRDs that manage certificates | Identity and trust | Fix P-256 chains; assign owners; pilot PQC certificates | In |
| Keys and secrets | Cloud KMS, Secret Manager, HSMs | Protect and use keys | Inventory algorithms and users; plan replacement | In |
| Identity | OAuth, OIDC, JWT, service account keys | Authentication | List signing algorithms; track provider support | In |
| Supply chain | Artifactory, image signing, CI/CD, GitHub | Build and release | Check TLS and SSH now; move signatures when supported | In |
| Monitoring and tools | Dynatrace, ThousandEyes, SonarQube, Chaos Monkey | Operations and testing | Check agent and SaaS connections; ask vendors | In if they use TLS or keys |
| Network links | VPNs, Interconnect, partner connections | Connect sites and partners | Identify encryption and endpoints; ask for PQC plans | Check |
| Unknowns | Unlisted tools and services | To be established | Discover, assign an owner, apply the scope test | Check |

For Our first pass, take **Edge, Linux hosts and PKI**, since they are manageable and include the certificate deadline. Add the other rows as Our inventory finds them.
**Run every area through the same phases.** What differs is the tool, the priority and how long you wait on vendors. Phase 0 (owners and urgent certificate fixes) starts it off.

| Area | Discover | Priority | Pilot and migrate | Done when |
|---|---|---|---|---|
| Edge and ingress | List endpoints, policies, chains | Tier 1; P-256 urgent | Test in non-prod, then roll out hybrid | Hybrid verified, chains fixed |
| Linux hosts and admin clients | SSH versions and keys | Tier 1 | Upgrade one host, then the rest | Hybrid SSH negotiated |
| Containers and apps | Images, runtimes, outbound calls | By data lifetime | One service per language | Priority apps verified |
| Mesh and GKE platform | Versions, mTLS paths | By data carried | Upgrade and test | Support confirmed per path |
| Kafka, ELK, databases | Client, node and replication TLS | Tier 1 for long-lived data, else 3 | One cluster or database first | No unintended plaintext; priority paths hybrid |
| PKI, keys and identity | Certificates, algorithms, owners | Tier 2 | Fix weak items; pilot PQC signatures when supported | Priority trust chains migrated |
| Supply chain | TLS paths, signing keys | TLS by data; signing Tier 2 | Upgrade TLS, later signing | Signatures verified in deployment |
| Vendors, tools, network links | Questionnaire and endpoint checks | By data exposed | Enable vendor support | Committed date or accepted exception |
| Unknowns | Scans and traffic review | Unranked until identified | Assign, then join a row above | Owner and tier recorded |

The last phase, retire and sustain, applies to all: remove classical-only options when clients are ready, and check new deployments for drift.

**Worked example: jump hosts**

1. **Discover:** run `ssh -V` and check the negotiated key exchange from real clients.
2. **Prioritize:** Tier 1, since admin sessions can carry sensitive data.
3. **Pilot:** upgrade one host, test access and keep a rollback route.
4. **Migrate:** roll out to the remaining hosts.
5. **Sustain:** record host key types for later signature migration, and recheck after image updates.

**The Discover phase (Phase 1) creates the CBOM**, which is the "Discover" column in the last table. Later phases use it to set priorities and track changes.

No single tool builds all of it. You merge several sources into one inventory:

| Source | What it captures | Possible tool |
|---|---|---|
| Source code | Crypto calls and hardcoded algorithms | CBOMkit's scanner, which has a SonarQube plugin (limited language coverage) |
| Container images | Certificates, keys, crypto libraries and config files | cbomkit-theia against images in Artifactory |
| Live connections | TLS and SSH algorithms actually negotiated | `openssl s_client`, `ssh -v`, network scanners |
| Cloud and cluster | Certificates, KMS keys, SSL policies, TLS Secrets | `gcloud` and `kubectl` exports |
| Vendors and SaaS | What you can't scan | Questionnaire |

The output is ideally a **CycloneDX 1.6+ file** (JSON or XML). Each entry records the algorithm or certificate and where it's used. Add owner, data lifetime, priority and status, in the file or in a linked sheet.

**To start:** you don't need a full automated CBOM in week one. The `kubectl` and `gcloud` checks plus a spreadsheet give you a first inventory. Then add image scans, and automate them in Our DevSecOps pipeline so the CBOM stays current.

In Our sonarqube case, confirm you actually run it and which version before counting on the plugin.

I'll check the current state of the tools before listing them.

There's no complete list of tools, and no single open-source tool covers everything. This combination covers Our stack.

## Tools by layer

| Layer | Google Cloud or commercial | Open source | Manual |
|---|---|---|---|
| Cloud resources | Cloud Asset Inventory, KMS PQC insights, Wiz | Custom scripts | Console review |
| GKE objects | Wiz | `kubectl`, `openssl` | Review operators and CRDs |
| Container images | Wiz | [cbomkit-theia](https://github.com/cbomkit/cbomkit-theia), cdxgen | Check Dockerfiles and base images |
| Source code | SonarQube Advanced Security, Wiz Code | [sonar-cryptography](https://github.com/PQCA/sonar-cryptography) (Java, Python, Go), cdxgen | Review JWT, signing and TLS code, especially Angular/Node |
| TLS endpoints | Wiz (check coverage) | testssl.sh, `openssl s_client` | Confirm from real clients |
| SSH and Linux | Wiz (check coverage) | ssh-audit, `ssh -v` | `ssh -V`, `openssl version`, key review |
| Vendors and SaaS | Vendor reports | None that replaces asking | Questionnaire |

## Google Cloud commands

```bash
ORG=Our-org-id
gcloud asset search-all-resources --scope=organizations/$ORG \
  --asset-types="cloudkms.googleapis.com/CryptoKey,compute.googleapis.com/SslCertificate,compute.googleapis.com/SslPolicy,certificatemanager.googleapis.com/Certificate,privateca.googleapis.com/CertificateAuthority,secretmanager.googleapis.com/Secret,compute.googleapis.com/VpnTunnel,sqladmin.googleapis.com/Instance" \
  --format="csv(assetType,name,project,location)" > gcp-crypto-assets.csv
```

This lists resources, not all their algorithms. For KMS keys, Google's [PQC insights page](https://docs.cloud.google.com/kms/docs/view-pqc-insights) has commands that filter by algorithm.

## GKE and hosts

```bash
# Images actually running
kubectl get pods -A -o jsonpath='{..image}' | tr ' ' '\n' | sort -u > images.txt

# Public certificate details from TLS Secrets (never reads private keys)
kubectl get secrets -A --field-selector type=kubernetes.io/tls \
  -o jsonpath='{range .items[*]}{.metadata.namespace}{" "}{.metadata.name}{" "}{.data.tls\.crt}{"\n"}{end}' |
while read ns name crt; do
  echo "== $ns/$name"
  echo "$crt" | base64 -d | openssl x509 -noout -text |
    grep -E "Signature Algorithm|Public Key Algorithm|ASN1 OID|Public-Key|Not After"
done

# One image, one SSH host, one endpoint
cbomkit-theia image IMAGE > cbom.json
ssh-audit jump-host.example.com
testssl.sh https://app.example.com
```

The Secret loop shows only the first certificate in each chain, so check full chains separately.

## Cautions

- **Scanner versions matter.** In one [published lab test](https://github.com/itornaza/pqc-lab), testssl.sh 3.2.5 saw X25519MLKEM768 but sslyze 6.3.1 did not.
- **Protect the output.** CBOMs and scan results map Our weak points, and some scanners also detect secrets.
- **Vet small GitHub projects** before running them near production.
- **Manual checks remain** for data lifetime, ownership, unlisted systems and vendor plans.

**Suggested order:** cloud inventory, TLS Secrets and endpoints, running images, then source code. Merge results into one sheet with asset, location, algorithm, owner, data lifetime, source and next action.
How the merge works
Keep each scanner's CycloneDX file as evidence.
Convert gcloud, kubectl and manual results into the same columns.
Add owner, data lifetime, tier and status, which scanners won't know.
Remove duplicates, then load the table into the dashboard.

# Important schema for an ideal master governance record, though individual scanners should not be forced to output all 11 fields directly.
- Asset identifier: a unique reference, linked to the CMDB record
- System name and CMDB reference
- Cryptographic function: key exchange, signing, encryption at rest, MAC, or hashing
- Current algorithm and key size: for example, RSA-2048 signing, ECDH P-256 key exchange
- Protocol context: TLS 1.3 cipher suite, X.509 certificate, IKEv2 SA, or equivalent
- Data classification: confidentiality lifetime category
- Migration priority tier: Phase 1, 2, or 3
- Assigned owner: team name and lead contact
- Target algorithm post-migration
- Migration status
- Last verified date

# Limitaton of tools i.e wiz
Instead, individual scanners emit raw technical telemetry (ideally in CycloneDX v1.6/1.7 JSON where supported), which you then merge and enrich with organizational context (CMDB links, data lifetime, priority tier, owner, and migration status).
Wiz can automate roughly 70–80% of this inventory, particularly the technical discovery and continuous verification, but it has specific structural and governance limitations that require a CMDB or tracking layer alongside it.

1. How Our 11 Fields Split Between Scanners and Governance

The CycloneDX CBOM Specification natively captures technical cryptographic facts, while business and program-tracking fields live as custom properties (properties[]) in CycloneDX or as columns in Our master CMDB/spreadsheet:

Our Required Field	Captured by Scanners?	How It Is Populated
1. Cryptographic function
	Yes (Native)	CycloneDX cryptoFunctions (e.g., key-exchange, sign, encrypt, digest).
2. Current algorithm & key size
	Yes (Native)	CycloneDX algorithmProperties + parameterSetIdentifier (e.g., RSA-2048, ECDH P-256).
3. Protocol context
	Yes (Native)	CycloneDX protocolProperties / certificateProperties (e.g., TLS 1.3, X.509).
4. Last verified date
	Yes (Native)	CycloneDX metadata.timestamp or Wiz last-scanned timestamp.
5. Asset identifier & CMDB ref
	Partial	Scanners output cloud IDs/PURLs; you map these to Our CMDB CI ID.
6. System name
	Partial	Derived from GKE namespace/labels, GCP project, or Artifactory repo name.
7. Data classification / lifetime
	No (Enriched)	Added via Wiz DSPM tags, CMDB metadata, or manual team input.
8. Migration priority tier
	No (Enriched)	Calculated from data lifetime + exposure (Mosca inequality: Phase 1, 2, or 3).
9. Assigned owner
	Partial	Pulled from GCP tags, GKE labels, GitHub CODEOWNERS, or CMDB.
10. Target algorithm
	Partial	Mapped via policy rules (e.g., RSA-2048 \(\rightarrow \) ML-DSA-65; ECDH \(\rightarrow \) ML-KEM-768).
11. Migration status
	No (Tracked)	Tracked in Our governance sheet/Jira/Wiz Issues (Not Started, Pilot, Verified).

Note on individual tools: Tools like cbomkit-theia and sonar-cryptography natively output CycloneDX JSON. Tools like gcloud, kubectl, testssl.sh, and ssh-audit output plain text or custom JSON, so you convert their outputs into Our unified CSV/CycloneDX table during the merge step rather than rewriting the tools.

2. What Wiz Can Do Natively vs. Its Limitations

The Wiz for PQC Readiness Framework surfaces a live cryptographic inventory in the Wiz Security Graph, mapping directly to several of Our columns:

What Wiz Handles Well

• Technical Discovery & Verification. Automatically populates cryptographic function, algorithm, key size, protocol context (GCE Ingress TLS, Ubuntu SSH, container certs), and last verified date continuously.
• Three-Phase Priority Mapping. Wiz groups findings into Urgent (broken classical crypto), Immediate (HNDL key exchange risk), and Long-Term (PKI/signatures), and includes a Technology Intel Center showing target PQC versions per technology.
• Context Enrichment. If you use Wiz DSPM and cloud resource tags (owner, cmdb-id, data-classification), Wiz correlates cryptographic assets with sensitive data stores and team owners automatically.

Key Wiz Limitations to Plan Around

• No Native 11-Column CBOM Governance Export. Wiz generates CycloneDX SBOMs natively, while its PQC inventory lives inside the Wiz Security Graph / Cryptographic Readiness Board (exportable via CSV or GraphQL API) rather than a turnkey, CMDB-linked 11-column CycloneDX CBOM file.
• No Automated Mosca Data-Lifetime Scoring. Wiz knows if an asset is internet-facing or holds PII (with DSPM), but it cannot automatically calculate Our organization's specific confidentiality lifetime (e.g., 7-year financial retention vs. 25-year medical/IP secrecy) without custom tags.
• SaaS & Third-Party Blind Spots. Wiz cannot inspect the internal TLS/crypto posture of external SaaS platforms (MongoDB Atlas, JFrog Artifactory SaaS, Dynatrace, ThousandEyes) beyond testing their public TLS handshakes. You still need vendor questionnaires and manual rows in Our master inventory.
• Migration Workflow State. Wiz tracks issues as Open or Resolved, so multi-stage migration statuses (e.g., Vendor Pending, Non-Prod Pilot, Hybrid Enabled, Classical Retired) are better tracked in Jira, ServiceNow CMDB, or Our master inventory sheet.

Practical Recommendation

Let Wiz (plus cbomkit-theia / gcloud / kubectl) act as Our automated technical sensor feed, and use a central master table (or CMDB custom table) with Our exact 11 columns as Our program system of record. Sync the technical columns automatically via Wiz API/CSV exports and CycloneDX merges, while managing CMDB IDs, data lifetimes, and migration statuses in the master table.
If you'd like help setting up the master inventory structure, let me know:
• Whether you want a CSV/Markdown template pre-formatted with Our exact 11 columns and sample rows for GKE, Ubuntu jump hosts, and Artifactory
• Whether you want a Wiz GraphQL query example to pull cryptographic assets, tags, and last-verified dates directly into Our sheet

