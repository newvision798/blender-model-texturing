---
name: blender-model-texturing
description: "Automated 3D model texturing via Blender MCP. Given raw OBJ models, PNG texture files, and an optional reference image, this skill imports models into Blender, intelligently matches textures to model parts, creates PBR materials, and produces a final .blend file. Triggers on: 贴图, 上色, texturing, apply texture, 给模型贴图, 模型上色, material assignment, paint model, or when the user provides OBJ + PNG files and asks to texture them in Blender."
---

# 🎨 Blender Model Texturing Skill

Automatically import raw 3D models (OBJ) into Blender, match PNG textures to the correct model parts, create physically-based materials, and produce a production-ready `.blend` file.

## 🎯 Objective

Transform untextured OBJ models into fully-textured, material-applied 3D scenes in Blender by:
1. Scanning and classifying all resource files (models + textures)
2. Analyzing model geometry to identify parts (armor, body, eyes, hair, etc.)
3. Intelligently matching textures to models using filename semantics and spatial clustering
4. Applying PBR materials with appropriate presets per part type
5. Verifying results against an optional reference image

## 📋 Prerequisites

- **Blender MCP Server** must be running and connected
- User provides a folder containing:
  - `*.obj` model files
  - `*.png` or `*.jpg` texture files
  - (Optional) A reference/preview image showing the desired final result

## 🛠️ Workflow

Execute these 5 phases **in strict order**. Do NOT skip phases.

---

### Phase 1: 📂 SCAN — Resource Discovery

**Goal**: Identify and classify all files in the user's folder.

1. Use `list_dir` to scan the provided folder path.
2. Classify files into categories:
   - **Models**: `*.obj`, `*.fbx`, `*.gltf`, `*.glb`
   - **Textures**: `*.png`, `*.jpg`, `*.jpeg`, `*.tga`, `*.bmp`
   - **References**: Files with `preview`, `reference`, `效果图`, `ref` in name, or user-specified
   - **Auxiliary**: `*.mtl`, `*.blend` (existing projects)
3. Present a **Resource Inventory Table** to the user:

```
📂 Resource Inventory
─────────────────────────
Models (9):  model_0.obj, model_1.obj, ...
Textures (6): MU ARMADURA.png, MU CUERPO.png, ...
Reference: preview.png (if found)
```

4. Ask user to confirm or correct the classification. If the user has already described the files, proceed directly.

---

### Phase 2: 🔍 ANALYZE — Model Geometry Analysis

**Goal**: Import all models and extract metadata for intelligent matching.

1. **Clear the Blender scene** first:
```python
import bpy
bpy.ops.object.select_all(action='SELECT')
bpy.ops.object.delete()
```

2. **Import all OBJ files** using the Blender MCP `execute_blender_code` tool:
```python
import bpy, os
folder = r"<USER_FOLDER_PATH>"
for f in sorted(os.listdir(folder)):
    if f.lower().endswith('.obj'):
        try:
            bpy.ops.wm.obj_import(filepath=os.path.join(folder, f))
        except:
            bpy.ops.import_scene.obj(filepath=os.path.join(folder, f))
```

2.5. **Recalculate normals** for all imported meshes (prevents black-face rendering from flipped normals):
```python
import bpy
for obj in bpy.data.objects:
    if obj.type == 'MESH':
        bpy.context.view_layer.objects.active = obj
        bpy.ops.object.mode_set(mode='EDIT')
        bpy.ops.mesh.select_all(action='SELECT')
        bpy.ops.mesh.normals_make_consistent(inside=False)
        bpy.ops.object.mode_set(mode='OBJECT')
```

> ⚠️ **MANDATORY**: This step MUST be executed immediately after import. OBJ files frequently have inconsistent normals which cause mesh faces to render completely black in Material Preview mode.

3. **Collect metadata** for each imported mesh object:
   - **Vertex count** (complexity indicator)
   - **Bounding box dimensions** (size indicator)
   - **Spatial center position** (for grouping by character)
   - **UV layer presence** (required for texturing)

```python
import bpy
from mathutils import Vector

for obj in bpy.data.objects:
    if obj.type == 'MESH' and len(obj.data.vertices) > 0:
        center = sum((obj.matrix_world @ v.co for v in obj.data.vertices), Vector((0,0,0))) / len(obj.data.vertices)
        dims = obj.dimensions
        uv = len(obj.data.uv_layers) > 0
        print(f"{obj.name} | Verts:{len(obj.data.vertices)} | Dims:({dims.x:.2f},{dims.y:.2f},{dims.z:.2f}) | Center:({center.x:.2f},{center.y:.2f},{center.z:.2f}) | UV:{uv}")
```

4. **Spatial Clustering**: Group models by X-axis position. If the gap between two clusters exceeds **2.0 units**, they belong to different characters/groups.

5. Present the **Model Analysis Table**:

```
🔍 Model Analysis
──────────────────
Group A (center X ≈ 1.5):
  model_0: 2155 verts, medium → Body candidate
  model_1: 12660 verts, largest → Armor candidate
  model_2: 84 verts, smallest → Eyes candidate
  model_3: 626 verts, small → Hair/Cape candidate
  model_4: 271 verts, small → Accessory candidate

Group B (center X ≈ 5.0):
  model_5: 11630 verts, largest → Armor candidate
  model_6: 1962 verts, medium → Body candidate
  model_7: 20 verts, smallest → Eyes candidate
  model_8: 194 verts, small → Accessory candidate
```

---

### Phase 3: 🧩 MATCH — Intelligent Texture-to-Model Mapping

**Goal**: Determine which texture goes on which model.

#### Step 3.1: Parse Texture Filenames

Read `resources/texture_keywords.json` from this skill's directory. For each texture file, extract:
- **Character prefix**: e.g., `MU`, `TAURO` (the first word before a space or underscore)
- **Part type keyword**: Match remaining words against the keyword database

**Keyword matching rules** (case-insensitive):
| Keyword Pattern | Part Type |
|----------------|-----------|
| `armadura`, `armor`, `armour`, `铠甲`, `圣衣` | 🛡️ Armor |
| `cuerpo`, `body`, `skin`, `身体`, `肌肤` | 🧍 Body |
| `ojo`, `ojos`, `eye`, `eyes`, `眼睛`, `目` | 👁️ Eyes |
| `pelo`, `hair`, `头发`, `髪` | 💇 Hair |
| `capa`, `cape`, `cloak`, `披风` | 🧣 Cape |
| `pantalon`, `pants`, `trousers`, `裤子`, `ズボン` | 👖 Pants |

#### Step 3.2: Match Character Prefix to Model Group

- Map texture prefixes to model groups by finding the prefix that appears in multiple textures (e.g., `MU` appears in 3 textures → assign to Group A)
- If multiple character groups exist, sort by spatial position (leftmost group = first prefix alphabetically, or by order of appearance)

#### Step 3.3: Validate Texture Sizes

Before assigning textures, check the resolution of each texture file:

```python
import bpy, os
folder = r"<USER_FOLDER_PATH>"
for f in os.listdir(folder):
    if f.lower().endswith(('.png', '.jpg', '.jpeg')):
        img = bpy.data.images.load(os.path.join(folder, f))
        w, h = img.size
        print(f"{f}: {w}x{h} {'⚠️ SMALL' if w < 512 or h < 512 else '✅ OK'}")
```

> ⚠️ **TEXTURE SIZE RULE**: Textures smaller than **512×512** are likely simple color fills (e.g., solid-color pants, belts). They MUST NOT be assigned to body/skin parts. If a small texture is the only option for a model, prefer assigning the **Body/CUERPO** texture as fallback instead.

#### Step 3.4: Assign Textures to Models Within Each Group

Use these heuristics **in priority order**:

1. **Part type from keyword** + **vertex count heuristics**:
   - Armor textures → model with **most vertices** in the group (usually the largest, most detailed mesh)
   - Eyes textures → model with **fewest vertices** in the group (eyes are simple geometry)
   - Body textures → model with **medium vertices** (body/skin mesh)
   - Pants textures → model with matching vertex count (small-medium, below body)
   - Remaining unmatched models → assign **Body** texture as fallback

2. **Multi-assignment rule**: If a group has more models than textures, multiple models may share the same texture. Apply Body texture to unmatched models (they're likely hair, accessories, or sub-parts of the body).

3. **Small texture guard**: If a texture is < 512×512, it MUST only be assigned to the specific part it was designed for (identified by keyword). Never use a small texture as a fallback for unmatched models — always prefer the Body/CUERPO texture instead.

#### Step 3.5: Present Mapping for Confirmation

```
🧩 Proposed Texture Mapping
────────────────────────────
Group "MU" (白羊座 穆):
  model_1 (12660v) ← MU ARMADURA.png  [🛡️ Armor]
  model_0 (2155v)  ← MU CUERPO.png    [🧍 Body]
  model_3 (626v)   ← MU CUERPO.png    [🧍 Body/Hair]
  model_4 (271v)   ← MU CUERPO.png    [🧍 Body/Acc]
  model_2 (84v)    ← MU OJO.png       [👁️ Eyes]

Group "TAURO" (金牛座):
  model_5 (11630v) ← TAURO ARMADURA.png [🛡️ Armor]
  model_6 (1962v)  ← TAURO CUERPO.png   [🧍 Body]
  model_8 (194v)   ← TAURO CUERPO.png   [🧍 Body/Acc]
  model_7 (20v)    ← TAURO OJOS.png     [👁️ Eyes]

Texture Size Warnings:
  ⚠️ TAURO PANTALON.png (256x64) — small texture, restricted to pants-only assignment

✅ Proceed with this mapping? (or specify corrections)
```

**IMPORTANT**: Always show the mapping and ask for confirmation before proceeding. If the user says "ok", "继续", "proceed", or similar, move to Phase 4.

---

### Phase 4: 🎨 APPLY — Material Creation & Assignment

**Goal**: Create PBR materials and assign them to models.

#### Step 4.1: Read Material Presets

Load `resources/material_presets.json` from this skill's directory. Use the preset matching the part type identified in Phase 3.

#### Step 4.2: Create Materials

For each unique (texture_file, part_type) combination, create one Principled BSDF material:

```python
import bpy, os

def create_pbr_material(name, texture_path, preset):
    """Create a PBR material with the given texture and preset values."""
    mat = bpy.data.materials.new(name=name)
    mat.use_nodes = True
    nodes = mat.node_tree.nodes
    links = mat.node_tree.links
    
    # Clear defaults
    for n in nodes:
        nodes.remove(n)
    
    # Create node chain: TexImage → Principled BSDF → Output
    output = nodes.new('ShaderNodeOutputMaterial')
    output.location = (400, 0)
    
    bsdf = nodes.new('ShaderNodeBsdfPrincipled')
    bsdf.location = (0, 0)
    
    tex = nodes.new('ShaderNodeTexImage')
    tex.location = (-400, 0)
    tex.image = bpy.data.images.load(texture_path)
    
    # Apply preset values
    bsdf.inputs['Metallic'].default_value = preset['metallic']
    bsdf.inputs['Roughness'].default_value = preset['roughness']
    bsdf.inputs['Specular IOR Level'].default_value = preset['specular']
    
    # Connect base color
    links.new(tex.outputs['Color'], bsdf.inputs['Base Color'])
    links.new(bsdf.outputs['BSDF'], output.inputs['Surface'])
    
    # Handle alpha transparency
    if preset.get('alpha_mode'):
        links.new(tex.outputs['Alpha'], bsdf.inputs['Alpha'])
        mat.blend_method = preset['alpha_mode']
        mat.shadow_method = preset['alpha_mode']
    
    return mat
```

#### Step 4.3: Assign Materials to Models

```python
for obj_name, (mat, part_type) in mapping.items():
    obj = bpy.data.objects[obj_name]
    if not obj.data.materials:
        obj.data.materials.append(mat)
    else:
        obj.data.materials[0] = mat
```

#### Step 4.4: Setup Lighting

Add proper lighting for material preview:

```python
import bpy, math

# Sun light (main)
sun_data = bpy.data.lights.new("Sun_Main", 'SUN')
sun_data.energy = 8.0
sun_obj = bpy.data.objects.new("Sun_Main", sun_data)
bpy.context.collection.objects.link(sun_obj)
sun_obj.rotation_euler = (math.radians(50), 0, math.radians(30))

# Fill light
fill_data = bpy.data.lights.new("Fill_Light", 'POINT')
fill_data.energy = 1500
fill_obj = bpy.data.objects.new("Fill_Light", fill_data)
bpy.context.collection.objects.link(fill_obj)
fill_obj.location = (-5, -5, 5)

# Exposure adjustment
bpy.context.scene.view_settings.exposure = 0.8
```

#### Step 4.5: Switch Viewport to Material Preview

```python
for area in bpy.context.screen.areas:
    if area.type == 'VIEW_3D':
        for space in area.spaces:
            if space.type == 'VIEW_3D':
                space.shading.type = 'MATERIAL'
```

---

### Phase 5: ✅ VERIFY — Screenshot & Save

**Goal**: Verify the result and save the project.

1. **Capture viewport screenshot** using `get_viewport_screenshot` tool
2. **Present to user** for review
3. **If reference image was provided**: Show side-by-side comparison and note any differences
4. **Ask for adjustments**: 
   - "亮度合适吗？" (Is the brightness ok?)
   - "贴图匹配正确吗？" (Are the texture mappings correct?)
   - "需要调整金属感/粗糙度吗？" (Need to adjust metallic/roughness?)
5. **Save as .blend file**:

```python
import bpy, os
save_path = os.path.join(folder, "Textured_v1.blend")
bpy.ops.wm.save_as_mainfile(filepath=save_path)
```

---

## ⚠️ Rules & Edge Cases

### Material Assignment Rules
- **Never leave a mesh without materials** — always apply at least the `default` preset
- **Armor/metallic parts** MUST have `Metallic = 1.0` for physically correct rendering
- **Eyes and hair** MUST have alpha transparency enabled (`HASHED` blend mode)
- **Do NOT change model positions/spacing** unless the user explicitly asks

### Scene Management Rules  
- **Do NOT add ground planes** unless the user asks for them
- **Do NOT modify model scale or rotation** beyond what's needed to orient them upright (if they import sideways, apply a 90° X rotation)
- **Preserve the original spatial arrangement** of models at all times

### Lighting Rules
- Default lighting should make models clearly visible (not too dark, not washed out)
- Use `Exposure = 0.5~1.0` if the scene appears dark
- Sun energy range: `5~10`, adjust based on viewport feedback

### File Naming Convention
- Save files as `<FolderName>_Textured_v<N>.blend`
- Increment version number if the user asks for re-saves

### Batch Mode
If the user provides multiple character folders, process them one by one:
1. Complete one character fully (all 5 phases)
2. Then proceed to the next
3. Do NOT mix models from different character folders

## 🔧 Troubleshooting

| Problem | Solution |
|---------|----------|
| Models import sideways/lying down | Apply `rotation_euler[0] = math.radians(90)` then `bpy.ops.object.transform_apply(rotation=True)` |
| Textures appear black | Check image path exists, verify UV layers are present |
| **Mesh faces render black (flipped normals)** | **Run `bpy.ops.mesh.normals_make_consistent(inside=False)` in Edit mode for each mesh. This is mandatory after OBJ import — see Phase 2 step 2.5** |
| Scene too dark | Increase Sun energy, add Fill light, boost Exposure |
| Alpha not working | Ensure `blend_method = 'HASHED'` and Alpha output is connected |
| OBJ import fails with one API | Try both `bpy.ops.wm.obj_import()` and `bpy.ops.import_scene.obj()` |
| No UV layers on mesh | Warn user — textures will not map correctly without UVs; suggest auto-UV unwrap |
| **Small texture (< 512×512) on body parts** | **Never assign tiny textures (e.g., PANTALON 256×64) to body/skin models. Use Body/CUERPO texture as fallback — see Phase 3 step 3.3** |

## 📚 Reference

- Material presets: `resources/material_presets.json`
- Texture keywords (multi-language): `resources/texture_keywords.json`
- Example case study: `examples/saint_seiya_mapping.md`
