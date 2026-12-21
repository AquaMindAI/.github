---
title: "Entity: Organization Profile & Technical Inventory — AquaMindAI/.github"
repo: "AquaMindAI/.github"
organization: "AquaMindAI"
type: entity
languages: [en, az]
tags: [llm-wiki, entity, profile, iot, aquamindai]
created: 2026-12-20
updated: 2026-12-20
---

# Entity: Organization Profile (`AquaMindAI/.github`)

> Navigation / Naviqasiya: [Index](../index.md) · [Overview](../overview.md) · [Community & Governance](../concepts/community-and-governance.md) · [Ecosystem Map](../syntheses/org-ecosystem-map.md) · [Raw Sources](../raw/README.md) · [Profile README](../../profile/README.md)

---

## 🇬🇧 English

### Profile Structure (`profile/README.md`)
[profile/README.md](../../profile/README.md) (74 lines) presents the public landing profile of **AquaMind AI** using HTML header blocks, shields.io status badges, a private-data blockquote, a repository comparison table, and technical sections:
1. **Header & Badges:**
   - Remote logo loaded from `https://raw.githubusercontent.com/AquaMindAI/AquaMindAI.github.io/main/AquaMind-AI.png` (`width="220"`).
   - Bilingual subtitle: Azerbaijani tagline + English subtitle (*Real-Time IoT & Artificial Intelligence Platform for Smart Aquaculture & Aquaponics*).
   - Four `shields.io` badges: Live Website (`aquamindai.github.io`), Research Data (`Private`), Access Email (`suleyman.hacizade1@gmail.com`), Location (`Bakı, Azərbaycan`).
2. **Private Data & Access Blockquote:** Explains that experimental telemetry datasets, ML models, microcontroller firmware, and full source code (`AquaMindAI` monorepo) are `Private`; lists `suleyman.hacizade1@gmail.com` and `suleyman.hacizade.232bioing@wcu.edu.az` for academic, peer-review, or partnership access requests.
3. **About (`Haqqında`):** Describes RAS and aquaponics real-time physicochemical monitoring, early anomaly detection, and temperature/oxygen risk forecasting.
4. **Organization Repositories Table:** Catalogs `AquaMindAI.github.io` (Public) and `AquaMindAI` (Private).
5. **Technical Components:**
   - **IoT Sensor Network:** `DS18B20` (±0.5°C water temperature), `HC-SR04` (ultrasonic water level & leak monitoring), `DHT11`/`DHT22` (ambient air temperature & humidity), `DO` and `pH` indicators, `Arduino Uno (ATmega328P)` and `ESP32` (UART and REST telemetry).
   - **AI & Analytics Engine:** `Random Forest Regressor` (1h, 3h, 6h water temperature forecasting with diurnal cycles and lag features), `Isolation Forest` (unsupervised anomaly/fault detection), `Dynamic Health Index` (`0–100`).
   - **Supported Biological Tank Profiles:**
     - *Acipenser gueldenstaedtii* (Kür Nərəsi / Russian Sturgeon): optimal 20–26°C, high oxygen demand
     - *Oreochromis niloticus* (Nil Tilapiyası / Nile Tilapia): optimal 25–30°C, fast metabolism
     - *Oncorhynchus mykiss* (Göyqurşağı Foreli / Rainbow Trout): optimal 14–18°C, cold water
6. **Contact & Access Section:** Links live site, GitHub organization, author profile (`SuleimanHajizadeh`, Western Caspian University), both email addresses, and Baku, Azerbaijan.

### Templates & Workflows
No `ISSUE_TEMPLATE/`, `PULL_REQUEST_TEMPLATE.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, or `.github/workflows/` exist in `AquaMindAI/.github`.

---

## 🇦🇿 Azərbaycan dili

### Profil Strukturu (`profile/README.md`)
[profile/README.md](../../profile/README.md) (74 sətir) **AquaMind AI** təşkilatının ictimai giriş profilini HTML başlıq bloku, `shields.io` nişanları, məxfi data bildiriş bloku, repozitoriya cədvəli və texniki bölmələrlə təqdim edir:
1. **Başlıq və Nişanlar:**
   - Loqo `https://raw.githubusercontent.com/AquaMindAI/AquaMindAI.github.io/main/AquaMind-AI.png` ünvanından yüklənir (`width="220"`).
   - İkidilli alt başlıq: Azərbaycan dilində təsvir + İngiliscə alt başlıq (*Real-Time IoT & Artificial Intelligence Platform for Smart Aquaculture & Aquaponics*).
   - Dörd `shields.io` nişanı: Canlı Veb Sayt (`aquamindai.github.io`), Tədqiqat Dataları (`Private`), Giriş Müraciəti (`suleyman.hacizade1@gmail.com`), Məkan (`Bakı, Azərbaycan`).
2. **Məlumatların Məxfiliyi və Giriş İcazəsi Bloku:** Eksperimental telemetriya bazasının, maşın öyrənməsi modellərinin, mikrokontroller proqram təminatının və tam mənbə kodunun (`AquaMindAI` monorepo) məxfi (`Private`) olduğunu bildirir; akademik tədqiqat, rəy və ya tərəfdaşlıq üçün `suleyman.hacizade1@gmail.com` və `suleyman.hacizade.232bioing@wcu.edu.az` ünvanlarını təqdim edir.
3. **Haqqında:** RAS və akvaponika komplekslərində fiziki-kimyəvi parametrlərin real vaxt təhlilini, erkən anomaliya aşkarlanmasını və temperatur/oksigen risklərinin proqnozlaşdırılmasını izah edir.
4. **Təşkilatın Repozitoriyaları Cədvəli:** `AquaMindAI.github.io` (Public) və `AquaMindAI` (Private) repozitoriyalarını sadalayır.
5. **Texnoloji Komponentlər:**
   - **IoT Sensor Şəbəkəsi:** `DS18B20` (±0.5°C su temperaturu), `HC-SR04` (ultrasəs su səviyyəsi və sızma monitorinqi), `DHT11`/`DHT22` (hava temperaturu və nisbi rütubət), `DO` və `pH` indikatorları, `Arduino Uno (ATmega328P)` və `ESP32` (UART və REST telemetriya).
   - **Süni İntellekt və Analitika Mühərriki:** `Random Forest Regressor` (sutkalıq dövriyyə və gecikmə xüsusiyyətləri ilə 1, 3 və 6 saatlıq proqnoz), `Isolation Forest` (nəzarətsiz anomaliya və qəza aşkarlanması), `Dinamik Sağlamlıq İndeksi` (`0–100`).
   - **Bioloji Hovuz Profilləri:**
     - Kür Nərəsi (*Acipenser gueldenstaedtii*): optimal 20–26°C, yüksək oksigen tələbatı
     - Nil Tilapiyası (*Oreochromis niloticus*): optimal 25–30°C, sürətli metabolizm
     - Göyqurşağı Foreli (*Oncorhynchus mykiss*): optimal 14–18°C, soyuq su mühiti
6. **Əlaqə və Giriş Müraciəti:** Canlı sayt, GitHub təşkilatı, müəllif (`SuleimanHajizadeh`, Qərbi Kaspi Universiteti), e-poçtlar və Bakı, Azərbaycan məlumatlarını verir.

### Şablonlar və İş Axınları
`AquaMindAI/.github` daxilində `ISSUE_TEMPLATE/`, `PULL_REQUEST_TEMPLATE.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md` və `.github/workflows/` mövcud deyil.
