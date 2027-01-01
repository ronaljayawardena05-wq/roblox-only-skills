---
name: roblox-hud-icons-store-art
description: Create readable Roblox HUD, item icons, thumbnails, and store art with real asset provenance.
---

# HUD, Icons, and Store Art

## When to use / when not to use
Use for persistent status HUD, inventory/rarity icons, loading art, game icon, thumbnails, promotional images, and in-game store presentation. Use the UI skill for panel layout and Blender skills for meshes/renders. Do not misrepresent shipped content in store art, copy a protected game’s signature layout/art, invent asset IDs, or upload without explicit approval.

## Ordered HUD procedure
1. **List information by urgency.** Separate persistent state (currency/health/level), current objective, temporary confirmation, and secondary status. Show the minimum information needed at the current moment.
2. **Reserve platform zones.** Account for top bar, notch/safe frame, touch thumbstick, jump button, chat, player list, prompts, and camera center. Source device study found Android phone presets with a 280 px high safe frame (e.g. 685×280 on two measured presets), notches/top inset and a 58 px top bar; these are dated measurements, so inspect actual target devices.
3. **Anchor around controls.** Source mobile measurements: phone jump button about 70 px at 25 px from right and 20 px from bottom; tablet about 120 px at 50 px right and 90 px bottom. Place action buttons beside the actual jump control, not an assumed corner. For touch safe frame short side over 500 px, source judgment scales HUD/panels by 1.7 (source range 1.4–1.9); verify on project targets.
4. **Respect safe/topbar layout.** Source suggests a separate ScreenGui with `ScreenInsets = TopbarSafeInsets` for a top row positioned 16 px after `GuiService.TopbarInset.Min.X`, or one DeviceSafeInsets GUI anchored from `TopbarInset`. The inset can temporarily read zero shortly after join; respond to its change signal.
5. **Make icons legible.** Build silhouette first, use simple shape language, consistent stroke/filled treatment, and label when icon meaning is ambiguous. Do not rely on color alone for rarity/status. Check at real rendered size and in a cluttered scene.
6. **Create art sheet.** For Blender-generated icon previews, source notes use a square transparent RGBA PNG at 512 px. Render an EEVEE/Workbench contact sheet with labels in the working file; this is preview guidance, not a current platform upload requirement. Review artwork at small size, not only full resolution.
7. **Build state feedback.** A HUD value changes only from a confirmed replicated update. Animate the delta briefly, then return to stable rest. Clear toasts when their event is obsolete; do not stack unlimited notifications.
8. **Check store claims.** For each image/text claim, point to an actual feature/build. Remove unavailable rewards, placeholder icons, and inaccurate odds. Show real contents before purchase.
9. **Verify every state.** Capture idle, combat, modal open, tutorial, low health, long name, localized string, and keyboard/focus states. Run UI geometry check at idle and with every transient panel open; do not hide findings with ignore markers.
10. **Record approved assets.** Keep source author/license and actual returned Roblox image/model IDs in an asset registry. Do not use a decal ID when an image asset ID is required; verify actual returned asset type.

## HUD scale example
```luau
--!strict
local GuiService = game:GetService("GuiService")
local rootScale = script.Parent:WaitForChild("RootScale") :: UIScale
local function placeTopRow(row: GuiObject)
	local inset = GuiService.TopbarInset
	row.Position = UDim2.fromOffset(inset.Min.X + 16, inset.Min.Y)
end
GuiService:GetPropertyChangedSignal("TopbarInset"):Connect(function()
	local row = script.Parent:FindFirstChild("TopRow")
	if row and row:IsA("GuiObject") then placeTopRow(row) end
end)
```
Check exact `TopbarInset` semantics in the target Studio build. The source reports it may read zero briefly on join; initialize once and update when the property changes. Keep action controls in a separate placement function relative to the actual touch jump-button bounds.

## Pitfalls
| Symptom | Cause | Fix |
|---|---|---|
| Currency under Roblox buttons | HUD uses default safe frame as if it includes topbar | Use TopbarSafeInsets/TopbarInset and verify the 58 px top strip |
| Action button under jump control on tablet | Corner offset designed for phone | Read jump control bounds and scale/position from it |
| Tablet HUD looks tiny | Phone-sized offsets are unscaled | Apply tested tablet scale and cap large panels |
| Icon is unreadable in inventory | Too much detail or color-only distinction | Simplify silhouette, raise contrast, add label/shape cue |
| Toast covers center interaction | Transient UI not included in review | Mark and test all transient states with rest HUD |
| Thumbnail advertises absent feature | Art copy not checked against build | Tie each claim to shipped behavior and remove unsupported claims |
| Image appears blank in live game | Wrong owner/type/reference or moderation status | Check actual image asset ID/type, owner, and live permission |

## Before you finish
- [ ] HUD zones account for topbar, safe area, touch controls, chat/list, and prompts.
- [ ] Tablet scaling is paired with constraints and real device review.
- [ ] Icons read at actual size and do not rely on color alone.
- [ ] Store-art claims match the actual candidate build.
- [ ] Every used asset has provenance and an actual verified ID.

## Source files used
Adapted from `roblox-ui-hud/SKILL.md`, `roblox-ui-mobile/SKILL.md`, `roblox-ui-art-pipeline/SKILL.md`, `roblox-store-art-pack/SKILL.md`, `roblox-blender-export/SKILL.md`, and `roblox-pitfalls/SKILL.md`. Device values are dated measurements, not current platform guarantees. Source location: `Roblox-AAA-Ultimate/skills`.

## Workflow
1. List required information and the decision each element supports. Keep persistent status distinct from temporary feedback.
2. Prioritize hierarchy and safe placement. Check the HUD against combat, camera motion, mobile notches, and localization length.
3. Make icons recognizable by silhouette and contrast at their actual on-screen size. Use consistent rarity or category language without relying on color alone.
4. For Blender icon previews, inspected source notes recommend square transparent RGBA at 512 px; treat this as a working source setting and verify current platform requirements.
5. Render a labeled contact sheet and check icon/thumbnail readability at small display size. Verify no default-grey assets, cropped silhouettes, misleading perspective, or unreadable text.
6. Track source files and the returned Roblox asset ID only after actual approved upload. Do not reuse third-party art without clear permission.

## Store-art integrity
Show the real experience and real included items. Do not promise unimplemented features, guaranteed outcomes, or invented rewards. Store media is a release surface: keep its claim aligned with the shipped build and have Ronal review it before publication.
