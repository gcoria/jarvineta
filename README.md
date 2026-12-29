# jarvineta

A retro-styled terminal daily helper written in [Blood](https://blood-lang.org), using `pkg/ui` for a native GPU-rendered cockpit.

<img width="1034" height="665" alt="Captura de pantalla 2026-12-29 a la(s) 5 51 03 p  m" src="https://github.com/user-attachments/assets/73ac8f3c-8f35-4e16-a6dd-e40d72b832b9" />

## Features (v1)

- **Retro UI cockpit** (`jarvineta ui`, default): green-phosphor CRT theme, animated radar/signal canvas, progress bar, keyboard shortcuts, toggle switches, and control panel powered by Blood's native `pkg/ui`
- Text dashboard and CLI task management
- Plain-text storage (`- [ ]` / `- [x]`) so tasks stay easy to read and edit

## Requirements

- Blood toolchain (early pre-alpha). See https://blood-lang.org
- `pkg/ui` native deps for your OS (see `pkg/ui/README.md` in Blood):
  - macOS: Xcode Command Line Tools 16.3+
  - Linux: Clang 19+, Vulkan driver, `wgpu-native` v29, Wayland/XCB/xkbcommon/FreeType/HarfBuzz/Fontconfig dev packages

`package.blood` already declares the `ui` dependency with FFI and the live-resize callback.

## Quick start

```sh
cd /Users/gastoncoria/personal/jarvineta
blood pkg lock
blood test
blood lint
blood run -- ui              # opens the retro UI cockpit
blood run -- dash            # text dashboard
blood run -- add "Plan the day"
blood run -- list
blood run -- done 1
blood run -- toggle 2
blood run -- clear
```

If built/installed as `jarvineta`:

```sh
jarvineta                    # opens the retro UI cockpit
jarvineta ui
jarvineta dash
jarvineta add "Buy milk"
jarvineta list
jarvineta done 1
jarvineta toggle 2
jarvineta clear
jarvineta help
```

### Retro UI shortcuts

| Key | Action |
|---|---|
| `N` | Add mission slot |
| `C` | Clear completed mission slots |
| `R` | Reload/reset slots |
| `Q` | Quit |

Key bindings are handled by `v.key` in `retro_draw`.

The retro UI uses a fixed 8-slot mission board with retro labels; use the CLI (`jarvineta add "..."`) for custom task text. Both views keep the task workflow small and focused.

## Task storage

Default path:

```text
$HOME/.jarvineta_tasks.txt
```

Override with:

```sh
export JARVINETA_TASKS=/path/to/tasks.txt
```

File format:

```text
- [ ] Plan the day
- [x] Review PRs
```

## Project structure

```text
.
├── main.blood           # CLI + task core + retro pkg/ui cockpit
├── jarvineta_tests.blood # unit + CLI tests
├── package.blood        # package manifest (ui + motion dependencies)
├── package.lock         # locked external dependencies
├── README.md
└── .gitignore
```

## Best-practice choices

- **Small, testable core:** parsing/rendering/task operations are pure functions with unit tests.
- **Typed CLI flow:** explicit exit codes and clear I/O error reporting.
- **Service injection for tests:** `provide` with `std.sys.Env.Test`, `std.sys.MemFs`, and `std.sys.Stdio.Capture`.
- **UI separation:** `pkg/ui` uses a `Copy`/`Storable` state and declarative `draw` + `on` functions (matching Blood's UI model).
- **Human-friendly persistence:** plain checklist files.
- **Safe defaults:** missing task file is treated as an empty list; `clear` only removes completed tasks.

## Development

```sh
blood pkg lock
blood test
blood lint
blood run -- ui
blood run -- dash
```

## Notes

Blood is early pre-alpha and evolving quickly. This v1 is intentionally small and dependency-light apart from the native `ui` package.
