# Backlog
Reconciled: 2026-12-01

## Bugs

- README states a 60 s refresh, the code polls every 180 s with 5-15 min backoff; next: fix "Refreshes every 60 seconds"
  and "Refresh interval (default 60s)" in `README.md`.
- README says the UI labels are Russian, they are English; next: drop that bullet from Customizing.
- Two Cyrillic leftovers: error string "плохой JSON" (`UsageClient.swift:26`) and a comment in `Usage.swift:5`; next: translate both.

## Tasks

- (Artyom) Server copy: nothing here builds or runs on Linux; next: decide whether it stays a mirror or the project lives
  only on GitHub and the Mac.
- (Artyom) Stale build artefacts on the server: `.build/` and `ClaudeLimits.app/` are gitignored macOS copies; next: delete them
  on Artyom's yes.
- `Resources/AppIcon.icns` regeneration is undocumented (no script turns the iconset into `.icns`); next: add the step to
  `build.sh` or write the command into `CLAUDE.md`.

## Ideas

- Tests for the `UsageClient` parsing (`window`, `number`, `date` fallback), if a working-level tool gets a test target.
