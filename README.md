# Warp Clipboard

Clipboard history for Filament v5 panels. Keep the last copies, pin text you reuse, and paste into a field from a searchable list. Works on desktop and in a bottom sheet on smaller screens, with dark mode and RTL support.

[![Try the live demo](art/live-demo.png)](https://demo.warpui.com/clipboard)

## Installation

> **Warp Clipboard is a commercial plugin.** A license is required. After purchase you receive credentials for the private Composer repository.

```bash
composer config repositories.qalainau composer https://qalainau.privato.pub/composer
composer config --auth http-basic.qalainau.privato.pub "your-email" "your-license-key"
composer require qalainau/filament-warp-clipboard
php artisan filament:assets
```

No migrations are needed. Register the plugin on each panel:

```php
use Qalainau\FilamentWarpClipboard\WarpClipboardPlugin;

$panel->plugin(WarpClipboardPlugin::make());
```

Run `php artisan filament:assets` again after updating.

### AI coding assistants (Laravel Boost)

Warp Clipboard includes Laravel Boost guidelines and the `warp-clipboard-development` skill. Run `php artisan boost:update` after installing or updating the plugin so your coding assistant receives the current API and usage guidance.

## Configuration

```php
WarpClipboardPlugin::make()
    ->limit(10)
    ->expireAfter(60)
    ->persist(true)
    ->topbarButton(true)
    ->numberShortcuts()
    ->sequentialPaste()
    ->snippetVariables()
    ->sharedSnippets(fn ($user, $tenant) => [/* ... */]);
```

- `limit(int $limit)`: how many recent copies to retain. `0` retains only kept text.
- `expireAfter(?int $minutes)`: remove recent copies from the list and browser storage once the specified number of minutes has passed since copying. Kept text is unaffected. With `null` (the default), only the item limit applies.
- `persist(bool $persist = true)`: retain kept text across browser sessions. Set `false` to keep it only in the current tab.
- `topbarButton(bool $condition = true)`: show the clipboard icon in the panel topbar.
- `numberShortcuts(bool $condition = true)`: number the first nine recent copies (1–9) and kept items (Alt+1–9) in the picker and manager, and pick them with those keys. Disabled by default. See [Usage](#usage).
- `sequentialPaste(bool $condition = true, bool $newestFirst = false)`: paste recent copies into several fields in order, oldest first. Use `->sequentialPaste(newestFirst: true)` for newest first. Disabled by default. See [Usage](#usage).
- `snippetVariables(bool|array $variables = true)`: fill in `{date}`, `{user}`, `{cursor}` and other placeholders in kept text when it is pasted. Disabled by default. See [Snippet variables](#snippet-variables).
- `sharedSnippets(array|Closure|null $snippets)`: show read-only text that your application provides to everyone in the panel. Disabled by default. See [Team snippets](#team-snippets).

All of these are opt-in: without them the plugin behaves exactly as before.

The plugin ID is `warp-clipboard`. It activates only on authenticated panel pages.

## Team snippets

Use `sharedSnippets()` to show application-managed reply templates to everyone in a team. Editing stays in your application's own screens; the plugin needs no database tables or migrations.

```php
WarpClipboardPlugin::make()
    ->sharedSnippets(fn ($user, $tenant) => ReplyTemplate::query()
        ->whereBelongsTo($tenant)
        ->get(['name', 'value'])
        ->toArray());
```

Pass an array, or a closure returning an iterable (including a Collection). Each item is a string or `['value' => 'Reply text', 'name' => 'Optional name']`; `name` may be omitted or null. Numeric and associative list keys are accepted. `null` disables the feature, which is disabled by default.

Invalid items, non-string values, whitespace-only values, values longer than 5,000 characters, and names other than strings or null are silently discarded. Names are trimmed, blank names become null, and names are truncated to 200 characters. Duplicate values keep their first valid item. At most 100 snippets are shown.

Team snippets appear between kept text and recent copies in both lists. They are read-only: users can paste or copy them, but cannot keep, edit or remove them there. They survive “Remove all”, are never written to browser storage, and do not count toward `limit()`. Pasting or copying them does not add them to recent copies. With `snippetVariables()` enabled, their placeholders expand just like kept text. With `numberShortcuts()` enabled, Alt+1–9 (Option+1–9 on Mac) continues from kept items into team snippets, up to nine combined.

The closure receives the current `user`, `tenant` and `panel` each time an authenticated marker is rendered. **Your application must filter by tenant and permissions.** Keep queries lightweight and cache them when needed. The snippets are included in the page HTML, so never include secrets.

## Snippet variables

Enable placeholders in kept text to reuse a greeting such as `Hello {user} from {company}. {cursor}`:

```php
WarpClipboardPlugin::make()
    ->snippetVariables(['company' => fn ($tenant) => $tenant?->name]);
```

Use `->snippetVariables()` for built-in variables only, or `->snippetVariables(false)` to disable them (the default). Without this option, braces remain literal. Kept text and team snippets expand when pasted or copied again; recent copies, list previews and search keep the original text.

| Variable | Value |
| --- | --- |
| `{date}` | Current date, medium format |
| `{time}` | Current time, short format |
| `{now}` | Current date and time |
| `{user}` | Filament's current user name |
| `{tenant}` | Filament's tenant name, or an empty string without a tenant |
| `{clipboard}` | Text read from the device clipboard; permission may be requested. If reading fails, the latest recent copy is used, or an empty string if there is none. |
| `{cursor}` | Caret position after pasting. All occurrences are removed; the first sets the position. Copy again only removes them. |

Dates use the panel timezone and current language. Application values are strings or closures called with `user`, `tenant` and `panel`; null becomes an empty string and values are limited to 5,000 characters. Names must match `[a-z][a-z0-9_]*`. You may override `user` and `tenant`, but the other built-in names are reserved. Unknown variables, uppercase names and markers containing spaces stay literal. Values are expanded once, so braces inside a value stay literal.

Server-provided values are snapshots from when the page opens. Expansion happens on the device, and expanded text is not sent to the server or added to recent history. The original kept text remains saved.

## Usage

Copy text normally, including Filament copyable values. In an editable text field, press **Ctrl+Shift+V** (Mac: **⌘⇧V**) to open the picker at the caret. Search by name or text, then click an entry or press Enter to replace the selected range and notify Livewire of the change. Right-click opens the picker when history has entries; Shift + right-click opens the browser menu.

Use the clipboard icon in the topbar to open the manager. Each entry offers **Copy again**, **Keep / Stop keeping**, **Edit** (kept text only), and **Remove**. **Remove all** clears recent copies; when kept text exists the action becomes **Remove all except kept items**.

Choose **＋ Add text** to create kept text with an optional name. The editor accepts nonblank text up to 5,000 characters. Kept entries appear above recent copies. Arrow keys, Home, End and Escape work throughout the lists; Escape clears a search first, then closes and restores focus.

With `numberShortcuts()` enabled and the search field empty, press **1–9** for a recent copy or **Alt+1–9** (Mac: **⌥1–9**) for a kept item. The picker pastes the item; the manager copies it again. Both close afterward. To search for text starting with a digit, type another character first.

With `->sequentialPaste()` enabled and at least two recent copies, choose **Paste in order** in the picker with an empty search. The first value replaces the current selection. Move to the next field and press **Ctrl+Shift+V** (Mac: **⌘⇧V**) to paste the next value without opening the picker. A small bottom bar shows progress and a preview of the next value. Choose **Stop** to cancel; navigating away also stops the sequence. The bar disappears after the last value. Kept items are excluded. The order is a snapshot taken when you choose the action, so later copies do not change it. Pasting in order does not change history order. With `newestFirst: true`, the sequence starts with the newest recent copy.

## Fields excluded from history

Passwords are excluded, including Filament revealable password fields after revealing them. Fields with `autocomplete="one-time-code"`, `new-password`, or `current-password` are excluded. Opt out an entire region or a field with:

```html
<div data-warp-no-clipboard>
    <input type="text">
</div>
```

Blank copies and text longer than 5,000 characters are ignored. The picker does not open in excluded, disabled or read-only fields.

## Browser storage

Recent copies use `sessionStorage`. Kept text uses `localStorage`, or `sessionStorage` with `persist(false)`. Storage keys separate panel, user and tenant. Signing out does not erase kept text; the same user can use it again when signing back in. Clipboard history is stored in the browser and is never sent to the server.

With `expireAfter()` enabled, expired recent copies are removed from the list and `sessionStorage` when history is next read; kept text is unaffected.

## Warp Context Menu

Both plugins work independently. When installed together, Warp Context Menu adds a Clipboard submenu using Warp Clipboard's history and editor. To hide that submenu for a table:

```php
$table->contextMenuClipboard(false);
```

Warp Clipboard handles right-clicks in editable text fields before the Context Menu handler.

## Content Security Policy (CSP nonce)

If your app sends a Content Security Policy without `'unsafe-inline'` in `script-src` and gives each response a nonce with Laravel's `Vite::useCspNonce()` (in a middleware, before the page is rendered), the plugin's inline scripts carry that nonce, so nothing is blocked. This is the small script that registers the plugin's Alpine components early on every panel page. Livewire and Filament add the same nonce to their own scripts. Without a nonce, the plugin outputs exactly the same HTML as before.

```php
use Illuminate\Support\Facades\Vite;

// In a middleware, before $next($request):
Vite::useCspNonce();

$response = $next($request);
$response->headers->set(
    'Content-Security-Policy',
    "script-src 'self' 'nonce-".Vite::cspNonce()."' 'unsafe-eval'",
);
```

Keep `'unsafe-eval'`: the Alpine.js bundled with Livewire evaluates `x-data` and `x-on` expressions with `new Function`.

## Translations

Includes English, Japanese, German, French, Spanish, Italian, Brazilian Portuguese, Korean, Simplified Chinese and Traditional Chinese. Text uses `warp-clipboard::clipboard` and the current application locale.

```bash
php artisan vendor:publish --tag=filament-warp-clipboard-translations
```

Override strings in `lang/vendor/warp-clipboard/<locale>/clipboard.php`.

## Troubleshooting

### `php artisan warp:doctor`

If something does not work after installing or updating, run:

```bash
php artisan warp:doctor
```

It checks every Warp plugin in your app at once and changes nothing: the installed versions and whether Filament and Livewire meet each plugin's minimum, whether `php artisan filament:assets` was run after the last update, whether all Warp migrations have run, saved rows that a tenant panel cannot see, and the queue (the `sync` driver, failed Warp jobs). It exits with code 1 when it finds an error, so you can also run it after a deploy. Add `--json` for a machine-readable report. If the Warp tables live on a database connection other than the default one, add `--database=<connection>` to check the migrations and tenant rows there. `php artisan about` also shows a short "Warp" section (versions and assets).

When you contact support, please paste the output.

## License and support

Proprietary. See [LICENSE.md](LICENSE.md). [Get support](https://warpui.com/support?plugin=clipboard).
