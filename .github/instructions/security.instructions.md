---
applyTo: "src/ArterialJournal.Crypto/**,src/ArterialJournal.Data/**,src/ArterialJournal.Billing/**,**/*Security*.cs,**/*Auth*.cs"
---

# Security and cryptography instructions

These instructions apply to code that touches cryptography, persistence of
sensitive data, authentication, or in-app billing. Violations of any rule
below must fail code review.

## Secrets and credentials

- **Never commit secrets.** No API keys, signing keys, access tokens,
  passwords, private keys, or production configuration in source control.
- Keystore files (`*.keystore`, `*.jks`, `*.p12`, `*.pfx`),
  `keystore.properties`, `google-services.json`, service-account JSONs,
  and `play-billing-key.txt` are gitignored — keep it that way.
- Signing credentials are injected into CI via GitHub Actions secrets.
- If a secret is committed by mistake: rotate it immediately and open a
  report per `SECURITY.md`.

## Cryptographic primitives

- Use **`System.Security.Cryptography`** for symmetric crypto, key
  derivation, and random numbers.
- Use **`Konscious.Security.Cryptography`** for Argon2id only.
- Do **not** write custom cryptographic algorithms. Do not translate
  algorithms from other languages by hand.

### Allowed algorithms

- Symmetric encryption: **AES-GCM** via `System.Security.Cryptography.AesGcm`.
- Password / passphrase hashing: **Argon2id**
  (`m = 64 MiB`, `t = 3`, `p = 2`, 16-byte salt, 32-byte output).
- Key derivation from passphrases to keys:
  **PBKDF2-HMAC-SHA-256** with at least **210 000 iterations** and
  a 16-byte random salt.
- Hashing (non-password): **SHA-256** or **SHA-512**.
- Random bytes: `RandomNumberGenerator.Fill` / `GetBytes`.

### Forbidden algorithms

- **MD5**, **SHA-1**, **DES**, **3DES**, **RC4**.
- AES in **ECB** or **CBC without authenticated composition**.
- `System.Random`, `Guid.NewGuid` for cryptographic use.
- PBKDF2 with fewer than 210 000 iterations or with SHA-1.
- Custom "XOR + salt" or "hash then encrypt" constructions.

## AES-GCM format

All AES-GCM ciphertext in this project uses a single canonical layout:

```
[ nonce (12 bytes) ][ tag (16 bytes) ][ ciphertext (N bytes) ]
```

- The nonce is generated fresh for every encryption with
  `RandomNumberGenerator`. Never reuse a (key, nonce) pair.
- The tag is the 16-byte GCM authentication tag.
- Additional authenticated data (AAD) is allowed; when used, document what
  goes into it and verify on decrypt.
- Expose a single pair of helpers (`Encrypt`, `Decrypt`) in
  `ArterialJournal.Crypto`; do not duplicate the layout logic elsewhere.

## Key management

- Master keys live in the **Android Keystore** (StrongBox-backed when the
  device supports it). Never export key material to managed memory beyond
  the immediate use.
- Field-level keys are derived from the master key through a KDF with a
  per-record salt. Do not reuse keys across tables.
- `SecureStorage` (MAUI) is acceptable for low-sensitivity flags, but not
  for cryptographic key material.

## Database

- The entire SQLite database is encrypted with **SQLCipher** via
  `SQLitePCLRaw.bundle_e_sqlcipher`. The `PRAGMA key` call happens inside
  a custom `DbConnection` factory — do not leak the key elsewhere.
- Sensitive columns (notes, PII) are **additionally** encrypted field-level
  with AES-GCM via EF Core value converters.
- Migrations must never write plaintext of a previously encrypted column.
- Never log connection strings, PRAGMA values, or raw SQL that contains
  user data.

## Authentication

- PIN is derived through **Argon2id → PBKDF2** and stored as a hash with a
  per-user salt in the Android Keystore. Plain PINs never touch disk or
  logs.
- Biometric unlock is an optional convenience path that unwraps the master
  key; the PIN path must always remain functional as a fallback.
- Rate-limit PIN attempts with increasing delays (e.g. 1 s, 5 s, 30 s,
  5 min). After a configurable number of failures (default 10), trigger a
  local data wipe.
- Auto-lock on app backgrounding; the timeout is user-configurable.

## Android hardening

- `MainActivity` sets `Window.AddFlags(WindowManagerFlags.Secure)` to
  block screenshots and screen recording of sensitive screens.
- `AndroidManifest.xml`: `android:allowBackup="false"`,
  `android:usesCleartextTraffic="false"`, plus a network security config
  that pins TLS 1.3 and disables cleartext.
- No `INTERNET` permission until a feature actually needs it, and then
  only with an opt-in flow.
- R8 / ProGuard: keep rules minimal; never disable optimisation on
  security-sensitive assemblies without justification.

## Networking

- No outbound network calls by default. Every integration that uses the
  network must be opt-in with an explicit user consent flow.
- Use `HttpClient` configured with TLS 1.3, a short timeout, and no
  default credentials. Pin certificates for backend-specific integrations
  when feasible.
- Never send medical data, PIN, passphrase, or key material over the
  network. Ever.

## Billing

- The `ArterialJournal.Billing` module is isolated: it has **no foreign
  keys** and **no references** to tables or types that contain medical
  data. Donations and medical records must be unrelatable.
- Validate Google Play purchase tokens on-device only. Do not post them to
  any server operated by this project (there are none).
- Do not persist more billing data than strictly required for refunds and
  receipt display.

## Logging and telemetry

- No medical data in logs. No PII in logs. No secrets in logs.
- No remote telemetry. No crash reporting service unless explicitly
  opted-in by the user and with PII stripped at source.

## Review checklist

When reviewing a change under any path covered by these instructions:

- [ ] Does it introduce a new cryptographic primitive? If yes, is it on
      the allow-list above?
- [ ] Is every nonce fresh and random?
- [ ] Are errors surfaced without leaking sensitive values (keys, tokens,
      plaintext)?
- [ ] Are new log statements free of PII and medical data?
- [ ] Are new dependencies justified and scanned?
- [ ] Are new permissions in `AndroidManifest.xml` strictly necessary?
