# Security Policy

## Supported versions

| Version | Supported |
| ------- | --------- |
| 0.1.x   | ✅        |
| < 0.1   | ❌        |

Security fixes land on `main` and ship in the next `n-atlas` (npm) /
`natlas` (PyPI) release. The two packages are versioned together.

## Reporting a vulnerability

**Do not open a public issue for a security problem.**

Report it privately through
[GitHub Security Advisories](https://github.com/Kambah123/N-ATLAS-Kit/security/advisories/new)
on this repository. That keeps the report visible only to you and the
maintainer until a fix is ready.

A useful report includes:

- Which part is affected: the JavaScript SDK (`n-atlas`), the Python SDK
  (`natlas`), the `serve/` self-hosting gateway, the playground, or the docs.
- The package version, your OS, and your Node or Python version.
- Steps to reproduce, ideally a minimal snippet — with any API keys, tokens,
  or personal data removed.
- What an attacker could do with it, as far as you can tell.

This is a small, solo-maintained project with no bug-bounty programme. The
maintainer will acknowledge reports as soon as practical and will credit
reporters in the advisory and changelog unless you ask not to be named.

## Scope notes

- **Gateway API keys.** The `serve/` gateway refuses to start without API
  keys configured, by design. If you find a way to reach inference on a
  correctly configured gateway without a valid key, that is exactly the kind
  of report this policy exists for.
- **Secrets handling.** Keys belong in environment variables only — never in
  `NEXT_PUBLIC_*` variables, logs, or committed files (see
  [`CONTRIBUTING.md`](./CONTRIBUTING.md)). A code path that leaks a key into
  a response, log line, or error message is in scope.
- **Model weights and the N-ATLaS terms** are governed separately by NCAIR;
  see [`NOTICE`](./NOTICE). Issues with the gated model repositories
  themselves should go to their owners, not here.
- Vulnerabilities in third-party dependencies: report them here if this
  project exposes them in a way the upstream fix does not cover; otherwise
  upstream is the faster route, and a heads-up issue (without exploit
  details) is still welcome.
