# Domain 1 — Access Token / ID Token Signing

[← Back to PQC Overview](../pqc_overview.html)

**ML-DSA implementation plan**  
**GitHub Issues:** [#43692](https://github.com/keycloak/keycloak/issues/43692), [#50678](https://github.com/keycloak/keycloak/issues/50678) 

**Gaps:** GAP-15  
**Category:** PQC Readiness Gap Analysis

---

## Current PQC State

⚠️ **PARTIAL**

Early groundwork is in place but token signing cannot use ML-DSA end-to-end. `Algorithm.java` has `ML-DSA-44/65/87` string constants, `KeyType.AKP` exists, and JWK serialisation/parsing for AKP keys is fully implemented. What is missing is the signing infrastructure that connects these building blocks to the token signing pipeline.

### Existing Groundwork (no changes needed)

- `Algorithm.java` — `ML_DSA_44`, `ML_DSA_65`, `ML_DSA_87` constants (string values `"ML-DSA-44"`, `"ML-DSA-65"`, `"ML-DSA-87"`)
- `KeyType.AKP` — key type constant
- `AKPUtils.java` — DER prefix maps for all three security levels
- `JWKBuilder.akp()` — serialises ML-DSA public keys to JWK
- `JWKParser.toPublicKey()` — parses AKP JWKs back to `PublicKey`
- `AKPPublicJWK.java` — JWK representation class
- `DefaultTokenManager` — SPI-driven; picks up new providers automatically

---

## Required Changes — Summary

| # | File / Location | Change | Status |
|---|-----------------|--------|--------|
| 1 | `core/.../crypto/JavaAlgorithm.java` | Add ML-DSA constants + cases in `getJavaAlgorithm()` and `getKeyType()` | ⏳ Pending |
| 2 | `services/.../crypto/MLDsa{44,65,87}SignatureProviderFactory.java` | New classes (×3) — one factory per security level | ⏳ Pending |
| 3 | `services/.../crypto/MLDsaSignatureProvider.java` | New class — `SignatureProvider` using `KeyType.AKP` | ⏳ Pending |
| 4 | `META-INF/services/...SignatureProviderFactory` | Register the three new factories | ⏳ Pending |
| 5 | `services/.../keys/GeneratedMlDsaKeyProvider.java` | Loads stored ML-DSA keypair from component config | ✅ **Done** (`1b9c9a889a`) |
| 6 | `services/.../keys/GeneratedMlDsaKeyProviderFactory.java` | Generates keypair on first use, implements `createFallbackKeys()` (`mldsa-generated`) | ✅ **Done** (`1b9c9a889a`) |
| 7 | `META-INF/services/...KeyProviderFactory` | Register `GeneratedMlDsaKeyProviderFactory` | ✅ **Done** (`1b9c9a889a`) |

---

## 1. `core/src/main/java/org/keycloak/crypto/JavaAlgorithm.java`

### Add constants

```java
public static final String ML_DSA_44 = "ML-DSA-44";
public static final String ML_DSA_65 = "ML-DSA-65";
public static final String ML_DSA_87 = "ML-DSA-87";
```

### Add cases in `getJavaAlgorithm(String algorithm, String curve)`

Insert before the `default: throw` case:

```java
case Algorithm.ML_DSA_44:
    return ML_DSA_44;
case Algorithm.ML_DSA_65:
    return ML_DSA_65;
case Algorithm.ML_DSA_87:
    return ML_DSA_87;
```

### Add cases in `getKeyType(String keyAlgorithm)`

Insert before the `default: return KeyType.OCT` case:

```java
case Algorithm.ML_DSA_44:
case Algorithm.ML_DSA_65:
case Algorithm.ML_DSA_87:
    return KeyType.AKP;
```

**Note:** `getJavaAlgorithmForHash()` does NOT need a case for ML-DSA. ML-DSA (FIPS 204) is a stateless hash-based scheme that handles its own internal hashing — there is no separate pre-hash step exposed via JCA.

---

## 2. New `MLDsaSignatureProvider` + factories

### `services/.../crypto/MLDsaSignatureProvider.java`

Analogous to `EdDSASignatureProvider` but checks `KeyType.AKP` instead of `KeyType.OKP`:

```java
public class MLDsaSignatureProvider implements SignatureProvider {

    private final KeycloakSession session;
    private final String algorithm;

    public MLDsaSignatureProvider(KeycloakSession session, String algorithm) {
        this.session = session;
        this.algorithm = algorithm;
    }

    @Override
    public SignatureSignerContext signer() throws SignatureException {
        return new ServerAsymmetricSignatureSignerContext(session, algorithm);
    }

    @Override
    public SignatureSignerContext signer(KeyWrapper key) throws SignatureException {
        SignatureProvider.checkKeyForSignature(key, algorithm, KeyType.AKP);
        return new ServerAsymmetricSignatureSignerContext(key);
    }

    @Override
    public SignatureVerifierContext verifier(String kid) throws VerificationException {
        return new ServerAsymmetricSignatureVerifierContext(session, kid, algorithm);
    }

    @Override
    public SignatureVerifierContext verifier(KeyWrapper key) throws VerificationException {
        SignatureProvider.checkKeyForVerification(key, algorithm, KeyType.AKP);
        return new ServerAsymmetricSignatureVerifierContext(key);
    }

    @Override
    public boolean isAsymmetricAlgorithm() {
        return true;
    }
}
```

### `services/.../crypto/MLDsa44SignatureProviderFactory.java`

Following the pattern of `EdDSASignatureProviderFactory`. Repeat for `MLDsa65` and `MLDsa87` substituting `Algorithm.ML_DSA_65` / `Algorithm.ML_DSA_87`:

```java
public class MLDsa44SignatureProviderFactory implements SignatureProviderFactory {

    public static final String ID = Algorithm.ML_DSA_44;

    @Override
    public String getId() { return ID; }

    @Override
    public SignatureProvider create(KeycloakSession session) {
        return new MLDsaSignatureProvider(session, Algorithm.ML_DSA_44);
    }

    @Override
    public Set<String> getJwkPrivateKeyClaims() {
        return AKP_PRIVATE_JWK_CLAIMS;
    }
}
```

**Note:** `AKP_PRIVATE_JWK_CLAIMS` is a new constant (analogous to `OKP_PRIVATE_JWK_CLAIMS` in `SignatureProviderFactory`) that defines the private key claim names for the AKP JWK format.

---

## 4. Register `SignatureProviderFactory` services

Append to `services/src/main/resources/META-INF/services/org.keycloak.crypto.SignatureProviderFactory`:

```
org.keycloak.crypto.MLDsa44SignatureProviderFactory
org.keycloak.crypto.MLDsa65SignatureProviderFactory
org.keycloak.crypto.MLDsa87SignatureProviderFactory
```

---

## 5. `GeneratedMlDsaKeyProvider` + Factory (Implemented in `1b9c9a889a`)

`GeneratedMlDsaKeyProvider` and `GeneratedMlDsaKeyProviderFactory` (ID `mldsa-generated`, default algorithm ML-DSA-65) are implemented in `services/src/main/java/org/keycloak/keys/`, gated by `Profile.Feature.OAUTH_ML_DSA` (`oauth-ml-dsa`).

They implement `KeyProvider` and `KeyProviderFactory` directly and support fallback key generation via `createFallbackKeys()`. Key generation calls `KeyPairGenerator.getInstance(algorithm)` directly and is registered in `META-INF/services/org.keycloak.keys.KeyProviderFactory`.

---

## What Does NOT Need Changing

✅ **No changes needed:**
- `DefaultTokenManager` — already SPI-driven; picks up ML-DSA automatically once `SignatureProvider` is registered
- `JWKBuilder` / `JWKParser` / `AKPUtils` / `AKPPublicJWK` — already fully implemented for AKP keys
- Token verification path (`AuthenticationManager`, `LoginActionsService`) — already SPI-driven
- `Algorithm.java` / `KeyType.java` — constants already present

---

## Runtime Dependency

⚠️ **Runtime dependency:** The underlying JCA provider must supply ML-DSA. BouncyCastle BCPQC exposes `"ML-DSA-44"`, `"ML-DSA-65"`, `"ML-DSA-87"` as `KeyFactory` and `KeyPairGenerator` algorithm names. JDK 24+ includes ML-DSA natively. Confirm availability in both `crypto/default` and `crypto/fips` Keycloak distribution modules before merging.

---

> Part of [#43690](https://github.com/keycloak/keycloak/issues/43690) — PQC Readiness