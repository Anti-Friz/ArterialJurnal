# Security Policy

Arterial Journal handles personal health information. Security reports are
taken seriously and triaged before any other work.

## Supported versions

The project is pre-alpha. Until `v1.0.0` is released, only the latest commit on
`main` receives security fixes.

| Version     | Supported |
|-------------|-----------|
| `main`      | Yes       |
| Pre-alpha tags (`v0.x`) | Best effort |

Once we ship `v1.0.0`, this table will track the two most recent minor versions.

## Reporting a vulnerability

**Do not open a public GitHub issue for security problems.**

Please use GitHub's private vulnerability reporting:

1. Go to the repository's **Security** tab.
2. Choose **Report a vulnerability**.
3. Provide as much of the following as you can:
   - Affected commit SHA / release tag.
   - Reproduction steps or a proof-of-concept.
   - Impact assessment (confidentiality, integrity, availability).
   - Any suggested mitigation.

If private vulnerability reporting is unavailable, email the maintainer. The
contact address will be published here once confirmed; until then, use GitHub's
private reporting channel.

<!-- TODO(F0.1.4): confirm and publish a dedicated security contact email
     before the first public release. -->

## What to expect

- Acknowledgement within a reasonable timeframe after your report reaches us.
- A coordinated fix: we will not publish the details until a patched release
  is available or mitigation instructions are ready.
- Credit in the release notes if you wish (opt-in).

## Out of scope

- Missing security headers or TLS configuration on third-party services we do
  not operate.
- Reports that require already-compromised devices or root access, unless they
  demonstrate a privilege escalation beyond what such access already grants.
- Social-engineering attacks against maintainers or users.
- Theoretical weaknesses in standard cryptographic primitives (AES-GCM,
  Argon2id, PBKDF2-SHA256) used within their documented parameters.

## Cryptographic invariants

Contributors must preserve the following invariants. Reports demonstrating a
violation of any of these are in scope:

- No hard-coded secrets, keys, or API tokens in the repository.
- All symmetric encryption uses **AES-GCM** with a 12-byte nonce; format
  `nonce || tag || ciphertext`.
- PBKDF2 uses SHA-256 with **≥ 210 000 iterations**.
- Argon2id parameters: `m = 64 MiB`, `t = 3`, `p = 2`.
- Random values come exclusively from `RandomNumberGenerator`.
- No use of MD5, SHA-1, DES, ECB, or `System.Random` for security purposes.
- Full-database encryption via SQLCipher; sensitive fields are additionally
  encrypted at field level with AES-GCM.

See [AGENTS.md](AGENTS.md) for the full security rules and
[CONTRIBUTING.md](CONTRIBUTING.md) for the contribution workflow.
