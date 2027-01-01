# Source Manifest

## Scope and method

Inventoried the named roots and related local collections on this workstation. The profile-wide search enumerated 22,542 `SKILL.md` paths and content-searched 5,475 files for broad Roblox/Luau/Blender/VFX/game/animation/UI/lighting terms. That broad match count includes false positives and duplicates; it is a discovery count, not a count of relevant unique skills. The explicitly identified corpora include 319 skills in `Roblox-AAA-Ultimate\skills`, 908 upstream `SKILL.md` files in its 24 checked-out source repositories, 210 files in `Downloads\Roblox-Dev-Skills`, 418 OpenCode skills, and 3,987 `.agents\skills` files. Duplicate copies are expected. Local indexed documentation in `Roblox-AAA-Ultimate` included a 319-skill master index and source manifest; its `_work\selection.json` was inspected.

Other discovered roots included `.copilot\skills\roblox-ultimate`, a standalone `Downloads\SKILL.md`, and `Downloads\roblox-map-builder_1`. The user profile also contains Blender and broader agent/plugin skill trees; they were included in the keyword search. The broad search is not a human line-by-line audit of every unrelated profile skill.

## Consolidation outcome

- Output: 29 new skill files, each rewritten in a common procedural voice; plus router and pack documentation.
- The 319-entry curated pack was used as the consolidation baseline: 29 job areas retained as new units; 290 source entries were merged into those areas or excluded as out of scope, redundant, vendor-specific, or marketing-only. This is a one-to-many editorial mapping, not a claim that exactly 290 unique upstream skills were irrelevant.
- The separate 908 upstream and 210 downloaded entries were indexed/content-searched for corroboration and candidate details; the source sets overlap heavily with the 319-entry pack. Their entries are not additive to the 319 disposition count.
- Technical values retained include 60 FPS / 16.67 ms frame budget, 20,000 triangles per mesh, 1 Blender unit = 1 stud (source states 1 stud = 28 cm), sampled texture densities, and example offline-income formula. Treat version-sensitive values as source notes, not guarantees; recheck current Creator Hub documentation.
- No upstream skill file, code sample, image, model, or asset is copied into this pack. Provenance is credited by repository in this file and license status in [LICENSES](LICENSES).

## Repositories found in the curated source tree

The local `Roblox-AAA-Ultimate\sources` directory contains these 24 Git checkouts. Their origin URLs were read from each checkout. The parent pack's source manifest provides additional attribution/license notes.

| Repository | Origin | Local SKILL.md files |
|---|---|---:|
| AshExplained/roblox-skills | https://github.com/AshExplained/roblox-skills | 40 |
| brockmartin/roblox-game-skill | https://github.com/brockmartin/roblox-game-skill | 1 |
| dev-district/awesome-roblox-skills | https://github.com/dev-district/awesome-roblox-skills | 0 |
| EL4CTEO/roblox-skills | https://github.com/EL4CTEO/roblox-skills | 23 |
| flatbedj/roblox-skills | https://github.com/flatbedj/roblox-skills | 19 |
| ishsharm0/roblox-gamesmith | https://github.com/ishsharm0/roblox-gamesmith | 1 |
| justOzy/Roblox-Skills | https://github.com/justOzy/Roblox-Skills | 13 |
| kogical/skills | https://github.com/kogical/skills | 20 |
| MintCodes/roblox-dev-skills | https://github.com/MintCodes/roblox-dev-skills | 34 |
| MSayib/roblox-dev-skill | https://github.com/MSayib/roblox-dev-skill | 1 |
| nonlooped/roblox-suite | https://github.com/nonlooped/roblox-suite | 17 |
| r64dl/roblox-ai-skills | https://github.com/r64dl/roblox-ai-skills | 286 |
| Roblox/roblox-studio-agent-plugin | https://github.com/Roblox/roblox-studio-agent-plugin | 1 |
| RoDesignerAI/roblox-skills | https://github.com/RoDesignerAI/roblox-skills | 27 |
| SaifMHAlrefay/blender-game-assets | https://github.com/SaifMHAlrefay/blender-game-assets | 1 |
| SaifMHAlrefay/game-design-studio | https://github.com/SaifMHAlrefay/game-design-studio | 1 |
| studio-kits/roblox-agent-skills | https://github.com/studio-kits/roblox-agent-skills | 39 |
| TabooHarmony/roblox-brain | https://github.com/TabooHarmony/roblox-brain | 23 |
| Tinchisop/Roblox-creative-Task-orchestrator | https://github.com/Tinchisop/Roblox-creative-Task-orchestrator | 340 |
| wedXvgt2/roblox-economy-design | https://github.com/wedXvgt2/roblox-economy-design | 1 |
| wedXvgt2/roblox-game-design | https://github.com/wedXvgt2/roblox-game-design | 1 |
| wedXvgt2/roblox-monetisation-liveops | https://github.com/wedXvgt2/roblox-monetisation-liveops | 1 |
| WojciechJelen/roblox-dev-kit | https://github.com/WojciechJelen/roblox-dev-kit | 5 |
| xSymbiose/roblox-ui-skills | https://github.com/xSymbiose/roblox-ui-skills | 13 |

The table totals 908 `SKILL.md` files. A repository's presence in the inventory means its local file names and content were indexed/searched; it does not imply every line was manually reviewed. Candidate reference material was read across code, system design, UI, map/world work, VFX, Blender/export, animation, audio, data, security, testing, analytics, and release operations.

## Other local collection

`C:\Users\ronal\Downloads\Roblox-Dev-Skills` contains 210 skill files: 34 3D-Modeling, 12 Animation, 80 Game-Design, 42 Luau-Scripting, 29 Music, 5 SFX-Audio, and 8 VFX. Its Git origin and license were not verified. Do not assume redistribution rights from local presence.

## Second-pass skill detail

All 29 numbered skills were expanded in the second pass. Each now has an explicit use/not-use boundary, ordered procedure, failure symptom/cause/fix table, pre-finish checklist, and a `Source files used` section naming the exact local skill/reference files consulted. Luau/Blender examples are original adaptations of locally inspected patterns; numeric values are either identified as source notes/examples or omitted. Values depending on a 2026 source snapshot or field measurement are called out for current Creator Hub/Studio verification. The skill-by-skill source map is also summarized in [MASTER-INDEX.md](MASTER-INDEX.md).

The 29 specialist `SKILL.md` files are intended to fall between 6,000 and 12,000 bytes each. This is a content-size target, not a quality metric; see the actual per-file sizes in the task report. Source files are referenced by their local skill-relative names, so those references are attribution/evidence pointers and are not required at runtime.
