---
name: roblox-combat-game-feel
description: Design responsive combat with server-validated hits, cooldowns, readable feedback, and fair outcomes.
---

# Combat and Game Feel

## Workflow
1. Write the combat state and action contract: input, legal state, target rules, cooldown, cost, result, and interruption behavior.
2. Keep damage, hit confirmation, cooldown enforcement, and rewards authoritative on the server. The client can predict animation and non-authoritative anticipation.
3. Validate range, line of sight, target eligibility, timing, and request rate on the server. Never accept client-supplied damage or a claimed hit as fact.
4. Separate hit detection from effect presentation. Use server-owned outcomes to cue client animation, sound, camera response, and VFX.
5. Make windup, active window, recovery, impact, and failure legible. Tune only after observing real play; no universal timing constants are assumed.
6. Test latency, repeated input, target leaving range, respawn, interruption, and multiple attackers. Check that visuals do not imply a hit the server rejected.

## Contract example
`AttackRequest(attackId, targetId)` is a request, not a verdict. Server resolves the player's current state and target, checks the attack definition and cooldown, applies damage once, then emits a result event. Keep target IDs compact and validate them against current server state.

## When to use / when not to use
Use for melee, ranged, abilities, hit detection, damage, status effects, combat rewards, enemy hooks, or changes to hit/impact feedback. Do not use this as a substitute for a deterministic noncombat interaction (use the interaction/system owner), and do not let animation events become the authority for damage. Competitive movement or physics work may need the separate Server Authority review; do not enable that project-wide setting without approval.

## Ordered combat procedure
1. **Read the existing route.** Find input binding, attack definitions, remotes, damage service, enemy state, rewards, animations, and cooldown display. Trace one attack from input to confirmed result.
2. **Specify phases.** Define anticipation/windup, active hit window, impact, recovery, cancel conditions, and cooldown. Give enemy attacks visible tells and a counterplay window. All durations and ranges must be project-tuned values; do not invent a universal “Roblox” timing.
3. **Separate intent from outcome.** The client sends an action ID and optional aim/target candidate. The server looks up the attack, checks profile/character state, cooldown, stamina, team, distance, line of sight, target alive/eligible, and request rate.
4. **Resolve hits authoritatively.** Use a server raycast or server-side hitbox calculation from trusted character state. Avoid trusting client hitbox overlap. Define whether one attack can hit once per target or multiple targets, and track this in a short-lived server attack context.
5. **Apply state once.** Clamp/validate damage and modifiers from config, update health/status, award kill credit from server-confirmed contribution, then replicate the result. No yield between validation and mutation when a second request could race it.
6. **Present confirmed outcomes.** Use animation markers for cues such as impact timing, but resolve hit permission on the server. A marker can request or trigger presentation; it cannot grant damage. On miss, block, dodge, crit, or invalid request, give clear feedback without leaking exploit details.
7. **Model cleanup.** Cancel attack tasks when character changes, player leaves, target dies, or action is interrupted. Clear hit-target sets and disconnect marker/connections so old tracks cannot deal damage after respawn.
8. **Test adversarial states.** Run too-far, through-wall, wrong team, dead target, zero/negative/huge values, repeated remote, simultaneous attackers, respawn mid-swing, and high latency. Check server console and resulting health/credit.

## Combat config and request pattern
```luau
--!strict
type AttackDefinition = {range: number, cooldown: number, damage: number, maxTargets: number}
local ATTACKS: {[string]: AttackDefinition} = {
	-- Populate from this game's reviewed balance config; no universal values are assumed.
}
local lastUse: {[Player]: {[string]: number}} = {}

local function canAttack(player: Player, attackId: unknown, now: number): AttackDefinition?
	if typeof(attackId) ~= "string" then return nil end
	local attack = ATTACKS[attackId]
	if not attack then return nil end
	local times = lastUse[player]
	if not times then times = {}; lastUse[player] = times end
	local previous = times[attackId] or -math.huge
	if now - previous < attack.cooldown then return nil end
	times[attackId] = now
	return attack
end
```
This example only checks ID and cooldown. Production code must validate character state, rate limit, range/line-of-sight, attack config finiteness, and cleanup; do not use client time.

## Feedback layering
Build a cue sheet with columns `phase`, `gameplay event`, `animation`, `sound`, `VFX`, `camera`, and `server confirmation`. Keep one primary impact cue, then supporting layers. If every layer is bright, loud, or camera-shaking, remove layers before increasing volume/intensity. Coordinate with VFX/audio skills and capture at full speed in playtest; a still frame cannot show timing or readability.

## Pitfalls
| Symptom | Cause | Fix |
|---|---|---|
| Hits register through walls | Client sends target or overlap result without server LOS | Raycast/resolve from server-trusted origin and current target state |
| Damage repeats on one swing | Hit set is not scoped to attack instance | Track targets per attack context; clear it on end/cancel |
| Cooldown works only for honest players | Client timer is authoritative | Store server timestamps and check every request |
| Attack feels delayed although damage is valid | Client waits for server before any anticipation feedback | Predict animation/aim presentation, then reconcile only gameplay outcome from server |
| Enemy hit is unfair | Telegraph and active hit window are misaligned | Tie cue timing to configured attack phases and playtest at normal speed |
| Respawned player is hit by an old swing | Old task/marker connection survives character replacement | Cancel action token and disconnect/stop old tracks on lifecycle change |
| Kill credit is exploitable | Client reports who landed final hit | Track server-confirmed contribution and derive reward from it |

## Before you finish
- [ ] Attack phases, config units, and cancellation rules are explicit.
- [ ] Server validates state, cooldown, target, geometry, damage, and reward.
- [ ] Client presents intent and confirmed result, never a self-awarded hit.
- [ ] Combat remotes are rate-limited and malformed/repeated calls do not mutate state.
- [ ] Latency, interruption, respawn, and multiple attackers were playtested or listed `NOT TESTED`.

## Source files used
Adapted from `roblox-combat-systems/SKILL.md`, `roblox-anime-combat/SKILL.md`, and `roblox-animation-audio-feedback/SKILL.md`; remote trust rules are cross-checked with `roblox-secure-remotes/SKILL.md`. Source location: `Roblox-AAA-Ultimate/skills`.
