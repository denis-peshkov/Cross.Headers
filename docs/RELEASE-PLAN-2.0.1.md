Ниже — **проблемы внутри библиотеки**, по уровню критичности. Аудит по дельте ветки относительно базовой ветки (обычно `master`).

> **Версия:** `2.0.1` · **ветка:** `hotfix/icon` · **база:** `origin/master` · **дата:** `2026-12-14`
>
> **Релиз (если есть):** https://github.com/denis-peshkov/Cross.Headers/releases/tag/v2.0.1
>
> **Легенда:** ⬜ open · ✅ done · 🟨 partial / принято · ❌ blocker
>
> **Предыдущий план:** [RELEASE-PLAN-2.0.0.md](RELEASE-PLAN-2.0.0.md)
>
> Дельта: `origin/master...HEAD` — **1** коммита · **4** файлов · **+71 / −70**. Open C/H/M/L пустые.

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

- Hotfix только иконки пакета + triage deps; API / middleware / лицензия не трогались.

---

## Закрыто (проверено в коде)

| # | Суть |
|---|---|
| ✅ #L2 Package icons refresh | `icon.png` / `icon.svg` обновлены (nuspec `icon.png` для NuGet) |
| ✅ #L3 Triage @cursor/sdk bump | `.cursor/triage`: `@cursor/sdk` `^1.0.22` → `^1.6.0`, добавлен `zod` `^4.6.6`, `yarn.lock` |

---

## Что в библиотеке уже нормально

- Дельта не меняет публичный API, middleware order, header names или license SPDX.
- `docs/BREAKING.md` без нового From 2.0.0→2.0.1 — consumer-breaking нет.

---

## Приоритет фиксов

Оставшаяся работа этой дельты: **нет** (open C/H/M/L пустые).

Кросс-версионный backlog: [`docs/TO-DO.md`](TO-DO.md).
