Ниже — **проблемы внутри библиотеки**, по уровню критичности. Аудит по дельте ветки относительно базовой ветки (обычно `master`).

> **Версия:** `1.3.1` · **ветка:** `dev` · **база:** `origin/master` · **дата:** `2026-12-14`
>
> **Релиз (если есть):** https://github.com/denis-peshkov/Cross.Headers/releases/tag/v1.3.1
>
> **Легенда:** ⬜ open · ✅ done · 🟨 partial / принято · ❌ blocker
>
> **Предыдущий план:** —
>
> Дельта: `origin/master...HEAD` — **2** коммита · **108** файлов · **+10600 / −104**. Open C/H/M/L пустые.

**CodeRabbit:**
- не запускался.

**PR:** —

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

- Shared Cursor rules/skills (включая Angular/frontend) живут в этом .NET-only репозитории ради multi-repo consistency.
- NuGet license через SPDX `Apache-2.0` в nuspec без отдельного `LICENSE.md` в `files` пакета (выражение достаточно для NuGet.org).

---

## Закрыто (проверено в коде)

| # | Суть |
|---|---|
| ✅ #H1 BREAKING license MIT→Apache-2.0 | `docs/BREAKING.md` From 1.3.0→1.3.1: смена лицензии для потребителей |
| ✅ #M1 CHANGELOG 1.3.0 vs 1.3.1 split | `v1.3.0` датирован 2 Nov 2026 (published); net11.0 / Apache / tooling — в `v1.3.1` |
| ✅ #L1 nuspec releaseNotes for 1.3.1 | `config.nuspec` releaseNotes: краткий summary + ссылки на CHANGELOG / BREAKING |
| ✅ net11.0 TFM | csproj + TestHost 11.0.1 + CI SDK 11.0.x + nuspec `lib/net11.0` / dependency group |
| ✅ ConfigureAwait(false) | Headers / DefaultHeaders / UserHeaders middleware |
| ✅ nuspec path | `_nuget/config.nuspec` → `Cross.Headers/config.nuspec`; pack workflow обновлён |
| ✅ net10.0 dep patches | OpenIdConnect / Binder → 10.0.14 в csproj и nuspec |
| ✅ Docs consumer surface | `docs/CHANGELOG.md`, `docs/BREAKING.md`, `docs/CONTRIBUTING.md`; README TFM / license / contributing |
| ✅ Repo protection & triage | GitHub rulesets, branch-policy, breaking-gate, triage, backmerge; issue/PR templates |
| ✅ Cursor guidance | rules + skills (release-plan, triage, CodeRabbit, pr-message, db-scripts) |
| ✅ GitVersion feature label | named capture `(?<BranchName>.+)` for `{BranchName}` |
| ✅ Issue template contact_links | `config.yml`: empty `contact_links` (blank issues disabled) |

---

## Что в библиотеке уже нормально

- Публичный контракт middleware order и `IHeadersContextAccessor` / CountryCode из `v1.3.0` не ломается этой дельтой (additive TFM + license + await).
- Breaking gate / `docs/BREAKING.md` заведены как единственный consumer source для breaking.
- Тестовый TFM-набор выровнен с библиотекой (`net6.0`–`net11.0`).

---

## Приоритет фиксов

Оставшаяся работа этой дельты: **нет** (open C/H/M/L пустые).

Кросс-версионный backlog: [`docs/TO-DO.md`](TO-DO.md).
