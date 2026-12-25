# Security policy

## Scope

`v3in` is a defensive, offline scanner for HTTP captures saved as HAR or NDJSON. It reads one local file, applies a fixed set of rules for leaked secrets and weak HTTP security settings, and prints a report or opens a terminal UI.

It is not an interception proxy, a crawler, or an exploitation tool. It does not send requests, replay traffic, or modify the capture it reads.

## Offline-only design

- Scanning reads the capture through `std.sys.Fs` and writes the report to standard output (`run_scan` declares `needs { std.sys.Fs, std.sys.Stdio }`). It has no network capability, so it cannot open sockets or upload a capture.
- The interactive UI additionally uses standard I/O, terminal control and a clock for drawing and animation. Those capabilities still do not include network access.
- Input is opened with `read_regular_bounded_nofollow`. Symlinks and non-regular files are rejected, and files larger than the `--max-mb` limit (64 MiB by default) are refused.
- Secrets are redacted before anything is stored in a finding or written to output. Known secret patterns keep a short prefix followed by `...[redacted]`, sensitive query values become `[redacted]`, and cookie values are masked. The terminal UI applies the same redaction to URLs, headers and bodies, and strips control characters from captured text.
- The release binary links only against the C library.

Redaction covers the patterns and sensitive names that `v3in` knows about. Review a report before sharing it if the capture may contain secrets in other formats.

## Supported versions

| Version | Supported |
| ------- | --------- |
| 0.1.x   | Yes       |

## Reporting a vulnerability

Please do not open a public issue for a security problem.

Report it privately through GitHub Security Advisories on [ind4skylivey/v3in](https://github.com/ind4skylivey/v3in/security/advisories/new). Include the affected version, the steps to reproduce, and a minimal capture if one is needed. Use synthetic data only, and redact any real secret before attaching a file.

You should receive an acknowledgement within a few days. We will confirm the issue, prepare a fix, and credit you in the advisory unless you prefer to stay anonymous.
