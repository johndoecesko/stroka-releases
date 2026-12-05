<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/stroka-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/stroka-logo-light.svg" />
    <img alt="STROKA" src="./assets/stroka-logo-light.svg" width="240" />
  </picture>
</p>

<h3 align="center">Local-first, encrypted desktop email workspace with 0-ms rules, OpenPGP & on-device AI</h3>

<p align="center">
  <a href="https://github.com/johndoecesko/stroka-releases/releases/latest">
    <img alt="Download Latest Release" src="https://img.shields.io/badge/Download-Windows%20Installer-3569B7?style=for-the-badge" />
  </a>
  <a href="./CHANGELOG.md">
    <img alt="Release v0.7.0" src="https://img.shields.io/badge/Release-v0.7.0-087F73?style=for-the-badge" />
  </a>
  <img alt="Local AI" src="https://img.shields.io/badge/AI-llama.cpp%20%C2%B7%20Vulkan%20%2F%20CPU-1E293B?style=for-the-badge" />
  <img alt="Encryption" src="https://img.shields.io/badge/Security-AES--256--GCM%20%2B%20OpenPGP-0F766E?style=for-the-badge" />
</p>

---

**STROKA** is a fast, privacy-first desktop email workspace engineered as the modern successor to classic native clients like Thunderbird, The Bat!, and Outlook. It connects **directly** to your mail, calendar, and contacts servers — with **zero cloud relays**, **zero telemetry**, **AES-256-GCM local database encryption**, built-in **OpenPGP**, **0-ms deterministic rules**, and optional **on-device AI** running on your own hardware.

This public repository hosts official **STROKA** desktop installers, verified changelog notes, and product documentation.

---

## Download (v0.7.0)

- **Windows (64-bit, Vulkan GPU + automatic CPU fallback):** Visit [**Latest Releases**](https://github.com/johndoecesko/stroka-releases/releases/latest) and download:
  - `STROKA-windows-setup.exe` — Recommended Windows NSIS installer (per-user install, supports in-place upgrades)
  - `STROKA-windows.msi` — Enterprise / MSI installer package

---

## Key Strengths of STROKA

### 1. Security & True Local Privacy
- **Direct Protocol Connections (No Cloud Proxy):** Communicates directly with Gmail (OAuth2), Microsoft 365 / Outlook (Graph API), IMAP/SMTP (iCloud, Yandex, Mail.ru, Fastmail, Proton Bridge, custom servers), and CalDAV/CardDAV — your credentials and messages never touch third-party intermediary servers.
- **At-Rest Database Encryption (`AES-256-GCM`):** Encrypts locally cached message bodies in SQLite under a 256-bit Data Encryption Key wrapped with your `Argon2id` main password (held strictly in RAM while unlocked) or OS Keychain, with live in-place migration and full FTS5 + `sqlite-vec` compatibility.
- **Built-In OpenPGP End-to-End Encryption & Signing:** Pure-Rust Ed25519/Curve25519 keyring (`Settings → Privacy & Security`) with no external GnuPG dependency — generate keypairs, import/export public & private keys (secrets stored exclusively in the OS keychain), **Encrypt** / **Sign** directly in Compose & Reply, and **Decrypt / Verify** incoming PGP blocks inline.
- **App Lock, Tracking Protection & Spoofing Guards:** Argon2id password lock with brute-force backoff, remote image & tracker blocking with per-sender allowlists, and heuristic phishing / lookalike / DMARC / SPF alerts.

### 2. Speed, Organization & Open Standards
- **Deterministic Mail Rules Engine (`0 ms`, zero AI latency):** Multi-condition rules (`From`, `Domain`, `To`, `Subject`, `Body`, `Has attachment`, `List-Unsubscribe`, regex/wildcards) in **Settings → Mail Rules** for instant folder moves, tagging, read/star states, or deletion — with dry-run preview, priority ordering, and on-demand execution.
- **Instant Local Search & Saved Searches (Virtual Folders):** Full-text SQLite FTS5 indexing across huge archives plus semantic vector search (`sqlite-vec`), combined with **Saved Searches** pinned in the sidebar with live unread and total counters.
- **Two-Way CalDAV & CardDAV Sync:** Native calendar events & address book synchronization with **Nextcloud, Yandex, Mail.ru, Apple iCloud, Fastmail**, and self-hosted DAV servers — zero vendor lock-in.
- **Pro Workflow Tools:** Unified Inbox, multi-account signatures & profiles, **Undo Send**, **Scheduled Send**, conversation **Snooze**, **Empty Spam & Empty Trash** across IMAP/Outlook/Gmail, attachment intake rules, and keyboard-first navigation (`Ctrl+K`, `?`).

### 3. On-Device AI & Calm Desktop Craft
- **Private Local AI (`llama.cpp` Vulkan GPU / CPU + Ollama + BYO API):** Thread Q&A with cited email sources, smart classification, draft generation & **Polish** rewriting, schema-typed **AI Lenses**, and 5-language translation — completely opt-in and local by default.
- **Porcelain Light & Obsidian Dark Design System:** Built on Tauri 2 + Rust (zero Chromium/Electron bloat, zero ads, zero forced subscriptions) with **Steel Blue** and **Deep Teal** palettes and complete **EN / RU / DE / ES / FR** localization.

---

## How STROKA Compares

| Capability | **STROKA** | Classic Desktop (Thunderbird / The Bat!) | Cloud-Backed Clients (New Outlook / Spark) |
|---|---|---|---|
| Direct local storage (no cloud proxy) | **Yes (SQLite + WAL)** | Yes | No (routes creds/mail via cloud) |
| Local DB Encryption + App Lock | **AES-256-GCM + Argon2id** | Partial / Paid add-on | Disk-only |
| Built-in OpenPGP Encrypt & Sign | **Pure Rust, out-of-the-box** | Built-in / External GPG | Limited or none |
| 0-ms Rules & Virtual Folders | **Multi-condition + Saved Searches** | Filters / Virtual folders | Cloud rules / Subscription |
| CalDAV & CardDAV Two-Way Sync | **Built-in (Nextcloud, Yandex, iCloud…)** | Built-in / Extensions | Partial |
| On-Device Local AI (`llama.cpp` / Ollama) | **Built-in (Vulkan GPU / CPU)** | No | Cloud subscription only |
| Ads / Tracking / Forced Subscription | **None** | None | Ads or paid tier |

---

## Обзор STROKA (RU)

**STROKA v0.7.0** — быстрый нативный почтовый клиент и рабочее пространство для Windows, созданный на Rust + Tauri 2 с полным фокусом на приватность, скорость и автономную работу:

- **Никаких облачных прокси:** прямое подключение к Gmail (OAuth2), Microsoft 365 / Outlook, любым IMAP/SMTP-ящикам и CalDAV/CardDAV-серверам (**Nextcloud, Яндекс, Mail.ru, iCloud, Fastmail**). Локальная база SQLite (FTS5 + `sqlite-vec`) полностью на вашем ПК.
- **Шифрование локальной базы (AES-256-GCM) + App Lock:** в *Настройках → Приватность и безопасность* шифруются тела писем с защитой ключа главным паролем (`Argon2id`) или системным хранилищем ОС, с живой миграцией базы в один клик.
- **Встроенный OpenPGP (сквозное шифрование и подпись):** генерация ключей `Ed25519/Curve25519`, импорт/экспорт ключей (приватные ключи только в OS Keychain), кнопки **PGP Шифровать / Подпись** при написании и ответе, баннер **Расшифровать / Проверить** при чтении — без установки GnuPG.
- **Движок правил за 0 мс (без ИИ):** гибкие многоусловные правила сортировки, тегов, статусов и очистки с предпросмотром на реальных письмах.
- **Виртуальные папки (Сохранённые поиски):** закрепляйте любые сложные поисковые запросы в сайдбаре с живыми счётчиками непрочитанных писем.
- **Очистка всей папки «Спам» и «Корзина»** в один клик для IMAP, Outlook и Gmail, а также отложенная отправка, отмена отправки (Undo Send), Snooze и быстрая навигация (`Ctrl+K`, `?`).
- **Локальный ИИ на базе `llama.cpp` (Vulkan GPU / CPU) или Ollama:** поиск по смыслу, ответы с цитатами из переписок, классификация, генерация и полировка черновиков — **локально и без платных подписок**.
- **Полная локализация на 5 языков** (`RU`, `EN`, `DE`, `ES`, `FR`) и светлая/тёмная темы **Porcelain / Obsidian** с палитрами **Steel Blue** и **Deep Teal**.

Скачать установщик для Windows: [**Latest Releases (`STROKA-windows-setup.exe` / `.msi`)**](https://github.com/johndoecesko/stroka-releases/releases/latest).

---

## Roadmap (v0.8)

- **Windows Authenticode Code-Signing & SmartScreen Reputation:** Zero-warning signed installers & seamless auto-updates.
- **S/MIME & OpenPGP WKD Auto-Discovery:** Automatic recipient certificate/key lookup and encrypted attachment handling.
- **Sieve Server-Side Filter Sync:** Push STROKA rules directly to supporting IMAP/Dovecot servers.
- **Advanced Template Macros & Multi-Profile Reply Rules:** Dynamic variables (`{{date}}`, `{{sender}}`, snippets) for heavy business correspondence.

---

## Licensing & Legal Notice

- Upstream foundation components derived from **EmailOps** remain licensed under the **Apache License, Version 2.0** ([`LICENSE`](./LICENSE)), with full upstream and third-party attributions preserved in [`NOTICE`](./NOTICE) and [`THIRD_PARTY_LICENSES.md`](./THIRD_PARTY_LICENSES.md).
- The **STROKA** brand, visual identity, LINES mark, application icons, design system, and proprietary enhancements are governed by [`LICENSE-STROKA.md`](./LICENSE-STROKA.md).

---

## Support & Contact

If **STROKA** saves you time every day, you can support ongoing development, Windows code-signing certificates, and local AI model testing:

- **Boosty (One-time donation):** https://boosty.to/johndoe.cesko/donate
- **Boosty (Subscriptions & tiers):** https://boosty.to/johndoe.cesko
- **GitHub:** [@johndoecesko](https://github.com/johndoecesko)

STROKA's core source code is developed in a private repository while verified desktop releases and changelogs are published here.
