# Changelog

## Unreleased

- CI now builds with Pebble SDK 4.44 and pebble-tool 5.5.1. The app uses
  manifest version 2 and declares no permissions.
- Settings page loads nothing from the network: the wordmark font is embedded
  and the Ko-fi image is now a plain button link.

- Cleanup: removed unused dim night ink, a single-use colour helper and an
  always-true guard in the phone-side night sync; `tools/check.js` now expects
  the on-by-default night settings to sync at startup.

- Settings page header: Alfa Slab One wordmark with an inline SVG feather, a
  black-to-red gradient (matching Night colour red), and the new tagline on
  two lines; footer line removed.
- Added `store/banner.png` (720x320) and `store/feather.svg` (vector feather).
- Added store app icons `store/icon-80.png` and `store/icon-144.png` (feather on
  the black-to-red gradient).
- App name is now styled "Legere" in the watch display name, settings page,
  README, store listing and docs (filenames and npm name stay lowercase).
- Night colour is now on by default, 21:00–07:00 (watch default aligned with the
  settings page). Existing users who saved a choice keep it.
- Store listing rewritten around two ideas (minimal battery drain; what matters
  differs at night), with a new tagline; README intro and day/night sections mirror it.
- Date font subset now includes Ø–Þ, fixing a missing glyph for French "AOÛT".
- Gabbro: minute row now overlaps the hour row like emery; date line is 20px
  with more side padding and sits slightly higher, clear of the bezel.
- README rewritten for users (store-ready); build/layout/font notes moved to
  `src/dev_docs/architecture.md`, prominence rationale to `decisions.md`.
- The phone companion now re-sends saved Night colour settings when it starts,
  so a watch reconnect or reinstall receives them without another Save.
- Removed the 5-minute-grid passive display and its "Time refresh" setting
  entirely: the TV-static/shimmer fill, shake/tap/backlight lock-on ramp, and
  the `RedrawMode` phone setting. The face now always redraws every minute,
  exact, with no static and no shake needed — see
  `src/dev_docs/decisions.md` ("5-minute grid and 'Time refresh' setting —
  removed 2026-09-28") for the rationale. This supersedes all the
  Time-refresh/static/shake entries below.
- Settings page saves Time refresh and Night colour together with one button.
- Time refresh now defaults to every minute for new settings-page users.
- During Night colour, minute digits have a 4px red outline while hour digits
  stay filled red, making the rows easier to distinguish.
- Added a "Night colour" setting on the phone settings page: dims the face
  to red (digits, date, and the minute static) during a user-set 24-hour
  window, to cut blue/white light at night. Off by default.
- Added a "Time refresh" setting on the phone settings page: a 5-minute-grid-
  plus-shake behavior, or the default plain every-minute mode with no
  static and no shake needed (minute is always exact).
- Removed the diagnostic shake-log instrumentation: the on-watch `DayRecord`
  persist ring, the settings-page CSV export and "Diagnostic log" section,
  the hourly log lines, and `tools/pebble-log-to-csv.py`. It had served its
  purpose (confirming the 5-minute grid), and its per-minute persist write
  was the only measurable battery/flash cost in the app.

## 2026-09-06

- Quiet Time no longer falls back to an hourly repaint grid — the face
  redraws on the same 5-minute grid whether Quiet Time is on or not.
  Shake-to-wake stays blocked during Quiet Time as before.
- The phone settings-page diagnostic log no longer writes a placeholder row
  for hours later than "now" on the still-in-progress day (previously shown
  as `shakes` 0, `battery` blank) — only hours that have actually happened
  get a row.
- Shake-log CSV and phone settings-page log now list newest day/hour first
  instead of oldest.
- Date row is now a hardcoded solid white instead of a mid-blue tint, and
  the font is Quantico Bold instead of Michroma — a real bold weight instead
  of a faux-bold pixel smear (Michroma has no bold cut at all). Tried Orbitron
  Bold first, but its zero has a diagonal slash through it; Quantico doesn't.
  Sizes bumped too: gabbro 14px -> 16px, emery 21px -> 24px (20px where the
  locale's widest weekday/month strings don't fit at 24, was 18px).
- Minute row is now offset 15px left of the hour row for a slight stagger.
- Passive-minute static is dialed back (was a full 1000/1000 permille snowed,
  now 350/1000) so it reads as less agitated.
- Fixed a jump-backward glitch: when a shaken-exact reading expired, the
  display used to floor to the 5-minute grid mark *before* the exact minute
  (e.g. exact "12:33" -> static "12:30"), which read as the clock rewinding.
  It now holds the real minute the reveal just expired at (static "12:34"
  instead) and only re-syncs to the grid at the next scheduled tick.
- CI now builds the `.pbw` on every push to `main`.

### Gotcha: Quiet Time can turn on from a calendar event, not just the toggle

A watch that stops reacting to a wrist shake even though Quiet Time looks off
in Settings and no schedule is active is very likely picking up Pebble's
**"Quiet Time during Calendar events"** auto-trigger — a meeting on the phone's
calendar turns Quiet Time on for its duration without touching the manual
toggle or the scheduled window. Before treating "shake does nothing" as a
bug, check the phone calendar for an event covering the test window, and the
Quiet Time settings for that calendar-events option. The watch's own
`quiet_hour` column in the diagnostic CSV (Settings → Diagnostic log) confirms
this at a glance — if the hour you tested in shows `yes`, the app is
suppressing the shake correctly.
