# Hawkeye v1.0.0 — Full Build, Architecture & Maintenance Report

- **Repository:** `bravinevans/Hawkeye`
- **Maintainer:** `bravinevans` (use GitHub handle only in public docs/commits)
- **Version & Package:** `v1.0.0` (`hawkeye 1.0.0-1` built via `packaging/PKGBUILD` and installed to `/usr/share/hawkeye` via `pacman`)
- **Mode:** Maintenance mode (stability, bug fixes, and provider/model updates)

## 1. Repository Structure

```text
Hawkeye/
├── main.py                 # Application entry point & GTK4 startup
├── core/
│   ├── secrets.py          # Secure API key storage / keyring handling
│   └── terminal.py         # VTE terminal pane, clipboard, context menu & /proc context
├── modules/
│   └── ai.py               # HawkeyeHelperPanel, BYOK config & OpenAI-compatible client
├── themes/
│   └── engine.py           # Master themes & GTK4/CSS styling engine
├── ui/
│   └── window.py           # Main GTK4 window, split panes, drawer & active context wiring
├── tests/                  # Unit tests (themes, assets, etc.)
├── packaging/
│   ├── PKGBUILD            # Arch Linux package recipe (hawkeye 1.0.0-1)
│   └── hawkeye.desktop     # Desktop entry
├── README.md               # Overview, architecture diagram, BYOK table & report link
└── RELEASE_REPORT.md       # Build, architecture, resolved issues & maintenance baseline
```

## 2. Architecture

```mermaid
flowchart TD
    UI["GTK4 Main Window & Sidebar (ui/window.py)"] --> Term["VTE Terminal Engine (core/terminal.py)"]
    UI --> Helper["Helper Studio & Drawer (modules/ai.py)"]
    UI --> Themes["Theme & CSS Engine (themes/engine.py)"]

    Term --> Shell["PTY / Bash Shell & /proc Foreground Lookup"]
    Term --> Clip["Gdk Async Clipboard & Right-Click Menu"]
    Term -->|CWD, Foreground Cmd & Screen Tail| Helper

    Helper --> Secrets["Keyring / Credential Store (core/secrets.py)"]
    Helper --> Client["OpenAI-Compatible Client (/chat/completions)"]
    Helper -->|Inject / Type & Run| Term

    Client --> Providers["Google AI Studio · Groq · OpenRouter · Mistral · Cerebras · GitHub Models · OpenAI · Ollama"]
```

## 3. Build Errors & Repo Issues Encountered and Solved

1. **Patch script assertion failures on `core/terminal.py` and `modules/ai.py`:**
   - *Cause:* Patch scripts matched exact multi-line snippets or controller variable names (`vte_keys`, `self.append(self.vte)`) that differed from the actual file layout.
   - *Fix:* Inspected exact lines with `grep`/`sed` and anchored patches on stable markers (`_setup_context_menu`, `focus_terminal`, and method boundaries `def _query_llm` to `def _render_cards`).
2. **Broken `Ctrl+Shift+C` / `Ctrl+Shift+V` shortcuts on VTE terminal panes:**
   - *Cause:* `_on_vte_key_pressed` had top-level indentation instead of belonging to `HawkeyeTerminal`, and the key controller wasn't attached inside `__init__`.
   - *Fix:* Attached `Gtk.EventControllerKey` on `self.vte` in `__init__`, indented the key handler and async GTK4 clipboard helpers inside the class, and wired right-click `Copy` and `Paste` actions cleanly.
3. **Duplicate `"explanation"` key in `modules/ai.py` (`f1513b9`):**
   - *Cause:* Collapsing the API key card commit left two `"explanation":` keys back-to-back inside the generic `except Exception:` block.
   - *Fix:* Removed the duplicate dictionary entry so error messages render cleanly without silent key overwriting.
4. **Interrupted `makepkg`, stray scratch files, and nested clone directory:**
   - *Cause:* An earlier `package()` run was aborted with `^C`, scratch scripts (`calc.py`, `calculator.py`, `guessing_game.py`) sat untracked in `packaging/`, and running `git clone` inside `~/Hawkeye` created a nested `Hawkeye/` folder.
   - *Fix:* Reverted unintended `PKGBUILD` edits, deleted the nested `Hawkeye/` clone and scratch scripts, and ran `makepkg -f` + `sudo pacman -U` followed by `rm -rf pkg src hawkeye-*.pkg.tar.*`.
5. **Gemini `HTTP 400 INVALID_ARGUMENT` on `gemini-3.5-flash-lite`:**
   - *Cause:* Sending `reasoning_effort: "none"` to Gemini's OpenAI-compatible endpoint fails on Gemini 3.x/4 models where disabling reasoning via `"none"` is unsupported.
   - *Fix:* Removed `reasoning_effort: "none"` from the request payload and added automatic fallback across `gemini-3.5-flash-lite`, `gemini-3.1-flash-lite`, and `gemini-3.8-flash` on `429`/`503` responses.
6. **Helper AI read timeout (`The read operation timed out`):**
   - *Cause:* Tight `15s` read timeout caused premature timeouts on slower responses.
   - *Fix:* Raised `urllib.request.urlopen` timeout to `45s` and surfaced full HTTP status and response body diagnostics in error cards.
7. **Terminal paste stripping indentation in helper scripts:**
   - *Cause:* Pasting multi-line Python scripts into the terminal sometimes stripped leading spaces.
   - *Fix:* Built multi-line blocks with explicit `\n` string concatenation inside `python3 - << 'EOF'` heredocs.

## 4. Terminal Awareness, Verification & BYOK Support

- **Live Terminal Awareness:** `HawkeyeTerminal.get_terminal_context(max_lines=80)` pulls current working directory (`cwd`), foreground process command via `os.tcgetpgrp` + `/proc/<pgid>/cmdline`, and recent VTE output, wired through `ui/window.py` (`_get_active_terminal_context`) into both `helper_page` and `helper_drawer`.
- **End-to-End Verification:** Rebuilt and installed `hawkeye 1.0.0-1` after wiring terminal awareness; verified Helper accurately detects live terminal errors/typos (e.g., `vc`, `dudu`, `sudu`) and recommends the exact Arch command (`sudo pacman -Syu`).
- **Supported BYOK Providers:** Any OpenAI-compatible `/chat/completions` endpoint works out of the box (Google AI Studio, Groq, OpenRouter `openrouter/free` / `:free`, Mistral, Cerebras, GitHub Models, OpenAI, and local Ollama).

## 5. Challenges & Maintenance Rules

- **Upstream Rate Limits & Capacity Spikes:** Free-tier endpoints (especially Google AI Studio and `:free` routes) can still hit occasional `503` demand spikes or `429` quota caps; switching providers/models in `Edit Key` remains the fastest workaround.
- **Test Coverage:** Core unit tests (`python3 -m unittest discover -s tests -v`) pass; future maintenance can add dedicated mock tests for `get_terminal_context()` and fallback model selection.
- **Release Tagging & Attribution:** Re-tagging `v1.0.0` requires `git tag -fa` and `git push -f origin v1.0.0`. All public commits, docs, and release notes use the `bravinevans` handle exclusively.
