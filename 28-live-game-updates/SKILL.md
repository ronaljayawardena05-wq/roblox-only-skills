---
name: roblox-live-game-updates
description: Make compatible Roblox live-game changes with schema care, staged verification, monitoring, and rollback planning.
---

# Live Game Updates

## When to use / when not to use
Use for balance/content changes to an existing live Roblox game, schema migration, remote/API contract update, event config, staged rollout, or rollback planning. For a one-off local edit not intended for release, use the relevant specialist and test locally. Do not release a live update without Ronal’s explicit approval or use code rollback alone to undo persisted grants/data.

## Ordered update procedure
1. **Record current production state.** Identify live place/version, source-control revision, current schema, active configs, client/server compatibility, products/assets, known incidents, and dashboard baseline. No guesses; missing state is `UNVERIFIED`.
2. **Scope the delta.** List changed behavior, affected profiles, network payloads, analytics events, assets, and supported clients. Search every caller/writer and identify old/new data compatibility.
3. **Classify data risk.** No schema change → preserve old shape. Additive compatible field → default/reconcile per profile. Breaking change → versioned migration, deterministic transform, snapshot, and new-schema refusal by old server. Never change user key derivation.
4. **Plan forward/rollback compatibility.** State which server versions can read/write each schema. If rollback would destroy fields or let an old server overwrite newer data, block release until a guard/forward repair path exists. Record what cannot be undone (currency grants, receipts, trades, external messages).
5. **Build behind a controlled switch if suitable.** Use a server config flag or staged availability for risky content; validate default-on/off behavior and safe fallback. Don’t apply a config refresh mid-transaction. Experiments/configs need current service docs and explicit approval for production changes.
6. **Test candidate in isolated place.** Unit/integration checks, multi-client flow, old and new profile, network version, device coverage, and failure/retry. Data tests never use production keys.
7. **Prepare operational evidence.** Write what to monitor (errors, crashes, FPS/memory, funnel, save/receipt outcomes), observation window from project requirements, rollback owner, and action triggers. Do not invent numeric alert thresholds.
8. **Ask before release.** Present exact candidate, migration, rollback, blockers, and scope. Wait for explicit approval before publication, server restart, production flag flip, or player-facing announcement.
9. **Verify after approved release.** Read back deployed version/config, test a live client, save/rejoin, assets, and transaction path when approved. Watch actual dashboards/logs and compare against baseline.
10. **Rollback deliberately.** Follow the data-aware plan. Restore code only if schema-compatible; otherwise use a forward fix/migration. Preserve ownership and durable receipts. Record the final observed state.

## Change compatibility table
| Change | Compatibility question | Minimum check |
|---|---|---|
| Luau module/API | Do current clients/callers expect old shape? | Search callers, strict check, runtime path |
| Remote payload | Can old server/client send/receive it? | Multi-client version/sequence test |
| Profile schema | Can old/new server read and write safely? | Migration fixtures, session lock, rollback test |
| Asset | Do placed instances reference actual owner/version? | Candidate and live load check after approval |
| Balance/config | Is fallback safe and bounded? | Default, invalid/missing config, player flow |
| Event window | Do UTC boundaries and claims remain idempotent? | Start/end/restart/rejoin tests |

## Safe update record
```markdown
Current version/schema:
Candidate version/schema:
Changed contracts:
Migration and snapshot:
Test place/results:
Compatibility / rollback boundary:
Monitoring evidence:
Approval state:
```

## Pitfalls
| Symptom | Cause | Fix |
|---|---|---|
| Reverted code wipes fields | Old build saves a newer schema it cannot read | Refuse newer schema and document rollback floor |
| Feature flag differs across servers | Config refresh has no boundary/default | Safe default and apply on a defined server transition |
| Old client sends malformed new payload | Contract changed without compatibility | Validate/version payload and keep explicit fallback |
| Player gets duplicate event reward on rejoin | Claim was memory-only | Persist event/player claim idempotently with reward |
| “Rollback” loses purchase grant | Transaction is durable but rollback only restored code | Preserve receipt/ownership and use forward data repair |
| Update appears successful but is not serving | Saved/deployed version not verified | Read back live version and check a real client |

## Before you finish
- [ ] Current/candidate version, schema, and contracts are recorded.
- [ ] Migration and rollback data safety are explicit.
- [ ] Tests cover old/new data, retries, and supported clients.
- [ ] Live monitoring uses real baselines and actual thresholds.
- [ ] Production release/config/announcement has explicit approval and verified result.

## Source files used
Adapted from `roblox-release-operations/SKILL.md`, `roblox-release-automation/SKILL.md`, `roblox-datastore-safety/SKILL.md`, `roblox-save-chaos/SKILL.md`, and `roblox-liveops-roadmap/SKILL.md`. Source location: `Roblox-AAA-Ultimate/skills`.

## Workflow
1. Identify current live behavior, affected scripts/data/assets, active sessions, and compatibility constraints. Preserve old scripts and versions.
2. Make a minimal change behind an explicit configuration or compatible interface where appropriate. Avoid changing saved keys or schema without a migration plan.
3. Test old and new data, reconnects, concurrent sessions, and the exact player flow. Confirm an old client cannot corrupt new server state.
4. Prepare rollback steps that restore behavior and account for data already written. A code rollback alone may not reverse a schema migration or granted purchase.
5. Define what to monitor and what threshold/action comes from real project requirements. Do not invent launch thresholds.
6. Ask Ronal before publishing. After approval and release, observe actual health, document changes, and act only within approved scope.

## Version-sensitive changes
Check current Roblox API behavior and project toolchain before release. Keep a version note for migrations, network contracts, assets, and feature flags. If rollback safety is unclear, stop the release and explain the unresolved data risk.
