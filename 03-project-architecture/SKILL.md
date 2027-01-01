---
name: roblox-project-architecture
description: Design Roblox service boundaries, module APIs, script placement, and client-server responsibilities.
---

# Project Architecture

## Workflow
1. Trace the current call path and state ownership before moving code. List scripts, modules, remotes, data, and dependants.
2. Place authoritative rules and mutations in `ServerScriptService` or server-owned modules. Put shared pure types/configuration in `ReplicatedStorage`; client input, camera, local UI, and presentation stay client-side.
3. Group behavior by game vocabulary and valuable state. Prefer a deep service with a small contract over many pass-through wrappers.
4. Specify each module's inputs, outputs, errors, yielding behavior, side effects, and allowed execution side. Keep remote contracts explicit.
5. Refactor one seam at a time. Preserve compatibility or give a migration plan; do not rewrite unrelated modules.
6. Check dependency direction, cleanup on player removal, startup order, and streaming assumptions.

## Example layout
```text
ReplicatedStorage/Shared/{Types,Config,Remotes}
ServerScriptService/Services/{EconomyService,InventoryService}
StarterPlayer/StarterPlayerScripts/Controllers/{HudController,InputController}
```

Use actual project conventions if they differ. Avoid putting gameplay authority in `Workspace` scripts or exposing secrets in replicated modules. Report old/new responsibilities and any contract changes, then run targeted tests and a Studio playtest.

## When to use / when not to use
Use when adding a feature that crosses scripts, deciding where code/data belongs, splitting a large service, moving a remote, or reviewing project boundaries. Do not introduce a framework, dependency-injection layer, custom networking package, or folder rename for a small local fix. Existing conventions and actual Studio hierarchy override this example layout.

## Ordered architecture procedure
1. **Inventory before move.** Search all callers and listeners, read the full relevant scripts, inspect the Explorer hierarchy and project mapping, then write down who owns each state and which side can mutate it.
2. **Draw the flow.** Show client input → validated request → server rule → authoritative mutation → replicated result → client presentation. For read-only UI, identify a safe server snapshot/query path. Note every yield and every error branch.
3. **Define a narrow contract.** Write types and invariants before implementation: allowed caller, payload shape, response shape, error cases, idempotency, and whether a function may yield. A remote is part of the public module interface.
4. **Choose placement.** Server rules and persistence in `ServerScriptService`; shared pure types/config in `ReplicatedStorage`; local camera, input, and UI controllers under `StarterPlayer`; world scripts only for intentionally local instance behavior.
5. **Keep deep seams.** A service should own a valuable state transition end to end behind a small API. Inline pass-through modules. Avoid a generic `Manager` whose caller must know every implementation detail.
6. **Plan lifecycle.** Decide what starts once, what starts per player/character, and who cleans up. Handle players already present as well as future `PlayerAdded` events; cancel tasks and disconnect connections on removal.
7. **Migrate in slices.** Add the new API, update one caller group, verify, then remove the old path only with explicit authorization. No deleting old scripts under this pack’s rules.
8. **Verify boundaries.** Run static checks and a server plus client playtest. Inspect server/client logs and verify that one client cannot mutate another player’s state.

## Minimal service pattern
```luau
--!strict
local Players = game:GetService("Players")

local PlayerStateService = {}
local sessions: {[Player]: {coins: number}} = {}

function PlayerStateService.getCoins(player: Player): number?
	local session = sessions[player]
	return if session then session.coins else nil
end

local function removePlayer(player: Player)
	sessions[player] = nil
end

Players.PlayerRemoving:Connect(removePlayer)
return table.freeze(PlayerStateService)
```
This is a placement/lifecycle example, not a full profile loader. Do not expose the mutable session table; add load-failure, save, cleanup, and race handling in the owning data service.

## Remote contract review table
| Field | Required question |
|---|---|
| Caller | Which player may request it, and how is that verified? |
| Payload | Exact types, bounds, IDs, and maximum shape? |
| State | Which server-owned state changes? |
| Yield | Can this callback yield; can another request race it? |
| Result | How does the client learn confirmed success/failure? |
| Lifetime | What happens on leave, respawn, streaming, or shutdown? |
| Compatibility | Can old clients/data still talk to the new server? |

## Pitfalls
| Symptom | Cause | Fix |
|---|---|---|
| Three modules contain the same price | Config ownership unclear | Put authoritative config in one shared module and let server compute outcomes |
| `WaitForChild` hangs during startup | A child was assumed to exist but is runtime/streamed | Use a bounded/intentional await for late content; use direct lookup for guaranteed children |
| New architecture breaks unrelated systems | Broad file movement before call graph was known | Search callers and migrate one contract at a time |
| A module is hard to test | Hidden side effects at require time | Keep pure calculations separate from service lifecycle and engine effects |
| Player data survives a leave in memory | Per-player cleanup omitted | Own one cleanup path for PlayerRemoving and character replacement |
| Workspace scripts duplicate service logic | Responsibilities are scattered | Move orchestration into a service and keep instance scripts thin and intentional |

## Before you finish
- [ ] Ownership, call flow, and client/server placement are explicit.
- [ ] Remote/module contract includes types, errors, yields, and lifecycle.
- [ ] No old script was deleted and no unrelated architecture was migrated.
- [ ] Cleanup and reconnect/respawn behavior are checked.
- [ ] Server/client playtest evidence is reported honestly.

## Source files used
Adapted from `roblox-luau-architecture/SKILL.md`, `roblox-project-scaffold/SKILL.md`, and `roblox-server-authority/SKILL.md`. Source location: `Roblox-AAA-Ultimate/skills`.
