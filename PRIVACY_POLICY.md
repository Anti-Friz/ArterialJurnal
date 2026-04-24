# Privacy Policy — Arterial Journal

> **Draft.** This policy is a working draft. It will be finalised, reviewed,
> and translated before the first public release on Google Play. Nothing in
> this document yet constitutes a binding legal commitment.

Last updated: 2026-04-24.

## 1. Summary

Arterial Journal is an **offline-first** Android application for keeping a
personal journal of blood pressure measurements. The application is designed
so that your health data:

- stays on your device,
- is encrypted at rest,
- is never transmitted to servers operated by the developer,
- is only shared with third parties if **you** explicitly opt in.

The developer does not run any backend servers that receive your medical data.

## 2. Who we are

- **Data controller (developer):** Anti-Friz (individual developer).
- **Contact:** see [SECURITY.md](SECURITY.md). A dedicated privacy contact
  address will be published before the first public release.

<!-- TODO(F0.1.5): add legal entity, postal address, and privacy contact email
     once the Play Console account is registered. -->

## 3. Data we process

| Category | Examples | Where it is stored | When it leaves the device |
|---|---|---|---|
| Blood pressure readings | Systolic, diastolic, pulse, timestamp, arm, position, tags | Encrypted local SQLite database (SQLCipher) | Only via user-initiated export or opt-in Health Connect sync |
| Notes | Free-text notes attached to a measurement | Local database with **additional field-level AES-GCM** encryption | Only via user-initiated export |
| Authentication material | PIN hash (Argon2id + PBKDF2), biometric unlock token | Android Keystore / SecureStorage | Never |
| App settings | Theme, language, reminder schedule, units | Local SharedPreferences / SecureStorage | Never |
| BLE pairing data | Device MAC, name, last-used GATT profile | Local database | Never |
| Donation receipts | Google Play purchase token, product id, timestamp | Isolated local table (no FK to medical data) | Sent to Google Play for validation only |

We do **not** collect:

- Analytics or telemetry of medical data.
- Advertising identifiers.
- Crash reports containing personal data (if crash reporting is ever added,
  it will be opt-in and PII-stripped).
- Account or cloud-sync data on servers operated by the developer.

## 4. Legal basis (GDPR)

The application is designed to be usable without any network integration. When
integrations are enabled, processing relies on the following GDPR bases:

- **Article 6(1)(b) — contract performance** for core journal functionality on
  your device.
- **Article 6(1)(a) — explicit consent** for each optional integration
  (Health Connect, Bluetooth devices, donations, exports to third parties).
  Consent can be withdrawn at any time from the Settings screen.
- **Article 9(2)(a) — explicit consent** for processing of health data
  (special-category data under GDPR).

Health data never leaves the device unless you initiate an export or enable an
opt-in integration.

## 5. Third-party services

None are active by default. The following are available as **opt-in**
integrations:

- **Google Play Billing** — only when you open the Donate screen. Processes
  billing data under Google's own policy.
- **Android Health Connect** — only if you enable it. Data flows are
  bidirectional and under your control via the Health Connect app.
- **Bluetooth tonometers / heart-rate monitors** — only with pairing you
  initiate. No data leaves your device.
- **External apps of your choice** when you use the share / export features
  (CSV, PDF, encrypted `.aj` backup). The receiving app is governed by its own
  policy.

## 6. Retention

Data is retained until you delete it (individual measurement, bulk clear, or
uninstall). Uninstalling the application removes the encrypted database from
your device storage. Play Billing purchase records are retained by Google per
its policy.

## 7. Your rights

Under the GDPR you have the right to access, rectify, erase, restrict, and
port your data. Because the developer does not hold your medical data, you
exercise these rights directly within the app:

- **Access / portability:** export to CSV, PDF, or encrypted `.aj` backup.
- **Rectification:** edit any measurement.
- **Erasure:** delete a measurement or clear all data in Settings.
- **Restriction:** disable any opt-in integration at any time.

For data held by third parties (Google Play, Health Connect), contact those
providers directly.

## 8. Children

The application is not directed at children under 13 (or under 16 in some
jurisdictions). It is not a medical device and must not be relied on for
paediatric care.

## 9. Security

Technical and organisational measures include: full-database encryption with
SQLCipher, field-level AES-GCM for sensitive fields, Android Keystore-backed
master keys, PIN + biometric authentication, `FLAG_SECURE` on sensitive
screens, `allowBackup="false"`, TLS 1.3-only network configuration, no
cleartext traffic, and code analysis / dependency scanning in CI.

See [SECURITY.md](SECURITY.md) for vulnerability reporting and the list of
cryptographic invariants maintained across releases.

## 10. Changes to this policy

We will publish updates to this document in the repository and highlight
material changes in [CHANGELOG.md](CHANGELOG.md). Before the first public
release on Google Play, a final, versioned copy will be hosted at a stable
URL and linked from the Play Store listing.
