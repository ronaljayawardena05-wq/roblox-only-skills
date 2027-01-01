---
name: roblox-rng-collection-inventory
description: Implement weighted random rewards, collectible ownership, inventory operations, and duplicate handling.
---

# RNG, Collection, and Inventory

## Workflow
1. Define a stable reward table with item IDs, rarity labels, weights, grant rules, duplicate behavior, and version. Do not invent paid odds or asset IDs.
2. Validate that weights are finite, nonnegative, and sum to a positive total. Keep reward selection and ownership grants on the server.
3. Use a server-selected roll and log enough structured context to investigate a disputed grant without exposing secrets.
4. Make grants idempotent: a retry must not award the same transaction twice. Validate capacity, stacking, equip state, and ownership before mutation.
5. Persist compact identifiers and counts, not live `Instance` references. Rebuild presentation from authoritative saved data.
6. Test empty tables, zero weights, invalid IDs, duplicate grants, full inventory, reconnects, and two simultaneous requests.

## Weighted pick
```luau
--!strict
local function chooseIndex(weights: {number}, roll: number): number?
	local total = 0
	for _, weight in weights do
		if weight < 0 then return nil end
		total += weight
	end
	if total <= 0 or roll < 0 or roll >= total then return nil end
	for index, weight in weights do
		roll -= weight
		if roll < 0 then return index end
	end
	return nil
end
```

The caller must generate `roll` on the trusted server and validate every table entry before selection.

## When to use / when not to use
Use for loot, eggs, crates, mutations, rare drops, collectibles, inventory, collection books, trading eligibility, pity, and reveal presentation. For a paid random item, also use the economy and monetization skills and verify current policy. Do not use RNG where the player expects a deterministic purchase or a guaranteed quest reward; use a fixed grant instead.

## Ordered roll procedure
1. **Version the table.** Give each table a stable key and version. Each outcome has a real item ID, positive/zero weight, display metadata, duplicate rule, and grant rule. Keep weights/data in one module; no IDs are invented.
2. **Validate before use.** Reject an empty table, non-finite/negative weights, duplicate IDs, missing item definitions, or total weight `<= 0`. Filter outcomes the player cannot receive (for example, already-owned one-time items) before showing odds and before rolling.
3. **Choose server RNG.** Create/use a server-side `Random` object and draw one number in `[0,total)`. Never accept client-supplied seed, roll, result, rarity, or item ID. Do not use `math.random` on a LocalScript to decide ownership.
4. **Apply modifiers once.** Compute effective weights after luck/pity and record which rules changed them. Do not secretly reroll. A threshold rule must define whether it forces a tier or merely boosts weight, when it increments, and when it resets.
5. **Roll and grant atomically.** Select outcome, check inventory capacity/duplicate rule, update authoritative ownership and pity, then record the transaction/version. Retries must not grant twice. If grant fails, do not tell the player the roll was awarded.
6. **Present confirmed result.** Client can show “rolling” while server resolves, but reveal only the server-confirmed item. Animation skip changes presentation only, never the result.
7. **Persist compact state.** Save stable item IDs/counts, table version where useful, and pity counters. Do not save Instances or trust a client collection snapshot.
8. **Simulate and inspect.** Source RNG skill recommends `1e6` sample rolls and alerting if drift exceeds `1%`; treat those as source recommendations, not engine limits. Compare observed counts to expected probabilities and test deterministic edge cases separately.

## Server roll module pattern
```luau
--!strict
export type Outcome = { read id: string, read weight: number }
local function pickWeighted(outcomes: {Outcome}, rng: Random): string?
	local total = 0
	for _, outcome in outcomes do
		if outcome.id == "" or outcome.weight < 0 or outcome.weight ~= outcome.weight then return nil end
		total += outcome.weight
	end
	if total <= 0 or total == math.huge then return nil end
	local remaining = rng:NextNumber() * total
	for _, outcome in outcomes do
		remaining -= outcome.weight
		if remaining < 0 then return outcome.id end
	end
	return nil
end
```
Call this from a rate-limited server handler with a prefiltered validated table. Validate `math.huge` and negative infinity too in production config validation. If outcome order must be reproducible for audits, sort by stable ID before iteration; never depend on unordered dictionary iteration.

## Pity and mutation design
Store a per-player counter for the exact pity category. Increment only on a completed roll; reset only when the specified outcome occurs. Define precedence if multiple pity tiers exist. For mutation rolls, specify whether mutation chance is independent, conditional on base item, or part of a combined table; test the resulting joint odds. A cap on stacked multipliers must be explicit in config and applied on the server.

## Odds and paid random items
Use the same filtered, modified outcome list for odds display and server selection. If the paid-item rules apply, expose all outcomes and actual odds before purchase, include numeric modifiers such as luck/pity, and handle player-specific restrictions. Exact obligations can change; check Creator Hub/PolicyService documentation at implementation time. Do not claim compliance from this skill alone.

## Inventory transaction review
Before grant, check ownership, stack maximum, slot capacity, equip constraints, and duplicate outcome behavior. Trading must revalidate both players and item ownership server-side. Collection UI is a view over confirmed inventory state; optimistic visuals must reconcile on failure. Cross-server rare announcements are optional and should not be mistaken for a durable item record.

## Pitfalls
| Symptom | Cause | Fix |
|---|---|---|
| Displayed odds differ from result distribution | UI and server use separate tables/modifiers | Derive both from the same filtered config and test probabilities |
| Random outcomes never appear | Total is zero, invalid weights, or a bad boundary comparison | Validate total and use cumulative subtraction with `remaining < 0` |
| Client can choose a rare item | Result or seed trusted from client | Server owns RNG and item grant; client sends intent only |
| Pity fires one roll early/late | Counter increment/reset order undefined | Define order in tests and test threshold-1, threshold, and post-hit values |
| Duplicate reward after retry | Grant is not idempotent | Assign a transaction key and persist/reconcile once-only completion |
| Collection page shows stale ownership | UI changed before server confirmation | Render authoritative update and revert pending state on failure |
| Common-drop announcements flood chat | Every result broadcasts globally | Announce only explicitly configured rarity events and respect policy |

## Before you finish
- [ ] Table has real IDs, version, valid weights, and an explicit duplicate/capacity rule.
- [ ] Roll, pity, ownership, and grant are server-authoritative and retry-safe.
- [ ] Odds and actual roll use the same player-filtered modified table.
- [ ] Simulation tests include edge cases and source-recommended large sample where practical.
- [ ] Paid/random policy and any trading restrictions are checked against current docs.

## Source files used
Adapted from `roblox-rng-engineering/SKILL.md`, `roblox-collection-systems/SKILL.md`, `roblox-inventory-system/SKILL.md`, and `roblox-simulator-economy/SKILL.md` (paid-random-item implementation notes). Source location: `Roblox-AAA-Ultimate/skills`.
