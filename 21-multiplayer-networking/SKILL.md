---
name: roblox-multiplayer-networking
description: Design Roblox replication, streaming-safe references, matchmaking, and multiplayer lifecycle behavior.
---

# Multiplayer and Networking

## When to use / when not to use
Use for replication, streaming, client/server state handoff, parties, multi-place games, matchmaking, teleports, and server-authoritative movement. Use the security skill for every remote and data skill for profile handoff. Do not enable Server Authority, publish a new place, or change teleport permissions without explicit approval and a project compatibility check.

## Ordered multiplayer procedure
1. **Map state by owner.** For every datum mark server-only, replicated, client-predicted, or presentation-only. State authority is singular; client UI is never a second source of truth.
2. **Respect load order.** Client receives `ReplicatedFirst` before other services are guaranteed. Later PlayerScripts start after the rest of the game loads and initial ReplicatedStorage exists. In `Workspace` with StreamingEnabled, assume objects can appear/disappear; wait for actual runtime content or subscribe to lifecycle signals, not arbitrary `task.wait(1)`.
3. **Choose payload shape.** Use stable numeric/string IDs and small flat typed payloads. Avoid Instances for streamed/distant targets; they may arrive nil. Add sequence numbers where events can race attribute/property updates or unreliable messages.
4. **Separate discrete and continuous traffic.** Remotes carry discrete requests/results; high-frequency replaceable cosmetics may use an unreliable channel only when loss/out-of-order is harmless. Never send currency, inventory, damage, purchase, or stop-state as unreliable data.
5. **Design party lifecycle.** Server owns membership, leader, ready flags, destination, and match config. Recheck every member at launch and define cancel/partial departure behavior. Do not trust client-provided UserIds in a party payload.
6. **Prepare data handoff.** Save/end player session before teleport; destination should load through session lock. Put match parameters in a server-owned MemoryStore/DataStore entry keyed by server-created GUID, with expiry and access validation. Teleport data is not a trusted profile or secret channel.
7. **Teleport server-side.** Use `TeleportService:TeleportAsync(placeId, players, options)` and handle transient failure after the call returns. Retry only the affected players with bounded retries and a user-visible fallback; do not loop forever or invent place IDs.
8. **Test in Studio and live-like context.** Source teleport skill says `TeleportAsync` works in Studio Test/Team Test for supported flows; verify current limitations. Test leaving party, destination full/error, lost ticket, data lock overlap, reconnect, and every expected player arrival.
9. **Evaluate Server Authority separately.** If `Workspace.AuthorityMode == Server`, source notes also enable StreamingEnabled, Deferred signal behavior, fixed simulation, next-generation replication, and Input Action System. In `BindToSimulation`, do not yield; do not destroy/reparent; predicted attribute writes must occur inside bound functions. Visual effects stay outside the simulation. Check current API docs first.
10. **Measure traffic.** One message sent to all clients multiplies bytes by recipients. Track encoded bytes and event frequency. Source networking notes say unreliable payloads over 1,000 bytes are dropped and client→server throttle is about 500 requests/sec per client shared by remote type; those are dated platform notes, not design targets.

## Server teleport skeleton
```luau
--!strict
local TeleportService = game:GetService("TeleportService")
local function sendParty(placeId: number, party: {Player}, accessCode: string)
	local options = Instance.new("TeleportOptions")
	options.ReservedServerAccessCode = accessCode
	local ok, result = pcall(function()
		return TeleportService:TeleportAsync(placeId, party, options)
	end)
	if not ok then return false, result end
	return true, result
end
```
The place ID/access code must be real approved project data. This pattern catches only call failure; production also handles `TeleportInitFailed`, per-player retry state, party consistency, and destination handoff. Never put secrets in teleport data.

## Streaming and replication rules
- Use client direct indexing only for service contents guaranteed by the documented load stage. For runtime objects, subscribe to `ChildAdded`/streaming lifecycle or use bounded waits.
- Keep authoritative world state on server and render available client instances opportunistically.
- RemoteEvent delivery order is not universal across remotes/property replication; sequence or bundle related snapshots.
- With Server Authority, source notes report attribute replication limits of the first 64 attributes on an instance, names up to 50 characters, string values up to 50 characters. Verify these current engine constraints before schema design.

## Pitfalls
| Symptom | Cause | Fix |
|---|---|---|
| Client indexes nil distant door/enemy | Streaming removed it | Handle stream-in/out and resolve stable server ID |
| Match server starts with stale profile | Teleport happened before session save/release | End/save session before destination handoff; load with session lock |
| Party splits on teleport | Only leader was validated or partial failure ignored | Server validates full party and handles per-player failures |
| Unreliable state occasionally missing | Dropped/out of order by design | Use reliable event for state; sequence only disposable cosmetics |
| Server Authority callback errors | Yield, Destroy, or reparent inside simulation | Record intent and perform side effect outside bound callback |
| Two clients disagree after remote | Event and property replication raced | Bundle a snapshot or sequence/ack the state |

## Before you finish
- [ ] State owners and payload contracts are explicit.
- [ ] Streaming and lifecycle cases are handled without assuming instances exist.
- [ ] Party/data/teleport operations are server-owned and failure-safe.
- [ ] Current API/limits are verified before relying on dated notes.
- [ ] Multiplayer Studio tests cover multiple clients and a failed/rejoining path.

## Source files used
Adapted from `roblox-networking/SKILL.md`, `roblox-replication/SKILL.md`, `roblox-streaming-safe/SKILL.md`, `roblox-teleport-matchmaking/SKILL.md`, and `roblox-server-authority/SKILL.md`. Source location: `Roblox-AAA-Ultimate/skills`.

## Workflow
1. Mark each state as server-owned, replicated, locally predicted, or presentation-only. Keep replicated payloads minimal and typed.
2. Use remotes for discrete requests/results and the project's approved networking layer. Keep high-frequency simulation out of chatty event loops.
3. When streaming is enabled, never assume a distant client has an instance. Use stable compact IDs or supported `InstanceHandle` patterns for references.
4. Design player join/leave, character replacement, ownership transfer, party membership, and reconnect as explicit lifecycle events.
5. For matchmaking/teleports, validate party membership and destination server-side; handle throttling, failure, and partial party results. Do not fabricate place IDs.
6. Test with multiple clients, latency, disconnects, streamed-out targets, and concurrent changes. Compare server and client state after each flow.

## Server Authority note
If `Workspace.AuthorityMode` is `Server`, check current Creator Hub docs and project settings. Source notes describe fixed simulation, streaming, deferred signals, and shared simulation functions; bound simulation functions must not yield, destroy, or reparent instances. Treat exact engine limits as version-sensitive and verify before relying on them.
