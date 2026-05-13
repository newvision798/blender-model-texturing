# 🎨 Skill 设计提案：`blender-model-texturing`

> **目标**：给原始 3D 模型（OBJ）自动贴图上色，通过 Blender MCP 完成从导入到最终渲染的全流程。

---

## 📌 Skill 定位

| 属性 | 内容 |
|------|------|
| **Skill 名称** | `blender-model-texturing` |
| **触发词** | 贴图、上色、texturing、给模型上材质、apply texture、圣斗士贴图 |
| **输入** | ① 模型文件夹（含 `*.obj`）② PNG 贴图资源 ③ 效果图（可选） |
| **输出** | 已贴图的 `.blend` 文件 + 视口截图确认 |
| **依赖工具** | Blender MCP Server |

---

## 🧠 核心工作流（5 阶段）

```mermaid
flowchart LR
    A[📂 Scan<br/>扫描资源] --> B[🔍 Analyze<br/>分析模型]
    B --> C[🧩 Match<br/>智能匹配]
    C --> D[🎨 Apply<br/>应用材质]
    D --> E[✅ Verify<br/>验证对比]
```

### Phase 1: 📂 Scan — 扫描资源
- 扫描用户指定的文件夹
- 自动识别并分类文件：
  - `*.obj` → 模型文件
  - `*.png / *.jpg` → 贴图资源
  - 效果图（用户手动指定，或按文件名约定如 `preview_*`、`reference_*`）
- 输出资源清单供用户确认

### Phase 2: 🔍 Analyze — 分析模型
- 将所有 OBJ 导入 Blender
- 对每个模型收集元数据：
  - **顶点数**（判断复杂度：眼睛 < 头发 < 身体 < 圣衣）
  - **物理尺寸** (dimensions)
  - **空间位置** (center)  → 用于分组（如：穆 vs 阿鲁迪巴）
  - **UV 信息**（是否有 UV 展开）
- 按空间聚类自动分组（X 轴间距 > 阈值 → 不同角色）

### Phase 3: 🧩 Match — 智能匹配
这是最关键的一步，需要将贴图智能匹配到对应模型。

**匹配策略（按优先级）：**

| 优先级 | 策略 | 说明 |
|--------|------|------|
| 1 | **文件名语义匹配** | 贴图名含 `ARMADURA/ARMOR` → 圣衣；`CUERPO/BODY` → 身体；`OJO/EYE` → 眼睛 |
| 2 | **空间聚类 + 名称前缀** | 贴图名前缀（如 `MU`、`TAURO`）匹配到对应空间组 |
| 3 | **几何特征推断** | 顶点数最多 → 主体（圣衣/身体）；最少 → 小部件（眼睛） |
| 4 | **效果图参考** | 对比效果图颜色分布，辅助验证匹配正确性 |
| 5 | **用户确认** | 生成匹配映射表，让用户最终确认/修正 |

**示例匹配映射表：**
```
角色组: MU (白羊座 穆)
├── model_1 (12660 verts, 最大) → MU ARMADURA.png (圣衣)
├── model_0 (2155 verts)        → MU CUERPO.png   (身体)
├── model_3 (626 verts)         → MU CUERPO.png   (头发/披风)
├── model_4 (271 verts)         → MU CUERPO.png   (附件)
└── model_2 (84 verts, 最小)    → MU OJO.png      (眼睛)

角色组: TAURO (金牛座)
├── model_5 (11630 verts, 最大) → TAURO ARMADURA.png (圣衣)
├── model_6 (1962 verts)        → TAURO CUERPO.png   (身体)
├── model_8 (194 verts)         → TAURO CUERPO.png   (附件)
└── model_7 (20 verts, 最小)    → TAURO OJOS.png     (眼睛)
```

### Phase 4: 🎨 Apply — 应用材质
根据匹配结果，为每个模型创建 PBR 材质：

**材质预设系统：**

| 部位类型 | Metallic | Roughness | Alpha | 特殊设置 |
|----------|----------|-----------|-------|----------|
| 🛡️ 圣衣/铠甲 | 1.0 | 0.10~0.15 | — | Clearcoat 0.3 |
| 🧍 身体/皮肤 | 0.0 | 0.50~0.60 | — | Subsurface 0.1 |
| 👁️ 眼睛 | 0.0 | 0.30 | ✅ Hashed | — |
| 💇 头发 | 0.0 | 0.45 | ✅ Hashed | — |
| 🧣 披风/布料 | 0.0 | 0.70 | — | — |

**光照环境：**
- 主光源 Sun（能量 8~10）
- 补光源 Point/Area（消除死黑阴影）
- 曝光 (Exposure) 适当调高至 0.5~1.0

### Phase 5: ✅ Verify — 验证对比
- 截取 Blender 视口截图
- 如果用户提供了效果图，展示对比
- 询问用户是否需要微调（亮度、金属感、某个部件的贴图是否匹配错误）
- 最终保存为 `.blend` 文件

---

## 📁 Skill 目录结构

```
.agents/skills/blender-model-texturing/
├── SKILL.md                          # 主指令文件
├── resources/
│   ├── material_presets.json          # 材质预设配置
│   └── texture_keywords.json         # 多语言贴图关键词映射
└── examples/
    └── saint_seiya_mapping.md         # 圣斗士案例参考
```

---

## 💡 创意扩展想法（头脑风暴）

### 想法 1: 🌐 多语言关键词库
贴图文件名可能是西班牙语（ARMADURA）、英语（ARMOR）、日语（鎧）、中文（铠甲）。
→ 内置一个关键词映射表，支持跨语言自动识别。

### 想法 2: 🤖 效果图驱动的自动调参
如果用户提供了效果图，可以：
- 分析效果图中的颜色分布
- 自动调整材质的色调/亮度/对比度使其更接近效果图
- 甚至推断光照方向

### 想法 3: 📦 批量处理模式
支持一次性处理多个角色文件夹：
```
/models/
├── 01 Aries/
├── 02 Taurus/
├── 03 Gemini/
└── ...
```
自动遍历每个子文件夹并逐个完成贴图。

### 想法 4: 🎬 渲染预设
除了贴图，还可以内置几种渲染预设：
- **展示模式**：简单 Eevee 预览，快速查看
- **高质量模式**：Cycles + HDRI + 景深 + 降噪
- **转盘动画**：相机绕模型 360° 旋转渲染

### 想法 5: 🔄 MTL 文件自动修复
有些 OBJ 自带 `.mtl` 文件但路径错误或缺失贴图引用。
→ Skill 可以检测并自动修复 MTL 中的贴图路径。

---

## ❓ 需要您决定的问题

1. **Skill 名称**：`blender-model-texturing` 还是更简洁的 `blender-texturing` 或中文风格 `model-painter`？
2. **匹配确认**：每次都要求用户确认匹配映射，还是高置信度时自动执行？
3. **渲染预设**：是否要包含渲染功能，还是只做贴图？
4. **批量处理**：是否需要支持多文件夹批量模式？
5. **效果图分析**：是否值得投入效果图颜色分析功能？

期待您的反馈！🎨
