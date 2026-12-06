# CLAUDE.md

Guidance for Claude Code sessions in this repository.

## What this is

A fork of Cataclysm: Dark Days Ahead that adds two-player co-op. It comes from
`busterbogheart/Cataclysm-DDA-multi` (player site: cddacoop.com), and this fork is
`Michael-J-Bass/Cataclysm-DDA-multi`. Almost all of the co-op code lives in
`src/mp_*.cpp` / `src/mp_*.h`. Everything else is upstream CDDA with small hooks
added where co-op needs them.

## Build

```bash
make -j"$(nproc)" TILES=1 SOUND=1 LINTJSON=0 PCH=0 cataclysm-tiles
```

- Drop `TILES=1 SOUND=1` for the curses build (`cataclysm`). Use `nproc` on Linux
  and `sysctl -n hw.logicalcpu` on macOS.
- A full build takes a long time. To check one changed file quickly:
  ```bash
  g++ -std=c++17 -Isrc -isystem src/third-party -isystem src/third-party/asio -fsyntax-only -Wall -Wextra src/mp_gamestate.cpp
  ```
  If you change a header, run the same check on the `.cpp` files that include it.
- Format with astyle (`.astylerc`, `make astyle`) when it is installed.
- Release and test builds run in GitHub Actions (`.github/workflows/release.yml`
  and `test-build.yml`).

## Running co-op

- `./cataclysm-tiles --host [--port 8080] [--password X]`: play while letting one
  other player join.
- `./cataclysm-tiles --server`: headless host.
- `./cataclysm-tiles --client host:port`: join a game.
- `./start-mp.sh` starts a host and a client on one machine (`host` or
  `client <ip>` for one side only). It picks the world and character from `save/`.
- `./mp-stack.sh` samples the main thread of each running instance. Use it on
  hangs instead of adding log lines. It uses the macOS `sample` tool.

## Logs

Each side writes `cdda-mp-server.log` (host) or `cdda-mp-client.log` (client) to
`$HOME`, or `%TEMP%` on Windows. A log rotates to `.log.1` at 8 MB. Every line starts
with `[cdda-mp]` and an uppercase tag (`CLI-PULP-REACQUIRE`, `HOST-PULP-APPLY`, ...).
Lines that would repeat every turn go through `mp_log_sampled` /
`mp_log_on_change` / `mp_log_every`. Set `CDDA_MP_LOG=verbose` to log everything.
Most co-op bugs are found by reading both players' logs side by side.

## Architecture in brief

- The host owns the world. The client mostly sends what it wants to do
  (`mp_intent.*`) and receives state. See `ARCHITECTURE.md` (the original design)
  and `doc/MP_INVENTORY_SYNC_DESIGN.md`. The code has moved past both, so trust
  the code when they disagree.
- `src/mp_gamestate.cpp` (~23k lines) is the core: snapshots, `build_tile_changes`
  / `apply_tile_changes`, and per-system sync. Networking is in `mp_server.*` and
  `mp_client_conn.*` (standalone Asio, newline-delimited JSON over TCP).
- **Ground item piles are applied by replacing the whole tile** (`i_clear` then
  `add_item`, in both the host and client apply paths). That destroys every
  `item_location` pointing into the pile. Any activity or UI that holds such a
  reference must point itself at the new items afterwards. See
  `pulp_activity_actor::mp_reacquire_corpses` and
  `butchery_activity_actor::mp_reacquire_corpses`. Open item UIs delay the
  replace (`mp_ui_holds_item_refs` / `mp_defer_item_apply`).
- A tile is re-sent whenever its serialized form changes, and that includes
  corpse rot and temperature, which tick about every 10 game minutes.

## Conventions

- Comments in the co-op code explain *why*, with the date and the log evidence
  for the change (e.g. "measured 2026-11-18 WAN: ..."). Keep that style.
- Put every co-op change behind a mode check or in `mp_*` files, so single-player
  behaviour stays as upstream wrote it.
- Don't put model names in commits, comments, or PRs.

## Bug workflow

1. File an issue with the co-op bug template (`.github/ISSUE_TEMPLATE/bug_report.yaml`).
   Issues are turned off on this fork until the owner turns them on in Settings →
   Features. Until then, record the bug in the commit message.
2. Find the cause in both players' logs and the code, and write it down with file:line.
3. Get the owner's OK on the cause and the fix before writing code.
4. Fix it, check that it compiles, and add a sampled log line under a new tag so
   the fix shows up in a real session's logs.
5. Commit on the session's branch and push. The owner tests it in a real co-op
   session.
