# Windhawk Calendar & Todo Live Overlay

> **Custom Windhawk mod** that renders a live calendar overlay on the Windows desktop, with an integrated todo list that updates automatically when `todo.txt` changes on disk.

The mod does not open a normal application window and does not appear in the taskbar. It runs as a transparent Direct2D/Direct3D layer over the desktop wallpaper.

## Features

- **Live calendar overlay** rendered directly on the desktop, with the current month grid and weekday headers.
- **Todo list panel** cached from `todo.txt`, rebuilt only when the file's modification time changes.
- **File-system watcher** for `todo.txt` so edits are picked up without restarting the mod.
- Configurable position, colors, font, and update interval via Windhawk's settings UI.
- Fully Direct3D 11 / Direct2D based, no GDI flicker.

## Tech Stack

`C++` · `Win32` · `Direct3D 11` · `Direct2D` · `Windows API` · `TypeScript` (deploy pipeline) · `GitHub Actions`

## Preview

| Calendar overlay | Todo list panel |
| :---: | :---: |
| ![Calendar overlay](docs/preview-1.png) | ![Todo list panel](docs/preview-2.png) |

## Files

| Path | Purpose |
| --- | --- |
| `mods/calendar-live-overlay.wh.cpp` | The full Windhawk mod source. Compile with the Windhawk compiler or load directly through the Windhawk app. |
| `scripts/compile_mod.py` | Helper to compile a `.wh.cpp` mod locally. |
| `scripts/archive_mod_images.py` | Helper used by the original Windhawk pipeline to archive mod screenshots. |
| `deploy.ts` / `modSourceUtils.ts` | TypeScript deploy pipeline. |
| `.github/workflows/` | CI for PR validation and mod compatibility checks. |

## Installation

1. Install [Windhawk](https://windhawk.net/).
2. Open Windhawk's **Mods** section, then **Advanced → Load a custom mod from file** and select `mods/calendar-live-overlay.wh.cpp`.

## Configuration

Open the mod's settings in Windhawk to configure:

- Calendar font, size, and color
- Todo list font, size, color, and background
- Position and padding of the overlay
- Path to `todo.txt` (defaults to a file under `%USERPROFILE%`)

## Project Structure

```
.
├── mods/
│   └── calendar-live-overlay.wh.cpp   # The mod
├── scripts/
│   ├── compile_mod.py
│   └── archive_mod_images.py
├── public/                             # Static assets for the docs site
├── changelog_override/                 # Manual changelog entries
├── .github/
│   ├── workflows/                      # CI: PR validation, mod compatibility
│   ├── ISSUE_TEMPLATE/
│   └── pull_request_template.md
├── deploy.ts                           # TypeScript deploy pipeline
├── modSourceUtils.ts
├── tsconfig.json
├── package.json
└── package-lock.json
```

## Development

The deployment pipeline is a small TypeScript app. To run it locally:

```sh
npm install
npm run deploy
```

See `deploy.ts` for the entry point and `modSourceUtils.ts` for shared helpers.

## Roadmap

- [ ] Click-through on transparent regions so the overlay doesn't intercept mouse events
- [ ] Configurable todo file path through the Windhawk settings UI
- [ ] Hotkey to toggle visibility
- [ ] Optional weather panel alongside the calendar

## Contributing

Issues and pull requests are welcome. For larger changes, please open an issue first to discuss what you'd like to change.

## License

The original Windhawk mod code in `mods/calendar-live-overlay.wh.cpp` is derived from the
upstream [ramensoftware/windhawk-mods](https://github.com/ramensoftware/windhawk-mods) project and is licensed under the
[MIT License](https://opensource.org/licenses/MIT). The todo-list extension in this repository is
provided under the same MIT terms unless otherwise noted in the file headers.

See [LICENSE](./LICENSE) for the full text.

## Credits

- Windhawk itself and the original calendar-live-overlay mod: [ramensoftware](https://github.com/ramensoftware)
- Todo-list overlay extension and project maintenance: [@saitejdot](https://github.com/saitejdot)

- //Hope this will help :)
