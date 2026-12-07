# Changelog

All notable changes to `qalainau/filament-warp-clipboard` are documented here.

## [Unreleased]

## [1.3.0] - 2026-12-07

### Added

- `php artisan warp:doctor --database=<connection>` checks the migrations and the rows without a tenant on that database connection instead of the default one, for apps that keep the Warp tables on another connection.

### Fixed

- `php artisan warp:doctor` no longer repeats a table's "rows without a tenant" line once for every database on the same MySQL or PostgreSQL server that has a table with the same name (Laravel 12 and later). It now counts only the database the app uses, so the numbers are right too.

## [1.2.0] - 2026-12-05

### Added

- Optional `sharedSnippets()` setting for read-only, application-managed team snippets in the paste picker and manager, with search, snippet variables and number shortcuts; disabled by default.
- Optional `snippetVariables()` setting to expand built-in and application placeholders in kept text when pasting or copying again, with a configurable caret position; disabled by default.
- Optional `sequentialPaste()` setting to paste a snapshot of recent copies across fields in oldest or newest order, with a progress bar and Stop button; disabled by default.
- Optional `numberShortcuts()` setting to paste or copy the first nine recent and kept items with number keys while search is empty; disabled by default.
- Optional `expireAfter(?int $minutes)` setting to remove expired recent copies from the list and browser storage while preserving kept text; disabled by default.
- `php artisan warp:doctor` checks the installed Warp plugins in one go without changing anything: versions, the Filament and Livewire minimums, assets that were not published with `php artisan filament:assets`, migrations that have not run, saved rows without a tenant, and the queue. `php artisan about` shows a short "Warp" section. With several Warp plugins installed there is still one command and one section.
- Focus rings and selected states stay visible with Windows high contrast (forced colors) and the increase contrast setting: they are drawn with lines instead of colors and shadows only. Nothing changes for other users.

## [1.1.0] - 2026-12-01

### Added

- CSP nonce support: when the app gives responses a nonce with `Vite::useCspNonce()` (a Content Security Policy without `'unsafe-inline'`), the plugin adds it to the small inline script it adds to panel pages (early Alpine components). Without a nonce the HTML is unchanged.

## [1.0.0] - 2026-11-21

### Added

- `WarpClipboardPlugin` remembers copies made in a Filament panel: Ctrl+C / ⌘C, the browser's Copy command, Filament `copyable()` and any `navigator.clipboard.writeText()` call.
- The last 10 distinct copies (`limit()`), with where each was copied (row and column, entry or field label, or page heading) and how long ago.
- Keep items you reuse, and add your own named text; kept items survive closing the browser unless `persist(false)`.
- A paste picker in text fields: Ctrl+Shift+V / ⌘⇧V at the caret, or right-click when the history is not empty. Shift + right-click keeps the browser menu. Pasting updates Livewire and Alpine bindings.
- A clipboard button in the top bar (`topbarButton(false)` hides it) to copy again, keep, edit, remove and add text.
- Password, one-time-code, new-password and current-password fields, and anything inside `data-warp-no-clipboard`, are never remembered.
- History is stored only in the browser, separately per panel, user and tenant.
- Search, keyboard navigation, a bottom sheet on phones, light and dark mode, RTL and ten languages.
- Works on its own; with Warp Context Menu installed, its menus gain a Clipboard submenu (`window.WarpClipboard`).
