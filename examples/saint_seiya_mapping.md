# 🏛️ Case Study: Saint Seiya — Aries Mu & Taurus Aldebaran

This documents the real-world texturing session that inspired this skill.

## 📂 Input Files

**Folder**: `01 Aries 02 Tauro (SAINT SEIYA)/`

### Models (9 OBJ files)
| File | Verts | Dims (X,Y,Z) | Center X | Group |
|------|-------|---------------|----------|-------|
| model_0.obj | 2,155 | 1.92 × 0.73 × 2.08 | 1.51 | MU |
| model_1.obj | 12,660 | 2.73 × 1.95 × 5.10 | 1.48 | MU |
| model_2.obj | 84 | 0.25 × 0.04 × 0.06 | 1.49 | MU |
| model_3.obj | 626 | 0.67 × 1.20 × 2.56 | 1.51 | MU |
| model_4.obj | 271 | 0.87 × 0.45 × 1.08 | 1.50 | MU |
| model_5.obj | 11,630 | 4.69 × 2.25 × 6.75 | 5.07 | TAURO |
| model_6.obj | 1,962 | 1.78 × 1.10 × 1.05 | 5.07 | TAURO |
| model_7.obj | 20 | 0.23 × 0.06 × 0.04 | 5.06 | TAURO |
| model_8.obj | 194 | 1.14 × 0.69 × 0.84 | 5.09 | TAURO |

### Textures (6 PNG files)
| File | Character | Part Type | Keyword Match |
|------|-----------|-----------|---------------|
| MU ARMADURA.png | MU | Armor | `armadura` → armor |
| MU CUERPO.png | MU | Body | `cuerpo` → body |
| MU OJO.png | MU | Eyes | `ojo` → eyes |
| TAURO ARMADURA.png | TAURO | Armor | `armadura` → armor |
| TAURO CUERPO.png | TAURO | Body | `cuerpo` → body |
| TAURO OJOS.png | TAURO | Eyes | `ojos` → eyes |

## 🧩 Spatial Clustering

- **Group MU**: Center X ≈ 1.50 (models 0-4)
- **Group TAURO**: Center X ≈ 5.07 (models 5-8)
- **Gap**: 5.07 - 1.50 = 3.57 units → exceeds 2.0 threshold → 2 separate characters confirmed

## 🎯 Final Mapping

### Group MU (Aries — 白羊座 穆)
| Model | Verts | Assignment | Material Preset | Rationale |
|-------|-------|------------|-----------------|-----------|
| model_1 | 12,660 | MU ARMADURA.png | `metallic_armor` | Highest vertex count → main armor mesh |
| model_0 | 2,155 | MU CUERPO.png | `skin` | Medium count → body/skin |
| model_3 | 626 | MU CUERPO.png | `skin` | Sub-part (hair/cape region) |
| model_4 | 271 | MU CUERPO.png | `skin` | Small accessory |
| model_2 | 84 | MU OJO.png | `eyes` | Lowest count → eyes |

### Group TAURO (Taurus — 金牛座 阿鲁迪巴)
| Model | Verts | Assignment | Material Preset | Rationale |
|-------|-------|------------|-----------------|-----------|
| model_5 | 11,630 | TAURO ARMADURA.png | `metallic_armor` | Highest vertex count → main armor mesh |
| model_6 | 1,962 | TAURO CUERPO.png | `skin` | Medium count → body/skin |
| model_8 | 194 | TAURO CUERPO.png | `skin` | Small accessory |
| model_7 | 20 | TAURO OJOS.png | `eyes` | Lowest count → eyes |

## ⚡ Lessons Learned

1. **Spanish naming convention**: This model set used Spanish (`ARMADURA` = armor, `CUERPO` = body, `OJO/OJOS` = eye/eyes). The multi-language keyword database handled this automatically.

2. **Models imported lying down**: OBJ files needed a 90° X-axis rotation to stand upright. Always check orientation after import.

3. **No ground plane needed**: The user explicitly requested no ground plane be added. Follow user preferences for scene setup.

4. **Lighting matters**: Initial lighting was too dark. Boosting Sun energy to 8-10 and adding a Fill light + exposure adjustment solved the issue.

5. **Preserve spacing**: The original spatial arrangement between characters is intentional. Never adjust inter-group spacing unless asked.

## 📁 Output

- **Saved file**: `Aries_Tauro_Textured_v1.blend`
- **Render engine**: Eevee (viewport preview), Cycles recommended for final render
