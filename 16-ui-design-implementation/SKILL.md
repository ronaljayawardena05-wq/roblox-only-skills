---
name: roblox-ui-design-implementation
description: Design and implement clear Roblox menus, panels, flows, and responsive UI states.
---

# UI Design and Implementation

## When to use / when not to use
Use for menus, shops, inventory, quest panels, settings, dialogs, tabs, responsive layouts, and UI interaction state. Use the HUD skill for persistent overlays/icons and input/accessibility skill for controls/localization. Do not redesign the whole visual identity during a narrow wiring fix, and do not hard-code positions from one desktop screenshot.

## Ordered UI procedure
1. **Map the flow.** List entry point, primary action, data source, pending/success/failure/empty states, close/back behavior, focus restoration, and navigation from every supported device.
2. **Measure safe areas.** Build in Play mode. Source UI notes measured a 58 px Roblox top bar and safe frame excluding top bar/notches; `Camera.ViewportSize` includes top-bar height. Use `ScreenInsets`, safe-area-aware containers, anchors, and `GuiService.TopbarInset`; avoid manually subtracting insets twice.
3. **Build hierarchy.** One main question/action per panel. Separate primary CTA, status, secondary actions, and destructive action. Keep panel content scrollable where needed and reserve space for device controls/CoreGui.
4. **Use responsive constraints.** Prefer `UIListLayout`, `UIGridLayout`, `UIPadding`, `AutomaticSize`, `UISizeConstraint`, `UIAspectRatioConstraint`, and `AnchorPoint` with scale-based container layout. Set `AnchorPoint` before tweening Position/Size. Avoid per-frame pixel math and repeated independent tween constants.
5. **Size content by role.** Source mobile notes use a 44-unit hit area as a touch floor and measured text floors of 14 px (12 px for bold text with visible stroke/opaque plate) in their QA sweep. Treat as source test criteria, not universal accessibility law; verify on target devices and check the real hitbox, not just icon art.
6. **Separate view from authority.** UI renders replicated server state. A click disables/reduces repeat input, shows pending state, fires a request, then updates to server-confirmed state. On timeout/failure restore action and show a safe retry path.
7. **Implement panel lifecycle.** Make open/close idempotent, close competing panels deliberately, restore focus/input, and cancel stale tweens. Text entry must keep the TextBox and required action above the mobile keyboard.
8. **Check layering.** Verify `ZIndex`, ScreenGui display order, modal scrim, `Active`/`Modal`, clipping, and `CanvasGroup` use. Large CanvasGroups can cost memory; avoid enclosing the entire persistent HUD without need.
9. **Test state combinations.** Inspect idle HUD, each panel, transient toast/tutorial, prompt, chat/player-list zones, and interaction while a panel is open. A clean idle screenshot is insufficient.
10. **Review at actual sizes.** Test phone, tablet, desktop, aspect extremes, gamepad focus, and current UI style. Use a real touch device for thumb reach when possible; emulator snapshots do not prove feel.

## Responsive panel example
```luau
--!strict
local UserInputService = game:GetService("UserInputService")
local panel = script.Parent :: Frame
local scale = panel:FindFirstChildOfClass("UIScale") or Instance.new("UIScale")
scale.Parent = panel

local function updateForViewport()
	local camera = workspace.CurrentCamera
	if not camera then return end
	local size = camera.ViewportSize
	local shortSide = math.min(size.X, size.Y)
	local isTouch = UserInputService.PreferredInput == Enum.PreferredInput.Touch
	scale.Scale = if isTouch and shortSide > 500 then 1.7 else 1
end

updateForViewport()
workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(updateForViewport)
if workspace.CurrentCamera then
	workspace.CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(updateForViewport)
end
```
The 1.7 tablet scale and 500 px short-side threshold are source-tested starting rules. Handle camera replacement/connection cleanup in production. Use a maximum `UISizeConstraint` for large tablet/desktop panels rather than allowing the 1.7 scale to grow without bound.

## Server-confirmed button example
```luau
--!strict
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local request = ReplicatedStorage.Remotes.BuyUpgrade :: RemoteEvent
local button = script.Parent :: TextButton
local pending = false

button.Activated:Connect(function()
	if pending then return end
	pending = true
	button.Active = false
	button.Text = "Please wait..."
	request:FireServer("Income")
end)

ReplicatedStorage.Remotes.PurchaseResult.OnClientEvent:Connect(function(ok: boolean, message: string)
	pending = false
	button.Active = true
	button.Text = if ok then "Purchased" else message
end)
```
Do not treat this client-side pending gate as security. Server validates price/ownership/rate and returns a server-owned result. Add timeout/reconciliation for dropped responses and do not send user text as a command.

## Pitfalls
| Symptom | Cause | Fix |
|---|---|---|
| Phone layout clips while desktop looks right | Fixed offsets and no safe inset handling | Use safe area, anchors, constraints, and actual phone preset |
| Panel grows huge on tablet | Scale layout has no maximum size | Apply `UISizeConstraint` and test tablet/desktop proportions |
| Button looks large but misses taps | Visible icon is smaller than hit area or safe frame shifted | Measure outer interactive bounds and test actual touch/emulator offsets |
| UI shows purchase before server confirms | Click handler mutates display as truth | Use pending state and apply result only after server response |
| Close leaves keyboard/focus trapped | TextBox/panel state not restored | Centralize close cleanup and restore focus/input after hide |
| Panel backdrop lets click through | Scrim not Active or input layer order wrong | Make scrim consume input and test empty panel space |
| UI disappears below Roblox top bar | Default ScreenInsets layout ignores 58 px strip | Use correct ScreenInsets/TopbarInset strategy and verify safe frame |

## Before you finish
- [ ] Full flow has pending/success/failure/empty/close states.
- [ ] Layout uses constraints/safe insets and does not rely on one viewport.
- [ ] Hit areas, text, keyboard, CoreGui and panel blockers are checked.
- [ ] Server state is authoritative; double-click/retry cannot duplicate action.
- [ ] Phone/tablet/desktop and input modes were checked or listed `NOT TESTED`.

## Source files used
Adapted from `roblox-user-interfaces/SKILL.md`, `roblox-ui-layout/SKILL.md`, `roblox-ui-mobile/SKILL.md`, `roblox-ui-input/SKILL.md`, and `roblox-ui-implementation/SKILL.md`. Measured device results and UI sweep rules are dated field notes; revalidate on current Studio/device builds. Source location: `Roblox-AAA-Ultimate/skills`.

## Workflow
1. Identify player goal, entry point, required data, states, close/back behavior, and supported input devices.
2. Establish hierarchy: primary action, status, secondary actions, and error/recovery. Keep the screen focused on the current decision.
3. Build reusable components with consistent spacing, typography, color, and interaction feedback. Prefer layout constraints and scale-aware sizing over fixed desktop-only coordinates.
4. Wire UI to explicit controller state and server results. Show pending, success, failure, empty, and unavailable states; never treat a button click as proof of a completed transaction.
5. Support safe-area/device insets, gamepad focus, touch targets, readable text, and reduced motion where relevant.
6. Test the complete flow in Studio at multiple aspect ratios and input modes. Fix clipping, dead ends, focus loss, stale data, and duplicate submissions.

## Review questions
Can a first-time player identify the main action? Can they close or recover from the panel? Is the visible balance/ownership state server-confirmed? Is every button's enabled state truthful? Keep existing UI style unless the request explicitly asks for redesign.
