# Backlog

## Waits for Artyom

- **Server copy: mirror or drop.** Nothing in `/srv/projects/claude-limits` can be built
  or run on Linux; the copy exists for git and for reading. Next: decide whether it stays
  a mirror or the project lives only on GitHub and the Mac.

## Waits for a session

- **README states a 60 s refresh.** The code polls every 180 s with 5–15 min backoff since
  2026-06-07; `CLAUDE.md` now matches the code. Next: fix the two stale lines in `README.md`
  ("Refreshes every 60 seconds" and "Refresh interval (default 60s)").
- **README says the UI labels are Russian.** They are English. Next: drop that bullet from
  the Customizing section.
- **Two Cyrillic leftovers in the code.** `UsageClient.swift:26` returns the user-visible
  error string "плохой JSON"; `Usage.swift:5` has a Russian comment. Next: translate both.
- **No tests.** `Package.swift` has no test target. The only pure logic worth covering is
  the parsing in `UsageClient` (`window`, `number`, `date` with its fractional-seconds
  fallback). Next: decide whether a working-level tool gets a test target at all.
- **Stale build artefacts on the server.** `.build/` (arm64-apple-macosx) and
  `ClaudeLimits.app/` were copied from the Mac in June 2026; both are gitignored and
  unusable on Linux. Next: delete them from the server copy.
- **`Resources/AppIcon.icns` regeneration is undocumented.** `build.sh` only copies it;
  `tools/make_icon.swift` produces the PNG and `tools/AppIcon.iconset/` holds the sizes,
  but the step that turns the iconset into the `.icns` is not in any script. Next: add it
  to `build.sh` or write the command into `CLAUDE.md`.
