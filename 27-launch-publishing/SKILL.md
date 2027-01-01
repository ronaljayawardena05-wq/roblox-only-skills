---
name: roblox-launch-publishing
description: Prepare Roblox release metadata, permissions, technical checks, and launch readiness without publishing unapproved work.
---

# Launch and Publishing

## When to use / when not to use
Use for new experience readiness, Creator Dashboard metadata, permissions, private test release, public launch checklist, and discovery page review. This skill prepares and verifies a candidate; publishing a place, setting audience public, restarting servers, or uploading assets requires Ronal’s explicit OK. Do not claim “published” from a local build, saved version, API 2xx response, or upload receipt alone.

## Ordered launch procedure
1. **Define release scope.** List places, scripts, assets, configs, schema changes, products, supported devices, intended audience, current version, and rollback version. Identify what is new/changed and what is not.
2. **Build a private candidate.** Use source-control state and a repeatable build. Do not touch live place for verification. Keep secrets out of assets/logs. Confirm the candidate has correct dependencies and no local debug-only files.
3. **Run high-consequence gates.** If save code changed, test load/save/migration/session overlap/disconnect/shutdown and take snapshot before release. If purchase changed, verify durable idempotent receipts. If remotes changed, review server validation and abuse cases. Any failed or unverified gate means NOT READY.
4. **Exercise shipped flows.** Normal path plus error/retry/leave/rejoin/rapid input. Test supported touch, keyboard/mouse, and gamepad modes, device sizes, streaming, logs, frame/memory/network, and persistence. Check audio/visual feedback and UI click/contrast.
5. **Review policy and setup.** Check maturity questionnaire, audience/platform permissions, third-party asset status, data safety, purchase policies, localization, icon/thumbnail/description, join settings, and required age/verification settings in current Creator Hub. Do not infer policy from an older source note.
6. **Review discovery promise.** Name should explain genre; icon must read small; thumbnail should show real gameplay fantasy; first description lines state player action/return reason. Source publishing guidance says first 30 seconds should align with the promise in icon/thumbnail; treat as a design check, not a guaranteed metric.
7. **Check readiness evidence.** Each pass links to a test/log/screenshot/dashboard readback. Anything without evidence is `UNVERIFIED`; a percentage score cannot average away a security/data blocker.
8. **Present the exact candidate.** Give Ronal build/version, test results, blockers, skipped checks, and rollback. Wait for explicit approval before any publish, audience flip, server restart, public message, or irreversible upload.
9. **After approved release, verify live.** Read back published/visibility/version, open a live client, verify assets load, save and rejoin, real purchase flow where approved, and serving version. Monitor errors/funnel/performance. A successful call alone is not proof players receive the new build.
10. **Stop or roll back on blocker.** Follow the approved rollback plan; data schema changes may make code rollback unsafe. Mark exact risk and avoid overwriting newer player data.

## Release status format
```text
READY / NOT READY / READY WITH ACCEPTED RISK
Blockers:
Warnings:
Unverified gates:
Evidence:
Rollback version and data safety:
Needs Ronal's approval:
```

## Pitfalls
| Symptom | Cause | Fix |
|---|---|---|
| Publish succeeds but players see old build | Existing servers still run old version | Verify serving version; restart only with approval or wait for turnover |
| Asset blank in live game | Ownership/moderation mismatch | Check owner/group and live asset permission |
| Static scanner reports clean | Runtime/policy paths not inspected | Hand-review remotes, purchase, data, and UI; scanner is not proof |
| Test grants/debug tools ship | Client-only gate or leftover test objects | Require server-side Studio gate; inventory and remove only with approval |
| Data migration cannot roll back | Old build cannot read new schema | Guard newer schema, snapshot, and document exact rollback boundary |
| Release gate is “90% ready” | High-risk failure averaged away | Report blocker as NOT READY; no score overrides it |
| Public page promises a missing feature | Metadata was not compared to candidate | Align copy/media to actual build and reviewed feature set |

## Before you finish
- [ ] Exact candidate and rollback are known.
- [ ] Data, security, purchase, device, performance, and policy gates have evidence.
- [ ] Icon/thumbnail/description represent the actual candidate.
- [ ] Every unverified/skipped gate is explicit.
- [ ] No publishing or public setting changed without Ronal’s explicit OK.

## Source files used
Adapted from `roblox-release-check/SKILL.md`, `roblox-release-operations/SKILL.md`, `roblox-publish-checklist/SKILL.md`, `roblox-publishing-discovery/SKILL.md`, and `roblox-release-automation/SKILL.md`. Release API settings and audience thresholds in source are date-sensitive; verify current Creator Hub before action. Source location: `Roblox-AAA-Ultimate/skills`.

## Workflow
1. Build a release candidate and identify place/version, intended audience, dependencies, and rollback route from actual project state.
2. Run the final quality gate: strict checks, data compatibility, security review, multi-client playtest, device pass, asset references, audio, and policy review.
3. Verify thumbnail, icon, title, description, supported devices, permissions, monetization configuration, and all linked assets against the actual build.
4. Check current Creator Dashboard/Creator Hub status and required settings. Do not infer a successful publish from a saved file, upload receipt, or HTTP response.
5. Present the exact release candidate and remaining risks to Ronal. Publication requires his explicit OK; until then stop at a local/prepared candidate.
6. After an approved release, verify the live experience and report what was observed, including an explicit rollback option.

## Never
Never publish, expose a private place, change production access, or replace a live asset on assumption or implied approval. Never claim launch readiness when critical checks are unverified.
