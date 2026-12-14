# Contributing to Cross.Headers

Thank you for your interest in the project.

## Quick links

- [Report an issue](https://github.com/denis-peshkov/Cross.Headers/issues/new)
- [Open PRs](https://github.com/denis-peshkov/Cross.Headers/pulls)
- [CI (.NET)](https://github.com/denis-peshkov/Cross.Headers/actions/workflows/dotnet.yml)
- [CI (back-merge master → dev)](https://github.com/denis-peshkov/Cross.Headers/actions/workflows/backmerge-master-to-dev.yml)
- [Breaking gate](https://github.com/denis-peshkov/Cross.Headers/actions/workflows/breaking-gate.yml)
- [SonarCloud](https://sonarcloud.io/summary/new_code?id=Cross.Headers)
- [NuGet](https://www.nuget.org/packages/Cross.Headers/)
- Consumer docs: [`README.md`](../README.md), [`docs/BREAKING.md`](BREAKING.md), [`docs/CHANGELOG.md`](CHANGELOG.md)

---

## What is Cross.Headers?

**Cross.Headers** is a NuGet ASP.NET Core middleware library for .NET (`net6.0`–`net11.0`):

- correlation id, CSP (`CSPFrameAncestors`), and request context from HTTP headers;
- defaults for system/business/country/language/currency (`DefaultHeadersMiddleware`);
- user id/name/scopes/claims from `HttpContext.User` after authentication (`UserHeadersMiddleware`);
- scoped `IHeadersContextAccessor` (+ `MapFrom`) for request-scoped consumers.

Hosts call `services.AddHeaders(configuration)`, then register middleware in the documented order (CORS → Headers → DefaultHeaders → Authentication → UserHeaders → Authorization).

---

## How you can help

| Type | Examples |
|---|---|
| **Report** | Bug with repro steps, expected/actual behavior, package version and TFM |
| **Fix** | Header parsing, defaults/fallbacks, middleware order regressions |
| **Build** | New header/context field, middleware behavior, integration tests |
| **Review** | PR review, especially auth/claims and public API changes |
| **Document** | `README.md`, `docs/BREAKING.md`, `docs/CHANGELOG.md`, `Cross.Headers/config.nuspec` |

---

## Development principles

### Public contracts

`IHeadersContextAccessor`, request header names (`HeadersConstants`), middleware order, and configuration keys (`CountryDefault`, `LanguageDefault`, `CurrencyDefault`, `CSPFrameAncestors`) are contracts for NuGet consumers. Breaking changes require an entry in `docs/BREAKING.md` only (`config.nuspec` `releaseNotes` links there and must not duplicate the list).

### Security-minded headers

Do not log raw `Authorization` / access tokens or other secrets. Treat claim/header-derived PII carefully in samples and tests (use placeholders).

### Minimal diff

Do not mix refactoring, formatting untouched files, and a feature in one PR. Drive-by changes belong in a separate PR.

### Repository conventions

- `.editorconfig` — style source (UTF-8 BOM for `.cs` / `.csproj` / `.sln` / `.slnx`, LF, 4 spaces for `.cs`).
- `GlobalUsings.cs` — shared `using` directives; `ImplicitUsings` = `disable`.
- New `.cs` / `.csproj` / `.sln` / `.slnx` files — **UTF-8 with BOM**.
- Tests — **NUnit**; method names `Given[X]_When[Y]_Then[Z]` (do **not** append `Async` to the test name). Canonical: [`.cursor/rules/300-testing-dotnet.mdc`](../.cursor/rules/300-testing-dotnet.mdc).

More details: [`.cursor/rules/`](../.cursor/rules/) (for Cursor/IDE).

---

## In scope / out of scope

### In scope

- `Cross.Headers/` — library (middleware, accessor, extensions, constants);
- `Cross.Headers.Tests/` — middleware / DI / MapFrom tests;
- `README.md`, `docs/BREAKING.md`, `docs/CHANGELOG.md`, `Cross.Headers/config.nuspec`;
- CI: `.github/workflows/dotnet.yml`, `branch-policy.yml`, `breaking-gate.yml`, `triage.yml`, `backmerge-master-to-dev.yml`.

### Out of scope (without maintainer discussion)

- Host-app frameworks or sample apps as a required deliverable;
- New external dependencies without a strong reason;
- Consumer-breaking changes without a `docs/BREAKING.md` entry;
- Secrets, keys, `.env` in commits.

---

## Branches and releases

```
                        ┌──── CI merge ─────────┐     (master → dev, no PR)
feature/* ──┐           ▼                       │
fix/*     ──┼── PR ──► dev ── merge ──► master ─┴─► NuGet + git tag
chore/*   ──┘                              ▲
                                           │
                                 release/* / hotfix/* (owner only)
```

| Branch | Purpose | Who |
|---|---|---|
| `dev` | Feature integration | **Default PR target** for all contributors |
| `master` | Stable release; GitVersion, tag, NuGet push | **Owner only** — direct push and PRs |
| `feature/*` | New functionality | Contributors |
| `fix/*` | Bug fixes | Contributors |
| `chore/*` | CI, deps, docs-only, maintenance | Contributors |
| `release/*` | Release preparation | **Owner only** — branch creation and push |
| `hotfix/*` | Urgent production patches | **Owner only** — branch creation and push |

**Access rules (enforced in CI via `.github/workflows/branch-policy.yml`):**

- Contributors open PRs **only into `dev`** from `feature/*`, `fix/*`, or `chore/*`.
- PRs targeting **`master`** — repository owner only (`denis-peshkov`).
- Pushing to **`master`**, **`release/*`**, or **`hotfix/*`** — owner only.
- Release merge `dev` → `master`, tags, and NuGet publish — maintainer step after release checklist.
- After changes land on **`master`**, CI (`.github/workflows/backmerge-master-to-dev.yml`) **merges `master` into `dev` and pushes** (no PR, no build wait) using the owner PAT secret **`TAGTOKEN`** — required to bypass Protect-dev (PR + `build`). Plain `GITHUB_TOKEN` is rejected (`GH013`). If there are conflicts, the job fails — resolve locally and push to `dev`.

Versioning: **GitVersion** (`GitVersion.yml`). `dev` is pre-release (`-dev.N`), not a release branch.

---

## Branch naming

Prefix + kebab-case description:

| Prefix | When |
|---|---|
| `feature/` | New functionality |
| `fix/` | Bug fix |
| `chore/` | CI, deps, docs-only, maintenance |

Examples:

```
feature/country-code-default
fix/correlation-id-invalid-guid
chore/sonar-quality-gate-docs
```

---

## Commit messages

Use **clear English** messages in imperative/descriptive style (as in repository history):

```
Add CountryCode defaults and whitespace fallback
Fix correlation id parsing for invalid Guid headers
Update README request headers table
```

For breaking changes, explicitly include `BREAKING:` in the commit body or PR description.

`docs/CHANGELOG.md` is maintained by maintainers before release (not a contributor checklist item).

---

## Pull request process

### 1. Preparation

```bash
git checkout dev
git pull origin dev
git checkout -b feature/short-description
```

### 2. Changes

- Follow directory structure (`Middleware/`, `Extensions/`, `Constants/`).
- Do not touch unrelated files.
- Breaking change → `docs/BREAKING.md` only (nuspec keeps a link, not a duplicate list).

### 3. Tests (required)

See [Testing](#testing).

### 4. Open PR

- **Base branch:** `dev` (required for contributors)
- **Do not** open PRs into `master`, `release/*`, or `hotfix/*` unless you are the repository owner
- Description: what, why, how to verify (in **English** — for GitHub history and the triage bot)
- For auth/claims/header secrets — explicitly note risks
- Breaking consumer change → prefix the **PR title** with `BREAKING:`
- CI detects `BREAKING:` title and/or a `docs/BREAKING.md` diff, adds the `breaking-changes` label, and **fails** until the repository owner adds `breaking-approved` (a comment is not enough)

### 5. CI

Must pass:

- `.NET` workflow (`dotnet build` + `dotnet test`)
- Branch policy (`.github/workflows/branch-policy.yml`) — contributors cannot PR to `master` or push `release/*` / `hotfix/*`
- `Breaking gate` when the PR is consumer-breaking (`BREAKING:` title and/or `docs/BREAKING.md` changed) — owner must add `breaking-approved`
- SonarCloud quality gate on PR (`sonar.qualitygate.wait=true`)
- Triage PR comment job when enabled (`CURSOR_API_KEY`) — must not fail on large diffs

### 6. Review and merge

After approval — merge into `dev`. Release to `master` and NuGet publish is a separate maintainer step.

### One PR rule

**One PR = one feature or one fix.** Split large changes (library + tests → docs).

---

## Testing

**Canonical:** [`.cursor/rules/300-testing-dotnet.mdc`](../.cursor/rules/300-testing-dotnet.mdc) (naming `Given[X]_When[Y]_Then[Z]`, AAA, categories, layout, coverage commands). Do not use a different naming style in new or renamed tests.

### Local run

```bash
dotnet build Cross.Headers.slnx
dotnet test Cross.Headers.Tests/Cross.Headers.Tests.csproj
```

With coverage (as in CI) — see the OpenCover example in `300-testing-dotnet.mdc`.

### Pre-PR checklist

- [ ] Tests added/updated for changed behavior (`Given[X]_When[Y]_Then[Z]`)
- [ ] `dotnet test` — green locally (all TFMs when touching shared library code)
- [ ] Middleware / header / claims changes covered with TestHost integration tests when behavior is request-scoped
- [ ] No secrets in code or test data

---

## Documentation

| What changed | Update |
|---|---|
| Public API / middleware order / config keys | `README.md` |
| Breaking change for consumers | `docs/BREAKING.md` only (`config.nuspec` `releaseNotes` = link, no duplicate list) |
| New configuration option | `README.md`, XML on public types when present |
| Package dependencies / TFMs | `Cross.Headers.csproj`, `Cross.Headers/config.nuspec`, README TFM badge |

---

## Security

For issues/PRs on the following topics, include package version and minimal repro:

- access tokens / `Authorization` header handling;
- claims / user context leakage in logs;
- CSP / security header behavior;
- PII in correlation / custom headers.

**Do not publish** live tokens, passwords, or production secrets in issues/PRs.

---

## License

Code is under the [Apache License 2.0](../LICENSE.md). By contributing, you agree that your contributions are licensed under the same terms.

There is no separate CLA — merging a PR means agreement with the repository license.

---

## For maintainers (internal)

- Triage: `.cursor/skills/`, `bash .cursor/triage/collect-data.sh`
- GitHub CLI wrapper for triage: `.cursor/triage/gh-wrapper.sh`
- Release gate / version plans: [`.cursor/skills/release-plan/SKILL.md`](../.cursor/skills/release-plan/SKILL.md) when present

---

## Questions?

- Bugs and features: [GitHub Issues](https://github.com/denis-peshkov/Cross.Headers/issues)
- Usage / integration: open a **Question** issue

**Thank you for contributing to Cross.Headers.**
