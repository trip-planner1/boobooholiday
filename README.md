# Spatz — Trip Planner Web Tool

Self-contained, real-time collaborative trip planner (`index.html`, Multidev `v246`).

## 1. Deployments & Files
| Item | Value |
| :--- | :--- |
| **App Name / Icon** | **Spatz** (`🐤` + ❤️ on sky-blue gradient: `icon-512.png`, `icon-192.png`, `apple-touch-icon.png`) |
| **Apple Internal (Multidev)** | https://friendly-dolphin.blossom.hwe.apple.com (`friendly-dolphin`, `v246`) |
| **Public (GitHub Pages)** | https://trip-planner1.github.io/boobooholiday/ (`trip-planner1/boobooholiday`) |
| **Public (Netlify Backup)** | https://boobooholiday.netlify.app |
| **Firebase RTDB** | `https://trip-test-b8a6d-default-rtdb.firebaseio.com` (room: `boobooholiday`) |
| **Main App / Backup** | `/Users/maryam_air26/Desktop/Enchante/trip-planner/index.html` (`index-backup.html`) |

```bash
# Deploy internal preview (~4s)
blossom app deploy /Users/maryam_air26/Desktop/Enchante/trip-planner --name friendly-dolphin --wait

# Push public GitHub Pages
cd /Users/maryam_air26/Desktop/Enchante/trip-planner && git add index.html manifest.json icon-*.png apple-touch-icon.png && git commit -m "update" && git push
```

## 2. Core Features & Recent Updates
- **Top Bar & Navigation (`Calendar | Itinerary | Map | Notes & To-Do`)**:
  - Persists active tab & selected Map day across refreshes (`?view=...` + `localStorage`).
  - **Mobile**: Two-row full-width topbar (`Trips ▾` | Emoji & Weather toggles + `≡ Day Edit` + `Menu` on Row 1, full-width 4-tab switcher on Row 2).
  - **Menu (`#moreDropdown`)**: Auto-sizes to widest item (`width: max-content; white-space: nowrap;`) with icons on every row: `👤 Set Your Name` (at top, with user color dot), `🔄 Live Sync`, `🔗 Share Link`, `📊 Export Excel (.csv)`, `📅 Export to Calendar (.ics)`, `📱 Add to Home Screen`, `🕒 Edit History`, `🌚 Dark Mode` / `🌝 Light Mode`.
- **Trip Banner**:
  - **Mobile**: 2-row header — Row 1: emoji + trip title + vertically stacked start/end dates; Row 2: `All | Plan A | Plan B` + theme color dots.
- **Calendar & Itinerary (Phone-First Compact Tables)**:
  - **Calendar**: All 7 columns (`SUN`–`SAT`) fit 100% on phone (`min-width: 0; width: 100%`), compact table fonts (`8.5–9px`), single-row cell header (`Date + Weather Emoji` left, `Day Emoji` right, `Day N` badge hidden on mobile, `Jan 1` stays on one line).
  - **Itinerary**: All 4 columns (`DATE 17% | DAY 33% | NIGHT 29% | HOTEL 21%`) visible at first glance (`8.5px` pills, `7.5px` drive badge).
  - **Undo / Redo / Auto Fit**: Compact `0.72rem` buttons matching `Plan A / B`.
- **Auto-Save, Clear-to-Delete & Selection**:
  - **Zero Save/Cancel Buttons**: Adding or editing Day/Night activities, Hotels, and Map stop locations saves automatically when you finish typing (outside click/tap, blur/focusout) or press `Enter` (no `required` blocking on empty fields).
  - **Invariants (Prevent Regressions)**: `document` click/tap handlers commit open add/edit forms (`checkAnyOpenForm`) *before* clearing `selectedISO`, and background presence refreshes (`pollPresenceOnce` / `handlePresencePath`) gate on `isAnyInspectorFormOpen()` so they never hide an open add/edit form mid-typing.
  - **Clear-to-Delete**: Clearing an activity title (or all hotel fields) and clicking away or pressing `Enter` deletes the entry cleanly.
  - **2-Step / `Esc` Deselection**: Clicking outside or pressing `Esc` clears an active edit box / selected pill first while keeping the day selected; a second click outside, `Esc`, or tapping the selected day again deselects the day. Clicking outside or on the map closes & deselects Map stops.
- **Live Weather (`Open-Meteo` + `localStorage` Cache)**:
  - Caches weather in `localStorage` (`trip_planner_weather_v1`, 3h live TTL / 7d archive TTL) for instant first-paint emojis, parallelizes all location-group fetches, and updates badges progressively.
- **Interactive Map, Exports, History & Notes**:
  - Leaflet + OSM (`⌖` Auto-fit, OSRM driving routes, `🏠 Home` / `Use Prev` toggles, Google Maps Route), `.ics` & `.csv` exports, compact mobile Trip Notes (`140–150px` height) + To-Do checklist, separate **Emoji** & **Weather** header toggles, **🕒 Edit History** (with per-user author tracking & one-tap restore), and PWA support (`Spatz`).

## 3. Context Prompt for Future AI Chats
```text
Continuing work on Spatz (Trip Planner): /Users/maryam_air26/Desktop/Enchante/trip-planner/index.html
- Internal URL: https://friendly-dolphin.blossom.hwe.apple.com (friendly-dolphin, v246)
- Public URL: https://trip-planner1.github.io/boobooholiday/ (repo: trip-planner1/boobooholiday)
- Firebase RTDB: https://trip-test-b8a6d-default-rtdb.firebaseio.com (room: boobooholiday)
- Docs: /Users/maryam_air26/Desktop/Enchante/trip-planner/README.md
```
