# Changelog — Cross.Headers

Published versions: [GitHub Releases](https://github.com/denis-peshkov/Cross.Headers/releases).

---

## v2.0.1 — 14 Dec 2026

### Packaging

- Updated NuGet package icons: `icon.png`, `icon.svg`.

### Repository tooling

- `.cursor/triage`: bump `@cursor/sdk` to `^1.6.0`, add `zod` `^4.6.6`, refresh `yarn.lock`.

---

## v2.0.0 — 14 Dec 2026

### Library

- Added target framework `net11.0` (OpenIdConnect / Configuration.Binder 11.0.1).
- Middleware pipeline: `ConfigureAwait(false)` on `HeadersMiddleware`, `DefaultHeadersMiddleware`, and `UserHeadersMiddleware`.
- License changed from MIT to Apache-2.0 (`LICENSE.md`, nuspec SPDX).
- Moved pack metadata to `Cross.Headers/config.nuspec`; aligned net10.0 dependency patches (10.0.14).

### Tests

- `Cross.Headers.Tests`: added `net11.0` TFM and TestHost 11.0.1.

### Packaging / CI

- `dotnet.yml`: install .NET 11.0.x SDK; pack from `Cross.Headers/config.nuspec`.
- GitVersion: `next-version: 2.0.0`; feature-branch label uses named capture `{BranchName}`.

### Documentation

- `ReleaseNotes.txt` → `docs/CHANGELOG.md`; added `docs/BREAKING.md` and `docs/CONTRIBUTING.md`.
- README: TFM badge through net11.0, contributing path into `dev`, Apache-2.0 license link.

### Repository

- Cursor rules/skills (release-plan, triage, CodeRabbit, PR message) and multi-repo conventions.
- GitHub rulesets (master/dev/release-hotfix/tags/secrets), branch-policy, breaking-gate, triage, backmerge workflows.
- Issue/PR templates, labels, FUNDING; EditorConfig / ReSharper alignment.

---

## v1.3.0 — 2 Nov 2026

### Library

- Added X-Country-Code / CountryCode and CountryDefault (default US).
- MapFrom: also copies UserClaims.

### Tests

- Tests: CountryCode coverage, MapFrom, AddHeaders, UserScopes for non-user, invalid correlation id.

### Documentation

- README: target frameworks, package dependency table, request headers table, Features / Contributing / License.

---

## v1.2.0 — 25 Mar 2026

### Library

- Fix packages versions.

---

## v1.1.1 — 25 Mar 2026

### Library

- Small pipeline changes.

---

## v1.1.0 — 7 Mar 2026

### Library

- HeadersMiddleware: fixed Guid parsing from X-Correlation-Id header.

### Dependencies

- PackageReference: framework-specific versions for net6.0–net10.0 (OpenIdConnect, Configuration.Binder).

### Packaging

- config.nuspec: dependencies aligned with csproj for all target frameworks.

### Tests

- Cross.Headers.Tests: integration tests for middleware pipeline and IHeadersContextAccessor.

### Documentation

- README: corrected middleware order (Headers → DefaultHeaders → UserHeaders).

---

## v1.0.1 — 6 Mar 2026

### Packaging

- config.nuspec: updated tags, aligned description.

### Documentation

- README: added project description, AddHeaders registration example, middleware order documentation.
- README: translated to English.

---

## v1.0.0 — 24 Feb 2026

### Library

- Initial version.
