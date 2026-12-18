# PQC Inventory Evaluation

*Draft, 17 December 2026. All record values are **examples**. Replace them with your own findings. Commands are read-only but have not been run against your environment.*

## 1. Concepts

| Term | Meaning |
|---|---|
| PQC migration | Replacing reliance on RSA, Diffie-Hellman and elliptic curves |
| SBOM | List of software components |
| CBOM | List of algorithms, keys, certificates and protocols, and where they are used |
| Key exchange | Sets up session keys. Recorded traffic can be decrypted later, so fix this early |
| Signature | Proves identity or integrity: certificates, tokens, images, commits |
| Hybrid | Classical and post-quantum together, such as X25519MLKEM768 |
| Symmetric | AES-256 and HMAC with strong keys do not need replacing |

**Evaluation loop:** find → record → enrich → prioritize → decide → pilot → verify.

## 2. Required attributes

| Attribute | Allowed values or format |
|---|---|
| Asset identifier | Unique ID, linked to CMDB |
| System name and CMDB reference | Name / CI number |
| Cryptographic function | Key exchange, signing, encryption at rest, MAC, hashing |
| Current algorithm and key size | For example RSA-2048 |
| Protocol context | TLS 1.3, X.509, JWT, SSH and so on |
| Data classification | Confidentiality lifetime: short (<2 years), medium (2–10), long (>10) |
| Priority tier | Phase 1, 2 or 3 |
| Owner | Team and lead contact |
| Target algorithm | Post-migration choice |
| Migration status | Not started, waiting on vendor, pilot, hybrid enabled, migrated, exception |
| Last verified | Date of the last observation |

Use **unknown** when you have no evidence. Do not guess.

## 3. Load balancer

### Find

```bash
gcloud compute forwarding-rules list
gcloud compute target-https-proxies list \
  --format="table(name,sslCertificates.basename(),certificateMap.basename(),sslPolicy.basename())"
gcloud compute ssl-policies list --format="table(name,profile,minTlsVersion)"
gcloud compute ssl-policies describe POLICY_NAME
```

For regional policies or proxies, add the region where the command requires it.

### Evaluate

```bash
# Needs OpenSSL 3.5+
openssl s_client -connect app.example.com:443 -servername app.example.com \
  -groups X25519MLKEM768 </dev/null
```

- A successful handshake shows that hybrid is **supported**. It does not show that every client uses it.
- Check for a TLS 1.0 or 1.1 minimum and for any post-quantum setting in the SSL policy.
- Check the load balancer to pod connection separately.

### Record

| Attribute | Example |
|---|---|
| Asset identifier | CRY-LB-001 |
| System / CMDB | Public GKE Ingress / CI-1001 |
| Function | Key exchange |
| Current algorithm | X25519 (classical) observed from some clients |
| Protocol context | TLS 1.3 |
| Data classification | Long |
| Priority | Phase 1 |
| Owner | Network team / lead TBD |
| Target | X25519MLKEM768 |
| Status | Pilot |
| Last verified | 2026-12-17 |

## 4. SSL certificates

### Find

```bash
gcloud compute ssl-certificates list \
  --format="table(name,type,managed.status,expireTime)"
gcloud certificate-manager certificates list
```

### Evaluate

```bash
# Leaf certificate stored in GCP (global resource)
gcloud compute ssl-certificates describe CERT_NAME --global \
  --format="value(certificate)" |
  openssl x509 -noout -text |
  grep -E "Signature Algorithm|Public Key Algorithm|Public-Key|ASN1 OID|Not After"

# Full chain as served
openssl s_client -connect app.example.com:443 -servername app.example.com \
  -showcerts </dev/null | grep -E "^ *[0-9] s:|a:PKEY"
```

**Urgent:** Chrome plans to stop trusting public chains with a P-256 CA key from **15 March 2027**. Check intermediates and the root, not only your own certificate. Private PKIs are not affected.

### Record

| Attribute | Example |
|---|---|
| Asset identifier | CRY-CERT-001 |
| System / CMDB | app.example.com / CI-1002 |
| Function | Signing (authentication) |
| Current algorithm | RSA-2048 |
| Protocol context | X.509 server certificate |
| Data classification | Short |
| Priority | Phase 2 (Phase 1 if the chain has a P-256 CA key) |
| Owner | PKI team / lead TBD |
| Target | PQC certificate when public CAs and clients support it |
| Status | Waiting on vendor |
| Last verified | 2026-12-17 |

## 5. Tokens and service account keys

| Token type | In PQC scope? |
|---|---|
| JWT signed with RS, PS, ES or EdDSA | Yes |
| JWT signed with HS256/384/512 | No replacement needed if the secret is strong |
| Random opaque token | The token itself, no; the TLS carrying it, yes |
| Service account key pair | Yes |

### Find and evaluate

```bash
# User-managed Google service account keys
gcloud iam service-accounts list --format="value(email)" |
while read sa; do
  echo "== $sa"
  gcloud iam service-accounts keys list --iam-account="$sa" --managed-by=user \
    --format="table(name.basename(),keyAlgorithm,validBeforeTime)" </dev/null
done

# Signing algorithms published by an OIDC issuer
JWKS=$(curl -s https://ISSUER/.well-known/openid-configuration | jq -r .jwks_uri)
curl -s "$JWKS" | jq '.keys[] | {kid, kty, alg, crv}'
```

Never paste live tokens or private keys into online decoders or the inventory. The account loop covers the current project only.

### Record

| Attribute | Example |
|---|---|
| Asset identifier | CRY-TOK-001 |
| System / CMDB | Agentic platform login / CI-1003 |
| Function | Signing |
| Current algorithm | RS256, RSA-2048 |
| Protocol context | JWT (OIDC) |
| Data classification | Short |
| Priority | Phase 2 |
| Owner | Identity team / lead TBD |
| Target | ML-DSA, when the identity provider and libraries support it |
| Status | Waiting on vendor |
| Last verified | 2026-12-17 |

## 6. Artifactory

### Evaluate

| Check | How |
|---|---|
| Inbound TLS | `openssl s_client -connect artifactory.example.com:443 -groups X25519MLKEM768 </dev/null` |
| Outbound TLS (database, storage, remotes, replication) | Configuration and connection logs |
| Signing keys | Keys Management screen: type and size |
| Image signatures | `cosign tree IMAGE` and pipeline review |
| Images stored there | `cbomkit-theia image IMAGE > cbom.json` (belongs to the app's owner) |

### Record

| Attribute | Example |
|---|---|
| Asset identifier | CRY-ART-001 |
| System / CMDB | Artifactory release signing / CI-1004 |
| Function | Signing |
| Current algorithm | GPG RSA-4096 |
| Protocol context | Release bundle signature |
| Data classification | Long (artifacts verified for years) |
| Priority | Phase 2 |
| Owner | DevSecOps team / lead TBD |
| Target | ML-DSA or SLH-DSA, when JFrog supports it |
| Status | Waiting on vendor |
| Last verified | 2026-12-17 |

## 7. GitHub

### Evaluate

```bash
# SSH key exchange (run from laptops and CI runners)
ssh -v git@github.com exit 2>&1 | grep "kex:"

# HTTPS
openssl s_client -connect github.com:443 -groups X25519MLKEM768 </dev/null

# Deploy key types
gh api repos/OWNER/REPO/keys \
  --jq '.[] | {title, type: (.key | split(" ")[0]), read_only}'

# Dependency SBOM (input for finding crypto libraries, not a CBOM)
gh api repos/OWNER/REPO/dependency-graph/sbom > sbom.spdx.json
```

### Record

| Attribute | SSH connection | Deploy key |
|---|---|---|
| Asset identifier | CRY-GH-001 | CRY-GH-002 |
| System / CMDB | GitHub / CI-1005 | GitHub / CI-1005 |
| Function | Key exchange | Signing (authentication) |
| Current algorithm | sntrup761x25519-sha512 | Ed25519 |
| Protocol context | SSH | SSH public key |
| Data classification | Medium | Short |
| Priority | Phase 1 | Phase 2 |
| Owner | DevSecOps team / lead TBD | Repo owner / lead TBD |
| Target | Keep hybrid | PQC SSH key when GitHub supports it |
| Status | Hybrid enabled | Waiting on vendor |
| Last verified | 2026-12-17 | 2026-12-17 |

## 8. CBOM entry format (CycloneDX 1.6)

Scanner output supplies the technical fields. Your attributes go in `properties`.

```json
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.6",
  "version": 1,
  "components": [
    {
      "type": "cryptographic-asset",
      "bom-ref": "CRY-TOK-001",
      "name": "RSA-2048",
      "cryptoProperties": {
        "assetType": "algorithm",
        "algorithmProperties": {
          "primitive": "signature",
          "parameterSetIdentifier": "2048",
          "cryptoFunctions": ["sign", "verify"]
        }
      },
      "properties": [
        { "name": "org:system", "value": "Agentic platform login" },
        { "name": "org:cmdbRef", "value": "CI-1003" },
        { "name": "org:protocolContext", "value": "JWT RS256" },
        { "name": "org:dataLifetime", "value": "short" },
        { "name": "org:priorityPhase", "value": "2" },
        { "name": "org:owner", "value": "Identity team / TBD" },
        { "name": "org:targetAlgorithm", "value": "ML-DSA" },
        { "name": "org:status", "value": "waiting-on-vendor" },
        { "name": "org:lastVerified", "value": "2026-12-17" }
      ]
    }
  ]
}
```

## 9. Sign-off checklist

- [ ] Every record has all attributes or an explicit "unknown"
- [ ] Findings confirmed against the live system
- [ ] Owner has reviewed each record
- [ ] CBOM validated against the CycloneDX schema
- [ ] Stored with restricted access, not in a public repository
