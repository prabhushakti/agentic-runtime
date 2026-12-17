# This is AI Generated Content 
# PQC Migration High-Level Notes
 
*Updated 17 December 2026. Timings in Section 5 are proposed. Items marked **(verify)** have not been checked against the original source.*
 
## 1. Discovery and cryptographic inventory
 
- **Generate a CBOM** (Cryptographic Bill of Materials) using CycloneDX 1.6 or later across four layers: network (TLS, SSH, VPN), PKI (root and intermediate CAs), application (code, KMS, databases) and OT/ICS.
- **Automate, then confirm.** Scanners can give a first view of cloud-native estates in days to weeks. A complete inventory takes longer, and complex legacy or OT estates may need 6–18 months.
- **Record for each item:** owner, algorithm, protocol, data lifetime and vendor dependency.
- CERT-In guidance on CBOM, QBOM and SBOM elements **(verify)**.
 
## 2. Risk prioritization
 
- **Mosca's inequality:** if data shelf-life (X) + migration time (Y) > time until a cryptographically relevant quantum computer (Z), the asset is already at risk.
 
| Tier | Scope |
|---|---|
| 1: Immediate | Long-lived sensitive data exposed to harvest-now, decrypt-later. Fix key exchange first. |
| 2: Near-term | PKI trust anchors, CAs and code signing |
| 3: Planned | Session encryption protecting short-lived data |
 
- **Rank by** data lifetime, exposure, regulatory duty, criticality and migration effort.
- Turn on safe, supported hybrid settings early, even for Tier 3.
- **Three parallel tracks:** cryptography and crypto-agility; PKI and certificates; vendors and procurement.
 
## 3. Algorithms and crypto-agility
 
| Use | Algorithm | Suggested choice |
|---|---|---|
| Key establishment | ML-KEM (FIPS 203) | ML-KEM-768 by default; ML-KEM-1024 for CNSA 2.0 |
| Signatures and certificates | ML-DSA (FIPS 204) | ML-DSA-65 by default; ML-DSA-87 for CNSA 2.0 |
| Conservative signing, such as long-lived roots or firmware | SLH-DSA (FIPS 205) | Hash-based alternative to lattices; larger and slower signatures |
 
- HQC is selected as a backup key-establishment algorithm; check the status of its standard before planning on it.
- **Hybrid key exchange:** use X25519MLKEM768 in TLS 1.3 where supported. Treat hybrid as a transition step.
- **Crypto-agility:** keep algorithm choices in configuration, libraries or platform services, so changes need minimal code work.
- AES-256 does not need replacing.
 
## 4. Governance and deadlines
 
- **Sponsor:** CISO, with a cross-functional steering committee.
- **Owners:** cryptographic engineering, PKI, AppSec, cloud and infrastructure, procurement, GRC.
- **Procurement:** require standards-based support, dated vendor roadmaps and FIPS 140-3 validation plans where required.
 
| Source | Milestones |
|---|---|
| Chrome | **15 March 2027:** public certificate chains with a P-256 CA key stop being trusted. Private PKIs are not affected. |
| NIST IR 8547 | RSA, ECDSA, EdDSA and Diffie-Hellman deprecated after 2030, disallowed after 2035. NIST has said a more aggressive timeline will follow. |
| US federal (EO 14412) | High-value and high-impact systems: PQC key establishment by 31 December 2030, signatures by 31 December 2031 |
| US federal TLS 1.3 | Support required by January 2030 **(verify)** |
| UK NCSC | Discovery and plan by 2028; highest priority by 2031; complete by 2035 |
| India (DST, CERT-In, RBI) | Foundations and CBOM 2027–2028; CII and BFSI 2029; general enterprises 2033 **(verify, including CIAD-2026-0063 and whether these are proposals or requirements)** |
 
## 5. Phased execution roadmap
 
| Timing | Phase | Outcome |
|---|---|---|
| Now to mid-February 2027 | Urgent fixes | Affected public certificate chains replaced |
| Months 0–3 | Mobilize | Sponsor, owners and scope agreed |
| Months 1–6 | Discover | CBOM for critical systems; vendor assessments started |
| Months 3–9 | Prioritize and pilot | Tiers agreed; hybrid tested with rollback |
| Months 6–24 | Protect data in transit | Tier 1 connections verified as hybrid |
| Months 12–36 | Migrate trust | PQC PKI and signing piloted, then adopted as supported |
| Year 3 onward | Retire and sustain | Remaining tiers migrated; classical-only options removed; continuous monitoring |



