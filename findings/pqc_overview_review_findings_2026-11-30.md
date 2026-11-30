# PQC Overview — Complete Accuracy Review

**Date of review:** 2026-11-30  
**Keycloak branch:** main (HEAD: `ae47baf966`, committed 2026-11-30 21:09 UTC; `git ls-remote` confirms it equals origin/main. The local clone was pulled during this review from `911435ba6b` to `ae47baf966`; the working tree has no uncommitted changes.)  
**Previous review HEAD:** `eafe81dd79` (2026-11-16) — **99 commits behind** current HEAD  
**Scope:** Every claim in every row, every GAP, and the "Files Evaluated" section  
**DOMAIN_COUNT:** 63 (`grep -c 'class="num"' pqc_overview.html`)  
**GAP_LIST:** GAP-1 … GAP-32 (32 GAPs)  
**FILE_LIST:** 324 distinct `*.java` tokens in the HTML (includes glob fragments)

**Method note / evidence levels.** Pre-flight, Section A, B1, B2, B3, B4 and the Part 5 recount were all executed against the live source. *File existence* (B1) was checked programmatically against `git ls-files` for every `*.java` token in the HTML; the only unresolved tokens are the expected ones (documented rename `AttestationX509CertificateValidator.java`, glob tokens `*SignatureProviderFactory`, `ES*/HS*/PS*/RS*SignatureProviderFactory`, `EcdhEsA*Kw…`, and `KwCekManagementProviderFactory.java`, which is the tail of that glob). *Line-number and algorithm/PQC-state claims* were re-verified with the B2/B3 greps (every row that cites a line number, hardcoded algorithm or "not yet implemented" state is covered). In addition, the diff `eafe81dd79..HEAD` (99 commits) was inspected for every changed non-test file that is named in the HTML, plus the files they call into, and the three commits with PQC impact (`1b9c9a889a`, `764fe21dfc`, `8f79eabc71`) were read in full. Rows whose prose is purely architectural (SPI-driven, "will inherit ML-DSA") were not re-derived line by line; they are marked "files ✅, no contradicting change at HEAD" unless the diff review found otherwise. JAR inspection (`bc-fips-2.1.3`, `bcprov-jdk18on-1.86`) was repeated.

**Headline result.** **The first PQC gap has been closed.** Commit `1b9c9a889a` (2026-11-16 16:00, "Add generated keys provider for ML-DSA (#55099)", closes #44142) landed a few hours *after* the previous review HEAD and adds `GeneratedMlDsaKeyProvider(Factory)` plus an AKP branch in `JWKSServerUtils.toJwk()`. That **resolves GAP-26** and **substantially resolves GAP-15**, and makes the prose of rows 1, 28, 30, 31, 46 and 48 stale. A second change, `764fe21dfc` (2026-11-26), adds experimental WebAuthn ML-DSA support, which **contradicts row 14** ("COSE has no ML-DSA assignment … No actionable Keycloak work"). The OID4VP multi-credential rework (`8f79eabc71`) shifted three cited line numbers by 10–35 lines and moved `TrustMaterialSdJwtIssuerResolver` to a different module. ML-DSA **token signing is still not possible end to end** (no `SignatureProviderFactory`, no `JavaAlgorithm` entry, `DefaultKeyProviders` bootstrap still RSA-only) and there is **no ML-KEM progress**. 30 GAPs remain fully open, GAP-15 is partially open and GAP-26 is resolved. Because code has changed, **rows 14, 28 and 48 move to PARTIAL**; the Status Distribution table, which is arithmetically correct for the HTML as it stands today (27 / 14 / 14 / 5 / 3 = 63), must become **25 / 14 / 17 / 5 / 2 = 63** once those moves are applied (Part 7C).

---

## Part 1 — Errors and Inaccuracies

### 1.1 — GAP-26 RESOLVED and GAP-15 substantially resolved: ML-DSA generated key provider and JWKS AKP serialisation now exist

**Severity:** RESOLVED (GAP-26), RESOLVED / partially open (GAP-15); **STALE** prose in rows 1, 28, 30, 31, 46, 48 and the gap tables  
**Commit:** `1b9c9a889a` — Stian Thorgersen, 2026-11-16 16:00, "Add generated keys provider for ML-DSA (#55099)", closes issue #44142. It is inside the 99-commit range only because the previous review HEAD (`eafe81dd79`) was committed at 10:39 the same day.

**What the commit adds:**

| Item | Detail |
|------|--------|
| `services/src/main/java/org/keycloak/keys/GeneratedMlDsaKeyProvider.java` | New provider (implements `KeyProvider` directly) |
| `services/src/main/java/org/keycloak/keys/GeneratedMlDsaKeyProviderFactory.java` | New factory, ID `mldsa-generated`; `SUPPORTED_ALGORITHMS` = ML-DSA-44/65/87; default ML-DSA-65; `createFallbackKeys()` implemented (priority −100); `isSupported()` → `Profile.isFeatureEnabled(Profile.Feature.OAUTH_ML_DSA)` |
| `META-INF/services/org.keycloak.keys.KeyProviderFactory` | Factory registered |
| `Profile.Feature.OAUTH_ML_DSA` | `common/…/Profile.java:117`, feature `oauth-ml-dsa`, **EXPERIMENTAL** |
| `JWKSServerUtils.toJwk()` | AKP branch at lines 66-67 (`b.akp((PublicKey) key.getPublicKey())`); RSA 60, EC 62, OKP 64 |
| `ProviderConfigProperty`, `Attributes.PUBLIC_KEY_KEY` | Supporting additions (`List<String>` options constructor; new attribute constant) |
| Tests | `tests/base/…/keys/GeneratedMlDsaKeyProviderTest.java` (fallback keys, defaults, supported algorithms, JWKS, key metadata); `ServerWithOAuthMlDsaEnabled` |

Key generation uses `KeyPairGenerator.getInstance(algorithm)` with **no named provider**, i.e. it relies on the JDK (24+) or a registered BC provider; it does **not** go through `CryptoProvider.getKeyPairGen(...)`. The `KeyWrapper` is `KeyType.AKP`, use `SIG`, no certificate.

**Effect on the documented gaps:**

| GAP | Its own resolution criterion | State at HEAD |
|-----|------------------------------|---------------|
| GAP-26 | `JWKSServerUtils.toJwk()` has an AKP branch | **RESOLVED** — branch exists and `verifyJwks` is tested |
| GAP-15 | "At least one `GeneratedAKP*.java` or `GeneratedMLDsa*.java` exists outside test paths" | **Intent met** — `GeneratedMlDsa*` exists (the criterion's glob `GeneratedMLDsa*` is case-mismatched with the real name). `DefaultKeyManager.createFallbackKeys` now works for ML-DSA through the new factory. **Still open:** `DefaultKeyProviders.createProviders()` bootstraps only RSA (row 46 stays BLOCKED); no ML-DSA `SignatureProviderFactory`; `JavaAlgorithm` has no ML-DSA entries. Treat as RESOLVED for the key-generation criterion with a follow-up for bootstrap/signature provider (see 7C). |

**Stale text in `pqc_overview.html`:**

| HTML line | Row | Stale statement |
|-----------|-----|-----------------|
| ~209-212 | 1 | "No ML-DSA … `KeyProvider` wired yet" |
| 1018, 1021 | 28 | "No `GeneratedAKPKeyProviderFactory` equivalent exists. `DefaultKeyManager.createFallbackKeys()` mechanism does not know about ML-DSA." / "Implement `GeneratedAKPKeyProviderFactory`" |
| 1062 | 30 | "Covered by same `GeneratedAKPKeyProviderFactory` work as row 28" |
| 1083 | 31 | same |
| 1416 | 46 | "Even after ML-DSA `GeneratedAKPKeyProviderFactory` exists (GAP-15)…" — still logically true (bootstrap is untouched), but the factory now exists; reword |
| 1461, 1464 | 48 | "An AKP (ML-DSA) key falls through all branches and returns `null` … silently omitted" / "Add an `AKP` branch" — **ERROR**, branch exists |
| 2257 | Critical Gaps Summary | "GAP-26 (Domain 48): JWKS endpoint omits AKP keys (returns null) — filed #52815" |
| 1731-1737 | GAP-15 table row | lists rows 1, 28, 29, 30, 31, 46 as affected — needs "partially resolved" note |
| GAP-26 row (1819) | GAP-26 table row | mark RESOLVED |

**Also stale in markdown:** `gaps/Github_issue_requirements_for_gaps.md` GAP-15 (lines ~281-296: "confirmed: no `GeneratedAKP*.java` or `GeneratedMLDsa*.java`") and GAP-26 (~490-505); `domains/Domain_48_Realm_JWKS_Endpoint.md`; `domains/Domain_28/30/31`, `Domain_46`, `Domain_1`. `Domain_1_…md` (lines ~39-41, 169-286) names planned files `GeneratedMLDsaKeyProvider(Factory)` that differ from the real files in case (`MlDsa`) **and** in design (real classes implement `KeyProvider`/`KeyProviderFactory` directly rather than extending the abstract generated-key bases).

**Related issue state:** #44142 CLOSED (GAP-15's cited issue). #48824, #43692, #43690 remain OPEN. #52815 (GAP-1/GAP-26) OPEN; #52816 OPEN.

### 1.2 — Row 14 / Domain 14 / `CredentialPublicKeyConverter`: WebAuthn now has experimental ML-DSA support

**Severity:** ERROR (row 14 prose; "EXTERNAL DEPENDENCY — no actionable Keycloak work" is no longer accurate)  
**Commit:** `764fe21dfc` — Martin Bartoš, 2026-11-26, "Upgrade WebAuthn4j to 0.32.0 with ML-DSA support" (#54556), closes #50085 and #50086 (both CLOSED).  
**Evidence:**
- New `services/src/main/java/org/keycloak/crypto/WebAuthnSignatureAlgorithms.java` maps ML-DSA-44/65/87 to `COSEAlgorithmIdentifier.ML_DSA_*`, gated by the new feature `Profile.Feature.WEBAUTHN_ML_DSA` (`common/…/Profile.java:97`, feature `webauthn-ml-dsa`, EXPERIMENTAL, depends on `WEB_AUTHN`).
- Used by `WebAuthnRegister`, `WebAuthnCredentialProvider` and `ServerInfoAdminResource` (`setWebAuthnSignatureAlgorithms`).
- `webauthn4j.version` is now `0.32.0.RELEASE`; mdoc `CborUtil` migrated to Jackson 3 (`tools.jackson`) CBOR.
- Default `WebAuthnPolicy` is still ES256/RS256 (ML-DSA is opt-in).
- Admin docs (`webauthn.adoc`) state ML-DSA needs JDK 24+ or a BC provider (non-FIPS). In FIPS mode support depends on the provider — ties to GAP-6.

**Where stale:** `pqc_overview.html` row 14 (lines 485-500, esp. 496 and 499: "FIDO2/WebAuthn spec does not yet standardise PQC algorithms. COSE has no ML-DSA assignment. Blocked on FIDO Alliance and W3C … No actionable Keycloak work"); Files Evaluated `CredentialPublicKeyConverter.java` entry (line 2031: "The gap for WebAuthn PQC is in the FIDO2/COSE spec (row 14)"); Status Distribution EXTERNAL DEPENDENCY description (line 2237, "FIDO Alliance"); `domains/Domain_14_WebAuthn_Passkeys.md` (already mentions COSE ML-DSA IDs −48/−49/−50 but still concludes no Keycloak work).  
**Required change:** keep the row's spec caveat (FIDO Alliance/W3C have not finalised ML-DSA for authenticators) but replace "no actionable Keycloak work" with the experimental `webauthn-ml-dsa` support; row 14 moves EXTERNAL DEPENDENCY → PARTIAL. See 7C.
`WebAuthnCredentialProvider` no longer uses `AttestationStatementConverter`; remaining `WebAuthnRegister`/`CredentialPublicKeyConverter` changes are API migration only.

### 1.3 — Row 62 / GAP-24 / Domain 62: OID4VP line numbers shifted (−10 to −35) after multi-credential rework

**Severity:** LINE SHIFTED (crypto code unchanged: still ES256-only)  
**Commit:** `8f79eabc71` (2026-11-26) reworked `broker/oid4vp/*`, added `RequestedCredentials.java`, rewrote `DcqlQuery`, and moved `TrustMaterialSdJwtIssuerResolver`.

| Item | Documented | Now | Delta |
|------|-----------|-----|-------|
| `ACCEPTED_ALGORITHMS = List.of(Algorithm.ES256)` | line 85 | **75** | −10 |
| Developer TODO comment | line 81 (gaps doc: 83) | **73-74** | −7/−9 |
| `signingKey()` ES256 lookups | 210–211 (Domain 62: 196–197) | **175–176** | −35 |
| `trustedIssuerResolver()` | 187 (earlier) | **151** | — |
| `EphemeralKey.CURVE_SEC` | 41 | 41 | unchanged ✅ |
| `ResponseEncryption.KEY_MANAGEMENT_ALG` | 38 | 38 | unchanged ✅ |
| `OID4VPIdentityProviderEndpoint.requireAcceptedAlgorithm` | — | 494 | n/a |

**Where documented:** `pqc_overview.html` line 804 (row 62: "lines 210–211", "(line 85)", "TODO at line 81"); `gaps/Github_issue_requirements_for_gaps.md` GAP-24 (~452-467) "lines 85 and 210–211"; `domains/Domain_62_OID4VP_IdP.md` (196–197, 81, plus further references).  
**Moved file:** `TrustMaterialSdJwtIssuerResolver.java` is now `services/src/main/java/org/keycloak/broker/provider/TrustMaterialSdJwtIssuerResolver.java` (was `server-spi-private/…`). The HTML's shortened `broker/provider/…` path in row 62 (line 797) still resolves. `gaps/Github_issue_requirements_for_gaps.md` (GAP-32, ~line 610) and `domains/Domain_62_OID4VP_IdP.md` (lines 23, 58) cite the old `server-spi-private` path — **MOVED**.  
**Prose to spot-check:** release notes say OID4VP now uses *Requested credentials* instead of the DCQL query / Trusted Issuer JWKS settings, and the OID4VP IdP is no longer itself a trust-material IdP. Row 62 / Domain 62 prose may describe the old configuration model; the PQC conclusions (ES256-only accepted/issued algorithms, P-256/ECDH-ES encryption, x5c RSA/EC-only) are unchanged. `RequestedCredentials.java` has no algorithm, key-type or signing references.

### 1.4 — GAP-12: `Constants.DEFAULT_SIGNATURE_ALGORITHM` moved 68 → 73

**Severity:** LINE SHIFTED (+5; code unchanged)  
**Evidence:** `server-spi-private/src/main/java/org/keycloak/models/Constants.java` — `DEFAULT_SIGNATURE_ALGORITHM` line **73**, `INTERNAL_SIGNATURE_ALGORITHM` line **74**. Cause: commit `8a55a44341` added an `ERROR_REDIRECT_ALLOWED` constant above them. `DefaultTokenManager.java:240` fallback is unchanged; the shared `ID_TOKEN_SIGNED_RESPONSE_ALG` lookup for `LOGOUT`/`ID` is at 214-216.  
**Where documented:** `gaps/Github_issue_requirements_for_gaps.md` GAP-12 (lines 228 and 233 cite `Constants.java` line 68); check any `domains/Domain_1_…md` reference to the same line.

### 1.5 — Within tolerance (CONFIRMED, informational)

- `DescriptionConverter` RS256 special case is at line **414** (previous review: 417; docs: 416) — −2 / −3, CONFIRMED.
- `SamlProtocol` 544 → 545 (+1), `AbstractOAuth2IdentityProvider` 969/977 → 972/980 (+3), `JwtCNonceHandler`, `UserInfoEndpoint`, `DefaultTokenManager.decodeClientJWT` (122; ENC 145/151 vs 144/150, +1) — CONFIRMED.

### 1.6 — Items previously reported and now correct

Verified fixed since the 2026-11-17 report (no action): `SamlService` GAP-9 line 1059, GAP-22 lines 434-435, GAP-27 line 288, Quarkus BOM 3.40.1.2 in GAP-19 / Domain 42, GAP-32 present in the HTML and gaps doc, rows 26 and 55 now PARTIAL, `X5cKeyUtils` / `AttestationProofValidator` entries corrected.

---

## Part 2 — Domain-by-Domain Verification Table

Files = every `*.java` token in the row, resolved against non-test sources via `git ls-files` (scripted); full-prefix paths cited in the HTML all exist; shortened `crypto/fips1402/…` forms resolve to `crypto/fips1402/src/main/java/org/keycloak/crypto/fips/…`. All 63 rows: **files ✅** (the only unresolved tokens are the documented glob/rename tokens listed in the method note). Status = primary (first) badge in the HTML (scripted). Rows in HTML order.

| Row | Domain | Files exist? | Algorithm claims / state verified | PQC state | Notes |
|-----|--------|--------------|-----------------------------------|-----------|-------|
| 1 | Access Token / ID Token Signing | ✅ | ⚠️ `Algorithm.ML_DSA_*` + `KeyType.AKP` present; **key provider now exists** (§1.1); still no ML-DSA `SignatureProviderFactory`; `Constants` fallback now line 73 (§1.4); `DefaultTokenManager` 240 ✅ | PARTIAL | Prose STALE ("no KeyProvider wired"); status stays PARTIAL |
| 2 | ID Token / JARM Encryption (Outbound CEK) | ✅ | ✅ 7 CEK factories, ECDH-ES/RSA only; no ML-KEM | BLOCKED | |
| 3 | Backchannel Logout Token Signing | ✅ | ✅ `ID`/`LOGOUT` share `ID_TOKEN_SIGNED_RESPONSE_ALG` (DefaultTokenManager 214-216) | PENDING PROVIDERS | |
| 4 | UserInfo — Signed & Encrypted Response | ✅ | ✅ GAP-21 lines 348, 386–387 | BLOCKED | |
| 5 | Introspection — Embedded JWT Response | ✅ | ✅ | PARTIAL | |
| 6 | Token Verification (Identity & Session Tokens) | ✅ | ✅ | PENDING PROVIDERS | |
| 7 | JAR — Signed Request Object Verification | ✅ | ✅ | PENDING PROVIDERS | |
| 8 | JAR — Encrypted Request Object Decryption | ✅ | ✅ no ML-KEM; `decodeClientJWT` 122, ENC lookup 145/151 | BLOCKED | |
| 9 | JARM — Signed Authorization Response | ✅ | ✅ | PENDING PROVIDERS | |
| 54 | Federated JWT Client Authentication | ✅ | ✅ | PENDING PROVIDERS | |
| 10 | private_key_jwt Client Authentication | ✅ | ✅ | PENDING PROVIDERS | |
| 11 | X.509 mTLS Client Authentication | ✅ | ✅ | SAFE | `X509ClientAuthenticator`/`CertificateValidator` changed (Subject-DN enforcement, `5ca31e02c3`) — no algorithm change |
| 12 | Attestation-Based Client Authentication | ✅ | ✅ `[TODO]` alg enforcement still lines 434/435; `findAttesterKey` 313, x5c branch 329-336, call 412, `toPublicKeyWrapper` 348; x5c leaf RSA/EC-only (GAP-32) | PARTIAL | |
| 13 | X.509 Browser Authentication Flow | ✅ | ✅ | SAFE | |
| 14 | WebAuthn / Passkeys (FIDO2) | ✅ | ❌ **STALE/ERROR** — experimental `webauthn-ml-dsa` support via `WebAuthnSignatureAlgorithms` (§1.2) | EXTERNAL DEPENDENCY | Moves to PARTIAL (7C) |
| 15 | DPoP | ✅ | ✅ | PARTIAL | |
| 16 | CIBA Signed Backchannel Auth Request | ✅ | ✅ | PARTIAL | |
| 57 | Token Exchange — Verification & Signing | ✅ | ✅ | PENDING PROVIDERS | |
| 58 | Device Authorization Grant — Token Signing | ✅ | ✅ | PENDING PROVIDERS | `DeviceGrantType` changed (session-expired error) — no algorithm change |
| 17 | JWT Authorization Grant — Assertion Verification | ✅ | ✅ | PENDING PROVIDERS | |
| 18 | SAML Assertion & Document Signing | ✅ | ✅ RS256 at SAMLIdentityProvider 416/507, SamlProtocol 545, SamlService 1059 | BLOCKED | |
| 19 | SAML Assertion Encryption | ✅ | ✅ `XMLEncryptionUtil` 77, 186, 193, 196, 431; `SAMLEncryptionAlgorithms` = RSA_OAEP, RSA1_5 | BLOCKED | |
| 20 | SAML IdP Broker — SP Metadata & Federation Signing | ✅ | ✅ RS256 at 416/507 | BLOCKED | `SAMLIdentityProviderFactory` always `setValidateSignature(true)` — no algorithm change |
| 55 | Default Trust Identity Provider | ✅ | ✅ JWKS path handles AKP; inherited x5c path RSA/EC-only (GAP-32) | PARTIAL | |
| 59 | SAML Metadata Public Key Loader | ✅ | ✅ | SAFE | |
| 60 | SAML Artifact Resolution | ✅ | ✅ `SAMLIdentityProvider.resolveArtifact()` | BLOCKED | |
| 61 | SAML2Signature — Hardcoded RSA-SHA1 Default | ✅ | ✅ `RSA_SHA1` line 55, `DigestMethod.SHA1` line 57 | BLOCKED | |
| 62 | OID4VP IdP — Request Signing & Response Encryption | ✅ | ⚠️ `ACCEPTED_ALGORITHMS` **75** (doc 85), ES256 **175–176** (doc 210–211), TODO **73-74** (doc 81); `CURVE_SEC` 41 ✅; `KEY_MANAGEMENT_ALG` 38 ✅ (§1.3) | BLOCKED | LINE SHIFTED; `TrustMaterialSdJwtIssuerResolver` moved module |
| 63 | OID4VCI Credential Response Encryption | ✅ | ✅ no ML-KEM CEK provider | BLOCKED | |
| 21 | OIDC IdP — Token Sig Verification & JWE Decryption | ✅ | ✅ HS256 972 (doc 969), RS256 980 (doc 977), +3 | PARTIAL | |
| 22 | Kubernetes Identity Provider | ✅ | ✅ | PENDING PROVIDERS | |
| 23 | SPIFFE / SVID Identity Provider | ✅ | ✅ | PENDING PROVIDERS | |
| 56 | SD-JWT Issuer Signing & Key Binding Verification | ✅ | ✅ core `sdjwt/*` SPI-driven; `JwsToken` now rejects `crit` header (no algorithm change) | PENDING PROVIDERS | |
| 24 | JWT-VC / SD-JWT Credential Signing | ✅ | ✅ | PENDING PROVIDERS | GAP-31 mdoc sibling |
| 25 | LD-Proof Credential Signing | ✅ | ✅ `PROOF_TYPE = "Ed25519Signature2018"` line 67 | BLOCKED | |
| 26 | OID4VC Key Binding — JWT Proof Validation | ✅ | ✅ x5c leaf RSA/EC-only (GAP-32), `X509CertificateChainValidator.toJwk` 116-126 unchanged | PARTIAL | |
| 27 | OID4VC c_nonce JWT Signing | ✅ | ✅ ES256 281, RS256 287 | BLOCKED | |
| 28 | Generated RSA Signing Key Provider | ✅ | ⚠️ **`GeneratedMlDsaKeyProvider(Factory)` now exists** (§1.1) | BLOCKED | STALE prose; moves to PARTIAL (7C) |
| 29 | Generated RSA Encryption Key Provider | ✅ | ✅ (ML-KEM encryption provider still absent) | BLOCKED | |
| 30 | Generated ECDSA Signing Key Provider | ✅ | ⚠️ "same GeneratedAKP work as row 28" — now stale | BLOCKED | |
| 31 | Generated EdDSA Signing Key Provider | ✅ | ⚠️ same | BLOCKED | |
| 32 | Generated ECDH Encryption Key Provider | ✅ | ✅ no ML-KEM | BLOCKED | |
| 33 | Imported RSA Signing Key Provider | ✅ | ✅ no `ImportedAKP*` / `ImportedMlDsa*` | BLOCKED | |
| 34 | Java Keystore Key Provider | ✅ | ✅ branches OKP(205)/EC(214)/RSA(223); no AKP | BLOCKED | GAP-5 ✅ |
| 35 | Dynamic Client Registration Tokens | ✅ | ✅ `DescriptionConverter` RS256 special-case line **414**; `INTERNAL_SIGNATURE_ALGORITHM` Constants **74** | SAFE | |
| 36 | OIDC Well-Known — Algorithm Advertisement | ✅ | ✅ `DEFAULT_CLIENT_AUTH_SIGNING_ALG_VALUES_SUPPORTED = list(RS256)` line 85 | PARTIAL | |
| 37 | Security Event Token (SET) Signing | ✅ | ✅ `SsfSignatureAlgorithms.ALLOWED` line 31, `DEFAULT` line 38 | EXTERNAL DEPENDENCY | |
| 38 | kcadm.sh / kcreg.sh — private_key_jwt | ✅ | ✅ `.rsa256(` line 213 | BLOCKED | |
| 39 | JGroups ASYM_ENCRYPT (non-default / test) | ✅ (`cache-ispn-asym-enc.xml` present) | ✅ | SAFE | |
| 40 | Organisation Invitation Token Verification | ✅ | ✅ | PENDING PROVIDERS | |
| 41 | FAPI Algorithm Allowlist Enforcement | ✅ | ✅ `FapiConstant.ALLOWED_ALGORITHMS` line 30 PS*/ES* only; factories 42/45 | BLOCKED | |
| 42 | CryptoProvider SPI — BouncyCastle Default | ✅ | ✅ bcprov 1.86 (Quarkus BOM 3.40.1.2); jar: 121 `mldsa`, 31 `mlkem` entries | PARTIAL | |
| 43 | CryptoProvider SPI — FIPS (BC-FIPS) | ✅ | ✅ bc-fips 2.1.3; 0 ML-DSA/ML-KEM entries (LMS only under `internal/pqc`) | BLOCKED | GAP-6 |
| 44 | CryptoProvider SPI — WildFly Elytron | ✅ | ✅ (`SHA1PRNG` → `new SecureRandom()` in Elytron providers — no algorithm change) | EXTERNAL DEPENDENCY | |
| 45 | JWK Serialisation & Thumbprint | ✅ | ✅ `JWKSUtils` thumbprint map 56-58, no AKP; `JWKBuilder.akp()`, `JWKParser` AKP present | PARTIAL | GAP-1 |
| 46 | Default Realm Key Providers (Bootstrap) | ✅ | ✅ `DefaultKeyProviders.createProviders()` RSA only; no AKP | BLOCKED | Prose partly stale: factory now exists (§1.1) |
| 47 | Client Public Key Loader | ✅ | ✅ | PARTIAL | |
| 48 | Realm JWKS Endpoint — Key Serialisation | ✅ | ❌ **ERROR** — `JWKSServerUtils.toJwk()` now has AKP branch at 66-67 (§1.1) | BLOCKED | Moves to PARTIAL (7C) |
| 49 | Admin API — Client Certificate & Keypair Generation | ✅ | ✅ `generateKeyPairCertificate` at 126 and 288 | BLOCKED | |
| 50 | Client SDK — JWT Client Credentials Provider | ✅ | ✅ switch RSA(77)/EC(83)/OKP(89), default throw (96); `setupKeyPair` RS256 (62) | PARTIAL | |
| 51 | Client SDK — DPoP Proof Generation | ✅ | ✅ TODO 49, method 50 | PARTIAL | |
| 52 | Docker Registry — Self-Signed Cert Generation | ✅ | ✅ `DockerComposeCertsDirectory` 29-30 | BLOCKED | |
| 53 | Client Asymmetric Signature Verifier Context | ✅ | ✅ `Key Type is not RSA` guard 36–37 | BLOCKED | **dual-badge row** (BLOCKED + PENDING PROVIDERS) |

---

## Part 3 — GAP Reference Verification

| GAP | Title | Files correct? | Line numbers | Notes |
|-----|-------|----------------|--------------|-------|
| GAP-1 | JWK Thumbprint — AKP keys | ✅ | ✅ `JWKSUtils` 56-58 | CONFIRMED — no AKP entry |
| GAP-2 | SAML Signing — no PQC entries | ✅ | ✅ `SignatureAlgorithm.java` RSA variants only | CONFIRMED |
| GAP-3 | SAML Encryption — no ML-KEM | ✅ | ✅ `XMLEncryptionUtil` 77, 186, 193, 196, 431 | CONFIRMED |
| GAP-4 | JWE Key Mgmt — no ML-KEM CEK | ✅ | n/a | CONFIRMED — 7 CEK factories, ECDH-ES / RSA only |
| GAP-5 | JavaKeystoreKeyProvider — ML-DSA import | ✅ | ✅ 205/214/223 | CONFIRMED |
| GAP-6 | BC-FIPS — no ML-DSA/ML-KEM | ✅ (`pom.xml` line 78 = 2.1.3) | ✅ | CONFIRMED |
| GAP-7 | LD-Proof suite hardcoded Ed25519 | ✅ | ✅ line 67 | CONFIRMED |
| GAP-8 | FAPI allowlist blocks ML-DSA | ✅ | ✅ line 30 | CONFIRMED |
| GAP-9 | SAML hardcoded RS256 | ✅ | SAMLIdentityProvider 416/507 ✅; SamlProtocol 545 (+1); SamlService 1059 ✅ | CONFIRMED |
| GAP-10 | IdP broker RS256/HS256 fallback | ✅ | 969 → 972, 977 → 980 (+3) | CONFIRMED |
| GAP-11 | DCR RS256 special-case | ✅ | 414 (doc 416, −2) | CONFIRMED |
| GAP-12 | `DEFAULT_SIGNATURE_ALGORITHM` fallback | ✅ | Constants 68 → **73** (+5); DefaultTokenManager 240 ✅ | LINE SHIFTED (§1.4) |
| GAP-13 | AuthUtil `.rsa256()` | ✅ | ✅ 213; `JWTClientCredentialsProvider` 62 & 96 ✅ | CONFIRMED |
| GAP-14 | JGroups ASYM_ENCRYPT | ✅ | n/a | CONFIRMED |
| GAP-15 | Realm key mgmt — no ML-DSA keygen | ✅ | n/a | **RESOLVED (key-generation criterion) / partially open** — `DefaultKeyProviders` bootstrap and `SignatureProviderFactory` follow-ups (§1.1) |
| GAP-16 | JavaKeystoreKeyProviderFactory — ML-DSA excluded from UI | ✅ | `mergedAlgorithmProperties()` from line 191, no ML-DSA entries | CONFIRMED |
| GAP-17 | FAPI/CIBA executor factories — UI lists | ✅ | ✅ factory lines 42 / 45 | CONFIRMED |
| GAP-18 | JwtCNonceHandler ES256→RS256 | ✅ | ✅ 281 / 287 | CONFIRMED |
| GAP-19 | No enforcer minimum for bcprov | ✅ | n/a | CONFIRMED — `pom.xml` lines 200-201 version properties only |
| GAP-20 | JAR encrypted request — no ML-KEM inbound | ✅ | 122; ENC lookup 145/151 (+1) | CONFIRMED |
| GAP-21 | UserInfo per-client signing/encryption | ✅ | ✅ 348, 386–387 | CONFIRMED |
| GAP-22 | Attestation-based client auth `[TODO]` | ✅ | ✅ 434–435 | CONFIRMED |
| GAP-23 | OIDC discovery hardcoded RS256 | ✅ | ✅ 85 | CONFIRMED |
| GAP-24 | OID4VP hardcoded ES256 / `ACCEPTED_ALGORITHMS` | ✅ | **85 → 75; 210–211 → 175–176; TODO 83 → 73-74** | LINE SHIFTED (§1.3) |
| GAP-25 | OID4VP ECDH-ES / secp256r1 | ✅ | ✅ EphemeralKey 41; ResponseEncryption 38 | CONFIRMED |
| GAP-26 | `JWKSServerUtils.toJwk()` no AKP | ✅ | AKP branch now at 66-67 | **RESOLVED** (§1.1) |
| GAP-27 | Admin API keypair gen hardcodes RSA | ✅ | ✅ 126 / 288 | CONFIRMED |
| GAP-28 | `JWTClientCredentialsProvider` missing AKP | ✅ | ✅ 77–96 | CONFIRMED |
| GAP-29 | `DPoPGenerator` no ML-DSA path | ✅ | ✅ 49–50 | CONFIRMED |
| GAP-30 | Client verifier RSA guard | ✅ | ✅ 36–37 | CONFIRMED |
| GAP-31 | `MdocAlgorithm` no ML-DSA COSE mapping | ✅ | RS256 (33), ES256 (39), EdDSA (42); `MdocDeviceKey.fromProofJwk` EC/RSA/OKP 59-69 | CONFIRMED |
| GAP-32 | x5c leaf-key conversion RSA/EC-only | ✅ | `X509CertificateChainValidator.toJwk` 116-126 (RSA 119, EC 122) | CONFIRMED; `TrustMaterialSdJwtIssuerResolver` path MOVED (§1.3). Callers of `validateX509Chain`: `TrustMaterialResolver` 80/93, `TrustMaterialSdJwtIssuerResolver` 69, `StaticAttestationKeyResolver` 64, `TrustedAttestationKeyResolver` 66, `AttestationBasedClientAuthenticator` 330, `TrustMaterialIdentityProvider` 51/62/71 |

Gaps-doc cross-check: the stale items are GAP-12 (line 68), GAP-15 and GAP-26 (resolved), GAP-24 (line numbers) and GAP-32 (moved path). No other GAP description contradicts source.

---

## Part 4 — "Files Evaluated" Section Verification

324 `*.java` tokens in the HTML; all exist in non-test sources at HEAD except the expected glob/rename tokens. Reasons for exclusion remain valid **except**:

- `CredentialPublicKeyConverter.java` (HTML line 2031) — **STALE**: "The gap for WebAuthn PQC is in the FIDO2/COSE spec" (§1.2). The class itself is still a thin serialiser; reword to say Keycloak-side ML-DSA is now handled by `WebAuthnSignatureAlgorithms`.
- No Files Evaluated entry is contradicted by the `1b9c9a889a` or `8f79eabc71` changes. The `DcqlQuery.java` entry (line 2187) remains accurate (algorithm-free) even though the class was rewritten.

Not yet in the HTML at all: see Part 6.

---

## Part 5 — Status Distribution Table Verification

Method: for each of the 63 `<tr>` containing `class="num"`, took the first `class="pqc pqc-*"` badge (scripted). Exactly one row has a secondary badge: **row 53** (BLOCKED + PENDING PROVIDERS) — counted as BLOCKED.

```
Recount from domain rows (primary badge only):
  BLOCKED:              27
  PENDING PROVIDERS:    14
  PARTIAL:              14
  SAFE:                 5
  EXTERNAL DEPENDENCY:  3
  ──────────────────────
  TOTAL:                63  ← equals DOMAIN_COUNT

Current HTML Status Distribution table (line ~2203-2240):
  BLOCKED:              27  (correct)
  PENDING PROVIDERS:    14  (correct)
  PARTIAL:              14  (correct)
  SAFE:                 5   (correct)
  EXTERNAL DEPENDENCY:  3   (correct)
```

No corrections to the counts are required for the HTML as it stands today. Once the required reclassifications in Part 7C (rows 14, 28, 48 → PARTIAL) are applied, the table must read 25 / 14 / 17 / 5 / 2 = 63.

---

## Part 6 — New Content Not in Current HTML

### 6.1 — New source files / flags not in the HTML

| Item | Path / identifier | Why it matters |
|------|-------------------|----------------|
| `GeneratedMlDsaKeyProvider.java`, `GeneratedMlDsaKeyProviderFactory.java` | `services/src/main/java/org/keycloak/keys/` | First ML-DSA key provider; belongs in key files of rows 1, 28 (and Files Evaluated) |
| `Profile.Feature.OAUTH_ML_DSA` (`oauth-ml-dsa`, EXPERIMENTAL) | `common/…/Profile.java:117` | ML-DSA key generation is feature-gated |
| `WebAuthnSignatureAlgorithms.java`, `Profile.Feature.WEBAUTHN_ML_DSA` (`webauthn-ml-dsa`, EXPERIMENTAL) | `services/…/crypto/`, `Profile.java:97` | Row 14 |
| `RequestedCredentials.java` | `services/…/broker/oid4vp/` | OID4VP multi-credential model; no crypto references — optional Files Evaluated entry |
| `X509TrustMaterial.java`, `TrustedSdJwtIssuerResolver` (core `sdjwt/vp`) | trust-material classes | Not named in the HTML; no algorithm logic (`X509TrustMaterial` was already flagged on 11-17) |

### 6.2 — Technical observations on the new key provider (follow-ups, not yet GAPs)

- **Provider routing:** `GeneratedMlDsaKeyProviderFactory` calls `KeyPairGenerator.getInstance(algorithm)` without a named provider instead of `CryptoIntegration.getProvider().getKeyPairGen(...)`. In FIPS (`bc-fips` 2.1.3 has no ML-DSA) or Elytron configurations key generation depends on whatever JCA provider supports ML-DSA — a GAP-6 follow-up, not a new GAP.
- **No end-to-end signing:** the SPI lookup `session.getProvider(SignatureProvider.class, "ML-DSA-65")` still returns null (13 `*SignatureProviderFactory` classes: RS/HS/ES/PS/EdDSA only), `JavaAlgorithm` has no ML-DSA entries, and `JavaKeystoreKeyProviderFactory.mergedAlgorithmProperties()` (GAP-16) still excludes ML-DSA. Existing gaps; no new GAP needed.
- **No ML-KEM:** no `CekManagementProviderFactory` for ML-KEM, no encryption-key provider for ML-KEM.

### 6.3 — B4 discovery sweep results

- OID4VP package: 19 files; the only file not named in the HTML is the new `RequestedCredentials.java` (algorithm-free).
- `*SignatureProviderFactory`: RS*/PS*/ES*/HS*/EdDSA only — no ML-DSA. `*CekManagementProviderFactory`: ECDH-ES (+A128/192/256KW) and RSA variants — no ML-KEM. `Generated*/Imported*KeyProviderFactory`: AES, ECDH, ECDSA, EdDSA, HMAC, RSA, RSA-ENC, **ML-DSA (new)**, plus JavaKeystore.
- Identity providers touching signing: `JWTAuthorizationGrantIdentityProvider`, `KubernetesIdentityProvider`, `OID4VPIdentityProvider`, `AbstractOAuth2IdentityProvider`, `OIDCIdentityProvider`, `SAMLIdentityProvider`, `SpiffeIdentityProvider` — all covered. (`OAuthIdentityProvider` in the test framework is test infrastructure only.)
- `sdjwt/oid4vc/mdoc` signing-related files: 32 basenames, all present in the HTML.
- Non-test sweep for `ML.DSA|ML.KEM|AKP|MlDsa` now additionally matches `Profile.java`, `WebAuthnSignatureAlgorithms.java`, `GeneratedMlDsaKeyProvider(Factory).java`, `JWKSServerUtils.java` (all explained above).

### 6.4 — Upstream changes reviewed with no PQC impact

- `JwsToken` (sdjwt): `crit` header rejection. `SAMLEndpoint`: `isWantAssertionsSigned` now triggers signature validation; `SAMLIdentityProviderFactory`: `setValidateSignature(true)` always.
- `5ca31e02c3` — X.509 Subject DN enforcement in `X509ClientAuthenticator` / `CertificateValidator` / `DescriptionConverter`.
- `ElytronEcdhEsAlgorithmProvider` / `ElytronCertificateUtilsProvider`: `SHA1PRNG` replaced by `new SecureRandom()`.
- `DeviceGrantType` session-expired error; `AbstractClientIdMetadataDocumentExecutor`; `docs/fips.md` deleted.
- `AttestationBasedClientAuthenticator`, `X509CertificateChainValidator`: no change to the algorithm handling reviewed in GAP-22 / GAP-32.

### 6.5 — Resolved gaps

- **GAP-26 — RESOLVED** (`JWKSServerUtils.toJwk()` AKP branch, commit `1b9c9a889a`).
- **GAP-15 — RESOLVED for its stated criterion / partially open** (`GeneratedMlDsaKeyProvider(Factory)` exists; bootstrap and signature-provider follow-ups remain).
- Library state: `bc-fips` 2.1.3 (jar: 0 ML-DSA/ML-KEM entries, LMS only); `bcprov-jdk18on` 1.86 via Quarkus BOM 3.40.1.2 (121 `mldsa`, 31 `mlkem` jar entries).

---

## Part 7 — Summary of Required Changes

### Part 7A — Corrections to existing content

| # | Severity | Location | Change required |
|---|----------|----------|-----------------|
| C1 | ERROR | HTML row 48 (lines 1451-1470), esp. 1461, 1464; Critical Gaps Summary line 2257; GAP-26 table row (1819); `gaps/…` GAP-26 (~490-505); `domains/Domain_48_Realm_JWKS_Endpoint.md` | State that `JWKSServerUtils.toJwk()` now has an AKP branch (lines 66-67, commit `1b9c9a889a`); mark GAP-26 RESOLVED. |
| C2 | STALE | HTML rows 1, 28, 30, 31, 46 (lines ~209-212, 1018, 1021, 1062, 1083, 1416); GAP-15 table row (1731); `gaps/…` GAP-15 (~281-296); `domains/Domain_1_…md` (~39-41, 169-286), `Domain_28/30/31`, `Domain_46` | Replace "no `GeneratedAKPKeyProviderFactory` / `GeneratedMLDsa*`" with the real `GeneratedMlDsaKeyProvider(Factory)` (`mldsa-generated`, feature `oauth-ml-dsa`); keep the open items (bootstrap in `DefaultKeyProviders`, `SignatureProviderFactory`, `JavaAlgorithm`, FIPS routing). Fix the file names/case and base classes in Domain_1. |
| C3 | ERROR | HTML row 14 (lines 485-500), Files Evaluated `CredentialPublicKeyConverter` (2031), Status Distribution EXTERNAL note (2237); `domains/Domain_14_WebAuthn_Passkeys.md` | Remove "COSE has no ML-DSA assignment … No actionable Keycloak work"; document `WebAuthnSignatureAlgorithms`, feature `webauthn-ml-dsa`, webauthn4j 0.32.0, JDK 24+/BC (non-FIPS) requirement, default policy still ES256/RS256. |
| C4 | LINE SHIFTED | HTML row 62 (line 804); `gaps/…` GAP-24 (~452-467); `domains/Domain_62_OID4VP_IdP.md` (196–197, 81, …) | `ACCEPTED_ALGORITHMS` 85 → **75**; TODO 81/83 → **73-74**; `signingKey()` ES256 210–211 / 196–197 → **175–176**. |
| C5 | MOVED | `gaps/…` GAP-32 (~line 610); `domains/Domain_62_OID4VP_IdP.md` (23, 58) | `TrustMaterialSdJwtIssuerResolver.java` is now at `services/src/main/java/org/keycloak/broker/provider/` (was `server-spi-private/…`). Review Domain 62 / row 62 prose for the old "DCQL / Trusted Issuer JWKS" configuration model vs. the new *Requested credentials* model. |
| C6 | LINE SHIFTED | `gaps/…` GAP-12 (lines 228, 233) and any Domain_1 reference | `Constants.DEFAULT_SIGNATURE_ALGORITHM` line 68 → **73** (`INTERNAL_SIGNATURE_ALGORITHM` 74). |

### Part 7B — Additions of new content

| # | Severity | Action |
|---|----------|--------|
| A1 | NEW | Add `GeneratedMlDsaKeyProvider.java` / `GeneratedMlDsaKeyProviderFactory.java` to the key files of rows 1 and 28 and to Files Evaluated; mention feature flag `oauth-ml-dsa` and the `KeyPairGenerator.getInstance` (non-`CryptoProvider`) key-generation path. |
| A2 | NEW | Add `WebAuthnSignatureAlgorithms.java` to the key files of row 14; mention `webauthn-ml-dsa`. |
| A3 | NEW (optional) | Add `RequestedCredentials.java`, `X509TrustMaterial.java` and core `TrustedSdJwtIssuerResolver` to Files Evaluated as non-crypto. |
| A4 | NEW (optional) | Add a sentence in GAP-15 / GAP-6 about FIPS/Elytron key-generation routing for the ML-DSA provider (no new GAP number recommended). |

### Part 7C — Resolved items / state changes

- **Resolved gaps:** **GAP-26** (fully resolved); **GAP-15** (key-generation criterion met, partially open for bootstrap / signature provider / `CryptoProvider` routing — mark as "key provider added, follow-ups open" rather than closing it). Gap-list size remains 32; no new GAPs. #52815 should be updated for GAP-26 (it also covers GAP-1, which stays open).
- **Required status changes (code has changed, so these rows no longer fit their current badge):**

| Row | Current | New | Reasoning |
|-----|---------|-----|-----------|
| 14 | EXTERNAL DEPENDENCY | **PARTIAL** | Experimental Keycloak-side ML-DSA support exists (`WebAuthnSignatureAlgorithms`, `webauthn-ml-dsa`, webauthn4j 0.32.0); default policy, FIPS and authenticator support remain open. Also drop "FIDO Alliance" from the EXTERNAL DEPENDENCY description in the Status Distribution table. |
| 28 | BLOCKED | **PARTIAL** | `GeneratedMlDsaKeyProviderFactory` (`mldsa-generated`, `createFallbackKeys()`) exists behind the experimental `oauth-ml-dsa` flag; ML-DSA `SignatureProviderFactory`, bootstrap and `CryptoProvider` routing still missing |
| 48 | BLOCKED | **PARTIAL** | `JWKSServerUtils.toJwk()` AKP branch exists and is tested; ML-DSA keys still cannot sign tokens end to end and AKP thumbprints are missing (GAP-1) |

- **Rows whose status does not change (prose only):** row 1 stays PARTIAL; rows 30, 31 stay BLOCKED (the ECDSA/EdDSA providers are unchanged; only the "same gap as row 28 / `GeneratedAKPKeyProviderFactory`" prose is stale); row 46 stays BLOCKED (`DefaultKeyProviders` still RSA-only; prose should say the factory now exists but is not bootstrapped).

**Resulting Status Distribution** (BLOCKED / PENDING PROVIDERS / PARTIAL / SAFE / EXTERNAL DEPENDENCY = 63): **25 / 14 / 17 / 5 / 2**. The Status Distribution table in the HTML should be updated to these counts.

### Part 7D — Prompt maintenance (for `prompts/REASSESS_PQC_READINESS_PROMPT.md`, not the HTML)

- Section B2 GAP-26 grep (`KeyType\.` in `JWKSServerUtils`) should now be expected to show AKP; update the expected result and the "still open" wording.
- Section B2 GAP-15 / B3 check: search for `GeneratedMlDsa*` **as well as** `GeneratedAKP*` / `GeneratedMLDsa*` (case-insensitive: `find … -iname 'Generated*MlDsa*'`); GAP-15's criterion text should use the real name.
- Section B3 allow-list for the ML-DSA/AKP file sweep should add `Profile.java`, `JWKSServerUtils.java`, `WebAuthnSignatureAlgorithms.java`, `GeneratedMlDsaKeyProvider(Factory).java`; add a check of `Profile.Feature.OAUTH_ML_DSA` / `WEBAUTHN_ML_DSA` state (EXPERIMENTAL → PREVIEW/DEFAULT promotion matters for status).
- Add a recheck rule for **row 14 (EXTERNAL DEPENDENCY)**: grep `WebAuthnSignatureAlgorithms` and `COSEAlgorithmIdentifier.ML_DSA` rather than relying on the spec-gated wording.
- Section B2 GAP-24 greps should use the OID4VP anchors by symbol (`ACCEPTED_ALGORITHMS`, `signingKey`, `[TODO]`) rather than fixed line numbers 79/81/187-188, which have moved again.
- Section B1: note that FILE_LIST is the output of `grep -o '[A-Z][A-Za-z0-9]*\.java'` and therefore contains glob fragments (`*SignatureProviderFactory`, `EcdhEsA*Kw…`, `KwCekManagementProviderFactory.java`) and one documented rename (`AttestationX509CertificateValidator.java`) that are expected "missing" results (carried over from 11-17).
- Pre-flight: add a step to `git pull`/`git ls-remote` check against origin before the review (HEAD moved mid-run this time) and to record the range commit count.
- C1 template counts: 32 GAPs / 63 rows.
- Add a Section A/B3 row for `TrustMaterialSdJwtIssuerResolver` with its new path `services/src/main/java/org/keycloak/broker/provider/`.

---

*Review conducted against Keycloak `main` @ `ae47baf966` on 2026-11-30. `pqc_overview.html` and all domain/gap markdown files were left unmodified, pending reviewer approval.*
