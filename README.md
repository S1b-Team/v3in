# v3in

Offline scanner for HAR and NDJSON HTTP captures, with an interactive S1B Neon terminal UI.

`v3in` is a defensive tool written in [Blood](https://github.com/anomalyco/blood). It reads a saved capture, flags leaked secrets and weak HTTP security settings, and never talks to the network. It has zero external dependencies and uses no `std.Unsafe`.

![Heatmap view: rule matrix and risk by host](docs/screenshots/heatmap.png)

*Heatmap: hits per rule family with a distribution bar, plus a risk meter for every host.*

![Secrets view: redaction vault](docs/screenshots/secrets.png)

*Secrets: leaked tokens and high-risk cookie and CORS findings, redacted before display.*

![Traffic view: request list and inspector](docs/screenshots/traffic.png)

*Traffic: the request list, the risk oscilloscope, and an inspector with wrapped, redacted details.*

## Highlights

- **Capability boundary.** Scanning reads the capture through `std.sys.Fs` and writes the report to standard output. There is no network capability. Files are opened with `read_regular_bounded_nofollow`, so symlinks and non-regular files are rejected, and inputs above `--max-mb` (64 MiB by default) are refused.
- **SIMD secret pre-filter.** A `std.simd.u8x32` kernel scans 32 bytes at a time for the first byte of a known secret prefix (`eyJ`, `ghp_`, `github_pat_`, `AKIA`, Slack tokens, `sk_live_`, `Bearer `) before the exact matchers run.
- **Mandatory redaction.** Findings store a redacted URL and redacted evidence. Secrets keep a short prefix and end in `...[redacted]`; sensitive query values and cookie values are replaced with `[redacted]`. The terminal UI redacts URLs, headers and bodies the same way.
- **Three interactive views.**
  - **Traffic**: request list and inspector, with a two-row Braille risk oscilloscope and a live RGB border.
  - **Heatmap**: a matrix of the rule families and a risk breakdown per host. `Enter` jumps to Traffic filtered to that rule or host.
  - **Secrets**: a vault of `SEC-*` leaks and high-risk cookie and CORS findings, always redacted. `Enter` opens that entry in Traffic.
- **Mouse and keyboard.** Click tabs, rows and panes, and scroll with the wheel over the pane under the pointer. Animations can be paused with `a`.
- **CI-ready output.** `--json` prints a machine-readable report with no ANSI escapes. Exit codes are `0` when nothing is reported, `1` on an input or CLI error, and `2` when there are findings at or above the minimum severity.

## Rules

| Rule | Severity | What it flags |
| ---- | -------- | ------------- |
| `SEC-001` | High | Sensitive query parameter in the URL (`token`, `access_token`, `api_key`, `apikey`, `secret`, `password`, `passwd`, `jwt`, `auth`, `session`, `refresh_token`, `id_token`, `client_secret`) |
| `SEC-002` | High | JWT, GitHub token, AWS access key id, Slack token, Stripe secret key or Bearer token in the URL, a request or response header, or the response body |
| `HDR-001` | Med | Missing Content-Security-Policy, or a policy with `unsafe-inline`, `unsafe-eval`, or a `*` wildcard in `script-src` or `default-src` |
| `HDR-002` | Med | Missing `Strict-Transport-Security` on an HTTPS response with status 200-399 |
| `HDR-003` | Low | Missing `X-Content-Type-Options: nosniff`, or a value other than `nosniff`, on a 2xx response |
| `HDR-004` | Low | Missing `Referrer-Policy` on a 2xx response |
| `CKY-001` | High / Med | `Set-Cookie` with `SameSite=None` and no `Secure` (High); missing `HttpOnly`, or missing `Secure` on HTTPS (Med) |
| `CORS-001` | High | `Access-Control-Allow-Origin: *` together with `Access-Control-Allow-Credentials: true` |
| `CORS-002` | High | `Access-Control-Allow-Origin` reflects the request `Origin` while credentials are allowed |
| `INF-001` | Low | `X-Powered-By`, `X-AspNet-Version`, or a `Server` header that includes a version |

`Authorization` headers are skipped by `SEC-002`, because they are expected to carry credentials.

## Quick start

### Build

You need Blood 0.0.23, plus `clang` and `lld`.

```sh
git clone https://github.com/S1b-Team/v3in.git
cd v3in
blood build --release
```

This produces `./v3in`.

### Scan

```sh
./v3in scan examples/showcase.har
./v3in scan --json examples/showcase.har
./v3in scan --min-severity high examples/showcase.har
./v3in scan --no-color examples/api-gateway.ndjson
./v3in scan --json examples/api-gateway.ndjson
```

| Option | Meaning |
| ------ | ------- |
| `-j`, `--json` | Emit JSON instead of the text report |
| `--min-severity LEVEL` | Lowest severity to report: `low` (default), `med` or `high` |
| `--max-mb MB` | Reject files larger than this many MiB (default 64) |
| `--format FMT` | Input format: `auto` (default), `har` or `ndjson` |
| `--no-color` | Disable colors. `NO_COLOR` is honored as well, and colors are off when stdout is not a terminal |

`examples/showcase.har` has 14 requests and 26 findings across every rule. `examples/api-gateway.ndjson` has 8 requests in NDJSON. `examples/sample.har` is a smaller HAR with 2 requests.

### Terminal UI

```sh
./v3in tui examples/showcase.har
./v3in tui examples/api-gateway.ndjson
```

`v3in tui` accepts `--min-severity`, `--max-mb` and `--format`.

| Key | Action |
| --- | ------ |
| `j` / `k`, `↑` / `↓` | Move the selection, or scroll the inspector |
| `PgUp` / `PgDn` | Page up or down |
| `Ctrl-u` / `Ctrl-d` | Half page up or down |
| `g` / `G` | Jump to the top or bottom |
| `Tab`, `←` / `→` | Switch the focused pane |
| `1` / `2` / `3` | Show high, med and above, or all |
| `0` | Reset the filter and the search |
| `/` | Live search (`Enter` keeps it, `Esc` clears it) |
| `s` | Sort by capture order or by risk |
| `[` / `]`, `F1`-`F3`, `v` | Switch view: Traffic, Heatmap, Secrets |
| `Enter` | Jump from Heatmap or Secrets to Traffic |
| Mouse click | Select a tab, row or pane; click again to jump |
| Mouse wheel | Scroll the pane under the pointer |
| `a` | Toggle animations |
| `?` | Toggle help |
| `q`, `Ctrl-c` | Quit |

## Desktop UI (Vulkan)

An optional native GPU desktop frontend lives in [`desktop/`](desktop/README.md). It shares the same offline scanning engine through the Blood workspace (`workspace.blood`) and adds a Vulkan-rendered risk oscilloscope, host risk ring gauges, and a sealed secrets vault using `pkg/ui` and `pkg/motion`.

![v3in Vulkan Desktop UI showcase](docs/screenshots/v3in-showcase.gif)

*A 12-second tour of the Vulkan desktop UI: the Traffic risk oscilloscope, a Heatmap drill-down into Traffic, and the sealed Secrets vault.*

[Watch HD MP4 (1440×900, 30 fps)](docs/screenshots/v3in-showcase.mp4)

## Development

```sh
blood check --all-errors
blood lint
blood test
blood build --release
```

## Security

See [SECURITY.md](SECURITY.md) for the offline design and how to report a vulnerability.

## License

All Rights Reserved — see [LICENSE](LICENSE). © 2026 S1b-Team.
