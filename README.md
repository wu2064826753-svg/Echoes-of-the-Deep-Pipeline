# Echoes of the Deep · 《深海回声》
### AIGC-Assisted 3D Hard-Surface Asset Pipeline & PBR Showcase

[![Sketchfab 3D](https://img.shields.io/badge/Sketchfab-Interactive%203D%20Model-1CAAD9?logo=sketchfab&logoColor=white)](https://sketchfab.com/3d-models/echoes-of-the-deep-diving-asset-pack-7575ee3f6235483696c05c5d1702e39f)
[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](http://creativecommons.org/licenses/by-nc/4.0/)
[![AI Disclosure](https://img.shields.io/badge/Workflow-AI--Assisted%20Pipeline-FF4D1C)](./docs/modeling_log.md)

![Echoes of the Deep Asset Pack Inventory](media/01_Inventory.jpg)

> **核心定位 / Overview**  
> 一套面向复古深潜主题的 **6 件硬表面 PBR 3D 资产包** 与 **AI 辅助自动化生产管线实验**。项目验证了如何通过「概念视觉统一 → 脚本化建模与 UV 质检 → 分层 PBR 烘焙 → 统一棚拍布光 → GLB 公开交付」的标准化流程，在保证跨资产色彩与材质高度一致的前提下大幅提升 3D 创意产能。
>
> 🔗 **在线 3D 实时检视（Sketchfab 公开页）**：[Echoes of the Deep — Diving Asset Pack](https://sketchfab.com/3d-models/echoes-of-the-deep-diving-asset-pack-7575ee3f6235483696c05c5d1702e39f)

---

## 一、 视觉成品展示 / Visual Showcase

全系列锁定统一视觉 DNA：**做旧铜与黄铜 + 深海军蓝珐琅 + 信号黄功能标识**，强化世界观一致性。

| 潜水头盔 (Helmet) | 双瓶供气组 (Twins) | 装备箱 (Case) |
| :---: | :---: | :---: |
| ![Helmet](media/02_Helmet.jpg) | ![Valve](media/03_Valve.jpg) | ![Case](media/05_Case.jpg) |
| **117,248 tris · 2K PBR** | **72,296 tris · 2K PBR** | **57,224 tris · 2K PBR** |

| 深度表与仪表 (Instruments) | 采样罐 (Sample Canister) | 线框与几何密度 (Wireframe) |
| :---: | :---: | :---: |
| ![Instruments](media/04_Instruments.jpg) | ![Sample](media/06_Sample.jpg) | ![Wireframe](media/07_Wireframe.jpg) |
| **39,364 tris · 1K PBR** | **23,988 tris · 1K PBR** | **Total 333,836 tris (6 Assets)** |

---

## 二、 资产规格与数据盘点 / Asset Specifications

六件本体资产合计 **333,836 三角面**、**30 张独立 PBR 贴图**（单件含 BaseColor / Normal_OpenGL / Roughness / Metallic / AO / Opacity 等通道）；对外发布的单体 GLB 2.0 为 **43.01 MiB**（内嵌 18 张图像，SHA-256 已核验）。

| 资产名称 | 模型文件 | 材质集 | 三角面数 | UV 面积占比 | 贴图尺寸 | 贴图张数 | SP 根图层数 |
| :--- | :--- | :--- | ---: | ---: | :---: | ---: | ---: |
| 潜水头盔 | `SM_01_Helmet.fbx` | `ED01_Helmet` | 117,248 | 42.54% | 2048 × 2048 | 6 | 12 |
| 双瓶供气组 | `SM_02_Twins.fbx` | `ED02_Twins` | 72,296 | 40.53% | 2048 × 2048 | 6 | 16 |
| 装备箱 | `SM_03_Chest.fbx` | `ED03_Chest` | 57,224 | 72.98% | 2048 × 2048 | 6 | 15 |
| 探照灯 | `SM_04_Lamp.fbx` | `ED04_Lamp` | 23,716 | 68.38% | 1024 × 1024 | 6 | 16 |
| 深度表 | `SM_05_Gauge.fbx` | `ED05_Gauge` | 39,364 | 48.90% | 1024 × 1024 | 6 | 13 |
| 采样罐 | `SM_06_Sample.fbx` | `ED06_Sample` | 23,988 | 56.05% | 1024 × 1024 | 6 | 13 |

---

## 三、 AIGC 标准化生产管线 / Production Pipeline

```text
[1. 视觉规范与概念锚定]  ChatGPT 生成概念参考 → 人工锁定配色、材质语言与比例规范
          │
          ▼
[2. Blender 参数化/脚本建模]  分集合建立可动结构（箱盖转轴、观察窗铰链等）→ 自动展开与回导质检
          │
          ▼
[3. Substance 3D Painter]  导入材质分区 FBX → 批量烘焙 Normal/AO/Curvature/ID → 12~16 层磨损与氧化材质分层
          │
          ▼
[4. Marmoset Toolbag 5]  统一影棚三点布光、独立玻璃材质与地面展台 → 输出系列成图与转台展示
          │
          ▼
[5. 规范封装与公开发布]  合并 18 贴图单体 GLB 2.0 → Sketchfab API 公开上架与匿名下载核验
```

### 技术质检与软件工程证据 / Pipeline Evidence

| UV 布局 (UV Layout) | 棋盘格拉伸检查 (UV Checker) |
| :---: | :---: |
| ![UV Layout](media/08_UV_Layout.jpg) | ![UV Checker](media/09_UV_Checker.jpg) |

| Substance Painter 分层材质 | Painter UV 映射 | Marmoset Toolbag 材质配置 |
| :---: | :---: | :---: |
| ![Painter Layers](media/10_Painter_Layers.jpg) | ![Painter UV](media/11_Painter_UV.jpg) | ![Toolbag Materials](media/12_Toolbag_Materials.jpg) |

---

## 四、 角色边界与 AI 使用透明声明 / Attribution & AI Disclosure

* **我的角色**：美术视觉方向定义、资产规格制定、全管线流程编排、多软件核验与公开发布。
* **AI 辅助说明（如实披露）**：概念参考由 ChatGPT 生成；初模结构细化、自动 UV 排布、Substance 3D Painter 烘焙分层与 Marmoset 布光渲染采用了 AI 辅助脚本（Codex）协同执行，全程在本人指导下验收迭代；**未使用任何第三方现成模型或外部贴图**。
* **已知边界与后续迭代**：当前 v03 版本为**高面数展示级资产**（头盔约 11.7 万面），下一步计划针对头盔开展手工重拓扑低模（Game-Ready）与高模法线烘焙对比，进一步验证实时引擎落地性能。

---

## 仓库目录结构

```text
Echoes-of-the-Deep-Pipeline/
├─ media/                       # 精简优化后的 Toolbag 成图、线框、UV 与软件流程截图
├─ docs/
│  ├─ pipeline_workflow.md      # 多软件协同生产规范与复检清单
│  ├─ modeling_log.md           # v01 → v03 迭代建模与验收日志
│  ├─ asset_inventory_v03.csv   # 6 件资产面数、UV 占比与贴图规格表
│  └─ painter_v03_layers.json   # Substance 3D Painter 分层结构记录
└─ README.md
```

> 注：百兆级工程源文件（`.blend` / `.spp` / `.tbscene` / `.glb`）未纳入本 Git 仓库以保持轻量浏览，公开 3D 模型与下载可直接访问 [Sketchfab 公开页面](https://sketchfab.com/3d-models/echoes-of-the-deep-diving-asset-pack-7575ee3f6235483696c05c5d1702e39f)（许可协议：`CC BY-NC 4.0`）。
