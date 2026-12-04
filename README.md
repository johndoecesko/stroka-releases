<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/stroka-logo-light.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/stroka-logo-dark.svg" />
    <img alt="STROKA" src="./assets/stroka-logo-dark.svg" width="240" />
  </picture>
</p>

<h3 align="center">Local-first AI email workspace for desktop</h3>

<p align="center">
  <a href="https://github.com/johndoecesko/stroka-releases/releases/latest">
    <img alt="Download Latest Release" src="https://img.shields.io/badge/Download-Windows%20Installer-3569B7?style=for-the-badge" />
  </a>
  <a href="./CHANGELOG.md">
    <img alt="Changelog" src="https://img.shields.io/badge/Release-v0.6.21-087F73?style=for-the-badge" />
  </a>
</p>

---

**STROKA** is a high-speed desktop email workspace built for complete data privacy. Mail indexing, semantic search, thread summarization, classification, and draft generation run **locally on your hardware** — without shipping your inbox to external AI clouds.

This public repository hosts official **STROKA** desktop installers, release notes, and architectural overview.

---

## Download

- **Windows (64-bit, Vulkan GPU + CPU fallback):** Visit [Latest Releases](https://github.com/johndoecesko/stroka-releases/releases/latest) and download:
  - `STROKA-windows-setup.exe` — Recommended Windows installer (per-user install)
  - `STROKA-windows.msi` — Enterprise / MSI package

---

## Key Capabilities

- **On-Device AI (`llama.cpp`):** Hardware-agnostic Vulkan GPU offload with automatic CPU fallback, local vector embeddings (`sqlite-vec`), AI triage, and draft generation/polishing.
- **Obsidian & Porcelain Steel Blue Design System:** Calm, high-contrast workspace built for multi-hour desktop reading (Windows native `Segoe UI Variable` / `Geist` typography, zero-CLS hover triage, keyboard-first `Ctrl+K` command search).
- **Multi-Account Native Sync:** Supports Gmail (OAuth2), Microsoft 365 / Outlook, and standard IMAP/SMTP providers with unified inbox, custom folders, smart lenses, and calendar integration.
- **Multilingual UI:** Complete localization in English, Russian, German, Spanish, and French.

---

## Обзор (RU)

**STROKA** — десктопный почтовый клиент со встроенным локальным ИИ (поиск по смыслу, суммаризация переписок, помощь с черновиками, умная сортировка). Все письма и модели обрабатываются **локально на вашем ПК** (Vulkan GPU или CPU), без обязательной передачи переписки в внешние облака.

- Скачать актуальный установщик для Windows можно в разделе [**Releases**](https://github.com/johndoecesko/stroka-releases/releases/latest).

---

## Licensing & Legal Notice

- Upstream foundation components derived from **EmailOps** remain licensed under the **Apache License, Version 2.0** ([`LICENSE`](./LICENSE)), with full upstream and third-party attributions preserved in [`NOTICE`](./NOTICE) and [`THIRD_PARTY_LICENSES.md`](./THIRD_PARTY_LICENSES.md).
- The **STROKA** brand, visual identity, LINES mark, application icons, design system, and proprietary enhancements are governed by [`LICENSE-STROKA.md`](./LICENSE-STROKA.md).

---

## Support the project

If **STROKA** saves you time every day, you can support ongoing development, Windows code-signing certificates, and local AI model testing:

- **Boosty (One-time donation):** https://boosty.to/johndoe.cesko/donate
- **Boosty (Subscriptions & tiers):** https://boosty.to/johndoe.cesko
- **CloudTips / GitHub Sponsors** — coming soon

---

## Investors & Contact

STROKA's core source code and active development live in a private repository to protect intellectual property while keeping verified binary releases publicly accessible for evaluation.

For product demos, technical due diligence, or partnership inquiries, please reach out via GitHub ([@johndoecesko](https://github.com/johndoecesko)).
