---
name: saucebase-announcements-development
description: Work on the Announcements module (modules/announcements) — site-wide banners, scheduling, audience targeting, cookie dismissal, and its Filament resource. Use when changing announcements, the banner, or their tests.
---

# Announcements Module

Paths are relative to `modules/announcements/` unless they say otherwise. Commands run from the application root.

Site-wide announcement banners with scheduling, audience targeting, and dismissal support.

## Key Files

| Layer | Files |
|-------|-------|
| Controller | `DismissAnnouncementController` — sets dismiss cookie, returns back |
| Model | `Announcement` (text, is_active, is_dismissable, show_on_frontend, show_on_dashboard, starts_at, ends_at, created_by) |
| Provider | `AnnouncementsServiceProvider` — extends `ModuleServiceProvider`, shares active announcement as Inertia prop via `shareInertiaData()` |
| Filament | `AnnouncementsPlugin`, `AnnouncementResource` (List, Create, Edit), `AnnouncementForm`, `AnnouncementsTable` |
| Components | `AnnouncementBanner` (`resources/js/{vue,react}/components/`) — the sticky banner from props (`text`, `dismissable`, `open`; `dismiss` event), sliding in and out as `open` changes, with stories. `AnnouncementBannerSlot` — reads the page, picks the audience, posts the dismissal, and closes the banner when the next page drops the prop; registered in the `app::page.before` slot, covered by E2E |
| Types | `resources/js/types/index.ts` — `Announcement` interface |

## Routes

```
POST /announcements/{announcement}/dismiss  → announcements.dismiss  (web)
```

No frontend pages — admin-only via Filament.

## Patterns

### Admin Permission

`manage announcements` covers the admin area: `AnnouncementResource` checks it in `canAccess()`. `access admin panel` alone only opens the panel. `Database\Seeders\DatabaseSeeder` creates it, granted to nobody; the app's roles seeder decides who gets it, and `admin` passes every check.

### Active Scope
`Announcement::active()` scope filters by: `is_active = true`, within `starts_at`/`ends_at` window (nulls mean open-ended), ordered by latest first.

### Inertia Prop Sharing
`AnnouncementsServiceProvider::shareInertiaData()` shares the active announcement as `announcement` on every Inertia response. Returns `null` if:
- No active announcement exists
- The cookie `saucebase_announcement_dismissed` matches the announcement ID

Only shares: `id`, `text`, `is_dismissable`, `show_on_frontend`, `show_on_dashboard`.

### Dismissal
`DismissAnnouncementController` answers 404 for an announcement that is not `is_dismissable` (the banner shows no button for it; sc-1134), and otherwise sets a 1-year cookie (`saucebase_announcement_dismissed`) with the announcement ID. The banner component posts to `announcements.dismiss` on click; the provider checks the cookie on subsequent requests.

Cookie name is configurable via `config('announcements.cookie_name')`.

### Audience Targeting
Two boolean flags on the model:
- `show_on_frontend` — show on public (unauthenticated) pages
- `show_on_dashboard` — show on authenticated pages

The provider shares the newest active announcement for the visitor's audience (signed in: `show_on_dashboard`, else `show_on_frontend`), so a newer one for the other audience never hides it. `AnnouncementBannerSlot` still checks the same flag before rendering.

### Creator Tracking
`CreateAnnouncement::mutateFormDataBeforeCreate()` sets `created_by = auth()->id()` automatically.

### Core Integration
No patches. The module's `resources/js/app` entry calls `registerGlobalComponent('app::page.before', AnnouncementBannerSlot)` in `setup()`, and core renders that slot.

The `announcement` TypeScript type is handled automatically via `resources/js/types/page-props.d.ts`, which augments `@inertiajs/core`'s `PageProps` — no manual core edit required.

## Configuration

```php
// config/config.php
'cookie_name' => 'saucebase_announcement_dismissed',
```

## Testing

```bash
php artisan test --testsuite=Modules --filter='^Modules\\Announcements\\Tests'  # PHPUnit
npx playwright test --project="@announcements*"                         # E2E
```

**Unit coverage** (`tests/Unit/AnnouncementTest.php`): `active()` scope — inactive, no schedule, future starts_at, past ends_at, within window, multiple active.

**Feature coverage** (`tests/Feature/AnnouncementResourceTest.php`): Filament CRUD, Inertia prop sharing, dismissed cookie suppression, dismiss route sets cookie.

**E2E coverage** (`tests/e2e/tests/announcement.spec.ts`): banner visibility on public/dashboard, dismiss persists across reload, no dismiss button when non-dismissable, schedule window.

The schedule tests write their window around the real clock. Never use `laravel.travel()` here: it moves the server clock for every Playwright worker, and a login running in another project at that moment is handed a session stamped in the travelled past, which the next real-time request treats as expired.

## Gotchas

- `text` is rich-editor HTML the banner renders with `v-html`. The model casts `text` with core's `SanitizedHtml` (`Str::sanitizeHtml()` on read, stored as written), so every read (the shared prop included) is safe markup. Keep it if the prop changes (sc-1131)
- No frontend routes or pages — this module is admin-only; the banner mounts through the `app::page.before` global component slot
- The banner is removed by the server, not by the click: it disappears when the response comes back without the `announcement` prop. Hiding it locally first raced the request that writes the cookie, so a reload straight after dismissing brought it back
- `resources/css/style.css` makes room for the banner on the app layout's own sidebar and wrapper, not on a sidebar nested in a page (a second `sidebar-wrapper`, like ai-chat's list panel): a window-high minimum and the fixed container's height stretched that panel past the page and gave its footer the whole height.
- Cookie is set for 1 year (60 × 24 × 365 minutes); users (or the app) can clear/overwrite it to re-show the same announcement, but if you want to re-show to users who dismissed it without touching cookies, publish a new announcement (new ID)
- `show_on_frontend` / `show_on_dashboard` are independent — an announcement can target one or both audiences
