# Changelog — Cross.Headers

Published versions: [GitHub Releases](https://github.com/denis-peshkov/Cross.Headers/releases).

---

## v1.3.0 — (unreleased)

### Library

- Added X-Country-Code / CountryCode and CountryDefault (default US).
- MapFrom: also copies UserClaims.
- Added target framework net11.0 (OpenIdConnect / Configuration.Binder 11.0.1).
- License changed from MIT to Apache-2.0.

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
