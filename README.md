# Arterial Journal

Privacy-by-design, offline-first Android journal for tracking blood pressure.
Built with **.NET MAUI** on **.NET 9** (Android target only in MVP).

> **Disclaimer.** Arterial Journal is a personal diary, **not a medical device**.
> It does not diagnose, treat, or provide medical advice. Always consult a
> qualified healthcare professional regarding your blood pressure readings.

## Status

Pre-alpha. Phase 0 (repository preparation) in progress. See the roadmap below.

<!-- CI badges will be added once workflows land. -->

## Roadmap

The project is developed in phases. Internal design documents and the detailed
task tracker are kept privately by the maintainer; this roadmap is the public
summary.

- **Phase 0 — Repository preparation.** Base documentation, project skeleton,
  CI/CD, code-quality tooling.
- **Phase 1 — Security core.** Android Keystore integration, AES-GCM and
  Argon2id primitives, SQLCipher-backed EF Core database, PIN + biometric
  auth gate, Android hardening (`FLAG_SECURE`, no cleartext traffic,
  `allowBackup="false"`).
- **Phase 2 — Domain and repository.** Measurement model, WHO/ESC
  classification, deduplication, statistics, use cases — all unit-testable
  without an emulator.
- **Phase 3 — Localisation foundation.** `.resx` resources, plural rules,
  Roslyn analyzer forbidding hard-coded UI strings.
- **Phase 4 — UI MVP.** Shell navigation, onboarding, entry screen, dashboard
  with LiveCharts2, history list, settings — no external integrations yet.
- **Later phases** will add optional integrations (BLE blood-pressure cuffs
  and heart-rate monitors, Health Connect mirror, exports to CSV/PDF/FHIR,
  encrypted backup, donation module) — each strictly opt-in.

Policies:

- [SECURITY.md](SECURITY.md) — vulnerability reporting.
- [PRIVACY_POLICY.md](PRIVACY_POLICY.md) — draft privacy policy (finalised before Play Store release).
- [CONTRIBUTING.md](CONTRIBUTING.md) — how to contribute, commit style, local build.
- [CHANGELOG.md](CHANGELOG.md) — user-visible changes.

## Core principles

- **Offline-first.** The encrypted local SQLite database is the single source of truth.
- **Privacy-by-design.** No analytics of medical data. No proprietary servers. All network integrations are opt-in.
- **Defence in depth.** SQLCipher (full-database) + field-level AES-GCM on sensitive fields; Android Keystore-backed keys; PIN + biometric auth gate.
- **Not a medical device.** Informational journal only; WHO/ESC categories are displayed for reference, never as advice.

## Building

Local build requires the .NET MAUI Android workload:

```sh
dotnet workload install maui-android
dotnet build
```

Full build / debug is supported only locally. In GitHub Codespaces, only the
`Domain` and `Crypto` test projects can be executed (the MAUI Android workload
is unavailable there).

## License

Licensed under the [Apache License, Version 2.0](LICENSE). See also [NOTICE](NOTICE).
