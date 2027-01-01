---
name: roblox-strict-luau
description: Write and review typed Roblox Luau with strict checking while respecting the project's existing toolchain.
---

# Strict Luau

## Workflow
1. Check the project's Luau version, `.luaurc`, formatter, analyzer, and local style. Do not introduce syntax unsupported by its tools.
2. For compatible new modules, put `--!strict` first. Type public inputs, outputs, shared data, and discriminated states; keep `any` out of public contracts.
3. Keep functions small. Separate validation, state mutation, and side effects. Name yielding functions so their yield is clear.
4. Narrow optional and untrusted values before use. Cast only at a documented engine boundary after validation.
5. Prefer `task.wait`, `task.spawn`, and `task.delay` to legacy scheduling calls. Do not add `--!native` or optimization directives without measurement.
6. Run the project's analyzer/formatter if configured and resolve diagnostics from this change.

## Typed result shape
```luau
--!strict
export type Result<T, E> = { ok: true, value: T } | { ok: false, error: E }

local function findCoins(raw: unknown): Result<number, string>
	if typeof(raw) ~= "number" or raw < 0 then
		return { ok = false, error = "invalid coins" }
	end
	return { ok = true, value = raw }
end
```

Keep established project conventions when changing existing files; strictness is not a reason to widen scope.

## When to use / when not to use
Use for every new Luau module when the project’s parser, analyzer, and formatter support the syntax; use when reviewing types, handling engine-returned values, or resolving strict diagnostics. Do not modernize an entire legacy project as a side effect. Do not use newer syntax such as `const`/`if const`, native string requires, or type-solver-specific features until checking every tool that reads the files.

## Ordered implementation procedure
1. Read the project `.luaurc`, package/tool lock, analyzer config, and adjacent modules. Run the current tool version on a disposable tiny file if a syntax feature is uncertain.
2. Put `--!strict` on line 1 for new strict modules. Then organize services, requires, type declarations, constants, private helpers/state, public API, and return.
3. Define data contracts before code. Prefer exported types, `read` fields where supported, and discriminated unions when states have different required data.
4. Annotate named function parameters and return values. Let inline callback types infer only when the surrounding API provides a reliable type.
5. Narrow values at input boundaries. Validate `typeof`, numeric finiteness, range, and table keys before casting. A `:: any` cast is never an input validator.
6. Separate pure calculations from service calls. Keep yielding operations obvious; do not call `task.wait`, DataStore, `WaitForChild`, or async APIs inside a fixed simulation callback.
7. Replace deprecated calls only in touched code and only when the modern API is supported by the project. Keep a compatibility note for migrations.
8. Run analyzer, linter, and formatter versions used by the project; inspect the diff for accidental type weakening or behavior changes.

## Typed result and boundary pattern
```luau
--!strict
export type Result<T, E> = { read ok: true, read value: T } | { read ok: false, read error: E }

local function parseAmount(raw: unknown): Result<number, string>
	if typeof(raw) ~= "number" or raw ~= raw or raw == math.huge or raw == -math.huge then
		return { ok = false, error = "not a finite number" }
	end
	if raw < 0 then
		return { ok = false, error = "amount cannot be negative" }
	end
	return { ok = true, value = math.floor(raw) }
end
```
If this project’s analyzer does not support `read` table fields, use its supported type form; do not force the newest grammar. For external `unknown` values, validate first and cast only at the narrow boundary.

## Modern API decisions from source review
- Prefer `task.wait`, `task.spawn`, `task.delay`, and `task.cancel` over legacy global scheduling functions.
- Prefer async-suffixed methods such as `LoadCharacterAsync`/`TeleportAsync` when supported and when the operation truly yields.
- Never change existing DataStore keys from `Player.UserId` to `Player.User.Id`; source notes state those identifiers differ and old users would appear to lose saves.
- Use constraint movers (`LinearVelocity`, `AlignPosition`, `AlignOrientation`) instead of legacy body movers for new physics code.
- For a game using Server Authority, put shared deterministic simulation code in the project’s supported simulation callback and keep visual effects outside it. Verify the active setting first.
- Use the project’s existing cleanup/signal/network packages; do not add a competing library for style alone.

## Pitfalls
| Symptom | Cause | Fix |
|---|---|---|
| CI fails to parse a local script | Agent used syntax newer than pinned tooling | Check `rokit`/lock versions and syntax support; match project grammar |
| Type errors disappear after adding `any` | Public contract was bypassed | Narrow and validate at boundary; use a concrete type and document exceptional cast |
| Saved profiles look empty after refactor | DataStore key identity changed | Keep existing key derivation; add an explicit migration only if requested |
| Callback unexpectedly stalls simulation | Yielding operation hidden in sync function | Split asynchronous work from simulation and mark yielding call sites |
| `WaitForChild` or nil-check maze | Code assumes late content and guaranteed content alike | Use direct lookup for guaranteed hierarchy; await only runtime/streamed content |
| “Optimization” makes code harder to parse | Directive added without benchmark | Remove directive unless profiler proves the hot path and toolchain supports it |

## Before you finish
- [ ] Strict checking is enabled where the project supports it.
- [ ] Public APIs contain no leaked `any`; untrusted values are validated.
- [ ] Yielding behavior and engine API version are clear.
- [ ] Existing data keys and calling conventions remain compatible.
- [ ] Relevant analyzer/linter results and unrun checks are listed.

## Source files used
Adapted from `roblox-modern-luau/SKILL.md`, `roblox-luau/SKILL.md`, and its `references/modern-luau-types.luau` and `references/server-service.luau` examples. Source location: `Roblox-AAA-Ultimate/skills`.
