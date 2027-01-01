---
name: roblox-blender-export-assets
description: Export Blender assets to Roblox with repeatable transforms, explicit FBX options, import checks, and asset provenance.
---

# Blender Export and Roblox Assets

## When to use / when not to use
Use when bringing a Blender mesh, rig, texture, or animation into Roblox, fixing scale/orientation/pivot/material/collision, or scripting repeatable exports. Use Studio-native parts for simple static geometry if that is faster. Do not upload, publish, or replace an asset without Ronal’s explicit approval. Do not trust a file format’s axes from memory; run the asymmetric test for the exact pipeline.

## Ordered export procedure
1. **Choose path.** Use the Roblox Blender plugin for interactive single assets if installed and authorized; use a scripted FBX path for headless/batch/reproducible work. Confirm actual Blender version and installed exporter properties.
2. **Save and isolate.** Save the `.blend`. Export only the user-approved collection/selection. Never select/delete/export another project/session’s collection. Keep source model, export script, and preview alongside the asset.
3. **Set transforms and pivots.** For ground props, place pivot at the base center (source example origin `(0,0,0)`); for a tool, at grip; for turning parts, at actual axis. Apply location/rotation/scale only when it preserves intended pivot. Source tested helper: `bpy.ops.object.transform_apply(location=True, rotation=True, scale=True)`; do not use `location=True` blindly for an off-origin pivot.
4. **Run orientation test.** Export one asymmetric object with nose on Blender `-Y`, post on `+X`, then import through the exact path. Source FBX test with Forward `-Z`, Up `Y`, Studio importer Front/Top and Scale Unit Studs observed Blender `(x,y,z)` as Roblox `(-x,z,y)`, Blender Z as Roblox up, and preserved origin as pivot. This is a dated field observation, not a universal format promise. Re-test any changed path/axes.
5. **Export with explicit options.** On the source-tested Blender FBX path, include `use_selection=True`, `object_types={'MESH'}`, `global_scale=1.0`, unit scaling `FBX_SCALE_UNITS`, `axis_forward='-Z'`, `axis_up='Y'`, `use_mesh_modifiers=True`, `use_triangles=True`, `colors_type='NONE'` for palette texture, `add_leaf_bones=False`, `bake_anim=False` unless exporting keys, `path_mode='COPY'`, and `embed_textures=True`. Confirm property names with installed Blender API.
6. **Example export script.**
```python
import bpy

output_path = "/absolute/approved/export/prop.fbx"
bpy.ops.export_scene.fbx(
    filepath=output_path,
    use_selection=True,
    object_types={"MESH"},
    global_scale=1.0,
    apply_unit_scale=True,
    apply_scale_options="FBX_SCALE_UNITS",
    axis_forward="-Z",
    axis_up="Y",
    bake_space_transform=True,
    use_mesh_modifiers=True,
    mesh_smooth_type="FACE",
    use_triangles=True,
    colors_type="NONE",
    add_leaf_bones=False,
    bake_anim=False,
    path_mode="COPY",
    embed_textures=True,
)
```
Source report says this explicit call ran on Blender 5.2.2; API fields may differ later. Do not claim it ran in this task.
7. **Inspect normals and transforms.** Recalculate normals for closed meshes, assert positive signed volume, and inspect manifold edges. Applying modifiers matters: source measured 268 tris with modifiers on export versus 60 without for its bevel test.
8. **Import with deliberate settings.** Studio importer source notes use Scale Unit `Studs`, World Forward `Front`, World Up `Top`; set static anchoring/pivot intentionally. Explicitly set `CollisionFidelity` after import; source says importer is inconsistent and Box/Hull are common prop choices. Decorative parts often set `CanCollide`, `CanTouch`, `CanQuery` false, but keep camera/traversal geometry collision behavior intentional.
9. **Compare result.** Check bounds, axis, ground contact, pivot, texture, color, rig, collision, and triangle count in Studio. Do not use raycasts to infer visible mesh shape when collision uses a box/hull. Check `PivotOffset` and per-asset metadata.
10. **Record real IDs and rights.** After approved upload, capture actual returned asset ID, owner/group, file hash, version, and license/source in a registry. Uploading a model/image creates real assets and may be permanent; no placeholder IDs in code.

## Palette/texture handling
For a packed palette, map UVs inside each swatch with at least 2 texels margin (source field note). A packed texture of 1024 px or less was recommended for small grain/logo/decals; source platform notes list general textures up to 4096 px, avatar items up to 2048, and makeup at 1K, all subject to current rules. A 2048 MeshPart color-map test remained grey in source notes, so the source recommended 1024 for color and Play-client verification above that. Mark this as a local observation, not a platform guarantee.

## Pitfalls
| Symptom | Cause | Fix |
|---|---|---|
| Mesh is rotated/mirrored | Assumed axis mapping | Run asymmetric nose/post export test through exact importer |
| Correct mesh, wrong pivot | Applied location or origin was not functional | Build at origin or preserve axis origin; verify imported `PivotOffset` |
| Bevels missing in Studio | Export modifiers disabled | Set `use_mesh_modifiers=True` and compare evaluated triangle count |
| Model is white/grey | Texture not embedded/linked, wrong color mode, upload permissions | Explicit path mode/embed/color options; inspect imported texture and ownership |
| Collision catches on decoration | Default fidelity or collision flags wrong | Set CollisionFidelity and use invisible gameplay collider only when design requires |
| FBX and GLB differ by 180° | Different orientation behavior | Test each format; source notes observed a distinct GLTF mapping |
| Asset works in Studio but not live | Ownership/group permission or asset moderation | Verify live owner and moderation status; never assume an upload receipt means usable |

## Before you finish
- [ ] Exact export/import path and version are recorded.
- [ ] Asymmetric orientation, scale, pivot, normals, and collision are verified.
- [ ] Export properties are explicit and supported by installed Blender.
- [ ] Texture/color and mesh count are checked in Studio/Play.
- [ ] Approved upload produced a real recorded ID; no guessed IDs or unlicensed assets.

## Source files used
Adapted from `roblox-blender-export/SKILL.md`, `blender-export/SKILL.md`, `blender-export-pipelines/SKILL.md`, and `roblox-asset-pipeline/SKILL.md`. Exact export settings and measured mappings are source-local observations dated 2026-11; revalidate for current versions. Source location: `Roblox-AAA-Ultimate/skills`.

## Workflow
1. Save a source scene and a repeatable export script. Export only the intended collection/selection; do not disturb other scene collections.
2. Run an asymmetric orientation test through the exact export/import path. Inspected FBX notes observed Blender coordinates mapping into Roblox as `(-x, z, y)` for their tested settings; re-test if settings or format change.
3. For a tested FBX path, make options explicit: Forward `-Z`, Up `Y`, path mode `COPY`, embed textures enabled, unit scale, add leaf bones disabled, and bake animation only when exporting animation. Verify these against installed Blender version and importer.
4. In Studio's 3D Importer, verify scale unit `Studs`, world forward `Front`, world up `Top`, pivot, anchoring, textures, and collision fidelity. Inspect `PivotOffset` and play placement before reuse.
5. Keep color-map, mesh, and model IDs from actual upload results in a project-owned registry. Never manufacture or guess IDs. Uploading/publishing assets is irreversible enough to require explicit approval.
6. Record source creator and license for every imported asset. Use an asset only when its rights and ownership are clear.

## Finish check
Compare source and imported bounds, orientation, palette, material, triangle count, pivot, and collision. Roblox asset rules and upload quotas change; verify current Creator Hub documentation before batching uploads.
