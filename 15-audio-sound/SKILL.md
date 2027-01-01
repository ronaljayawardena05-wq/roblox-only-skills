---
name: roblox-audio-sound
description: Design Roblox music, ambience, UI audio, and positional sound with mix hierarchy and asset checks.
---

# Audio and Sound

## When to use / when not to use
Use for music states, ambience, footsteps, combat/pickup cues, UI sounds, spatial audio, mix hierarchy, sliders, silence/clipping, or repetitive sounds. Do not source/upload audio without clear rights or use music/sounds to imitate a protected game’s signature material. Sound reports state; the server decides state. If current project uses Roblox Audio API objects rather than legacy `Sound`, read current docs and carry over hierarchy/rolloff principles without forcing an old API.

## Ordered sound procedure
1. **Collect a sound sheet.** For every cue record category, parent/global-or-positional, loop, trigger, priority during worst case, source/license, actual asset ID, and max simultaneous count. Use placeholders only as placeholders; never fabricate IDs.
2. **Choose hierarchy.** Source guidance uses Music, Ambience, SFX, UI, and Character SoundGroups. Assign every sound to a group so player sliders can control category volume rather than each individual clip. Source hierarchy priority: gameplay cues > UI feedback > character > world SFX > ambience > music.
3. **Choose spatial behavior.** A Sound under SoundService/Workspace is global; under BasePart/Attachment it is positional. Source rolloff examples (tune to map): footsteps/door min 5–10, max 40–60 studs; combat min 10–20, max 80–120; boss/alarm min 30–60, max 250+; use InverseTapered for common world sounds and verify current properties.
4. **Prepare source.** Trim silent lead-ins, normalize siblings perceptually, check source rights, and test each real ID in the intended live ownership context. Source notes warn that a 200 ms silent lead can make a hit feel late. For loops, test a full minute (`Looped = true`) for seam clicks; this duration is a source procedure, not a platform limit.
5. **Build music state transitions.** Keep one active music track per player/state where possible; use a crossfade, then stop the outgoing track. Define states (menu/explore/combat/boss/victory) and hysteresis so a brief aggro change does not flap. Duck music under important stingers instead of making every stinger louder.
6. **Layer critical SFX.** A hit can combine transient/body/tail layers. For frequent clips, source advice suggests 3–5 variants or slight PlaybackSpeed variation around 0.95–1.05; test that pitch changes remain natural. Cap same-sound concurrency so a crowd of hits does not clip or mask critical cues.
7. **Respect settings.** Ensure music/SFX sliders are applied to SoundGroups. At slider zero, nothing in that category escapes. Do not force music during a cutscene. All critical game information needs a visual fallback because some players are muted.
8. **Mix worst case.** Play combat + music + ambience + weather + UI at once on phone speaker and headphones. Walk away from positional sources to validate rolloff. Check reverb and spatial cues do not hide warnings.
9. **Review state and lifetime.** Stop old tracks after fades, cancel overlapping fades if state changes rapidly, and avoid duplicate loops after respawn. Keep audio playback cosmetic and do not block authoritative gameplay on a sound finishing.

## Crossfade pattern
```luau
--!strict
local TweenService = game:GetService("TweenService")
local function crossfade(fromSound: Sound?, toSound: Sound, duration: number, targetVolume: number)
	toSound.Volume = 0
	toSound:Play()
	TweenService:Create(toSound, TweenInfo.new(duration), {Volume = targetVolume}):Play()
	if fromSound then
		local fade = TweenService:Create(fromSound, TweenInfo.new(duration), {Volume = 0})
		fade:Play()
		fade.Completed:Once(function() fromSound:Stop() end)
	end
end
```
Source sketch used 0.5 volume; here target volume is supplied by the group/settings. Validate the currently used audio API and cancel overlapping fades if state changes rapidly.

## Mix table and source-level numbers
The source says `Sound.Volume` spans 0–10, while individual cues generally mix well below 1; stacking ten sounds at volume 1 can clip/muddy. These are API/source observations, not loudness targets. Tune per group and device, keep group volume semantics clear, and watch peaks in actual playtest. Source says 3–5 frequent-sound variants and PlaybackSpeed 0.95–1.05 are useful starting guidance, not required values.

## Pitfalls
| Symptom | Cause | Fix |
|---|---|---|
| 3D sound is heard everywhere | Sound parent is global | Parent to a BasePart/Attachment and tune rolloff |
| Door/footstep is heard across map | `RollOffMaxDistance` too large | Tune min/max in studs to the actual play space |
| Hit feels late | Silent lead-in or cue scheduled by timer | Trim lead-in and sync to a real event/marker |
| Identical steps feel cheap | One sample repeats unchanged | Add source-cleared variants or modest speed variation |
| Combat cues disappear | Music/ambience compete | Lower/duck those groups; prioritize gameplay signal |
| Sliders do not mute a sound | Sound skipped group assignment | Assign every Sound to one intended SoundGroup and test 0/max |
| Music restarts rapidly near enemies | No hysteresis or state ownership | Add transition conditions and one state controller |
| Upload plays only in Studio | Asset owner/permission mismatch | Verify actual approved asset and experience ownership in a live context |

## Before you finish
- [ ] All assets have known rights and real recorded IDs.
- [ ] Every Sound belongs to the intended group and global/positional parent.
- [ ] Worst-case mix, rolloff, loop seams, and slider extremes were checked.
- [ ] Muted play still communicates all critical gameplay information.
- [ ] Current audio API and upload rules are checked or marked `UNVERIFIED`.

## Source files used
Adapted from `roblox-sound-design/SKILL.md`, `roblox-sound-effects/SKILL.md`, `roblox-sfx/SKILL.md`, and `roblox-animation-audio-feedback/SKILL.md`. Source location: `Roblox-AAA-Ultimate/skills`.

## Workflow
1. Inventory music, ambience, character, combat, UI, and navigation cues. Give each cue a priority and gameplay purpose.
2. Decide whether each sound is positional or global. Parent positional sounds near the source and tune rolloff to the map; use global playback only when every player should hear it.
3. Choose a small number of sound groups and set hierarchy before adjusting individual clip loudness. Make music, SFX, and ambience independently controllable where needed.
4. Add transition rules and hysteresis for music states so brief state changes do not chatter. Avoid abrupt loops; check the seam at normal playback.
5. Throttle repeated cues and vary high-frequency repetitions. Coordinate animation, audio, and VFX on the same confirmed gameplay event.
6. Listen on headphones and a small speaker, during combat and quiet play. Check clipping, masking, distance, UI priority, and mobile performance.

## Asset provenance
Use only licensed or user-provided audio. Record the real Roblox asset reference once available; never invent an ID. Audio upload limits and policy change over time, so consult current Creator Hub docs before upload.
