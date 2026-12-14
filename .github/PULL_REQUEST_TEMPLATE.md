<!-- PR body: short narrative + minimal checklist. English only. -->

## Summary

<!-- What changed and why. Prefix the PR title with BREAKING: when needed. Add "Closes: #0000" if applicable. -->

Closes: #0000

---

## Changes

<!-- Extend `path/to/file.cs` — numbered list; optional scope line at the end. -->

1. …
2. …

**Scope:** N files, ~N lines.

---

## Test plan

<!-- How you verified the change — check off before merge. -->

- [ ] New or updated tests cover the changed behavior
- [ ] `dotnet build Cross.Headers.slnx` — green locally
- [ ] `dotnet test Cross.Headers.Tests/Cross.Headers.Tests.csproj` — green locally

---

## Risks / notes

<!-- Required for auth/claims, Authorization header, CSP, PII/logging, or breaking changes. Otherwise write "N/A". -->

N/A

---

## Checklist

- [ ] I have read and followed [CONTRIBUTING.md](../docs/CONTRIBUTING.md).
- [ ] There is no other open [pull request](https://github.com/denis-peshkov/Cross.Headers/pulls) for the same fix or feature.
- [ ] **One PR = one feature or one fix** — no unrelated refactors or drive-by formatting.
- [ ] `.editorconfig` respected; no secrets committed.
- [ ] If this PR changes public API, middleware order, header names, or configuration keys, update [`README.md`](../README.md) as needed.
- [ ] If this PR is breaking for NuGet consumers, update [`docs/BREAKING.md`](../docs/BREAKING.md) (sole breaking-change list) and prefix the **PR title** with `BREAKING:`.
- [ ] If this PR touches auth / claims / Authorization / CSP / logging of request context, the risks are described above and the diff contains no secrets.

---

## AI assistance

- [ ] AI was used to generate or assist with this PR. *Describe briefly what AI helped with and what you manually verified.*

---

**License:** By opening this PR, you agree that contributions are under the [Apache License 2.0](../LICENSE.md).
