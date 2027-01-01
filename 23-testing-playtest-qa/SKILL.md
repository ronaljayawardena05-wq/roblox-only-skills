---
name: roblox-testing-playtest-qa
description: Test Roblox Luau systems and player flows with targeted checks, multi-client Studio runs, and honest reports.
---

# Testing and Playtest QA

## Workflow
1. Turn acceptance criteria into a short test matrix: happy path, boundary, invalid input, failure/retry, lifecycle, and regression.
2. Run static analysis or unit tests available in the project. Keep tests focused on changed logic and preserve existing tooling.
3. Start Studio playtest for runtime changes. Use server plus multiple clients for remotes, ownership, replication, and multiplayer behavior.
4. Observe output and console. Check UI, sound, animation, saved state, and cleanup in the actual player flow.
5. Repeat on target input/device classes where the change affects them. If a device or Studio environment is unavailable, list it under `NOT TESTED`.
6. Capture reproducible steps, expected and observed results, and any issue left open.

## Required handoff
```text
CHANGED
- Paths and behavior changed.
TESTED
- Exact checks and observed results.
NOT TESTED
- Checks not run and why.
```

Never report a compile check as a playtest. Never claim success based on a mock when the real Roblox runtime was not exercised.

## When to use / when not to use
Use after any gameplay, UI, networking, data, asset import, lighting, audio, performance, or release-related change. Use unit tests for pure rules and Studio for runtime behavior. Do not call a lint/build a playtest or test against live player data. Do not run broad automated suites for a routine doc-only change unless requested or required by project instructions.

## Ordered QA procedure
1. **Freeze acceptance.** Read the issue/brief, project rules, relevant skill, and changed diff. Translate each criterion into a pass/fail observation with test setup and expected state.
2. **Pick smallest test layer.** Pure formula/schema → unit test; service interactions → integration/fake; Remote/replication/physics/UI → Studio; cross-client behavior → Server & Clients; device layout/input → emulator plus real device when possible.
3. **Check tools and place.** Confirm correct dev place, test data store, client/server mode, and actual tooling. Do not edit or publish live places as a test shortcut.
4. **Run static checks.** Use only configured tools (Luau analyzer, Selene, StyLua, Lune/Jest-Lua). Record exact versions/commands and fix relevant failures. Do not suppress unrelated diagnostics without explaining them.
5. **Run functional path.** Start Studio Play, exercise the complete player action, inspect server and client output, and read back authoritative state. For UI, inspect placement and click behavior; for VFX/audio/animation inspect full-speed cues; for data test a save/rejoin in an isolated test store.
6. **Run boundaries.** Add malformed, duplicate, max/min, not-owned, not-loaded, disconnect, respawn, and concurrent requests according to the change. Include multi-client test whenever trust, replication, party, or shared world state changes.
7. **Capture evidence.** Save screenshots/log excerpts only in approved project locations. Record device/preset, scenario, expected/observed result, and date. Do not include credentials or personal data.
8. **Recheck regression.** Run directly related existing test(s), then a short adjacent smoke path if the change crosses a module boundary. Stop when the relevant check passes; do not expand into unrelated suite work.
9. **Report honestly.** Use exact `CHANGED`, `TESTED`, `NOT TESTED` headings. State if runtime/Studio unavailable, if a manual device test remains, or if a fake’s limits matter.

## Test design for Roblox
- **Server/client authority:** send valid and malformed remote payloads; verify server balances/health/inventory and that one player cannot change another.
- **Data:** new profile, returning profile, corrupt fields, migration, lock conflict, failed load, retry, duplicate receipt, leaving during save, shutdown. The save-chaos source provides a fake store with error/throttle/delay/hang and transform retry faults; it does not emulate actual service budgets.
- **Map/streaming:** walk boundary out-and-back, test streamed object missing at first lookup, and confirm no stale client assumptions.
- **UI:** test idle and every modal/transient state, safe insets, keyboard, focus, and multiple viewport classes.
- **Performance:** reproduce the worst scenario and compare same capture, not a different camera or player count.

## Test names and values from source notes
The Playtest QA source uses first action within 10–30 seconds as a flow check, not a guaranteed retention outcome. The Roblox testing source documents Open Cloud Luau Execution tasks at about 5 tasks/min per key owner in its dated notes; verify current API rate limits before planning CI. Save chaos scenarios include 10 players/1,000 calls/5% errors and 20 players/30-second shutdown with 2-second calls; those are fake-test inputs, not platform limits.

## Pitfalls
| Symptom | Cause | Fix |
|---|---|---|
| Test passes but players still see failure | Only unit logic tested, no runtime integration | Exercise full Studio path and authoritative state |
| Save test overwrites actual progress | Test used production DataStore name | Use isolated test key/store and synthetic profile only |
| Multi-client bug is missed | Solo Play used for shared state | Use Server & Clients and test both players’ views/state |
| Test result cannot be reproduced | No setup, device, or expected result recorded | Capture exact scenario and environment |
| Playtest claim is unsupported | Only code/build check ran | Report compile/test separately; say runtime `NOT TESTED` |
| Flaky test hides race | Test assumes `UpdateAsync` transform executes once | Make transform pure and simulate retries/concurrency |

## Before you finish
- [ ] Every acceptance criterion has an explicit test or a listed gap.
- [ ] Relevant static and runtime checks are distinct.
- [ ] Test data/place is isolated from production.
- [ ] Console, server/client state, and changed player flow were inspected.
- [ ] Report contains truthful `CHANGED / TESTED / NOT TESTED` sections.

## Source files used
Adapted from `roblox-playtest-qa/SKILL.md`, `roblox-testing/SKILL.md`, `roblox-testing-and-ci/SKILL.md`, `roblox-mobile-playtest/SKILL.md`, and `roblox-save-chaos/SKILL.md`. Source location: `Roblox-AAA-Ultimate/skills`.
