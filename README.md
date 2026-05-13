**English** | [中文](README_CN.md)

# 🎨 Blender Model Texturing

> An AI agent skill that automatically imports raw 3D models (OBJ), intelligently matches PNG textures to model parts, creates PBR materials, and produces production-ready `.blend` files — all through Blender MCP.

<p align="center">
  <img src="doc/images/before_after.png" alt="Before & After" width="800">
</p>

## ✨ Features

- **Smart Texture Matching** — Automatically maps textures to models using filename semantics, spatial clustering, and geometry analysis
- **Multi-Language Support** — Recognizes part names in English, Spanish, Chinese, Japanese, French, and Italian
- **PBR Material Presets** — 6 built-in physically-based presets (metallic armor, skin, eyes, hair, cloth, default)
- **Spatial Clustering** — Automatically groups models by character based on 3D positions
- **5-Phase Workflow** — Scan → Analyze → Match → Apply → Verify
- **Non-Destructive** — Never changes model spacing, scale, or positions unless explicitly asked

## 📦 Installation

### As a Gemini Agent Skill

Copy this folder into your project's `.agents/skills/` directory:

```bash
# Clone the repo
git clone https://github.com/<your-username>/blender-model-texturing.git

# Copy to your project
cp -r blender-model-texturing /path/to/your/project/.agents/skills/
```

### Prerequisites

| Requirement | Version |
|-------------|---------|
| [Blender](https://www.blender.org/) | 3.x or 4.x |
| [Blender MCP Server](https://github.com/ahujamoh/blender-mcp) | Latest |
| AI Agent with MCP support | Gemini / Claude / etc. |

## 🚀 Quick Start

1. Prepare a folder with your OBJ models and PNG textures:

```
📂 my-character/
├── model_0.obj
├── model_1.obj
├── character_armor.png
├── character_body.png
└── character_eyes.png
```

2. Make sure Blender is open and the MCP server is connected.

3. Tell the AI agent:

```
Help me texture the models in d:\models\my-character\
```

4. The skill will automatically:
   - Import all models into Blender
   - Analyze geometry (vertex count, dimensions, positions)
   - Match textures to the correct model parts
   - Create PBR materials with appropriate presets
   - Save as a `.blend` file

## 📝 Texture Naming Convention

The skill uses filename keywords to identify texture types:

| Part Type | Supported Keywords |
|-----------|-------------------|
| 🛡️ Armor | `armor`, `armour`, `armadura`, `铠甲`, `圣衣`, `鎧` |
| 🧍 Body | `body`, `skin`, `cuerpo`, `身体`, `肌肤` |
| 👁️ Eyes | `eye`, `eyes`, `ojo`, `ojos`, `眼睛`, `目` |
| 💇 Hair | `hair`, `pelo`, `cabello`, `头发`, `髪` |
| 🧣 Cape | `cape`, `cloak`, `capa`, `披风`, `マント` |
| 👖 Pants | `pants`, `pantalon`, `trousers`, `裤子`, `ズボン` |

**Format**: `[CharacterName] [PartKeyword].png`

Example: `MU ARMADURA.png` → Character "MU", Part "Armor"

## 🎨 Material Presets

| Preset | Metallic | Roughness | Special |
|--------|----------|-----------|---------|
| `metallic_armor` | 1.0 | 0.12 | Clearcoat 0.3 |
| `skin` | 0.0 | 0.55 | Subsurface 0.1 |
| `eyes` | 0.0 | 0.30 | Alpha HASHED, Clearcoat 0.5 |
| `hair` | 0.0 | 0.45 | Alpha HASHED |
| `cloth` | 0.0 | 0.70 | Subsurface 0.05 |
| `default` | 0.0 | 0.50 | — |

## 📂 Project Structure

```
blender-model-texturing/
├── SKILL.md                    # Core AI instructions (5-phase workflow)
├── README.md                   # This file
├── README_CN.md                # 中文说明
├── LICENSE                     # MIT License
├── doc/
│   └── usage-guide.md          # Detailed user guide
├── resources/
│   ├── material_presets.json   # PBR material configurations
│   └── texture_keywords.json  # Multi-language keyword mappings
└── examples/
    └── saint_seiya_mapping.md  # Real-world case study
```

## 🏛️ Case Study: Saint Seiya

This skill was battle-tested with Saint Seiya (Knights of the Zodiac) character models:

- **Aries Mu** — 5 model parts + 3 textures (Armor, Body, Eyes)
- **Taurus Aldebaran** — 4 model parts + 3 textures (Armor, Body, Eyes)

The skill automatically:
1. Grouped 9 models into 2 characters by spatial position
2. Matched 6 textures using Spanish keywords (`ARMADURA`, `CUERPO`, `OJOS`)
3. Applied gold metallic materials to armor, skin materials to bodies
4. Produced a complete `.blend` file in under 2 minutes

See [examples/saint_seiya_mapping.md](examples/saint_seiya_mapping.md) for the full breakdown.

## 🤝 Contributing

Contributions are welcome! Some ideas:

- Add more material presets (glass, gemstone, leather, etc.)
- Expand the keyword database with more languages
- Support additional model formats (FBX, glTF)
- Add automatic UV unwrapping for models without UVs
- Implement reference image color analysis

## 📄 License

[MIT](LICENSE)

---

<p align="center">
  Made with ❤️ for the 3D community
</p>
