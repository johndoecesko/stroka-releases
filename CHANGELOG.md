# Changelog

All notable releases of **STROKA** are documented here.

## [0.6.21] - 2026-12-05

### Added & Changed

- **STROKA Brand & 3-Island Workspace:** Introduced the **STROKA LINES** mark, updated Windows application icons, and redesigned the desktop shell into three distinct floating islands (Sidebar, Email List, Reading Pane) with Obsidian Dark and Porcelain Light tonal separation.
- **Obsidian & Porcelain Steel Blue Design System:** Adaptive dark Obsidian (`#070A0F` / `#0D131B` / `#121923`) and soft Porcelain light (`#ECF0EE` / `#EDF1F0` / `#FFFFFF`) surfaces paired with restrained Steel Blue (`#3569B7` / `#6D9EEB`) and secondary Deep Teal (`#087F73` / `#3DDCBB`) palettes.
- **Compact 2-Row Reading Header & Calmer Sidebar:** Compressed the reading header into two predictable rows (subject + tags + close button, single action toolbar), calmed active account pills, removed legacy feedback clutter, and deduplicated unread indicators.
- **Custom Server `ModelCombobox`:** Replaced the native `<datalist>` in OpenAI-compatible server settings with a theme-aware combobox that auto-opens with all loaded models and live substring filtering.
- **STROKA AI Prompts & Russian Planner Markers:** Updated all built-in assistant, help, document-reading, and classification prompts to STROKA with Russian date/filter markers (`непрочитанные`, `срочные`, `счета`, `сегодня`, `вчера`, `на этой неделе`).
- **Support & Desktop Packaging:** Wired Boosty support links into **About STROKA**, plus official Windows x64 NSIS (`STROKA-windows-setup.exe`) and MSI (`STROKA-windows.msi`) installers compatible with existing local profiles and mail stores.
