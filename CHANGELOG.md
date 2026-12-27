## [1.3.0] - 2026-12-28
### Changed
- Removed all default demo/seed data completely (`lifehub_state_v3` clean start across Inbox, Tasks, Poetry, Journal, Finance, and Daily Scratchpad); renamed reset action to Clear all local data.
- Upgraded header Google Sign-in button with multi-color Google G icon and visible mobile label synced with Firebase Auth.
- Smoothed transitions across tab switches, swipe spring-back physics, and button/card micro-interactions.
- Switched service worker (`public/sw.js`) to network-first caching (`lifehub-v1.3`) so updates appear immediately.

## [1.3.0] - 2026-12-28
### Changed
- Removed all default demo/seed data completely (`lifehub_state_v3` clean start across Inbox, Tasks, Poetry, Journal, Finance, and Daily Scratchpad); renamed reset action to Clear all local data.
- Upgraded header Google Sign-in button with multi-color Google G icon and visible mobile label synced with Firebase Auth.
- Smoothed transitions across tab switches, swipe spring-back physics, and button/card micro-interactions.
- Switched service worker (`public/sw.js`) to network-first caching (`lifehub-v1.3`) so updates appear immediately.

## [1.2.0] - 2026-12-28
### Added
- Visible Google Account sign-in / profile avatar button in the sticky top header (desktop & mobile) synced live with Firebase Auth.
- Horizontal swipe gestures on mobile to switch between all 6 main tabs with subtle haptic feedback.
- Swipe-to-act on task rows (swipe right to complete/reopen, swipe left to delete).
- Undo action inside the toast notification (4.5s window) restoring deleted tasks, inbox notes, poems, journal logs, and finance entries.
- Default `Escape` keyboard shortcut to close open modals and search dropdown.

## [1.2.0] - 2026-12-28
### Added
- Visible Google Account sign-in / profile avatar button in the sticky top header (desktop & mobile) synced live with Firebase Auth.
- Horizontal swipe gestures on mobile to switch between all 6 main tabs with subtle haptic feedback.
- Swipe-to-act on task rows (swipe right to complete/reopen, swipe left to delete).
- Undo action inside the toast notification (4.5s window) restoring deleted tasks, inbox notes, poems, journal logs, and finance entries.
- Default `Escape` keyboard shortcut to close open modals and search dropdown.

## [1.1.1] - 2026-12-28
### Added
- Automated Firebase Hosting deployment via GitHub Actions (`.github/workflows/firebase-hosting.yml`) on every push to `main` using `FIREBASE_SERVICE_ACCOUNT`.

## [1.1.1] - 2026-12-28
### Added
- Automated Firebase Hosting deployment via GitHub Actions (`.github/workflows/firebase-hosting.yml`) on every push to `main` using `FIREBASE_SERVICE_ACCOUNT`.

## [1.1.0] — 2026-12-28

### Added
- **Installable PWA Support:** Added `public/manifest.json`, `public/sw.js` (network-first shell cache), and `public/icon.svg` matching the obsidian navy & pastel theme for Android/iPhone home-screen install.
- **Service Worker Registration:** Registered `./sw.js` gracefully on live HTTPS hosts.

### Fixed
- **Smart Capture Placeholder Clip:** Added `min-h-[30px] leading-normal py-0.5` so the textarea placeholder never clips vertically.
- **Docs Sync:** Updated version badge to `v1.1`.
# Changelog — LifeHub

All notable changes to **LifeHub** (`https://althaf-lifehub.web.app`) are documented in this file.

## [1.0.0] — 2026-12-28

### Added
- **Function 1 — App Shell & Today Dashboard:** Responsive sidebar (desktop) and bottom nav (mobile), global instant search (`Ctrl+K` / `Cmd+K`), 6 core tabs, and Today KPIs.
- **Theme Upgrade:** Glossy, fluid glassmorphism with obsidian black & midnight navy dark theme (default) and light pastel accents, plus toggleable Light pastel mode.
- **Function 2 — Smart Capture & Voice-to-Note:** Auto-routes URLs, dated tasks, `₹` amounts, and `#poem` / `#journal` tags. Includes live Speech-to-Text (`Speak`) and session audio clip recording (`Clip`).
- **Function 3 — Quick Inbox & Daily Scratchpad:** Link preview cards with copy URL, pin/unpin, type/date/tag filters, autosaving day-by-day scratchpad, and one-tap Move to Task / Poem / Journal.
- **Function 4 — Tasks & Calendar:** Inbuilt Month and Week calendar grids, click-any-date detail panel & quick add, optional contact field, and one-tap Add to Google Calendar links.
- **Function 5 — Poetry & Personal Journal:** Distraction-free split editors, live autosave, draft/finished status toggle, mood pills, live line/word counts, theme tag filter (Poetry), and monthly filter (Journal).
- **Function 6 — Finance Tracker:** Monthly `₹` totals, category breakdown bars, category filters, receipt/UPI screenshot attachments, CSV import, and copyable free Google Apps Script Gmail bank/UPI alert parser.
- **Function 7 — Cross-Linking & Memories:** Same-date auto-links inside Journal, manual link picker, full-screen receipt lightbox, and On This Day memory card with shuffle on Today.
- **Function 8 — Google Sync & Backup:** Firebase Google Sign-In and real-time Cloud Firestore sync (`lifehub_users/{uid}/data/main`), JSON backup/restore, Finance CSV export, and demo reset.

### Security & Deployment
- Deployed live to Firebase Hosting (`althaf-lifehub`, Spark free tier) at `https://althaf-lifehub.web.app`.
- Published owner-only Firestore rules (`request.auth.uid == userId`).
- Added `.gitignore` to exclude `firebase-debug.log` and `.firebase/` before pushing cleanly to `Althaf-Kharim/Althaf-Life-Hub`.







