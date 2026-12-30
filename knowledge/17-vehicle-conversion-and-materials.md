# 17. Vehicle conversion FS19 → FS25: models, materials, textures

[← Overview](../README.md)

Learned while converting an FS19 tipper trailer to FS25 (November 2026). Status markers as everywhere: ✅ confirmed in game · 📖 read from game files (shaders, XSD, base-game XML) · ❓ assumption.

## Workflow without Blender

- Open the FS19 i3d once in **GIANTS Editor 10** and save it → geometry is in the FS25 format (`.i3d.shapes` version 10). Everything else can be scripted. ✅
  - GIANTS Editor merges materials whose FS19 textures are missing (they become identical) and reassigns `materialIds` – e.g. a drawbar or decal suddenly uses the body material. Take the scene and `shapeId`s from the saved file but `<Files>`, `<Materials>` and every shape's `materialIds` from the FS19 original (nodes are in the same order). ✅
  - FS19 `.i3d.shapes` are version 5 and parse with the same reader; writing them as v10 yourself works for geometry, but the editor also adds convex collision data (`cm` attachment) to compound collision shapes – keep the editor step. 📖
- **Reading `.i3d.shapes`:** the pure-Python reader of [blender-i3d-importer](https://github.com/nadine-brinkmann/blender-i3d-importer) (GPLv3) works without Blender (`i3d_shapes_reader`, `i3d_shapes_models`, `_cipher_keys`).
- **Writing `.i3d.shapes` v10** (own writer, verified by a byte-identical read→write roundtrip ✅). Shape entity layout:
  name (int32 length + bytes, pad to 4) · id · bounding volume (4 floats, not for type 5) · cornerCount, numSubsets, vertexCount, options · `vtxCompression` float (v ≥ 9) · subsets (4 × uint32 + one float UV density per present UV set) · **material slot names** (uint16 length + bytes, pad to 2, then to 4) · indices (uint16 if vertexCount ≤ 0x10000, else uint32; pad to 4) · positions · normals · tangents (4 floats) · UV sets · vertex colours · skinning (weights only if not single-weight, then index bytes) · generic data · remaining attachment bytes unchanged.
  File: header `[version, 0, seed, 0]`, then every chunk (count; per entity type, size, data) encrypted separately with a running block index.
- Check results without starting the game: rasterise the mesh to a 2D sketch (orthographic, colour per subset, optional texture overlay).
- Limits: reordering, hiding, recolouring and adding simple quads works; real modelling or new UVs need Blender.

## Materials

- **Washed-out colours:** every `vehicleShader` material needs `<Texture>` pointing to `$data/shared/white_diffuse.png`; remove the FS19 `diffuseColor`. ✅
- FS19 `_specular` and FS25 `_vmask` have the **same channel layout**: R scratches, G baked AO, B dirt. Renaming is enough. 📖✅
- **FS19 colorMask rule** (FS19 vehicleShader): `uv.y < 0` → paint zone `colorMat[floor(uv.x)]`, otherwise `DetailArray[floor(u) + floor(v)*8]` (fixed materials, e.g. 2 chrome, 5 rubber, 8 silver metallic, 14 wood, 21/22 red/orange reflector). Using only `floor(u)` gives wrong zones. 📖✅
- **Colour configurations need slot names in the `.i3d.shapes` file** (one per subset). Names only in the i3d XML give "Failed to find material by material slot name". Split each colorMask mesh into one subset per zone and write the slot names. ✅
- Official brand colours: `data/shared/brandMaterialTemplates.xml`; own templates in the modDesc `<materialTemplates>` with `parentTemplate` (`calibratedPaint`, `wood2`, `silverScratched` …). Detail templates: `data/shared/detailLibrary/materialTemplates.xml`. 📖
- Decals must not sample the body vmask with UV1 (smeared). Base-game way: `customShaderVariation="vmaskUV2"` with the body vmask as glossmap – the decal's **second UV set** points to the body texture under it, so decals get the same dirt as the wall. FS19 decals already have that UV2. Add `alphaBlendingClipThreshold 1` and detail maps (`metalPainted_diffuse/_specular`, `flat_normal`). ❓
- Base-game decal shapes use `castsShadows="false"`; with shadows the thin decal layer looks noisy. ❓
- FS19 reflectors (variation `reflector`) have UV1 spread across the whole texture (old DetailArray tile), so the body vmask gives random dirt there. A plain square mask gets stretched enormously by those UVs (big blotches; tiny UV2 areas turn fully brown). Measure world size vs UV size per triangle first: FS19 reflector UVs were uniformly scaled but partly rotated 90°, so per-region pre-stretching produced wood-grain streaks. A square own vmask (R=0, G=255, B=direction-less grain at real-world scale, uncompressed) works. Decals whose UV2 matches the body stay on the body vmask. ❓
- Bare metal (silver parts) needs much less dirt than paint – the same mask value reads as thick stuck mud on metal. Lower it (~30 %) only where the texture area is not shared with painted parts. ❓
- **A vehicleShader material without detail maps shows the engine's default detail texture** – a test pattern with numbers and crosshairs, plus glitter. Give every material its own `detailDiffuse/Normal/Specular`. 📖
- **Reflectors like the base game:** copy the `reflectorYellow/Orange/Red` templates from `detailLibrary/materialTemplates.xml` (colorScale, `clearCoatIntensity 0.25`, `clearCoatSmoothness 1.0`, detail maps `nonMetallic/reflector/reflector_diffuse/_specular` + `flat_normal`) – this gives the prismatic honeycomb look. Base-game trailers do not use the `reflector` shader variation. ❓
- Collision masks: FS19 `8397058`/`8194` → `collisionFilterGroup 0x10004`, `collisionFilterMask 0xfe3ffb83`; `1073741824` → `0x40000000 / 0x20000000`. ✅
- HD warning stickers: FS25 atlas `$data/shared/assets/assetLibraryStickers_diffuse` (4096², 16 × 8 cells of 256 px). ✅

## Textures: what FS25 shows that FS19 hid

- **Clear coat reveals normal-map compression blocks** of old textures as speckles in highlights. Fix: replace isolated deviating pixels in flat surroundings with the local median (e.g. 13 × 13 window, only where ≥ 70 % of the window is flat). ✅
- **Dirt formula** (FS25 vehicleShader, vmask B): `dirt = linearstep(1-d, 1.5-d, B)`, `dust = B * d` (`d` = dirt amount 0–1). Small B values already give visible dirt, **including the rough dirt normal and specular**. 📖✅ Consequences:
  - A thin dirt film everywhere makes the whole paint look grainy. Use spots with **B = 0** in between, like base-game trailers.
  - DXT1 quantises B per 4 × 4 block → mosaic. Store a hand-made dirt vmask uncompressed (BGRA8 with mipmaps). ✅
  - Distribute dirt by **world height** (rasterise vertex height into UV space): dirty at the bottom and chassis, almost clean at the top; base-game covers have B ≈ 0. ✅
  - Convert any copied grain/noise to **texels per metre** of the target model; mirrored tiling shows as a kaleidoscope once you threshold it – generate non-tiled noise instead.
- **Base-game dirt is hand-painted and instanced per panel:** e.g. on the Rudolph DK 280 RP all wall panels of one kind share one UV rectangle in the vmask (stored upside down), with dirt collecting at each panel's lower edge. Procedural noise does not reach that look; transferring such a panel rectangle onto your own panels (between the struts, cropped to real-world scale) gets much closer. ❓
- **Repeated dirt on instanced UVs:** old models often share one UV area between both sides and mirrored halves, so a hand-painted dirt pattern repeats (and mirrors). Without re-unwrapping: add a **second UV set used only by the vmask** (`customShaderVariation="vmaskUV2"` on every material using that texture): UV2 = frac(UV1) scaled into part of the vmask, and each instance gets its own area in the freed space. Give every visible wall face its own full-resolution area – squeezed areas look washed out. Against repetition, combine two source crops per panel with `max()` (keeps edges crisp; averaging blurs). The normal map stays on UV1. ❓
- **Detail textures are world-space:** `detailDiffuse/Normal/Specular` are sampled triplanar from `localPosition` (1 tile = 1 m), independent of the UVs. Useful for even surface structure (e.g. tarp weave) on badly unwrapped old models. 📖 ❓ (result in game not confirmed yet)
- **No paint wear on the body:** FS19 masks often have an empty R channel (scratches/wear), so FS25 shows almost no wear there. Base-game masks (Rudolph) use thin bright lines along UV island borders and bevels plus a little surface noise (mean ≈ 2/255, p99 ≈ 50). Generate it: only on painted materials, edges = island border (2 px) + bevels detected from the normal map (tilt > ~0.22), broken up by fractal noise, stronger low on the vehicle; on large wall panels add light wear increasing downwards and a few fine horizontal scratches. Combine with any existing R by max(). **Keep it at the reference statistics** – surface noise and scratches on large panels turned into big pale blotches at high wear in game; edges of struts/frame only, mean ≈ 2/255, p99 ≈ 50, was still too much when concentrated on the struts; mean ≈ 1, p99 ≈ 22 is the current try. Wear concentrated on narrow parts reads much stronger than the same statistics spread over a whole vehicle. ❓
- A colour configuration applies the whole material template, including detail maps. Keep own detail maps with `<material materialSlotName="…" materialTemplateUseColorOnly="true"/>`. 📖

- **Keep the mod size close to comparable base-game vehicles.** FS25 itself uses **BC7** (DDS DX10, DXGI format 98, e.g. `dashboardSymbols_diffuse`). BC7 keeps a hand-made dirt channel nearly lossless (~1.6/255 mean error) at ¼ of the uncompressed size – use it instead of uncompressed masks. **Not for textures that need transparency:** a BC7 decal texture rendered with its alpha ignored (black rectangles, flickering overlapping decals) – keep decals as DXT5/BC3 with a classic DDS header. ✅ Self-written BC7 files log `(BC7) has undefined channel count, assuming 3 channels`. Base-game DDS files carry a block in `dwReserved1` (bytes 32–75): magic `D9 E8 8A 28`, `0`, then `8` (DXT1) or `12` (every base-game BC7, including decals with alpha), then a 16-byte checksum (not the file MD5). Writing magic + 12 + MD5 of the image data is the current attempt to silence the warning (and probably why BC7 decals lost their alpha before). ❓
- **Blocky patches on long, thin parts (drawbars, ladder steps, frame rails):** old models put long parts on UV strips only 2–16 px wide. The DXT1 normal map breaks the bevel lines at the strip edges into 4 × 4 block dashes and the baked AO is noisy along the strip – FS25 clear coat makes both visible as stepped dark rectangles. Fix without re-unwrapping: find triangles with a small UV height and a long edge (> 4× height); for horizontal strips replace each texel row by its median **along** the strip (vertical strips: per column), including a 1 px border, skipping texels shared with wide triangles. This keeps the cross profile (bevel) and removes blocks and noise. Do it for the normal map (UV1) and the AO channel, renormalise normals and save as **BC7** – DXT1 would bring the blocks back. ❓
- **Deblocking old DXT1 textures:** re-saving as BC7 alone does not help – the 4 × 4 blocks are already in the data. Clean first: an edge-preserving **bilateral filter** (radius 4, spatial σ 2, value σ 10) removes the small block steps and keeps bevels; smooth low-frequency areas such as tarp wrinkles additionally (Gaussian σ ≈ 4 inside the island, then renormalise). Baked AO often has a noisy 1–3 px seam at UV island borders that shows as dark notches on edges: rasterise UV coverage, erode 2 px as "trusted", refill the ±2 px seam from the nearest trusted texel. Then save as BC7; keep textures with alpha as DXT5. ❓
- Small FS19 stickers with text (type plates) cannot be upscaled meaningfully – redraw them (render text at 4× and downscale), place them in an **unused area** of the same decal texture and move the quad's four UVs there: more pixels without a bigger texture. ❓
- Upscaling blurry safety signs that have no base-game equivalent (fire prohibited, flammable, vacuum gauge sign) without any image generator: take the quads out of the decal mesh into a new shape with its own small texture. Lanczos to 2× the target size, then (a) for pictograms a *soft* mapping onto fixed colour pairs "old colour → clean base-game sticker colour" (weight exp(−d²/0.06); add a grey pair for thin strokes or they vanish), (b) for two-colour signs with thin text a luminance sigmoid between the darkest 3 % and the 90 % quantile from black to yellow (hard k-means palettes swallow the text), (c) metal type plates Lanczos + unsharp mask, desaturated; finally downscale 2:1. Base-game sticker colours measured: yellow (1.0 0.92 0.05), red (0.87 0.03 0.09), black (0.02 0.02 0.02). Where the base game has an equivalent, place base-game cells as squares via an affine UV→position map of the old quad (model and texture aspect ratios can differ). ❓
- Stickers on a slightly curved wall: fit the plane per sticker from ray hits on the wall and place it ~1.2 mm in front. One plane for a 0.45 m tall strip ended up 0.3 mm *behind* the panel in places (sign clipped diagonally). ❓
- Dark blotches or wavy streaks on a long frame face usually come from foreign atlas islands sharing the texels under its UV strip (AO, dirt and normal-map relief of other parts). Do not paint over shared texels: find a free atlas area (rasterise UV0 of every material using the same vmask and normal map, 8 px margin), paint a clean strip into the vmask *and* the normal map (AO as a per-row profile, dirt mirrored from an undisturbed piece, normal map averaged per row with zero x tilt so mirroring is safe). If space is short, split the face lengthwise and map the halves mirrored onto the same short strip; new mid vertices in a skinned mesh get the averaged bone weights (linear skinning keeps the beam straight) and are inserted at the end of subset 0, shifting later indices and subsets. ❓
- Before upscaling a texture, rasterise which UV areas the shapes actually use – old decal atlases often contain unused parts (e.g. warning symbols that already come from the game's sticker atlas).

## Configurations

- Yes/No options: `isYesNoOption="true"` on the container (cover, design2, trailer …); the first entry is "No". ✅
- **Hiding parts of a merged mesh:** each vertex has one bone. Add a `TransformGroup` at identity under the same parent, append it to `skinBindNodeIds`, move the part's vertices to that bone, then `objectChange` it. ✅
- **Removable cover:** put the `objectChange` on the cover's **parent** – the `toggleCover` animation resets the visibility of the cover node itself. ✅
- **Rim colour:** `<rimColorConfigurations useDefaultColors="true" price="…">` with `rimColorConfiguration materialTemplateName="…"` (`RIM_DEFAULT`, `RIM_CONFIGURATION_CHROME`, `RIM_CONFIGURATION_BLACK`, `SHARED_GREYLIGHT` …). ✅
- **Own hub colour selection:** in `<wheels>` `<hubMaterial useDesignColorIndex="4"/>` plus a `designColor4Configurations` block without material slot. `hubMaterial` accepts `materialTemplateName`, `useBaseColor`, `useRimColor`, `useDesignColorIndex` (1–16); `designColor` … `designColor16Configurations` exist. ✅
- **License plate:** replace an FS19 modelled plate by an empty `TransformGroup` at the plate centre (rotation `0 180 0` at the back) **in the same place in the scenegraph** (keeps all index paths valid) plus `<licensePlates><licensePlate node="…" position="BACK" preferedType="ELONGATED" placementArea="top right bottom left"/></licensePlates>` (base game: `0.1 0.27 0.1 0.27`). ❓
- **Plate lights** (`plateNumberLight01`): base-game orientation is `rotation="-90 0 -90"` on the left (−x) node and `-90 0 90` on the right (+x) – both shine inward. ❓
- **Drawbar springs:** base-game springs are a plain cylinder with end eyes – the coils are in the texture – stretched by a `movingPart` with `scaleZ="true"` towards a reference node. When swapping, measure the rest length (node → `referencePoint`) and only stretch the new mesh slightly, or the painted coils pull apart.Split old and new parts by **connected triangle groups**, not by a z cut (a z cut clips the turnbuckle eye and leaves bits of the old hooks). Turn the front hook so it lies **perpendicular** to the eye it hangs in (rotate normals/tangents too), move the hooks undeformed and stretch only the coil body, and shear so both hook tips sit on the node axis – base-game spring meshes are modelled slightly offset. Keep the source normal map for the coils; recolour through a material that uses it. ❓
- **Material per configuration option:** any `…Configuration` accepts `<material materialSlotName="…" materialTemplateName="…"/>` (also `sourceMaterialSlotName`/`targetMaterialSlotName`, `useDesignColorIndex`; schema type `VehicleConfigurationDataMaterial`). Detail-library templates such as `reflectorYellow/Orange/Red` work as template names. Combine with `objectChange` for options like "warning stripes: none / yellow bottom / yellow bottom + top corners / orange … / red …". 📖 ❓
- **Lamp guards around shared lights (ReferenceNode):** base-game lights such as `lizard/rearLight31` are ReferenceNodes; their size is in their own i3d (rearLight31: x ±0.215, depth y 0..0.084, height ±0.076; local y = backwards, z = down). Build the cage from boxes in that lamp space inside a new TransformGroup next to the ReferenceNode with the same translation/rotation. For checking, place the light i3d with the ReferenceNode world matrix into the preview, and check what already sits in the cage volume. ❓
- **Take decal shapes along when making a part switchable:** screw heads are often separate decal shapes (`screws_decals`, `meshAffectedscrews*_decal`) next to the merged mesh. If only the mesh part is moved, the screws float in the air when the part is off. Search every shape (including those with `decalLayer`) for triangles inside the part's box and move them too. ✅ (seen in game)
- **Switchable part cut out of a mesh can leave a hole:** when an original part (e.g. a reflector band sitting in a recess of a rail) is moved into its own shape so it can be hidden, it is often the only surface there. Add a filler with the same geometry in the surrounding material (with that colour slot, so colour options still apply) as a sibling node, switched exactly the other way round. ✅ (seen in game: hole without the filler)
- **Moving an add-on part from one vehicle to another (drawbar step):** build a reference frame per drawbar arm from plane cross-sections (intersect triangle edges with z = const; vertex samples miss long triangles): centre line, direction in x-z, top/bottom edge, width. Rotate the part about y from arm A to arm B, keep the height relative to the top edge, stretch the part below the top edge to the new arm height, stretch inside / shift outside across the arm. A z-slice of a slanted arm is wider than the true width (÷ cos), so check the clamps in a top view limited to arm height. Take the source materials with their base-game textures along (the UVs only fit their own vmask). ❓
- **Window in a front wall without rebuilding it:** if the space between the stakes is free, take every triangle of the body bone that touches the window rectangle and lies fully within the wall depth out of the merged mesh; keep one copy as "original" and one per window size clipped against the rectangle (4 half-planes, attributes interpolated). A reveal from the smallest to the largest wall z hides ribs at the edge. With two LOD levels, put a LOD group (0/50 m) under the LOD0 bone with own wall variants per level. Check what lies behind the hole first. ❓
- **Adding warning stripes where the original has none:** ray-cast the wall cross-section in x per height to find a flat rib, then find the z ranges between stakes/joints where the whole band height lies on the same x (±1.5 mm). Put the band 3 mm in front of the surface as the **last child of the wall node** (it follows an opening side wall, and existing index paths stay valid). Build it from ~0.2 m pieces with their own vertices and take the **UVs of the wall underneath** (barycentric) so normal map and vmask match without a new texture; tangent from the UV gradient. Material: copy of the wall material with the reflector detail maps, colour per option through the `reflectorYellow/Orange/Red` templates on the slot. In the base-game Brantner trailers the side wall is not always in the main mesh: on the DD 24073 it is the separate shape `doorLeft/doorRight`, on the Z 18051 the bone `doorLeft` of the merged mesh (the LOD1 bone `doorLeft_lod` is its child, so one shape under the LOD0 bone is enough). 📖 ❓
- **Independent decal options:** old mods often stack decal variants as parent/child nodes (same shape, one material per atlas, each atlas holding only its part). Hiding the parent hides the child, so move the child to its own node at the **end of the group** (keep its combined translation) – other index paths stay valid. A colour variant needs no new geometry: same shape, material copy pointing to a recoloured atlas copy (e.g. white badge with cut-out letter → red badge with white letter: fill holes of the opaque area, colour = α·red + (1−α)·white, alpha 255 inside). ❓
- **Cutting a window into a surface without Blender:** move the affected triangles into two new shapes (full / with hole) as children of the original node and switch them via `objectChange`. Hole: clip each triangle against four half-planes (left, right, top-middle, bottom-middle → convex pieces), interpolate all attributes barycentrically, keep winding along the face normal. Glass: base-game window material (`$data/shared/window_diffuse.png`, `window_vmask.png`, `default_normal.png`, alphaBlending, detail `clear_diffuse`/`flat_normal`/`grainSmall_specular`), double-sided. Parts of a skinned merged mesh can be moved out the same way: put the new unskinned shapes **under the bone node** with positions = bind pose minus the bone node's world position; copy an existing unskinned shape with the same UV sets as template for the shape entry. ❓
- **Switching part of a shape:** move the triangles into a new shape (new shapeId appended to the .shapes) and link it as the **last child** of the old shape node – no other index paths move; add an `i3dMapping` for `…|0`. 📖 ❓
- **Moving parts to another colour zone** (e.g. door latches from paint to silver): find connected parts (weld by position, union-find) inside the subset, select by size/height/bone, reassign triangles and rebuild every subset's vertex and index range (duplicate shared vertices, permute all vertex attributes). Always render a preview – holders of ladders or marker lights tend to slip into the selection. Measure size limits on the real part instead of guessing (hinge forks of 16 cm fell out of a "< 15 cm" filter, only the pins changed). To recolour only part of a piece (e.g. drawbar eye black from the shoulder on), print its cross-section profile along the axis, find the step and split triangles by their min/max coordinate at an existing edge loop – centroids fail on long side quads that span the whole shank. Long profiles may have vertices only at their ends, so a rule like "smallest |x| of all vertices > 0.75" also matches a full-width rail: always limit the extent too. ❓
- **Shared working lights** (`$data/shared/assets/lights/lizard/workingLightNN.xml`): the model stands on its foot (local +y), the glass faces local +z. Hanging under a beam and facing backwards on a trailer whose rear is −z: `rotation="160 0 0"` (180 = level, 160 = slightly down). Square ones with a foot: 08, 09, 11, 12, 14, 17, 22, 31, 32. 📖 ❓ Render the lamp against the beam in a side section before shipping: a tilted housing easily ends up inside the beam (paint visible through the glass). Near 180° about x, local z flips – moving the node backwards moves the housing forwards. For **vertical** mounting faces use a lamp whose back is the mounting face and whose glass faces local +y: `workingLight10` (14 × 14 × 6 cm, square) or `workingLight13` (19 × 12 × 3 cm, flat LED panel); on a face pointing −z use `rotation="-90 0 0"`. Their XMLs define no function; set it like the base game with `<sharedLight … lightTypes="1"/>` (1 = rear work light, 2 = front). A `<function name="WORK_LIGHT_BACK"/>` child made the lamp light up with the normal driving lights in game (seen in game); the `lightTypes` fix is not confirmed yet. ❓
- **Aiming a shared working light at a point** (e.g. into the load area as an option): take the mounting position from the body's collision boxes, put a TransformGroup under the parent of the front-wall collision (so it tips with the body), compute the direction d in the parent frame and, for a lamp whose glass faces local +y (workingLight10), use rx = −acos(d_y), ry = atan2(d_x/sin rx, d_z/sin rx), rz = 0 (rotation order Rz·Ry·Rx). Switch it with `lightTypes="1"` and a configuration. The `linkNode` itself must not be hidden – the log says "Shared light link node … is hidden!" (seen in game ✅); let the configuration toggle a parent group and keep the link node inside it visible.
- **Shared working lights give no light cone on their own.** 📖 `workingLight10.xml` (and similar lizard lamps) only defines a `staticLightCompound` (the glowing glass), no light source; with the link node fixed the glass lit up but the load area stayed dark (seen in game ✅). The cone comes from your own `<Light type="spot">` node registered in `<lights><realLights><high>` with the same `lightTypes`, as the base-game rear work lights do. A spot light shines along its local −z: to align it with a lamp whose glass faces local +y, put it under the link node with `rotation="90 0 0"`. ❓ (in-game test pending)
- **Dirt on decals and add-on badges:** decal materials using `default_vmask` never get dirty. Without new textures: set UV1 of every decal vertex to the body UV0 at the nearest body point (shapes whose material reads the body vmask with UV0; `trimesh.proximity.closest_point` + barycentric interpolation), then give the material the body vmask and `customShaderVariation="vmaskUV2"`. Map interior decals (far from the body) to a clean vmask texel. An emblem that looks two-tone is often split across two materials (part plain decal, part chrome) – check that all its triangles share one material. A well-made FS25 MAN mod uses chrome geometry for lettering and trim and one chrome decal (diffuse atlas + its normal map) for the lion emblem. ❓
- **Adding small parts without Blender** (bolts, nuts, rivets): build simple prisms (hex head 6 sides + washer, round head as a 10-sided frustum), append them to the merged mesh with flat per-face normals, winding matched to the normal, the **bone of the carrying part** (so they move with doors), the silver subset, then rebuild subset ranges. Point all UV1 to one flat normal-map texel and all UV2 to one clean vmask texel; the detail texture provides the surface. Take positions from the cross-section of the carrying profile. ~35 triangles per bolt. ❓
- **Extra fixed colour for one part** (e.g. a black drawbar eye on a red drawbar): add a subset with its own slot name, copy the painted material with a fixed colorScale, and append the new material id to the shape node's `materialIds` (order = subset order). ❓
- **Look things up in the schema instead of guessing:** `<game install>/shared/xml/schema/vehicle.xsd` documents every vehicle XML path; also `wheel.xsd`, `wheelHub.xsd`, `materialTemplates.xsd`. 📖

## Physics

- **Converted trailers creep slowly over the ground:** FS19 values are usually `solverIterationCount="10"` on all components, no `inertiaScale` on the light dolly/drawbar components and a `brakeForce` without load scaling. Base-game drawbar trailer (Rudolph DK 280 RP): `solverIterationCount` 15/25/25, `inertiaScale="6 6 6"` on the dolly, `"2 2 2"` on the drawbar, `<brakeForce force="0.7" maxForce="1.5" maxForceMass="18000"/>` (brake force grows with the load). 📖 (effect in game not confirmed yet)

## Reusing parts from FS22 mods (with the author's permission)

- FS22 `.i3d.shapes` are version 7; the same reader parses them and the v10 writer can re-emit them (add material slot names, `vtxCompression` 0, keep the 4-byte attachment tail). FS22 colorMask uses the same zone rule as FS19, so split by zone into subsets with FS25 materials. ❓
- Insert foreign subtrees **at the same child index** as the node they replace (wrap several in one group) so all other index paths stay valid; convert index paths used in the XML (`localHose`). Base-game Rudolph textures moved to `$data/vehicles/rudolphSohn/shared/` in FS25.
- When deleting `i3dMapping` lines with a regex, remember node paths contain `>` – `[^>]*` stops inside `node="2>3|10"`.

## Connection hoses

- **Parked hoses without plugs:** FS25 places the plug of a detached hose at `adapterNode` (base game: `<hose … node="hydraulicIn01" adapterNode="hydraulicIn01_connector">`, the TG is a child of the `*_detached` shape at the hose end). Hoses taken from older mods may have such nodes but no `adapterNode` in the XML. Check the adapter sits on the hose end (distance to the nearest vertex of the parked hose mesh). 📖 ❓

- **Moving a hose group to a model with different geometry:** copy the subtree unchanged into a wrapper TG. Put the wrapper at the target point with the target tilt. Set the inner node to old position − old pivot. Child positions and mapping suffixes stay the same. Insert at the **same child index** as the node it replaces, or every later path (i3dMappings, localHose node paths) shifts. ✅ (loads without errors; in-game look pending)
- **Parked hose meshes are rigid:** test them against the new chassis, for example a wide drawbar box. If one intersects, rotate that mesh about its plug point (the adapter TG): t' = p − R·a. ❓ visual result pending

- **FS22 Rudolph materials:** the FS25 base game ships the Rudolph shared textures under `$data/vehicles/rudolphSohn/shared/` (dk280Shared01/02, tdk301Shared01/02, tdk301SharedAlpha01/02, *Hoses_vmask). FS22 parts that use them can be mapped zone by zone: one subset per colorMask zone, each with a detail-library material and these normal/vmask maps. Check the folder in the game install first. ✅ (files present)

- **Shape names differ from node names:** the name inside `.i3d.shapes` often differs from the node name in the `.i3d` (node "Leitung", shape "tdk301RP_vis.001"). Key per-part rules on the shape ID or the node, not on the shape name. ✅

- **Base-game parts on a mod vehicle:**
  - Standalone nodes can be loaded by reference with `dynamicallyLoadedParts` (filename, node, linkNode, position, rotation). 📖
  - Parts merged into the main mesh, or hoses shaped to another frame, have to be cut out instead.
  - Skinned base-game shapes are stored in model space (rest pose). To make them static, clear the skinning flag, drop the weights and indices, and recompute the bounding volume.
  - **Also clear `SINGLE_BLEND_WEIGHTS`** and the high option bit `0x80000000`. A shape that keeps these bits without skinning data **crashes the game** without a log message when the vehicle loads, for example in the shop. ✅
  - **Don't warp hoses onto a different frame.** A piecewise-linear map also stretches the tube cross-section, and round hoses turn into flat ribbons. ✅ (seen in game)
  - Build your own tubes along anchor points instead: Catmull-Rom spline, parallel-transport frames, 8 sides. Thin out straight runs and map the UVs onto a straight hose island of the base-game vmask. Base-game hoses have their face normals pointing the same way as the vertex normals. ✅ (looks good in game)
  - Spline pitfalls: add points along long straight runs, near the corners and every 0.3 m, or Catmull-Rom bulges by more than 10 cm. Remove duplicate points. Check tube-to-tube distance (KD-tree) and tube centerline against the mesh (trimesh `ProximityQuery`) before testing in game.

- **movingPart roll:** The game orients the node using the direction to the `referencePoint` and "up" = the y-axis of the `referenceFrame` (Cylindered.lua, `localDirectionToWorld(part.referenceFrame, 0, 1, 0)`). If the node is rolled about its axis in the i3d relative to that frame (e.g. `rotation="0 0 90"`), the first update rolls it back, and skinned parts such as cylinder trunnions visibly turn by 90°. Fix: give the node the frame's roll in the i3d and counter-rotate its children. 📖 ❓ (fix untested in game)
- **Routing tubes through a frame:** sample a free-space grid (distance from each grid point to all triangles) to find the gaps that cross members leave. Pick a height per section (high in front, under the cross members at the rear), keep a fixed order in the bundle, and put clips where they touch a cross member or a rail.

- **Stair-step artifacts on old models (raster):** the cause is long parts on narrow UV strips, plus blocky DXT1/BC1 normal and AO data. What helps:
  - median along each strip (keep the cross profile);
  - refill the island rims of the vmask and pad 3 px outward, then smooth AO and dirt only over used texels;
  - store as BC7.
  - A vmask shared by several models needs the triangles of all of them.
  ❓ in-game result pending
- **Alpha-tested gratings:** build the mips so that the share of texels at or above the alpha threshold stays the same in every level. Plain box mips soften alpha, so the bars break up in small mips. ❓

## Converting sister models

- When a second model of the same family uses the same FS19 texture atlas (e.g. a longer tipper), port the finished material definitions of the first one by material name (prefix swapped) instead of redoing them; only the main normal/vmask files and UV2-only variations differ. Derive the vehicle XML from the finished one: resolve `i3dMapping`s first from the FS19 XML of the new model (paths stay valid after the editor save), then by node name, and drop features whose nodes do not exist yet. Run a consistency check (mappings resolve, material/file/shape ids exist, XML slot names exist in the shapes, texture files exist) before handing it out. ❓

## Porting materials between i3d files ✅
- A material's `customShaderId="N"` points at a `<File>` entry. When copying materials from another i3d, make sure the target has `$data/shaders/vehicleShader.xml` under exactly that id. If that id is a texture instead, the log shows `Failed to open xml file '<some>.png'` plus `custommap "detailDiffuse" is not referenced in variation "base"` for every material, and all shapes using them are invisible.
- FS19 collision masks (e.g. 0x2002, 0x802102) trigger `Missing collision group/filter mask bit 16 (VEHICLE)`. Working trailer values: components and collision shapes group 0x10004, mask 0xfe3ffb83; exactFillRootNode group 0x40000000, mask 0x20000000.
- `Texture was flipped with quality loss: <file>.dds`: the engine flips the image vertically on the CPU while loading (message lives in `ImageUtil.cpp`). BC1–BC5 can be flipped losslessly by reordering blocks, BC7 cannot. Why only some textures get flipped is unknown ❓. Saving the affected vmask as BC1 (as GIANTS exports in other mods do) removes the warning ✅.
- The BC7 warning "has undefined channel count" disappears when the DDS carries the GIANTS block in dwReserved1 (magic 0x288ae8d9, 0, channel count, 16-byte checksum) – confirmed in game.

## Closing an opening in a mesh (option "without grain door") ✅
- Move the add-on parts into their own shape (last child of the same node, same local coordinates) and toggle it with objectChange.
- Build fill quads for each side of the hole. Get their UVs from an affine map (x, y, 1) → uv fitted by least squares to the vertices of the surrounding face in the same plane. For planar-mapped panels the error is about 0, so paint and dirt continue without a seam.
- Filling only the hole is not enough when the removed parts are painted into the textures (AO in the vmask, normal map): their shadows show up on the fill. Rebuild the whole panel from fields instead, and let the affected field use the UVs of its neighbour field, shifted by one post spacing, with the seams hidden under the posts. Check beforehand by sampling the texture through the UVs into an image.

- **Flickering usually means two nearly coincident faces:** before deleting a flickering part, look for faces of another part with the same normal less than 1 mm away (here a strip's inner face at x 1.2121 against the body at 1.2120). Moving it a few millimetres is usually enough; deleting it leaves a hole. ✅ (cause found; fix not yet tested in game)
- **Mounting a part flush without flicker:** a face may sit almost on top of another one if their normals point in **opposite** directions (a trim's inner face, normal −x, 0.2 mm in front of a wall's outer face, normal +x). From either side one of the two is back-face culled or hidden. Only faces with the same normal fight. Does not hold for double-sided materials. ❓
- **Merging duplicate textures without loss:** first rasterize which texels each vehicle actually uses (pull each triangle's UV back into one tile; diffuse/normal use UV1, the vmask uses UV2 with `vmaskUV2`) and compare candidate pairs only on used texels. For decal sheets build an atlas by copying the DXT blocks 1:1 with offsets that are multiples of 64 px, so mips 0–4 stay bit-identical and only the small mips are recomputed. FS19 decals often reuse **one mesh for several configuration variants** with different materials – give each variant its own shape copy before remapping UVs. Point empty (fully transparent) quads at a transparent texel. ✅
- **Compacting a decal atlas:** group the used triangles into islands (overlapping pixel boxes), copy only the pixels **under the triangles** (plus a few px margin) – unused stickers sitting next to a logo drop out automatically. Treat islands as duplicates only if the **maximum** pixel difference is small (type plates that differ only in a model number have a tiny mean difference). The same logo can also appear twice with different anti-aliasing or a few px offset; no simple metric (max/mean difference, blur, 3×3 tolerance) separates that reliably from plates with different text, so look at the packed result and merge true duplicates through an explicit alias list (find the offset by search). Send empty islands and degenerate triangles to one transparent cell. Pack with MaxRects (90° rotation allowed; for a counter-clockwise rotation x' = y, y' = width − x), lowering the scale until everything fits; merge a second sheet that uses the same material setup and repoint its Texture fileId. Verify without the game by sampling old texture/old UV against new texture/new UV at barycentric points of every triangle. If another model copies parts from this one in a build pipeline, freeze the source first or the UVs get remapped twice. ❓
- **Decal atlas pitfalls:** assign triangles to islands by stored triangle centroids, not by "centroid inside the island box" (padded boxes of neighbours overlap). Treat only zero-area UV triangles as degenerate – single-colour stripe decals use real triangles of ~2 px². If a decal material also uses its own normal map on UV0 (e.g. chrome lettering), build a parallel normal atlas with the same layout and do not rotate those islands (stored tangents would be wrong). A decal material that reads a vmask on UV0 (no vmaskUV2) changes its dirt pattern when remapped. Check whether the decal has a second UV set matching the body UV underneath (common on FS22 decals); then keep the body vmask and set `customShaderVariation="vmaskUV2"` so the dirt follows the surface (default_vmask would remove dirt entirely). Large decal quads (gauges, logos) limit how far a sheet can shrink. ❓ When composing the atlas, never alpha-composite islands onto a transparent canvas: colour under alpha 0 becomes black, block compression (BC7/DXT) then speckles edges (seen in game as black dots in chrome lettering ✅) and mips darken borders. Paste the islands and bleed colour into all alpha-0 pixels from the nearest visible pixel.
- **Logos as 3D relief instead of decals:** a chrome decal with a raised normal map only looks right from the front; from below or the side it is flat. Good truck mods model badge lettering as geometry. Technique: extract the outline from the decal texture (alpha or brightness, upscaled, `cv2.findContours` with RETR_CCOMP + `approxPolyDP`), place the points on the real decal surface via barycentric lookup over the decal triangles (follows bends), extrude walls plus a small chamfer (inner ring offset by mitre), triangulate the top with holes (`mapbox_earcut`), copy the winding from the decal, use the same chrome material as nearby trim, and collapse the decal triangles. Check emblems for mixed materials first (the FS22 TGS lion was split across two decal materials). ❓ Note: FS25_manTGX18500 models lettering as geometry; other packs keep a chrome decal.
- **Colourable truck chassis:** split the black slot of the chassis mesh into connected parts and classify by shape and position (horizontal cylinders of equal cross-section = air tanks, upright cylinders at the axles = air bellows, thin tall parts at the axles = dampers, long low parts at the rear axle = trailing arms, centre under the cab = engine/gearbox, far outboard = tanks/boxes/steps). Render a preview per group, let the player choose what stays black, and apply the rule before chassis variants are copied so all of them inherit it. ❓
- **Slimming `.shapes`: weld duplicate vertices.** Parts built or appended with three own vertices per triangle bloat the file (about 60 bytes per vertex). Merge only bit-identical vertices (every attribute including skinning) within one subset, reset the subset vertex ranges, then compare all triangle corners before and after. For size reference: the base-game Rudolph family (3 trailers) is about 63 MB, about 4 MB of shapes each, 2048² normal/vmask maps as BC7 (5.6 MB) or 2.8 MB. ✅
- **Performance against base-game trailers:** Rudolph DK 280/TDK 301 and PWO 24 have about 45–78 visible draw calls, 40,000–60,000 triangles and **no light with `castShadowMap`**. Turn shadows off on converted FS19 lights (a point light with shadows renders six shadow views; FS19 plate lights did this with 0.4 m range). Base-game clipDistance: body, hoses, bolts 300 m, decals 30–50 m, grain/smoke effects 100 m. To cut draw calls, merge static shapes with the same parent and the same render settings into one shape (one subset per material), bake node scale (normals with the inverse transpose), then **recompute index paths like `0>3|12` in the vehicle XML** – they also appear outside `i3dMappings`. ✅

## Duplicating an assembly (e.g. three grain doors instead of one) ❓
- Read the parts from the skinned merged mesh (triangles per bone) or from separate shapes. Transform them into the **local frame of the target node** (inverse world matrix; rotate normals and tangents too). Store them as unskinned shapes under copies of the nodes (same rotation, translation plus offset).
- Duplicate in the XML for every copy: the animation parts, the `movingTool`/`movingParts`, the effect subtree, and a discharge node listing all effect groups. Copy effect subtrees as XML: shapes can share a `shapeId`, and `skinBindNodeIds` must point at the copied joints.
- Wall faces whose visibility changes per option: move them out of the original mesh into their own shapes, grouped by the bone/node that switched them before. Cut extra openings by clipping against rectangles and interpolating every vertex attribute.
- Append new nodes at the end of their parent, so existing `i3dMapping` index paths stay valid.

- **Ribbed wall, strip copies (no new wall geometry):** below a line inside a flat panel, clip the wall into vertical strips (attributes interpolated): centre (hole, guides), two side strips of equal width, rest. Horizontal ribs run straight through, so copies fit at the cut edges: "none" = side strip copied to the centre, "three" = centre (hole, guides, screws) copied to the sides. Keep strip edges clear of lugs/brackets; assign decals by centroid instead of clipping. A long hand lever of the centre door may cross a side door – drop the levers in the three-door variant. ❓
- **Merged mesh with blend indices but no weights:** vertices and normals are in bone space, so a detached part can be attached unchanged as a shape under its bone node; an LOD1 bone that is only offset becomes a child group with that offset inside the LOD group. ❓
- **objectChanges in trailerConfigurations:** use only `visibilityActive` and list every switched node in every entry (also in an otherwise empty entry), otherwise the inactive values of the other entries decide. If `trailer` is bound by `configurationSets`, add one set per option and base set. ❓

- **Baked AO next to removed parts:** the vmask green channel holds baked ambient occlusion, so removing a part (e.g. door guides) leaves dark bands on the neighbouring wall. Sample the vmask along a line via barycentric UVs before closing an opening, and replace the shaded neighbour areas with copies from an unshaded spot. ❓
- **Re-bending a mitred lever:** keep the shaft, rotate the miter ring about the corner point (intersection of the centre lines) by half the angle and everything beyond by the full angle; rotate normals/tangents too, working in world space (bone space → world → rotate → back). ❓

- **Option that moves the discharge point (tipping chute):** move every stream it affects, not only the rear one: grain-door stream, particles, discharge nodes and their copies (e.g. three grain doors), each by the same offset from its own position. ❓ A grain-door stream without chute belongs at the lower edge of the door opening, in the plane of the door plate (as in the base-game Z 18051), not at the rear stream offset.

## Turning a drawbar trailer into a semitrailer ✅
- Delete the front-axle and drawbar components, drop their bone triangles from the merged mesh and point skin references to deleted nodes at a node of the main component with the same pose; remove their mappings, the first two `<wheel>` entries per configuration, hubs, joints, collision pairs and drawbar-only animations (e.g. one driven by `componentJointIndex`).
- Take the kingpin height above ground from a base-game semitrailer: ground = wheel node y − tyre radius (compare the actual tyres). Balance the remaining axles like the reference (restLoad, initialCompression).
- Put the landing gear 2.3–2.5 m behind the kingpin, otherwise it hits the tractor unit. Separate nodes for legs and crank plus a `moveSupport` animation and `<support animationName>`; lengthen the travel by the frame height difference.
- When copying collision shapes, copy the attachment block too (cooked CPU collision). Geometry only gives "Non-cpu collision mesh … cooked at runtime" and the collision did not hold the trailer.
- Hoses on a semitrailer: socket nodes on the frame front with `isTwoPointHose="true" outgoingAdapter="DEFAULT" socket="…"`, no parked hoses. ❓ Do not put them on a tipping body (they lift with it); use a chassis bracket just behind the body front and below its lower edge.

## Transferring edits to a sister model ✅
- Textures can be transferred too. When a model shares parts with a finished one, find identical triangles (position clusters after a KD-tree offset) and copy **UV1/UV2, normal and tangent**. The finished normal map and vmask, including all touch-ups, then apply to the new model. Project nearly identical triangles onto the closest source triangle with the same orientation, comparing face normals rather than vertex normals. Decide **per part, not per triangle**, otherwise one part ends up as a patchwork of two textures. Parts without a counterpart keep their own textures through extra material slots, which are also listed in the colour configurations.
- First check whether a "new" model contains parts of a finished one. Measure vertex distances with a KD-tree per bone, take the median offset and measure again. One base-game trailer contained the whole body of its sibling, shifted by about 2 mm, with 82–90 % of vertices within 0.3 mm. An exact comparison using rounded coordinates finds nothing at such offsets, so always search with a tolerance or an offset.
- A similar UV layout does not mean identical textures. Compare 16-px blocks of the old normal and specular maps before reusing masks.
- Do not invent new selection rules. Instead, find the triangles of the finished model whose material changed: compare against an older state, keyed by rounded corner positions. Group them into parts, then search the sister model for **identical parts** (same triangle count, size ±2 mm, world x/y ±5 mm, any z). Copy the material per triangle from the nearest source triangle, measured relative to the part's corner. Check first that no identical part in the source exists both with and without the edit.
- Compute world coordinates of each shape from the i3d hierarchy (translation and rotation).
- For added geometry such as bolts, do not use "nearest part", because small neighbouring parts win. Use the build layout instead: if the sister model is longer by an extra panel, keep the parts at the same place and repeat the affected section shifted. Afterwards, verify that every bolt base sits on a surface.
- When the sister model shares the UV1 layout, reuse the finished vmask through `vmaskUV2` and build UV2 with the same rule. If there are more wall panels than free areas in the mask, map the extra panel onto the area of a panel on the **opposite side**, mirrored horizontally (u → U0+U1−u). The two are never visible at the same time. When checking, sample only outer faces: inner faces share UVs and look like repeats.

## Removing leftovers of a former variant (e.g. tractor-unit hydraulics) ✅
- Such parts often sit in a shared "additional parts" shape, not in the chassis mesh. List the connected components (triangle islands) of **all** shapes in the region, with bounding box and node name, before you decide where to cut.
- Render the candidate group in a highlight color from the side, top and rear. Hide occluders such as the wheel, fender and frame rails. Hoses can run far away (e.g. across to the frame centre) and only show up in a view without occluders.
- Run a proximity check: list the components within about 3 cm of the group. Small caps or plugs right next to the box usually belong to the group. Spring hangers and frame parts do not.
- Remove whole components that lie fully inside one of a few boxes, so the step is idempotent. Then rebuild the bounding volume.
- Afterwards check the **baked AO** (vmask G) of the surfaces behind the removed part: they now show its baked shadow as dark spots. Render a side view with a z-buffer that samples vmask G per pixel, before and after, and list the newly visible pixels per component. Fix without re-baking: on that surface's texels, raise only the coarse part of G (Gaussian σ ≈ 2–3 texels; σ 10 leaves dark rims) to the clean height profile (e.g. 85th percentile per height band). Only brighten, keep uniform shadow bands, re-encode only the changed DXT1 blocks and their mip blocks. With stretched, multiply-used UVs (frame rails) treat the whole face, not a z range. This is not idempotent, so apply it once.

## Detaching parts from merged meshes ✅
- In a merged mesh (`skinBindNodeIds` plus `blend_indices`, no weights), vertex positions are stored in the shape space of the merged node, not in bone space.
- If you put an extracted part as a new shape under its bone, convert the positions with inv(W(bone)) · W(merged node), and rotate normals and tangents with the rotation part. Otherwise the part is offset twice and floats away from the vehicle.
- Store images from the Icon Generator show such floating parts clearly, so check them for stray geometry.
- To make a part of a merged mesh switchable: cut its triangles (e.g. one subset) into a new shape under the bone. Take the positions from the world positions times inv(W(bone)). Rotate normals and tangents with the rotation that maps shape space to world space (Kabsch fit over the vertices; check that the residual is near zero, i.e. the part is rigid). Clear the skinning flags. Remove the subset and its material id from the merged mesh. Put LOD0 and LOD1 into their own LOD group with the original `lodDistance`. Verify by comparing triangle centres before and after (KD-tree). ❓

## Icon Generator notes ✅
- Open an item's configuration by double-clicking it (dialog "Configuration & State"). The configuration applies only to that single selected item. A multi-selection renders every item with its default configuration.
- Generate one item at a time: configure it, click Ok, then Generate. With the editor already running this takes about 15 s; the first start takes about 2 min.
- Driving it by UI automation in the background: clicking a tree item via accessibility does not select it ("Select at least one item"). Instead set the Search field to a unique name, then press "Select All" (it selects only the filtered items) and Generate. Check the timestamp of `store_<name>.dds` in the custom save directory to confirm the run.

### Cab displays and control levers ✅
- Converted cabs often render displays with the vehicleShader and a paint/metal detail map (calibratedPaint, clear coat). The screen then looks matte, glossy and washed out even at high texel density.
- The base game (Holmer Terra Dos T5-40) uses `$data/shaders/glowShader.xml` with variation `staticLight` for displays: only the diffuse and a flat normal map; `lightControl` defaults to 1, so the screen is always lit.
- For levers and joysticks use the base-game detail `detailLibrary/nonMetallic/plastic/plasticGearShift_*`.
- Split display faces out of merged meshes by their UV range into their own shape and material.

## Useful base-game references

- `data/vehicles/rudolphSohn/dk280RP/` – tipper with cover and a good dirt mask; `data/vehicles/kroeger/pwo24/`; `data/vehicles/fendt/vario700/vario700.xml` (`rimColorConfigurations`).
- `data/shaders/vehicleShader.xml` (FS25) and the FS19 version (colorMask rule, channel layout).

### Dashed bevel lines on wider faces
- Old FS19 normal maps often have dashed bevel lines on long faces that are wider than thin strips (20–60 px), plus stray dots 1–2 px outside the UV island. In game this shows as regular notches along beam edges. A median along thin strips alone does not catch them.
- Fix that worked: for each long, axis-aligned face take the per-row median along the face (include 2 margin rows where no other island lies); replace deviations that are less than ~4 px tall across the face (dashes), keep taller ones (brackets, bolts). Renormalize. ✅ visually in the texture, in-game check pending ❓
- The `Texture was flipped with quality loss` warning can also hit a BC7 normal map, with a header identical to unaffected files. Base-game normal maps (e.g. Rudolph, Kröger) are DXT1, so saving the affected file as BC1 is consistent with GIANTS assets. Use a high-quality BC1 encoder (e.g. quicktex level 18: mean error ~2 vs ~7 with etcpak's fast BC1).
- Same warning after re-encoding an edited vmask that originally shipped as DXT1 as BC7 (other BC7 vmasks of the same mod stayed silent): write an edited texture back in its original compression – here BC1 – and the warning is gone. ❓ (fix pending in-game confirmation)
- **Measuring a profile (e.g. a board's top edge):** cut the triangles with a plane (e.g. z = const in the middle) and read the section. Filtering *vertices* by position fails: long faces only have vertices at their ends, so a vertex filter on the middle section misses whole profiles (here a hollow top profile 10 cm higher than the outer bead, which led to a wrong correction). Measure end posts separately. ✅
- **Notching a new body around existing posts:** when the new body's end frames must clear the original board's end posts but its side wall must not, build the end wall/frame/fields with a separate inner-edge rule ("end mode": narrower below the post height, normal above) instead of changing the shared inner-edge function – otherwise the side wall gets pulled in as well. ✅
- **Open low-poly parts and `recalc_face_normals`:** after removing hidden caps from screw heads (open cone, open washer ring) to save polygons, Blender's `bmesh.ops.recalc_face_normals` over the whole object flipped many of these open parts inwards – in game the heads looked transparent/dark with only edges visible. Tag the faces you create with a known orientation (e.g. `create_cone` gives outward normals) in an int face layer and run `recalc` only on the other faces; create the layer *before* creating the faces, adding a layer invalidates existing face references. Check by connected components: winding normal vs. vector from the component centre. ✅ (tested on the build output)
- **Clean corner joints for tube/square-tube braces:** corner cubes read as very crude in game. Better at the same polygon count: build square tubes as prisms with **mitred ends** (cut each end by a line given as point + normal, intersect the two side edges with it): a diagonal cut vertically against the post, and horizontally at the centre of the cross tube so the cut disappears inside the tube; let the post end at the height of the joint and run the round tube over it (T-joint, tube end flush with the post). ✅ (cubes rejected in game test)
- **Rebuilding a reference layout from another model without copying it:** split the reference mesh by bone and by connected component, print each component's bounding box (and for flat plates/bars the outline corners), and map the positions into your own model through shared landmarks (e.g. bottom edge of the side board and the hinge height give a linear height map; x stays 1:1 when the hinge lines match). Rebuild each part as your own primitives (prisms from the mapped outlines, cylinders). Check moving parts with your own kinematics: a reference model may fake a motion (static cable), so anchor points may need to move to give a real solution. ✅

### AO blotches on beams, alpha-tested gratings
- Old AO (vmask G) on straight frame beams often has blotches and steps along the beam. Replacing each row by its median along the long face keeps the cross profile and removes them. Process both triangles of a quad together (same UV box), otherwise each half gets its own median and a diagonal seam appears.
- Alpha-tested gratings seen at a grazing angle show regular teeth/moiré. Mitigation: close the holes in mip levels where holes are below ~1.5 texels (colour = bar colour mixed with a dark see-through tone by coverage). Base-game alpha parts (e.g. Rudolph DK 280) use alpha test without `alphaBlending`; trying `alphaBlending="true"` on the grating material is untested ❓.
- **Bright perforated sheet flickers at medium distance:** mips that lose the holes unevenly leave a few random holes that jump with the camera (dark sheet on dark backing hides it). Keep real holes in mips 0-1 with constant hole coverage, close alpha from mip 2 on with the holes painted dark, and use one flat average colour (averaged in linear light) once the hole spacing is below ~4 texels. ❓ (simulated, in-game check open)

- When cleaning a vmask (median, bilateral, deblocking), leave the R channel (scratches/wear) alone unless it is the problem. Wear consists of thin lines along edges and bevels, and a smoothing pass over all channels erases it: paint wear is then gone in game. Compare mean, p99 and the share of R > 20 before and after. ✅

### Sharp perforated sheets / vent grilles: own shape with a tiled grid texture ❓
- A hole pattern baked into a vehicle atlas never gets sharp (example: a 1.2 m² grille got 115 x 142 texels, holes 1–2 texels).
  Detail maps do not help: the vehicleShader projects them from local position at a fixed 1 tile per metre, no scale parameter.
- Base-game way (40+ vehicles, e.g. Holmer Terra Dos T540 `gridHolesRed`): separate shape, material variation `vmaskUV2`,
  Texture = grid with alpha holes (`$data/shared/assets/grid*_diffuse`), matching normal map, Glossmap = the vehicle vmask via UV2.
  UV1 tiles the grid (T540: `grid_diffuse` at 11.09 tiles/m; a 512 px 30 x 30 hole grid at 3.67 tiles/m gives 6 mm holes on a 9 mm pitch).
  Colour via colorScale; for paint add the slot to the colour configuration with `materialTemplateUseColorOnly="true"`.
- Rebuilding from a merged mesh: select the triangles by UV rectangle AND position (other parts share texels), unroll them (arc length of
  the cross-section, height), split into a perforated inner area and a 1–3 cm plain rim (rim UV1 = one solid spot between the holes),
  clip each piece against its original triangle and map it back barycentrically. Put a dark tray (offset floor + side walls along the
  border edges) behind the holes, otherwise you look through the vehicle.
- Check the vmask first: if the old hole pattern is baked into AO, point UV2 at a clean area.
- Put the dark tray only behind the perforated field (walls along the field border, depth smaller than the plain rim); trays
  built along the outer border stick out at corners and top edges. Measure the free space behind the sheet per height and stop
  the perforated field where other parts (e.g. the inner rim of a box) sit directly behind it.

### Blotchy light paint and soft lettering from old atlases ❓
- Grey blotches on white panels: measure texels per metre (example: ~190/m) and look for dirt speckles painted into the diffuse.
  Move those triangles into their own shape with a base-game paint material (white_diffuse + colorScale + calibratedPaint details,
  the vehicle normal map and vmask via the same UVs): bevels stay (normal map), dirt stays (vmask), the painted speckles are gone.
  Colour = median of the old white texels, converted to linear. Select by the share of white texels under each triangle.
- Sharp lettering: move the decal triangles into their own shape, remap UV1 to a dedicated 4x texture of just the lettering,
  keep the old UV1 as UV2 and use `vmaskUV2` so the old decal vmask still fits. Upscale by premultiplied bicubic alpha with a hard
  threshold (~0.4, keeps 2-3 px outline strokes intact) and snap colours to a k-means palette of the source; render at 2x and
  average 2x2 for anti-aliasing. Per-colour class maps break thin strokes.

### Sharp-edged light/dark rectangles on glossy paint: normal-map mips
- Symptom: slightly lighter or darker rectangles that follow face boundaries on clear-coated frame parts, mostly at mid distance. Diagnose by elimination: point the material's normal map to `$data/shared/default_normal.png` (or the vmask to `$data/shared/default_vmask.png`) on a test build and see which removes them. ✅ (normal map was the cause)
- Cause: mip 0 was flat on the faces, but standard mip generation blends bevel lines and neighbouring UV islands into thin faces (a 17 px beam face was tilted ~5° at mip 3). Clear coat makes every tilt visible.
- Fix: generate normal-map mips per UV face (each texel averages only texels of the face under its centre, empty texels assigned to the nearest face) and ease the lower mips toward flat. In-game result pending ❓
- Using `$data/shared/default_normal.png` on large painted parts removes such artefacts but makes the parts look flat and plain; good as a diagnosis, usually not as the fix.
- Grating with a toothed side edge: the hole rows of the alpha texture run right up to the UV border, so the mesh edge cuts through holes. Make the border columns/rows of the texture opaque (a frame).
- Notches along panel edges also appear on compact faces (aspect ratio below 4): a row of small spots (±4 in R/G) right next to a bevel line already shows as teeth in game. Process every face in both directions and, inside a band along each edge, set whole rows to their median along the face, keeping only details that are at least ~4 px tall across.
- To find which channel causes a spot on one face, profile the face along its length (e.g. tenths): normal R/G, AO, dirt, scratches, for mip 0 and lower mips. The channel that changes where the spots are is the culprit. A blocky dirt mask (vmask B) gives sharp-edged dust patches on beams; blur B only along the face (normalized over the face's texels).
- A light rectangle at a beam edge can also be a short break in the baked bevel line (in the old high-poly an attachment sat there). It spans the full bevel height, so a rule like "taller than 4 px across = detail" keeps it. On long rectangular faces, treat edge-band components shorter than ~25 % of the face length as notches. Never apply row-based rules to slanted or overlapping islands; restrict the result with a mask of long, non-overlapping rectangular faces.

### Chassis hoses on turntable (dolly) trailers
- The dolly is its own component, joined to the main frame by a joint rotating about y. Put dolly hoses under the dolly component (coordinates minus the component's translation) and main-frame hoses under the main mesh; join them at the turntable axis (a rotary-joint block), so steering keeps everything consistent. Base-game reference: Rudolph DK 280 RP. ❓ (in-game test pending)
- Main-frame hoses inside the dolly's swing radius must stay above the dolly's top edge.
- Several tubes changing sides together on a diagonal: same lateral offset for all, staggered start (outer lane first). Otherwise their normal distance shrinks to Δx·sin(angle).
- Rasterise free space first (occupied z ranges per line, y-z maps per x). Bottlenecks (e.g. a 14 cm gap in a cross brace) decide how many lines can pass; branch light cables at the rear from the electric socket instead of running them from the front.
- Mounting a transplanted air tank: hanging it freely between the frame rails looks wrong even with spacer blocks to a cross member. Mount it lengthwise under a main rail with its straps reaching the rail's bottom flange (bolted strap plates). When rotating a transplanted part, rotate normals and tangents too. ❓ (in-game check pending)
- Sister models with the same front and rear modules (e.g. a longer turntable trailer): measure the offset of the shared modules (dolly, gooseneck, rear end) and reuse the finished hose routes with a split shift (front part moved by the offset, rear unchanged, the straight channel in between simply gets longer). Only local differences (here: lower brackets at the rear) need overrides. ✅ (built and collision-checked; in-game check pending)
- Hoses that must follow the turntable at the rotary joint: skin the main-frame hose shape to two bones (`skinBindNodeIds="<main node> <dolly component>"`). In the .shapes file set HAS_SKINNING_INFO without SINGLE_BLEND_WEIGHTS, with 4 float weights and 4 index bytes per vertex. Near the axis, blend the dolly weight with a smoothstep from 1 at the joint block to 0 a few cm higher, and place extra tube rings in that zone (~6 mm). The engine then twists the bundle while steering, with no script. Linear blend skinning narrows the cross-section at large angles (w=0.5, 90° → ~71 %), so keep the blend zone close to the axis. ❓ (in-game check pending)
- Adding a small part as a yes/no configuration (e.g. a drawbar step) without Blender: build boxes in a part frame (u along the beam, v outward from the beam's outer face, y world height), map them with the rotation [n, up, d] (determinant +1, otherwise triangle winding flips) into the parent's coordinates, and put the group under the carrying component. Measure the beam from z-slices of the model. For tread plate, copy the paint material and only swap `detailNormal` to `$data/shared/detailLibrary/metallic/steelTreadPlate_normal.png` (detail maps are world-space, so no UV work is needed). In the colour configuration, list that slot with `materialTemplateUseColorOnly="true"` so the paint template keeps the tread detail. ❓ (in-game check pending)
- Frame-mounted parts on turntable trailers (e.g. side underrun protection): the front wheels come from external wheel files, so they are not in the i3d geometry. Compute their swing radius around the turntable axis from the tyre size (radius = rim/2 + width·aspect ratio, outer corner = hypot(track/2 + width/2, radius)), add the dolly geometry per height band, and keep everything on the frame outside that radius plus ~8 cm. Give the part its own colour with its own material slot and a `designColor5Configurations` block that lists the slot. Light grey like the real galvanised guard: `SHARED_GREY3` (colorScale 0.44); `SHARED_GREY` is dark (0.13). ❓ (in-game check pending)
- **FS22 base vehicle as a base (colorMask rule):** FS22 vehicleShader `colorMask`: `uv.y < 0` → `colorMat[floor(uv.x)]` (rgb + **w = layer in the detail array**), otherwise detail layer `floor(u)+floor(v)*8`. `staticLight` materials use colorMat too. The FS22 detail array (`data/shared/detailArray_*.dds`) is a DX10 texture array with 50 BC1 layers (specular R = smoothness, B = metallic); view the layers as a contact sheet and map them to FS25 material templates. FS22 `.shapes` are v7 and convert to v10 with the same reader/writer (add slot names). Raw FS19 v5 shapes (not re-saved in the editor) come out of the reader with **u and v swapped**. ❓
- FS22 vehicle XML is mostly accepted by FS25; remove shader lights (`defaultLights`, `brakeLights`, `reverseLights`, `turnLights`). FS25 puts the engine sound into the `motorConfiguration` (`<sounds><motor template="engineMedium" file="….gls"/></sounds>`), and sound templates were renamed (`switch01`, `attach01`, `waterSplash01`, …). A tipper truck type: `parent="tractor"` plus `fillVolume`, `dischargeable`, `trailer`, `cover`. ❓
- **Collision shapes need their convex-hull block in the shape attachment.** Without it the log shows `Non-cpu collision mesh … is being cooked at runtime`, and a vehicle's wheel shapes fail (`Wheel shape not found`, vehicle floats). Editor-saved v10 and FS22 v7 shapes carry it: `uint32 1, uint32 2, uint32 length, 'cm' 04 00, uint32 n, float margin (= min(0.04, 0.1 × smallest extent)), float volume, float[3] centre of mass, float[9] inertia per kg about the shape origin, n × float[3] hull points (planes moved inward by the margin)`. Keep it when rewriting shapes; raw FS19 v5 files lack it, so compute it (scipy ConvexHull). ❓
- **Moving the vertices of a collision shape does not update its cooked hull.** After shortening or shifting collision vertices by script, the hull block in the shape attachment still describes the old shape, and the game collides with that old hull (a shortened truck body stopped ~0.6 m before a wall; the physics debug view showed the old outline). Recompute the hull after every vertex change, and check it: hull min/max per axis should match the vertex min/max within the margin (~0.07 m). ✅
- **Two body variants in one vehicle:** switch not only the collision children (`compoundChildActive`) but also each body's kinematic `exactFillRootNode` per configuration (`rigidBodyTypeActive="Kinematic"` / `"None"`), otherwise the inactive body's fill area stays active. ❓
- **FS22 fixed detail layers carry their own colour.** Each layer of the FS22 detail array has a base colour (layer 1 "painted" is dark, about sRGB 45; layer 0 about 145; fabric layer 10 about 124). FS25 templates such as `metalPainted`, `calibratedPaint`, `fabric1` and `plasticPainted` have no `colorScale`, so they render white. Set `colorScale` to the layer's mean colour (linearised). ✅ (cause clear)
- **An FS25 `vehicleShader` material without detail maps shows a "256" placeholder pattern.** FS22 textured parts often had no `detailDiffuse`; in FS25 always assign a template (e.g. `plasticPainted`). ✅
- **Winding order = stored normal = outward.** In base-game shapes `cross(p1−p0, p2−p0)` points along the stored normal, which points outward. Generated geometry with the opposite winding shows only its inner faces in game. ✅
- **Tarps from FS19 bakes:** the old normal map often carries baked folds, bows and blocks on the tarp. Under FS25 lighting these show as dark lines and light/dark rectangles. The low-poly tarp already has its shape, so set the normal map flat inside the tarp's UV area (mask from the tarp triangles), keep the weave as a detail normal, and recompute the mips per UV island. Check first whether other parts share that UV area. ❓
- **Borrowing a missing UV2 from a sister model with the same texture:** the UV0 layout is the same. For each triangle, look up its UV0 centroid in the donor and apply the donor triangle's affine UV0→UV2 map, duplicating vertices where needed. Do the lookup **per material slot**, because parts often share UV0 areas with different UV2. The model can then use the same `vmaskUV2` materials. ❓ Caveat: this only works when the geometry matches. On larger faces (a truck body vs. the trailer) it produces blotches; there, fall back to UV2 = UV1 and point problem parts (e.g. the tarp) at a clean spot in the vmask.
- **Check in a game-like view, not in flat elevations.** A perspective z-buffer render with back-face culling (camera placed like the player's screenshot, plus a pixel pick that reports shape and material) finds "something pokes through" problems quickly. Always include skinned merged meshes: parts such as a fifth-wheel plate can sit on their own bone there.
- Shade such check renders with the stored vertex normals, not flat face normals: stretched faces look like wedges with flat shading but are smooth in game, and "fixing" them can create real holes. Sampling the vmask through UV1/UV2 in the same render lets you compare AO and dirt per wall field against a finished sister model. ❓
- **UV2 for a model with the same UV1 layout but different dimensions:** apply the sister model's UV2 rule (instance areas per outer wall). If the posts sit elsewhere, split the wall face at a post and map each part to the matching field of the template (piecewise linear in u, jump hidden under the post), so baked post shadows land on real posts. ❓
- **FS22 vmasks have no paint wear (R ≈ 0)** and AO/dirt in DXT1 blocks. Upgrade like an FS19 conversion: R from tilted normals (bevels) and island borders of the paint slots, broken up by noise, scaled to p99 ≈ 22–24; smooth G/B only over used texels. FS22 normal maps are already clean; the gain is per-island mips and BC7. ❓
- When refilling vmask island borders, never take the value from the "nearest trusted texel" inside the island. For narrow islands that texel often lies in the neighbouring island and leaves blotches. Keep used texels and fill only outside the islands; smooth per UV island (label image, weight 0 across labels). FS22 dirt (B) is fine-grained and shows up as speckled dust at low dirt levels in FS25, so smooth it per island (σ ≈ 3 px at ~250 px/m). ❓
- FS22 `Decal` materials map to the non-metallic FS25 `decal` template; chrome lettering (e.g. a grille logo) needs its own material with the `chrome` template's detail maps. ❓ On a flat, upright emblem the `chrome` template mirrors sharply (the horizon line cuts through the letters), unlike curved chrome trims; `silverScratchedShiny` gives an even, slightly satin shine. (Correction: a logo that looked half bright/half dark turned out to be one triangle of the decal quad left in the old material – when selecting faces by position, list every triangle of the area before blaming reflections.)
- **Stretching a cab at a cut plane:** put the plane in a gap of the vertex z values (histogram). If it sits right behind profiles (louvres, ribs), the transition faces turn into long wedges; flatten the profile ends in front of the cut onto the plain surface, so that the added length is a plain surface. Drop parts that no longer fit (e.g. an air intake between cab and body) instead of bending them. ❓
- When stretching a cab, move multi-part pipes (exhaust, air intake) with a shear that ramps from 0 at the lower connection to the full offset at the top; moving only the tall part leaves the lower bend behind. When you copy a subtree into another i3d, rewrite `skinBindNodeIds` to the new node IDs (`Failed to find skin bind node id` otherwise). FS22 colour names such as `color="MAN_BEIGECLASSIC"` do not exist in FS25; use `materialTemplateName`. The `motorConfiguration` name appears in the vehicle name in the HUD. ❓
- When cloning a skinned shape, remap `skinBindNodeIds` that point at the shape itself (bone 0) to the clone, or the clone stays invisible while the original is hidden. ❓

- **Duplicated decals in FS19 models** ✅: a decal shape can carry a same-named, slightly offset child copy, which shows as a doubled, smeared logo. Check for child shapes with the same name as their parent shape.
- **Mirroring copied geometry** : z' = 2·plane − z, negate the normal and tangent z, reverse the triangle winding. When shortening a drive shaft, keep the joint ends and compress only the middle tube.
- **Decal UV2 after re-laying wall UV2** 🔎 (own tooling, in-game check pending): decals using the vmask read dirt/AO through UV2; when the walls get a new UV2 layout, old decal UV2 point at unrelated texels (post shadows show inside logos). Cast a ray from each decal piece to the wall and copy the wall's UV2 at the hit point to all its corners.
- **MAN grille lettering, lion and type badges** 🔎: well-made FS25 MAN conversions use chrome detail maps (metallic/clear_diffuse + clear_specular, no colorScale) **together with** the FS22 normal map `$data/vehicles/man/tgsDecals_normal` (raised lettering; the FS22 TGS itself only references default_normal there). In game, non-metallic + normal map looked white and flat, chrome without the normal map turned bright or dark depending on the view angle, and self-made domed normal maps looked bad. The FS22 atlas also holds „TGX 26.640“, useful for building other type numbers from original glyphs.
- **Rotating drive shafts** 📖✅: FS22 trucks skin the drive line to bones under `movingParts` that are `<speedRotatingPart node="…" radius="0.1"/>` (parent rotated 0 −90 0, so local X is the shaft axis). A copied shaft needs its own speedRotatingPart node; take the axis from the bone position, not from a vertex average.
- **Rigid axle and leaf springs that follow the suspension** 🔎❓: in FS25 (`vehicles/wheels/Wheel.lua`) the spin always goes to the `driveNode`; the suspension travel is split by `transRatio` (share on the repr, rest on the driveNode) and the **default 0 means driveNode only** (unlike FS22). Without a driveNode the game inserts a new repr and uses the old node as driveNode. Give every wheel its own `driveNode` (child of the repr, rotation 0) **and `transRatio="1"`** – without it the axle under the repr stays still ✅ (game test). Then put an axle node under the left repr (origin at the wheel centre, `rotation="0 -90 0"` so local Z points at the right wheel and Y is up) and make it a `movingPart` aimed at a node under the right repr, with the chassis as `referenceFrame` and `isActiveDirty="true"` (otherwise moving parts only update when a tool moves). The axle follows both wheels including roll. Skin the spring packs with real weights (4 indices + 4 floats per vertex, bind-pose shape space): a chassis bone keeps the eyes fixed and one bone per side at the clamp (child of the axle node) moves the centre; weight = 3s²−2s³ from the eye (s=0) to the clamp (s=1), with ±8 cm around the clamp fully rigid. U-bolts, plates, drums and brake parts are a rigid shape under the axle node.
- **Wheels that tilt with a rigid axle** 🔎❓: `Wheel.lua` only rotates the driveNode (`setRotation(driveNode, xDrive, 0, 0)`), the visible wheel is linked to `linkNode` (default driveNode), and with `transRatio="1"` the driveNode is never translated. So the driveNode may live under the axle node: per side a hub node at the wheel centre that cancels the axle's rotation (`0 90 0` for an axle rotated `0 -90 0`), with the driveNode inside it at rotation 0. The wheels then sit on the axle ends and camber with it.
- **Wheel spring values** 🔎❓: `physics#spring` is multiplied by `Vehicle.SPRING_SCALE` (`WheelPhysics.lua`); base-game tippers (Krampe HP 20: spring 95 / suspTravel 0.1 for 12,100 l; SKS 30/150: 125 / 0.08) only make sense with a factor of 10, so spring 50 ≈ 500 kN/m. Deflection ≈ wheel load [kN] / (spring·10); the i3d pose is at initialCompression·suspTravel. On a heap a rigid frame shares the lift over all four springs (±h/4); a wheel lifts off once that exceeds its static deflection, which is why a stiff, empty trailer hardly articulates.
- **Tipping area** 📖: `Dischargeable` drops along a line ±`info#width`/2 on the discharge (or `info#node`) local X axis, radius `info#length`/2, shifted by `zOffset`, and moves the line outwards (`lineOffset`) when it is full. Base-game side tippers use much less than the body length (HP 20: 2.0 m, SKS: 2.5 m) because the heap spreads towards the ends anyway.
- **Keep an animated part still in one configuration** 🔎❓: animation parts cannot be switched per configuration. Add a static copy of the shape (same shapeId) under a non-animated sibling with the same rest transform, `visibility="false"` by default, and swap original/copy with `objectChange` in that configuration.
- **Restart the game after changing an i3d** ✅: reloading or re-buying the vehicle in a running game re-reads the XML but takes the i3d from the cache, so new nodes give `Index not found`.
- **Small chrome lettering** 🔎: do not crop and upscale a low-resolution decal normal map (FS22 tgsDecals_normal is 512 px) – the bevels turn into steps and chrome reflections break up. Compute the normal map at full resolution from the lettering alpha instead (supersampled distance-to-edge → smoothstep bevel, width and slope measured on the original).
- **Small type numbers** ✅: the plain FS22 decal (tgsDecals material with default normal map, no chrome) looks best in game; for other numbers only swap the texture (built from original glyphs) and keep material, size and texel density.
- **Small type numbers: no chrome** 🔎: chrome on the flat faces of small lettering reflects the ground from low viewpoints and looks like holes. FS25 TGX conversions put type numbers on the plain decal material with a normal map; chrome is used only for the large grille lettering.
- **Tandem fenders from a single-axle fender** 🔎: front fender = front half plus its mirror (clamp vertices behind the mirror plane onto it to avoid a gap; mirror: negate normal/tangent z and tangent w, reverse winding), rear fender = original moved by the axle spacing; compress the inner halves slightly so they meet, and keep both brackets at the joint (double bracket). Moving the rear end by exactly the axle spacing keeps lights, plate holder and mudflaps as on the 4x2/4x4.

- **FS22 static lamp meshes (defaultLights/turnLights/brakeLights/reverseLights):** keep these XML blocks; FS25 `StaticLight` still reads `#node` or `#shaderNode`. The material must expose `lightControl` or `lightIds0` (else the log warns "Static lights not using 'lightControl' or 'lightIds0'"), or the entry needs `toggleVisibility="true"`. For FS22 meshes that carry the light colour per vertex, use the FS25 vehicleShader variation **`staticLight_vertex`** (emissive = vertex colour rgb × `lightIds[0].x`, no UV1 needed; the shader comments it as meant for porting FS22 vehicles). Give each lamp mesh its own material copy if the material is shared with non-lamp shapes. Symptom when missing: light cones work, lamp glass stays dark. ✅ confirmed in game.
- **Porting a finished vehicle's details to a related model by component matching:** treat connected triangles as components; two components match when triangle count and bounding-box size agree (±2 mm) and the x/y centre agrees after an offset found by voting (z free). Copy the material per triangle from the nearest source triangle relative to the component corner; with several identical source components use the most common colour pattern. Parts added later (e.g. bolts) are found as vertices missing from the original model; attach each to its carrier component (smallest bounding box ±1.5 cm around the part centre — vertex distance fails on long beams that only have corner vertices) and replicate it on every matching carrier in the target. 🔎 (own tooling, visually checked, in-game test pending ❓)
- **Copying whole sub-trees between models with the same node structure:** if the target parent is only translated (no rotation), child nodes can keep their local transforms; copy shapes byte-identical with new shapeId/nodeId, copy materials by name, and remap `skinBindNodeIds` per copy (otherwise a second copy binds to the first copy's joints). Parts that live inside a skinned merged mesh can be rebuilt as a standalone shape from the triangles of their bone, in bone space. 🔎
- When rewriting the same shape several times with a shapes writer, keep the original attachment tail; after the first rewrite the serialized prefix no longer matches. 🔎
- **FS22 MAN TGS 18.500 details:** the headlight guards are not a separate node; they are an alpha decal inside `decalsExterior2` plus a frame inside `additionalParts`. To make them optional, split those components into their own shapes and toggle them with a yes/no `designNConfigurations`. The chassis frame shares the generic `black_mat` slot; for a colour option, move the rail and crossmember components into their own material slot and use `designColorNConfigurations` with `<material materialSlotName="…"/>`. Do this before cloning variants so the clones inherit the slot. 📖 (in-game test pending ❓)
- **Centering a wheel under a fender:** measure the opening of the fender's outer lip at several heights (vertices near the outermost x, largest z gap per height) instead of the bounding box, which thick rear lips and brackets skew. An offset of ~1.5 cm is already visible in game. For tandem axles, use two unmodified copies of the single-axle fender and set the axle spacing to fender length + a small gap; mirrored or compressed halves give openings of different sizes. ✅ (seen in game)
- When you move mesh parts (fenders, axles), also move the link nodes that sit on them: shared-library reflectors and lights (`<sharedLight linkNode="…" filename="$data/shared/assets/reflectors/…"/>`) are separate TransformGroups and stay behind otherwise. For optional add-ons (yes/no configuration), split their mounting clips out of the base mesh too, or they remain visible when the add-on is switched off. ✅ (seen in game)
- **Adding simple parts by script (grilles, lamp guards):** build them from boxes in a new shape entity; copy the vertex layout from an existing non-skinned shape without vertex colours and take the triangle winding from it. For single-colour painted parts, give every vertex one UV (centre of the largest triangle of that material) and let the colour configuration paint it. Attach new nodes as **children** of a leaf node (the wall, the light's link node): sibling indices of other nodes stay unchanged, so existing `i3dMapping` paths remain valid, and the part inherits visibility and position from its parent. Extra child shapes under a `<sharedLight linkNode>` node are fine. ❓ (in-game test pending)
- **Copying parts out of a skinned mesh into a new rigid shape** (e.g. mudguards onto a steering turntable component): transform the triangles to the target component's frame (rotate normals/tangents too), drop blend indices/weights **and** clear the HAS_SKINNING_INFO / SINGLE_BLEND_WEIGHTS bits in the shape options, otherwise skin data is still expected. Append the shape as the last child of the component so it moves with it and no existing index path shifts. ❓ (in-game test pending)
- **Moving an assembly (e.g. an axle) inside a merged mesh:** selecting parts that lie completely inside a z window leaves parts at the window edges behind (spring hangers, one spring leaf, a brake crank), which then looks stretched. Select the whole connected assembly, or compare with the previous state afterwards and check per part whether it moved; render before/after from the same side view. ✅ (seen in game)
- **Dark streaks or round marks on flat surfaces** after reusing another model's texture atlas usually come from the normal map or the vmask (dirt/wear), not from geometry. Overlay the triangles' UVs on those textures to find the cause, then move the affected triangles (with their own vertices) to a flat texture area, or compress their U range into a clean part of the tile. ✅ (seen in game) The vmask (dirt/wear/AO) is read with the **second UV set**, the normal map with the first – fix vmask streaks in UV1. When remapping, give the affected triangles their own vertices and assign planar UVs; changing only vertices whose fractional u lies in a range misses vertices at u = 1.0 and stretches the face. ❓ (in-game test pending)

- **When moving a body part, move number-plate nodes and decals with it.** A rear fender with mudflap was moved back 1.6 cm; the rear `licensePlate` node, the logo decal it hides and a logo decal inside a merged decal shape stayed behind and ended up 1.5 cm *inside* the mudflap: no plate, no logo, no log message. In the original the plate node sits about 0.5 mm and decals about 3 mm behind the visible surface. Check with a ray cast from behind at the plate position against every shape. The plate itself is created at runtime at that node, so offline renders never show it. ✅ (cause measured)
- **Taking an add-on part (bull bar etc.) from an FS19 mod on the same base vehicle:** positions match after adding the FS19 node offset. FS19 colorMask parts (material array zone, e.g. chrome) need no texture: copy positions and normals, derive tangents from the normal, set UV0 to one constant texel of an existing chrome material and UV1 to the body UV of the nearest body point for dirt, even when the part stands in front of the body. Attach it as the last child of a configuration node and switch it with a yes/no configuration; that configuration can also move the front plate node (`objectChange translationActive`). ❓ (in-game test pending)

- **Halving texture size like the base game:** base-game normal maps are DXT1/BC1 (4 bits per pixel); BC7 needs twice as much at the same resolution. To convert an already cleaned BC7 texture, decode every mip level and encode each one as BC1 (quicktex level 18) instead of rebuilding the mips: 4096×2048 went from 10.7 to 5.3 MB with a mean error of 1.3–1.9/255. To know where to look in game, map the BC7-vs-BC1 error image back onto the UV0 triangles of the shapes that use that normal map and report their world positions. ❓ (in-game test pending)

- **Slimming a .shapes file without visible change:** after many scripted edits a shapes file carries (a) shapes no node references, (b) unused vertices left behind when triangles were removed (one axle mesh had 16,370 vertices for 2,368 triangles) and degenerate triangles, (c) content-identical shapes (the same parts for two body variants, short/long LOD copies). Remove (a), rebuild each subset with only referenced vertices for (b), and point several `<Shape>` nodes at one `shapeId` for (c) – GIANTS exports do this too (e.g. the wipers in a FS25 MAN TGX mod). Leave physics/collision nodes alone. Run it as the last build step. Truck 27.2 → 24.0 MB; offline renders before/after were pixel-identical. ❓ (in-game test pending)
- **Before merging two similar textures**, rasterize each model's UV usage and count differing pixels that both models use. Two trailer normal maps were 96 % identical, but 150,000 used pixels differed (fixed separately per model), so they could not be merged. A 50 %-filled atlas does not necessarily fit into half the area: repack the island rectangles first (here only at 0.78 scale).

- **Dirt UVs for parts standing off the body** (bull bar 10–20 cm in front of the cab): copying the body UV of the nearest body point per vertex only works for parts lying on the body (badges, logos). With a gap, neighbouring vertices pick different UV islands and the vmask is smeared into streaks (check: UV1 pixels per metre of edge; ~400 is fine, here up to 600,000). Project such parts flat instead (x→u, y→v, ~70 px/m) onto a calm vmask patch with a typical body dirt value (dirt channel near the body median, lowest variance, inside used body UVs). A patch whose dirt channel is 0 never gets dirty. ✅ (cause seen in game)
- **No hoses on the front hitch:** `<connectionHoses><target attacherJointIndices="…">` decides at which attacher joints a target exists. Templates taken over from FS22 trucks may list the front hitch too (e.g. `"2 3"`), so hoses of a front-hitched trailer get pulled to the rear sockets. Remove the front joint index – with no target, the trailer's hoses stay parked. ❓ (in-game test pending)

- **Copying the dirt look of a part from a sister vehicle:** if both vehicles share a part (same triangle count, congruent after an offset), split it out of the merged mesh into its own shape (only if it is bound to a rigid bone), give it copies of the own materials but with the donor's normal map and vmask and the donor's UV channel (e.g. UV0 instead of `vmaskUV2`), take UV0 per vertex from the nearest donor vertex and recompute tangents from the new UVs. Add new paint materials to the colour configuration (`materialSlotName`). For parts without a counterpart, stretch them onto a similar donor part by their extents before taking the nearest point – plain nearest-point transfer over a large gap collapses all vertices onto one edge. **Mind UV seams:** at every seam two vertices with different UVs share one position, so "nearest donor vertex" mixes UV islands and stretches triangles across the texture (seen in game as a raster pattern ✅). Build islands from vertex indices (not positions), pick one island per triangle (nearest donor triangle with matching shading normal – mirrored sides have reversed winding, so face normals are unreliable) and project the corners onto that island only. Check: UV area / world area per triangle must not exceed the donor's maximum. ❓ (in-game test pending)

## FS22 base-game vehicles in an FS25 mod (map start vehicles)
Learned while porting nine FS22 start vehicles (trailers, implements, tractors, a combine) into a private map mod.
- ✅ **Paths inside a mod vehicle XML are relative to the mod root, not to the XML's folder.** `<filename>dk115.i3d</filename>` in `vehicles/welger/dk115/dk115.xml` was looked up in the mod root ("i3d … could not be found"). Write `vehicles/welger/dk115/dk115.i3d` (same for `<image>`, effect textures and sound files).
- ✅ A map's `defaultVehiclesXMLFilename` (savegame format) can load mod vehicles with `filename="$moddir$ModName/vehicles/…/x.xml"`. Give one `<component index="i" position rotation/>` per i3d root component: world position = vehicle position + yaw-rotated local root translation.
- 📖 FS22 colour system: `<baseMaterial>` (and the first option of `baseMaterialConfigurations` / `designMaterialConfigurations`) overwrite the i3d `colorMatN` values at runtime; the i3d values may be placeholders. When converting colour zones to separate FS25 materials, bake these colours into `colorScale`. FS22 `brandColors.xml` names mostly exist as FS25 `brandMaterialTemplates` with the same values. A `material="N"` on a shaderParameter changes the detail layer (template).
- 📖 FS22 sound templates are FS25 templates in camelCase without underscores (`SWITCH_01` → `switch01`, `HONK_VALTRA` → `honkValtra`, `ATTACH_01` → `attach01`). Not found: `hydraulicLayerTone*`, `defaultHydraulicSound` (use `hydraulicClose01`/`hydraulicOpen03`), `grainTankFill` (`grainTankMediumFill`), `HONK_JD_HARVESTER` (`honkJohnDeereHarvester`). `.wav` paths resolve to the FS25 `.ogg`; `transmission/transmissionLoop.wav` is `transmissionLoop01`.
- ✅ **Wider track with a fixed hub:** per `wheelConfiguration`, move the wheel `driveNode` outwards with `objectChange translationActive` and reduce `innerRim#offset` by the same amount. Tyre, outer rim and wheel physics move out, the hub stays on the axle and the rim gets a deeper dish. Set the `objectChange` in every configuration, including those without an offset.
- ✅ **Steering angle per tyre option:** several `ackermannSteering` entries, selected with `<wheels ackermannSteeringIndex="2">`. `rotMax` is the angle of the inner wheel.
- ✅ Truck hub `hubs/hubTrucks.i3d` as `innerRim`: `widthAndDiam="20 21"` fits 22.5 inch rims, `"20 22.5"` fits 24 inch rims.
- 📖 FS22 tyre, hub, dual-rim, reflector, wheel-chock, beacon and number-plate-light paths still exist in FS25. FS22 upper links `upperLinks/walterscheid0X.i3d` do not; FS25 uses XML files (`walterscheidHO_90_600.xml`, `walterscheidSO_65_460.xml`, …) and `materialTemplateName` instead of `color`.
- ✅ `<topArm … mountArmRotation="X 0 0"/>` does NOT rotate the top link: it rotates the upper-link asset's mount arm (`topArm.mountArm#node`, e.g. the silver support bar of walterscheidHO_90_600). A non-zero value makes that bar stick out; omit it to keep the bar parallel to the link (confirmed in game). The top link's own rest pose comes from the i3d / objectChange of its baseNode. 📖 A holding chain needs no Lua: `<topArm>` accepts child `<objectChange>` entries that apply while the top link is in use (base game Deutz Agrostar 831 swings its chain away this way); put the chain in a group whose visibility the three-point attacherJoint switches, so it only shows with something attached.
- 📖 `<rimColor>X</rimColor>` → `<rimMaterial materialTemplateName="X"/>`, hub `<color0>` → `<hubMaterial materialTemplateName="X"/>` (both inside `<wheels>`). Drop `color`/`material` on `wheelChock`.
- 📖 Collision masks: `2109442` → group `0x10004` mask `0xfe3ffb83`; `1073741824` (exactFillRootNode) → `0x40000000`/`0x20000000`; `1048576` (tension-belt trigger) → `0x20000000`/`0x100000`; `18874368` (dynamicMountTrigger of a header trailer) → `0x20000000`/`0x10000`.
- 📖 FS22 vehicleShader `Decal_normalThirdUV` (decal, vmask via UV2, normal map via UV3) → FS25 variation `vmaskUV2_normalUV3` with the `decal` template and `alphaBlending`. `Decal_colorMask` materials need `alphaBlending="true"`.
- ✅ Remove `referenceId` attributes from converted i3d files: they point at the old `<File>` ids (editor references such as reflectors or wheel chocks, which the XML loads anyway); after renumbering the files they point at textures.
- FS22 shapes (v7) keep their collision hull attachment; re-serialise the v7 prefix and append the original tail when writing v10.
- Textures from **other FS22 vehicle folders** (e.g. canola modules, front-weight frames) must be copied as well, or the log shows "Missing png file".
- 📖 FS22 `uvScroll_colorMask` → FS25 `uvTransform` (parameter `offsetUV`); FS22 `meshScroll_colorMask` → FS25 `meshScroll` (the parameter is `scrollPos`, not `scrollPosition`; keep `lengthAndRadius`).
- ❓ A combine pipe unload trigger (`trailerTrigger`) needs FILLABLE (bit 30) in its mask: `collisionFilterGroup="0x20000000" collisionFilterMask="0x40000000"`.
- FS22 accepted `-` placeholders in vectors (`rotDriveRotation="- - 0"`); FS25 fails to parse them, use `0`.
- Missing sounds: `vehHydrostaticTransmission_BgMN01` → `vehHydrostaticTransmission_01`, `cabin/indoorCabinRumbleLoop` → `cabin/vehIndoorCabinRumble_01`. FS25 wants `categoryRange` or `widthRange` on `bottomArm`.
- ✅ Fixed FS22 detail layers carry their own colour (see the FS22 colorMask notes). If the per-layer colour table is missing, those parts (black paint, seat fabric, …) become white in FS25.
- 📖 FS22 `secondUV_*` variations read the vmask via UV2 → FS25 `vmaskUV2` (`uvTransform_vmaskUV2`/`meshScroll_vmaskUV2` with scrolling); `Decal_normalThirdUV_colorMask` → `vmaskUV2_normalUV3`. Otherwise dirt and AO appear as a foreign pattern on the part.
- FS22 tractors have no `exactFillRootNode` for the diesel unit ("Missing exactFillRootNode for fuel fill unit"). Add an invisible box `exactFillRootNodeFuel` (kinematic, compound, `0x40000000`/`0x20000000`, with collision hull attachment) as the last child of the main component and reference it in the diesel `fillUnit`. FS22 `fillTypes` may be lower case (`diesel`).
- 📖 FS25 sound template `transmissionHarvester` points to a missing file (`vehHydrostaticTransmission_BgMN01.wav`); give the `gearbox` an explicit `file` (e.g. `vehHydrostaticTransmission_01.wav`). A `fruitExtraObject` with `fruitType` must not also have `isDefault`.
- 📖 **Official FS22 → FS25 reference: GIANTS' own CLAAS Xerion 5000-4500 port** (ModHub mod 314098, compared with the FS22 base-game vehicle): geometry almost unchanged (274,214 → 274,256 triangles), materials 28 → 91 (one material per surface with FS25 templates such as `calibratedPaint`, `silverScratched`, `CLAAS_DARKGREY2`, plus an `_emissive` light texture). Light surfaces grouped into `staticLightCompounds` (`lightsFrontEU_static` + `…Glass_static`) instead of one shape per lamp; rear lights, beacons, warning triangles and extinguisher become `ReferenceNode`s to shared parts. Fixed tyre-brand configurations (6 brands × single/dual) replaced by `dimensions="710_75R42"`. Crawlers (TRAC TS) are **separate physics components**: new `componentConfigurations` (2 or 6 components, 2,500 kg per crawler, `inertiaScale="3 3 3"`), joint `rotLimit="12 0 0"` with `rotLimitSpring/Damping="1500 0 0"`, selected from the wheel configuration via `<dependentConfiguration name="component" index="2"/>`; crawlers link with `linkWheelNodes` instead of `wheelIndices`.

## ModHub TestRunner and GIANTS Icon Generator ✅
- TestRunner checks (seen failing/passing): current `descVersion` (116), version `a.b.c.d` with a ≥ 1, English title words capitalised, mod icon 512×512 as **DXT1** (DXT5 fails with "excessChannel"; store images may be DXT5), a changelog in the description once the version is not 1.0.0.0 (checked for en/de, e.g. "Changelog 1.0.0.1:"), `<size height>` on every vehicle, no zero-triangle shapes (turn them into empty TransformGroups so index paths stay). The polycount warning counts the whole scene (all configuration variants), not what is visible.
- The Icon Generator needs the matching GIANTS Editor version and aborts with "Failed to execute lua code" on any Lua error during editor startup, including third-party editor scripts in `AppData\Local\GIANTS Editor 64bit <ver>\scripts` (temporarily move them out).
- ✅ A TestRunner PASS can still contain notes: read the whole XML report. "memory buffers found" appears only as a comment in VehicleCheck and names one vehicle, but applies to every vehicle XML with stale `*BufferMemoryUsage` values in `<storeData>`; removing those entries clears it.
- ✅ TestRunner title check (placeable mod, Dec 2026): *every* word of the modDesc title in *every* language must start with a capital letter, small words included ("with", "mit", "avec" all fail). Keep the title to the product name and put the rest in the description.
- ✅ Icon Generator, many vehicles with non-default equipment in one run: multi-selection always renders the default configuration, so make temporary mod copies whose wanted options carry `isDefault="true"` (also switch the options listed in `dependentConfiguration`), give the vehicles a common name prefix, search for it, Select All, Generate. Vehicle XML file names that also exist in the original mod may be missing from the list; rename them in the copy. Use a Custom Save Directory and delete the copies afterwards.
- ✅ Icon Generator with animated placeables: it loads the placeable like the game and always shows the animation at time 0; `animation#initialTime` and the raw i3d pose are ignored. To render a sliding gate closed when time 0 means open, temporarily set the time-0 keyframe to the closed pose, render, then rebuild. "Store Icon" mode with the DDS box ticked writes `store_<name>.dds` (512², DXT5, no mips) next to the PNG/.gim in the custom save directory. "Center Icon" centres the object; "Automatic Height" lifts the lowest point to the ground, which shows buried foundations, so leave it off.
- ✅ ReferenceNode in placeables: set `referenceRuntimeLoaded="true"`; with "false" the editor shows the reference but the game and the Icon Generator do not load it. The engine attaches the *children* of the referenced file's root directly under the ReferenceNode, so i3dMapping paths can reach into it (e.g. basegame beaconLight12: `|3|0` variationBlink_static, `|3|1` real light, `|4` lightGlass_static, `|1`/`|2` pole mounts, which are all visible after loading).
- ❓ Switching a basegame LED beacon on a placeable without Lua: AnimatedObject `<shader node parameterName>` keyframes are applied at load and while moving (linear). In the vehicleShader staticLight variation `lightTypeBitMask` holds 2 bits per light index (0 static, 1 blink, 2 multi-blink via `blinkMulti`, 3 slide), so 170 = multi-blink for indices 0–3; `lightIds0` is the per-index intensity (basegame beacon XML scales 200–750). Keep it 0 at the end keyframes so the LED only flashes while the gate moves. In-game check pending.
- "Mod Icon" mode composites the ModHub background itself. "Store Icon" mode writes `store_<name>.png` + `.gim` into the mod folder and does not touch existing DDS files: convert yourself (512, DXT5, no mips) and remove the PNG/.gim from the release (ObsoleteFiles).
- "Custom Save Directory" + "Activate" keeps the output out of the mod folder (no PNG/.gim leftovers); it is reset on mode change too.
- Pack icon with several vehicles: the generator renders one item at a time and zooms each to fill the frame, so composite the transparent store renders yourself on the ModHub background in a grid, giving every vehicle in a row the same height (not the same image scale) and measuring centre/baseline on the vehicle without its shadow (alpha > 200). Do not mirror renders (lettering flips). Save the mod icon as DXT1.
- The configuration dialog resets after every generation and on mode change: generate items with special configurations one at a time and check the output.
- Editor log "Reference i3d '…/lights/lizard/rearLight31.i3d' has more than one root node. All but the first node are ignored." is harmless: the shared light i3d files hold a `_left` and a `_right` shape, reference nodes use only the first (rotated for the other side). Base-game vehicles (e.g. `data/vehicles/brantner/dd24073/dd24073.i3d`) reference them the same way and log the same warning. ✅
- Reducing the TestRunner polycount without visual change: configuration variants (chassis lengths × 4x4/6x6, interiors, cab shells) are mostly copies. Compare them triangle by triangle (position, normal, tangent, UVs, skin data, material), assign each triangle to the set of variants that contain it, split that set into disjoint "rectangles" (all / one length / one drive / single variant) and put each piece under a node whose visibility matches exactly (existing configuration groups, or new groups driven by the same objectChanges). Keep LOD groups (`lodDistance="0 50"`, an empty TransformGroup for an empty level); the first skinBindNodeIds entry is the shape's own nodeId; append new nodes at the end so i3dMapping index paths stay. One example truck went from 435k to 249k scene triangles, shapes file 25 → 15 MB. Two separate shop vehicles would be larger (shared parts stored twice).
- Same idea for variants that are only *moved*: when a longer chassis variant was built by shifting whole parts (e.g. everything behind the transfer case 1.22 m back), match each part also at the shifted position and put matching parts under one TransformGroup that gets `translationActive` only in the long configurations. Count duplicate parts inside one variant (running number per key) so intentionally doubled faces survive. Verify per wheel configuration: apply the objectChanges, collect all visible world triangles (rounded position + uv0 + material) before and after, they must be identical. Example: 4 rear-chassis variants + 3 small part sets, 278k → 220k scene triangles.
- Chrome lettering and trim strips: put the shape into geometry, not into the normal map. Chrome mirrors every step of a coarse normal map or vmask as a jagged edge. Use clean corner points instead of outlines traced from a decal texture, a wide rounded bevel (about 5 mm, normals turning from side to front in 4 steps), a slightly domed face (2 mm, gives the light/dark gradient), smoothed normals along the strip, and map UV0 of the whole part to one flat texel. Split the face into horizontal trapezoid bands with matching edge vertices so highlights do not break at triangle edges. ❓ Checked in renders and the GIANTS Editor, not in game yet.
- Going further (same truck, 221k → 180k; verified by geometry comparison and TestRunner, ❓ not yet in game): allow several shifts per variant and search them automatically (one TransformGroup with `translationActive` per shift pattern); sort triangles position-independently and compare with a tolerance, because rounded world-space keys flip at rounding borders; in skinned LOD levels, parts bound only to the static chassis bone can become plain shapes and be shared, the moving rest stays skinned once; keep bundles under ~150 triangles unshared to save draw calls. The same works for short/long body options (one spreader: 41.5k → 28.4k). Pitfall: a copied variant may carry a redundant second UV set, then no part compares equal.
- ✅ More TestRunner details (TestRunner 0.9.25): (1) `memoryBuffer storeData/*BufferMemoryUsage` means the `*MemoryUsage` values in
  `<storeData>` no longer match a modified i3d – delete them (vehicles without them pass). (2) Console shader-cache check: `decalLayer`
  with an alpha-less texture on `uvTransform` is not cached → drop `decalLayer`; skinned decals with `alphaBlending` are not cached,
  without it (alpha test from the texture) they are; a shader-less material with only a normal map: remove the normal map (unskinned) or
  add `$data/shared/default_diffuse.png` as Texture (skinned). (3) Duplicate files across vehicle folders: point XML/i3d at the single
  copy (`../otherVehicle/…`), base-game duplicates via `$data/…`. (4) Any Lua error from your own editor scripts (AppData `scripts/`,
  AlwaysLoaded) fails the EditorCheck – guard file loads with `fileExists`.
- ✅ Icon Generator tree items cannot be selected through accessibility/background input; use real clicks, verify the row is highlighted
  before pressing Generate (~25–35 s per vehicle; output `store_<name>.dds` BC7 512² plus PNG/.gim).
- The TestRunner polycount counts every Shape node in the i3d, including LOD levels, hidden variants and degenerate triangles; a shared shapeId counts once per node.
- 🔎 Small overshoot of the polycount limit: dropping the LOD1 level of additional body variants (it counts in full) and building self-made thin hoses coarser (6 instead of 8 sides, 3 cm sampling) saved about 7,500 triangles with no visible change; in-game check pending.
- ✅ Shortened or moved body variant: objectChanges with translationActive/Inactive taken from the original (e.g. a tipping-chute option moving discharge nodes and particle groups) set fixed positions on load; shift them together with the body, otherwise the unloading effect stays at the old place.
- ✅ A vehicle derived from another one (body swapped) keeps the old body's materials; their textures count as "used" for the TestRunner as long as the i3d lists them as <File>. Remove materials no Shape uses, then orphaned <File> entries (a <File> is referenced by `fileId` and by `customShaderId`; dropping the shader XML renders parts white, lights warn "not using lightControl" and FPS drop), then delete files nothing references. With the vehicle shader the integer part of a UV only selects the colour slot; measure texture usage on the fractional UV.
- ❓ Lossless shrinking of a partly used texture (repacking): pick the UV set per texture (normal map UV0, vmask with `vmaskUV2` UV1); build islands from mesh topology; per island copy only the texels under its triangles (+4 px margin) as a 4x4 block mask. Merge islands that share core texels (several parts often reuse the same area), but not ones that only touch with their margins. Rectangle packing fails for interleaved islands; pack block masks with an FFT correlation on an occupancy grid. Only translate (no rotation/scaling): tangents stay valid and detail maps are world-space anyway. Keep the integer UV tile, move only the fraction; fill gaps by colour bleeding. A 2048² texture used at ~15 % fitted into 1024² with identical texel density; sampling old vs new per triangle showed only BC7 noise. In-game check pending.
- ❓ Do not let two configurations toggle the same collision via `compoundChildActive`: a cover configuration that enabled the cover colliders of both body variants (short and long) seems to be applied after the wheel configuration, so the hidden long body kept colliding behind the short truck. Give every collider to exactly one configuration (e.g. the chassis/wheel option) and audit the effective state per chassis option. Also check that colliders of a shortened variant were moved with it.
- ✅ TestRunner ObsoleteFiles fails on a zip copy of the mod left inside the mod folder ("obsolete source file"); leftover vehicle files no longer listed show up as "unused file" or, with identical content, "duplicate file".
- "Heavy wear on a brand-new vehicle" is often gloss, not wear: at 0 % wear the shader shows no scratches, so first sample vmask R through the UVs of that area. Glossy black paint (metalPainted with a very dark colorScale) on a strongly baked FS22 normal map (mean tilt ~26°) reflects small bright sky highlights on every edge and reads as chipped paint. Fix: the detail maps of `metalPaintedRough` (normal + specular) or the template `metalPaintedRoughBlack`; for a single colour option use an own modDesc template with `parentTemplate` so the other colours keep their surface. ❓ (in-game confirmation pending)
- Recolouring decal lettering without a new texture ✅: move the white lettering triangles of a base-game decal sheet into their own subset with a copied material and slot name; a configuration entry `<material materialSlotName=… materialTemplateName="SHARED_BLACK1" materialTemplateUseColorOnly="true"/>` turns it black (colorScale multiplies the decal texture).
- Lizard `rearLight29` (base game) 📖: local x ±0.19, depth y 0…0.076 (light face +y), height z ±0.066; the file holds `rearLight29_left` and `_right`. To add a part around a light placed as a ReferenceNode (e.g. a lamp guard), create a sibling TransformGroup with the same translation/rotation and append it at the end of the parent so existing i3dMapping index paths stay valid.
- **Make an add-on look integral by deforming the original part** 🔎 (own build, in-game test pending ❓): a guard built from separate plates around a housing looks bolted on and leaves seams. Instead extract the housing triangles from the merged mesh twice: once unchanged (`…0`) and once with vertices moved (`…G`, e.g. side walls pulled forward to the bar plane), and toggle both with `objectChange` in the same yes/no configuration. Detect side walls by vertex normals along the lamp's x axis and move every vertex at the same position (edge caps too). For a sloped bracket below, fit a line height(depth) to triangles whose normal lies in the height/depth plane and let the bars end a few mm inside it. Base-game Rudolph housings: visor front depth 0.091 (DK 280) / 0.076 (TDK 301, flush with the glass, so the front part must be pulled forward).
- **Fitting brackets to an existing frame** 🔎 (own build, in-game test pending ❓): cut the meshes with planes z = const and plot the section lines (frame, body, hoses, new parts in different colours) before choosing bracket ends; measure the outer web face and the bottom flange at every bracket position. Frames change along their length (narrower at the front, rising bottom flange), and hoses often run under or beside the bottom flange, so end the arms on the web above them and put strut heads flush under the flange outside the hose path.
- Long straight beams only have vertices at their ends: find a drawbar rail's outer face by intersecting triangles with planes z = const, not by searching nearby vertices.
- Making a part of a merged (skinBindNodeIds, no weights) base-game mesh switchable: pick connected triangle groups by a world-space box, split them out with a regroup of the subsets, strip the skin data and attach the new shape under the bone node with identity transform (merged-group vertices are already in bone space); write the remaining triangles back into the original shape. Example: the drawbar step of the FS25 Rudolph DK 280 RP / TDK 301 RP. 📖
- Cutting a window into a flat panel of a base-game mesh 📖: when the panel is a plain quad whose UVs are affine in world x/y (true for the FS25 Rudolph front walls), fit u,v = a·x + b·y + c per UV set from the original vertices, rebuild the face as four quads around the hole with fitted UVs, add reveal faces, a glass quad (`$data/shared/window_diffuse.png` + `window_vmask.png`, alphaBlending) and a rubber frame; keep the untouched triangles in a second shape and switch both with objectChange.
- Copied effect shapes (e.g. extra grain streams) stay visible in the shop and in game unless some `dischargeNode` lists them as `effectNode`; the effect classes hide their nodes when they load them. After duplicating an effect block, check that every copy is referenced in the XML. ✅
- Base-game vmasks contain baked ambient occlusion. When you make a part switchable or move it, its shadow stays on the surface below. Rebuild those faces with an own neutral mask. When widening a face, compress the UVs into the original face's UV rectangle instead of extrapolating the affine mapping, otherwise the face samples neighbouring atlas areas (visible stripes). ✅

## FS19 base-game vehicles in an FS25 mod (example: Fortschritt HW 80) 📖
- The FS19 base-game `vehicleShader` colorMask rule is the same as FS22: `uv.y < 0` → `colorMat[floor(u)]`, `colorMat<n>.a` = detail-array layer; otherwise layer `floor(u) + floor(v)*8`. The FS19 detail array (`data/shared/detailArray_diffuse.dds`) is a DX10 BC1 array with **40** layers of 512² (174,776 bytes per layer incl. mips). Layers match FS22 (0 paint, 1 dark paint, 2 chrome, 4 galvanized, 5 rubber, 8 silver, 21/22 reflector); 6 = rough grey paint (used by `baseMaterial material="6"`), 31 = light orange.
- Unsaved FS19 `.shapes` are v5: the common reader returns u and v swapped; swap back before splitting into zones. v5 collision shapes carry no convex-hull attachment – compute one (otherwise FS25 cooks at runtime).
- FS19 base-game i3d use relative paths (`../../../shared/…`). `assetLibraryDecals` (bolt/rivet heads) keep the same atlas layout in FS25 but are white there – use the FS25 file with `vmaskUV2`, `alphaBlendingClipThreshold 1` and template `silverScratched` (as the FS25 Rudolph trailers do). The FS19 `connectors_normal` differs from FS25 – ship the FS19 one.
- A cover zone on FS19 layer 5 would map to `rubberBlack` (black detail diffuse × colour ≈ black); use `calibratedPaint` like FS25 base-game covers.
- FORTSCHRITT exists in FS25 as a brand (`brand_fortschritt.dds`) with templates `FORTSCHRITT_GREEN/BLUE/RED/BLACK`.
- To let a colour configuration affect only some parts that share a material, rename the material slot names in the other shapes (material assignment stays). ❓
- Headless Blender: `pip install bpy` works without a GUI. Build parts with bmesh in game coordinates (y up), smart-UV-project, bake AO with Cycles on CPU (load the trailer as occluder), export per loop (position, split normal, tangent, UV) and write a new shape with your own `.shapes` writer. Image row = (1−v)·size as in FS25, so Blender UVs can be used directly. ❓
- When writing subsets yourself, `first_index` counts indices, not triangles. ✅ (file check)
- Body variants via configuration: extra parts as the last child of the body node (keeps index paths), collision copies reusing the same shapeId (the hull is in shape space), a raised fill volume, `dependentConfiguration` for fillUnit/fillVolume, `compoundChildActive/Inactive` for collisions, `translationActive/Inactive` for the cover parent. ❓
- **AO bake for a body variant:** the occluder mesh must not contain parts that are hidden in that configuration (e.g. original side boards hidden under a new wall). Otherwise the new wall bakes black AO – it looks dark even when clean, and a dirt channel driven by 1−AO gets too strong. Faces with AO 0 *inside* a profile (a hat profile welded onto a sheet) are correct and invisible; check whether a dark face is really on the outside before hunting a bug. ❓
- **Hidden parts leave their baked contact shadow** in the vmask of the part they touched (e.g. tailgate arms hidden in one configuration → dark squares on the wall brackets). Fix in the shared vmask: find the touched triangles by position/normal, rasterise them in UV, raise G (AO) per island to the median of a few-pixel ring around it and cap B (dirt) to the ring median. Acceptable when the hidden part covers that spot in the other configurations. ❓
- **Cable-opened hinged body (pulley + post):** the opening angle from a constant cable length gets singular near the end of the tipping range, where the post and the cable line up – a small move of the hinge axis can turn a smooth curve into a 5° jump in one step. Re-solve and check the largest step whenever the hinge, pulley or anchor moves; shifting the pulley a few cm sideways is usually enough. A longitudinal hinge tube through small bearing blocks looks much lighter than solid bearing blocks plus a pin. ❓
  - A post that hangs beside the hinge axis (offset towards the middle, joined to the hinge tube by a head plate) behaves differently from a post straight below it: together with a lower hinge, the old foot height had no solution near the end of tipping. Lowering the cable eye on the post and moving the pulley sideways restored a smooth curve (a few degrees less opening). Let build scripts write wall positions to a JSON file and read them in the fill-volume and collision code, so a moved wall cannot leave the fill plane poking through. ❓
- **Re-resolving i3dMappings after inserting nodes:** do not look nodes up by name – base-game i3d files reuse names such as `fillVolume`, `dischargeNode` or `visuals`, and a "first node with that name" lookup silently points mappings at the wrong node (the path still exists, so a checker does not notice). Resolve every mapping path to its node object before editing and write that node's new path afterwards, or only re-resolve your own nodes with a unique prefix. ✅
- **Fit the fill volume to asymmetric walls:** a trapezoid fill volume whose top is clamped symmetrically to the *narrower* wall leaves a large gap at the wider or vertical wall – in game the heap ends short of that wall and you can see down to the floor (seen up to 32 cm on a body with one vertical and one inclined side). Build the cross-section as a polygon that follows each wall at a fixed inset (1.5–2 cm), with one vertex ring per wall kink, and keep it convex (per side the width only stays equal or shrinks going up; any outward step only at the floor corner). Keep front/back as planes and interpolate z of intermediate rings linearly. Check with a 2D section of walls plus old/new volume. ❓ (convexity kept as a precaution, not a confirmed engine requirement)
  - **Follow-up:** 1.5 cm is only enough next to vertical walls. Next to an inward-leaning wall the fill plane lies almost parallel to the wall while tipping (the load slides towards it) and the grain relief of the fill plane pokes through the sheet – loading looked fine, tipping did not. Leave 5–8 cm there (a straight line from the kink upwards keeps the volume convex). If the wall swings on a hinge while tipping, use the envelope over all angles (points above the hinge first move inwards). Per the community LUADOC, `createFillPlaneShape` takes `maxSurfaceAngle`, `maxPhysicalSurfaceAngle`, …, `allSidePlanes`, `retessellateTop`, and `deformNode` entries shift fill-plane polylines in XZ. ❓
  - **Animated fill-plane edge instead of a fixed gap:** `<volume node="…"><deformNode node="…"/></volume>` (used by a base-game push-off trailer): transform groups at the corners/edge of the volume, grouped under one parent that is moved. The fill volume stores their rest offset, finds the fill-plane edge polyline at that XZ spot and shifts it by the XZ offset; it is re-applied when a moving tool changes or the fill level changes (so continuously while unloading). Use it to keep the load tight to a wall when full and move the edge inwards while tipping. ❓ (game test pending)
  - **Check the unloadInfo position:** while unloading, the fill volume removes material from the fill plane in the rectangle of the `unloadInfo` nodes (centred on the node, `width` along local x, `length` along local z; several nodes sorted by `priority`). If that node sits on the wrong side, the opposite side empties and the load piles up against the tipping-side wall (seen on a converted side tipper whose "left" unload info was at negative x, i.e. the right side). Check the world x of every unloadInfo node against the tipping side; move it per body configuration with `objectChange translationActive`. ❓
- **Reading DDS in Python:** Pillow decodes BC1–BC3 and BC7 (DX10 header) DDS files, enough to sample vmask channels at UV positions or to edit a finished texture and re-encode it. A BC7 → PNG → BC7 round trip is practically lossless; DXT1 → BC7 doubles the file size. ✅
- **Splitting more parts out of a merged mesh shifts index paths:** a new shape inserted as a sibling *before* an existing split shape moves that shape's index path by one; its old i3dMapping stays valid but now points at the neighbour (e.g. the board mapping showed the cover rope). A checker should flag a mapping whose id equals the name of exactly one node while its path resolves to a different node. Splitting by bone **and** material slot (only the rope of a board) is a useful mode for cover-only details. ✅ (checker tested against the bug)
- Small fixed parts that belong visually to a removable part (e.g. the hinge pin of a side board that sits on the body bone, or the arm pin on a board) should follow the same visibility: split them out by box and duplicate every objectChange of the removable part for them. Splits appended under a parent also shift every later sibling that other scripts add afterwards – re-resolve all mappings whose id is a unique node name after such a change. ✅
- **Raised fill volume vs. sloped or shorter walls:** the fill plane pokes through any wall that is narrower than the volume shape. Limit the top width to the narrowest inner edge at that height minus a few cm, and if the new body frame is shorter than the old end walls, slope the volume's ends in so that they are inside the frame at the height where the old wall ends (with a two-level prism shape only the top vertices move). Check for the narrowest side when the walls are not symmetric. ❓

### Wooden extension above a hinged top door (FS19 HW 80 rebuild) ✅
- Moving the extension boards inboard to clear a folding top door leaves a visible gap in game. Better: keep the boards flush with the sheet but start them just above the door's swing envelope (compute it from the hinge position and max angle), then close the remaining gap from the inside with a rebated sealing strip that stays inboard of the door edge at full swing.
- Check clearances with a 2D section (wood profile + door profile at several angles) before testing in game.
- Dirt on custom wooden parts ✅: a vmask blue channel kept below ~40 shows practically no dirt in game. Use roughly median 140, reaching 255 at the bottom and in occluded corners (height factor from rasterising the UV triangles + inverted AO + noise). Wear (R) stays 0 for wood.
- Extra body variants that take the body colour ❓: give the new mesh its own paint slot and add `<material materialSlotName="…"/>` for that slot to the existing `baseColorConfigurations`. Painted-metal wear without a curvature map: put wear (vmask R) near UV-island borders, because an angle-based smart UV unwrap splits islands at hard edges.
- Clearance of body-mounted add-ons against chassis-mounted linkages on a tipper ✅ (geometry check): work in the body frame. Rotate the chassis-fixed linkage points by the negative tipping angle around the tipping pivot. The swept area is the union of the segments from the moving pivot to the body-fixed rod ends. Place struts outside that area (for the FS19 HW 80 front: only above the rest position of the pull rods).
- Z-fighting where self-built profiles overlap ✅ (seen in game): overlapping boxes with coplanar outer faces flicker. Merge all profiles into one mesh and self-union them in bpy (`bpy.ops.mesh.intersect_boolean(operation='UNION', use_self=True, solver='EXACT')` in edit mode). Then run limited dissolve and triangulate before export, because the boolean leaves concave n-gons.
- Own colour templates for a mod 📖: declare `<materialTemplates><template name="…" brand="…" title="$l10n_…" colorScale="r g b" parentTemplate="calibratedPaint"/></materialTemplates>` in modDesc.xml and use the names in any `…ColorConfiguration materialTemplateName`. The first entry is the shop default. Use mod-specific names to avoid clashes with other mods that define similar templates.
- Wide inspection window in a tipper wall without moving the cover hooks outwards ❓ (in-game check pending): keep the vertical posts in place and only cut a gap where the window frame's crossbars run; move hooks, bolts and small cover parts down by the crossbar height so they sit below the lower bar, and move only the lower end of each cover strap (the upper end stays at the tarp). Build every variant (none / normal / large / wide) as its own nodes and switch them with `objectChange` per window option; models that do not offer a variant can still carry its nodes hidden, so one source body serves trailer and truck.
- Moving a wall post outwards (e.g. beside a new window) while leaving its cover-strap hook on the wall ❓ (in-game check pending): split the post's small parts – rivets, foot bolts and caps move with the post; the hook and its bolts (small parts on the profile front within the hook's height band) stay at their x, move back by the profile depth onto the panel and below the next crossbar. Move the strap's lower end with the hook, but apply the depth change only below the crossbar, otherwise the strap cuts through it.
- Spare wheel that matches the tyre option ❓: add it as an extra (5th) wheel to every `wheelConfiguration` with the same `dimensions` as the other wheels, so that the brand variants the game generates carry a matching spare. Set `physics repr` to a node far above the vehicle (e.g. y 12) – **not inside the frame**: at 1.5 m inside the chassis the suspension ray (radius + travel downwards) most likely hit the vehicle's own collision, the spare got "ground contact" and the trailer dragged as if a wheel was blocked ✅ (symptom; cause ❓), `driveNode` to the visible lying spare – the driveNode itself must have rotation 0/0/0 (otherwise the log warns `Rotation of driveNode ... is not 0/0/0`), so put it inside a parent node rotated 90° about z, and `transRatio="1"`, `restLoad="0"`, `brakeFactor="0"`, no tracks or particles. Hide it with a yes/no configuration on the parent node. Alternative without physics: `dynamicallyLoadedParts` for the tyre and rim per size (`shaderParameterName="widthAndDiam"` for `rim001`), but those do not follow the brand.
- Poly budget for generated detail (bolts, rivets) 🔎: on a trailer body with a few hundred bolts, the bolts can hold ~90 % of the triangles. Before trying to weld vertices, check why vertices are duplicated – hard edges and UV seams need them, so welding saves little. Cheap bolts: no bottom cap (it sits on the surface), top as one n-gon, 8 segments for a round head with smooth-shaded sides and a hard top edge, 10 for a washer, 6 for the nut; no hidden caps between stacked parts. That halved the triangles and the .shapes size of each body option here (~96 → ~32–44 triangles per bolt).
- Hinged add-on body that opens while tipping (e.g. a chaff body that swings up on bearings on the far side) 🔎: give the body its own TransformGroup with the origin on the hinge axis, as the last child of the tipping node, and add a rotation part for it to the existing tip animation (start with the tipper, end earlier so it leads). Collision copies under that node move with it. A visible push rod: `movingPart` on a node at the fixed pivot whose local Z points at a `referencePoint` on the body; the `referenceFrame` defines "up" (its Y axis), so for a rod moving in the front plane use a frame rotated `90 0 0` (Y = vehicle length axis) and set the node rotation so its Y matches that too (FS rotation order R = Rz·Ry·Rx). Add an inner tube as `translatingPart` and check the overlap at full stroke. ❓
- Rigid strut that drives a hinged part while tipping (no hydraulics) 🔎: put the strut as a `movingPart` on a node that does not tip (e.g. under the chassis mesh) pointing at a `referencePoint` on the hinged part, without a `translatingPart`. Compute the hinged part's angle for each tip angle so the strut length stays constant (2D: rotate the reference point about the hinge, then the whole tipper about its pivot, and solve |C − R(φ, θ)| = L for θ), and write it as consecutive `part` segments of the same node in the tip animation, synchronised with the tipper part. A grid search over pivot positions quickly shows which geometries open monotonically. ❓
- Cable and deflection pulley that opens a hinged part while tipping 🔎: lever on the hinged part, cable from a fixed chassis anchor over a pulley on the tipping body to the lever end. Solve the hinge angle per tip angle from a constant cable length = tangent segment anchor→pulley + wrap arc (r·wrap angle) + tangent segment pulley→lever, in the body frame (rotate the anchor backwards about the tip pivot). Straight cable pieces: `movingPart` with `scaleZ="true"` (model the mesh at rest length; scale = current distance / rest distance). The tangent points move around the pulley as the angles change, so put the cable end point and the upper cable piece on "carrier" nodes on the pulley axis that the tip animation rotates by the tangent drift, each carrying an arc of cable in the groove (choose arc lengths so their sum ≥ the largest wrap and each ≤ the smallest wrap). The pulley turns without slip by Δtangent angle − Δsegment length / r. Rings (thimbles) round the pins look right for any cable direction. A grid search over anchor, pulley and lever positions shows which layouts open monotonically; check matrix code there (a transposed rotation in an einsum gave fake "jump" solutions). ❓
  - Layout that matches common FS22 mods and real chaff bodies: a post hangs from the hinge (braced by a diagonal to the opposite corner), a short link at the post foot, the cable runs level to a pulley low in the middle of the tipper front/rear wall, over it and down to the chassis. With the anchor straight under the pulley the cable gains more length than a ~0.66 m post can take up; move the anchor a little towards the tipping side (gives a near-linear 0→~50° opening). Make the link a `movingPart` aimed at the upper tangent point and the upper cable piece a child at the link end (listed after the link). Never pad a node name inside the quotes when generating XML (`node="name   "` → "Index not found"); a checker should require every node reference to be a mapping id or index path. ❓
  - Tangent angles from atan2 jump by 360° during the motion; normalise every angle difference to (−180°, 180°] before writing carrier and pulley rotations. If the wrap angle varies a lot (e.g. 50…130°), add a third cable arc on a carrier that turns by the mean of the two tangent drifts. ✅ (render)
- Hiding parts of an FS19 merged (skinned) mesh per configuration: scaling the bone with `objectChange` leaves the part floating; move the bone's triangles into their own unskinned shape under that bone and switch its visibility. If the bone is rotated in its rest pose, do not transform the vertices: put the new shape in a helper TransformGroup with the inverse of the bone's rest transform (inverse(bone world) · mesh node world), so the vertices stay in mesh space and the part still follows the bone. ✅ (rest pose checked in render) ❓ (in-game)
- Z-fighting on add-on bodies: two separately exported shapes (e.g. a side rail and an end frame of another config part) must not share coplanar faces – end rails at the frame instead of running through it. Within one part, gussets placed slightly in front of struts also flicker where they overlap; put them in the strut plane and boolean-union the frame into one body. ✅ (render) ❓ (in-game)
  - Stronger fix: build one shape per configuration combination and boolean-union all painted parts (Blender `intersect_boolean` UNION, `use_self`, EXACT; parts must be closed solids), with small hardware as a second material in the same shape. Two independent configurations (e.g. volume × front panel) without AND logic: a TransformGroup per value of the first config, the variant shapes inside toggled by the second config – visibility is inherited. Bake AO per variant into its own UV tile (`bake.use_clear = False`, hide the other variants from render). ✅ (render) ❓ (in-game)
  - Then remove the duplicates: give each triangle the set of combinations it appears in (position + material), split the set into rectangles (values of config A × values of config B) and export one shape per rectangle. Visibility without relying on objectChange order: a set with one value → objectChange in that value (true/false); with all but one → objectChange in the missing value (false/true). A node switched by two different configurations takes the last applied value – put such a shape inside a group (group by config A, shape by config B). Verify all combinations by recomputing the visibility from the XML. ✅ (render pixel-identical) ❓ (in-game)
- Measuring "flush with the body wall" on an FS19 merged mesh: take the extent only from vertices skinned to the wall's own bone. Side boards, latches and door arms on other bones often stick out several cm past the end walls (HW 80: wall 2.985, board ends 3.052) and give a body that is too long. ✅
- Hiding one side wall of a merged LS19 body: split that bone's triangles into their own shape first (rigid shape under the bone), then toggle it with a visibility objectChange.
- Moving a part to the other side by configuration (e.g. spare wheel left/right, the wheel-chock holder going to the opposite side) 🔎: instead of mirroring geometry (flipped winding), rotate a parent node by `0 180 0` about the vehicle's centre line and shift it by `z = 2·zc` (zc = the part's z centre) with `objectChange rotationActive/translationActive` (+ `…Inactive` defaults). Parts baked into a merged mesh must be cut out into their own shape first; parking nodes such as `wheelChock` parking nodes can be wrapped in a new parent at the same tree index so other i3dMappings keep their paths.
- Colour option for a stripe or bead on an existing mesh 🔎: move the faces of that region (select by height band and side) into a new material slot that copies the paint material, then add a `designColorNConfigurations` block pointing to the new `materialSlotName`. Do this before splitting the mesh into moving parts, so every part keeps the slot. Default the option to the body colour so the stripe is invisible unless chosen.
- Parts that depend on two configurations ❓ (in-game check pending): a node should be switched by `objectChange` from one configuration only. When cover hooks/straps already follow a window or grain-door option and must also disappear with "cover: no", nest them: group `coverDep_*` (switched by the cover configuration) > optional group for the cover open animation > the variant node (window option). To wrap an existing node, insert the group at the node's index in its parent: sibling index paths stay valid, the group takes the old path and the node gets `|0`. The FS25 Rudolph trailers' tarp hooks on the right drop side (bone doorRight) stay visible without a cover in the base game; they can be cut out of the merged mesh and placed under their bone so they still fold with the side. When searching meshes for a part by shape, use a distinctive seed (e.g. the hook base plate with its triangle count): matching only the size of a decal plane also hit side-wall latches.
- Baked AO shadow of a removed part ❓ (in-game check pending, values measured): base-game vmasks carry the shadow of attached parts (FS25 Rudolph `tdk301Shared02_vmask`, G = AO, about 113 instead of 239 under the cover-strap hooks on the wall posts). Without touching the texture: cut the face at the shadow band and give the middle piece the UVs of a clean spot on the same face (evaluate the original triangle's affine UV map at the shifted position, all UV sets). To measure, compute the UV at a world point with barycentric coordinates and read the vmask with PIL (BC/DXT decode works); the row is (1 − v) · height – reading v directly put the dip 15 cm off.
- Base-game models are not always symmetric ✅ (measured): on the FS25 Rudolph TDK 301 the front-wall posts and the middle post sit a few millimetres off-centre (inner post edges +0.233 / −0.225). Mirrored dimensions taken from one side leave a gap on one side and an overlap on the other. Measure edges per side from the geometry and give selection limits a few millimetres of slack.
- Shortening a tipper body by one wall field ❓ (in-game check pending): the reverse of stretching. In world space, per connected part: long parts crossing the removed field move per vertex (vertices inside the field collapse onto the remaining post; degenerate triangles are harmless), field contents and the duplicate post are deleted (keep mask in the regroup), everything in front moves as a whole, and nodes (bones, lights, joints) follow the same rule as points. The node structure stays the same, so the trailer's i3dMapping paths remain valid. To put two bodies into one truck, run the body transplant twice and rewrite the truck's mappings to the new paths in between.
- **Small add-on parts at base-game level (brackets, hinge eyes, lugs):** plain boxes read as crude next to FS25 assets, and parts set off a surface by a few mm look floating. Put the back face exactly on the measured surface, model round parts round (12–16 sides), give boxes a ~2 mm bevel (`bmesh.ops.bevel`, 1 segment: 44 instead of 12 triangles, gives a highlight under clear coat) and use washer + hex head (6 sides) for bolts. Stays low-poly but looks like a base-game part. ❓
- **Welded joints that look real at low cost:** end a diagonal with a mitre on the face of the member it meets (clip its outline polygon on that face) instead of letting both overlap; put a small gusset in the acute angle; add fillet welds as triangular prisms (3–4 mm legs) along inside corners and a cone frustum around welded bushings; give lugs a round head (convex hull of bar + circle). Bevel only edges with a real crease (> ~30°) so cylinder sides stay smooth. Pieces that a boolean union merges into one plate must not be bevelled separately – the bevels leave grooves at the seams. Before adding a standoff or bracket, check what other meshes occupy that space (a stub hidden inside a board was clearly visible in game). ❓
- **Convex hull is not an outline tool for lugs:** the hull of a narrow bar and a wider round head becomes a long wedge (edges no longer parallel to neighbouring parts). Build the outline explicitly (straight bar, short flare, arc) – Blender extrudes and triangulates a concave n-gon fine. When a mesh field is split into convex parts, give all parts the same pattern phase so the strips run through the seam. When removing a part by config, check every face its baked AO touched, front and back (shared UVs), not only the obvious contact face. ❓
- **Measuring clearance against another mesh:** bounding boxes of triangles that touch a region overstate it (a long triangle reaches far beyond the part you care about) – in one case a notch ended up 6 cm too wide. Slice the mesh with a plane at the exact depth of the new part and read the section; check several depths, because end posts or flanges often start only a few mm further along. ❓
- **Black, view-dependent flickering wedges after a boolean union:** the union leaves zero-area triangles and slivers; their UV area is zero, so tangent generation returns zero/NaN or non-orthogonal tangents, and with a normal map plus clear coat those triangles render black and flicker with the view angle. Clean up after the union (dissolve degenerate faces), drop zero-area triangles at export, and orthogonalise every tangent against the normal, rebuilding broken ones from the triangle edges and UVs (fallback: a fixed direction perpendicular to the normal). Check the exported vertex data: tangent length ≈ 1 and |n·t| ≈ 0 everywhere. In one case this was not the cause: a generated vmask put edge wear (R) on every UV island border, and the boolean had cut large faces into long thin wedge islands, so whole wedges were "worn" (R mean 118) and showed as dark, view-dependent wedges. Generate wear only along real 3D edges (crease > ~30° or open border), drawn into UV space. ❓
- **Welded-looking frame corners:** build a bent corner post as one square profile per straight piece with mitre cuts on the angle bisector (cut-plane normal = normalised sum of the two directions) instead of overlapping boxes plus a filler plate. ❓
- **Generated parts with a coarse texture atlas:** if a big generated body shares one 2048² atlas (about 2 cm per texel) and the boolean union split its faces into many small UV islands, baked AO and wear bleed between neighbouring islands and jump between mip levels – dark wedges that flicker with distance and angle, even with clean normals and tangents. Keep baked detail weak and smooth there (light AO, no AO in dirt, wear only as thin lines on real edges), or give the faces a proper UV layout / higher resolution. ❓
- **Unwrap only connected meshes:** if a generated mesh is built from triangles with their own three vertices each (e.g. `from_pydata` per triangle after splitting by configuration), Smart UV Project makes every triangle its own island. Baked AO, dirt and wear then change at every triangle edge – each panel shows a diagonal line, and thin triangles become dark flickering wedges. Weld duplicate vertices (remove doubles) before unwrapping and count the islands as a check. ❓

### Cleaning up after a boolean union; wear only on convex edges (❓ technique, visual result confirmed in renders only)
- An EXACT union of touching parts (welds, rails, posts on sheets) leaves coplanar same-facing overlaps (z-fighting) and internal back-to-back contact faces. Embedding parts by 0.5 mm made it worse (twice the triangles, many more overlaps).
- Post-pass: group triangles by plane (normal rounded to 0.01, distance to 0.5 mm). Delete a triangle whose area (sampled at ~36 barycentric points) is fully covered by remaining same-facing triangles of that plane, smallest first so no holes appear. Also delete triangles fully covered by opposite-facing ones (internal contact faces) – only valid if there are no zero-thickness sheets. Example: 21.7k → 19.2k triangles, overlaps 425 → 58.
- Edge wear in the vmask: merge edges by their supporting line (T-junctions after the union otherwise look like open edges) and draw wear only on convex edges with > 30° dihedral; concave corners (rail on sheet) produced a bright wear line across panels.
- To keep ~90 % paint on thin struts, multiply the wear by a sparse spot mask (blurred noise, top ~10 %) after the offset subtraction.
- Height-based dirt for add-on parts: use absolute height in the vehicle frame, not the object's own min/max, or the top of a small extension gets as dirty as the bottom of the trailer.
- Height-based dirt from a UV raster: rasterize the height from **all** material groups that share the atlas. If only one group is rasterized, texels of the others (e.g. galvanized ladders) inherit the height of the nearest rasterized texel and get dirt in the wrong places. Also do not derive edge wear from UV island borders after a union: the union splits flat panels into many islands and every border becomes a wear line.
- Frame corners that look like two profiles pushed into each other: build the whole perimeter rail as one closed sweep with a bend radius per node (arc around axis d0×d1, centre on the bisector at R/cos(θ/2), rings shifted onto the bisector plane for a constant section). Square parts under the bend (corner angles) should end below the rail, otherwise their sharp corner sticks out of the bend. (❓ visual result checked in renders only)
- Flush parts still look separate when the coplanar pieces sit in differently rotated UV islands: the detail-map grain changes direction at every joint. Use a world-planar UV1 per plane for the detail maps (u = normalize(up × n), v = n × u; tangent = u axis) and move the baked atlas to UV2 with `customShaderVariation="vmaskUV2"`. (❓ untested in game)

### Extracting a body from a merged mesh / tractor unit from a tipper (truck pack work, Nov 2026)
- Keep only triangles whose bones lie under the body subtree; replace unused foreign bone ids with a body node. When subsets are dropped, **filter `material_slot_names` too**, otherwise the written shape no longer matches its header and positions read back as garbage. ✅
- Put both LOD shapes into a new group with the original `lodDistance`, or both LODs render at once.
- Children of a `lodDistance` node should be the Shapes themselves (or empty groups): true for all 267 two-level LODs in the base-game vehicles (✅ counted). ❓ Shapes nested one group deeper apparently are not switched, so the coarse level pokes through at close range. When splitting a LOD level into several parts, give each part its own LOD node: near = (Shape, empty group), far = (empty group, Shape), and put visibility objectChanges on that node.
- ❓ Emblem on a chrome strip: instead of a decal on top, cut a hole into the strip, set a dark plate 1 mm deeper and add the figure as a slightly raised chrome part with side walls. No stacked faces, so nothing can flicker or vanish at flat angles. (✅ looks good in game)
- After replacing a trim part, test for see-through gaps instead of only looking at renders: dark interiors hide them. Cast rays from many viewpoints (ignore back faces) or render with a bright background. Best fix: read the boundary edges of the old part (edges used by only one triangle) and end the new part on exactly those unrounded vertices; rounding by 0.05 mm already lets single pixels shine through. Fallback: a black strip about 3 mm behind both edges.
- Nodes that hung on the trailer frame (discharge nodes) can move into the body under a group carrying the inverse of the body's world matrix: all local translations, including `translationActive` in objectChanges, stay valid.
- When shortening a body, choose the removed windows so logos/lettering lie outside (decal letters are separate components). Do not shift ancestors of the body (component root at z 0).
- FS22 merged mesh at the front wheel (`axisFrontLeft`): vertices are in shape space (world = W(shape)·P), not bone space. To split parts off as a static shape: transform to world, then to the new parent, clear `HAS_SKINNING_INFO`/`SINGLE_BLEND_WEIGHTS`, empty blend indices. ✅
- Tractor variant of a converted tipper: re-run the conversion pipeline up to (not including) the step that removed the fifth wheel and take the parts from there (same materials/UV sets). Semitrailer joint first in `attacherJoints`; hose targets as in the FS22 tractor.
- Finding round (bias/balloon-look) base-game tires: measure the cross-section instead of guessing by name. Rasterize all lod0 triangles into (axial offset, radius) and take the width at 93 % of the section height relative to the max width (round ≈ 0.6, square ≈ 0.9). Around R 0.55 m the roundest are BKT TF8181, BKT i1 (19L-16.1) and Mitas AR-01; Continental Off-Road HCS (incl. 14.00R20) and BKT AS504 are square. In tire i3d files `0|0` is the lod group, the mesh is `lod0` below it. Sizes whose wheels.xml category is not in `tireCategories` must be added with a fixed `filename`, not `dimensions`. (❓ in-game look untested)
- Tractor unit as a chassis option of a tipper truck (❓ game test pending): one extra wheel/chassis configuration per tyre option hides the body, sets its collisions `compoundChildActive="false"` and shows the fifth-wheel parts (hidden in the i3d, only `visibilityActive="true"`, no inactive values – otherwise the other variants overwrite them in undefined order). Add the semitrailer joint through a second `attacherJointConfiguration` (`isSelectable="false"`) as the **last** joint so the other joint indices and hose targets keep their numbers; every option sets `dependentConfiguration attacherJoint`. Do not force a user-selectable configuration (e.g. grain door `trailer`) to a special entry through a dependency: switching back leaves the stale index. Keep the tipping parts invisible with a 1 l body fill unit instead.
- Welded-looking tube frame with a sloped gable (❓ game test pending): a single mitred sweep only matches if every segment shares the same cross-section "up". When the gable rises and the side rail is level, the gable profile is tilted by the slope and the mitre shows a twisted step. Build it like a workshop would: run the level rail straight through to the end face, cut the sloped tube with a vertical plane at the rail’s inner face (sweep with a custom end-cut normal) and butt it on. Use a profile height of h·cos(slope) so the vertical cut is exactly h tall and top/bottom stay flush. Add triangular fillet welds in the inside corners and a low bead (5-point profile, foot sunk 0.5 mm) across the flush joints, all inside the frame boolean union. Preview pitfall for simple z-buffer renderers: triangles reaching behind the camera get dropped entirely, so long rail triangles seem to vanish – use a distant camera with a narrow FOV for close-ups.
- Blender EXACT boolean union can leave interior faces when profiles pass through each other (❓ game test pending): side faces of a post inside a rail and rail caps inside the post survive, bake to AO 0 and bleed into visible faces through a coarse vmask atlas (dark spots at every crossing). Coplanar inner faces (both parts flush on the same sheet) make it more likely. Fix: record every axis-aligned part as a box while building, and after the union delete each face whose centroid lies at least 1.5 mm inside any box (more than the 1.17 mm depth of a 4 mm two-segment bevel, so bevel faces survive); also sink rails 1 mm into the separate sheet to avoid coplanar faces. Identical parts shared by several configurations: build them once as their own shape and reference the same shapeId from both configuration nodes, sharing materials and the vmask atlas of one of them.
- Never delete a node when older i3dMappings (index paths) stay in the XML: the following siblings shift and old mappings silently point to the wrong node (seen: a cover collision mapping hit a TransformGroup → "Failed to call setIsCompoundChild on '…'"; a logo option toggled a collision). Leave an empty TransformGroup with the same name instead. Check: mapping id ≠ target node name although a node with that name exists. ✅
- Do not hide a `sharedLight` link node through an objectChange ("Shared light link node … is hidden!"); move it per option with `translationActive` instead. ✅
- Finding and removing hidden faces (❓ game test pending): per shape, test against itself only (parts inside one shape do not move relative to each other). From sample points on every face (centroid, 6 fixed points, plus one per 4 cm²) cast K rays into the hemisphere in front of the face (Embree via trimesh); a face is hidden only if NO sample point has a free ray in ANY direction. Two pitfalls: testing only the centroid marks whole large sheets as hidden when the centroid sits behind a post; and a hit only blocks if the hit face shows its FRONT to the viewer – single-sided rendering lets you look through back faces of open meshes onto inner faces. Skip skinned shapes, double-sided/transparent materials, effects and (to be safe) tarpaulins. Verify with before/after renders per shape from several directions (pixel diff). For self-built parts remove hidden faces before baking AO, otherwise their AO-0 texels stay in the atlas. Result on a converted tipper: 102 k → 94.9 k triangles.
- Deleting interior faces with a box test: never test only the triangle centroid (✅ bug seen in game, fix ❓): after a boolean union faces are often long thin triangles spanning a whole profile, and their centroid can happen to sit inside a post that touches only a small part – the whole face disappears and you see the sky through the gap. Require the centroid ≥ 1.5 mm inside the box AND all three vertices inside the box (0.2 mm tolerance). Check every clean-up against an uncleaned reference build: sample the visible reference surface (1 point per cm²), cast back along the normal from 1.5 mm in front, and expect a front face of the new build within 3.5 mm. A few before/after screenshots did not reveal the bug.
- Avoiding black spots in the vmask for good: compute AO yourself instead of baking it in Blender (❓ game test pending). Blender bakes AO from every texel; texels on edges, slivers or faces where other parts sit flush/inside start within foreign geometry, get AO 0 and bleed through a coarse atlas (a rail front face may be only 2–3 texels tall) onto visible neighbours. Own AO: rasterize texels per triangle, measure from a point slightly inside the triangle and 1 mm in front of it, cast K cosine-weighted hemisphere rays, and count a hit within the AO distance only if its FRONT faces the texel; fill texels outside UV islands with the nearest island value. It is also faster than the Cycles bake. In addition remove hidden faces before computing AO and do not push parts into each other with coplanar outer faces – cut them flush and weld them instead.
- Hidden faces on multi-part bodies (❓ game test pending): when a body is split per configuration into part shapes (shared triangles only once), do not compare part by part when checking for holes – a top face that seems missing in one part is covered in game by a neighbouring part of the same configuration. Compare per configuration with all its parts. Run the hidden-face test with a confirmation pass (2 mm offset, 4× the directions), otherwise 2–3 mm bevel slivers in inner corners count as hidden.
- Do not use smart_project for vmask UVs after a boolean union (❓ game test pending): the union splits every plane into many thin wedges that only touch via T-junctions (topologically separate), smart_project turns them into hundreds of islands scattered over the atlas – AO/dirt jumps at every wedge border and mip levels mix unrelated islands (flickering, staircase artefacts). Instead build a planar atlas: group triangles by plane (normal ≤ 1°, offset ≤ 1 mm, same rigid group), project each spatially connected piece flat onto its plane as one chart and shelf-pack the charts at maximum scale. The same location in several configurations then shares the same texels. Repairing the T-junctions by splitting edges + limited dissolve + re-triangulation tore gaps into faces – avoid it.
- **Bulk stream stops in mid-air:** a `TipEffect` draws the stream down to the hit point of its downward ray (e.g. the top of an unloading trigger) plus `extraDistance`. With `extraDistance="0"` the stream visibly ends above the grate. Base-game grain-door streams use about 0.65–0.7, rear/side streams 0.2–0.5. ❓
- **Tractor unit front axle lifts with a semitrailer:** the fifth wheel `attacherJoint` (jointType semitrailer) had `lowerRotLimit` X = 0.8°. If the fifth wheel sits higher than the kingpin of the level trailer (bigger tyres make it worse), the trailer cannot pitch and levers the tractor nose up. Reference trucks use about 5–12° for X. Raising it to 10° did not fix the case it was tried on, so the cause is still open. ❓
- **Semitrailer front axle floats on a tall tractor:** if the fifth wheel sits higher than the kingpin of the level trailer, the trailer tilts about its rear axle and the front axle lifts by height difference × (axle spacing / kingpin-to-rear-axle distance). Wheels can only drop by `suspTravel × initialCompression` (0.08 × 10 % = 8 mm here). More droop (e.g. suspTravel 0.2, initialCompression 50) lets the axle reach the ground. ✅

- **Per-body, animated unload effects:** if several body configurations share one tipping side, a body that opens differently shows the effects in the wrong place. Without touching the default body: give it its own dischargeNode (own node) with its own effect nodes. The emitter shape and the skinned effect shape (TipEffect) can reuse the same shapeId; for the skinned one add new bones whose rest world position equals the original bones (otherwise it is offset) and point `skinBindNodeIds` at them. Move a group holding emitter + bones with `<part startTrans/endTrans>` in the tip animation, and store the group in the i3d at its start pose. Make **all three** effects own copies (particle emitter, TipEffect plane and the large "smoke" effect) and tie the lift to the opening (compute the flap edge over its angle, several `<part>` pieces) – a lift that finishes too early looks like "no change". ✅ (game test)

### Replacing the whole body, keeping only chassis and tipping cylinder (FS19 merged mesh)
- Some real-world bodies replace the complete tipper (e.g. forage bodies on East German HW 80 trailers): hide not only the side
  walls but the whole tipping bridge (floor, sub-frame, front/rear walls). In a FS19 merged mesh, `split_bone.py <i3d> <mesh> tipper
  <newName>` moves every triangle weighted to the tipper bone into its own shape; the new body's design configuration hides it.
- The new body then needs its own floor and sub-frame, with the pivot lugs exactly on the old tipping axes (measure them from the
  split shape: vertex clusters below the sub-frame) and a mount at the `hydraulicBodyRef` node for the cylinder head.
- Geometry can be built entirely with numpy (no Blender): polygon prisms with ear clipping, winding from the sign of the mapping's
  determinant, sheets as an offset outline (trapezoid beads), parts sunk 1 mm instead of coplanar, then hidden-face removal, a
  planar UV atlas and ray-traced AO. ❓ (not yet tested in game)
- Identical panels can share one shape placed several times; for the opposite side use a 180° rotation about y instead of a
  mirror (keeps the triangle winding).

### Base-game quality for self-built parts without Blender (numpy mesh kit) ❓ (renders only, not yet tested in game)
Sharp-edged boxes with flat normals look like a beginner model next to GIANTS parts. A small numpy kit that worked well:
- Build everything as a **sweep** (2D profile along an axis, with the profile shrunk by the radius at both ends = end chamfer) or as
  a **shell** (grid surface with thickness, inner side offset along the local normal). Profiles: rounded rectangle (4–8 mm radius),
  "thick filleted polyline" for bent sheet sections with real wall thickness and bend radius (U, hat, angle sections), circles with
  16–24 segments, hexagon with a chamfer for bolt heads (+ washer, nut with thread end), a slightly convex fillet-weld profile swept
  along the corner line, a lathe (surface of revolution) for round housings.
- **Corner normals by auto-smoothing**: average the area-weighted face normals of all faces sharing the vertex whose normal is within
  ~40° → rounded edges look soft, large faces stay flat (like Blender's weighted-normal modifier), 90° edges stay hard.
- **UV atlas from the construction itself**: every sweep is unrolled (arc length around the profile × distance along the axis),
  caps are planar, shells use their (u, v) arc lengths; pack the charts in shelves (long strips lying down, 2-texel gutter for tiny
  parts). No smart-project islands, no wedge charts after unions.
- Detail-texture UV (UV1) can be a projection perpendicular to the corner normal: smooth surfaces then share vertices; a per-face
  projection doubled the vertex count in our case.
- Pressed (beaded) side sheets of East German trailers are not round: use a breakpoint table per bead – short steep step at the
  lower edge, flat bead face, sloped return at the top, only tiny radii (one or two extra points per knee), small flat groove – and
  put the grid rows exactly on the breakpoints. Let the beads fade out over ~5 cm towards the panel edges (smoothstep) so a vertical
  joint profile can sit on a flat strip. A sine-shaped bead looked like stacked logs.

### FS19 HW 80: two tipping cylinders, keep the original sub-frame 📖
- The FS19 base-game HW 80 merged mesh holds TWO telescopic cylinders (front z ≈ 2.18, rear z ≈ −1.52, head cap up to y 1.309) that
  share one bone chain; the `bodyHydraulic`/`hydraulicBodyRef` nodes at z 0.331 are only the common reference. Split vertex clusters
  per bone by position before building mounts.
- When replacing the body, keep the original floor and sub-frame: split the body shape by a world box (all triangles below the floor
  top into a new, always visible shape) and hide only the walls in the new body configuration – the cylinder mounts stay correct.
- In one FS22 SGA mod the rotated `mainSupport` group is the side-wall opening linkage, not the cylinder mount; its forage-body side
  walls use 7 inward-pressed channels (112 mm wide, 27 mm deep, 206 mm pitch) running to the panel edge, 44 mm folded panel edges,
  20 mm joint gaps.

### Side-wall opening linkage without a script ❓ (built, not yet tested in game)
- Pattern seen in an FS22 forage-body mod: the wall itself rotates in the tip animation; the linkage rods are `movingPart`s with
  `scaleZ="true"` pointing at a pin node on the tipping body (one rod from a fixed chassis lever, one from the wall's clevis). A
  rigid rod would have to slide far through its guide when the body tips, so the stretch is the practical compromise. Only stretch
  plain tubes; keep eyes, brackets and nuts as fixed parts.

### Rigid side-flap linkage with chained moving parts ❓ (built, not yet tested in game)
- A tipping-trailer flap that hangs on two links (a straight lever pivoted on the end wall, driven by a fixed-length rod from the
  chassis, and an upper link to the flap) can be done without stretching: chain `movingPart`s with `localReferencePoint` (lever: joint
  at rod length from the chassis anchor; upper link: end at flap height from the lever end; flap node as child of the upper link aiming
  at the lever end) and `dependentPart`s – the same pattern as the base-game FS19 HW 80 door arms. Check the geometry in 2D first: with
  rigid links the chain can lock before the full tipping angle.
- The lever pivot position matters most (2D simulation, ❓ not yet tested in game): on one end wall, moving the lever pivot 15 cm to its photo-measured position raised the locking angle from 22° to 41°. Check body-fixed pivots against photos (normalised to body width) before moving the chassis rod. Each part's half swing for its reference frame = half its angle at the maximum tipping angle (for the chassis rod: body-frame angle minus tipping angle).
- The `referenceFrame`'s y axis appears to act as the up vector when the part is aimed (❓ inferred from behaviour): one shared frame with world-up made vertical parts spin about the vertical axis and parts swinging more than 90° flip by 180°. Give each part its own frame, y = the node's rest y rotated by half its swing (the FS19 door arms do the same with frames rotated about z).
- Moving parts aim in 3D: keep each referencePoint (and localReferencePoint) at the same longitudinal position as the aiming node. A 3 cm offset made a 5 m side flap yaw about 1.4° (a visible gap at the rear end). Add helper nodes in the right plane.
- Smaller tipping angle for one configuration only: copy the tip animation, cut it at the time the body reaches the target angle (interpolate every part linearly) and use the copy as tipSide animation in that `trailerConfiguration`; rescale `startTipTime` (fraction of the duration), keep `speedScale`.
- Bolting add-ons to existing chassis members: identify the profile from its triangles first (face normals per triangle, not just bounding boxes). A part that looks like a plate in the bounding box can be the open side of a C-channel – bolts placed there float in the air. Bolt through the web with a mounting plate inside the channel instead, and allow for a sloped member (usable height shrinks along the plate). ✅ geometry check, ❓ not yet tested in game
- Open profile ends butted against rounded tubes leave a wedge gap at the fillet; you can see into the hollow profile and out the other end. Push profiles into the mating part by the corner radius and close their ends. Do not split corrugated sheets at posts – run the sheet through and put the post on/through it as a solid profile, otherwise open corrugation ends next to the post show gaps. ✅ geometry check, ❓ not yet tested in game
- If a wheel gets its own `driveNode`, the repr no longer spins: point `<hubs><hub linkNode=…>` at the driveNode, otherwise hub and wheel nuts stand still (✅ seen in game).
- When re-parenting a node, resolve all `i3dMapping`s to nodes first and rewrite them afterwards – removing a child shifts the index
  paths of all its siblings.


## Building a new implement from scratch (concrete weight)
- Base-game weights: `vehicle type="implement"`, category `weights`; i3d = non-renderable compound collision box as component, visual shape below it with `attachable` (attacherJoint, topReferenceNode, trailerAttacherJoint) and `collisions` (compoundChild + `tensionBeltMesh01`). 📖
- Input attacher joint orientation: local X points away from the tractor. Rear implement (tractor at +Z): `rotation="0 90 0"`; front weight (tractor at −Z): `0 -90 0`. 📖
- Car tow ball on an implement: `jointType="trailerCar"`. 📖
- Base-game weights, three-point geometry (read from `attacherJoint`/`topReferenceNode`, bottom at y = 0): lower-link pins 0.31–0.43 m high (Tenwinkel B2500 0.413, AGCO 0.336, CLAAS W1800 0.333, Fendt 3300 0.433; only the small Tenwinkel Top 450 at 0.21), mast 0.47–0.82 m (B2500 0.53). Pins much lower (0.20) cannot be lowered far enough by the hitch. All base-game weights use `bottomArm categories="2" ballType="2"` (ball with guide cone), only Fendt 3300 `ballType="1"`; none sets `ballDefaultVisibility`. 📖
- Lift height of weights = `inputAttacherJoint/distanceToGround upper` (base game, Tenwinkel): B2500 lower 0.32 / upper 1.05; weight750/1000/1500 and Gusscom 1250 0.3 / 1.0; weight600 0.3 / 0.85; Top 450 0.3 / 0.8; `upperRotationOffset` mostly 3 (B2500 −1). With upper 0.8 a weight hangs visibly lower than base-game weights when raised. 📖
- Clearance behind the lower-link ball: the lower-link hooks reach behind the ball. Base-game Tenwinkel weights keep 12–18 cm free behind the pin axis in the ball zone (|x| 0.41–0.52, pin height ±0.10). With 5.5–7.5 cm the lower links clipped into the weight depending on the tractor; 11 cm was enough in a test with a Fendt. Count base plates and bolt heads. ✅
- Heavy free-standing weights jittering: from roughly 2.2–3.3 t a weight standing on its own may jitter permanently once the player comes close (contact points appear and disappear in the physics debug view, Ctrl+F3). In a test this happened on player-landscaped farmyard terrain with painted asphalt, and the base-game Fendt 3300 weight did it too. Next to the base-map shop everything stood still. Lighter weights (≤ 2.2 t) were stable everywhere. Mass, centre of mass, density, solverIterationCount, inertiaScale and the collision layout made no difference. So before changing a model because of a jitter report, place a base-game object of the same mass next to it and test on untouched ground. ✅
- Three-point clearance: keep ≥ 16 cm free in front of the lower-link pin, also 10–14 cm below it (the lower-link hook wraps behind and under the ball), also against curved bodies (a lying round weight whose shell bulges as far forward as the pins makes the links clip into it). With `bottomArm categories="2"` the ball sits at x ±0.43, so pins only need to reach ~0.48. ✅ (clipping seen in game) / 📖
- Flickering shadows ("shadow on, shadow off" next to plates): plate edges and weld backs sitting 0.1–1 mm below a surface are invisible but still cast shadows almost inside that surface (shadow acne). Sink embedded plates 3–4 mm and weld feet ~1.5 mm into the mating surface; check by searching for triangles parallel to the surface within ~1 mm. ❓ (fix pending in-game confirmation)
- The base-game lower-link balls (`bottomArm ballType`) come with their own linch pins – do not model extra pins on the implement. Base Tenwinkel B2500 lower pins reach x ±0.486.
- List only the `bottomArm categories` you need: detached, the game places the balls at the **last** width of the list (📖 `Attachable.onBottomArmBallsI3DLoaded`). With `"2 3"` they sit at Cat. 3 width, far out on the pin, looking like they float. Base-game weights use `"2"`: lug outer face ≈ 0.40–0.41, pin end ≈ 0.485.
- Weights: put the component `centerOfMass` low. All base-game weights use y 0.1 (Tenwinkel, AGCO, Case) to 0.2 m (CLAAS, Fendt) regardless of height; a realistic mid-height centre of mass makes heavy weights jitter or tip over while standing. 📖 (base XMLs) ❓ (fix pending in-game confirmation)
- Shrink `.i3d.shapes` losslessly as a standard build step: merge bit-identical vertices per subset, then compare every triangle with all corner data (position, normal, tangent, UVs, colour, skinning) before/after and only replace the file if identical. Converted vehicles assembled from older parts gain up to ~20 %; meshes generated with shared vertices gain < 1 %. ✅ (own tool)
- Do not model lower-link balls: `bottomArm` loads them (`ballType` 1 plain, 2 with guide cone, `ballFilename`, `ballDefaultVisibility="true"` keeps them visible while detached). 📖 ❓
- The detail library has no concrete; `plasticGraniteGrainSmall` with `calibratedPaintBumpy_normal` is a usable stand-in. ❓
- Selectable coupling: `attacherJointConfigurations` (nested inside `<attacherJoints>`, a configuration without `<attacherJoint>` means no coupling) with an `<attacherJoint>` inside each configuration, plus `objectChange` for visibility and `compoundChildActive`/`compoundChildInactive` for the matching collisions (pattern of the base-game John Deere 6R front weight carrier). 📖 Bake hidden-face removal and AO per variant when alternatives occupy the same space.
- Warning panels: base `$data/shared/warningStripes_diffuse/_normal` is yellow/black; a red/white version can be recoloured by script. Stripes slope down towards the outside, so mirror U on one side. One shape can be referenced by two nodes with different `materialIds`. ❓
- Several sizes of one implement: parametrise the build script by outer dimensions and compute the mass from them (concrete ≈ 2,350 kg/m³, steel 7,850 kg/m³) instead of guessing; keep game-defined attachment geometry (cat. 2 lower-link balls at x ±0.43) fixed and adapt the parts. When a part can be switched off, also run hidden-face removal for the variant without it.
- Size ranges should follow real products rather than uniform scaling: commercial concrete ballast boxes stay about 0.55–0.66 m tall and grow in width (up to ~1.1 m) and depth. Boxes wider than the lower links (cat. 2 ≈ 0.82 m) carry the lower-link pins on lugs in front of the box. Rotate the shop view with `storeData/rotation` (degrees).

## Three-point weights built from scratch (2026-11)
- **Lower links for several categories:** `bottomArm categories="2 3"` – per vehicle.xsd the category sets lower-link width and ball size; several values separated by spaces. Extend the modelled pins beyond the cat. 3 ball position (x ±0.48). 📖 ❓ (in-game check pending)
- **Brand colour as the default of a colour choice:** `designColorConfiguration … isDefault="true" materialTemplateName="CLAAS_GREEN1"` (from `data/shared/brandMaterialTemplates.xml`); with `useDefaultColors="true"` the normal colour list stays available and the shop brand can stay e.g. LIZARD. 📖
- **Prism body with a rear recess without coplanar faces:** sweep the main body without a rear cap, sweep the rear segment with the notched profile without a front cap, and close the recess with its own back-wall polygon. Pass collision hulls, tension-belt box and warning-panel placements to the assembly step as data (JSON) instead of hard-coding them, so one assembler serves several body shapes. ✅ (consistency check)
- **Round a mass-based file name in one place:** printing the mass as an integer first (2094.6 → 2095 → "2100") and rounding the raw value elsewhere ("2090") produced an i3d name that did not match the XML. Print with decimals and use the same `round(m/10)*10` everywhere. ✅
- **Cutting triangles on pressed-panel bodies without visible loss:** most triangles of a corrugated (beaded) side panel come from the cross-section sample points (each one is paid twice – outer and inner surface – over the whole panel length). Drop points that lie almost on a straight line (12 → 7 points, < 0.2 mm deviation) and let smoothed vertex normals (auto-smooth, creases < 40° shaded smooth) provide the rounding; 3 instead of 4 steps for the bead run-out at panel edges; screws with an 8-sided washer and an unchamfered hex head (≈ 38 instead of ≈ 106 triangles). On a tipper body this took the body from ~55k to ~31k drawn triangles with near-identical close-up renders. ❓ (render comparison, in-game check pending)
- **Smoothing on features that fade out (beads running out at a panel edge):** angle-based auto-smooth decides per triangle; where a bead flank flattens towards the edge its kink drops below the crease angle and the shading flips between hard and soft – visible little triangles in game, worse with fewer run-out steps. Compute the vertex normals of a grid-built sheet from the grid itself (gradient) and mark grid rows **and columns** hard along their whole length if they are sharper than the crease angle anywhere (one-sided normals per quad) – with rows only, the steep run-out itself was smoothed and showed up in game as a vertical line at each bead end. ✅ (seen in game, fix checked by render comparison)
- **Measuring old (LS 2011/2013) models instead of guessing from screenshots:** those i3ds are text files with inline geometry (`<IndexedTriangleSet>` → `<v p="x y z" …>` vertices and `<t vi="a b c"/>` triangles). Parse them, apply the Scene transforms (translation/rotation/scale of the shape and its parents, rotations in degrees XYZ) to get world coordinates, split the mesh into connected parts and read size, position and direction of each part directly. Useful as a dimension reference for an own rebuild (take only proportions and positions, build own geometry). ✅
- **Several sizes of one implement as one shop item:** keep one component; put each size in its own TransformGroup and select it with `componentConfigurations` (each `componentConfiguration` takes `name`, `price`, a `component` with mass/centerOfMass, `size`, `objectChange` and `dependentConfiguration`). Give each size its own input attacher joint via `inputAttacherJointConfigurations` with `isSelectable="false"`, chosen by `dependentConfiguration name="inputAttacherJoint"`. Switch collisions of the other sizes with `compoundChildActive`; move shared parts (hitch joint nodes and collisions) by translating their parent TG with `translationActive`, so the joint nodes keep their local transform. No "I3D file offers n objects" warning because the i3d has a single root. ❓ (in-game test pending)
- **Option with its own capacity when configurationSets bind fillUnit/fillVolume:** a yes/no option cannot change the capacity (a dependentConfiguration would also hit the other bodies). Add an extra set "… with option" instead (copy of the design entry plus objectChanges for the extra parts, own fillUnit/fillVolume entries). Put the extra parts under the body's root node so they are hidden automatically with other bodies. ❓ (built, game test pending)
- **Slanted collision from an existing box collision:** copy a box collision shape (e.g. a side-wall `colPart`), scale its positions to the new size (axis-aligned box normals stay valid), rotate the node about z, then recompute the cooked convex hull block. ❓
- **Before modelling a part after a reference vehicle, search the reference mesh for that part first** (named shapes, connected components) and measure it, then use photos only to confirm. Parts on a real machine usually reuse the sheet/profile of the neighbouring parts. ✅

## Several sizes of one model in one pack (weights, 16.11.2026)
- One vmask for all sizes: give each size its own rectangle of a shared 2048 texture (rows sized by space demand = 1/texel-density² in a full atlas), then bake AO per size into its rectangle and composite. Six 1024 atlases are 6 Mtexel, one 2048 is 4 Mtexel – density ends up equal to the largest size's previous density. ✅ (checker) / in game ❓
- A shelf packer is limited by the longest chart: a box wall unrolled around all four sides (3.6 m) caps a 1024 atlas at ~286 texel/m regardless of free area. Split long charts (aspect > 3) into pieces. Rotating to the minimal bounding box or smaller gutters did not help for axis-aligned charts.
- Parts that are identical in every size (tow ball, pin hitch) belong once under a per-size translated group; identical materials only once in the i3d.

## Attached details on curved or twisted surfaces (weights, 16.11.2026) 📖
- Flat warning plates on a round barrel or on a face whose one edge moves with height (a twisted, bilinear face) float at their edges. Either bend the plate around the cylinder (tessellate the front into thin vertical strips, normal per vertex from the angle, UV as arc length) or keep the face planar by moving the shifted vertex *along* that face. Also check the plate position against every hitch configuration (ball, jaw, flange) of the smallest size.
- Inward polygon offset of a profile with a chamfer shorter than the offset distance flips that chamfer and cuts a notch into the corner. Make short chamfers sharp before offsetting, then reintroduce a tiny chamfer to keep the vertex count for lofting.
- Diagonal braces (A-frame struts) look right only when they run up to the lugs/cheeks and are cut parallel to the face they meet (build them as a plate with a slanted outline, 1 mm into the neighbour, fillet weld), not cut square a few centimetres short.
- In the game, a design colour 2 (`designColor2Configurations` with `materialSlotName` of a second paintable slot, default e.g. `SHARED_GREY`) is a cheap way to give holders a separate, selectable colour. ✅ (used for the barrel band since 1.6)
- **Trailer hoses end at the hitch instead of the socket plate:** `connectionHoses/target@attacherJointIndices` counts the attacherJoints of the active attacherJointConfiguration (1-based). When a tractor-unit template is rebuilt into a rigid truck, index 1 may still point to the fifth-wheel sockets behind the cab while the rear plate only serves index 2. List the plate targets for every rear coupling (e.g. `1 2`). ❓
- **Plug missing when connected, hose present:** the game clones the plug (connectionHoses.xml adapter `node` connected / `detachedNode` parked) and links it under the towing vehicle's **target node**. If that node sits below a part hidden in the current configuration (e.g. a body hidden for the semi or 6x6 chassis), the plug is invisible while the hose still reaches the position. Put targets on a part that is visible in every configuration. Debug tip: append to `ConnectionHoses.connectHose` and log `getEffectiveVisibility` of `target.node` / `target.adapter.node`. ✅ (cause confirmed by log, fix confirmed in game)
- **Hoses ending at a sprung axle:** if an axle is made to move with the suspension, skinned hoses that end at the axle need the axle node as an extra bone (append to skinBindNodeIds; bind pose = rest pose). Weight per hose piece by height: 1 at the lower connector, smooth (3t²−2t³) to 0 at the frame, so it bends like a hanging hose. Check by moving the bone in a skinning preview before shipping. ❓

## Rebuilding bodies in base-game quality without Blender (2026-11) 📖
- **Coplanar butt joints and hidden-face removal:** when two boards/profiles with different edge profiles (chamfer vs. round) touch exactly face to face, a visibility-based hidden-face pass removes both contact faces and the mismatched edge profiles leave pin-holes along the seam. Let one part overlap the other by ~1 mm; both contact faces are then inside and the seam stays closed. ✅ (seen in renders)
- **Wood grain direction:** the base-game `wood2` detail texture runs its grain along u. Give wooden parts their own UV0 along the board axis (split parts by grain axis, use a second axis on end grain) and put the vmask atlas in UV1 with `customShaderVariation="vmaskUV2"`. Measure the old UV scale (UV area / world area) to keep the grain size. ❓ (not yet checked in game)
- **Offsetting an open profile path to sheet thickness:** check which side the offset goes to – the wrong side turns a 50x25 channel into 58x29 and bolts placed on the nominal face end up buried. Verify outer dimensions after every build. ✅
- **Replacing a per-configuration Boolean union:** build parts overlapping by ~1 mm, run the hidden-face test once per configuration combination, merge identical triangles from all parts (union of their visibility sets) and split every set into the existing sub-shapes whose visibility is a rectangle (option A set × option B set). Node structure and objectChanges stay untouched; fill sub-shapes that end up empty with one tiny triangle inside a solid instead of rewiring the XML. ✅ (renders of all 6 combinations)
- **Fill volume needs a flat top face:** if the highest point of a `fillVolume` shape is only an edge (sloped top, e.g. a volume that follows an inward-leaning overload guard), the game logs `Error: Fill volume input mesh has no faces in the top plane of its bounding box.` and `could not create actual fillVolume … Simplifying the mesh could help`, and no fill plane appears. Cut the peak off horizontally so at least one face lies in the plane y = max. Check every new volume: closed, convex, faces at the top. ✅ (log message)
- **Fill volume higher than one of the walls:** the fill plane follows the volume shape, so wherever the volume rises above a wall (e.g. an overload guard on one side only, end walls at the normal height) the load visibly stands above that wall. Tilt the volume's faces inward above the lowest wall height (intersection with sloped planes keeps it convex). ✅ (seen in game)
- **Fill plane folds under steep volume faces:** if part of a fill volume's top rises more steeply than `maxAllowedHeapAngle` (e.g. the volume follows an inward-leaning overload guard), the fill plane shows a long fold or tear there; kinks in the top become hard edges. Keep the volume top flat at the height of the lowest wall and let the game shape the heap. ✅ (seen in game)
  - To still show a higher load: build the top as a dome that rises from each wall at no more than ~30° in small steps (kinks of 5° or less) with a short flat top, and never extend the volume into the space under an overhanging wall.
  - Tears/hard edges in the fill plane on a kinked volume top: the plane is tessellated with up to `maxSubDivEdgeLength` (default 0.9 m) and may deviate `maxSurfaceDistanceError` (default 0.05 m) from the volume. Try `maxSurfaceDistanceError="0.01" maxSubDivEdgeLength="0.3" syncMaxSubDivEdgeLength="0.45" retessellateTop="true"` on the `<volume>` entry. ❓ (in test)
  - Follow-up: with `retessellateTop="true"` slits remained at the seams between the flat top and sloped volume faces. No base-game vehicle sets `retessellateTop`; next attempt keeps it off (default), keeps `maxSubDivEdgeLength="0.3"` and sets `maxAllowedHeapAngle` at least as steep as the steepest sloped volume face (default 35; the base-game sugar beet wagon has a 38° face). ❓ (in test)
  - Second follow-up: the slits stayed with default settings and also on a constant-section prism with a 14° roof slope. Every tear sat on a volume face between 0° and 35°. The base-game sugar beet wagon roof has only a flat top and 37.6° slopes. Current rule: volume faces are either horizontal (one top plane) or clearly steeper than 35° (e.g. 40°). ❓ (in test)
  - ✅ Confirmed in game: with only horizontal and 40° volume faces plus base-game volume settings (`maxDelta="0.15"`, `maxAllowedHeapAngle` 15–20, no custom tessellation values, no `retessellateTop`) the tears are gone. Also: keep a few cm between the volume and every wall; a volume flush with the wall lets the grain relief poke through once the heap rises above wall height. When the trailer is filled at one spot the heap grows above the volume top with the slope given by `maxAllowedHeapAngle`.
  - GIANTS Editor 10 can run `createFillPlaneShape` from an app-data script (`-- AlwaysLoaded: yes`, start work in `onStart` via `addDrawListener`) to test fill volumes without the game.
  - Finer tessellation smooths the plane ✅ (seen in game). A remaining open gap appeared where the flat top meets a steep sloped volume face (~65°); end the volume with a vertical face there instead (hidden under an overhanging wall). ❓ (in test)
  - Tears appeared exactly at edges between the flat top and volume faces of 35° or steeper (the script passes a fixed `maxPhysicalSurfaceAngle` of 35°). Rule: every volume face is either clearly below 35° (≤ 30°) or vertical; print all face angles after building. ❓ (in test)

- 📖 Colour choice on custom placeables: `<colorConfigurations price="0"><material slotName="…"/><colorConfiguration name="…"
  color="r g b 1" uiColor="…" isDefault="true"/>…` (base game `rudolfHormann/cargoHangarBig`). The slot name must be stored on the paint
  shapes in the .shapes file; the colour acts as the vehicleShader `colorScale`. Variants with/without an add-on can share one .shapes
  file with two i3d files (one simply omits the nodes). Untested in game.

## FS17 vehicles to FS25

- FS17 `.i3d.shapes` are version 5 (same as FS19), i3d version 1.6, so the FS19 geometry path works unchanged.
- FS17 has no colorMask/detail array: the colour is painted into `<name>_diffuse`, plus `_normal` and `_specular`.
- The FS17 glossMap is not an FS25 vmask. FS17 `vehicleShader.xml`: R = roughness/gloss, G = ambient occlusion, B = dirt mask (`texDirt = 1 - B`, higher gets dirty earlier), A = colour mask. FS25 vmask: R = paint wear, G = AO, B = dirt. Build the vmask as (R 0, G, B) from the FS17 `_specular`; copying R makes wear appear wherever FS17 was glossy. (Not yet confirmed in game.)
- FS25 colour formula (`vehicleShader.xml`): `baseMap * detailDiffuse * colorScale`. Use the FS17 diffuse as baseMap with a white detail diffuse (`metallic/clear_diffuse`), `flat_normal` and the gloss of `calibratedPaint_specular` (with its clear-coat values).
- Windows like base-game FS25 tractors: `$data/shared/window_diffuse` + `window_vmask`, detail clear/flat/`grainSmall_specular`, alpha blending, `alphaBlendingClipThreshold 0`.
- FS17 `emissiveLightsShader` (coronas, light surfaces), `numberShader` (speedometer) and planar mirrors do not exist in FS25: hide those shapes and add lights via `realLights`/`sharedLight` in the vehicle XML.
- The FS17 vehicle XML (descVersion 32) uses the old flat format (`<motorSound file="...wav">`, `index="0>5"`): rewrite it in the FS25 format instead of converting it.
- FS17 WAV sounds: convert to OGG Vorbis (`pip install soundfile`; libsndfile writes OGG, no ffmpeg needed) and reference them with a `.wav` extension like the base game does (XML `forkliftElectric_start.wav`, file on disk `.ogg`). FS17 `pitchOffset`/`pitchMax` map to `<pitch outdoor="pitchOffset">` plus `MOTOR_RPM_REAL` modifiers (min rpm → 1.0, max rpm → pitchMax/pitchOffset). Not yet confirmed in game.
- FS17 suspension arms (`wheel*Rot` → `wheel_vis` with `wheelHeights`/`wheelRotations`) have no FS25 equivalent: put the FS25 wheels on the FS17 physics nodes (`physicalWheels`, located at the wheel centre) so the tyres steer and spring visibly.
- GIANTS FS22 ModHub packs use paths relative to the mod root without `vehicles/` (`holmer/terraVariant585/...`), some with backslashes: keep the original folder layout and replace the backslashes.
- Module support legs (`attachable.support` animation): only separate shapes can be hidden via animation `visibility`. If legs are merged into the main skinned mesh they stay visible when the module is mounted. Split the leg parts into their own shape (whole connected components inside a box, never single triangles, otherwise brackets and cross members get cut) and add `visibility` parts mirroring the existing leg shape.
- FS17 lamp surfaces (`selfIllum_*_decal` under `lights/<group>/coronas`, FS17 `STATIC_LIGHT` material with vertex colours): make them visible, give them a vehicleShader material with variation `staticLight_vertex` and register them in `defaultLights`/`turnLights`/`brakeLights`/`reverseLights` (`node=`). Without that only the light cones work. Corona sprites stay hidden.
- FS17 paint baked into the diffuse (specular alpha often fully white, i.e. no colour mask): detect the paint colour per triangle from the diffuse (sample corners + centre; V is flipped when reading the DDS top-down), move those triangles to their own material whose base map is a desaturated copy of the diffuse, then drive the colour with `baseColorConfigurations`/`designColorConfigurations`.
- Removing a part leaves its baked ambient-occlusion imprint in the vmask green channel on the neighbouring surface. Find the UV island of that surface (row = 1 − v), raise it to the surrounding level and re-encode only the touched BC1 blocks of each mip level, so the rest of the texture stays bit-identical.
- FS22 ports: own OGG samples (turn signal, horn, reverse beeper) must be copied too, otherwise the log shows `Can't load sample`. Upper-case FS22 sound templates such as `SLURRY_03` are lower-case in FS25 (`slurry03`).
- Colour options for cab roofs that share the body material: move the roof triangles to their own material (world box on triangle centres) and drive it with a `designColorConfigurations` entry. Hub colour: `<hubMaterial useDesignColorIndex="2"/>` plus `designColor2Configurations`.
- Paint painted into alpha/decal textures (e.g. red grid steps): a colour configuration only multiplies red by the chosen colour. If the material already has `colorScale`, point it to a desaturated copy of the texture; if the parts share a decal material with other decals, move the red triangles (world box) to their own material first.
- FS17 carriers with FS22 bodies: an FS17 custom joint type matches no FS22 body. Add a joint node with `jointType="implement"` at the height of the FS22 carrier's module joint and place it with the same clearance to the cab rear wall.
- Colour configurations that use brand templates: add `materialTemplateUseColorOnly="true"` to every `<material materialSlotName>` (the base game does this in 161 places). Without it the whole template (detail maps, smoothness, clear coat) is applied to the material. That is the suspected cause of smeared textures with dark lines on converted bodies; not yet confirmed in game.
- Carriers without connection-hose targets: add `connectionHoses/target` nodes yourself. Without modelled couplers use `socket="hydraulic01…04|electric"` (socket models listed in `data/shared/connectionHoses/connectionHoses.xml`). `attacherJointIndices` are 1-based.
- FS22 decals that read the body vmask: FS22 decal materials (`customShaderVariation="Decal"`, glossmap = body vmask) ported without a variation read the vmask with the decal UV, which gives random ambient-occlusion patterns ("broken AO", dark lines, smeared logos). FS22 decals already carry the body UV as their second UV set, so set `customShaderVariation="vmaskUV2"`. If a decal has no matching UV2, set UV2 to the body UV at the closest surface point.
- No horsepower in the shop: add `storeData/specs/power` (and `maxSpeed`) as base-game tractors do, in addition to `motorConfiguration#hp`.
- Placing connection-hose targets on converted carriers: cast rays from behind (rearmost triangle per x/y) to get a depth map of the rear face, and put each socket exactly on a solid surface. Otherwise the plug hangs in mid-air.
- Streaks, dark lines and blur on ported LS22 decals can come from the detail map, not the vmask. LS22 decals had no detail maps. When ported with `detailLibrary/metallic/clear_*` they mirror the sky and the surroundings. Switch them to `nonMetallic/metal/metalPainted_*`, as most base-game decals do. Asset-library stickers and screws on a vehicle vmask also need `vmaskUV2` with a UV2 taken from the body surface.
- LS17 models often have hydraulic couplers modelled into the main mesh. Find their face centres from small dark polygons facing backwards, and put the hose targets there without a `socket` attribute. Otherwise base-game sockets float next to them.
- Module carriers: rear implements and mounted bodies can both use the lower rear socket (`electric` with `attacherJointIndices="1 2 3 4"`).
- Moving LS17 bodies onto the LS22 module coupling: LS17 bodies used `jointType terraVariant` at a different point than the LS22 modules (`implement` at `moduleJoint`). Add a new `moduleJoint` node to the body at the old input joint plus the carrier offset (moduleJoint minus terraVariantAttacherJoint, in the carrier frame). The body then sits as it did in LS17 and can be swapped with the LS22 bodies.
- Converting LS17 triggers: `shovelTrigger`/`trailerTrigger` become `exactFillRootNode` (not a trigger, `kinematic compound`, group 0x40000000, mask 0x20000000). A tank's `unloadTrigger` becomes the `fillTrigger` of `fillTriggerVehicle` (trigger, group 0x20000000, mask 0x40000000). Hide the LS17 spreader shader effect and use a `TypedMotionPathEffect` (`MANURE_SPREADER`) on an effect node. Scrolling chains need `customShaderVariation="uvTransform"` and `ScrollingAnimation` with `shaderParameterComponent="2"`.
- Textures shared between LS17 folders (`../holmer/...`): collect all needed .dds in one source folder for the material converter. Store them once in the mod and reference them with relative paths.
- Moving a part from one model to another when it is merged into a big mesh:
  - **Find the part.** Treat triangles that share (rounded) vertex positions as one part. Select the parts that lie completely inside a box, and check the selection with orthographic rear and side views on a grid.
  - **Align it.** Line it up on the functional points (for example hydraulic coupler faces). Then count triangles in the gap behind it to make sure it does not float.
  - **Remove the old part.** Rebuild each subset without it. On skinned shapes, carry `blend_indices` and `blend_weights` along.
  - **Insert the new part.** Add it as new unskinned shapes: clear the skinning and generic flags and keep the stored rest-pose positions. Append them as the last children of a node so that existing index paths stay valid. Copy their materials and file entries, and reference the other model's textures with relative paths.

## Base-game vehicle with colour choices in a mod pack

- Copy only the i3d, .shapes and xml; keep textures as `$data/...` references.
- Base-game materials have empty material slot names. Set slot names for the wanted subsets in the .shapes file, then reference them with `<material materialSlotName=.../>` in a colour configuration.
- Galvanised frame (silverScratched) vs. painted frame: leave `materialTemplateUseColorOnly` off for that configuration so the whole template (detail maps, smoothness) is applied. Use `materialTemplateName="silverScratched"` as the first (default) option; detail-library templates work as option names. Default colours then use `defaultColorMaterialTemplateName` (default `calibratedPaint`).
- Parts that are already paint (hoses) only need a colour swap (`materialTemplateUseColorOnly="true"`).
- Not yet confirmed in game.

## FS17 conversions: paint colours and support legs

- Paint painted into the diffuse (no colour mask): detect paint texels by colour, sample each triangle at its three corners plus its centre (V flipped when reading the DDS), and require 3 of the 4 samples to match.
  - Move the matching triangles to a new material.
  - Give that material a desaturated texture copy. The grey comes from the dominant channel, scaled so the median paint texel becomes about 245. Lines and AO stay.
  - Set the brand `colorScale`, and use the material name as the slot name for `materialTemplateUseColorOnly` colour configurations.
- FS17 body modules hide their parking supports in the `moveSupport` animation with a visibility part on one node. That node is a skinned mesh containing all four legs; the other support nodes are only bones. Keep that visibility part when converting, or the legs stay visible on the carrier.
- Taking parts from a merged mesh: when the source parts are welded into a large frame mesh, select the triangles by centroid inside a box. Check in a side section that the box only hits the wanted part and that the target model has supporting geometry at the cut edge.

## Body modules on implement carriers (lessons from an in-game test)

- A spreader body module never touches the ground. Give its work area `requiresGroundContact="false"` and `<onlyActiveWhenLowered value="false"/>`, otherwise it runs but spreads nothing.
- FS17 `turnedOnRotationNodes` belong in `turnOnVehicle.animationNodes`, which run when the machine is turned on. Under `sprayer.animationNodes` they only run while it is actually spreading.
- Keep the body collision narrow, like the GIANTS carrier modules (a central column of about ±0.75 m). Only carrier–body collision is disabled through `enableCollision="false"` on the joint. Implements on the carrier's rear hitch, such as folded trailing-hose arms, still collide with the body. They also push a parked body away when the carrier reverses under it.
- After moving collision vertices, re-cook the stored convex hull in the shape attachment.
- When a transform group and its mesh share a name (for example `fillVolume`), the mapping must point to the mesh. Otherwise no fill plane is shown.
- A fill volume mesh must carry the CPU mesh flag (bit 0x01000000 in the shape's high option bits, "CPU Mesh" in the editor). Meshes converted from FS17/FS19 often lack it. Without it the log shows "Volume mesh '…' needs to be flagged as CPU mesh", no fill plane appears, and `FillVolume.lua` throws errors in onUpdate.
- To change the track width per tyre option, put `<objectChange node="<repr node>" translationActive="x y z"/>` in each wheelConfiguration (base-game pattern: Brantner Z 18051). The hub moves with it. Add the change to every configuration that uses `baseConfig` as well. Before moving the wheels, check the clearance: only the tyre ring (rim radius to tyre radius) must clear the frame. Axle parts inside the rim may reach up to the wheel centre.
- To move skinned support legs without rebuilding the mesh, animate the bones instead. The bind pose is the bone state stored in the i3d. An animation part on a bone, held constant over the whole animation (`startTrans` = `endTrans`), moves every vertex bound to it together with its child nodes, including collisions. Do not edit the bone's i3d translation as well: that moves the bind pose with it, and the mesh stays where it was. For collisions that are animated themselves, offset their own parts by the same amount in the child space.
- Body modules that a carrier drives under work well with these values: supports at least 20 cm outside the carrier's widest tyres, and the parked body about 0.5 m higher than when attached.
- With a `TypedMotionPathEffect` manure spreader, the position of the `linkNode` belongs to its effect texture (`manureEffectArray.dds`). The base-game spreader places the node about 1.5 m below and 0.2 m behind the discs. Other arrays need other offsets, so always copy the texture and the node position together.

## FS19 vehicles from the GIANTS "FS19 Rewritten" packs

- These GIANTS mods run FS19 vehicles in FS25. Their XML is already in FS25 format (descVersion 93) and their shapes are already version 10. The materials, however, are still FS19 colorMask, rendered through a bundled `shaders/vehicleShader.xml`. To bring such a vehicle to native FS25 materials:
  - Convert only the i3d, with the FS19 vehicle tool. Pass the vehicle folder as `$data/vehicles/<brand>/<name>/`, so its own textures stay local and `_specular` maps become `_vmask`.
  - Re-cook the collision hulls.
  - Copy the textures.
  - Keep the XML and only change its `vehicles/…` paths to the mod root.
- Relative shader paths (`../../../shaders/vehicleShader.xml`) on decal materials must point to `$data/shaders/vehicleShader.xml`.
- FS19 `uvRotate_colorMask` (rotating discs driven by `speedRotatingPart shaderNode`) becomes FS25 `uvTransform` with the same `uvCenterSize`. FS25 rotates through `offsetUV.z`. If the texture has alpha, set `alphaBlending="true"`.
- Effect meshes referenced by `effectNode … materialType="sprayer"` look like huge grey planes in an offline render. The game assigns their material at runtime.
- To run a hose from a trailer to a body mounted on the same carrier vehicle, give the carrier a `<toolConnectorHose>`:
  - its `startTarget attacherJointIndices` lists the rear joints, the trailerLow joint included;
  - its `endTarget` names the body joint;
  - both use the same `type`, for example TOOL_CONNECTOR_TOP_RIGHT.

  The body and the trailer each need a `<hose>` of that type. Size the hose length by the largest distance at ±60° steering.
- To retrofit a low trailer hitch without modelling one, use a base-game asset. `$data/shared/assets/trailerLowAttacher.i3d` is an unused hitch block (shape `trailerLowNode`, 52 × 22 × 23 cm, origin at the jaw).
  - Load it with `<dynamicallyLoadedPart node="0" linkNode="…" position="0 0 0" filename="…"/>`. The node carries its own translation in the file, so `position` must reset it.
  - Add a `trailerLow` attacher joint at the same point.
  - Mark the three-point joint and the hitch as interfering, so only one of them can be used at a time.
  - Lift the lower links with an `objectChange` while a trailer is attached.

  Whether the bottom-arm reset (`bottomArm#resetSpeed`) overrides that `objectChange` is still unverified.
- On a carrier with a fixed body, the body's hose `<target>` only needs the hitch joint index added to `attacherJointIndices`.
- A better low hitch than the asset block above follows the GIANTS Terra Variant 585: a drawbar shape (`detachedAttacher`) is a child of the bottom-arm translation node, and the `trailerLow` joint sits inside it.
  - Three `objectChange` entries on that joint set the active pose of the lower arms, the drawbar and the upper link.
  - The three-point joint hides the drawbar while it is in use.

  When moving the drawbar to another carrier, compute its pose from world space instead of copying local values: match the arm-end height and the drawbar orientation. Bottom-arm frames are tilted differently and arm lengths differ between vehicles.
- To show a copy of part of a skinned merge mesh somewhere else:
  1. Run a box-split on a scratch copy.
  2. Take only the new shape, give it a new id, and add it to the real `.shapes` file.
  3. Place it with its own node.

  To show a part only while a hose is connected, put `<objectChange visibilityActive="true" visibilityInactive="false"/>` inside the `<hose>` element.
- When moving a drawbar between carriers, place its origin, the cross-tube axis, exactly in the hook centre of the target lower links. A good way to find that centre is to fit the source hook outline to the target hook in a side slice.
  - The drawbar then sits in the hooks both at rest and when coupled; only its rotation around that axis changes.
  - Also aim the upper-link base at the drawbar's top pin, in both states.
  - Give the upper-link `baseNode` the rest rotation (the `rotationInactive` value) in the i3d as well. After an implement is detached from the three-point hitch, the game resets the upper link to the rotation it read from the i3d at load time, not to another joint's objectChange. The GIANTS TV 585 does this: i3d −35° equals rotationInactive −35°.
  - With a drawbar, the upper link always holds it when no implement is attached, so an upper-link holding chain is not needed.
  - Check whether parts such as the hook balls are skinned to a bone inside the drawbar. If so, extract them as well.
- The z-axis of a hose target node sets the direction in which the hose arrives. A target that points sideways makes the hose loop. For a straight hose, point the target towards the hose source.
- To make a decorative part of an old merged mesh movable, such as a suction arm, split it into connected triangle groups. Treat vertices at the same position as connected.
  - Classify the groups as fixed, rotating or tilting, and check the result in a numbered, colour-coded render.
  - Read the joint positions from the geometry itself: a bolt ring around a pillar marks the swivel axis, and a hole in a bracket marks the tilt pin.
  - Leave the vertices unchanged. Give the new shape node the inverse offset of its joint transform group.
  - Copy the controls from a comparable base-game vehicle: `movingTool` with `AXIS_PIPE`/`AXIS_PIPE2` and `rotationBasedLimits`.


## FS17 suction arm made movable, FS17 paint to the FS25 paint system
- Inspect every connected triangle group around a mechanism before splitting (numbered orthographic views). Everything above the fixed turret
  flange belongs to the rotating part, including the drive (motor, chain, sprocket), otherwise parts float or chains detach.
- Put the tilt pivot on the real pins (often inside a rubber bellows), not on a lug below.
- **Bending a bellows by half the arm angle without Lua:** a movingPart node on the head side placed d (e.g. 5 cm) in front of the pivot aims at a
  reference node on the arm d behind the pivot. The isosceles triangle makes the aim direction turn by exactly θ/2; the node sits d beside the
  pivot, giving a centre offset of 2·d·sin(θ/4) (< 1 cm at 20°). Avoids a second movingTool with speedScale, which drifts at limits.
- Cylinder between two moving bodies: barrel node (child of body A) aims at the rod eye, rod node (child of body B) aims at the barrel pivot,
  `referenceFrame` = the rotating body; list both as `dependentPart` in every movingTool that moves either body. Check lengths at the limits.
- Single-sided FS17 funnels: add a flipped copy (reverse winding, negate normal and tangent w).
- FS17 paint has colour and grain baked into the diffuse, and the vmask green taken from FS17 `_specular` is blotchy → dotted paint in FS25.
  Do it like GIANTS: base map `$data/shared/white_diffuse.png`, detail `calibratedPaint_*`, colour only from colorScale/configurations; smooth
  vmask G/B only under the paint triangles (normalised Gaussian). When pruning `<Files>`, count `customShaderId` as a reference too.

- **Rubber sleeve / bellows in an articulated joint via skinning**: A rigid bellows part turned by half the angle with a movingPart separates from both flanges. Use 2-bone skinning instead: `skinBindNodeIds="<head node> <arm node>"`, shape placed under the head node, arm weight along the bellows length 3s²−2s³, flanges ~1 cm rigid. The shapes file needs HAS_SKINNING_INFO without SINGLE_BLEND_WEIGHTS, 4 float weights + 4 index bytes per vertex. Verify offline with v = Σ wᵢ·Bᵢ(now)·Bᵢ(bind)⁻¹·S(bind)·v. (Not yet confirmed in game.)
- **Compare angles with wrap-around**: when searching a rotation by minimising |a−b|, −179.7° vs +180.3° gives 360° and the search picks a wrong value. Use `(a−b+180) % 360 − 180`.
- **Slewing ring on a suction arm**: only the gear ring carrying the head rotates; bearing rings, bolts, chain and hydraulic motor stay fixed (the chain drive turns the gear ring).
- **Moving chain on a slewing ring**: the chain is a decal strip with U along the chain. Give its material `customShaderVariation="uvTransform"` + `offsetUV`, add an animation part `shaderParameter="offsetUV" shaderStartValues="0 0 0 0" shaderEndValues="Δu 0 0 0"` (Δu = angle·radius·U per metre), and reference it as `<animation animName …/>` in the same movingTool as the rotation with equal run time (animSpeed = rotSpeed/rotMax). Make the gear ring round, otherwise a polygonal gear opens gaps to the fixed chain while rotating. (Not yet confirmed in game.)
- **Mirrors in converted vehicles**: mirror decals need `$data/shaders/mirrorShader.xml`, a material with `<Reflectionmap type="planar" refractiveIndex="10" bumpScale="0.1"/>`, entries `vehicle.enterable.mirrors.mirror(?)#node/#prio`, visible shapes, and `useMirror="true"` on the indoor camera.

### Mirrors look grey from outside / transplanting a mirror assembly from a sister vehicle
- Older converted models often contain the old mirror glass a second time inside the body mesh (coplanar with the `mirror_decal`, ±8 mm, same facing). It covers the mirror; remove those triangles (area must match the mirror area).
- If two models share a cab, compare roof heights on a grid to find the offset, then move whole connected parts (selected by bounding-box centre) from one model to the other as new unskinned shapes. Transfer mirror decals as nodes with their original orientation (do not bake them), so the planar reflection keeps the node orientation.
- A lamp glass split off from a light shape needs its own `<defaultLight>` entry.

- **Removed parts leave imprints in every vmask channel**: after deleting brackets/rails from an old model, baked AO (G) shows dark shadows and dirt (B) bright imprints (dark smears in game). Raising G to a local mean leaves a checkerboard on narrow strips and misses parts that stood 5–15 cm off the surface; image inpainting pulls colour from neighbouring foreign UV islands. What works: start from the original vmask, map texels to 3D via UV0 (row = (1−v)·H; UVs may tile beyond 1), mark texels within ~15 cm of removed parts, and fill each with the median of untouched texels of the same connected part, same height (±1.5 cm, height weighted strongly) and same surface normal within 0.5 m. Tank AO varies mostly with height, so beads and the dark bottom survive while vertical imprints vanish.
- **Flicker on bolt decals**: two causes. (a) Decal shapes with `castsShadows="true"` (base game uses `false`). (b) Z-fighting: old decals often sit only 0.2–0.9 mm in front of the surface; raycast each decal piece along its negative normal and lift it to about 1.5 mm. To find real overlaps, project sample points of each triangle onto parallel nearby triangles and run a barycentric inside test — plane equality alone just finds neighbouring triangles of the same face.
- **Finding z-fighting in a model**: test overlap in both directions (sample points of triangle A projected into B and vice versa, 150+ samples) — one-directional tests miss small overlaps of large triangles. Only same-facing normals (dot > 0.97) fight. Fix by lifting the smaller connected part about 2 mm along the face normal, then rescan.
- **Two hoses on one connector knot up**: a `localHose` and a trailer hose ending at the same node always form a visible knot; use one hose per connector.
- **Smooth painted surfaces on converted models: drop baked maps instead of patching**: if a tank already uses the modern colour system (white diffuse, `colorScale`, calibratedPaint detail) but still samples an old normal map/vmask with baked AO and dirt, patching the vmask keeps leaving visible seams. Give the tank-only material `$data/shared/default_normal.png` and `$data/shared/default_vmask.png`; beads stay visible through geometry normals.
  - Caveat: `default_vmask` has blue = 0, so the vehicle no longer gets in-game dirt. Better: keep the neutral normal map, but rebuild an own smoothed vmask from the original (per texel: neighbourhood by position + normal, ~300 samples, AO 70th / dirt 30th percentile; then refill wide imprints detected as outliers against height+orientation classes). Keeps the dirt gradient, removes all spots at once.
- **Connection hose target orientation**: the target node's −z points into the arriving hose (the hose start node's +z points into the hose).
- **Local hose meeting a tool hose at one point**: if the local hose's end node points down while the tool hose arrives horizontally, the two form a 90° kink. Orient the local hose end node so its z-axis is opposite to the target node's z (hose node z always points into the hose), so both hoses continue in a straight line.

## FS17 models too dirty: match the vmask to a GIANTS reference

The vmask built from an FS17 `_specular` map has very high dirt (B channel, mean ~110 out of 255) and dirt on top surfaces too. FS22 GIANTS vehicles
of the same type sit at ~30–60, with a clear gradient (top ~0, bottom ~90–110). FS17 also has no scratch mask (R = 0), while FS22 vehicles have fine
scratches on convex edges (R > 20 on ~1 % of texels). The approach that worked:
- Sample every texel of the vmask through the triangles that use it (world position + normal), for the old model and for the reference.
- Remap B with a percentile mapping per orientation class (up/side/down) and relative-height band, blending linearly between bands. The old
  pattern stays, but levels and gradient match the reference.
- Draw R along convex edges (dihedral > 30°, vertices welded by position) in UV0, broken up by noise and stronger low on the vehicle;
  scale the amount to the reference share.
- Carry the change into the island gutters (nearest island texel, ~12 px) so mipmaps do not bleed old values.
Status: not yet confirmed in game.
- Do not use the percentile remap on a surface that is already smooth (e.g. a cleaned-up tank): it stretches tiny variations into visible clouds.
  There, add dirt as a smooth height-based offset (constant along the length, weaker on top faces, capped) on top of the existing values.
- In the test the full FS22 level still looked a bit too dirty on the FS17 models; 0.7 × the remapped value was the next step.

## Boarding ladder that moves when entering/leaving the vehicle

GIANTS' FS22 Holmer Terra Variant 585 raises its ladder on enter: `<enterable><enterAnimation name="enterAnimation"/>` plus an `<animation>`
whose `part` moves the ladder node (+0.2 m, -9° about z), and two swing links as `movingPart` with `scaleZ="true"` pointing at a reference
node on the ladder. The links only follow if the ladder node is also a `movingTool` (no controls) with the links as `dependentPart`.
To add this to another model whose ladder sits in a skinned merge mesh: put the ladder triangles on a new bone (a TransformGroup under a
pivot group at the top guide, appended to `skinBindNodeIds`, blend indices set; vertices stay in model space) and the links on a second bone.
Do not copy the keyframes blindly. The mechanism is a four-bar linkage: the ladder slides in a fixed guide at the top while the link keeps
its length. Solve the slide along the stile direction and the rotation for the new geometry so the link length stays constant, and limit
the travel so the ladder does not move into the body panel behind it.

Lessons from testing this on a converted skinned model: look closely at the guide first. It may be a curved slot in a plate rather than a
straight rail; take the slot centre line (rasterise the gap, fit a circle) and solve the linkage with the bolt on that arc. A swing link
driven as a `movingPart` on a skinned bone twisted around in game. Animating the link's angle directly as `part` keyframes in the same
animation (about ten segments, computed from the linkage) is robust and stays within half a millimetre. Also move everything GIANTS puts on
the ladder bone: the guide bolts and the long grab handle ride with the ladder on the 585.

If another vehicle in the pack (here GIANTS' Terra Variant 585) has a ladder of the same design, the cleanest result is to transplant the
whole assembly: ladder, swing links, guide plates, brackets, bolts and top step, shifted rigidly so the guide bolt lands on the old guide
bolt. Then the donor's animation and its non-skinned `movingPart` link work unchanged. Cut the donor triangles out of its skinned merge
mesh into plain shapes in world position plus offset, remove whole components from the target, copy the donor materials with their files
(relative paths into the donor folder) and add their slot names to the target's colour configuration.

A `movingPart` swing link can visibly flip near the end of its travel: the up vector is the reference frame's y axis, and if the link swings
through that direction (here within 0.5 degrees at 94 % of the animation), setDirection rolls it around. Rotate the movingPart node and its
reference frame so their y axis is the link's hinge axis (always perpendicular to the link) and put the mesh below with a compensating
rotation. When the donor's body behind the ladder is recessed and the target's is flat, map the target wall (largest x per y/z by ray
casting), trim plates at the wall, pull screws forward, shorten tube arms along their axis and straighten slanted rods slice by slice.
Do not flatten donor plates against the new wall: move the bent mounting tab as a whole by the wall difference (screws by the same amount)
and only trim the plate section between tab and wall. Rotate rods rigidly about their pivot until the straight middle section is parallel
to the wall instead of bending them slice by slice, and drop screws that sat on a donor chamfer the target does not have.
If the target also has a chamfer but with a different bend height and angle, map the tab "bend onto bend": measure both wall profiles
(bend point and chamfer direction), translate vertices below the bend, rotate those on the chamfer about the bend (normals too), and
assign each vertex by the angle bisector; screws use the same mapping. When the last user of a material is replaced, remove its slot
from `baseColorConfigurations`, or the slot points at no shape.

Pack-wide cleanup: remove duplicate triangles only when the winding matches (opposite-winding twins are intentional double-sided
faces). Hidden triangles can also be removed from skinned merge meshes if each bone group is tested on its own (parts on the same bone
move and hide together; skip triangles spanning several bones). Alpha-tested materials such as gratings and stickers often lack
alphaBlending and must be excluded from both candidates and occluders, otherwise the surface below them disappears; verify that the
remaining occluder textures have an opaque alpha channel. Lossless texture repacking only works when every map of the material that
shares the UV set is sparsely used.
A movingTool `dependentAnimation` needs `minValue`/`maxValue` (degrees for rotationAxis); without them every load logs "Divide by zero" in
`Cylindered:updateDependentAnimations` and the animation never moves. When pruning unused `<File>` entries, also count `ReferenceNode`
`referenceId`, otherwise shared lights vanish ("Failed to find child … only 0 children given").
Old (FS17/FS19) models sometimes have separate physics wheel nodes further out than their visual wheel nodes; in FS25 the tire is
centered on `physics#repr`, so tires can stick out past the body. Move repr to the visual wheel position and check tire width/2 against
the body edge. For UV-scrolled chains (`uvTransform`, `offsetUV`): the shader adds offsetUV to the UV; derive the travel from the UV units
per radian along the sprocket arc times the rotation, with the sign chosen so the links move with the sprocket.

- 📖 Transplanting skinned parts between models: cut the triangles out with their blend data, move vertices and the copied bone subtrees by the same offset, and rewrite `skinBindNodeIds` to the new nodeIds (compact the indices; bones you do not copy can all point to one static node). The engine derives the bind pose at load time from the initial node transforms. When copying whole shapes, keep the shape attachment (collision hull) or the collision component loses its hull. Also check for old standalone shapes with the same role (e.g. tie rods under the old wheel nodes) and remove them.
- 📖 Clearance cuts for transplanted moving parts: instead of deleting triangles, build a convex prism around the part's axis (cross-section with room for its motion) and split the host mesh's triangles against it (Sutherland-Hodgman, attributes interpolated barycentrically), dropping only the inside pieces. Test hits against planes moved 1 mm inwards, otherwise a second run re-splits boundary slivers. Check the result with real section lines; perspective renders hide holes.
- 📖 Before cutting clearance holes into a host part, check whether the donor vehicle already has that part shaped for the moving parts (e.g. an axle housing with pass-throughs) and transplant it instead; cut sheets reveal see-through gaps into the body. When transplanting, also remove the host's old counterparts (e.g. duplicate cylinders): host triangles within ~3 cm of the new parts find them quickly.
- ✅ (in game) Parking an unused top link: add `<objectChange node="<topArm baseNode>" rotationActive="park 0 0" rotationInactive="rest 0 0"/>` to the three-point attacherJoint (rest = the baseNode's i3d rotation); when an implement uses the top link the engine aims it anyway. A holding chain can be generated from the base-game chain's card links: path from the anchor to a loop around the convex hull of the upper-link asset's cross-section (plus half a card width of clearance), cards placed at the chain pitch and alternately turned 90°.
- ⚠️ An `<objectChange>` inside `<topArm>` switches as soon as anything is attached to the three-point joint (even lower links only), not only when the top link is used – hiding a holding chain that way hides it always (observed in game).
- ✅ (in game) Alpha-card chains: build each card double-sided (back face with reversed winding, negated normal and tangent w); single-sided cards were invisible in game.
- Skinned shapes (e.g. `walterscheidHO_90_600`): vertices weighted to a bone node that has an offset (mountArm at z 0.422) are stored relative to that node in the .shapes file – add the node offset when measuring clearances or hulls.
- ✅ (measured in game with a logging mod) `<topArm zScale="-1">` rotates the asset root node `upperLink` by 180° around Y (local rotation 0 180 0); it does not mirror z. For clearance work use T = base · rot(objectChange) · diag(−1, 1, −1). An objectChange rotation on the top-arm base node is applied as-is.
- When the in-game pose of a node is unclear, measure it: a tiny dev mod that walks the node tree from `vehicle.rootNode` and prints `worldToLocal` positions and axes to the log beats guessing.
- Cross-sections of an asset (for clearances, wrapping a chain): intersect triangle edges with the plane. Taking vertices in a z window misses long cylinders, which only have vertices at their ends.

## Tank height as a configuration via one skin bone (no second model)
Use case: one slurry tanker sold in three heights (e.g. 15.5 / 17 / 18.5 m³, same tank length). Status: built, in-game test pending.
- Find a horizontal band where the tank wall is straight and vertical (here y 1.98–2.39). List all connected mesh parts whose bounding box
  crosses the band; everything except the tank skin (and long hoses) must be handled explicitly.
- Add a new TransformGroup as the last child of the skinned mesh node (index paths stay valid) and append its nodeId to `skinBindNodeIds`.
- Switch the shape from single blend weights (option bit 0x100) to 4 weights per vertex. Weight w = 1 above the band, w = (y − y0)/(y1 − y0)
  inside it, 0 below. Moving the bone by Δ then compresses/stretches the band linearly to (y1 − y0 + Δ) while everything above moves rigidly.
- Round attachments inside the band (gauges) get a constant w (their centre) so they are not squashed; parts with their own bone are moved via
  their parent node. Non-skinned decals above the band go into a separate shape under the new bone.
- Collision: shrink the main body to the lowest height and add one extra box per taller variant, switched with `compoundChildActive`
  (cook the convex hulls). Nodes on top (hose start, sensor link) are moved per option with `objectChange translationActive` – set every
  value in every option and omit `...Inactive` values to avoid order-dependent overrides.
- Use a fixed `saveId` for the original size so vehicles in existing savegames keep their capacity.

## Hydraulic motor instead of a PTO shaft without Lua (console-safe)
Use case: a PTO-driven pump that should show a hydraulic motor when the tanker is towed by a vehicle without PTO. Status: built, in-game
test pending.
- No base-game key switches parts depending on whether the PTO input is connected (`powerTakeOffs.input` only knows `ptoName` types).
- Use a hose that only the intended towing vehicle has a target for (e.g. a self-propelled carrier's suction connector). Its
  `<hose><objectChange>` toggles: connected → motor visible, PTO `inputNode` and `detachNode` invisible (the shaft is linked below them);
  disconnected → the reverse. Works only with vehicles that provide that hose target.

## Parked hoses like the base game
`<hose node="X" adapterNode="X_connector" ...><objectChange node="X_detached" visibilityActive="false" visibilityInactive="true"/></hose>`.
In the i3d: TransformGroup `X` (hose start, +z towards the towing vehicle) → Shape `X_detached` (hose looping into a parking socket,
origin = X) → TransformGroup `X_connector` at the coupler tip.

## New parts using the vehicle's existing vmask
To give new geometry exactly the frame/pump material, map all its UVs to one calm texel: collect the triangles of that material, sample
vmask and normal map at their UV centres, pick a point with the most common vmask value, a flat normal and a uniform 11×11 neighbourhood.
Extra colours (dust caps) get their own material with `default_normal`/`default_vmask` and `colorScale` (UV independent).


## Reusing a base-game part: rebuild or cut out?
- Many base-game trailers have small parts (hose holders, brackets) baked into the big **skinned** main mesh with their own material set.
  Cutting such a part out means the game loads the donor's whole texture set (diffuse/normal/vmask) just for a few hundred triangles.
  Rebuilding it from measured dimensions costs the same triangle count and reuses the vehicle's already loaded textures (one calm vmask
  UV point per material), so it is the better choice for performance and memory. Cutting out only pays off for a separate, non-skinned
  shape whose materials the vehicle loads anyway.
- Build it like real steelwork: no profiles stuck into each other. Cut the post at the boom angle and add a head plate, let the boom sit
  on it with fillet welds, weld base and head plates all round, add gussets, cap open profile ends, lap plates onto profiles and weld
  them, use a strap with a bolt lug around a square tube instead of a round ring, and pass hoses through a rubber grommet.
- Parked coupler hanging from below in a tilted comb: `adapterNode rotation="-90 0 40"`. i3d order is Rz·Ry·Rx, so x −90° first turns
  +z upward, then z tilts it by the comb angle.

## Adding air brake connections to a tractor
- Modelled air coupling heads do nothing without targets: add an empty TransformGroup at the back face of each head (rotation 0, z
  forward like the hydraulic targets) and `<target type="airDoubleRed|airDoubleYellow" node=…>` without `socket=`.
- No heads modelled: use the base-game sockets (`socket="air_red"` / `"air_yellow"`; the node sits on the mounting face, the socket
  sticks out about 11 cm along −z). To show them only when needed, put the targets in a group with `visibility="false"` and give each
  target `<objectChange node="group" visibilityActive="true" visibilityInactive="false"/>`. Target object changes switch on plug-in.

### Turning part of a shared skinned mesh into a swinging arm
- Not working (game test): new bones inside a large shared skinned mesh for a part that should move and be switchable. The arm did not
  move and hiding a parent group of the bones did not hide it. Working pattern (base-game style tank arm): cut the triangles out into
  their **own skinned shape**; the first bone is the shape itself, the bone TransformGroups are its children, vertices stay in shape
  space. Hide it with an object change on the shape. Make the bounding sphere cover the whole swing (centre = pivot).
- A bellows that bends along: own shape, bones fixed / half angle / arm, weights blended linearly by height.
- Cylinder in a vertical swing plane: give the cylinder node and its reference point rotation `(rx, 90, 0)` with rx = atan2(−dy, dx) of
  the eye-to-eye direction; local z is then the direction, local x = −world z (pin axis). Put the reference point under the arm with the
  same rotation and use it as `referenceFrame`, so the up vector turns along and never lines up with the cylinder. A generic matrix to
  Euler conversion hits gimbal lock here (gave `0 -90 0`: cylinder sideways, rod fully extended in game). Check the length over the
  whole swing first (barrel + rod − overlap ≥ extended length).
- Yes/no option: `designConfigurations isYesNoOption="true"`, "No" shows a blind flange; existing savegames get the first option. Mouse
  control: `movingTool` with `<controls axis="AXIS_CRANE_ARM" mouseSpeedFactor="0.4"/>`, `<animation animName=…/>` and a
  `dependentPart` on the cylinder.

### "Without option" like the reference, retrofitted work lights, hose targets per attacher joint
- Without a swing arm, hide everything that only serves the arm (bellows bracket, lugs, cylinder mount, spacer pipe) by moving it into a
  rigid shape under the arm shape. Keep the connection chain (bend, valve, coupling) twice: on the arm, and shifted inwards as its own
  shape for "No". Select parts by box and connected components, print the list and check the count. Drop the materialId of any subset
  that becomes empty in the merged mesh.
- Compare reference and own model with and without the option from the same camera positions; measure swing depth by rotating the arm
  bone vertices instead of guessing.
- Work lights (base-game pattern): `sharedLight` with `hellaWorkingLight06.xml` and `lightTypes="1"` on a link node (foot at origin,
  facing local +z), plus a `Light type="spot"` (range 25, coneAngle 90) in `realLights/high` with `lightTypes="1"`. Spot lights shine
  along −z of their node: rotation (rx, ry, 0) with (sin ry·cos rx, −sin rx, cos ry·cos rx) = −light direction. Switch the whole group
  with an object change; a hidden parent also hides the loaded shared light model and the spot.
- Tank profile for brackets and cables: draw the triangle cross-section with a plane and get surface points by ray casts from outside.
  Use all visible shapes (the tank top can be a separate shape) and do not filter triangles by centroid (long strips get dropped and
  rays fall through). Nudge rays that hit an edge exactly.
- Route a new cable into an existing protective sleeve at a gap: come in from above and bend into the open end.
- Parts copied from a sister model do not meet the old lines: cut the line out and redraw it as a Bézier from its old start (same
  direction) into the stub (tangent = stub axis), keeping the old material and UV.
- Enter hose targets (`attacherJointIndices`) for every attacher joint a tool can hang on; otherwise only the listed connections attach.

### Parts on tanks with size configurations, swing-arm clearance, open pipe ends
- Tank sizes done with a skin bone (`objectChange node="tankTop" translationActive="0 -0.28 0"`): anything mounted on the tank must
  follow. Put rigid top parts under the bone. Parts that run over the stretched side wall (cables) become their own skinned shape with
  `skinBindNodeIds="<self> <tankTop>"`, weighted per vertex by height, interpolated from the tank wall vertex weights. They then follow
  the wall in every size. Check by moving the bone in a preview and applying the weights.
- Swing arm with a cylinder next to a bellows: compute the distance between the cylinder axis and the deformed bellows vertices over the
  angle, using the radius per section (eye, barrel, gland, rod). If they collide, also translate the bellows middle bone outwards and
  down in the animation (`startTrans`/`endTrans` on the same node), as the reference does. This keeps the reach and adds clearance.
- "Without option": find open pipe ends (boundary edges per part, split into loops, centre and normal by SVD). Where another part closes
  them in the "Yes" state, a welded cap looks wrong. Rebuild it like a real machine instead: drop the branch piece, rotate the connector
  assembly (valve, bend, coupling) rigidly about its axis and bolt its own flange straight onto the pump flange (flange centre to flange
  centre, axis taken from the centres of the two valve flanges). Cut parts that sat inside the dropped piece by their projection onto
  the axis. Also check decal shapes: bolt heads on a flange that disappears go into their own shape under the "Yes" node, or they float.
- **Switching a material by configuration** (e.g. painted vs. tread-plate fenders): vehicle configurations only swap materials for
  colour configurations (`materialTemplateName`). Instead split the part out of the merged mesh into two shapes with the same geometry
  and different materialIds and toggle them with `objectChange` (both options can cost 0). Only split triangles bound to the root bone
  (check skin weights). Pick the outer side by normal pointing away from the nearest wheel centre (plus the vertical outer skirt) for
  tread plate, underside/inner faces silver. The material is a copy of an existing metal material with `steelTreadPlate_*` detail maps
  (world-space, no UV work). ❓ (in-game check pending)
- **Round fenders as new geometry**: a thin sheet whose arcs are concentric with the wheels (radius = old top edge − wheel centre, so the
  height stays), flat between them, ends down to the old lower edge. Offset the path by the sheet thickness into a closed profile and
  sweep it across the old width; split the outer side (normal away from the wheel) for tread plate. Parts mounted on the old fender
  move along: end stays only along the length until they touch the arc (bisection on the minimum distance to the wheel centre), flat
  signs without rotation to where the arc has the same normal. Put these parts into both variants as separate shapes.
- **Flanged fenders with centre stays**: a common real-world fender section is a thin top sheet with both long edges bent ~5 cm towards
  the wheel (bend radius ~2 cm), held between the axles by two round tubes per side rising in a V from the chassis rail and bending
  under the sheet to the outer edge (clamps under the sheet, black end cap). Build the section as a closed loop in (x, depth) with
  filleted corners (outer line + inner line offset by the sheet thickness), place every path point's ring along that point's wheel
  normal (point = arc point + depth · normal), connect the rings and close the ends by ear-clipping the section. Mirror the other side
  with x · −1 and reversed triangle order. Render with back-face culling to check the winding against existing generated parts. ❓
- **Relocated part chains: slide, do not cut**: when a pipe that ran through a housing is cut at a flange face, the housing behind it
  is hollow and its unmodelled inner walls make it see-through from the side. Instead move every pipe vertex beyond the face along
  the pipe axis onto the face so the pipe ends flush. List open edges per part and check culled renders after every relocation.

### Hand-built tubes/boxes: check winding or small parts "wander"
- Symptom: small parts (clamps, tube bends) seem to jump with the camera angle, and you can look into tubes. Cause: inverted triangle winding. With back-face culling the far inner wall shows instead of the near outer face.
- Offline check: per connected component, the signed volume `Σ a·(b×c)/6` (relative to the centroid) must be positive for the generator's winding. Mirrored copies (x·−1) need exactly one `T[:, ::-1]`.

### Frame-mounted stay tubes
- A round flange (~80 mm, 4 bolt heads) flat on the side member, with the tube leaving horizontally and then bending up, looks far better than a square foot plate with the tube entering at an angle.

### Bellows skinning on a swinging arm
- Use three bones: fixed, a mid joint and the arm. The mid joint rotates slightly more than half the arm angle (≈56.5° at 105°) and translates a few cm. Use smooth, overlapping weights across all three bones instead of a hard 50 % split.

### Bellows mid joint on a curved path
- A linear translation of the bellows mid joint is only right at the end pose. Halfway through, the middle sags.
- Fit the joint offset per angle so that the skinned centre line follows a Hermite curve from the fixed ring to the arm ring. Use least squares over the ring height. Write it as several consecutive animation parts (startTime/endTime segments) on the same node.
- Use Bernstein weights (1−t)², 2t(1−t), t² over the bellows height for fixed/mid/arm. They are smooth, with no creases.

### Hoses between a fixed block and a swinging cylinder
- Make a separate skinned shape with `skinBindNodeIds="<fixed> <cylinderTG>"`, in rest-pose coordinates. Use weight 1 along the cylinder and blend it smoothly to 0 towards the block. Start the free section near the cylinder's lower eye, where it moves least.

### Moving parts to a configuration by box: mirror check
- Parts with an exact mirrored twin on the other side (bounding box mirrored in x, < 2 mm) usually belong to the base equipment. Keep them out of the configuration-only set.

### Bellows: several bones rotating about one pivot instead of a translated mid joint
- If the arm pivots at the bellows centre, any constant-curvature arc between the end rings lies below the pivot. The bellows then looks pushed down, and with 3 Bernstein-weighted bones it can open up enough to see inside.
- Better: use 5 bones (fixed, 1/4, 1/2, 3/4, arm), all transform groups at the pivot and rotation only.
  - The share follows smoothstep((t−0.12)/0.76) over the bellows height.
  - Each vertex blends only two neighbouring bones (≤ 27° apart), so linear blend skinning does not shrink it.
  - The centreline passes through the pivot (a knee).
- Compute the clearance to nearby cylinders over the whole swing. If it is too small at the end, let the mid joints move sideways by (a/max)² across the cylinder axis. Keep that move small, or the compressed inner folds poke out. Never move the arm bone.
- For hoses between a fixed block and a rotating cylinder, add joints at the cylinder eye that turn by 1/3 and 2/3 of the cylinder rotation. Animate them in 8 segments, because the cylinder angle is not linear in the arm angle.

### Bolted pipe clamp on a sheet
- Build the U-strap as a rectangle-profile path sweep: two feet, plus a half circle of radius r + t/2.
- On each foot, put a bolt head on the far side of the sheet and a nut on the foot.
- When pushing a stay against a curved fender, measure only the part of the stay under the sheet, not its frame end.

### Per-configuration numbers in a decal sheet
- Rebuild missing numbers from the glyphs already in the sheet.
  - Draw any missing digit in the matching system font; identify the font first by IoU.
  - Place the result in a free area of the sheet, found with alpha and an integral image.
  - Re-encode only the affected 4×4 blocks per mip (BC3/BC1), and copy the vmask too.
- Split the number triangles into their own shape, then add one copy per configuration with remapped UV0. Toggle them with objectChange and add their i3dMappings.
- A decal that sits across a skinned seam floats when it is moved rigidly per configuration. Instead, project a subdivided grid per configuration onto the surface as that configuration deforms it, with a 1.5 mm offset.

### Move the original mounts with the parts they hold
- When you move a stay or rod, move its original frame mount by the same offset. Find the mount by the stay's frame end: same side, same z, same triangle count.
- For extra identical mounts, extract the original part with its real UVs, normals and material as its own shape. Then instance it with several Shape nodes that share the shapeId and differ only in `translation`. A re-modelled copy with generic UVs is obvious in game.

### Moved parts leave baked AO and decals behind
- Moving an original part leaves its ambient occlusion in the carrier's vmask: a dark disc in G and a bright one in B. To find it, take the carrier triangle's UV at the part centre (barycentric).
- Repairing it:
  - Take the base tone per row from a linear blend of the border columns.
  - Add detail as a high-pass from a patch a whole number of bolt pitches away; pick the side with the lower high-pass energy.
  - Re-encode only the affected BC1 blocks.
- Decals with a decalLayer draw over geometry in front of them, even a few cm away. Move covered bolt decals into a configuration-dependent shape, and fill the freed spot with a copy of the neighbouring bolt.
- Only add a filler bolt if it clears the moved part by more than its own radius plus a margin. Where no bolt is added, fill the vmask with base tone and clamped grain only, because a ring with no decal looks like a ghost bolt. Where a bolt is added, align the source so that an existing AO ring lands exactly under it.
- A moved part leaves traces in three places:
  - the vmask of the face it sat on;
  - the vmask of the adjacent face, which is a separate UV island (find it via that triangle's UV);
  - bolt holes in the normal map.
- Detect the holes from the R/G deviation from the median along the hole band. Fill them vertically when holes are close together; horizontal fills smear. A filler bolt next to the moved part must stay outside its outline, because decals draw over it.
- Copies of a shape with remapped UVs need their own UV objects. If they share them, the next copy remaps the already-moved coordinates again.
- Keep new texture areas away from the texture border to avoid bleeding.
- A sticker bent over a curved surface looks wrong. Keep it flat, touching the highest point, and search nearby heights for the flattest spot.
- Before moving decals on a deformable body, render a simple orthographic front view per configuration (paint, other materials, decal outlines) to see what blocks the new position.
- Let the build script place stickers per configuration:
  - Shift the sticker until the bulge under it is ≤ 3 mm and nothing is in the way.
  - Count geometry in front of the surface as in the way, except moving parts.
  - Count decals on the same side too. Filter them by z, or the back-side decals block every position.
- Free texture space for new decal content means two things: alpha is zero, and no shape using that material maps UVs there. Decal quads are often larger than their visible text, so new content placed in their transparent part shows up beside the sticker.
- If the atlas is full, build numbers from per-digit quads whose UVs point at existing digits. Add only the missing glyphs.
- A decal reaching a few mm under nearby geometry is drawn on top of it and looks like it floats.

## FS17 overloading bunker to FS25 augerWagon; tire configurations
- FS17 `<pipe numStates="2">` with state rotations plus `foldingParts` maps to an FS25 `pipe` with `<states num="2" unloading="2"/>`
  and a single animation (time 0 = folded, end = the i3d pose); reverse the FS17 animation times when FS17 started folded
  (`startMoveDirection="1"`). FS17 allowed two movingTools per node (with and without controls); FS25 allows one, so merge controls
  and all dependentParts, use `freezingPipeStates="0 1"` and limits that contain the animation poses. Nodes moved only by the
  animation become movingTools without `controls` so their cylinders follow. `overloading trailerTrigger` becomes
  `unloadingTriggers` (trigger filter 0x20000000/0x40000000), `raycastNodeIndex` becomes `dischargeNode.raycast#node`.
  FS17 scroller `shaderParameterComponent` is 0-based (1 = v); FS25 uses 2 for the same channel.
- `<wheel dimensions="520_50R17">` with `wheelConfigurations tireCategories="TRAILER"` picks every tire of that size from
  `data/shared/wheels/wheels.xml` (several tires = brand choice in the shop). More sizes = more `wheelConfiguration`s with their own
  `saveId`. `<hubs>` are shared by all configurations, so only offer tires with the same rim size. `hubMaterial useBaseColor="true"`
  makes hubs follow the base color.

## Replacing painted-on bolts with base-game bolt decals
FS15/17 models paint bolts and rivets into the diffuse and normal map only (4–6 px), which looks pixelated in FS25. GIANTS' own
FS22/25 vehicles (e.g. Holmer Terra Variant 435/585) use a very cheap method:
- One **flat quad (2 triangles) per bolt**, slightly above the surface, all in one shape (`bolts_decal`) with `decalLayer="1"` and
  `clipDistance="30"`.
- Material `assetLibraryDecals_silver` (alphaBlending, shader variation `vmaskUV2`): Texture/Normalmap
  `$data/shared/assets/assetLibraryDecals_diffuse/normal` — only the **shape** is in the alpha (round head, hex nut, slot), the
  relief comes from the normal map; detailDiffuse `metallic/silverScratched`; Glossmap = the vehicle's vmask through **UV2**.
- Atlas cells (UV1, v offset by 1.5–2.0 as in the original): round head `0.0149 1.5119 – 0.2393 1.7361`, hex nut
  `0.2775 1.776 – 0.4737 1.9724`. Quads are about 1.5 cm (up to 2 cm) — smaller than the old painted heads (~4 cm).
- Tangent = +u direction, bitangent = n × t (w = 1).
Automating it: detect heads in diffuse (luminance minus a 17 px median) and normal map (normal minus median), keep only spots with
relief in the normal map and a calm surrounding (reject tread plate and dirt). Note that painted materials in FS25 do not use the
diffuse, but the old paint still marks the bolt positions. Map each UV point to every triangle containing it (mirrored UVs give
several bolts) and place the quad 1.5 mm above the surface, sized from texel density. For skinned source shapes, add a sibling
shape with the same translation and `skinBindNodeIds` and take blend indices from the nearest vertex. Paint out the old heads by
fitting a plane per channel to the surrounding ring (a flat average leaves bright dots in AO gradients). Re-encode only the
touched DXT1 blocks of each mip level.

Applying the same bolt-decal pass to other FS17 vehicles: on many of them the base material is itself coloured (for example a
red diffuse outside the paint material), so decide "painted area" by diffuse saturation, not only by material. Painted heads
there can be light grey. Without a colour rule, the normal-map search picks up many edges, corners, slots and gear teeth.
Require the head to be a free-standing dot in the diffuse: strong deviation inside, a calm ring around it, but allow some
unrest because neighbouring heads and hole circles often fall into the ring. Then review a contact sheet (diffuse and normal
crop per candidate, used texture areas only) and drop the rest by hand. Heads right at the texture border are missed by
windowed searches, so find those from a per-pixel UV render. Not every FS17 model has painted bolts, so look at the contact
sheet first. To reuse the decal material in another vehicle, copy the material and its file entries, assign new file ids, and
make the vmask path relative to the new vehicle folder.

Belt stops before the crop effect is gone: `pipe` animation nodes stop with their `turnOffFadeTime`, while a
`MorphPositionEffect` runs out with its `fadeTime`. Set both to the same length (GIANTS' MB 35 uses 2 s on the belts), and
fade out the belt sound the same way.

When the bolt head is its own modelled part (for example a 12-sided cap) with only its texture painted, the painted dot is often
off-centre. Place the decal at the area-weighted centroid of the cap's flat face instead of the UV hit point. To find that face,
flood across neighbouring triangles with the same normal. Give these caps priority over other spots, otherwise a small spot that
lands on the same position blocks the centre. Bolts on bright galvanised parts are filtered out by a "bright plate" rule, so add
them by hand.

Extra tyre sizes for a vehicle: "R17" in a tyre name does not guarantee the rim used in game. Check `outerRim widthAndDiam`
in the tyre XML (for example some 500/50 R17 tyres use a 16.5 × 18 rim). The hubs are scaled for one rim size, so a different
rim, or a smaller `physics radius`, shows the wheel off-centre or too small. Search `data/shared/wheels/wheels.xml` for the
same radius and category first.

## FS17 bunker: log errors seen in the first game test
- "Missing collision group bit 30 (FILLABLE)": the exactFillRootNode needs `collisionFilterGroup="0x40000000"`
  `collisionFilterMask="0x20000000"` and **no** `trigger="true"` (as on GIANTS' Holmer MB 35).
- "No path to fill volume bottom plane from a vertex via downward edges (local minimum)": the fill volume mesh has hollows.
  Replacing it with its convex hull fixes this, because a convex mesh has no local minimum. Mark it as a CPU mesh again
  afterwards. With concave walls, the volume grows a little.
- "Index not found: …" for `<effectNode effectNode="…">`: that attribute needs an i3dMapping like any node reference.
- "has no shader parameter 'offsetUV'": belt materials need `customShaderVariation="uvTransform"` on the vehicle shader.

When replacing painted bolts, also handle light heads on dark rubber (mud flaps), which have weak relief: detect them by
brightness. Heads often sit just outside the UV island, so allow a few pixels of tolerance when searching the containing
triangle. Paint out slots and notches without adding a decal, and clean up small leftover marks on painted areas in both the
normal map and the vmask AO. Otherwise they read as shadows.

A fill volume mesh must be connected: vertices have to be shared between triangles. A convex hull written with separate
vertices per triangle gives no log error, but the fill plane stays invisible. Check with trimesh `is_watertight` on the raw
mesh (`process=False`). Belts converted from FS17 `ScrollingAnimation` (offsetUV component 2) may need the sign of
`scrollSpeed` flipped.

Correction: the "local minimum" fill volume error on an FS17 conversion can come from split vertices, not from the shape.
Normal or UV seams duplicate vertices, so the edge search sees a disconnected mesh. Weld the vertices first and check both
rules: every vertex above the bottom needs a downward edge, and every vertex below the top needs an upward edge. Use a convex
hull only as a fallback, and give it a flat top and bottom: a slanted top gives "No path from fill volume top plane to a
vertex". Particle emitter shapes must be flagged as CPU meshes too. FS17 `pipeScroller` belts map to `ScrollingAnimation`
with the same `shaderParameterComponent` (1 = U). Check that the chosen UV axis runs along the belt.

The game seems to treat very shallow edges (a few millimetres of drop) as not downward when it checks fill volume meshes.
Check the rules with a tolerance of about 1 cm and lift such vertices slightly. When a detachable module's support
collisions slide down from high up during the support animation, the module briefly rests on its narrow center support
and tips. Use separate animation parts per direction (`direction="1"` puts the collisions straight at their end position on
detach, as on the base-game Holmer MB 35).

### Several colour choices per implement
- Like the base-game Vibro: `designColorConfigurations` (frame), `designColor2Configurations` (hoses), `designColor3Configurations`
  (parts), each with its own `<material materialSlotName=…>`. The slot name is set per subset in the `.i3d.shapes`
  (`material_slot_names[j]`), chosen by the material name from the i3d (`materialIds` per subset, in order).
- One slot may cover several materials and shapes (e.g. four red materials into one paint slot, hoses in the main mesh and a skinned hose).
- If the model has its own textures, always set `materialTemplateUseColorOnly="true"`, otherwise the template (e.g. `silverScratched`)
  replaces the whole material including textures. Put the original colour first so the default stays the same (`color="r g b"` works too).
- Check the assignment with a slot preview render (each slot in its own colour) before shipping: material names like `color0…3`
  say nothing about which part they belong to.
- "Galvanized" as a colour option: with `materialTemplateUseColorOnly="true"`, `silverScratched` only passes its grey tone and the
  paint stays. If an option must switch the material (galvanized vs. paint), create the slot without UseColorOnly (like the base-game
  Vibro); the model's base textures stay, the template sets detail maps and values. More than three choices:
  `designColor4Configurations` up to 16, each with its own l10n title.
- Disc arrays (`vtxRotate`) often use two materials per row: paint for the hub, `silverScratched` for the blade. To recolour the
  whole disc, put both into the slot. Exclude single parts that should stay (e.g. a support stand) by shape name.

- **Longer variant with an extra axle in the same size selection (e.g. tandem → tridem slurry tank):** move all rear nodes into one
  TransformGroup and shift it per configuration with `objectChange translationActive`; bind the skinned vertices behind a cut plane to
  that group (or to a child group that also carries a height offset – skin bones may be nested, translation works). Put the cut where
  only long smooth parts cross it (tank, frame rails), so only their long triangles stretch. Static shapes crossing the cut get a twin;
  for patterns (tread plate, bolt rows) do not stretch – clip at a plane, shift the rear part and insert a piece cut from a straight
  section. The extra axle lives in a second component (`componentConfigurations` with `isSelectable="false"`, the size option sets
  `dependentConfiguration name="component"`); wheels on an inactive component are skipped, so append them to every wheel list.
  Resolve all i3dMappings to nodes before re-parenting and write every path again afterwards.
  Pitfalls: when rebuilding a shape from subsets, `first_index` is the running sum of triangles × 3 (wrong values draw foreign
  triangles: invisible parts, torn textures) – check every shape for contiguous subsets after a build; hidden originals still need an
  i3dMapping; a component's `centerOfMass` is local to that component (put the axle's z in it, or the mass lifts the axle).
  Steering like base-game tridems (front steers along, middle fixed, rear counter-steers): shift the existing axles and their repr
  nodes back with the rear group (configuration objectChanges apply before the wheels load) and put the extra axle in front.
  Mirroring an axle in z: z→2z₀−z, negate normal/tangent z and tangent w, swap triangle winding; nodes without rotation keep their
  frame (children (x,y,−z)), nodes rotated about Y get 180°−θ (local z still points at the moving-part reference), their children
  (−x,y,z). A pipe crossing the cut stretches evenly if the vertices of a straight section blend between the front and rear bone.
  Take an inserted fender piece only from the truly straight section (measure the profile per z), or the seam shows a step.
  A part that must end up exactly in the middle (a bogie hanger) gets a 0.5/0.5 blend between the fixed and the shifted bone.
  Trailer steering axles only steer without a steering reference on the tractor if `attachable.steeringAxleAngleScale#forceUsage`
  is true (base-game Hawe SUW 5000 also sets backwards="true" speedDependent="false").
- **Fine dots on painted surfaces = bake noise in the vmask:** single bright (AO, G) or dark (dirt, B) texels from an old bake.
  Replace outliers on a calm neighbourhood (8 neighbours with low spread, texel far from their median) by the neighbour median and
  re-encode only the affected BC1 blocks per mip; run 2–3 passes and check a difference map so no edges or details are touched.
- **Retrofitting a pendulum (walking) axle on a trailer:** follow the base-game Krampe HP20: own axle component
  (`inertiaScale="4 4 4"`), joint node in the frame at the pivot, `<joint component1="1" component2="2" node="..." rotLimit="4 0 0" transLimit="0 0 0"/>`.
  Move the wheel repr nodes and the axle geometry into the axle component. Its collision must stay below the frame's collision even
  at full tilt: collisions of different components of the same vehicle push each other apart, so any overlap makes the vehicle
  jump and dance already in the shop. Per-size variants via componentConfigurations (one joint node per variant is the safest).
- **Re-routing floating hoses from old models:** find each hose as a connected component of the shape (bounding-box rules,
  not indices), keep its start ring (centre + radius), delete the rest, clip the part you keep at a plane, and sweep a new tube
  along a polyline with per-node bend radii, ending on the old end's direction. Add real fixings: strap clamps (thin rectangle
  swept along a U path), rubber grommets where hoses pass frame members, flat bars with lugs, bolts; give new parts a fixed UV on a
  clean vmask texel. Plane cross-sections show free space far better than bounding boxes of long tank triangles.
  Never pass a hose "through" a frame member with only a grommet and no hole: in game it reads as clipping. Find a free path
  (over, under or around the member) and prove it with a collision test: ray-test the new triangles' edges against the frame
  triangles (Moller-Trumbore) and group the hits by location (bolted lugs may touch).
  A tube sweep whose segment runs parallel to the profile's up vector produces NaN rings (invisible, broken bounding volume):
  carry the previous frame vector forward and check every built shape with np.isfinite. Lines that lead to moving parts (axle,
  bogie) should end on a frame-mounted bulkhead bracket above the motion envelope instead of reaching into the part.
  Hoses should look like hoses: tight corner radii (about 2x the hose radius) and coarse bends (6 segments per 90 deg) read as
  kinks in game. Sample free transitions (e.g. frame to lamp bracket) as a cubic Bezier with tangent ends; elsewhere use the
  largest radius the geometry allows and 12+ segments. Around a frame edge, a bend fits up to roughly d + r when the hose
  centre runs d from the face; larger radii cut the edge. Rerouted lines leave the old lines' baked shadows (a line plus clamp
  stripes) in the vmask: equalise them with a fine smoothing along the strip (sigma ~1.5 px) so the stripes go too. On a
  stretched variant, one long face spreads its UVs, so the same texel lies at a different world position.
  Dark patches are not always AO: a long face whose UV strip overlaps unused foreign atlas islands shows their normal-map relief as
  "shadows", and a vmask fix changes nothing in game. Unwrap the normal map and vmask onto the face through its UVs and shade them
  (n.L x AO) to see foreign motifs; fix by copying a clean part of the same strip (same rows) after checking every shape that uses
  those texels. An edge-based collision test misses a cable running parallel through the top edge of a plate: also cut cross
  sections along the route. Cable ties around a round tube plus cable: sweep the band along the convex hull of both circles;
  measure the cross-section first, a bounding box does not tell round from square.
  Locate the spot before fixing it: derive the side from the view direction (rear on the right of the image = seen from the
  right) and confirm with a render from the same perspective; a small software rasteriser (z-buffer, normal map via UV gradients,
  vmask AO) is enough, and a per-pixel ray test names shape, face and UV. When a face samples foreign texels, move its UVs onto a
  clean part rather than overwriting the texture, since other parts may share those texels. Join a new cable to an old one only on a
  straight run, cut across the run, never inside an old bend. Sweep tubes with vertical runs using rotation-minimising frames;
  re-projecting the up vector per ring twists and pinches the tube after a vertical piece.
- Trailer forced steering, base-game reference values: wheel angle = articulation angle × `steeringAxle#scale`, clamped to
  rotMin/rotMax. Slurry tankers: tandem rear −0.6…−0.7 at 10–15°; tridem (Samson PG II 28) front +0.4, rear −0.7. Equal opposite
  scales front and rear (±0.7) feel twitchy. `attachable.steeringAxleAngleScale#speed` (default 60°/s) sets how fast the wheels
  follow; around 20°/s feels like real hydraulics.
  Tridem steered front and rear: start with front 0.2 (±10°) / rear −0.4 (±15°), as on Bergmann HTW 65, Brantner TR 34090 and Krone GX 520 📖; 0.5 / −0.5 was too aggressive in game ✅.
- Moving brackets on a base-game model leaves their imprint behind: vmask (G = AO) and the normal map contain baked shadows and edges of every attached part ✅.
  Give the carrier its own cropped texture and replace AO/normal per profile column with the typical value; keep the color slot name in the shape.
  `vehicleShader` samples detail textures by local position, so UV0 can be rescaled freely 📖.
- Copying an axle: trace every hose from open end to open end and copy it whole instead of cutting it at the bundle; check summed bone weights, single stray vertices mislead.
  To keep hose holes in a cross member at their height while the frame is raised, put the member in a weighted skin and bind only the hole rim to a separate joint.
- Lengthening a skinned body: to keep a part at the same relative position in the stretched section (e.g. a lid at 54 % between riser
  and tank end), blend its vertices between the front and the rear bone; the offset is −w·A and the part stays rigid. When moving a
  part, also check what it is mounted on and its counterparts (lid below, connection node, objectChange partners).
- Base-game warning stickers: `$data/shared/assets/assetLibraryStickers_diffuse` is a 4096 atlas of 16×16 cells (256 px each).
  GIANTS material: vehicleShader with variation `vmaskUV2`, custom parameter `alphaBlendingClipThreshold 1`, default_normal,
  default_specular as glossmap, metalPainted detail maps; decalLayer 1 and a UV2 set on the shape. Replacing blurry legacy
  stickers with new quads on the same plane (least-squares fit of the old corners) is cleaner than copying textures. Some cells
  bleed into their neighbour; crop and inspect a cell before using it.
- Old decal atlases often carry foreign AO in the vmask green channel, which shows as dark blocks on signs. Check the per-region
  mean and reset outliers to the clean value, patching BC1 blocks in place.
- **Moving parts exposes baked shadows:** vmask AO is baked for the original layout. If a neighbouring part moves away, its shadow
  stays on the surface (dark in AO, often bright in the dirt channel). Find the face via its UVs, fill AO smoothly from the border
  (Laplace), copy dirt grain from a clean strip, and re-encode only the affected BC1 blocks. Shared UVs fix every copy at once.
- **Joint indices in a componentConfiguration count the LOADED components:** if a configuration loads `<component index="1"/>` and
  `<component index="3"/>`, the joint must still say `component1="1" component2="2"`. With `component2="3"` the log prints
  `Invalid component indices ... for component joint 0` and no joint is created, so the second part floats, tilts or dances.
- **Savegames store component poses by index:** `vehicles.xml` keeps `<component index="n" position rotation>` per loaded component.
  If you change which i3d components a componentConfiguration loads (e.g. 1+2+3 -> 1+3), the new component inherits the old pose of the
  same number on load: parts sit offset and joints pull (vehicle seems to float or dance). Re-buy the vehicle after such a change before testing.
- **Checking steering at runtime:** a tiny debug mod (`extraSourceFiles` + `addModEventListener`) can print `wheel.physics.steeringAngle`,
  `getRotation(wheel.repr)` and the repr's children. FS25 rotates the repr (`setRotation(repr, 0, steeringAngle, 0)`) and links
  `driveNodeDirectionNode` and `wheelEmitterShape` nodes under it, so rigid knuckle shapes under the repr always steer.
  Keep `exactFillRootNode` in the tank component, never in an axle component.
- **Steering-axle parts as rigid shapes:** base-game trailers put the steering knuckle/tie-rod brackets as plain shapes under the
  wheel's `repr` node (pivot = kingpin, wheel node ~0.3 m outboard). If an old model only skins them to that node inside a big mesh,
  split the triangles with weight 1 on that bone into their own shape (position = shape world - bone world, clear skinning bits).


## Retrofitting a hydraulic drawbar (mouse-controlled hitch height)
- Base-game pattern (Bergmann Shuttle 490S, Dewulf GBC): a `drawbar` transform group at the pivot is a `movingTool` with
  `<controls axis="AXIS_DRAWBAR" mouseSpeedFactor="0.3" iconName="DRAWBAR_ROTATE_X"/>`, `<rotation rotationAxis="1" rotMin rotMax/>`,
  `<inputAttacherJoint value="true"/>` (joint follows), `<powerTakeOffs indices="1"/>` (PTO follows) and one `<dependentPart>` per
  cylinder. Reparent attacher joint, `pto`, `ptoDetachNode`, support, hose connector nodes and the front collision under `drawbar`
  (keep world position). Cylinders: barrel node at the upper eye with local z towards the lower eye, `referencePoint`/`referenceFrame`
  = ref node under `drawbar` at the lower eye, rod as `translatingPart`.
- Limit angles from the cylinder stroke: solve |A − R(θ)·B| = L0 ± stroke for θ. Negative x rotation lifts a drawbar pointing +z.
- In a skinned merged mesh append new bones to `skinBindNodeIds`, move connected triangle groups to them (select by world box and
  assert the expected count) and blend parts bridging frame and drawbar (pipes, hose bundles) with a smoothstep ramp between two
  bones. Unskinned shapes (hose holders, bolt decals) can be turned into 2-bone skinned shapes; weight decals per quad by the
  surface beneath, otherwise they tear.
- Check what is bolted together first: pump, steel connecting pipe and valve form one rigid block – never bend the steel pipe or
  delete brackets. Only the rubber hose to the tank bends; braces to the frame stay and are blended over a short length at their
  frame end. Anything attached to the moving block (filling arm) moves with it.

## Rebuilding a base-game wheel loader into an articulated tractor

Status: built and checked statically, **not yet tested in game** – items marked ❓ are derived from base-game data, not confirmed.

- **Turn the chassis, not the cab**: keep the engine/cab half as component 1, turn the whole chassis around the vertical axis (move the
  nodes, leave the root nodes unrotated) and only shift the cab. Cameras, seat, mirrors and interior then need no rework. Reorder the
  wheels in the XML (1, 2 = front); spring and damper values stay with the physical axle, whatever it is called afterwards.
- **Sign of `articulatedAxis#rotSpeed`** ❓: base-game articulated vehicles whose main component is at the **rear** (wheel loaders) use a
  positive value, those with the main component at the **front** (large articulated tractors) a negative one. Flip the sign after turning
  the vehicle; `customWheelIndices1/2` stay "1 2"/"3 4" once the wheels are reordered.
- **Brand rims without the `rim` shader variation**: `rims/volvo/rim01.i3d` has no vertex colours and no `widthAndDiam` material
  parameter, yet the three loaders pass `outerRim#widthAndDiam` ("31.5 27" for an R25 tyre, "32 31" for R29, "36.2 31"). The numbers fit a
  plain scale of the 40 × 40 inch model (radius 0.514 m, width 0.828 m) by width/40 and diameter/40: diameter = tyre rim size + 2 inches,
  width ≈ rim width from the tyre XML + 8 inches ❓.
- **Agricultural tyres on construction machines**: `wheelConfigurations#tireCategories="TRACTOR"`, `wheel#dimensions="710_60R34"` and
  `numDynamicConfigurations="1"` make the game offer every brand of that size; `outerRim` and `innerRim filename="-"` replace the rim that
  the tyre XML brings along.
- **Stepless electric drive** (pattern: base-game electric truck): `motor minRpm="0" maxRpm="7000"`, `torqueScale` is the torque in kNm
  (power = torqueScale × speed; 0.775 kNm × 2500 rpm = 203 kW), torque curve 1.0 up to the corner speed and cornerSpeed/rpm above it
  (constant power). `transmission minForwardGearRatio` = motor rad/s at maximum rpm ÷ top speed in m/s (7000 rpm = 733 rad/s; 40 km/h → 66.0),
  `maxForwardGearRatio="1000"`, name `$l10n_info_transmission_variableCustom` with `param="$l10n_configuration_electric"`. Drop
  `gearLevers`, `exhaustEffects`, the fan `animationNodes` and the DEF consumer.
- **Electric vehicles in the base game**: fill type `ELECTRICCHARGE` with `unitTextOverride="$l10n_unit_kw"`, consumer
  `fillType="electricCharge"`, charged through the same `exactFillRootNode` that is used for refuelling. The electric loader conversion
  has no charging animation, visible plug or recuperation.
- **Turn signal from a single-function lamp**: a shared light that only knows `DEFAULT_LIGHT` can be reassigned per `<sharedLight>` in the
  vehicle XML with `<function name="TURN_LIGHT_LEFT" uvSlotIndex="1" uvOffset="32"/>` (the base game does the same for a reverse light) ❓.
- **Retrofitting a rear three-point hitch**: copy the node and XML pattern of a large base-game tractor (`attacherJointBackRot/Rot2`,
  `ArmBottom/…Trans`, `referencePointBackBottom`, lift arm as `movingPart` with `localReferencePoint` and `limitedAxis="1"`, cylinders and
  lift rods as dependent `movingPart`s). Trailer joints fold the lower links up with
  `objectChange rotationActive/rotationInactive interpolation="true"`. Compute `lowerRotation`/`upperRotation` from your own linkage and
  pick the lift-rod length so the lift arm swings equally far up and down.
- **Check without starting the game**: collect every element/attribute path of all base-game vehicle and sound XMLs once, then report any
  path of your own file that never occurs there, plus missing `$data` files. Catches typos and misplaced elements; it does not replace a
  load test.
- **Derive the XML from the original instead of rewriting it**: load the original with an XML library, modify it, regenerate
  `i3dMappings` from the finished i3d (used nodes only) and assert that every old mapping name still in use exists as a node. Python's
  ElementTree writes `>` inside attributes as `&gt;` – convert it back before saving if text-based tools read the node paths.
- **Z-fighting traps with added plates**: never give a foot and the upright plate on it a common back face (stand the plate on the foot and
  let the foot protrude 6 mm); let a plate that ends at another one stick 2 mm into it instead of ending flush.
- One-directional follower (hose that may only sag): an extra skin bone as `translatingPart` of a `movingPart` that points down at a ref
  on the drawbar. The game sets the translatingPart's local z to the **full distance** to the reference point, not to the change – place the
  bone on the ref (z = rest distance) and clamp with `minZTrans` = rest distance, `maxZTrans` = rest distance + travel.

### Baked shadows and dirt on single parts
Converted models often have shadows of attachments, dirt and rings painted into the atlas texture. Removing an attachment
leaves its shadow behind. Fix: take the part (a connected component of the mesh) out of the main mesh and re-attach it with a
clean material (fixed UV on a clean texel, vmask via UV2); simple parts such as exhaust pipes are better regenerated
(cylinder, slanted cut, dark inner wall). For see-through gaps, first find where the light comes through (often a floor that does not reach
the wall) and close it there; a plate across the whole opening at rim height reads as a lid and changes the shape.
When rebuilding a part, measure the original shape (ring centres, bend radius, end angle, mouth cut plane from the old lip)
and render new and old side by side from the same views; only modernise the execution (smooth, wall thickness, dark inside).

**Render with backface culling.** Software renders without backface culling hide missing triangles: you see the back of the
opposite wall instead of the hole. Cull back faces like the game does, then map a suspicious colour (e.g. red showing in a gap)
to its triangle by casting a ray from the pixel (front faces only, skip collision and window shapes) and replace exactly that.
Converted models often lack single triangles at box edges.

**Check holes with rays, not pictures.** A hole against a grey background looks like a wall in a render. Cast rays outward from just
inside each wall edge; every ray must hit a front face within a few cm (back faces do not count, as in the game). Count before and
after. Only remove main-mesh faces when the replacement covers the whole area – another shape having "something" at that edge is not enough.

## Before reusing parts: check where geometry comes from by point matching
📖 measured on four FS19 source mods, no game test involved.

File names and textures do not tell you where geometry comes from. In one case the textures of a third-party pack were byte-identical
to the publisher's originals (only renamed), while its shortened frame was that modder's own work, and a third mod had reused exactly
that shortened frame.

Method: take the vertices of the part in world space, look up all vertices of the reference model with the same |x| (1 mm) and count
the offsets (dy, dz). **One** offset that covers ~100 % of the points means the part is a cut-out of that model. 75–80 % reached only
with **several** offsets means common ancestry but a different shortening/rebuild. Leave height and length free: with a fixed y the
same comparison gave 2 % because the frame sits 5 cm lower on the truck than on the trailer. Skinned merged meshes and single shapes
can be compared this way because only points count, not how shapes are split. Also compare textures by checksum across all packs.

FS19 `.i3d.shapes` (version 5) can be read directly for such an inventory (tree, triangle counts, world sizes, materials per shape);
no editor round trip is needed.

## Hook lift truck and container in FS25 (built and tool-checked, not yet tested in game)

Status: the points below passed the GIANTS TestRunner and a schema check. In-game behaviour (coupling, loading, tipping) is still
unconfirmed.

**Types.** FS25 ships the vehicle types `hookLiftTrailer` (trailer with hook arm) and `hookLiftContainerTrailer` (tipping body with
`hookLiftContainer`). A truck with a hook arm needs its own type in modDesc.xml: parent `tractor` plus the specializations
`foldable` and `hookLiftTrailer`. The FS19 type also listed `powerConsumer`; it is not required, because a specialization only
overwrites functions that exist. No base-game vehicle uses `jointType="hookLift"`; the schema treats `jointType` as free text.

**XML.** `<hookLiftTrailer>` takes `jointLimits#refAnimation` with `key#time` / `key#rotLimit`, `unloadingAnimation#name`, `#speed`,
`#reverseSpeed`, and `texts#unloadContainer`, `#loadContainer`, `#unloadArm`, `#loadArm` (define these l10n keys yourself).
The body uses `<hookLiftContainer tiltContainerOnDischarge="true"/>` and an `inputAttacherJoint` of the same joint type.

**Validate vehicle XML against the game schema without starting the game.** `shared/xml/schema/vehicle.xsd` in the game folder
describes every base-game element, attribute and enumeration. It is large (16 MB) but regular, so a small script with a plain XML
parser is enough: collect child elements and attributes per complex type (follow `xs:all`, `xs:choice`, `xs:sequence`,
`xs:extension` and named types), walk the vehicle XML and report unknown elements, unknown attributes and values outside an
enumeration. A base-game vehicle gives zero findings, which is the calibration. This catches keys carried over from FS19/FS22
(here `fillUnit#unit`). Keys of script specializations from mods are not in the schema.

**Splitting a skinned merged mesh.** FS19 trailers and bodies are often a single skinned mesh whose bones are frame, arm, door and
wheels. Extract the triangles per bone, transform them into the frame of the joint node and attach them as ordinary shapes below
that node. Animations then work without skinning and single parts can be dropped or made switchable. Render the connected parts
one by one first and select them by number.

**Shortening.** Move all points behind a cut plane forward by the shortening amount. The plane must lie in a gap of the vertex z
values (extruded profile without intermediate points); shift the UVs with the same affine map. A beam that rises towards the rear
needs a height correction at the joint. Collisions, fill volume and `exactFillRootNode` are shortened the same way and need new
convex hulls.

**Mounting the frame on a truck.** If the frame sits higher than on the donor trailer, the hook height with the arm folded out no
longer matches the hoop of a body standing on the ground. Adjust the end angle of the swing animation until it does (here 143° to
145° for +0.15 m). This can be checked offline: apply configuration and animation time to the scene, place the body with its
attacher joint on the truck's hook joint, render side views for "loaded" and "set down".

**Extracting one variant from a multi-variant truck.** Evaluate for every node whether it is ever visible or has a collision in
any remaining configuration, delete subtrees that never are, then remove XML references to deleted nodes and unused i3dMappings.

**FS19 collision masks of bodies.** 8450 (component, door collision) becomes group `0x10004`, mask `0xfe3ffb83`; 1082130432
(`exactFillRootNode`) becomes kinematic + compound with group `0x40000000`, mask `0x20000000`.

**GIANTS TestRunner rules met along the way** (0.9.24): version must be at least 1.0.0.0 (a changelog is required from the second
version on), every title word capitalised in every language, mod icon 512x512 DXT1, brand image 512x256, `height` in the store
size entry, and `<ai><agentAttachment …/></ai>` for trailers and bodies. Its editor check loads every i3d in the GIANTS Editor.
On PASS the program waits instead of exiting; the result file is already written.

**Support rollers without a tire file.** `<wheel><physics radius="…" width="…" mass="…"/></wheel>` is sufficient.


## Moving the rear axles of a finished truck chassis
- If the second rear axle group was created as a shifted copy of the first, find both groups by pairing connected components with
  equal triangle count and a bounding box offset by exactly the axle spacing. Unpaired parts: assign by position; leave unpaired
  remnants right behind the fixed plane alone (otherwise attached boxes get torn apart).
- Long parts reaching forward past the axle zone (frame rails): move only the vertices behind the rear plane, so the frame
  gets longer at the back.
- To keep skinning, edit only the vertex positions of the shape and re-serialize it with its original attachment; vertices bound
  to another bone are fine if that bone has the same world orientation as the shape.
- Drive shafts: new end points, rotate the axis node with the minimal rotation onto the new direction, adjust length via the
  shape's scale along the rotation axis (local x).
- Wheel and rear nodes that configurations move via `objectChange translationActive` must be shifted there; use the mesh
  centre of a node's shapes to decide whether it belongs to the rear, and convert the world offset with the parent's rotation.

## Console shader cache: avoid `staticLight_vertex`

TestRunner 0.9.25 (patch 1.26, modDesc descVersion 117) checks every material configuration against the console shader cache.
The vehicleShader variation `staticLight_vertex` (light colour from vertex colours, meant for porting FS22 vehicles) is not used by
any base-game vehicle and is missing from the cache. Convert to `staticLight`: the shader samples the `lightsIntensity` custom map
at UV2 (shader uv1); the light index is `floor(u) + 8*floor(v)`, so UVs inside (0,1) select index 0, exactly what the per-vertex
variation used. `StaticLight.lua` sets all slots when `uvSlotIndex` is not given, so the vehicle XML stays unchanged. Bake the few
vertex colours into a tiny palette texture (one cell per colour with a black cell next to it, so the black-to-colour gradient
inside a triangle survives) and point every vertex's UV2 at the centre of its colour cell.

When the vertex colours carry real gradients (several brightness levels of one hue inside a triangle, common on FS19 lamp glass),
one colour per triangle does not work. Use a brightness ramp per hue instead: a 32 px strip from black to the full colour whose
texel x holds the value (x − 1)/29, and UV2 = strip start + 1.5 + brightness·29 px. Bilinear filtering interpolates u linearly, so the
result matches vertex-colour interpolation, and BC1 blocks reproduce linear ramps exactly. Vertex alpha is not read by
`staticLight_vertex` anyway. Verify by sampling the new texture at each lamp vertex's UV2 against its old vertex colour. ❓

Also not in the cache: BC7 normal maps (`NORMAL_MAP_FORMAT_4C`) on plain vehicleShader / `vmaskUV2` materials (re-encode as
DXT1 like the base game) and shader-less materials that only carry a normal map (particle emitter placeholders; drop the map).

## Replacing old round lamps, reflectors and pixelated spots
- **Base-game lamps instead of painted discs:** `<sharedLight linkNode="…" filename="$data/shared/assets/lights/…xml"/>`. The lamp points
  along local **+y** with its base at y = 0, so rotate the link node so that local +y equals the old glass normal (i3d `rotation` is
  extrinsic xyz, matrix Rz·Ry·Rx). Sizes (diameter × depth): `lizard/frontLight02` 77 × 56 mm, `lizard/frontLight06White/Orange`
  67 × 42 mm, `lizard/rearLight22Orange` 83 × 30 mm, `hella/hellaFrontLight02` 107 × 43 mm (different orientation, centred),
  `lizard/sideMarker32Orange_left/_right` 140 × 58 × 29 mm, `reflectors/lizard/yellowRound_01` 62 × 5 mm, `yellowRectangle_01`
  202 × 90 mm. Function: `lightTypes="0"` for low beam, `turnLightLeft="true"` / `turnLightRight="true"` for indicators (left = +x).
  Remove the old static glass from `<defaultLights>`/`<turnLights>` or delete only the affected parts of the light shape; hide a light
  shape that would become empty.
- Append new link nodes as the **last child of the root** (own group) so no existing `i3dMapping` path shifts.
- In a recess add a black lamp pot behind the opening (cylinder + bottom, normals inwards). Check the fit numerically: transform the
  lamp's vertices (from its i3d) to world space and cast a ray forward from each; a hit means that point sits behind the body.
- A "rectangular reflector" on a side panel may be the side indicator – check the turn-light shape at that spot first.
- **Pixelated small spots in the main atlas** (buttons, warning stripes): redraw them as vector graphics in the old texel coordinates
  (measure colours; fit stripe angle/period/phase with a Fourier fit), supersample into a small texture, move the triangles into an own
  shape and remap UVs affinely (old texel → new pixel), which keeps rotation and mirroring.
- matplotlib `Path.contains_points` with `CURVE4` codes only tests the control polygon – flatten Bézier curves yourself.
- When transferring parts from another vehicle, an assembly may be split over several meshes (rod in one shape, grip in the main mesh).
  Place a forgotten part with the rigid transform its already transferred neighbour received (Kabsch on that neighbour's points).
- Non-convex cut-outs: split the field and its mitred inset into convex pieces, clip each wall triangle with half-planes, check that
  the areas add up.
- A watermark/AI-marker grep (e.g. for `c2pa`) can hit an `.i3d.shapes` file by pure chance: the file is encrypted with a seed byte
  (byte 2) and the cipher output is random-looking. Re-encrypt with another seed and verify that all entities stay byte-identical
  instead of touching the model.
- Reusing a part from a sister vehicle (e.g. a fuel cap) often beats rebuilding it: take the triangles from every mesh the part lives in,
  align the axis with a small rotation about a reference point, measure the height above the supporting surface with a ray on both
  vehicles and match it; copy the materials with file paths rewritten relative to the other vehicle folder.

## Drive shafts on skinned bones, and an 8x8 through-drive
- **Yokes bound to empty bones move with the axle.** In the FS25 TGS trucks the universal-joint yoke at an axle input flange is
  skinned to a bone that is an empty TransformGroup under `movingParts` (e.g. `pto5`). If you move an axle and its shaft but
  search only for shapes under nodes, the yoke stays behind ("the joint is missing"). Move such bones explicitly with the axle
  (its `objectChange translationActive`). Check numerically: apply the bone offset relative to its bind pose to the bone's
  vertices and compare with the flange of the axle housing. Preview renders show skinned parts in bind pose.
- **Rear axle housings of these trucks are static** (part of the chassis mesh, only the wheels move with the suspension), so a
  shaft from a fixed gearbox to the housing needs no movingPart.
- **8x8 with two steered, driven front axles:** transfer case → second axle (input at the rear) → its through-drive at the front
  → separate shaft → first axle, not one long shaft through the second axle. Build the through-drive from the input group of a
  rear axle (neck + flange + yoke, same orientation), above the anti-roll bar that sits in front of the housing at shaft height,
  pushed ~2 cm into the housing (find the curved front face with rays on a ring around the neck centre). Make the two shafts
  from the old one: keep both yoke ends (≈0.10 m) unscaled, stretch or compress only the middle, rotate with the smallest
  rotation onto the new direction, give each rotating node a `speedRotatingPart`, and switch visibility per wheel configuration.
- **Turning a 6x6 into an 8x8 – side packs, exhaust, flange, hidden nodes:**
  - Place the side packs behind axle 2 with a voxel test (surface points vs. all fixed parts per extra offset, per side).
    Brackets whose bounding box touches a pack part on the same side must move with the pack.
  - Real 8x8 chassis (e.g. MAN TGS 8x8) carry a narrow, tall exhaust aftertreatment box between the two front axles: keep its
    front edge at the front fender bracket, compress it in z until it clears the second fender, stretch it downwards and keep its
    top below the second fender's front bracket. The fuel tank moves into the freed space behind axle 2 and gets longer
    (stretch the middle only, move straps/brackets/caps by their centre).
  - Fender brackets that touch the side pack but belong to the fender in front must stay with the fender.
  - Feed the exhaust into the moved box with a short new pipe: cut the old pipe at a ring before the elbow and sweep a new tube
    (Catmull-Rom centreline, parallel-transported frame) from that ring into the box; rasterise the free space first (frame lines).
  - Move every rotating shaft node with the rear (e.g. `pto4Rot`), not only skinned yoke bones, or a shaft spins inside another one.
  - Give the second axle's rear input a real flange: mirror the through-drive neck + flange in z (positions, normals, tangent z
    and w, flip triangles), rotate onto the yoke axis, delete the flat discs and move the yoke back by the neck length.
  - Two i3dMappings can point to the same node. When checking whether a node already has a `translationActive`, compare nodes,
    not mapping ids, or a second objectChange with the old position remains (floating reflector).
  - Never put a tilt into a `speedRotatingPart` node: the game overwrites the node's whole rotation, so a shaft whose own node
    is tilted wobbles in game although its mesh is centred. Use the GIANTS pattern: a parent `…Rot` node holds position and tilt,
    the rotating child has no rotation.
  - A front through-drive looks right with the same bearing cone as the rear input: mirror the cone triangles (select only
    triangles reaching behind the cone tip, not the flat back wall), put the tip on the shaft axis, shear the base down to the
    housing centre, and move neck, flange and yoke onto the tip.
  - Stretching a fuel tank also needs a new convex hull for the `exactFillRootNode` collision shape; changing positions only
    keeps the old hull in the shape attachment.
  - Fuel capacity per cab: short cab = frame tank + an extra tank behind the cab, long cab = frame tank only; scale the frame
    tank's litres with its length and pick the fill unit configuration per wheel configuration via `dependentConfiguration`.
  - Reshaping a part (squash/stretch) without a squeezed look: move frame-mounted pieces (brackets, consoles, backing
    plates under the frame) rigidly by the offset of their centre instead of squashing them, or paired plates on both sides
    of the frame web stop matching. Give textured faces with a motif (recess, logo field) a UV window at the original scale
    instead of squashed UVs. Return bolt decals to original size around their own centre and scale lettering uniformly onto
    the face centre. Re-place pipe inlets through the same reshape function, or dark inlet remnants stay visible. To clear
    a new part, bend a stabiliser bar down in the middle with a smoothstep weight over |x|.
  - Adding a second steered axle (8x8) by copying axle 1: the axle box misses the leaf spring, eye pins, shackle and
    hanger, so copy them too. Real TGS 8x8 trucks use parabolic springs on both front axles; with 1.81 m axle spacing
    shorten the spring piecewise (seat and eyes rigid, the rest interpolated) and put the front eye under the rear hanger of
    axle 1. The FS25 TGS damper body is only an open 8-triangle box (invisible from inside), so build a real tube.
    FS19 TGS 18.500 parts share UVs with the FS25 TGS atlas (u/v swapped in some readers; v5 triangle indices 1-based).
    The FS25 TGS damper top is only a pin with no bracket: add a bracket (base plate on the frame web and two ears around
    the pin). Before shortening the spring, check for cross members under the frame between the springs; the spring eye
    must end before them.
- **Do not lower a plate that rests on another part on its own.** Lowering side tread plates (to clear a new subframe) pushed
  them below the battery box lid (visible step). Keep the original height and move the inner edge away from the obstacle
  instead (map x linearly between new inner and old outer edge).
- After transferring an assembly from another vehicle, render the same camera on both vehicles (offset by the transfer translation), pick pixels in the source render and check per part whether it already exists in the target (< 1 mm vertex distance) - small links and latches are easily missed.
- Parts from a sister vehicle only fit if the surface behind them matches: compare the wall position per height on both vehicles by
  ray casts before transferring. To check animation poses without the game, write temporary i3d copies with the moving nodes'
  `translation`/`rotation` set to the animation's start, middle and end values and render them.

## Letting a manure spreader spread lime
- Base-game reference: Farmtech Variofex 750. Use `fillTypeCategories="MANURESPREADER_ORCHARDS"` (MANURE + LIME) and replace the
  sprayer's `<effects>` with `<sprayTypes>`: one `<sprayType fillTypes="MANURE">` with the manure effect (`TypedMotionPathEffect`,
  `MANURE_SPREADER`) and one `<sprayType fillTypes="LIME">` with the same motion-path array but
  `effectClass="FertilizerMotionPathEffect" effectType="FERTILIZER"`. Without work modes no `workModeIndex` is needed.
- `numRows`/`rowLength` select an effect mesh and must match an entry in `data/effects/<type>/…Effects.xml`. Manure offers 28x46, 22x24,
  28x24 and 54x24; fertilizer/lime goes up to 28x24 only. Use `numRows="28" rowLength="24"` for lime, otherwise the log shows "Could not find
  motion path effect for settings" and no effect appears. The array texture may have other dimensions, because the shader samples it bilinearly.
- The TestRunner does not detect this, nor a smoke emitter without the CPU mesh flag. Spread both materials in game and check the log.

## Shipping a copy of an FS25 base-game vehicle in a mod
- Copy the whole vehicle folder. Base-game i3d files reference their own textures as `$data/vehicles/<brand>/<model>/…`. Make those paths relative, otherwise the copy keeps loading the base-game files and any texture change in the mod has no effect.
- In the vehicle XML, replace `$data/vehicles/<brand>/<model>/` with `<brand>/<model>/`. Paths in a mod vehicle XML are relative to the mod root.
- `$data/shared/…` references stay unchanged.
- Not verified in game yet.

## FS19 vehicle XML → FS25 schema (checked with the game's vehicle.xsd)
- `base/schemaOverlay` with `default/turnedOn/...` children → `<schemaOverlay attacherJointPosition=".." name="IMPLEMENT"/>`.
- `foldable/foldingParts` → `foldable/foldingConfigurations/foldingConfiguration/foldingParts`.
- `fillUnit#unit` → `fillUnit#unitTextOverride`.
- `randomlyMovingPart` `rotMean/rotVariance/rotTimeMean/...` → `rotMin/rotMax/speedScale`.
- `workArea/testArea`, `sprayer#loadInfoIndex` and `movingParts#isActiveDirtyTimeOffset` are gone.
- Tire paths `$data/shared/wheels/<brand>/...` → `$data/shared/wheels/tires/<brand>/...`.
- FS19 lizard lights were renamed in FS25. The geometry is identical, so you can match them by bounding box and triangle count:
  - `frontLightCone_01` → `frontLight02`
  - `rear2ChamberLight_03_*` → `rearLight03_*`
  - `frontLightRectangle_02_*` → `frontLight07_*`
  - `rearLightCircleLEDRed01` → `rearLight20`
- Not verified in game yet.

### Squeezed boxes: carry attached parts along
- When a box (e.g. an exhaust after-treatment unit) is squeezed by a coordinate mapping, openings in its lid move with it,
  but parts from other shapes sitting on top (an intake pipe foot) do not: overhang on one side, a hole on the other. Fix:
  squeeze/shift the foot slightly (fading out with height) and remap the lid piecewise (inverse mapping back to the original
  position, then a new mapping) so the opening sits under the foot with 1-2 cm overlap.
- "Like on the front axle" means copying and offsetting the original parts rather than rebuilding them. Open square rods
  (8 triangles, no back faces) need added back faces when copied, otherwise they vanish when seen from inside.
- Leaf spring eye plates at the fixed end: tilt them mirrored to the swinging shackle at the other end, with the plate
  centre line exactly through the centre of the eye (fit the inner ring, not the spring end points).

## FS19 hook lift trailer and roll-off bodies to FS25 (no in-game test yet)
- **Wheels:** FS19 `<wheel filename=".../trelleborg/TwinRadial/560_60R22_5.xml">` becomes `<wheelConfigurations tireCategories="TRAILER">`
  with `<tireCombination brand="TRELLEBORG" names="TwinRadial"/>` and `<wheel dimensions="560_60R22_5" ...>`; add
  `rimMaterial`/`hubMaterial` `RIM_DEFAULT`; hubs `hub_n10_5.xml` (scale 0.335, `offset="0.012"` as on base-game trailers).
  `hubs/color0/1` no longer exist in the FS25 schema.
- **Lights:** FS19 `rearMultipointLight_01` and `workingLightSquare_04` have no FS25 lizard equivalents of the same name;
  `rearLight08_left/right` and `workingLight10` are size-matched substitutes. `beaconLight02` still exists. Only keep
  `defaultLight shaderNode` when the shape uses a light shader. `<realLights>` still load in FS25.
- **Folding:** wrap `<foldingParts>` in `<foldingConfigurations><foldingConfiguration>`. Drop the FS19 hydraulic/attach sound templates. Replace them, or the part moves silently: `playSound="true"` on a `movingTool` alone makes no sound. For animated parts add `<sound template="hydraulicClose01" startTime endTime direction volumeScale pitchScale fadeIn fadeOut linkNode/>` inside the `<animation>` (one-shot sounds such as `clackVar6` have no `endTime`); for free moving tools use `cylindered/sounds/actionSound` with `actionNames` and `nodes`. 📖 base game, own use not yet tested in game ❓.
- **Tipping bodies:** replace the FS19 grain/smoke effect meshes with same-sized FS25 effect meshes, move `unloadInfoIndex`
  from `tipSide` to `dischargeNode`, wrap discharge nodes in `dischargeableConfigurations`, `scrollPosition` → `scrollPos`,
  `alignToWorldY` → `orientateToWorldY`, `materialType="smoke"` → `unloadingSmoke`.
- Resolve duplicate node names (group and shape with the same name) before writing i3dMappings.
- Do not reuse base-game l10n keys (FS25 already has e.g. `shopItem_grainContainer`, `typeDesc_hookLiftTrailer`): the mod text is
  dropped with "Duplicate l10n entry". Use a prefix.
- FS19 XML may contain `linkNode="0>"`; regexes like `<hydraulic [^>]*/>` then fail. Leftover FS19 template names show up as
  "Sound template ... was not found".
- The default colour is the first `baseColorConfiguration`; pick it from the FS19 store image. Two-tone bodies get a second
  `designColorConfigurations` option.
- Hook lift slurry tank / manure spreader: types `manureBarrel`/`manureSpreader` + `hookLiftContainer`. Slurry: `SlurrySideToSideEffect`
  with a base-game `effectSlurry` mesh, `materialType="slurrySideToSide"`. Spreader: `TypedMotionPathEffect effectType="MANURE_SPREADER"`
  with a base-game effect texture array plus a smoke `ParticleEffect`. FS19 `uvScroll` becomes `uvTransform` (`offsetUV`).
- Only one `<ai>` block per vehicle: put `agentAttachment` into the existing one (spreaders/tanks already have `areaMarkers`);
  a second block is ignored and the game warns "Missing ai agent attachment definition". Measure without hidden effect meshes.

## Short and long version of a body as a length option (no in-game test yet)
- Use `designConfigurations preLoad="true"` (base-game example: Mack Anthem). With `preLoad`, the objectChanges of the chosen
  option are applied **before** wheels, effects, fill volumes and joints load, so these pick up moved nodes.
- Everything that differs per length (fill unit, fill volume, discharge area, scraper-floor animation, tension belts, wheels)
  becomes a second configuration of the same type; mark both `isSelectable="false"` (otherwise each duplicated configuration
  shows up as its own shop choice; base-game example: Lexion wheels) and select them with `dependentConfiguration`.
  `unloadInfos` are not configurable: append shortened copies and point the short `dischargeableConfiguration` at them.
- Move nodes without rewriting animations: give each moved node a new parent TG and move that one with `translationActive`;
  absolute keyframes on the node itself stay valid. Changed meshes as a sibling copy switched by visibility /
  `compoundChildActive`; mass and centre of mass via `massActive` / `centerOfMassActive` (kg).
- Choose cuts where no part ends inside the window, or where the outline at both edges is identical (compare sampled section
  lines, not vertices). For frames that repeat per axle group, cut the whole mesh at two planes with equal total section.
- `meshScroll` chains: the strip lies straight along local z and the shader wraps it round a track (`lengthAndRadius` =
  length, radius; strip length = 2L + 2πr). Remove whole link groups, stretch the rest to the new track length, set
  `lengthAndRadius` per option with `objectChange shaderParameter="lengthAndRadius" shaderParameterActive="…"` and scale
  `scrollLength` by the same factor. Do not count the unrolled strip in the vehicle/AI length.

## Adding a steered tag axle taken from a base-game truck (no in-game test yet)
- **Source**: Volvo FH16 "8×4 Tag" (`vehicles/volvo/fh16`). The axle is not a separate shape: it lives inside the skinned
  merged mesh `chassisMain_lod0`, and the `chassis8x4Tag_lod` transform groups are empty bones. World position of a vertex
  is W(bone) @ v. Use `skinBindNodeIds` to map bones to parts: `chassis8x4Tag_lod0` = axle body and suspension,
  `wheelBack03Left/RightRepr` = knuckles with brakes, `steeringHydraulicTag(Punch)` = steering cylinder. `materialIds`
  there is comma-separated and the slot names are empty (subset j = material j).
- **Selection**: split into connected components and keep only those that lie completely inside a box around the axle
  beam. Trailing arms, air bags, hangers and torque rods stick out and drop away by themselves. Keep your own truck's
  suspension, because foreign hangers rarely match your frame width. On your own axle, remove everything that hung on
  the old beam (differential, torque rod, stabiliser links).
- **Nodes**: rebuild them like the original: `ReprRot > Repr > SteerRot > Steer` (repr steers, steer node spins). The
  track rod sits on the left repr with its reference point on the right repr (`movingPart … scaleZ="true"`). The steering
  cylinder sits on the beam, its reference point on the left repr, and the piston is a `translatingPart`.
- **XML**: use `physics rotSpeed="1"` like the front axle, with `repr` = Repr and `driveNode` = Steer. If the Ackermann
  centre (`rotCenterWheel1/2`) lies on the driven axle ahead, the axle behind steers the opposite way automatically.
  **Do not use `physics#rotSpeedLimit`**: it is in the schema but no base-game vehicle uses it, and in game
  `WheelPhysics.lua:841` throws "missing method 'getLastSpeed'" every frame until the game freezes and crashes
  (`WheelPhysics:updateTick` calls `self:getLastSpeed()` on the wheel object, not on the vehicle; no XML workaround).
- **Suspension travel and ride height** 📖❓: the spring is linear from full droop and `restLoad` does not enter it. Height above
  the i3d pose = `suspTravel` × `initialCompression`/100 − wheel load [kN]/(`spring`·10). Droop beyond load/spring rate only
  lifts the vehicle (0.3 / 67 % made a truck stand about 18 cm too high) and does not keep the wheel on the ground any longer;
  only a softer spring does. So set droop = wanted height + load/spring rate per axle, then check that the loaded vehicle
  stays within the bump travel, `suspTravel` × (1 − `initialCompression`/100). To keep a middle axle on the ground over a small
  heap ❓, make all axles soft (spring 15 at 1 t per wheel = 6.5 cm droop still left an axle floating at a kerb; spring 4–6 = 15–17 cm covers a 14 cm kerb by calculation); one stiff and one soft axle only moves the gap to
  the stiff one. The game has no axle load balancing. Check the tyre-to-fender gap before allowing more bump travel. Set
  `yOffset` so the physics centre has the same height as on the other axles.

## A new type number on a chrome badge from existing glyphs
- In the TGS packs the chassis configuration switches the tonnage group (`badges18`/`badges26`) and the motor configuration
  switches the horsepower badges inside it; the lettering is a chrome relief mesh that is a child of the badge node.
- For a new tonnage (for example 41 t on an 8x8), do not draw new lettering. Split the relief mesh per side into connected
  components, sort them along z, and merge parts that overlap in z into glyphs (0/6/8 have holes). The dot is the lowest
  glyph; its position tells you the reading direction of that side (left and right run opposite ways).
- Take the missing digits from other badges on the same cab (for example the "1" from "18.430") and move them into place.
  Keep the spacing of the old badge and centre the text on its old midpoint.

## Length options on one vehicle: four traps (fixes built, game test pending ❓)
- **Wheels with only `dimensions` need a selectable wheel configuration** 📖: the game generates the tyre variants only from
  selectable base configurations. With `isSelectable="false"`, or when a `dependentConfiguration` index points at the raw base
  entry, the vehicle has no tyres and the log says "No radius/width defined for wheel". Use an explicit
  `filename="$data/shared/wheels/tires/....xml"` there.
- **An `objectChange` on the main component node needs an i3dMapping for that node**, otherwise "Index not found". Neither the XML
  schema nor the TestRunner reports this or the tyre problem; check both with a small script.
- **Baked normal maps when shortening a body:** posts leave an imprint in the wall texture. Moving only the wall's vertices keeps
  the imprint in place while the post moves, so a ghost post appears. Cut the section out and move the rear part with its UVs.
  Flat-coloured previews do not show it; render with the normal map.
- **Body jumps in the shop when switching length:** the game reuses the last settled component position. A body with a high floor
  that tips onto its front end then starts with its rollers in the ground. Set
  `<shopIgnoreLastComponentPositions>true</shopIgnoreLastComponentPositions>` in `storeData`.
  Better (❓ computed, not yet confirmed in game): let both lengths rest on the same ground plane by raising the rollers of the
  short variant with an `objectChange`, and put the resting pose into `shopTranslationOffset` / `shopRotationOffset`
  (positive x rotation = front down). With the flag alone the body drops from level again on every switch.
- **Gap between fill plane and side walls** (❓): measure the fill volume mesh against the inner wall at several heights, also near
  the floor. Put it about 2 mm behind the wall surface, set `maxSurfaceDistanceError="0.01"` (default 0.05 m) and move the
  `deformNode` nodes and their animation with it, because the game looks up the edge by their x/z position.
- **PTO `outputNode` must be the i3dMapping id**, not the node name in the i3d; otherwise "Index not found" and no PTO shaft.
  The XML schema and the TestRunner do not report this.

### Springs that are too soft: no grip when loaded (Dec 2026)
- ❓ Computed after an in-game report (loaded truck barely driveable), fix not yet confirmed in game: the largest spring force per wheel is `spring`·10 kN/m × `suspTravel`. If the wheel load is higher, the bump stop carries the rest, and that part probably adds neither tyre grip nor roll stiffness. Check the loaded case: sum of spring forces × `frictionScale` / axle load should reach about 0.6–0.9 g. Follow-up: about 2.4 t of spring capacity per rear wheel was still too little in game (needed 6–7 t; the rear sank into the ground). Aim for capacity ≥ 1.5 × the loaded wheel load; base-game trucks have about 5.6–22 t per rear wheel. With a linear spring this conflicts with long droop when empty.
- ✅ Two-stage suspension without Lua (confirmed in game): add a second, invisible `<wheel><physics radius width …/></wheel>` (no `filename`/`dimensions`) at the same spot as each rear wheel. The visible wheel gets a soft spring with long droop (carries the empty truck), the invisible one a stiff spring with almost no droop (engages only under load). Base-game implements use physics-only wheels too 📖. Give it its own `repr` node (the game moves `repr` with the suspension; for steered axles copy the branch down to `driveNode`), repeat per-configuration `translationActive` object changes for the new nodes, and append the wheels at the end of `<wheels>` so `wheelIndex`/`rotCenterWheel` stay valid. Keep the soft wheel's damper low or it drops too slowly.
- Trade-off: soft springs keep every wheel of an empty multi-axle truck on the ground over kerbs, stiff springs carry the payload.

### Modelled bolts to base-game decals, sharing parts between variants (Dec 2026)
- ❓ Replacing modelled bolts with base-game bolt decals (in-game test pending): copy the bolt's own material, set `alphaBlending="true"` and variation `vmaskUV2`, and point Texture/Normalmap at `$data/shared/assets/assetLibraryDecals_*`. Colour and vmask stay, so painted bolts work too. Use UV2 = the old bolt's vmask texel. About 30 triangles per bolt become 2.
- Same part in two variants, only moved: keep one shape and use `translationActive` per configuration instead of toggling two copies. Look for this before simplifying meshes; it saves far more triangles and changes nothing visually.
- Subsets with 0 triangles may vanish when a shape is rewritten; remove the matching `materialSlotName` entry from the vehicle XML.

### Two-stage suspension on trailers and inherited wheel configurations (Dec 2026)
- ✅ (base-game files, e.g. Horsch Avatar) When a wheel configuration inherits via `baseConfig` and the base has invisible support wheels, list one empty `<wheel/>` per support wheel in the derived configuration. A derived configuration with more `<wheel>` entries than visible base wheels would override the support wheels.
- ✅ Tuning (computed, then confirmed in game): soft spring = empty wheel load / droop; hard spring keeps the old loaded height and engages about 2 mm below the empty position. For a tandem guided by the hitch, distribute the load by moments about the hitch, not by averaging.
- Steered rear axles need `<steeringAxle>` on the support wheel too. On trucks only the soft wheel is driven, so computed traction when loaded drops to less than half.
- Triangle counts in the GIANTS TestRunner are per node: a shared `shapeId` shrinks the file and memory, not the count. To lower the count, keep one node and move it per configuration.

### Copying a small skinned part (e.g. a chain) to another vehicle (Dec 2026)
- Merged meshes with single blend weights store vertices in the space of their bone; regular skinned shapes store them in the space of their own node. Account for this when searching for parts by position.
- Copy the shape unchanged, list the matching target nodes in `skinBindNodeIds` in the same order, and put the offset in the node's `translation`. Do not parent it to a group that a configuration hides (such as the cover).

### Lossless triangle cleanup: pitfalls (Dec 2026)
- Hidden-face tests by ray casting need many directions: with 128 per sample point about 9 % of the "hidden" triangles were still visible through narrow gaps; re-check candidates with about 2048.
- Treat triangles as duplicates only if positions, winding, UVs and normals all match.
- Two variants of a part (tandem/tridem) often share most triangles in place. Store the common ones in one always-visible node and keep only the differences per variant.
- Cycles shades coincident duplicate faces differently from a single face, so compare before/after renders against a version with only the duplicates removed.

### Parts vanish depending on the view angle (Dec 2026, in-game confirmation pending)
- Merged skinned meshes with one bone per vertex store vertices in bone space. A bounding sphere computed from those raw positions is too small or misplaced, so outlying parts such as a drawbar get culled. Compute it from the rest pose and add a margin for moving parts.
- Alpha-blended needles in front of an alpha-blended gauge decal are sorted by camera distance and may disappear. Make both the needles and the gauge face opaque, and remove `decalLayer` from the face. With only the needles opaque they vanished completely in game: the decal is drawn later and covers anything just a few millimetres in front of it (final state pending in-game confirmation).
- Shortening a body by scaling also squashes 45-degree mitres; re-set the strip ends afterwards.

### Tyre choice combined with a length option, tape and large logos (Dec 2026, in-game confirmation pending)
- If a length option selects the wheel configuration, the player cannot choose tyres. Reverse it: make selectable wheel options "length + tyre" (`filename`, `brand`, price, `<size>`) that set the non-selectable length through `dependentConfiguration`.
- Reflective tape on existing geometry: sample the tape path onto the front-most visible surface, emit one quad per planar run and parent it to the part that was hit, so it moves with doors and length variants. Sample each length in its real pose.
- Logo on corrugated walls: clip the wall triangles to a rectangle, offset them by 3 mm and project UVs from the side.
- Upscaling a small logo leaves wavy slanted edges. Redraw the letters from a matching font, placed on the letter boxes of the original.

## Lights, license plate and beacons as options on implements
Checked against the game schema and GIANTS TestRunner, not yet confirmed in game.
- `type="implement"` already includes the `lights` and `licensePlates` specializations (all types: `<game>/sdk/xmlDoku/vehicleTypes.xml`).
- **Shared lamps with a size option:** create the link nodes once, move them per size with `translationActive`, and toggle their *parent* groups. Never hide a `sharedLight` link node itself.
- **License plate:** no custom configuration needed, the game's own plate selection includes "none". `<licensePlates defaultPlacement="NONE|BOTH|BACK_ONLY">` sets the default; an `<objectChange>` inside `<licensePlate>` toggles the holder with the plate.
- **Beacons:** `<lights><beaconLightConfigurations>` takes `<beaconLight>` and `<objectChange>` per option, so lamps are only loaded when chosen.
- **Strobes as a second, independent choice:** list them as fixed `<beaconLights>` and let a `designN` configuration toggle only their *parent* group, instead of multiplying beacon entries. They follow the normal beacon key. Flat LED strobe: `lizard/beaconLight18` (120 × 35 × 12 mm, faces local +y, `variationName="BLINK"`); LED beacon: `lizard/beaconLight10` (`BLINK` only). Use `useRealLights="false"` on extra strobes. ❓ Not yet confirmed in game.
- **Rear lamps** (`lizard/rearLightNN_left|right`): the glass faces local +y, so use `rotation="-90 0 0"` at the rear; left is +x. Add `light lightTypes="0"`, `brakeLight` and `turnLightLeft/Right` under `realLights/high`.

## Surface finishes inside the colour choice
- **Load order:** `<material>` directly below `<designColorConfigurations>` is applied in `onPostLoad`; `<material>` inside a single configuration entry (any configuration type) is applied later in `onLoadFinished`, in alphabetical order of the configuration names. An entry therefore always wins over the colour choice. 📖
- **Offer concrete, rust, wood etc. as colour entries:** keep `materialTemplateUseColorOnly="true"` on the top-level `<material>` and add `<designColorConfiguration name="…" color="1.45 1.45 1.45" uiColor="0.4 0.39 0.37"><material materialSlotName="body_mat"><detail diffuse="…" normal="…" specular="…"/></material></designColorConfiguration>`. `color` multiplies the detail diffuse map, `uiColor` is the swatch in the shop. Other slots can be fixed in the same entry (e.g. brackets stay black). Schema-checked, ❓ not yet confirmed in game.
- **Base-game concrete maps** that match the vehicle shader channels (R smoothness, G AO, B metalness): `data/maps/mapUS/textures/concrete_*`, `data/maps/mapEU/textures/concreteGeneric_*`, `concreteGenericEroded_*`. Maps below `textures/terrain/` use a different normal format.
- **Licence plate holders:** centre them first, otherwise align them with an existing panel or edge, without overhang; build the holder as a closed box reaching into the surface. Two thin spacer strips look like a floating plate, above all on curved bodies.
- **Lettering as mesh:** triangulate font outlines, project them onto the surface by ray casting, keep about 5.5 mm distance against z-fighting, disable shadow casting, use one own material slot and set the colour per configuration.
- **Opening lid without a script** (from the game source, not yet confirmed in game): use the `foldable` specialization, with `foldingConfigurations` as the shop choice, and `externalVehicleControl` with a trigger and `<function name="folding"/>` to open it on foot. The `implement` type already has `foldable`; do not declare your own type for it. `allowUnfoldingByAI="false"` keeps AI helpers from opening it. The combined "turn everything on" key still unfolds it.
- **Hidden-face removal:** a large triangle that is covered except for a narrow visible rim may be removed as a whole and leave a hole. Extend the cover exactly to the edge, then cast rays from all sides and look for visible back faces.
- **GIANTS Icon Generator:** expand the mod node before "Select All", otherwise it reports "Select at least one item to render!".

## Electric hose to the tractor only when a consumer is fitted (read from source, not tested in game yet)
- `connectionHoses` has no buyable option of its own. The game picks `connectionHoseConfigurations/connectionHoseConfiguration(n)` from `connectionHoseConfigId` on the active `inputAttacherJointConfiguration` (default 1).
- **OR across several options:** use two `inputAttacherJointConfiguration` entries with `isSelectable="false"`, the second with `connectionHoseConfigId="2"`. Every "on" option gets `<dependentConfiguration name="inputAttacherJoint" index="2"/>`; "off" options declare nothing, because conflicting entries are applied in undefined order. An `objectChange` in the same entries shows the junction box together with the hose.
- If the sizes used `inputAttacherJoint` before, let the size option move one attacher node with `objectChange translationActive` instead; this runs before `Attachable` reads the node.
- A hose on a hidden node still connects and its plug on the tractor stays visible, so leave the hose out instead of hiding it. `socket="electric"` adds the socket model; the node's z axis points toward the tractor.
- **A part that depends on two options:** nest two nodes and let each option switch one of them.
- `implement` already has the `foldable` specialization. A custom type that adds it again logs `Specialization 'foldable' already exists`.
- Do not alter the ModHub icon background (no brightening or tinting).

## Custom beacon or strobe light with a different glass colour
- `<beaconLight filename>` can point to an XML inside the mod; the i3d path in that XML is resolved against the mod folder too (from the game script, not yet tested in game).
- The glass colour is `colorScale` in the glass material (base game orange: `1 0.25 0`). Clear glass with orange light: `beaconLight10`, `16`, `18`, `19`; orange glass: `01`-`09`, `11`-`15`, `17`.
- With selectable attachments, check every combination and size for intersections, including moving parts such as lids.

## Truck PTO driveline and per-hitch PTO outputs
- 📖 PTO outputs per hitch option: `powerTakeOffs/powerTakeOffConfigurations/powerTakeOffConfiguration(n)/output`, selected by `powerTakeOffConfigId` on the `attacherJointConfiguration`. Name the joints with `attacherJointNodes` instead of `attacherJointIndices`, so options with fewer joints do not need index bookkeeping (base game example: Case IH Puma).
- Driveline over a tandem axle: a joint pair at every cross member, level intermediate shafts between them, and only the last shaft drops to the hitch plate.
- The part above the rear axle that looks like a PTO bearing on the FS22 MAN TGS is the upper V-link of the axle; the shaft passes through its opening. Check the original from the side and from above before removing parts.
- Encrypted `.shapes` bytes can contain a short marker string such as `C2PA` by chance. Changing the shape order and writing the file again removes it.

## Vehicle sizes with sliding bones instead of duplicate meshes
- ❓ A merged mesh has one bone per vertex. Move all parts of a zone (axle, rear end) to a new node, append its id to `skinBindNodeIds`, and make each size option an `objectChange` with `translationActive` per zone. No duplicate geometry is needed. (Built and checked offline, not yet tested in game.)
- 🔎 In the base-game merged mesh that was checked, no triangle spans two bones. Put stretched beams into a separate weighted skin (four weights, like the hoses).
- 🔎 The shape header differs: merged meshes store points in bone space (high option bit `0x80000000`), weighted skins in bind pose (bit off). Change it when converting one into the other.
- 📖 `maxMass` per option exists only on `base/componentConfigurations/componentConfiguration`, not on `designConfiguration`.

## Building trailer connection hoses from scratch (not yet confirmed in game)
- `connectionHoses/hose` on the trailer: `node` is the hose start (z towards the tractor), `adapterNode` is where the detached plug sits, and an `objectChange` hides your own parked hose while attached. The game supplies plug and connecting hose.
- Detached plugs in `connectors.i3d` (`linkableConnectors`) extend along +z, **except `electric`, which extends along +y**, so rotate its adapter node differently (hanging plug: 90|0|0, electric 0|0|180). Widths: air 67 mm, hydraulic and electric 46 mm; space the holder accordingly.
- Give new pipes their own materials with `default_normal`/`default_vmask`; the vehicle's own normal/vmask UVs do not fit new geometry.
- Check routes numerically: sample the vehicle surface as points and query a KD-tree along each pipe, once per length variant.

## Hoses on a truck with several chassis variants
- Split the run in three: parent the end pieces to nodes the XML already moves per chassis (socket plate, valve block) and build only the straight middle piece per frame length, toggled with `objectChange` in every `wheelConfiguration`.
- Find the free channel first: project all visible triangles along the frame onto the cross-section and print the clearance as a grid. Check every chassis and cab variant, not just one.
- When a tank is stretched, move its brackets and cap only in the variants whose tank mesh was really stretched.

## Hydraulic pipes on moving arms
- Use rigid pipe pieces parented to each moving part and split them only at swivel rings centred on the joint axis. No skinning or hose scripts needed, and it fits in every pose.
- Check clearance over the whole motion, not just at rest: apply the animation end values to the nodes, aim the cylinder at its `referencePoint`, and measure in about 25 poses. Paths that are clear at rest can still collide while the arm folds.

## Reusing base-game brake and axle parts
- Brake drums are usually unnamed components inside a vehicle's main mesh. Search by shape instead (round, 0.3-0.5 m diameter, near the wheel axis). Fliegl varioV2 has a complete set: drum, camshaft, slack adjuster and brake chamber.
- Parent the drum to the wheel node so it spins and steers; keep camshaft and chamber on the axle body.
- Copy the material and reference its textures through `$data` instead of shipping copies. When mirroring, flip x of positions, normals and tangents, plus tangent w and triangle winding.

## Height-adjustable drawbars and extra cab screens
- Parent the `attacherJoint` to the drawbar node and use a `movingTool` with `<inputAttacherJoint value="true"/>` plus a `dependentPart` per cylinder. For cylinders pointing straight down, rotate both the cylinder node and its reference node by `90 0 0`, otherwise the roll is undefined.
- Level ride out of the box: set the start angle per wheel configuration with `<objectChange node="drawbar" movingToolStartRotActive="..."/>`, calculated from springs, initial compression, mass and centre of mass. Leave out wheels that carry no load. Hitch height on the truck changes with the tyres too, so correct it per wheel configuration.
- Cab screen without scripts: two pages in one texture, the second quad 1 mm in front, `displayType="VISIBILITY"` with a dashboard group using `attacherJointNodes`. `groups` accepts several names, all of which must be active. The currently selected implement is not available to XML dashboards.
- Base-game screens that come with a mounting arm: Volvo L180H/L200H `copilotDisplay`, Valtra S `aPillarDisplay`, Volvo EC250DL `kollerP60Display`.
