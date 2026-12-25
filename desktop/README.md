# v3in Desktop

Native GPU desktop frontend for `v3in`, built in [Blood](https://github.com/anomalyco/blood) (`0.0.23`) with `pkg/ui`, `pkg/ui.app`, and `pkg/motion`.

It shares the same offline scanning engine (`parser`, `rules`, `simd_scan`, `report`) as the root `v3in` CLI and terminal UI through the workspace, keeping all file reads bounded and all secrets redacted before rendering.

## Views

- **Traffic:** GPU-rendered risk oscilloscope, severity filter pills (`ALL`, `HIGH`, `MED`, `LOW`), `ORDER` / `RISK` sorting, scrollable request list, and a redacted inspector with rule findings, headers, and body excerpts.
- **Heatmap:** Per-family totals, rule matrix with gradient bars, severity spectrum bar, and per-host risk ring gauges. Clicking a rule or host opens Traffic filtered to that item.
- **Secrets:** Sealed redaction vault listing `SEC-*` leaks and high-risk cookie and CORS findings with masked previews and one-click jump to Traffic.

## Requirements (Linux)

- Blood `0.0.23`, `clang` (19+), and `lld`
- `wgpu-native` v29 (set `WGPU_NATIVE_DIR` if installed outside `/usr/local` or system library paths)
- A Vulkan driver/ICD
- Wayland or X11 (`libxcb`, `libxkbcommon`), FreeType, HarfBuzz, and Fontconfig

## Build & Run

Blood `0.0.23` passes `-fno-gnu-inline-asm` to the C compiler when building the Linux UI host, so build through the included wrapper script:

```sh
cd desktop
BLOOD_CC=$PWD/scripts/blood-cc blood build --release
./desktop ../examples/showcase.har
```

Optional flags:

- `--view traffic|heatmap|secrets` — open directly on a specific view
- `--lock-view` — ignore view-switching keys (useful for scripted captures)

## Keyboard & Mouse

- `j` / `k`, `↑` / `↓` — move selection
- `1` / `2` / `3` — switch between Traffic, Heatmap, and Secrets
- `[` / `]`, `Tab` — cycle views
- `s` — toggle `ORDER` / `RISK` sort
- `0` — show all severities
- `a` — reset active filters
- `q`, `Esc` — quit
- Mouse click on tabs, filter pills, rows, rule bars, host cards, and vault entries; mouse wheel scrolls lists or steps the oscilloscope cursor.

## License

All Rights Reserved — see [../LICENSE](../LICENSE). © 2026 S1b-Team.
