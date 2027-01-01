---
name: roblox-data-saving-recovery
description: Save and migrate Roblox player data safely with server-owned profiles, retries, and recovery checks.
---

# Data Saving and Recovery

## When to use / when not to use
Use for player profiles, inventories, currency, progression, autosaves, migrations, receipts, trading/gifting, save failures, and recovery. Use the economy/RNG skill to define transactions and the security skill for caller abuse. Do not add a second profile writer, call live DataStores from a chaos test, or turn a failed load into a blank profile that can overwrite real progress.

## Ordered persistence procedure
1. **Inventory every writer.** Search for `GetDataStore`, `GetAsync`, `SetAsync`, `UpdateAsync`, `IncrementAsync`, and `RemoveAsync`, plus all receipt/trade/admin grant paths. Source rule: one module owns player profile writes; other systems go through it and its lock.
2. **Use the project’s established session-lock library.** For new projects, prefer a maintained profile/session-lock package. If writing a custom service, document lock owner, token, expiry, retry, release, and recovery behavior. Never mix a library with direct writes that bypass its lock.
3. **Define outcomes.** Load returns `ready`, `locked`, or `failed`. A successful read returning `nil` is a new player; thrown/failed request is not. A profile that did not reach `ready` has no save path. Show a clear retry/leave path rather than writing defaults over stored data.
4. **Use `UpdateAsync` with lease fencing.** Do not `GetAsync` then `SetAsync` for mutable profiles. Inside the transform, verify session token and lease; reject a live owner; write new data and renew/release lease. Fence every write so a stale server cannot save after losing ownership. Never yield in the transform; Roblox may call it again. Pass `keyInfo:GetUserIds()` and `keyInfo:GetMetadata()` through to avoid dropping metadata.
5. **Wrap datastore calls.** Use `pcall`, bounded retries with exponential backoff and jitter, and no retry for permanent errors. Check `GetRequestBudgetForRequestType` before nonurgent bursts. Do not tight-loop after throttling. Keep retry policy separate from transformation logic.
6. **Stagger autosaves.** Save dirty profiles only and stagger players so all keys do not write in one instant. Source reference project used a 90-second lease renewed every 30 seconds, six claim attempts over 7.5 seconds, and autosave clamped to at most lease/3; these are measured examples, not universal settings.
7. **Save on leave and shutdown.** On `PlayerRemoving`, save and release lease. `BindToClose` should save active players in parallel, wait for in-flight leave saves, and obey the documented shutdown deadline. Source notes Roblox gives at most 30 seconds. Studio Stop behavior is not a faithful shutdown test; source saw roughly 25 seconds when holding BindToClose open.
8. **Version the schema.** Put a `Schema` integer on each profile and `CURRENT_SCHEMA` in code. Migrations are ordered, deterministic, non-yielding, and not retroactively edited after release. Refuse a newer schema the server cannot understand. Reconcile copied defaults per profile; never share a mutable default table. Store enums as names, arrays densely, and stable item IDs instead of indices.
9. **Bound profile size.** Measure `#HttpService:JSONEncode(profile)` in a safe test. Source docs cited 4,194,304 characters per key; this is dated/version-sensitive and should be confirmed. Cap growing inventory/history/receipt lists well before a hard platform ceiling.
10. **Make receipts atomic/idempotent.** Exactly one `MarketplaceService.ProcessReceipt` assignment. Add `PurchaseId` to the profile and grant in the same durable write. Return `PurchaseGranted` only after confirmed save; otherwise return `NotProcessedYet` for retry. Keep receipt list bounded and persistent through resets.
11. **Protect environments.** Studio must use a separate test key/store and never live player keys. Take a snapshot before a data-code release. Restore through the session-lock-aware service, not `SetAsync` while a player is online.
12. **Test failures using a fake.** Inject DataStore service, clock, and wait into save code. Test success, lock overlap, error/throttle, hanging call, crash before/after write, repeat transform, leave during purchase, shutdown, and migration. Never run these scenarios against real data.

## Fenced write pattern (transform only)
```luau
--!strict
type Profile = {Schema: number, Coins: number, LeaseOwner: string?, LeaseToken: string?, LeaseExpiresAt: number?}

local function makeTransform(token: string, now: number, leaseSeconds: number, snapshot: Profile)
	return function(current: Profile?, keyInfo: DataStoreKeyInfo?): Profile?
		local profile = current
		if not profile then return nil end
		if profile.LeaseToken ~= token then return nil end
		if profile.LeaseExpiresAt and profile.LeaseExpiresAt < now then return nil end
		local nextProfile = table.clone(snapshot)
		nextProfile.LeaseOwner = game.JobId
		nextProfile.LeaseToken = token
		nextProfile.LeaseExpiresAt = now + leaseSeconds
		return nextProfile, keyInfo and keyInfo:GetUserIds(), keyInfo and keyInfo:GetMetadata()
	end
end
```
This illustrates a non-yielding fenced transform and metadata pass-through, not a complete profile system. In production, the transform must handle first claim/new profile, schema migration, lease conflict response, key-info calling convention for the current API, and atomic update semantics correctly. Test transform retries because Roblox can invoke it more than once.

## Source-reported data limits and cautions
The local source notes (dated October 2026) cite a per-server write budget described as `60 + 40 per player per minute`, an experience-wide budget with conflicting source figures, a per-key throughput cap of about 4 MB/minute, and a 4,194,304-character key value cap. The same source explicitly disputes the experience budget base (300 vs 250 plus per-CCU) and an older “one write per key every 6 seconds” claim. Do not hard-code disputed quotas; verify current Creator Hub docs and leave headroom. The 30-second BindToClose deadline and 30-day superseded-version retention are also source/dated platform notes; verify current policy before recovery planning.

## Chaos scenarios and interpretation
Source test pack examples: `joinSaveLeave` uses one player and three sessions; `rejoinOtherServer` overlaps a slow server A save with server B join; `crashDuringAutosave` fails before/after write; `errorRate` uses 10 players, at least 1,000 calls, and 5% failures; `bindToClose` uses 20 players, 30 seconds, and 2-second calls. These are test scenario inputs, not Roblox service quotas. A fake can prove those scenarios and idempotency patterns only; it does not reproduce real request budgets, versions, ordered stores, or actual latency.

## Pitfalls
| Symptom | Cause | Fix |
|---|---|---|
| New player starts with zero after transient outage | Failed load treated as nil profile | Keep `failed` distinct from successful nil; no save path until ready |
| Two servers overwrite each other | No session lease or stale server not fenced | Use token-based lease inside UpdateAsync; reject stale owner saves |
| Progress disappears after deploy | Schema rollback/newer schema overwritten | Version profile, refuse unknown newer schema, snapshot before release |
| Purchase charged but item missing | Receipt acknowledged before durable grant | Record PurchaseId and grant in one write; only acknowledge after save succeeds |
| Player gets duplicate product | Receipt retry has no idempotency key | Check/store PurchaseId atomically with grant |
| UpdateAsync retries duplicate side effects | Transform sends events or mutates external state | Keep transform pure/non-yielding; do effects only after confirmed write once |
| Shutdown misses players | Sequential slow saves exceed deadline | Parallelize, bound work, await in-flight leave save, test fake close scenario |
| Studio test wipes live progress | API access uses production store | Separate names/credentials and never run test harness on live keys |

## Before you finish
- [ ] All write paths route through one session-locked owner.
- [ ] Load failure, lease conflict, and new profile are distinct.
- [ ] UpdateAsync transform is pure/non-yielding and metadata is preserved.
- [ ] Autosave, leave, shutdown, migration, and receipt idempotency are covered.
- [ ] Test store is isolated; current quotas are checked or marked `UNVERIFIED`.

## Source files used
Adapted from `roblox-datastore-safety/SKILL.md`, `roblox-player-data/SKILL.md`, `roblox-persistence-engineering/SKILL.md`, `roblox-save-chaos/SKILL.md`, and `roblox-datastore-safety`’s `04 Data and Persistence` notes referenced there. Dated/disputed limits are preserved with cautions, not asserted as current. Source location: `Roblox-AAA-Ultimate/skills`.

## Workflow
1. Define a versioned, serializable schema with defaults and explicit ownership. Store IDs and values, not Instances or client claims.
2. Load on the server and keep a single session owner for mutable player data. Prevent overlapping sessions or stale writes from replacing newer state.
3. Use `DataStoreService` APIs deliberately. For contested updates use `UpdateAsync` with a transform that can safely run again; do not yield inside the transform.
4. Handle load failure, throttling, leave, shutdown, and retry without corrupting a valid profile. Do not kick or reset data silently on a transient error.
5. Version migrations, make them deterministic and repeat-safe, and preserve a recoverable prior representation before changing shape.
6. Test new profile, returning profile, corrupt/missing fields, migration, concurrent session, failed request, duplicate action, and orderly leave.

## Save contract
Gameplay mutation happens server-side and updates the in-memory authoritative profile. Saving is a persistence operation, not a per-click transaction. Define when dirty state is flushed and what the player sees if the save cannot be confirmed.
