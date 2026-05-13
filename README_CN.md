[English](README.md) | **中文**

# 🎨 Blender 模型自动贴图工具

> 一个 AI Agent Skill，能够自动导入原始 3D 模型 (OBJ)，智能匹配 PNG 贴图到对应的模型部件，创建 PBR 材质，并输出可直接使用的 `.blend` 文件 —— 全程通过 Blender MCP 自动完成。

<p align="center">
  <img src="doc/images/before_after.png" alt="贴图前后对比" width="800">
</p>

## ✨ 核心特性

- **智能贴图匹配** — 通过文件名语义分析、空间聚类和几何特征，自动将贴图匹配到正确的模型部件
- **多语言支持** — 支持中文、英文、西班牙语、日语、法语、意大利语的部位名称识别
- **PBR 材质预设** — 内置 6 种物理材质预设（金属铠甲、皮肤、眼睛、头发、布料、默认）
- **空间聚类分组** — 自动按 3D 空间位置将模型分组为不同角色
- **5 阶段工作流** — 扫描 → 分析 → 匹配 → 应用 → 验证
- **非破坏性操作** — 不会改变模型的间距、缩放或位置（除非明确要求）

## 📦 安装

### 作为 Gemini Agent Skill 使用

将此文件夹复制到项目的 `.agents/skills/` 目录下：

```bash
# 克隆仓库
git clone https://github.com/<your-username>/blender-model-texturing.git

# 复制到你的项目
cp -r blender-model-texturing /你的项目路径/.agents/skills/
```

### 环境要求

| 项目 | 版本要求 |
|------|----------|
| [Blender](https://www.blender.org/) | 3.x 或 4.x |
| [Blender MCP Server](https://github.com/ahujamoh/blender-mcp) | 最新版 |
| 支持 MCP 的 AI Agent | Gemini / Claude 等 |

## 🚀 快速开始

1. 准备好包含 OBJ 模型和 PNG 贴图的文件夹：

```
📂 我的角色/
├── model_0.obj
├── model_1.obj
├── 角色_铠甲.png
├── 角色_身体.png
└── 角色_眼睛.png
```

2. 确保 Blender 已打开且 MCP Server 已连接。

3. 对 AI 说：

```
帮我给 d:\models\我的角色\ 文件夹里的模型贴图
```

4. Skill 会自动完成：
   - 导入所有模型到 Blender
   - 分析几何数据（顶点数、尺寸、位置）
   - 将贴图匹配到正确的模型部件
   - 创建带有合适预设的 PBR 材质
   - 保存为 `.blend` 文件

## 📝 贴图命名规范

Skill 通过文件名关键词识别贴图类型：

| 部位类型 | 支持的关键词 |
|----------|-------------|
| 🛡️ 铠甲 | `armor`, `armadura`, `铠甲`, `圣衣`, `鎧` |
| 🧍 身体 | `body`, `skin`, `cuerpo`, `身体`, `肌肤` |
| 👁️ 眼睛 | `eye`, `eyes`, `ojo`, `ojos`, `眼睛`, `目` |
| 💇 头发 | `hair`, `pelo`, `cabello`, `头发`, `髪` |
| 🧣 披风 | `cape`, `cloak`, `capa`, `披风`, `マント` |

**命名格式**：`[角色名] [部位关键词].png`

示例：`MU ARMADURA.png` → 角色 "MU"，部位 "铠甲"

## 🎨 材质预设

| 预设名 | 金属度 | 粗糙度 | 特殊效果 |
|--------|--------|--------|----------|
| `metallic_armor` 金属铠甲 | 1.0 | 0.12 | 清漆层 0.3 |
| `skin` 皮肤 | 0.0 | 0.55 | 次表面散射 0.1 |
| `eyes` 眼睛 | 0.0 | 0.30 | 透明度 HASHED, 清漆 0.5 |
| `hair` 头发 | 0.0 | 0.45 | 透明度 HASHED |
| `cloth` 布料 | 0.0 | 0.70 | 次表面散射 0.05 |
| `default` 默认 | 0.0 | 0.50 | — |

## 📂 项目结构

```
blender-model-texturing/
├── SKILL.md                    # AI 执行指令（5阶段工作流）
├── README.md                   # 英文说明
├── README_CN.md                # 本文件（中文说明）
├── LICENSE                     # MIT 许可证
├── doc/
│   └── usage-guide.md          # 详细使用文档
├── resources/
│   ├── material_presets.json   # PBR 材质预设配置
│   └── texture_keywords.json  # 多语言关键词映射
└── examples/
    └── saint_seiya_mapping.md  # 圣斗士实战案例
```

## 🏛️ 实战案例：圣斗士星矢

本 Skill 通过圣斗士星矢角色模型进行了实战验证：

- **白羊座 穆 (Aries Mu)** — 5 个模型部件 + 3 张贴图（铠甲、身体、眼睛）
- **金牛座 阿鲁迪巴 (Taurus Aldebaran)** — 4 个模型部件 + 3 张贴图（铠甲、身体、眼睛）

Skill 自动完成了：
1. 通过空间位置将 9 个模型分为 2 个角色组
2. 使用西班牙语关键词（`ARMADURA`, `CUERPO`, `OJOS`）匹配 6 张贴图
3. 为铠甲应用黄金金属材质，为身体应用皮肤材质
4. 在 2 分钟内输出完整的 `.blend` 文件

详细过程请参考 [examples/saint_seiya_mapping.md](examples/saint_seiya_mapping.md)。

## ❓ 常见问题

详见 [doc/usage-guide.md](doc/usage-guide.md#-常见问题-faq)

## 🤝 贡献

欢迎提交 PR！一些可以贡献的方向：

- 增加更多材质预设（玻璃、宝石、皮革等）
- 扩展关键词数据库，支持更多语言
- 支持更多模型格式（FBX、glTF）
- 为没有 UV 的模型添加自动展开功能
- 实现效果图颜色分析驱动的自动调参

## 📄 许可证

[MIT](LICENSE)

---

<p align="center">
  为 3D 社区用 ❤️ 打造
</p>
