# History

Past decisions and why. Current instructions live in `CLAUDE.md`, open items in `docs/backlog.md`.

## Polling was slowed down because the endpoint rate-limits

The first version polled every 60 s and hit HTTP 429 on `/api/oauth/usage`. Two commits
on 2026-06-07 replaced it with a 180 s interval plus exponential backoff clamped to
5–15 min, honouring `Retry-After` when present. A 429 is treated as transient: the last
numbers stay on screen and the status line reports the wait in whole minutes instead of
an error. The data moves in percent over 5-hour and 7-day windows, so a slow poll loses
nothing.

## Ad-hoc codesign for keychain access

`build.sh` signs the assembled bundle with `codesign --force --sign -`. Without a stable
code identity macOS treats every rebuild as a new application and re-prompts for the
`Claude Code-credentials` keychain item.

## No own credentials

The app reuses the token the `claude` CLI already stores in the login keychain instead of
asking for one. Nothing leaves the machine except that single request to
`api.anthropic.com`, made with the user's own token. `.env` was added to `.gitignore` on
2026-08-28 during the server security audit as a precaution; the project has no `.env`.

## CLAUDE.md is not tracked

The repository is public under MIT, so `CLAUDE.md` is gitignored and stays on the machines
only. `tools/AppIcon.png` is ignored too — the checked-in artefacts are the iconset and
`Resources/AppIcon.icns`.

## Undocumented endpoint

`/api/oauth/usage` is the same endpoint Claude Code's own `/usage` panel calls. It is not
documented and can change or be removed; that risk was accepted and is stated in the
README caveats.

## Kept out of the archive sweep

On 2026-08-27 four projects were moved to `/srv/_legacy`. Artyom kept claude-limits and
trip-expenses alive at working level.
