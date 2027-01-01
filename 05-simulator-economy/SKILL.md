---
name: roblox-simulator-economy
description: Build server-owned simulator income, upgrade costs, offline rewards, and economy validation.
---

# Simulator Economy

## Workflow
1. Inventory every currency source, sink, multiplier, reset, and purchase. Give each one an owner and a unit.
2. Make formulas pure and deterministic, then call them from server-owned services. A client may display a quote but cannot grant or spend currency.
3. Define progression targets from the game's own design evidence. Do not invent pacing, prices, or offline caps; label missing inputs `UNVERIFIED`.
4. Use bounded integer-safe values and explicit rounding. Test zero, negative, boundary, large, and malformed inputs.
5. For offline rewards, clamp elapsed time to a configured maximum and handle a backwards clock as zero elapsed time. Source formula: `floor(min(away, maxHours * 3600) * rate * efficiency)`.
6. Save on a deliberate cadence and on leave, not for every click. Profile loss, retries, and duplicate requests must be considered.

## Purchase transaction
Validate player, item, price, ownership, and balance on the server; then mutate balance and grant exactly once. Return a result for UI feedback. Rate-limit request remotes. Test replay, concurrent requests, insufficient funds, and save failure before shipping.

## When to use / when not to use
Use for simulator, tycoon, idle, incremental, or upgrade economies: income, costs, buy-max, rebirth, offline rewards, number display, and paid random rewards. Use the data skill for profile loading/saving and the remote/security skill for rate limiting. Do not apply simulator curves blindly to a wave game, competitive reward loop, or a collection game whose value comes from play rather than steady income.

## Ordered economy procedure
1. **Inspect all writers.** Search for every currency/level mutation and remote; identify client-provided amounts, duplicate config values, and saved schema. Establish the authoritative server table.
2. **Create a pacing config.** For every upgrade record `baseCost`, `costGrowth`, effect, currency, and `maxLevel`. For rebirth record base requirement, requirement growth, and reset/retain rules. For offline income record server-derived rate, efficiency, and cap. Values must come from the game brief or a measured design source.
3. **Model before coding.** Source guidance gives starting ranges, explicitly not rules: repeatedly bought upgrades often use growth `1.07–1.15`; rare large upgrades `1.5–3`; first ten levels in the source default config took `3–10 s` each; example rebirth pacing ratio `1.2–1.5`; offline efficiency `0.25–0.5` with an `8–12 hour` cap. These are source examples only. Run a calculator on actual chosen values and review every wait/ratio.
4. **Implement pure math.** `price(level) = floor(baseCost * costGrowth ^ level)`. For buy-max, walk real floored prices until balance or cap; a closed-form log estimate can drift because prices are floored. Ensure base cost and growth are valid and finite.
5. **Validate the player request.** Accept an upgrade ID only, not amount/price. Check profile loaded, ID exists, level below max, price finite, and balance sufficient. Compute and mutate without yielding between check and spend.
6. **Handle money safely.** Reject negative, NaN, infinite, and fractional values where an integer is required. Luau doubles represent integers exactly only through `2^53` (about `9e15`); if the game can exceed about `1e15`, plan a mantissa/exponent or base-10 logarithm representation before precision loss becomes visible.
7. **Calculate offline income.** Save `os.time()` on the server. On join use `away = now - lastSeen`; missing/future timestamps pay zero. Clamp to the configured cap and use `floor(min(away, maxHours * 3600) * rate * efficiency)`.
8. **Connect persistence and UI.** Update in-memory server state first, save according to the data service, then replicate confirmed balance/level. Format numbers only for display; never parse display text back into a transaction.
9. **Verify adversarial paths.** Unknown ID, `0`, negative, `math.huge`, NaN, unaffordable, max level, two simultaneous purchases, disconnect during save, and reconnect. For a calculator-based project run its math tests and server/client playtest.

## Safer purchase handler
```luau
--!strict
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local BuyUpgrade = ReplicatedStorage.Remotes.BuyUpgrade :: RemoteEvent
local Config = require(ReplicatedStorage.Shared.EconomyConfig)
local sessions: {[Player]: {coins: number, levels: {[string]: number}}} = {}

BuyUpgrade.OnServerEvent:Connect(function(player: Player, upgradeId: unknown)
	if typeof(upgradeId) ~= "string" then return end
	local profile = sessions[player]
	local upgrade = Config.upgrades[upgradeId]
	if not profile or not upgrade then return end
	local level = profile.levels[upgradeId] or 0
	if level >= upgrade.maxLevel then return end
	local price = math.floor(upgrade.baseCost * upgrade.costGrowth ^ level)
	if price ~= price or price < 0 or price == math.huge then return end
	if profile.coins < price then return end
	profile.coins -= price
	profile.levels[upgradeId] = level + 1
	ReplicatedStorage.Remotes.EconomyChanged:FireClient(player, profile.coins, upgradeId, level + 1)
end)
```
The example omits session loading, rate limiting, multi-currency cost, and persistence; use the owning services. Keep the spend-and-grant block synchronous and idempotent.

## Number display
Choose suffix after rounding, not before: `999950` rounded to one decimal place at the K tier can become `1000.0K`; promote it to `1.0M`. Keep the underlying number numeric. For huge ranges, use tested big-number math and do not rely on floating-point comparisons after precision is lost.

## Pitfalls
| Symptom | Cause | Fix |
|---|---|---|
| Players receive unearned currency | Client sends amount/price or grants client-side | Send an ID; derive and grant entirely on server |
| Two purchases spend the same balance | Yield between check and mutation | Make validation/spend/grant one non-yielding server transaction |
| Rebirth time grows dramatically | Requirement curve outruns multiplier/income | Inspect successive wait ratios in calculator; tune curve from design evidence |
| Buy-max loops forever | Zero price, no max level, or uncapped loop | Require valid positive config and stop at balance or `maxLevel` |
| Offline rewards pay days | Client timestamp or no cap | Use server `os.time`, treat future/missing time as now, apply configured cap |
| HUD shows `1000.0K` | Suffix chosen before rounding | Round, test rollover, then choose suffix |
| Save contains NaN/infinity | Math overflow or divide-by-zero | Sanitize on load and before save; reject invalid transaction inputs |

## Before you finish
- [ ] Each source/sink and saved value has a single server owner.
- [ ] Formula config and UI values derive from the same source.
- [ ] Numeric inputs, offline time, max level, and simultaneous requests are tested.
- [ ] Chosen pacing numbers have provenance; example ranges are not presented as universal targets.
- [ ] Purchase/paid-random policy and player-specific restrictions are checked against current Creator Hub rules.

## Source files used
Adapted from `roblox-simulator-economy/SKILL.md`, `references/formulas.md`, `references/server-patterns.md`, `scripts/economy_math.luau`, and `scripts/test_economy_math.luau`; paid-random guidance comes from its dated version notes and must be rechecked before release. Source location: `Roblox-AAA-Ultimate/skills`.
