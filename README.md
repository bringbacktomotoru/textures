# BringBackTomotoru Textures & 3D Models

Editable PNG textures and Blender-ready 3D models (`.glb` and `.obj`/`.mtl`) for **Tomotoru** (*Hello Kitty Happy Life*). Artists can paint textures, adjust meshes in Blender, and convert them straight back into SakanaGL `.mdl`/`.pm` game assets using `tomotoru-blender` from [`bringbacktomotoru/tools`](https://github.com/bringbacktomotoru/tools).

## Repository layout

| Path | Contents |
| --- | --- |
| `characters/textures/<outfit>/<key>.png` | All **30** character & costume 512×512 RGBA PNG atlases (`default`, `Tshirt_kyaraface`, `Tshirt_simple_blue`, `Tshirt_simple_orange`, `Tshirt_simple_pink`, `Tshirt_simple_purple`). |
| `characters/models/<key>/` | All **11** playable characters: `<key>.glb`, `<key>.obj`, `<key>.mtl`, `<key>.skin.json`, `<key>.png`, plus hand meshes `paR.glb`/`paR.obj` and `paL.glb`/`paL.obj`. |
| `furniture/<id>_<slug>/` | All **25** furniture pieces: `<stem>.glb`, `<stem>.obj`, `<stem>.mtl`, `<stem>.png` (256×256 texture), and `icon_<id>.png` (128×128 icon). |
| `ui/panelmission/` | All Panel Mission 100–102 and `default_piece.png` artwork. |
| `ui/icons/` | `gacha_logo.png`, `letter_danielstamp.png`, and curated character, room, menu, gacha, item, and furniture category icons. |
| `docs/character_uv_guide.png` | Labeled 512×512 character UV atlas template for painting directly in Blender, GIMP, or Krita. |

## Character UV atlas guide

![Character UV guide](docs/character_uv_guide.png)

Use `docs/character_uv_guide.png` as a reference overlay layer when painting character textures. Do **not** paint eyes or mouths onto the head zone — facial features are rendered on a separate morph mesh inside the game engine.

## Editing in Blender

### Option A: `.glb` (recommended)

1. In Blender, choose **File → Import → glTF 2.0 (`.glb/.gltf`)** and pick any `<model>.glb`. Textures and materials are already embedded and wired up.
2. Edit the mesh and/or paint directly on the texture in **Texture Paint** mode.
   - Keep meshes **triangulated** (or quads; the importer fan-triangulates quads automatically) and under 65,535 vertices (`u16` index limit).
   - Keep the original coordinate orientation (`+Y` up, `-Z` front).
3. Export with **File → Export → glTF 2.0 (`.glb/.gltf`)** (format: **glTF Binary (`.glb`)**).

### Option B: `.obj` / `.mtl`

1. In Blender, choose **File → Import → Wavefront (`.obj`)**.
   - `tomotoru-blender` flips `v_obj = 1.0 - v_smdl` on export and flips it back on import, so UVs align with Blender's UV editor automatically.
2. Edit and save the `.png` texture next to the `.obj`/`.mtl`.
3. Export with **File → Export → Wavefront (`.obj`)** (enable **UV Coordinates** and **Normals**).

## Converting back to SakanaGL (`.mdl` / `.pm`)

Install [`bringbacktomotoru/tools`](https://github.com/bringbacktomotoru/tools) (Python 3.10+), then use the `tomotoru-blender` CLI (or `python -m tools.assets.blender_convert`):

### Static furniture mesh

```bash
# From .glb
tomotoru-blender import-glb furniture/8401_orange_country_chair/chair_1.glb \
  out/chair_1.mdl --pm out/chair_1.pm --texture-rel tex/chair_1.png

# From .obj
tomotoru-blender import-obj furniture/8401_orange_country_chair/chair_1.obj \
  out/chair_1.mdl --pm out/chair_1.pm --texture-rel tex/chair_1.png
```

### Skinned character mesh

Pass `--skin <key>.skin.json` so bone names and vertex weights are preserved (uses exact index matching when unmodified, or nearest-vertex transfer if topology/vertex order changed in Blender):

```bash
# From .glb
tomotoru-blender import-glb characters/models/kitty/kitty.glb \
  out/kitty.mdl --pm out/kitty.pm \
  --texture-rel tex/kitty.png \
  --skin characters/models/kitty/kitty.skin.json

# From .obj
tomotoru-blender import-obj characters/models/kitty/kitty.obj \
  out/kitty.mdl --pm out/kitty.pm \
  --texture-rel tex/kitty.png \
  --skin characters/models/kitty/kitty.skin.json
```

### Exporting engine `.mdl` back to Blender

```bash
tomotoru-blender export-glb path/to/model.mdl out/model.glb --texture path/to/tex.png
tomotoru-blender export-obj path/to/model.mdl out/model.obj --texture path/to/tex.png
```

## Contributing edits

- Replace or edit textures at the same resolution (`512×512` for characters, `256×256` for furniture textures, `128×128` for furniture icons) and save as RGBA PNG.
- Keep filenames and UV zone boundaries unchanged so edited assets drop straight into `tools/assets/curated/`.
- See the organization [contributing guidelines](https://github.com/bringbacktomotoru/.github/blob/main/CONTRIBUTING.md) before opening a pull request.
