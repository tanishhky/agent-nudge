<p align="center">
  <img src=".github/readme/banner.svg" width="100%" alt="AgentNudge. A macOS menu bar timer that types a prompt such as continue into an AI agent session the moment its usage limit renews, then puts your focus back.">
</p>

<p align="center">
  <img src="https://img.shields.io/static/v1?label=platform&message=macOS&color=2A2140&labelColor=0B0A11&style=flat-square" alt="macOS">
  <img src="https://img.shields.io/static/v1?label=language&message=Swift&color=2A2140&labelColor=0B0A11&style=flat-square" alt="Swift">
  <img src="https://img.shields.io/static/v1?label=lives%20in&message=menu%20bar&color=2A2140&labelColor=0B0A11&style=flat-square" alt="Menu bar app">
</p>

A lightweight macOS menu bar utility that schedules a prompt (like `"continue"`) to be typed and submitted into an AI agent (`claude`, `agy`, `codex`, Claude.app, an editor) when its usage limit renews.

<p align="center"><img src=".github/readme/pipeline.svg" width="100%" alt="Flow: pick a target session, arm a timer, wait with the Mac kept awake, type the prompt, restore your focus."></p>

## Features

- **Smart Target Detection:** Automatically discovers active AI CLI sessions in `Terminal.app` tabs (`claude`, `agy`, `codex`, `gemini`, `aider`, `goose`, `opencode`, `amp`) along with their working directory, plus any other Terminal tab, running Mac GUI app, or the currently focused window.
- **Countdown & Exact Clock Scheduling:** Schedule via quick presets (`15m`, `30m`, `1h`, `2h`, `3h`, `5h`), custom hours/minutes, or an exact wall-clock time (`HH:mm`, auto-rolling to tomorrow if earlier than now).
- **Multiple Simultaneous Timers:** Run independent timers for multiple agent sessions concurrently, with live menu bar countdown (`HH:mm:ss` / `(+N)`), pause/resume, `+5m`, and instant send.
- **Keeps Mac Awake While Armed:** Uses `IOPMAssertion` (`PreventUserIdleDisplaySleep`) when enabled so timers don't get stalled behind a locked/sleeping screen. If the screen is manually locked, due nudges queue automatically and fire upon unlock.
- **Focus Snapshot & Restore:** Checks for recent typing so it won't interrupt mid-word, focuses the exact Terminal tab by TTY (or target Mac app), types your message + Return, and restores your previous app / Terminal tab afterward.

## Build & Install

```bash
./scripts/build_app.sh
```

This compiles `AgentNudge` in release mode, generates `AppIcon.icns`, packages `/Applications/AgentNudge.app`, and ad-hoc signs it with identifier `com.tanishkyadav.agent-nudge`.

## Permissions

On first use, grant:
1. **Accessibility** (System Settings, Privacy & Security, Accessibility) is required to send keystrokes (`CGEvent`). Click **Enable** in the popover banner if prompted.
2. **Automation (`Terminal`):** macOS prompts once when AgentNudge queries or activates `Terminal.app` tabs.

<br>

<p align="center"><sub>Tanishk Yadav · <a href="https://www.tanishkyadav.me">tanishkyadav.me</a></sub></p>
