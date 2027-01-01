---
name: roblox-liveops-community
description: Plan Roblox events, updates, player communication, operational monitoring, and community response.
---

# Live Ops and Community

## Workflow
1. Define the player-facing goal, audience, start/end condition, reward rules, and owner for the event or update.
2. Check the current build, content, localization, time-zone display, moderation/policy needs, and rollback path before scheduling.
3. Make event state server-controlled and time handling explicit. Verify boundary behavior at start/end and on server restart.
4. Prepare truthful in-game copy, support response, incident escalation, and a fallback state. Do not promise unimplemented rewards or availability.
5. Observe health, errors, participation, and economy impact using defined analytics; compare against known baseline instead of guessed targets.
6. Close the event cleanly, grant eligible rewards once, archive the results, and record what to change next time.

## Operational safeguard
Do not remotely alter live content, message players, or schedule a public event unless explicitly requested and approved. Drafts and local checklists are safe; public actions are not.

## When to use / when not to use
Use for seasonal events, daily rewards, rotating shops, content updates, community messaging, roadmaps, re-engagement, and post-release monitoring. Use analytics to justify changes and release/update skills for implementation. Do not plan daily pressure or FOMO from guesses, punish absence, or promise an update before content is buildable.

## Ordered live-ops procedure
1. **Read the real state.** Inspect current roadmap, core loop, audience/platform, content remaining, known drop-off, previous events, economy, and existing schedule. Resume the first unchecked milestone unless Ronal redirects.
2. **Identify player need.** Use funnel/replay evidence to find where players stall, what repeats, or where content ends. If the loop is not proven fun, improve free play first; a shop cannot repair a weak loop.
3. **Write an event/update brief.** State player promise, entry/exit condition, event currency, earn/spend path, start/end UTC, content required, reward eligibility, persistence, localization, server owner, and rollback state.
4. **Sequence a buildable roadmap.** Source roadmap order: core action/reward loop → progression + save/load → social/return hooks → mobile UX/performance → fair monetization → content/events. Do not polish a later stage while the core loop fails.
5. **Make events server-timed.** Use server UTC (`os.time()`) and configured `eventStart`/`eventEnd`; clients display countdown from synchronized server time. Define boundaries at start/end, restart behavior, and missing config fallback. Preserve owned rewards after event ends; absence is never punished.
6. **Keep rewards fair.** Permanent power remains obtainable through normal play; limited-time rewards should be cosmetic or have a fair late-player route. Avoid false stock, fake discounts, restarting timers, shame, and prompts on join/death/failure/closing a window.
7. **Plan return hooks from value.** Source roadmap suggests Day 1 first goal/reward, Day 2 return reason, Day 3 meaningful content around 2–3 hours of play, and a Day 7 milestone visible from Day 1. Treat those as a planning example; validate audience and playtest, never promise outcomes.
8. **Prepare operations.** Define who flips config, what must be tested, what to monitor, how to disable the event, how to recover claims, and who responds to player reports. Use a config flag with a safe default for content toggles; check current `ConfigService` guidance.
9. **Communicate clearly.** Announce what changed, when it ends, what is earned/kept, and how to participate. Avoid misleading copy and notification spam. Use platform notification opt-in and current policy, not unsolicited private messaging.
10. **Measure and close.** Compare relevant cohorts/funnels and crash/performance signals to baseline. Document what was actually observed, rejected ideas, incidents, and next small test. Do not claim a retention increase without real analytics.

## UTC event-state pattern
```luau
--!strict
type EventWindow = {startUtc: number, endUtc: number}
local function isLive(window: EventWindow, nowUtc: number): boolean
	return nowUtc >= window.startUtc and nowUtc < window.endUtc
end

local function secondsRemaining(window: EventWindow, nowUtc: number): number
	return math.max(0, window.endUtc - nowUtc)
end
```
Use `os.time()` on the server for `nowUtc`. Validate `endUtc > startUtc` and configuration presence at load. UI countdown is display only; server gates event rewards.

## Roadmap record
```markdown
Milestone:
Player problem/evidence:
Player promise:
Scope and owner:
Acceptance checks:
Playtest setup:
Analytics question/events:
Risks and rollback:
Approval needed:
```

## Pitfalls
| Symptom | Cause | Fix |
|---|---|---|
| Event expires differently per server | Server/client local clocks or timezone parsing | Store UTC epoch boundaries; server authorizes, client displays synchronized countdown |
| Reward claim duplicated at boundary | No idempotent claim key | Store event ID + player claim once in authoritative profile |
| Players lose purchased/earned reward after event | Event state tied to ownership | Keep ownership persistent; only stop new event acquisition |
| Roadmap becomes an arbitrary calendar | Cadence not tied to player need/content capacity | Plan from observed stall/content end and state rollback/effort |
| Event currency breaks base economy | Unmodeled source/sink and expiry | Simulate flows and specify conversion/expiry before implementation |
| Notification feels coercive | Message designed for return pressure | Opt-in, meaningful, truthful, limited, and policy-checked |

## Before you finish
- [ ] Event addresses observed player need and has a buildable scope.
- [ ] Server owns UTC timing and one-time reward claims.
- [ ] Earn/spend, end-state, persistence, fallback, and rollback are specified.
- [ ] Player communication is truthful, opt-in where required, and not pressure-based.
- [ ] Roadmap claims use actual evidence; public action has explicit approval.

## Source files used
Adapted from `roblox-liveops-roadmap/SKILL.md`, `roblox-analytics-liveops/SKILL.md`, and `roblox-monetisation-liveops/SKILL.md` plus its `references/liveops.md`, `journeys.md`, and `diagnosis.md`. Source location: `Roblox-AAA-Ultimate/skills`.
