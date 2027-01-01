# FocusBoard 🍅

A calm, single-file personal focus dashboard — **Pomodoro timer + task list + quick notes + weekly stats** — that runs entirely in your browser. No accounts, no servers, no tracking, works offline.

![status](https://img.shields.io/badge/status-ready-brightgreen) ![deps](https://img.shields.io/badge/dependencies-zero-blue) ![storage](https://img.shields.io/badge/data-local%20only-informational)

---

## ✨ What it does

| Panel | What you get |
|---|---|
| **⏱ Pomodoro timer** | 25 / 5 / 15 minute focus–break cycle with an animated progress ring, auto-switch to breaks, a gentle chime when time's up, and session dots (long break after every 4 focus sessions). |
| **✅ Today's tasks** | Add, check off, double-click to edit, delete, and "clear completed" (with confirmation). Progress line tells you how many are left. |
| **📊 Your momentum** | Pomodoros today, focused minutes today, sessions this week, a 7-day bar chart, and a 🔥 day-streak counter. |
| **📝 Quick notes** | An autosaving scratchpad for stray thoughts. |
| **🌙 Light / dark theme** | Follows your system preference by default; one click to override. |
| **⬇️ Export / ⬆️ Import** | Download a JSON backup of everything, restore it on any device. |
| **🔁 Offline & private** | A single HTML file. All data stays in your own browser's `localStorage`. |

## 🚀 Getting started

**Option A — just open it**

Download this folder and double-click `index.html`. That's it. Works in any modern browser (Chrome, Edge, Firefox, Safari).

**Option B — serve it locally** (optional)

```bash
cd focusboard
python3 -m http.server 8000
# then open http://localhost:8000
```

> **Note:** if you preview the file inside an app sandbox (embedded preview), the browser blocks `localStorage` and FocusBoard shows a banner explaining that changes won't persist — download/open the file directly to save data.

## ⌨️ Keyboard shortcuts

| Key | Action |
|---|---|
| `Space` | Start / pause the timer |
| `R` | Reset the current timer |
| `1` / `2` / `3` | Switch to Focus / Short break / Long break |

## 🗂 Project structure

```
focusboard/
├── index.html   ← the entire app (HTML + CSS + JS, zero dependencies)
└── README.md    ← you are here
```

## 🔧 Customising

Everything lives in `index.html` and is clearly commented:

- **Timer lengths** — defaults are 25 / 5 / 15 minutes. Change them in two places in the script:
  `defaultState()` → `settings: { focus: 25, short: 5, long: 15, ... }` (restore with Reset after changing).
- **Colors** — the whole palette is CSS variables at the top of the `<style>` block (`--accent`, `--focus`, `--short`, `--long`, …).
- **Streak / chart logic** — in the `renderStats()` function; it reads `state.pomodoros` and `state.focusMinutes`, both keyed by date (`YYYY-MM-DD`).

## 🔐 Data & privacy

- Everything is stored **only** in your browser under the `localStorage` key `focusboard.v1`.
- Nothing is ever sent anywhere — the app makes zero network requests.
- Clearing your browser data (or the **Reset** button) erases everything, so use **Export** if you want a backup.

## 🧱 Tech

Vanilla HTML + CSS + JavaScript, intentionally dependency-free so it keeps working years from now. Uses modern but widely-supported browser features (`color-mix`, CSS custom properties, Web Audio for the chime with a silent fallback).

## 🧭 Ideas for later

- [ ] Editable timer durations in the UI (settings panel)
- [ ] Per-task pomodoro counts (attach sessions to the selected task)
- [ ] Drag-to-reorder tasks
- [ ] Multiple note tabs / markdown preview
- [ ] Optional ambient sound during focus
