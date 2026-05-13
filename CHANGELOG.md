**English** | [中文](CHANGELOG_CN.md)

# Changelog

## [1.1.0] - 2026-05-13

### 🐛 Bug Fixes

- **Fix: Black faces from flipped normals** — Added mandatory Phase 2 step 2.5 to recalculate normals (`normals_make_consistent`) immediately after OBJ import. This prevents mesh faces from rendering completely black in Material Preview mode, which was a common issue with OBJ files having inconsistent normal directions.

- **Fix: Small texture misassignment** — Added Phase 3 step 3.3 (Texture Size Validation) to detect textures smaller than 512×512 and prevent them from being used as fallback on body/skin parts. Previously, tiny textures like `PANTALON.png` (256×64) could be assigned to body meshes, causing them to appear solid black or with incorrect colors.

### ✨ Enhancements

- **Added `pants` keyword category** — `texture_keywords.json` now recognizes `pantalon`, `pants`, `trousers`, `裤子`, `ズボン` keywords, mapped to the `cloth` material preset.

- **Improved troubleshooting table** — Added two new entries for "black mesh faces" (normals) and "small texture on body parts" with direct solution references.

### 📁 Files Changed

| File | Change |
|------|--------|
| `SKILL.md` | Added step 2.5 (normals), step 3.3 (texture size validation), pants keyword row, renumbered steps 3.4→3.5, updated troubleshooting |
| `resources/texture_keywords.json` | Added `pants` category |
| `README.md` | Added pants row to texture naming table |
| `CHANGELOG.md` | Created (EN) |
| `CHANGELOG_CN.md` | Created (CN) |

---

## [1.0.0] - 2026-05-13

### Initial Release

- 5-phase automated texturing workflow (Scan → Analyze → Match → Apply → Verify)
- 6 PBR material presets (metallic_armor, skin, eyes, hair, cloth, default)
- Multi-language keyword matching (EN, ES, ZH, JA, FR, IT)
- Spatial clustering for multi-character scenes
- Case study: Saint Seiya Aries & Taurus
