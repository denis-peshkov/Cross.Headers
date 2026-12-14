Ниже — **проблемы внутри библиотеки**, по уровню критичности. Аудит по дельте ветки относительно базовой ветки (обычно `master`).

> **Версия:** `2.0.0` (published / closed) · **ветка:** `dev` · **база:** `origin/master` (`v1.3.0`) · **дата:** `2026-12-14`
>
> **Релиз (если есть):** https://github.com/denis-peshkov/Cross.Headers/releases/tag/v2.0.0
>
> **Легенда:** ⬜ open · ✅ done · 🟨 partial / принято · ❌ blocker
>
> **Предыдущий план:** —
>
> Дельта: `origin/master...HEAD` — **3** коммита · **111** файлов · **+10748 / −118**. Open C/H/M/L пустые.

**CodeRabbit:**
- не запускался.

**PR:** [#6](https://github.com/denis-peshkov/Cross.Headers/pull/6) (BREAKING: switch package license to Apache-2.0 and harden the repository).

---

## Критично (безопасность)

---

## Высокий (логика / licensing / auth model)

---

## Средний (противоречия / баги контрактов)

---

## Низкий (техдолг / несогласованности)

---

## Принято (осознанный trade-off)

- Major SemVer (`GitVersion.yml` `next-version: 2.0.0`) из‑за смены лицензии MIT → Apache-2.0, а не patch после `1.3.0`.
- Shared Cursor rules/skills (включая Angular/frontend) живут в этом .NET-only репозитории ради multi-repo consistency.
- NuGet license через SPDX `Apache-2.0` в nuspec без отдельного `LICENSE.md` в `files` пакета (выражение достаточно для NuGet.org).

---

## Закрыто (проверено в коде)

| # | Суть |
|---|---|
| ✅ #M2 Docs SemVer retarget to 2.0.0 | CHANGELOG / BREAKING / plan выровнены с GitVersion `MajorMinorPatch` = `2.0.0` |
| ✅ #H1 BREAKING license MIT→Apache-2.0 | `docs/BREAKING.md` From 1.3.0→2.0.0: смена лицензии для потребителей |
| ✅ #M1 CHANGELOG split vs published 1.3.0 | `v1.3.0` датирован 2 Nov 2026; net11.0 / Apache / tooling — в `v2.0.0` |
| ✅ #L1 nuspec releaseNotes | `config.nuspec` releaseNotes: краткий summary + ссылки на CHANGELOG / BREAKING |
| ✅ net11.0 TFM | csproj + TestHost 11.0.1 + CI SDK 11.0.x + nuspec `lib/net11.0` / dependency group |
| ✅ ConfigureAwait(false) | Headers / DefaultHeaders / UserHeaders middleware |
| ✅ nuspec path | `_nuget/config.nuspec` → `Cross.Headers/config.nuspec`; pack workflow обновлён |
| ✅ net10.0 dep patches | OpenIdConnect / Binder → 10.0.14 в csproj и nuspec |
| ✅ Docs consumer surface | `docs/CHANGELOG.md`, `docs/BREAKING.md`, `docs/CONTRIBUTING.md`; README TFM / license / contributing |
| ✅ Repo protection & triage | GitHub rulesets, branch-policy, breaking-gate, triage, backmerge; issue/PR templates |
| ✅ Cursor guidance | rules + skills (release-plan, triage, CodeRabbit, pr-message, db-scripts) |
| ✅ GitVersion feature label | named capture `(?<BranchName>.+)` for `{BranchName}` |
| ✅ Issue template contact_links | `config.yml`: empty `contact_links` (blank issues disabled) |
| ✅ GitVersion next-version 2.0.0 | якорь major после license change |

---

## Что в библиотеке уже нормально

- Публичный API middleware / `IHeadersContextAccessor` / CountryCode из `v1.3.0` не ломается кодом дельты (additive TFM + await); breaking для потребителей — лицензия.
- Breaking gate / `docs/BREAKING.md` — единственный consumer source для breaking.
- Тестовый TFM-набор выровнен с библиотекой (`net6.0`–`net11.0`).

---

## Приоритет фиксов

_(пусто — релиз `2.0.0` опубликован; открытый backlog → [`TO-DO.md`](TO-DO.md).)_
