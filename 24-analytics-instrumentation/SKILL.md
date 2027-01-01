---
name: roblox-analytics-instrumentation
description: Instrument Roblox player journeys with stable event schemas, privacy boundaries, and useful funnel analysis.
---

# Analytics and Instrumentation

## When to use / when not to use
Use before implementing onboarding, progression, economy, shop, boss, social, event, retention, or monetization measurement. Use analytics to answer a product question, not to collect everything possible. Do not log sensitive/free-text data, treat a client event as proof of value transfer, or claim causation from a correlation.

## Ordered analytics procedure
1. **Write the question.** Example: “Where does a new player stop between spawn and first station?” State what decision a result would change. If no decision follows, omit the event.
2. **Define the funnel first.** Specify ordered steps, start condition, unique attempt/session ID, completion/failure, and who can enter each step. Source onboarding funnel steps are sequential and 1-based. Event names and payload schema should be stable and versioned.
3. **Choose server event type.** Use economy events for every currency source/sink, onboarding funnel for first-session steps, recurring funnel for repeated shop attempts, progression start/complete for level/path, and custom numeric events for anything else. Source skill says use the `Log*` family; `Fire*` analytics methods are deprecated.
4. **Emit at authoritative transition.** Log a purchase after server-confirmed transaction; use a source/sink event with exact amount and ending balance. Log reward/quest completion from server state, not a client button callback.
5. **Keep fields low-cardinality.** Use stable item/category IDs, not free text, user IDs, or large arbitrary tables. Custom Analytics event supports up to three custom fields in the source notes; verify API version.
6. **Validate instrumentation.** Check each event fires once, in correct order, with correct units and schema version. Confirm economy sources+sinks are all represented; partial logs make dashboard balance misleading.
7. **Choose evaluation.** Define a baseline cohort/date and success metric before any experiment. Source notes describe targeted configs/experiments at 14–60 days, up to two variants plus control, and Early Harm Detection updates every 5 minutes during first 24 hours. These dated details require current Creator Hub confirmation; do not run an experiment until criteria/sample plan are reviewed.
8. **Interpret carefully.** Segment by version/device/acquisition only when the data supports it. Check instrumentation changes before interpreting a sudden jump. Source notes warn discovery measurement pipeline changed in Oct 2026; historical trend discontinuity may be instrumentation rather than player behavior.
9. **Protect player data.** Keep analytics payload minimal and within Roblox policy. Never export credential-bearing logs or use unnecessary personal information. Document event retention and owner.
10. **Close the loop.** Present finding, uncertainty, and recommended next test. Change one economy/onboarding variable at a time and schedule measurement before release.

## AnalyticsService module pattern
```luau
--!strict
local AnalyticsService = game:GetService("AnalyticsService")
local Analytics = {}

function Analytics.coinsEarned(player: Player, amount: number, endingBalance: number, sourceId: string)
	AnalyticsService:LogEconomyEvent(
		player,
		Enum.AnalyticsEconomyFlowType.Source,
		"Coins",
		amount,
		endingBalance,
		Enum.AnalyticsEconomyTransactionType.Gameplay.Name,
		sourceId
	)
end

function Analytics.onboardingStep(player: Player, step: number, stepName: string)
	AnalyticsService:LogOnboardingFunnelStepEvent(player, step, stepName)
end

return table.freeze(Analytics)
```
Call only after authoritative state is known. Validate amount/balance/name and keep step indexes sequential. Don’t call a funnel step from both client and server.

## Feature config pattern
```luau
--!strict
local ConfigService = game:GetService("ConfigService")
local ok, snapshot = pcall(function()
	return ConfigService:GetConfigAsync()
end)

local function readNumber(key: string, fallback: number): number
	if not ok or not snapshot then return fallback end
	local value = snapshot:GetValue(key)
	return if typeof(value) == "number" then value else fallback
end

local bossHealth = readNumber("bossHealth", 500)
```
`500` is an example fallback from source notes, not a recommended health value. Always validate config bounds and have a safe local default. For targeted player experiments the source says use `GetConfigForPlayerAsync(player)`; `GetConfigAsync()` ignores targeting. Apply refresh at safe points such as between rounds.

## Metrics and questions
Use first-action timing (source QA starting window: 10–30 sec), onboarding completion, step-level dropoff, economy sources/sinks, upgrade wait, session duration, return cohorts (D1/D7/D30 where dashboard supports them), crash/FPS/memory, and purchase funnels only when they answer a defined question. Never invent targets or outside-game revenue/conversion data.

## Pitfalls
| Symptom | Cause | Fix |
|---|---|---|
| Economy dashboard balance is nonsense | Some sources/sinks were not logged or ending balance is stale | Log every authoritative flow with accurate ending balance |
| Funnel has impossible ordering | Client/server duplicates or step indexes drift | Emit once server-side with sequential 1-based steps and stable attempt ID |
| Experiment shows a win from one noisy metric | No baseline, target metric, or minimum effect | Define goal and detectable effect before launch; review uncertainty |
| Segment config never varies by player | `GetConfigAsync()` used for targeted experiment | Use `GetConfigForPlayerAsync(player)` and test control/variants |
| Live config corrupts economy | No fallback/bounds or immediate mid-transaction refresh | Validate defaults/range and apply updates at safe state boundary |
| Metric spike interpreted as retention gain | Instrumentation/schema/measurement pipeline changed | Check event version, dashboard definition, and release date first |

## Before you finish
- [ ] Every event answers a named decision question.
- [ ] Events are server-owned, versioned, bounded, and low-cardinality.
- [ ] Economy source/sink amounts and ending balances are accurate.
- [ ] Experiment baseline, metric, guardrail, and duration are reviewed.
- [ ] Results are described with uncertainty and no invented business numbers.

## Source files used
Adapted from `roblox-analytics-instrumentation/SKILL.md`, `roblox-analytics-liveops/SKILL.md`, `roblox-analytics-retention/SKILL.md`, and `roblox-monetisation-liveops/references/measurement.md`. Versioned experiment/config notes are dated and should be rechecked. Source location: `Roblox-AAA-Ultimate/skills`.

## Workflow
1. Start from a product question and decision. Define the event and outcome needed to answer it before adding instrumentation.
2. Create a versioned event schema with stable names, allowed fields, units, trigger, and owner. Exclude secrets and unnecessary personal data.
3. Emit events at the authoritative transition when possible. Do not trust a client event to prove a purchase, reward, or progression grant.
4. Separate exposure, attempt, success, failure, and completion. Include failure reasons from an approved bounded set, not arbitrary user text.
5. Validate event volume, missing fields, duplicate emission, and funnel ordering in a test environment.
6. Interpret metrics with cohort/time context and known instrumentation gaps. Never invent retention, conversion, or audience numbers.

## Review
Every event must have a question, owner, schema, retention/usage purpose, and removal rule. Prefer platform-supported analytics and current policy guidance. Treat a correlation as a clue, not proof of causation.
