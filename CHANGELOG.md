# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Pre-1.0 releases (`v0.x`) are pre-production and may introduce breaking changes
between minor versions.

## [Unreleased]

### Added

- Base repository documentation: `README.md`, `CONTRIBUTING.md`, `SECURITY.md`,
  `PRIVACY_POLICY.md` (draft), `NOTICE`, this changelog.
- Copilot instruction files under `.github/instructions/` covering C#/MAUI
  conventions and cryptography / security invariants.
- Solution skeleton: `ArterialJournal.sln` with 11 project stubs
  (Domain, Crypto, Data, Export, Billing, Devices, HealthConnect, App, and
  three test projects), `Directory.Build.props`, `Directory.Packages.props`
  with Central Package Management enabled, `.editorconfig`, and `global.json`
  pinned to .NET SDK `9.0.304`.

### Changed

- License switched from BSD-3-Clause stub to **Apache License 2.0**.
