---
name: roblox-intake-planning
description: Turn a Roblox game request into a scoped brief, risks, milestones, and checks before changing a project.
---

# Intake and Planning

## Workflow
1. Restate the requested player-facing outcome, project/place, and deliverable. Separate required work from optional ideas.
2. Inspect the relevant place structure, scripts, current screen or asset, and existing conventions. Record what is unknown instead of assuming.
3. Identify affected roles: client, server, art, data, UI, operations. Route to only those specialist skills.
4. Write acceptance checks that can be observed: expected input, server result, saved result if applicable, failure behavior, and device context.
5. Split work into reversible milestones. Flag data migrations, paid tools, asset uploads, deletion, and publication as approval boundaries.
6. Keep dependencies and ownership explicit; do not invent an asset ID, budget, price, milestone estimate, or player metric.

## Brief template
```text
Outcome:
In scope:
Out of scope:
Project evidence inspected:
Unknowns (UNVERIFIED):
Acceptance checks:
Risks / approvals:
Milestones:
```

## Done
The request has a bounded implementation target and an observable check. If access to Studio or the project is missing, state the blocker and prepare work that does not depend on it.

## When to use / when not to use
Use this first for a new game, new genre, unclear feature, a project opened on a new workstation, or any task where environment or scope affects the solution. Reopen the brief when audience, platform, art direction, or working mode changes. Do not repeat the full interview for a small bug when the project brief already answers it; probe the code and ask only for a missing decision that changes implementation.

## Ordered intake procedure
1. **Probe before asking.** List project root files and instructions; locate `default.project.json`, `wally.toml`, `rokit.toml`, `AGENTS.md`, `docs/`, and the place/build entry point. Check Studio/MCP availability, source-control state, and installed tools without printing secrets. Example probes: `git status --short --branch`, `rojo --version`, `selene --version`, `stylua --version`, `lune --version`, `luau-lsp --version`, and `blender --version`. Do not install tools globally or inspect another project’s open Studio state.
2. **Separate facts from choices.** Facts come from files, settings, tool output, or a real playtest. Choices include genre, audience, camera, input targets, art source, and scope. Mark unknown facts `UNVERIFIED`; never phrase an assumption as something the project already does.
3. **Ask in small rounds.** Ask at most four questions at once. Start with what the player does repeatedly, genre/camera, audience, and platforms. Next ask multiplayer and scope. Ask art/cinematic questions only if visual work is in scope. Do not ask what a probe can answer.
4. **Record defaults, not guesses.** If the user says “just decide,” choose a reversible default, label it as a default, and put it in the brief. Do not infer player count, price, asset ownership, or paid tool willingness.
5. **Gate the build on requirements.** The upstream intake source marks Studio and a usable Studio MCP/project-access path as required for live place work; if missing, say what cannot be done and offer file-only work where safe. Git and local checks are recommended or optional by project. Do not treat access to a live place as permission to publish.
6. **Write acceptance checks.** Each check must identify input, expected server/client behavior, persistence if relevant, and failure result. For UI or art include the actual view/device; for economy include before/after values and boundary cases.
7. **Stage the work.** Plan a small vertical slice with one complete loop before expanding. Mark each step `Needs user` when it requires a key, paid service, upload, place permission, or production setting.
8. **Recheck the brief before implementation.** Compare the proposed change with the request and known project state. Ask a question only if its answer changes the implementation and no file/tool can establish it.

## Environment matrix
Keep environment notes in the project, never in chat with credential values:

| Capability | Evidence to record | Safe fallback |
|---|---|---|
| Studio/MCP | Connected state and target dev place identity | Write code/files for review; no claims about live runtime |
| Rojo or Script Sync | Tool version and sync state | Studio-only edit with export/diff plan |
| Luau tools | Actual versions and command availability | Use Studio analyzer and report gap |
| Blender | Version and batch/UI availability | Roblox-native primitives for static blockout |
| Open Cloud | Scope names only; never key text | User performs upload/publish manually |

The source intake skill says build work does not start until required access is available. Planning and a local design brief can continue while setup is pending.

## Example acceptance contract
```markdown
Feature: buy one station upgrade
- Given a loaded server profile and an owned station
- When the player requests a known upgrade ID
- Then the server derives price from config and atomically checks/spends/grants
- When the ID is unknown, balance insufficient, or request malformed
- Then no balance or level changes and the client receives a safe failure state
- Verify: one server-client playtest, duplicate request, rejoin/save, console output
```

## Pitfalls
| Symptom | Cause | Fix |
|---|---|---|
| Agent starts writing before seeing the place | Assumed file layout/tool access | Inspect the project and capability matrix first; identify the place and scripts actually in scope |
| User is asked questions answered by files | No probe phase | Search project config, scripts, and brief before asking |
| Setup becomes an endless checklist | Optional tools treated as blockers | Label required/recommended/optional; continue only work the available environment can verify |
| “Done” has no testable meaning | Acceptance criteria are subjective | Define a player action, observable result, and failure behavior before coding |
| Art direction is silently changed | Scope was not restated | Keep styling unchanged unless requested; get direction before a redesign |
| Secret appears in a report | Raw env/config output was printed | Report variable/scope presence only and redact values at source |

## Before you finish
- [ ] Brief distinguishes evidence, assumptions, and unresolved questions.
- [ ] Scope and acceptance checks match Ronal’s exact request.
- [ ] Tool/Studio access and project identity are recorded without secret values.
- [ ] Irreversible, paid, or public actions are marked for explicit approval.
- [ ] Handoff reports `CHANGED`, `TESTED`, and `NOT TESTED` accurately.

## Source files used
Adapted from `roblox-project-intake/SKILL.md`, especially its probe-first tool check, required/optional gate, staged questions, environment recording, and permission boundaries; corroborated by `create-roblox-game/SKILL.md` and `roblox-game-development-lifecycle/SKILL.md`. Source location: `Roblox-AAA-Ultimate/skills`.
