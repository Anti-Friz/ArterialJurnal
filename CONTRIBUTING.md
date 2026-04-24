# Contributing to Arterial Journal

Thank you for considering a contribution. This document covers the workflow,
coding conventions, and commit style we use.

## Code of conduct

Be respectful. Follow the spirit of the
[Contributor Covenant](https://www.contributor-covenant.org/). Harassment,
discrimination, or personal attacks are not tolerated.

## Before you start

- Read the [README](README.md) for the project overview and public roadmap.
- Detailed design documents and the internal task tracker are kept privately
  by the maintainer. Before starting non-trivial work, open an issue to align
  on scope and approach.
- **Do not add new NuGet dependencies** without prior discussion — each
  dependency is a supply-chain risk.

## Local development

Requirements:

- .NET 9 SDK (version pinned in `global.json` once it lands).
- .NET MAUI Android workload: `dotnet workload install maui-android`.
- Android SDK / Android Studio for emulator and signing tools.
- Git LFS if you work with binary design assets.

Build and test:

```sh
dotnet restore
dotnet build
dotnet test
dotnet format --verify-no-changes
```

GitHub Codespaces cannot build the MAUI Android head. In Codespaces, limit work
to the `Domain` and `Crypto` projects and their tests.

## Branching and pull requests

- Trunk-based: branch from `main`, short-lived feature branches.
- One task per branch per pull request.
- Branch naming: `<type>/<task-id>-<slug>`, e.g. `feat/f1.1.3-aes-gcm-encryptor`,
  `chore/f0.1-base-docs`.
- Open a draft PR early if you want feedback.
- PR checklist (also enforced by template):
  - [ ] Build passes locally.
  - [ ] Tests added or updated and passing.
  - [ ] `dotnet format` clean.
  - [ ] No secrets or credentials committed (see [SECURITY.md](SECURITY.md)).
  - [ ] `CHANGELOG.md` updated under `[Unreleased]` when user-visible behaviour changes.
  - [ ] Task ID referenced in PR description.

## Commit style

We use [Conventional Commits](https://www.conventionalcommits.org/). Allowed types:

- `feat:` — new user-visible feature.
- `fix:` — bug fix.
- `refactor:` — code change that neither fixes a bug nor adds a feature.
- `docs:` — documentation only.
- `chore:` — tooling, build, repo hygiene.
- `test:` — adding or fixing tests.
- `security:` — security-relevant change.

Include the task ID in the footer when applicable:

```
feat(crypto): add AES-GCM encryptor

Implements the nonce(12) || tag(16) || ciphertext format.

Refs: F1.1.3
```

All commits, code, and public documentation are written in **English**.
Chat and interactive discussions may be in Ukrainian.

## Coding conventions

Highlights (full rules are maintained privately by the maintainer; ask in an
issue if anything here is unclear):

- C# 12+, `Nullable` enable, `ImplicitUsings` enable, `TreatWarningsAsErrors=true`.
- File-scoped namespaces, `async` methods suffixed with `Async`.
- No hard-coded user-facing strings — use `.resx` resources
  (enforced by the `UseResourceStrings` analyzer).
- No `async void` outside event handlers.

## Security-sensitive changes

Any change under `src/ArterialJournal.Crypto/`, `src/ArterialJournal.Data/`, or
`src/ArterialJournal.Billing/` requires extra care. Preserve the cryptographic
invariants listed in [SECURITY.md](SECURITY.md) (AES-GCM only, no MD5/SHA-1,
PBKDF2 ≥ 210 000 iterations, Argon2id m=64MB/t=3/p=2, etc.). If a change might
weaken them, open an issue first.

Never commit secrets. If you accidentally do, rotate the credential immediately
and follow the steps in [SECURITY.md](SECURITY.md).

## Reporting bugs and requesting features

Use the GitHub issue templates. For suspected security vulnerabilities, follow
[SECURITY.md](SECURITY.md) — do **not** open a public issue.
