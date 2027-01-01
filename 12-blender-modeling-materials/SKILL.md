---
name: roblox-blender-modeling-materials
description: Model stylized Roblox props and characters in Blender with verified scale, topology, palette, and triangle budgets.
---

# Blender Modeling and Materials

## When to use / when not to use
Use for custom props, hero items, creatures, kits, stylized meshes, texture/palette design, and mesh optimization before Roblox import. For a simple static blockout, Roblox parts or Cube may be faster; for a rigged creature or exact pivots, Blender is the source pack’s preferred route. Do not choose Blender solely because the asset is 3D, and do not reuse generated meshes without checking topology, license, moderation risk, and final style.

## Ordered modeling procedure
1. **Create an asset brief.** Record reference image, silhouette, approximate dimensions in studs, gameplay distance, animation needs, pivot, collision style, palette, and target platforms. Ask before changing the chosen style or using a paid generator.
2. **Set scene and scale.** Use Unit System `None`, Unit Scale `1.0`, degrees, and model in studs. Source notes state `1 Blender unit = 1 stud` and `1 stud = 28 cm`; a Roblox player is about 5 studs tall. Confirm scale with a measured primitive through the actual importer.
3. **Choose object breakup.** One Blender object should become one intended MeshPart. Join pieces that share a material and never move apart; keep independently turning pieces (turret head/barrel, hinge, tool grip) as separate objects with origins on their actual pivots.
4. **Set a geometry budget before detailing.** Source guide’s hard per-mesh maximum is 20,000 triangles. It gives starting bands: small prop (≤4 studs) 50–300 tris; medium 300–1,500; landmark 1,000–5,000; hero up to about 10,000. These bands are source guidance; scene count, animation, collision, and device profile still govern.
5. **Build for silhouette at game distance.** Start from primary forms. Source’s chunky cartoon notes use flat shading, 6–12 segments around curves, and 1–3 bevel segments on visible edges. A one-segment bevel raised a simple box from 12 to 44 triangles in a measured example. Bevel selectively, typically pieces wider than about 1 stud or edges whose angle exceeds 40° in the source recipe.
6. **Use the right detail density.** Source notes estimate detail under about 4 screen pixels averages away; the example at 15 studs and 70° FOV maps 1 stud to about 36 px. Test at actual camera distance. Avoid tiny eye/spike detail that vanishes after import.
7. **Create materials intentionally.** For reliable flat colors, a palette PNG is the default source approach: put swatches in an sRGB image, map each face inside a swatch with at least 2 texels margin, and keep MeshPart color white. Packed textures at or below 1024 px were suggested for grain/logos. Do not assume Principled Base Color or `MeshPart.Color` tints a textured mesh correctly.
8. **UV and bake.** Unwrap/pack islands, preserve texel margins, and use a reproducible bake. Source field note: an emission/AO/edge-wear Cycles bake produced a 1024 map in about 6 seconds on CPU in Blender 5.2; this is machine-specific, not a performance target. Emission bake values are linear; source observation recommends converting sRGB channel values with `c ** 2.2` to avoid washed-out exports.
9. **Validate topology.** Recalculate normals, inspect nonmanifold/open edges, remove internal faces only when occlusion is proven and collision remains correct, and count evaluated triangles after modifiers. Source test of a remesh voxel creature: depth 4 about 1,200 tris, depth 5 about 5,900, depth 6 about 26,000 (over Roblox’s 20,000 mesh maximum). Use the model’s longest axis when choosing density.
10. **Review as a family.** Render a contact sheet with consistent lighting and compare silhouette, scale, color, and tier differences. At 128 px preview, distinct tiers should read by shape as well as tint. Reject near-duplicates rather than relying on palette swaps alone.

## Blender check script pattern
```python
import bpy

def evaluated_triangle_count(obj):
    depsgraph = bpy.context.evaluated_depsgraph_get()
    evaluated = obj.evaluated_get(depsgraph)
    mesh = evaluated.to_mesh()
    try:
        mesh.calc_loop_triangles()
        return len(mesh.loop_triangles)
    finally:
        evaluated.to_mesh_clear()

for obj in bpy.context.selected_objects:
    if obj.type == "MESH":
        count = evaluated_triangle_count(obj)
        if count > 20000:
            raise RuntimeError(f"{obj.name}: {count} triangles exceeds source mesh limit")
        print(obj.name, count, tuple(round(v, 3) for v in obj.dimensions))
```
Check the limit against current Creator Hub rules. This script counts evaluated geometry for selected meshes, but does not validate rig weights, topology, UVs, asset rights, or Roblox collision.

## Palette atlas pattern
Build one material with an image texture, assign a stable face material index during modeling, then write each polygon’s UVs into its assigned swatch’s inset rectangle. Source notes advise 2 texels of margin to reduce bleed. Keep image colors tagged sRGB; preview both Blender and Roblox because Studio can render brighter. For glow, source notes recommend separate flat `<Part>_Glow` objects imported as untextured Neon; Neon itself does not illuminate the room.

## Pitfalls
| Symptom | Cause | Fix |
|---|---|---|
| Model exceeds budget after export | Bevel/subdivision/modifiers were not counted | Count evaluated triangles after modifiers and export settings |
| Asset looks smooth/round in a chunky style | Too many segments or smooth shading on hard edges | Flat-shade hard faces and spend polygons only on visible curves |
| Color imports white/grey | Base color, color space, vertex-color option, or texture path mismatch | Use controlled palette/texture, explicit FBX color option, and verify in Studio |
| Thin detail disappears | Feature is below play-distance pixel size | Increase silhouette/detail scale using actual camera projection |
| Mesh parts flicker at seams | Coplanar overlap or stacked surfaces | Separate/offset geometry or remove hidden face after collision review |
| Part looks correct in render but clips in play | Only beauty view was checked | Compare bounding box, collision, camera distance, and 16-view/contact-sheet views |
| Blender-generated asset is dense and hard to edit | Raw generative output used directly | Retopo/decimate, fix normals, remove interiors, and validate license before import |

## Before you finish
- [ ] Scene scale and object pivots are intentional and documented.
- [ ] Evaluated triangle count is below 20,000 per mesh and within a project budget.
- [ ] Normals, manifold status, UVs, texture margins, and palette are checked.
- [ ] Silhouette reads at actual gameplay distance and in family contact sheet.
- [ ] Asset source/license and any unverified Blender/Roblox behavior are recorded.

## Source files used
Adapted from `roblox-blender-export/SKILL.md` (sections on scale, topology, triangle bands, color, bevels, voxel remesh, and render review), `blender-modeling/SKILL.md`, `blender-materials/SKILL.md`, and `blender-game-assets/SKILL.md`. Source location: `Roblox-AAA-Ultimate/skills`.

## Workflow
1. Confirm asset role, silhouette, viewing distance, collision needs, rigging, palette, and target platform before modeling.
2. Use Blender units to match Roblox studs: source notes specify 1 Blender unit = 1 stud and 1 stud = 28 cm. Keep the scene unit setup and scale explicit.
3. Build clean, outward-facing geometry. Roblox mesh guidance in the inspected source states a hard limit of 20,000 triangles per mesh; target lower where the scene allows and check the current asset rules.
4. Keep separate origins at functional pivots for rotating parts. Remove unseen internal faces only when they are fully occluded and not needed for collision.
5. For chunky stylized forms, use flat shading, around 6–12 curve segments, and 1–3 bevel segments only on visible edges. Source measurements show bevels can raise a simple box from 12 to 44 triangles; count after modifiers.
6. Prefer a controlled palette texture or a small packed texture. Source guidance gives example density: 256 px for about 5 studs, 512 for 10, and 1024 for 20. These are planning references, not universal limits.

## Validation
Apply/inspect modifiers, normals, UVs, dimensions, pivots, and per-mesh triangle totals. Render a contact sheet at likely play distance. For avatar assets, use the current Avatar Setup requirements rather than general-prop budgets.
