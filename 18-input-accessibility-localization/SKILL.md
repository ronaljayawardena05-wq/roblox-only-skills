---
name: roblox-input-accessibility-localization
description: Make Roblox controls, UI feedback, and player-facing text work across devices and access needs.
---

# Input, Accessibility, and Localization

## When to use / when not to use
Use whenever a feature has player controls, touch/gamepad support, text, color-coded state, camera motion, or UI focus. Use it alongside UI and gameplay skills; do not declare WCAG/platform compliance from a quick visual check. Do not create separate competing input systems when the project already has action bindings.

## Ordered input and accessibility procedure
1. **List actions and devices.** Map each action to keyboard/mouse, touch, gamepad, and any VR target actually supported. Record primary/secondary bindings and whether analog intensity matters.
2. **Use one action layer.** Follow existing project bindings. If Roblox Input Action System is used, read the player’s `InputAction` state through the project’s action layer rather than wiring raw `UserInputService` listeners for the same gameplay input.
3. **Make touch affordances practical.** Place controls by actual safe-area/touch-control bounds. Source UI QA uses 44 px as a minimum target floor; it also measured Roblox’s default jump button at 70 px on phone and 120 px on tablet. Treat these as source-tested UI references and confirm current device rendering.
4. **Handle analog and focus.** Preserve analog movement where intended, provide focus navigation, and return focus to a sensible control when modal panels close. Avoid a menu-only button that cannot be activated by gamepad.
5. **Provide non-color cues.** Pair rarity, warnings, success, and damage state with icon/shape/text or motion-independent cues. Check contrast against both bright and dark scenes.
6. **Respect motion and audio needs.** Keep critical gameplay information visible when muted. Make shake/zoom/rapid effects avoid obscuring controls; offer a reduced-intensity path if the game uses strong motion.
7. **Localize strings.** Put player-facing text in a string table. Avoid concatenating words around variables; design buttons and layouts to tolerate longer translations and different scripts. Avoid text embedded in icons unless there is a deliberate localized asset set.
8. **Test keyboard and mobile text entry.** Source measurements show a phone keyboard can leave roughly the top half of a 280 px safe frame available (about 140 px in one measured case). Keep TextBox and required submit control above keyboard; lift the panel intentionally and restore it on close.
9. **Test real interactions.** Use Device Simulator and actual touch/gamepad where possible. Source notes say emulated mouse input can miss by left/top inset, so test the actual control path rather than relying on coordinates alone.
10. **Record coverage.** List each device/input, screen state, focus route, localization sample, and accessibility concern. Mark unsupported device classes explicitly.

## Input action example
```luau
--!strict
local function readMove(action: InputAction): Vector2
	local state = action:GetState()
	return if state then state.Position else Vector2.zero
end
```
This is a shape example; confirm the exact state type and action setup for the project/engine version. When Server Authority is enabled, source notes require reading replicated action state inside the bound simulation function; raw UserInputService events do not participate in prediction.

## Text/scale checks
Use `TextScaled` cautiously: it can shrink unexpectedly in a constrained label. Prefer a known readable range or a deliberate `UITextSizeConstraint`, and verify the actual text bounds with longest supported translation. Source UI sweep uses 14 px for regular text and 12 px for bold text only with visible stroke/opaque plate; treat as lint thresholds, not a universal accessible font-size guarantee. Make touch hit area larger than the icon, and show focus/pressed/disabled states distinctly.

## Pitfalls
| Symptom | Cause | Fix |
|---|---|---|
| Mobile button is visible but hard to hit | Hitbox follows tiny icon or overlaps stick/jump region | Expand target and place from actual touch-control bounds |
| Gamepad focus disappears after closing modal | Focus restoration omitted | Save prior selection and restore a valid visible control |
| Control label shows wrong device | Input mode sampled once at startup | Subscribe to `PreferredInput` changes and update prompts |
| Analog movement becomes digital | Action state reduced to pressed/not-pressed | Use analog vector/magnitude where game design intends it |
| Translation clips or overlaps | Layout sized only for English | Test long strings, wrap/resize, and avoid concatenation |
| Important cue is audio-only | Assumed all players hear sound | Add visual status/telegraph with same gameplay meaning |
| Keyboard covers Save button | Panel centered on pre-keyboard viewport | Lift panel and place TextBox/action in remaining visible region |
| Accessibility claim cannot be supported | No defined test/audit evidence | Report exact checks and limitations; do not claim conformance |

## Before you finish
- [ ] Every supported device has an explicit action mapping.
- [ ] Touch sizes/insets and gamepad focus are checked in real flow.
- [ ] Status is not communicated by color or audio alone.
- [ ] Long text, keyboard, motion, and muted play are reviewed.
- [ ] Unsupported cases and unverified platform requirements are listed.

## Source files used
Adapted from `roblox-input/SKILL.md`, `roblox-input-and-controls/SKILL.md`, `roblox-localization-accessibility/SKILL.md`, `roblox-ui-mobile/SKILL.md`, and `roblox-ui-layout/SKILL.md`. Source device measurements and UI text floors are dated field notes. Source location: `Roblox-AAA-Ultimate/skills`.

## Workflow
1. Inventory keyboard/mouse, touch, gamepad, and any platform-specific input paths. State which actions must work on each target.
2. Prefer the project's established action-binding system. If Roblox's Input Action System is already used, route through its actions rather than adding parallel raw input listeners.
3. Make controls discoverable and remappable where the project supports it. Show the correct device hint and avoid requiring simultaneous precision input on touch.
4. Check contrast, text scaling, non-color status cues, motion intensity, focus order, and readable error messages.
5. Externalize player-facing strings and allow for translation expansion. Avoid concatenating sentences in ways that break grammar or placeholder order.
6. Test with each supported input device and localized/expanded strings. Verify focus returns after closing panels and controls recover after respawn or reconnect.

## Do not
Do not claim accessibility conformance without a defined audit. Do not change control behavior outside the requested scope without documenting the impact.
