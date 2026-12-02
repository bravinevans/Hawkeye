# Hawkeye v1.0.0 — Full Build, Architecture & Maintenance Report

- **Repository:** `bravinevans/Hawkeye`
- **Maintainer:** `bravinevans`
- **Version & Package:** `v1.0.0` (`hawkeye 1.0.0-1` built via `packaging/PKGBUILD` and installed with `pacman`)
- **Mode:** Maintenance mode (stability, bug fixes, and provider/model updates)

## 1. Repository Structure

```text
Hawkeye/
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
└── README.md               # Overview, architecture diagram, BYOK table & report link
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

## 3. Build Errors Encountered & How They Were Solved

1. **Patch script assertion failures on `core/terminal.py` and `modules/ai.py`:**
   - *Cause:* Patch scripts matched exact multi-line snippets or controller variable names (`vte_keys`, `self.append(self.vte)`) that differed from the actual file layout.
   - *Fix:* Inspected exact lines with `grep`/`sed` and anchored patches on stable markers (`_setup_context_menu`, `focus_terminal`, and method boundaries `def _query_llm` to `def _render_cards`).
2. **Broken `Ctrl+Shift+C` / `Ctrl+Shift+V` shortcuts on VTE terminal panes:**
   - *Cause:* `_on_vte_key_pressed` had top-level indentation instead of belonging to the terminal class, and the key controller wasn't attached inside `__init__`.
   - *Fix:* Attached `Gtk.EventControllerKey` on `self.vte` in `__init__`, indented the key handler and async GTK4 clipboard helpers inside the class, and wired right-click `Copy` and `Paste` actions cleanly.
3. **`makepkg` interrupted during `package()`:**
   - *Cause:* An earlier `package()` run was cancelled mid-way with `^C`, and stray `packaging/PKGBUILD` edits or scratch files (`calc.py`, `calculator.py`, `guessing_game.py`) appeared in the working tree.
   - *Fix:* Reverted unintended `PKGBUILD` changes, removed untracked scratch scripts in `packaging/`, and completed `makepkg -f` + `sudo pacman -U` cleanly.
4. **Gemini `HTTP 400 INVALID_ARGUMENT` on `gemini-3.5-flash-lite`:**
   - *Cause:* Sending `reasoning_effort: "none"` to Gemini's OpenAI-compatible endpoint fails on Gemini 3.x/4 models where disabling reasoning via `"none"` isn't supported.
   - *Fix:* Removed `reasoning_effort: "none"` from the request payload and added automatic fallback across `gemini-3.5-flash-lite`, `gemini-3.1-flash-lite`, and `gemini-3.8-flash` on `429`/`503` responses.
5. **Helper AI read timeout (`The read operation timed out`):**
   - *Cause:* Tight read timeout (`15s`) caused premature timeouts on slower responses.
   - *Fix:* Raised `urllib.request.urlopen` timeout to `45s`, removed a duplicate `"explanation"` key in the exception card payload, and surfaced HTTP status + response body details on errors.
6. **Terminal paste stripping indentation in helper scripts:**
   - *Cause:* Pasting multi-line Python scripts into the terminal sometimes stripped leading spaces.
   - *Fix:* Used single-line string construction (`\n` escapes) inside `python3 - << 'EOF'` heredocs so indentation never depends on raw pasted whitespace.

## 4. Terminal Awareness & BYOK Support Added

- **Live Terminal Awareness:** `HawkeyeTerminal.get_terminal_context(max_lines=80)` pulls current working directory (`cwd`), foreground process command via `os.tcgetpgrp` + `/proc/<pgid>/cmdline`, and recent VTE output, wired through `ui/window.py` into `HawkeyeHelperPanel` so Helper can spot command typos, errors, and running tasks.
- **Supported BYOK Providers:** Any OpenAI-compatible `/chat/completions` endpoint works, including Google AI Studio, Groq, OpenRouter (`openrouter/free` or `:free` models), Mistral, Cerebras, GitHub Models, OpenAI, and local Ollama (`http://localhost:11434/v1/chat/completions`).

## 5. Challenges & Remaining Items

- **Upstream Rate Limits & Capacity Spikes:** Free-tier endpoints (especially Google AI Studio and `:free` routes) can still experience occasional `503` demand spikes or `429` quota caps; switching providers/models in `Edit Key` remains the fastest workaround.
- **Test Coverage:** The unit test suite (`python3 -m unittest discover -s tests -v`) currently passes core checks, though adding dedicated unit tests for `get_terminal_context()` and fallback model selection is a good future improvement.
- **Release Tagging:** Re-tagging `v1.0.0` requires `git tag -fa` and `git push -f origin v1.0.0` whenever `main` moves after an initial tag.
