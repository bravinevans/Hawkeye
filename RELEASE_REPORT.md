# Hawkeye v1.0.0 — Release & Maintenance Report

- **Repository:** `bravinevans/Hawkeye`
- **Maintainer:** `bravinevans`
- **Version / Package:** `v1.0.0` (`hawkeye 1.0.0-1` via `packaging/PKGBUILD`)
- **Status:** Maintenance mode (stability, bug fixes, and provider/model updates)

## Summary of Changes

### 1. Terminal Engine & Clipboard Ergonomics (`core/terminal.py`)
- Fixed indentation and attachment of the `Gtk.EventControllerKey` handler so `Ctrl+Shift+C` and `Ctrl+Shift+V` work reliably on `Vte.Terminal` panes.
- Wired async GTK4 clipboard reading/writing and right-click context menu actions (`Copy` and `Paste`).
- Added `get_terminal_context(max_lines=80)` to capture the active working directory, foreground command via `/proc/<pgid>/cmdline` (`os.tcgetpgrp`), and recent VTE screen/scrollback text.

### 2. Helper AI & Context Awareness (`modules/ai.py`, `ui/window.py`)
- Connected `HawkeyeHelperPanel` (`helper_page` and `helper_drawer`) to the active terminal pane via `_get_active_terminal_context()` so Helper sees live errors, commands, CWD, and running processes.
- Collapsed the BYOK API key configuration card automatically when a key is already saved (`Edit Key` toggle).
- Removed unsupported `reasoning_effort: "none"` payloads on Gemini endpoints (`400 INVALID_ARGUMENT` on Flash-Lite/Gemini 3.x), added `429`/`503` model fallback across Gemini models, raised the request read timeout to `45s`, and surfaced detailed HTTP error diagnostics.

### 3. Documentation & Packaging (`README.md`, `packaging/PKGBUILD`)
- Documented the system architecture with a Mermaid flowchart and added the BYOK provider/model compatibility table covering Groq, OpenRouter, Google AI Studio, Mistral, Cerebras, GitHub Models, OpenAI, and local Ollama endpoints.
- Verified unit tests (`python3 -m unittest discover -s tests -v`), built `hawkeye-1.0.0-1` with `makepkg`, and installed via `pacman -U`.
