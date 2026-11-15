# Backlog

## Waits for Artyom

- **Server copy: mirror or drop.** Nothing here builds or runs on Linux. Next: decide whether it stays a
  mirror or the project lives only on GitHub and the Mac.

## Waits for a session

- **README states a 60 s refresh.** The code polls every 180 s with 5–15 min backoff. Next: fix
  "Refreshes every 60 seconds" and "Refresh interval (default 60s)" in `README.md`.
- **README says the UI labels are Russian.** They are English. Next: drop that bullet from Customizing.
- **Two Cyrillic leftovers in the code.** Error string "плохой JSON" (`UsageClient.swift:26`) and a
  comment in `Usage.swift:5`. Next: translate both.
- **No tests.** Only the parsing in `UsageClient` (`window`, `number`, `date` fallback) is worth covering.
  Next: decide whether a working-level tool gets a test target.
- **Stale build artefacts on the server.** `.build/` and `ClaudeLimits.app/` are macOS copies, gitignored
  and unusable here. Next: delete them.
- **`Resources/AppIcon.icns` regeneration is undocumented.** No script turns the iconset into `.icns`.
  Next: add the step to `build.sh` or write the command into `CLAUDE.md`.
