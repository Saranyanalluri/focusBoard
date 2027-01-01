<h1 align="center">FocusBoard</h1>

<p align="center">A browser-based focus dashboard for timed work, daily tasks, and quick notes.</p>

<p align="center">
  <img src="https://img.shields.io/badge/built_with-HTML%2C%20CSS%20%26%20JavaScript-323330" alt="Built with HTML, CSS, and JavaScript">
  <img src="https://img.shields.io/badge/runtime_dependencies-0-2563eb" alt="Zero runtime dependencies">
  <img src="https://img.shields.io/badge/storage-localStorage-0f766e" alt="Storage: localStorage">
</p>

## Overview

FocusBoard brings a Pomodoro timer, a task list, a scratchpad, and a short view of your focus history into one page. Use it to decide what to work on, run a timed session, and jot down interruptions without leaving the dashboard. The entire app runs from a single HTML file and works offline when opened locally.

## Key features

- **Pomodoro timer.** Start, pause, reset, or skip a 25-minute focus session, a 5-minute short break, or a 15-minute long break. An animated ring shows progress, the browser tab shows the remaining time while the timer runs, and an on-screen message signals completion. A chime plays when browser audio is available.
- **Task list.** Add, edit, complete, reopen, or delete tasks. See how many are open and clear completed tasks together after confirming.
- **Quick notes.** Capture ideas in a plain-text scratchpad with automatic saving and a live character count.
- **Focus history.** See today's completed sessions and focused minutes, a rolling seven-day session total, a chart of daily focus minutes, and a streak based on consecutive days with at least one completed focus session.
- **Responsive layout and themes.** The dashboard stacks its panels on smaller screens and respects reduced-motion preferences. Light or dark mode starts with your system preference and can be overridden from the header.
- **Portable backups.** Export a dated JSON file and import it in another browser or on another device.

## Tech stack

| Technology | Role |
| --- | --- |
| HTML and inline SVG | Dashboard controls and timer ring |
| CSS | Responsive Grid layout, theme variables, and animations |
| Vanilla JavaScript | Timer, task actions, statistics, and persistence |
| Browser APIs | Web Storage for local persistence, Web Audio for the chime, and File and Blob APIs for JSON backups |

## Local setup

With Git and a modern browser, clone the repository and open [index.html](index.html) from the cloned folder.

```bash
git clone https://github.com/Saranyanalluri/focusBoard.git
cd focusBoard
```

There are no packages to install or build steps. If your browser blocks storage for local files, serve the folder over HTTP. With Python 3 installed, run this from the project directory and open [http://localhost:8000](http://localhost:8000).

```bash
python -m http.server 8000 --bind localhost
```

Use `python3` in place of `python` if that is how Python 3 is installed on your system.

## Usage

1. **Plan your work.** Enter a task and select **Add** or press Enter. Use its check button to complete or reopen it. Double-click the task text to edit it, or use its delete button to remove it.
2. **Run a session.** Select a timer mode and press **Start**. After a focus session, the timer selects a short break, with a long break every fourth focus round. After a break, it returns to Focus. Press **Start** to begin each new phase. Skipping Focus advances the cycle without logging a completed session.
3. **Capture notes and check your progress.** Type in **Quick notes** to autosave as you work. Check **Your momentum** for completed sessions, focused minutes, and your streak.
4. **Manage your data.** Use **Export** to save a backup. **Import** replaces current saved data after confirmation. The header's **Reset** clears tasks, notes, and history and restores the defaults, including the starter tasks.

### Keyboard shortcuts

| Key | Action |
| --- | --- |
| <kbd>Space</kbd> | Start or pause the timer |
| <kbd>R</kbd> | Reset the current timer |
| <kbd>1</kbd> | Select Focus |
| <kbd>2</kbd> | Select Short break |
| <kbd>3</kbd> | Select Long break |

Timer shortcuts are inactive while you type in the task input or notes.

## Project structure

```text
focusBoard/
├── index.html   # Dashboard markup, styles, and application logic
└── README.md    # Setup, usage, and implementation notes
```

## Data storage and privacy

FocusBoard stores tasks, notes, focus history, and preferences as JSON under the `focusboard.v1` localStorage key. The app uses no accounts, analytics, or backend and makes no application network requests. Saved data belongs to the browser profile and the address used to open the app. Use **Export** and **Import** to move data between browsers or between a local file and a localhost setup. Clearing browser storage removes the saved data. Backup files are readable JSON and may contain private tasks and notes.

## Architecture and implementation

- **Single-file architecture.** An inline script keeps dashboard state in memory and updates each panel with browser DOM APIs. Storage writes are debounced, and the dashboard continues to work in memory if its startup storage check fails.
- **Deadline-based countdown.** The timer recalculates the remaining time from a target timestamp on each tick, avoiding drift from counting interval callbacks. The same remaining time drives the display, tab title, and SVG progress ring.
- **Date-based statistics.** Completed focus sessions are recorded by local calendar date. The seven-day chart and session totals are calculated from those daily records, with no charting library.

## Known limitations

- Refreshing or closing the page resets the active countdown and the current four-round cycle. Only completed focus sessions count toward saved statistics.
- Timer durations have no settings screen, and sessions are tracked for the dashboard as a whole, without per-task history.
- Browser storage can be unavailable or cleared. There is no automatic cross-device sync.
- Task editing currently requires a double-click. The completion chime depends on browser audio support and permissions.

## Future improvements

- Add an in-app settings panel for timer durations.
- Make task editing available through a dedicated control and add manual task ordering.
- Link focus sessions to individual tasks while preserving the daily totals.
- Restore the running timer and round count after a reload.

## Author

**Saranya Nalluri** · [GitHub](https://github.com/Saranyanalluri)
