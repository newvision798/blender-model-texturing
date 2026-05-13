# 📖 Blender Model Texturing — 使用指南

> 一键完成 3D 模型贴图上色的自动化 Skill

---

## 目录

1. [快速开始](#-快速开始)
2. [准备工作](#-准备工作)
3. [使用方式](#-使用方式)
4. [文件命名规范](#-文件命名规范)
5. [材质预设说明](#-材质预设说明)
6. [常见问题 FAQ](#-常见问题-faq)
7. [进阶用法](#-进阶用法)
8. [完整案例演示](#-完整案例演示)

---

## 🚀 快速开始

### 30 秒上手

1. 准备好一个文件夹，里面放入 **OBJ 模型** 和 **PNG 贴图**
2. 确保 **Blender** 已打开且 **Blender MCP Server** 已连接
3. 对 AI 说：

```
帮我给 d:\models\my_character\ 文件夹里的模型贴图
```

4. AI 会自动完成导入、匹配、上色、保存，全程无需手动操作

---

## 📦 准备工作

### 环境要求

| 项目 | 要求 |
|------|------|
| Blender | 3.x 或 4.x |
| Blender MCP Server | 已启动并连接 |
| 模型格式 | `.obj`（推荐）、`.fbx`、`.gltf` |
| 贴图格式 | `.png`（推荐）、`.jpg`、`.tga` |

### 文件夹结构示例

```
📂 我的角色文件夹/
├── model_0.obj          ← 模型文件
├── model_1.obj
├── model_2.obj
├── 角色A 铠甲.png       ← 贴图文件
├── 角色A 身体.png
├── 角色A 眼睛.png
└── preview.png          ← 效果图（可选）
```

> [!TIP]
> 效果图不是必须的，但提供效果图可以帮助 AI 更好地验证贴图是否匹配正确。

---

## 💬 使用方式

### 方式一：简单描述（推荐）

直接告诉 AI 文件夹路径即可：

```
帮我给 d:\BlenderSpace\models\ 文件夹里的模型贴图上色
```

### 方式二：提供完整信息

如果你想要更精确的控制：

```
这个文件夹包含原始模型和贴图：
- 文件夹路径：d:\BlenderSpace\models\
- 模型文件：model_0.obj ~ model_5.obj
- 贴图：角色A_铠甲.png, 角色A_身体.png, 角色A_眼睛.png
- 效果图：preview.png
请帮我在 Blender 中完成贴图
```

### 方式三：带效果图对比

```
图一是效果图，请帮我给 @[文件夹路径] 里的模型贴图，要求达到效果图的效果
```

### 触发关键词

以下任意关键词都会自动触发此 Skill：

| 中文 | English |
|------|---------|
| 贴图 | texturing |
| 上色 | apply texture |
| 给模型贴图 | material assignment |
| 模型上色 | paint model |

---

## 📝 文件命名规范

### 贴图文件命名

Skill 通过贴图文件名来自动匹配模型部位。推荐的命名格式：

```
[角色名] [部位名].png
```

#### 支持的部位关键词（多语言）

| 部位 | 中文 | English | Español | 日本語 |
|------|------|---------|---------|--------|
| 铠甲/圣衣 | 铠甲、圣衣 | armor, armour | armadura | 鎧 |
| 身体/皮肤 | 身体、肌肤 | body, skin | cuerpo | — |
| 眼睛 | 眼睛 | eye, eyes | ojo, ojos | 目 |
| 头发 | 头发 | hair | pelo, cabello | 髪 |
| 披风/布料 | 披风 | cape, cloak | capa | マント |
| 武器 | 武器 | weapon, sword | arma | 剣 |

#### 命名示例

```
✅ 好的命名：
   MU ARMADURA.png      → 自动识别为"MU角色的铠甲"
   战士 铠甲.png          → 自动识别为"战士的铠甲"
   CharacterA_body.png   → 自动识别为"CharacterA的身体"

❌ 不好的命名：
   texture1.png          → 无法判断是哪个角色的什么部位
   abc.png               → 没有语义信息
```

> [!IMPORTANT]
> 如果贴图文件名不包含角色名或部位关键词，AI 会在匹配阶段询问你手动指定。

---

## 🎨 材质预设说明

Skill 内置了 6 种 PBR 材质预设，会根据部位类型自动选择：

### 🛡️ 金属铠甲 (`metallic_armor`)

适用于：圣衣、铠甲、金属武器

| 参数 | 值 | 效果 |
|------|-----|------|
| Metallic | 1.0 | 完全金属质感 |
| Roughness | 0.12 | 高光泽镜面反射 |
| Clearcoat | 0.3 | 额外清漆层 |
| Specular | 0.8 | 强高光 |

### 🧍 皮肤 (`skin`)

适用于：身体、面部、四肢

| 参数 | 值 | 效果 |
|------|-----|------|
| Metallic | 0.0 | 非金属 |
| Roughness | 0.55 | 微磨砂质感 |
| Subsurface | 0.1 | 次表面散射（皮肤透光感） |

### 👁️ 眼睛 (`eyes`)

适用于：眼球、瞳孔

| 参数 | 值 | 效果 |
|------|-----|------|
| Roughness | 0.3 | 湿润光泽感 |
| Clearcoat | 0.5 | 玻璃般的角膜层 |
| Alpha | HASHED | 启用透明度 |

### 💇 头发 (`hair`)

适用于：发丝、胡须

| 参数 | 值 | 效果 |
|------|-----|------|
| Roughness | 0.45 | 自然丝质 |
| Alpha | HASHED | 发丝边缘透明 |

### 🧣 布料 (`cloth`)

适用于：披风、衣物、布料

| 参数 | 值 | 效果 |
|------|-----|------|
| Roughness | 0.70 | 粗糙织物质感 |
| Subsurface | 0.05 | 轻微透光 |

### 📦 默认 (`default`)

当无法确定部位类型时的兜底预设：

| 参数 | 值 |
|------|-----|
| Metallic | 0.0 |
| Roughness | 0.5 |

---

## ❓ 常见问题 FAQ

### Q1: 模型导入后是躺着的怎么办？

**A**: Skill 会自动检测并旋转 90°。如果没有自动处理，可以告诉 AI：
```
模型是躺着的，帮我转成站立
```

### Q2: 场景太暗看不清怎么办？

**A**: 直接说：
```
有些暗，请调亮一些
```
AI 会自动增加灯光强度和曝光。

### Q3: 某个部件的贴图匹配错了怎么办？

**A**: 在 AI 展示匹配映射表时指出错误：
```
model_3 应该用铠甲贴图，不是身体贴图
```
或者贴图完成后说：
```
model_3 的贴图好像不对，应该用 XX.png
```

### Q4: 我不想要地面板/额外的灯光怎么办？

**A**: Skill 默认**不会**添加地面板。如果不小心添加了，直接说：
```
不要地面板
```

### Q5: 多个角色在同一个文件夹怎么处理？

**A**: Skill 会通过空间位置自动分组。只要不同角色之间有明显间距（> 2 单位），就会被自动识别为不同组。

### Q6: 支持哪些模型格式？

**A**: 主要支持 `.obj`。如果是 `.fbx` 或 `.gltf`，请提前告知 AI。

### Q7: 如何渲染高质量图片？

**A**: 贴图完成后说：
```
帮我用 Cycles 高质量渲染
```
AI 会配置 Cycles 引擎 + GPU 加速 + 降噪 + 合适的采样率。

---

## 🔧 进阶用法

### 自定义材质参数

如果默认预设不满意，可以随时调整：

```
把铠甲的粗糙度调低到 0.05，让它更亮
```

```
把皮肤的次表面散射调高到 0.3
```

### 批量处理多个角色

```
请依次处理以下文件夹里的所有角色：
d:\models\01_Aries\
d:\models\02_Taurus\
d:\models\03_Gemini\
```

### 添加环境照明

```
给场景加一个 HDRI 环境光
```

### 导出为其他格式

```
帮我把完成的模型导出为 .glb 格式
```

---

## 📋 完整案例演示

### 圣斗士星矢 — 白羊座穆 & 金牛座阿鲁迪巴

**用户输入**：
```
图一是效果图，这个文件夹包含原始模型 model_0.obj ~ model_8.obj，
贴图有 MU ARMADURA.png、MU CUERPO.png、MU OJO.png、
TAURO ARMADURA.png、TAURO CUERPO.png、TAURO OJOS.png。
请帮我在 Blender 中完成贴图。
```

**AI 执行流程**：

```
Phase 1: 📂 SCAN
├── 发现 9 个 OBJ 模型
├── 发现 6 个 PNG 贴图
└── 识别出 2 个角色前缀: MU, TAURO

Phase 2: 🔍 ANALYZE
├── 导入所有模型
├── 分析顶点数和位置
└── 空间聚类: Group MU (X≈1.5) / Group TAURO (X≈5.0)

Phase 3: 🧩 MATCH
├── MU ARMADURA → model_1 (最多顶点)
├── MU CUERPO → model_0, model_3, model_4
├── MU OJO → model_2 (最少顶点)
├── TAURO ARMADURA → model_5 (最多顶点)
├── TAURO CUERPO → model_6, model_8
└── TAURO OJOS → model_7 (最少顶点)

Phase 4: 🎨 APPLY
├── 创建 6 种 PBR 材质
├── 铠甲: Metallic=1.0, Roughness=0.12
├── 皮肤: Roughness=0.55, Subsurface=0.1
├── 眼睛: Alpha=HASHED, Clearcoat=0.5
└── 设置灯光和曝光

Phase 5: ✅ VERIFY
├── 截取视口截图
├── 与效果图对比确认
└── 保存为 Aries_Tauro_Textured_v1.blend
```

**最终输出**：一个完整的 `.blend` 文件，所有模型已正确贴图上色。

---

## 📂 Skill 文件结构

```
.agents/skills/blender-model-texturing/
├── SKILL.md                          # AI 执行指令（核心）
├── doc/
│   └── usage-guide.md                # 本使用文档
├── resources/
│   ├── material_presets.json          # 6 种材质预设参数
│   └── texture_keywords.json          # 多语言部位关键词映射
└── examples/
    └── saint_seiya_mapping.md         # 圣斗士实战案例
```

---

> [!NOTE]
> 本 Skill 持续迭代中。如需新增材质预设、支持新的模型格式、或优化匹配策略，请随时反馈。
