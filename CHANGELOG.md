# Changelog

All notable releases of **STROKA** are documented here.

## [0.7.0] - 2026-12-05

### Added & Security

- **At-Rest Database Encryption (`AES-256-GCM`):** Encrypt locally cached email bodies in SQLite using a 256-bit DEK protected by your `Argon2id` main password or OS Keychain, with live in-place migration under **Settings → Privacy & Security**.
- **Built-In OpenPGP End-to-End Encryption & Signing:** Pure-Rust `Ed25519/Curve25519` keyring (`Settings → Privacy & Security`) with OS keychain private key storage, **Encrypt** / **Sign** controls in Compose & Reply, and inline **Decrypt / Verify** banner in Reading Pane.
- **Two-Way CalDAV & CardDAV Sync:** Bidirectional calendar and contacts synchronization for Nextcloud, Yandex, Mail.ru, Apple iCloud, Fastmail, and custom DAV servers.
- **Deterministic Mail Rules Engine (0 ms, no AI):** Multi-condition inbox sorting, tagging, read/star, and deletion rules with live dry-run preview and on-demand execution.
- **Saved Searches (Virtual Folders):** Pin any search query to the sidebar with live unread and total counts.
- **Empty Spam & Empty Trash everywhere:** Clear entire Spam and Trash folders across IMAP, Outlook, and Gmail accounts with safety confirmation.
- **Palettes & UI Polish:** Refined **STROKA Steel Blue** and **STROKA Deep Teal** palettes across Porcelain Light and Obsidian Dark modes, full 5-language localization (`EN`, `RU`, `DE`, `ES`, `FR`).

## [0.6.21] - 2026-12-05

### Added & Changed

- **STROKA Brand & 3-Island Workspace:** Introduced the **STROKA LINES** mark, updated Windows application icons, and redesigned the desktop shell into three distinct floating islands (Sidebar, Email List, Reading Pane) with Obsidian Dark and Porcelain Light tonal separation.
- **Obsidian & Porcelain Steel Blue Design System:** Adaptive dark Obsidian (`#070A0F` / `#0D131B` / `#121923`) and soft Porcelain light (`#ECF0EE` / `#EDF1F0` / `#FFFFFF`) surfaces paired with restrained Steel Blue (`#3569B7` / `#6D9EEB`) and secondary Deep Teal (`#087F73` / `#3DDCBB`) palettes.
- **Compact 2-Row Reading Header & Calmer Sidebar:** Compressed the reading header into two predictable rows (subject + tags + close button, single action toolbar), calmed active account pills, removed legacy feedback clutter, and deduplicated unread indicators.
- **Custom Server `ModelCombobox`:** Replaced the native `<datalist>` in OpenAI-compatible server settings with a theme-aware combobox that auto-opens with all loaded models and live substring filtering.
- **STROKA AI Prompts & Russian Planner Markers:** Updated all built-in assistant, help, document-reading, and classification prompts to STROKA with Russian date/filter markers (`непрочитанные`, `срочные`, `счета`, `сегодня`, `вчера`, `на этой неделе`).
- **Support & Desktop Packaging:** Wired Boosty support links into **About STROKA**, plus official Windows x64 NSIS (`STROKA-windows-setup.exe`) and MSI (`STROKA-windows.msi`) installers compatible with existing local profiles and mail stores.
