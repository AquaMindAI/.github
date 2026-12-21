---
title: "LLM Wiki Schema & Agent Instructions — AquaMindAI/.github"
repo: "AquaMindAI/.github"
organization: "AquaMindAI"
type: schema
languages: [en, az]
tags: [llm-wiki, schema, agents, aquamindai, github-profile]
created: 2026-12-20
updated: 2026-12-20
---

# `AGENTS.md` — `AquaMindAI/.github` LLM Wiki Schema

> Navigation / Naviqasiya: [Wiki Index](wiki/index.md) · [Overview](wiki/overview.md) · [Raw Sources](wiki/raw/README.md) · [Activity Log](wiki/log.md) · [Claude Schema](CLAUDE.md)

---

## 🇬🇧 English

### Purpose
This schema defines Layer 3 of the Karpathy-style LLM Wiki for `AquaMindAI/.github`, governing how agents maintain the compiled bilingual knowledge base in [wiki/](wiki/index.md) without modifying Layer 1 raw files.

### 3-Layer Architecture
1. **Layer 1 — Raw Sources (Immutable):** Existing repository files must remain untouched. Cataloged in [wiki/raw/README.md](wiki/raw/README.md):
   - [profile/README.md](profile/README.md)
2. **Layer 2 — The Wiki (Compiled Knowledge):** Bilingual (EN + AZ) Obsidian-compatible pages under `wiki/`:
   - [wiki/index.md](wiki/index.md) (`type: index`) — Master catalog and graph hub
   - [wiki/overview.md](wiki/overview.md) (`type: overview`) — Organization overview, mission, and technical components
   - [wiki/entities/organization-profile.md](wiki/entities/organization-profile.md) (`type: entity`) — Inventory of `profile/README.md` sections, IoT sensors, ML models, and fish species profiles
   - [wiki/concepts/community-and-governance.md](wiki/concepts/community-and-governance.md) (`type: concept`) — GitHub `.github` special repo mechanics and private research data governance
   - [wiki/syntheses/org-ecosystem-map.md](wiki/syntheses/org-ecosystem-map.md) (`type: synthesis`) — Cross-repository ecosystem synthesis for `AquaMindAI`
   - [wiki/raw/README.md](wiki/raw/README.md) (`type: raw-index`) — Immutable Layer 1 source inventory
   - [wiki/log.md](wiki/log.md) (`type: log`) — Chronological wiki activity log
3. **Layer 3 — The Schema:** `AGENTS.md` (this file) and [CLAUDE.md](CLAUDE.md).

### Operating Rules
- **100% Grounded:** Cite only facts directly present in [profile/README.md](profile/README.md) and verified directory listings. Explicitly note that root `README.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, `ISSUE_TEMPLATE/`, `PULL_REQUEST_TEMPLATE.md`, and `.github/workflows/` do not exist in this repository.
- **Bilingual Parity:** Every `.md` file must provide complete English (`🇬🇧 English`) and Azerbaijani (`🇦🇿 Azərbaycan dili`) sections.
- **Obsidian Graph Integrity:** Maintain YAML frontmatter, use relative Markdown links, and ensure zero broken links and zero orphan pages.
- **No Raw Edits or Git Writes:** Never alter [profile/README.md](profile/README.md), and do not run `git commit` or `git push`.

---

## 🇦🇿 Azərbaycan dili

### Məqsəd
Bu sxem `AquaMindAI/.github` repozitoriyası üçün Karpathy üslublu LLM Vikisinin 3-cü Qatını müəyyən edir və agentlərin Qat 1 xam fayllarına toxunmadan [wiki/](wiki/index.md) daxilindəki ikidilli bilik bazasını necə yeniləyəcəyini tənzimləyir.

### 3-Qatlı Arxitektura
1. **Qat 1 — Xam Mənbələr (Dəyişməz):** Mövcud repozitoriya faylları toxunulmaz qalmalıdır. Kataloq: [wiki/raw/README.md](wiki/raw/README.md):
   - [profile/README.md](profile/README.md)
2. **Qat 2 — Viki (Tərtib Edilmiş Bilik):** `wiki/` qovluğunda ikidilli (EN + AZ) Obsidian uyğun səhifələr:
   - [wiki/index.md](wiki/index.md) (`type: index`) — Əsas kataloq və qraf mərkəzi
   - [wiki/overview.md](wiki/overview.md) (`type: overview`) — Təşkilat icmalı, missiya və texniki komponentlər
   - [wiki/entities/organization-profile.md](wiki/entities/organization-profile.md) (`type: entity`) — `profile/README.md` bölmələrinin, IoT sensorlarının, ML modellərinin və balıq növü profillərinin inventarı
   - [wiki/concepts/community-and-governance.md](wiki/concepts/community-and-governance.md) (`type: concept`) — GitHub `.github` xüsusi repozitoriya mexanikası və məxfi tədqiqat datası idarəçiliyi
   - [wiki/syntheses/org-ecosystem-map.md](wiki/syntheses/org-ecosystem-map.md) (`type: synthesis`) — `AquaMindAI` üçün repozitoriyalararası ekosistem sintezi
   - [wiki/raw/README.md](wiki/raw/README.md) (`type: raw-index`) — Dəyişməz Qat 1 mənbə inventarı
   - [wiki/log.md](wiki/log.md) (`type: log`) — Xronoloji viki fəaliyyət jurnalı
3. **Qat 3 — Sxem:** `AGENTS.md` (bu fayl) və [CLAUDE.md](CLAUDE.md).

### İş Qaydaları
- **100% Əsaslandırılmış:** Yalnız [profile/README.md](profile/README.md) faylında və yoxlanılmış qovluq siyahısında mövcud olan faktlara istinad edin. Kök `README.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, `ISSUE_TEMPLATE/`, `PULL_REQUEST_TEMPLATE.md` və `.github/workflows/` fayllarının bu repozitoriyada olmadığını açıq qeyd edin.
- **İkidilli Bərabərlik:** Hər `.md` faylı tam İngilis (`🇬🇧 English`) və Azərbaycan (`🇦🇿 Azərbaycan dili`) bölmələrini ehtiva etməlidir.
- **Obsidian Qraf Bütövlüyü:** YAML frontmatter sahələrini qoruyun, nisbi Markdown keçidlərindən istifadə edin və qırıq keçidlərin və yetim səhifələrin olmamasını təmin edin.
- **Xam Redaktə və Git Əmri Qadağası:** [profile/README.md](profile/README.md) faylını dəyişməyin və `git commit` və ya `git push` icra etməyin.
