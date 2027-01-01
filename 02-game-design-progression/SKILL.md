---
name: roblox-game-design-progression
description: Shape Roblox core loops, player goals, station gates, pacing, and progression requirements.
---

# Game Design and Progression

## Workflow
1. Describe the minute-to-minute player action, its reward, and the reason to repeat it. Identify the first meaningful goal and where the loop changes.
2. Map the loop as action → feedback → reward → next goal. Mark every gate, currency source/sink, upgrade, reset, and social interaction.
3. Put station and upgrade requirements in one ordered table with stable IDs, units, and a source of each value. Never fill missing values by guess.
4. Validate the hard rule for every adjacent gate: `nextRequirement > previousRequirement`. Reject equal, decreasing, missing, or unit-mismatched requirements.
5. Check that each gate has an attainable intended route and that rewards do not bypass server validation or silently change saved data.
6. Play the first-session path and a later progression path; note waits, dead ends, unclear goals, and exploit shortcuts.

## Luau invariant
```luau
--!strict
for index = 2, #requirements do
	assert(requirements[index] > requirements[index - 1], "requirements must strictly increase")
end
```

Treat this as an invariant check, not a substitute for validating units and design intent. Record assumptions and test both new and existing progression data before changing a live curve.

## When to use / when not to use
Use for a new core loop, progression curve, station, rebirth/reset, quest gate, or a player path that feels stalled. Use the economy skill for currency equations and this skill for the player-facing order and reason those values exist. Do not tune a live economy from intuition alone or change stored progression as a “design cleanup” without a migration plan.

## Ordered design procedure
1. **Observe the current loop.** Trace what the player does, what state changes, what reward appears, and what unlocks. Review the actual UI and server handler. Record a current-session path and a later path; do not assume that an intended loop is the loop players experience.
2. **Name the promise.** Write one sentence for the player fantasy and one for the recurring action. If the action is not enjoyable before the reward, improve feedback or choice before multiplying rewards.
3. **Draw the loop.** Use `action → immediate feedback → earned reward → next goal → new choice`. Mark where other players, collection, skill, world travel, or reset systems create variety. Remove steps that are only repeated clicks with no decision or readable payoff.
4. **Build a progression table.** Store one row per gate: stable ID, order, requirement value, unit, reward, unlock, source/owner of the value, and whether the value is already live. Keep design values in one config; do not duplicate numbers in client text and server logic.
5. **Enforce station monotonicity.** Validate every adjacent requirement with `next > previous`. Use `number` only when all values fit exact numeric representation and are finite. If string/notation big numbers are used, compare parsed normalized values with a dedicated comparator, never lexicographic string order.
6. **Check attainability.** For each gate, identify the legitimate earning route, expected decision, likely failure, and a recovery path. Balance can be tuned in a simulator spreadsheet/calculator; retain the source design target and the assumptions behind it.
7. **Check resets and bypasses.** A rebirth, prestige, quest skip, paid shortcut, or group bonus must not accidentally skip an intended tutorial, duplicate a reward, or make a later station cheaper than an earlier one.
8. **Play the path.** Test first entry, first gate, a stuck state, a returning profile, and a late station. Record wait time and observed actions from the playtest instead of claiming a target was met without running it.
9. **Iterate one dimension.** Change a requirement, reward, or feedback element in isolation. Compare progression and comprehension before and after; keep rollback data if values are live.

## Station requirement validator
```luau
--!strict
export type StationRequirement = { read id: string, read requirement: number }

local function validateIncreasing(requirements: {StationRequirement}): (boolean, string?)
	for index = 1, #requirements do
		local current = requirements[index]
		if current.id == "" or current.requirement ~= current.requirement then
			return false, "invalid station id or NaN requirement"
		end
		if current.requirement < 0 or current.requirement == math.huge then
			return false, "requirement must be finite and non-negative"
		end
		if index > 1 and current.requirement <= requirements[index - 1].requirement then
			return false, "station requirements must strictly increase"
		end
	end
	return true
end
```
This checks ordered numeric requirements. If the source values exceed the exact integer range of Luau doubles, change the representation and comparator rather than silently accepting rounding.

## Design evidence sheet
Capture a player journey with columns `time/order`, `action`, `choice`, `cost`, `reward`, `next goal`, `server state`, and `confusion observed`. Time is measured in the playtest; no universal pacing target is assumed. If using a calculator, keep its config beside the design doc and check the final in-game values against the actual config module.

## Pitfalls
| Symptom | Cause | Fix |
|---|---|---|
| Station 4 costs less than station 3 | Requirements entered independently or sorted as text | Validate adjacent ordered values before load and in tests; reject equal/decreasing values |
| Players hit a gate with no clear next action | Gate has a number but no affordance/recovery | Show the next valid action, source of progress, and a route back to play |
| Every upgrade is “more income” | Loop has no meaningful choices | Add a different decision or world/system interaction only if it supports the fantasy |
| A reset erases progress unexpectedly | Reset policy was not modeled | List exactly what resets/persists and test a profile before migration |
| Pacing looks correct in a spreadsheet but not in game | UI, travel, cooldown, and server timing omitted | Validate the full player path in Studio and record actual times |
| Huge requirements compare incorrectly | Floating-point rounding or string order | Use an explicit big-number representation and tested comparator |

## Before you finish
- [ ] Core action and player promise are clear.
- [ ] All station requirements are sourced, use one unit, and strictly increase.
- [ ] Every gate has a legitimate route, next action, and recoverable failure state.
- [ ] Reset, quest, group, and paid paths preserve intended progression.
- [ ] Observed pacing comes from a real playtest or is marked `NOT TESTED`.

## Source files used
Adapted from `roblox-progression-design/SKILL.md`, `roblox-incremental-game-design/SKILL.md`, `roblox-quest-progression-systems/SKILL.md`, and `roblox-game-loop-design/SKILL.md`; the strict-increasing rule is Ronal’s project rule. Source location: `Roblox-AAA-Ultimate/skills`.
