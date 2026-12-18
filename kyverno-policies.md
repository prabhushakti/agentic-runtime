# Example Kyverno policies that support PQC readiness in GKE.
# All start in Audit mode. They check Kubernetes objects at admission and in
# background scans. They do NOT test live TLS. Adjust to your Kyverno version
# (newer releases move failureAction to rule level) and test with the Kyverno
# CLI before applying. Not run against your cluster.

# 1. Every Ingress and cert-manager Certificate must carry CBOM inventory labels.
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-crypto-inventory-labels
spec:
  validationFailureAction: Audit
  background: true
  rules:
    - name: require-cbom-labels
      match:
        any:
          - resources:
              kinds:
                - Ingress
                - cert-manager.io/v1/Certificate
      validate:
        message: "Add labels crypto.example.com/cbom-id and crypto.example.com/owner."
        pattern:
          metadata:
            labels:
              crypto.example.com/cbom-id: "?*"
              crypto.example.com/owner: "?*"
---
# 2. GKE external Ingress must reference a FrontendConfig (where the SSL policy is set).
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-frontendconfig-on-gce-ingress
spec:
  validationFailureAction: Audit
  background: true
  rules:
    - name: ingress-has-frontendconfig
      match:
        any:
          - resources:
              kinds:
                - Ingress
              annotations:
                kubernetes.io/ingress.class: "gce"
      validate:
        message: "GKE Ingress must set the networking.gke.io/v1beta1.FrontendConfig annotation."
        pattern:
          metadata:
            annotations:
              networking.gke.io/v1beta1.FrontendConfig: "?*"
---
# 3. FrontendConfig must name an SSL policy.
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-ssl-policy-in-frontendconfig
spec:
  validationFailureAction: Audit
  background: true
  rules:
    - name: frontendconfig-has-sslpolicy
      match:
        any:
          - resources:
              kinds:
                - networking.gke.io/v1beta1/FrontendConfig
      validate:
        message: "FrontendConfig must set spec.sslPolicy to a reviewed SSL policy."
        pattern:
          spec:
            sslPolicy: "?*"
---
# 4. cert-manager Certificates must not use RSA keys under 2048 bits.
# This is classical hygiene. It does not make anything post-quantum.
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: restrict-weak-certificate-keys
spec:
  validationFailureAction: Audit
  background: true
  rules:
    - name: no-small-rsa
      match:
        any:
          - resources:
              kinds:
                - cert-manager.io/v1/Certificate
      validate:
        message: "RSA keys below 2048 bits are not allowed."
        deny:
          conditions:
            all:
              - key: "{{ request.object.spec.privateKey.algorithm || 'RSA' }}"
                operator: Equals
                value: RSA
              - key: "{{ request.object.spec.privateKey.size || `2048` }}"
                operator: LessThan
                value: 2048
