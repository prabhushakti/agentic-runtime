# Worked Example: PQC Migration of a Public GKE Ingress Load Balancer and Its Certificates

*Hypothetical walkthrough, 17 December 2026. Names, numbers and results are **examples**. Commands are read-only unless marked **CHANGE** and have not been run against your environment.*

**Resource:** the public Ingress for `app.example.com`, plus the certificates it serves.
**Why this one first:** it is internet-facing, so recorded traffic is exposed to harvest-now-decrypt-later, and Chrome's 15 March 2027 deadline for P-256 CA chains applies to it.

## Step 0: Define the boundary (day 1)

The resource is a chain of parts. Write down each one, since each has its own crypto.

| Part | What it does | Crypto involved |
|---|---|---|
| Client to load balancer | Browsers, APIs, partners connect | TLS key exchange, server certificate |
| SSL policy | Sets minimum TLS and allowed settings | Protocol and cipher rules |
| Certificate and chain | Proves the server's identity | Signature algorithms, CA keys |
| Load balancer to pods | Backend hop | HTTP or HTTPS, certificates |
| Certificate source | Google-managed, Certificate Manager, pre-shared or Kubernetes Secret | Renewal, CA choice |

**Out of scope for this resource:** pod-to-pod traffic and application logic. They get their own records.

**Done when:** you have a one-line owner and a list of the five parts.

## Step 1: Inventory what exists (day 1–2)

```bash
# How traffic is wired
kubectl get ingress -A -o wide
kubectl get managedcertificate,frontendconfig -A
kubectl get ingress INGRESS -n NAMESPACE -o yaml   # note annotations and tls sections

gcloud compute forwarding-rules list --global \
  --format="table(name,IPAddress,target.basename())"
gcloud compute target-https-proxies describe PROXY --global \
  --format="yaml(sslCertificates,certificateMap,sslPolicy,urlMap)"
gcloud compute ssl-policies describe POLICY_NAME --global
gcloud compute backend-services list --global --format="table(name,protocol)"

# Certificates
gcloud compute ssl-certificates list \
  --format="table(name,type,managed.status,expireTime)"
gcloud certificate-manager certificates list
```

Add the regional variants (`--region`) if you use regional load balancers.

**Record:** proxy name, certificate names, policy name, backend protocol, certificate source.
**Done when:** every public hostname maps to one proxy, one certificate set and one policy.

## Step 2: Observe what is actually negotiated (day 2–3)

Configuration shows intent. Testing shows behavior.

```bash
HOST=app.example.com

# 1. Hybrid post-quantum key exchange (OpenSSL 3.5+)
openssl s_client -connect $HOST:443 -servername $HOST \
  -groups X25519MLKEM768 </dev/null 2>&1 | grep -E "Negotiated TLS1.3 group|Protocol|Cipher"

# 2. Do classical-only clients still work?
openssl s_client -connect $HOST:443 -servername $HOST -groups X25519 </dev/null 2>&1 | grep -E "group|Protocol"

# 3. TLS versions (expect 1.0/1.1 to fail)
for v in tls1_1 tls1_2 tls1_3; do
  echo "== $v"; openssl s_client -connect $HOST:443 -servername $HOST -$v </dev/null 2>&1 | grep -E "Protocol|alert|error" | head -2
done

# 4. Full certificate chain and CA key types
openssl s_client -connect $HOST:443 -servername $HOST -showcerts </dev/null 2>/dev/null |
  awk '/BEGIN CERT/{c++} {print > "chain" c ".pem"}'
for f in chain*.pem; do
  echo "== $f"
  openssl x509 -in $f -noout -subject -issuer -text 2>/dev/null |
    grep -E "subject=|issuer=|Signature Algorithm|Public Key Algorithm|Public-Key|ASN1 OID|Not After" | head -8
done
```

**Read the results:**
- Hybrid group negotiated: the frontend supports it.
- Classical group also works: older clients are not locked out.
- `prime256v1` (P-256) on an **intermediate or root** line: affected by the March 2027 change. Your own leaf certificate's key type is a separate matter.
- The served chain omits the root. Look up the root of the issuing CA separately.

**Also collect client evidence.** Ask whether your load balancer logs record TLS version or cipher. If so, count the share of older clients before changing any policy. If not, test with the real client types listed in Step 6.

**Done when:** you have saved outputs, with date, in an evidence folder.

## Step 3: Draft the CBOM entries (day 3)

Create one entry for each separate cryptographic fact.

| ID | Function | Current algorithm | Protocol context | Observed result |
|---|---|---|---|---|
| CRY-LB-001 | Key exchange | X25519MLKEM768 offered, X25519 also accepted | TLS 1.3 | Hybrid works |
| CRY-LB-002 | Policy | Minimum TLS 1.2 | SSL policy | TLS 1.1 refused |
| CRY-CERT-001 | Signing (server identity) | ECDSA P-256 leaf | X.509 | Expires 2027-02-10 |
| CRY-CERT-002 | Signing (CA) | ECDSA P-256 intermediate | X.509 chain | **Affected by 15 March 2027** (example) |
| CRY-LB-003 | Backend hop | HTTP, no encryption | LB to pod | Gap |

**Done when:** every entry has a row, with "unknown" wherever evidence is missing.

## Step 4: Enrich with business data (day 3–5)

Scanners do not know these. Ask people.

| Field | CRY-LB-001 | CRY-CERT-002 | CRY-LB-003 |
|---|---|---|---|
| System / CMDB | Public Ingress / CI-1001 | Public Ingress / CI-1001 | Public Ingress / CI-1001 |
| Data lifetime | Long (customer financial data) | Short | Long |
| Priority | Phase 1 | Phase 1 (deadline) | Phase 1 |
| Owner | Network team / lead TBD | PKI team / lead TBD | Platform team / lead TBD |

**Done when:** each entry has an owner who has confirmed it.

## Step 5: Decide the action for each finding (week 1)

| Finding | Options | Decision (example) |
|---|---|---|
| Hybrid already negotiated | Leave; document | Verify only, no change |
| P-256 CA in chain | Reissue from a different CA or chain; use Certificate Manager with another CA; ask the provider for its plan | Reissue, owner PKI team |
| Backend hop in HTTP | Enable HTTPS to backends; use mesh or app TLS | Plan for Phase 2, risk accepted until then |
| Policy minimum TLS | Keep 1.2 unless client data supports 1.3 only | No change |

One report on the March change says Google's own WE1 intermediate is among the affected CAs. Do not assume Google-managed certificates are safe: **check your served chain and watch the announcements from Google and your CA.**

**Done when:** each finding has a decision, an owner and a date, or a documented risk acceptance.

## Step 6: Plan the change and tests (week 1–2)

**Test matrix (non-prod first):**

| Client | Why |
|---|---|
| Current Chrome, Firefox, Safari | Browser users |
| `curl` on OpenSSL 3.0 and 3.5 | Classical and hybrid clients |
| Java and Go services calling the endpoint | Libraries behave differently |
| Partner integrations, mobile apps | Cannot be upgraded quickly |
| Monitoring probes (Dynatrace, ThousandEyes) | They must still connect |

**Risks to test:** larger handshakes failing through old proxies or firewalls; clients pinning a certificate or CA; renewals failing.

**Rollback:** keep the old certificate and policy until the new one passes. The rollback step is to re-attach them.

**Done when:** test plan, change window and rollback are approved.

## Step 7: Implement (week 2–3)

Only change what Step 5 decided.

```bash
# CHANGE (example): create an explicit SSL policy
gcloud compute ssl-policies create ssl-pol-modern \
  --profile MODERN --min-tls-version 1.2
```

```yaml
# CHANGE (example): attach the policy to the GKE Ingress
apiVersion: networking.gke.io/v1beta1
kind: FrontendConfig
metadata:
  name: pqc-frontend
spec:
  sslPolicy: ssl-pol-modern
---
# In the Ingress metadata.annotations:
#   networking.gke.io/v1beta1.FrontendConfig: "pqc-frontend"
```

For a certificate chain fix: issue the replacement, attach it **alongside** the old one, test, then remove the old one.

**Done when:** the change is live in non-prod, then prod.

## Step 8: Verify and update the CBOM (same day)

1. Re-run every Step 2 command and save the new outputs.
2. Compare before and after.
3. Update status and last-verified dates.

| ID | Status | Evidence | Verified |
|---|---|---|---|
| CRY-LB-001 | Hybrid enabled | `evidence/2026-12-18-groups.txt` | 2026-12-18 |
| CRY-CERT-002 | Migrated (chain replaced) | `evidence/2026-12-18-chain.txt` | 2026-12-18 |
| CRY-LB-003 | Exception, Phase 2 | Risk acceptance RA-0042 (example) | 2026-12-18 |

**Done when:** every changed entry has new evidence. A change without evidence is not "done".

## Step 9: Sign-off and handover (week 3)

- Owner approves each entry.
- Security reviews exceptions and sets their end dates.
- Store the CBOM and evidence with restricted access.
- Tell the wider team what changed.

## Step 10: Keep it true (ongoing)

| Control | How |
|---|---|
| Certificate expiry | Alert 30 and 14 days before expiry |
| Policy drift | Alert on SSL policy and proxy changes; add a CI check on Ingress manifests |
| Re-verification | Repeat Step 2 quarterly and after major changes |
| New hostnames | Require a CBOM entry before launch |
| Future migration | When public CAs and clients support PQC certificates, revisit the certificate entries |

## Final CBOM for this resource (CycloneDX 1.6, example)

```json
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.6",
  "version": 2,
  "metadata": {
    "timestamp": "2026-12-18T10:00:00Z",
    "properties": [{ "name": "org:note", "value": "EXAMPLE, not real findings" }]
  },
  "components": [
    {
      "type": "cryptographic-asset",
      "bom-ref": "CRY-LB-001",
      "name": "TLS 1.3 key exchange, public Ingress",
      "cryptoProperties": {
        "assetType": "protocol",
        "protocolProperties": { "type": "tls", "version": "1.3" }
      },
      "properties": [
        { "name": "org:system", "value": "Public GKE Ingress" },
        { "name": "org:cmdbRef", "value": "CI-1001" },
        { "name": "org:function", "value": "key-exchange" },
        { "name": "org:currentAlgorithm", "value": "X25519MLKEM768 (X25519 also accepted)" },
        { "name": "org:dataLifetime", "value": "long" },
        { "name": "org:priorityPhase", "value": "1" },
        { "name": "org:owner", "value": "Network team / TBD" },
        { "name": "org:targetAlgorithm", "value": "X25519MLKEM768; retire classical-only later" },
        { "name": "org:status", "value": "hybrid-enabled" },
        { "name": "org:lastVerified", "value": "2026-12-18" }
      ]
    },
    {
      "type": "cryptographic-asset",
      "bom-ref": "CRY-CERT-002",
      "name": "Issuing CA certificate in served chain",
      "cryptoProperties": {
        "assetType": "certificate",
        "certificateProperties": { "certificateFormat": "X.509" }
      },
      "properties": [
        { "name": "org:system", "value": "Public GKE Ingress" },
        { "name": "org:cmdbRef", "value": "CI-1001" },
        { "name": "org:function", "value": "signing" },
        { "name": "org:currentAlgorithm", "value": "RSA-2048 (replaced P-256 chain)" },
        { "name": "org:dataLifetime", "value": "short" },
        { "name": "org:priorityPhase", "value": "1" },
        { "name": "org:owner", "value": "PKI team / TBD" },
        { "name": "org:targetAlgorithm", "value": "PQC certificate when public CAs support it" },
        { "name": "org:status", "value": "migrated-interim" },
        { "name": "org:lastVerified", "value": "2026-12-18" }
      ]
    },
    {
      "type": "cryptographic-asset",
      "bom-ref": "CRY-LB-003",
      "name": "Load balancer to pod hop",
      "cryptoProperties": {
        "assetType": "protocol",
        "protocolProperties": { "type": "other" }
      },
      "properties": [
        { "name": "org:system", "value": "Public GKE Ingress" },
        { "name": "org:cmdbRef", "value": "CI-1001" },
        { "name": "org:function", "value": "key-exchange" },
        { "name": "org:currentAlgorithm", "value": "none (HTTP)" },
        { "name": "org:dataLifetime", "value": "long" },
        { "name": "org:priorityPhase", "value": "1" },
        { "name": "org:owner", "value": "Platform team / TBD" },
        { "name": "org:targetAlgorithm", "value": "HTTPS with hybrid key exchange" },
        { "name": "org:status", "value": "exception" },
        { "name": "org:lastVerified", "value": "2026-12-18" }
      ]
    }
  ]
}
```

## Exit checklist

- [ ] Boundary and owner agreed
- [ ] Inventory commands run; outputs saved
- [ ] Live tests run for key exchange, versions and chain
- [ ] CBOM entries have all required attributes
- [ ] Decision and date for each finding
- [ ] Tests and rollback approved
- [ ] Change applied and re-verified
- [ ] Exceptions have an owner and end date
- [ ] Monitoring and re-verification scheduled

## Reusing this for other resources

Replace Step 0's parts and Step 2's tests. The sequence stays: **define, inventory, observe, record, enrich, decide, plan, change, verify, sign off, monitor.**
