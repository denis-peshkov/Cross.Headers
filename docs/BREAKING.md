# Breaking changes (NuGet consumers)

Breaking changes for **Cross.Headers**, grouped by **from → to** package version.
Sections are **newest first** (top) → **oldest last** (bottom). When skipping releases, apply every intervening section **from oldest to newest** (bottom-up through the relevant range).

| Upgrade path | Section |
|---|---|
| `1.3.0` → `1.3.1+` | [From 1.3.0 to 1.3.1](#from-130-to-131) |

Breaking-change details live **only** in this file. [`Cross.Headers/config.nuspec`](../Cross.Headers/config.nuspec) `releaseNotes` should link here and must not duplicate the versioned sections.

---

## From 1.3.0 to 1.3.1

Release: [v1.3.1](https://github.com/denis-peshkov/Cross.Headers/releases/tag/v1.3.1).

### License

- Package license changed from **MIT** to **Apache-2.0** (SPDX in `config.nuspec`; full text in [`LICENSE.md`](../LICENSE.md)).
- Downstream redistributors may need to satisfy Apache-2.0 notice/attribution requirements where MIT previously applied.
