---
name: roblox-security-remotes
description: Threat-model Roblox client/server boundaries and validate, rate-limit, and audit remotes.
---

# Security and Remotes

## Workflow
1. List every client-callable `RemoteEvent` and `RemoteFunction`, its payload, caller, side effect, and valuable state touched.
2. Treat all payload fields as untrusted. Validate type, shape, length, finite numeric values, bounds, ownership, current state, and target existence on the server.
3. Derive price, damage, rewards, distance, cooldown, and permissions from server definitions/state. Never accept a client-calculated outcome.
4. Add per-player rate limits to actions affecting economy, inventory, combat, placement, or persistence. Use a token bucket or equivalent with explicit capacity/refill from project evidence; do not invent a universal rate.
5. Make high-value operations idempotent and reject replay, stale state, and duplicate grants. Use `RemoteFunction` sparingly; don't block on long server work.
6. Fuzz malformed, oversized, repeated, out-of-order, and unauthorized payloads. Verify failures do not mutate state or leak private data.

## Security boundary
Never expose secrets in replicated storage, LocalScripts, logs, or client error messages. Log a compact reason and request context on the server. Consider platform-supported server authority only after checking project compatibility and obtaining approval for project-wide behavior changes.

## When to use / when not to use
Use whenever a client can request currency, inventory, damage, trading, movement, placement, teleport, reward, admin action, or any server mutation. Also review ProximityPrompts, ClickDetectors, DragDetectors, tools, and other client-triggerable entry points. Do not write exploit code against games you do not own; abuse tests are for Ronal’s dev place only. Do not punish or ban a player on one suspicious packet.

## Ordered remote procedure
1. **Inventory all remotes.** Record name, class, direction, creator, listener, payload, recipients, side effect, and state touched. Prefer one server-owned creation point for valuable remotes.
2. **Reject cheaply first.** Check type/shape, maximum string/table lengths, numeric finiteness, integer/range, and known IDs before expensive lookups. Validate table keys and avoid accepting arbitrary Instances/path strings.
3. **Validate context.** Confirm player is alive/in allowed state, owns the item, is in range, off cooldown, target eligible, and not already busy. Use injected `player`, never a client-supplied UserId to act on another player.
4. **Rate limit.** Keep per-player token buckets for action classes. Source platform note: client→server rate is about 500 requests/second per client, shared by remotes of the same type. That is a high platform throttle, not an acceptable game design rate. Pick a much tighter game-specific bucket from weapon/use-case needs and verify current docs.
5. **Lock then mutate.** No yield between a check and the valuable write it guards. Use a per-player busy/transaction token when needed. Make grant/spend/receipt actions idempotent. Compute server-owned damage, prices, reward, duration, and multiplier.
6. **Build outbound payloads.** Never forward raw caller args to `FireAllClients`. Create a fresh bounded payload from validated server state, filter recipients by interest, and measure fan-out bytes.
7. **Choose remote semantics.** Use reliable `RemoteEvent` for durable discrete request/result and acknowledge accepted/refused actions. `RemoteFunction` can yield/hang and should be rare; source hard rule says no `InvokeClient`. Use `UnreliableRemoteEvent` only for small, replaceable cosmetic data.
8. **Respect ordering/replication.** Remote events are not ordered relative to property/attribute replication, RemoteFunctions, or unreliable events. Include sequence numbers or bundle related state. A yielding handler may allow next handler to start first.
9. **Handle missing/streamed instances.** A remote Instance argument can arrive nil if the instance is not replicated/streamed at receiver. Send a stable ID and resolve it on server/arrival; never authorize by path string alone.
10. **Clean up.** Clear token bucket, busy flags, last-use timestamps, and subscriptions on `PlayerRemoving`. Avoid warning per bad packet; count bounded reasons and investigate patterns.
11. **Abuse-test in Studio.** Test malformed/oversized payloads, spam, replay, stale sequence, unauthorized ID, moved target, invalid prompt distance, and simultaneous requests. Verify state does not change on rejection.

## Token bucket pattern
```luau
--!strict
type Bucket = {tokens: number, updatedAt: number}
local buckets: {[Player]: Bucket} = {}
local function allowRequest(player: Player, now: number, capacity: number, refillPerSecond: number): boolean
	if capacity <= 0 or refillPerSecond <= 0 or capacity == math.huge or refillPerSecond == math.huge then return false end
	local bucket = buckets[player]
	if not bucket then
		bucket = {tokens = capacity, updatedAt = now}
		buckets[player] = bucket
	end
	local elapsed = math.max(0, now - bucket.updatedAt)
	bucket.tokens = math.min(capacity, bucket.tokens + elapsed * refillPerSecond)
	bucket.updatedAt = now
	if bucket.tokens < 1 then return false end
	bucket.tokens -= 1
	return true
end
```
The `capacity` and `refillPerSecond` arguments must come from reviewed per-action configuration; no universal threshold is claimed. Select rates per action and test burst behavior. Use server monotonic time and delete buckets on leave. One shared limiter for every action may starve unrelated requests; separate buckets by meaningful risk class.

## Remote review numbers and tolerances
Source notes (Creator docs as read Nov 2026) state UnreliableRemoteEvent payloads larger than 1,000 bytes are dropped; it can also drop when no listener is connected, congested, throttled, or out of order. Keep unreliable payloads small, sequenced, and replaceable. Source field examples for weapon validation use claimed eye vs head `6 studs + lag allowance`; hit point vs target `4 studs + target speed × 0.35 s`, capped at 60 studs; range +3 studs; cone +5° (25° melee); fire token bucket `1.15×` weapon rate, burst 3. These are one game’s examples and must be tuned to game physics/latency; a failed tolerance is a suspicion signal, not proof.

## Prompt and detector gotchas
Source security notes report `ProximityPrompt` properties can be changed by the client, and only `Triggered` gets a server distance check; validate enabled state, distance, alive state, cooldown, and ownership server-side. `ClickDetector` does not provide server distance checks; validate yourself. For `DragDetector`, clamp final server position. Never rely on prompt appearance or `Enabled` flag as authority.

## Pitfalls
| Symptom | Cause | Fix |
|---|---|---|
| Remote spam delays purchase confirmation | Reliable event exceeds platform throttle and queues | Enforce a much tighter game bucket before expensive work |
| Unreliable FX vanishes | Payload >1,000 bytes or congestion/listener absent | Keep under source cap with safety margin, sequence and tolerate loss |
| Duplicate reward on repeated click | No idempotency or check/write race | Add transaction key and no-yield atomic server mutation |
| Hat blocks headshot | Accessory is queryable | Set accessory `CanQuery=false` when appropriate and recheck hit validation |
| Prompt works through wall/from far away | Client-controlled prompt properties or missing custom checks | Verify server state, distance, LOS, and cooldown in handler |
| One false positive bans a player | Single tolerance violation treated as proof | Count suspicious signals, correlate, and avoid punishment from one packet |
| Remote echo exposes arbitrary arguments | Server forwards caller’s table | Build a fresh server payload and interest-filter recipients |

## Before you finish
- [ ] All remotes and client-triggered instances are inventoried.
- [ ] Handler validates type, value, context, rate, state, and idempotency.
- [ ] No client-supplied economic/combat outcome or raw argument relay exists.
- [ ] Unreliable data is loss-safe, small, and not valuable state.
- [ ] Abuse tests and remaining gaps are reported; production abuse tests were not run without permission.

## Source files used
Adapted from `roblox-secure-remotes/SKILL.md`, `roblox-networking/SKILL.md`, `roblox-security-economy/SKILL.md`, and `roblox-remote-fuzz/SKILL.md`. Rate/size values are dated Creator docs notes; tolerance numbers are one source project’s field examples, not universal anti-cheat thresholds. Source location: `Roblox-AAA-Ultimate/skills`.
