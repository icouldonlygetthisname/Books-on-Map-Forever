# Books on map (Forever) — fork

Fork of EfkaBz/Books-on-Map-Forever (CurseForge "Books on Map Forever" by Daeler). `origin` is github.com/icouldonlygetthisname/Books-on-Map-Forever and `upstream` is EfkaBz. README.md describes the addon; its "About this fork" section lists the fork's changes.

## Rules

- Upstream has no licence (CurseForge says All Rights Reserved). This fork is a private working copy, never something the user releases as their own. Fixes go back to the author as PRs.
- Opening a PR on upstream is outward-facing: ask the user first.
- PRs on the fork always pass `--repo icouldonlygetthisname/Books-on-Map-Forever`, so `gh` doesn't pick upstream.
- Get updates with `git pull upstream main`, not the CurseForge app. The CurseForge copy was removed when the fork was made.

## Layout and deploy

The addon is the `Books_on_map_Forever` subfolder, not the repo root. Deploy that subfolder to `_forever_\Interface\AddOns\Books_on_map_Forever` with robocopy (without `.git`), after the usual newer-file check.

## Open items (as of 2026-11-04)

- PR #1 (`5139df0`) changed the minimap pins to redraw only when the position, facing, zoom or indoor state changes, plus once a second. Only `modules/MinimapPins.lua` was deployed. It hasn't been tested in game. Check that pins follow smoothly while walking or turning, that a collected book's pin disappears at once, and that the route step pin updates.
- PR #3 (`efb4017`) changed `UPDATE_EVERY` in `modules/MinimapPins.lua` from 0.05 to 0.2 (20 to 5 checks a second). It is merged but not deployed or tested. The user thinks 20/s is overkill but worries 5/s cuts too far. Watch for choppy pins while mounted at max zoom or with a rotating minimap. 0.1 is the fallback, as a follow-up PR on the fork only.

## Keeping this file out of upstream

This CLAUDE.md belongs to the fork only. Start every branch meant for an upstream PR from `upstream/main` (`git switch -c <name> upstream/main`), never from this fork's own branches, which carry this file. Before opening the PR, `git diff --stat upstream/main...<name>` must not list CLAUDE.md. A .gitignore can't do this: the file is tracked, so git ignores the ignore rule.
