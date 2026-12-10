# Changelog

## 0.1.1 — 2026-12-10

Lower CPU usage (~30% less in a headless benchmark).

- Redraw only the visible tab instead of all seven every tick; the tab is drawn immediately on switch.
- Process list is sampled every 2nd tick (every 10th on tabs that don't show it); owner names are cached per uid.
- Agent discovery (a full process scan) runs every 3rd tick instead of every tick.
- On machines without a battery the battery probe runs every 30 s instead of every second.

## 0.1.0 — 2026-10-14

First public release.

- Full-screen TUI monitor (Textual): CPU, memory, power/battery, processes, network, disk, system tabs.
- Live coding-agent sessions: Claude Code, Codex, opencode (full detail); muse, crush, qwen, aider, gemini (process only).
- Linux and macOS platform layers; static snapshot mode (`mx stat -s`).
- `install.sh` installer (isolated venv, launcher `mx`).
- Licensed under AGPL-3.0.
