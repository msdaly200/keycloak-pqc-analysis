# Domain 48 — Realm JWKS Endpoint — Key Serialisation

[← Back to PQC Overview](../pqc_overview.html)

## What is this?

Public JWKS endpoint (`/protocol/openid-connect/certs`) that exposes realm public keys. Clients fetch this to verify tokens and encrypt to the realm.

## Gap

**GAP-26 RESOLVED:** An AKP branch was added to `JWKSServerUtils.toJwk()` in commit `1b9c9a889a` (#55099, closes #44142).

**File:** `services/src/main/java/org/keycloak/protocol/oidc/utils/JWKSServerUtils.java:66-67`

**Code at HEAD:**

```java
if (key.getType().equals(KeyType.RSA)) {
    b.rs256((PublicKey) key.getPublicKey());
} else if (key.getType().equals(KeyType.EC)) {
    b.ec((PublicKey) key.getPublicKey());
} else if (key.getType().equals(KeyType.OKP)) {
    b.okp((PublicKey) key.getPublicKey());
} else if (key.getType().equals(KeyType.AKP)) {
    b.akp((PublicKey) key.getPublicKey());
}
```

**Remaining considerations:**
While ML-DSA realm public keys are now serialized to the public JWKS endpoint, end-to-end token signing requires signature provider factories and default bootstrap integration. Additionally, AKP JWK thumbprints (GAP-1) remain open.

## Current PQC State

**PARTIAL** (GAP-26 resolved; end-to-end signing and AKP thumbprints pending)

## Required Changes

1. ✅ **JWKSServerUtils.toJwk() AKP branch** — Implemented in commit `1b9c9a889a`.
2. ⏳ **AKP JWK Thumbprint (GAP-1)** — Implement AKP thumbprints in `JWKSUtils.computeThumbprint()`.

## Dependencies

- **GAP-1** — JWK Thumbprint for AKP keys (tracked under [#52815](https://github.com/keycloak/keycloak/issues/52815))

## GitHub Issue Status

- **GAP-26** resolved in [#55099](https://github.com/keycloak/keycloak/pull/55099) (closes [#44142](https://github.com/keycloak/keycloak/issues/44142)).
- **GAP-1** tracked under [#52815](https://github.com/keycloak/keycloak/issues/52815).

---

> Part of [#43690](https://github.com/keycloak/keycloak/issues/43690) — PQC Readiness
