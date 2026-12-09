# Blender Asset Resources

![Blender Asset Resources](media/banner.svg)

[![License: MIT](https://img.shields.io/badge/license-MIT-111827.svg)](LICENSE)
[![Curated List](https://img.shields.io/badge/type-curated%20resource%20guide-F97316.svg)](#推荐资源库)
[![Blender](https://img.shields.io/badge/focus-Blender%20assets-2563EB.svg)](https://www.blender.org/)
[![Digital Human](https://img.shields.io/badge/workflow-digital%20human-10B981.svg)](docs/digital-human-workflow.md)

一个面向 Blender 创作者、数字人项目、游戏原型和可视化应用的高质量素材资源导航。

本仓库不重新分发第三方素材文件，只整理官方入口、适用场景、授权风险和推荐工作流，方便公开分享和持续维护。

## 这个仓库适合谁

- 想快速找到可靠 Blender 模型、材质、HDRI、动作和角色资源的人。
- 想做 3D 数字人、虚拟讲解员、桌面助手或游戏 NPC 的开发者。
- 想搭建个人 Blender Asset Browser 素材库的创作者。
- 想公开发布作品，但担心素材授权问题的学生、独立开发者和小团队。

## 导航

- [快速选择](#快速选择)
- [推荐资源库](#推荐资源库)
- [免费/CC0 素材库](#免费cc0-素材库)
- [Blender 内置/插件式素材平台](#blender-内置插件式素材平台)
- [人物与数字人资源](#人物与数字人资源)
- [动作、绑定与表情](#动作绑定与表情)
- [商业和大型素材平台](#商业和大型素材平台)
- [AI 生成 3D 素材](#ai-生成-3d-素材)
- [推荐工作流](#推荐工作流)
- [文件格式建议](#文件格式建议)
- [扩展文档](#扩展文档)
- [贡献方式](#贡献方式)

## 快速选择

| 需求 | 优先看 | 说明 |
| --- | --- | --- |
| 免费商用、授权最省心 | Poly Haven, ambientCG, Blender 官方资源 | 优先选择 CC0 或官方明确开放资源 |
| 在 Blender 内直接搜索素材 | BlenderKit, Blender Asset Browser | 适合快速搭场景和原型 |
| 人物/数字人基础模型 | MPFB, MakeHuman, MB-Lab, Blender Studio Characters | 适合后续绑定、表情、动画 |
| 现成角色和复杂模型 | Sketchfab, CGTrader, BlendSwap | 模型多，但必须逐个检查授权 |
| 动作和自动绑定 | Mixamo, Rokoko, DeepMotion | 适合给角色加身体动作 |
| 写实材质和环境 | Poly Haven, ambientCG, Quixel Megascans/Fab | 场景、HDRI、PBR 材质优先 |
| AI 生成补充素材 | Meshy, Tripo, Hunyuan3D | 适合生成初稿，再进 Blender 修模 |

## 推荐资源库

### 1. Blender 官方与生态

#### Blender Studio

- 链接：https://studio.blender.org/
- 类型：官方开源电影资产、角色、场景、制作文件
- 适合：学习专业 Blender 管线、角色绑定、动画、材质组织
- 授权：逐项目查看，很多开放制作文件可学习或复用
- 推荐程度：★★★★★

#### Blender Demo Files

- 链接：https://www.blender.org/download/demo-files/
- 类型：官方示例工程、角色、动画、渲染测试文件
- 适合：学习高质量 `.blend` 文件结构、灯光、材质、几何节点
- 授权：以页面和文件说明为准
- 推荐程度：★★★★☆

#### Blender Extensions

- 链接：https://extensions.blender.org/
- 类型：Blender 官方扩展平台
- 适合：查找开源插件、角色生成、导入导出、工具增强
- 授权：扩展页面会列出许可证
- 推荐程度：★★★★☆

#### Blender Asset Browser

- 文档：https://docs.blender.org/manual/en/latest/editors/asset_browser.html
- 类型：Blender 内置素材管理功能
- 适合：把本地 `.blend` 模型、材质、动作、世界环境整理成自己的素材库
- 推荐程度：★★★★★

## 免费/CC0 素材库

### Poly Haven

- 链接：https://polyhaven.com/
- 类型：HDRI、贴图、模型
- 授权：CC0
- 优点：商用友好、质量稳定、无需署名
- 局限：人物/数字人资源较少，更适合场景和材质
- 推荐用途：环境光、PBR 材质、道具、背景场景
- 推荐程度：★★★★★

### ambientCG

- 链接：https://ambientcg.com/
- 类型：PBR 材质、贴图、部分模型
- 授权：CC0
- 优点：材质库非常适合 Blender、游戏和实时渲染
- 局限：不是人物模型库
- 推荐用途：皮革、布料、墙面、地面、金属、木材等材质
- 推荐程度：★★★★★

### OpenGameArt

- 链接：https://opengameart.org/
- 类型：游戏模型、贴图、音频、2D/3D 资产
- 授权：多种开源/Creative Commons 许可证
- 优点：免费资源多
- 风险：授权差异大，质量不均，需要筛选
- 推荐用途：游戏原型、低成本场景、风格化素材
- 推荐程度：★★★☆☆

## Blender 内置/插件式素材平台

### BlenderKit

- 链接：https://www.blenderkit.com/
- 类型：模型、材质、HDRI、画笔、场景
- 授权：免费和付费混合，资源页面单独标注
- 优点：Blender 插件体验好，可以在 Blender 内直接搜索和导入
- 风险：免费不等于任意商用，下载前看 license
- 推荐用途：快速搭建场景、找道具、找材质、找角色参考
- 推荐程度：★★★★★

### Sketchfab

- 链接：https://sketchfab.com/
- Blender 插件：https://github.com/sketchfab/blender-plugin
- 类型：海量 3D 模型、角色、扫描资产、道具
- 授权：CC0、CC-BY、Standard、Editorial 等混合
- 优点：模型数量极大，人物和文化类资产丰富
- 风险：授权复杂，公开项目必须逐个检查
- 推荐用途：找现成角色、文物、道具、特殊主题模型
- 推荐程度：★★★★☆

### BlendSwap

- 链接：https://blendswap.com/
- 类型：Blender 原生 `.blend` 文件
- 授权：多种 Creative Commons 许可证
- 优点：很多资源可以直接打开学习节点、材质和绑定
- 风险：老资源较多，部分文件需要整理兼容
- 推荐用途：学习 `.blend` 结构、找免费 Blender 原生资产
- 推荐程度：★★★☆☆

## 人物与数字人资源

### MPFB

- 链接：https://extensions.blender.org/add-ons/mpfb/
- MakeHuman 文档：https://static.makehumancommunity.org/mpfb.html
- 类型：Blender 内的人体角色生成器
- 授权：免费开源
- 优点：直接在 Blender 里生成可编辑人体，适合数字人基础模型
- 局限：写实品质需要后期材质、发型、服装和表情细修
- 推荐用途：问答助手、教育讲解员、游戏 NPC 原型
- 推荐程度：★★★★★

### MakeHuman

- 链接：https://www.makehumancommunity.org/
- 类型：开源人体角色生成工具
- 优点：成熟、免费、可生成人体基础模型
- 局限：视觉效果偏基础，需要进入 Blender 继续制作
- 推荐用途：人体比例、基础网格、服装原型
- 推荐程度：★★★★☆

### MB-Lab

- 链接：https://github.com/animate1978/MB-Lab
- 类型：Blender 人形角色生成插件
- 授权：开源
- 优点：可快速生成不同人种、年龄、体型的人物
- 局限：项目维护节奏和 Blender 版本兼容性需要确认
- 推荐用途：快速人物原型、角色基础模型
- 推荐程度：★★★☆☆

### Ready Player Me

- 链接：https://readyplayer.me/
- 类型：跨平台 3D 头像和虚拟形象
- 优点：适合 Web、Unity、Unreal、社交头像
- 局限：风格较固定，深度定制不如完整角色管线
- 推荐用途：快速生成可用头像、轻量数字人
- 推荐程度：★★★★☆

### KeenTools FaceBuilder

- 链接：https://keentools.io/products/facebuilder-for-blender
- 类型：用照片创建 3D 头部的 Blender 插件
- 优点：适合从真人照片制作可动画头模
- 局限：完整使用通常涉及付费订阅；身体、服装、表情系统还需后续制作
- 推荐用途：写实头像、人物头部建模、MetaHuman 前置流程
- 推荐程度：★★★★☆

## 动作、绑定与表情

### Mixamo

- 链接：https://www.mixamo.com/
- 类型：自动角色绑定、动作库
- 优点：上传角色即可自动绑骨，动作库适合快速原型
- 局限：脸部表情和精细数字人口型不够，需要额外流程
- 推荐用途：待机、挥手、行走、讲解姿态等身体动作
- 推荐程度：★★★★★

### Rokoko

- 链接：https://www.rokoko.com/
- 类型：动作捕捉、视频动作捕捉、Blender 工作流
- 优点：适合更自然的人体动作
- 局限：高级能力通常付费
- 推荐用途：数字人身体动作、舞蹈、表演捕捉
- 推荐程度：★★★★☆

### DeepMotion

- 链接：https://www.deepmotion.com/
- 类型：AI 视频动捕
- 优点：从视频生成 3D 动作，适合无设备动捕
- 局限：免费额度和导出限制需查看当前计划
- 推荐用途：快速生成角色动作
- 推荐程度：★★★☆☆

## 商业和大型素材平台

### Fab / Quixel Megascans

- 链接：https://www.fab.com/
- 类型：高质量扫描资产、材质、模型、Unreal/Blender 可用资源
- 优点：质量高，适合真实场景和道具
- 风险：授权规则随平台和计划变化，下载前必须查看 license
- 推荐用途：写实环境、自然资产、建筑和道具
- 推荐程度：★★★★☆

### CGTrader

- 链接：https://www.cgtrader.com/free-3d-models
- 类型：免费和付费 3D 模型
- 优点：商业模型丰富，角色、家具、道具很多
- 风险：免费模型授权也需要逐个查看
- 推荐用途：寻找特定主题模型或可购买成品模型
- 推荐程度：★★★☆☆

### TurboSquid

- 链接：https://www.turbosquid.com/
- 类型：商业 3D 模型平台
- 优点：工业、建筑、产品、角色资源多
- 风险：免费资源少，授权需要仔细核对
- 推荐用途：商业项目购买高质量成品模型
- 推荐程度：★★★☆☆

### 3DAssetDex

- 链接：https://3dassetdex.com/free-3d-models/
- 类型：人工精选 3D 模型导航与检索目录（涵盖免费与商业模型）
- 授权：依原模型平台而定（汇总页面标注格式、面数、绑定与 PBR 规格，下载前需在原平台确认 license）
- 优点：人工筛选去除低质资产，提供统一白底预览图，可按 Blender / FBX / OBJ / glTF / OpenUSD、面数与 PBR 条件快速过滤
- 风险：本身不托管模型文件，跳转至原平台下载前需逐个核对商用授权条款
- 推荐用途：快速查找经过筛选的免费道具、车辆、建筑、军事与工业硬表面模型
- 推荐程度：★★★★☆

## AI 生成 3D 素材

### Meshy

- 链接：https://www.meshy.ai/
- 类型：文字/图片生成 3D 模型
- 优点：适合快速生成道具、角色初稿、概念模型
- 推荐导出：`GLB` 优先，动画管线可再转 `FBX`
- 局限：生成模型通常需要在 Blender 中修拓扑、材质和比例
- 推荐程度：★★★★☆

### Tripo

- 链接：https://www.tripo3d.ai/
- 类型：文字/图片生成 3D 模型
- 优点：生成速度快，适合创意探索
- 风险：免费计划和商用授权需查看当前规则
- 推荐程度：★★★☆☆

### Hunyuan3D

- 链接：https://github.com/Tencent-Hunyuan/Hunyuan3D-2
- 类型：开源图像/文字到 3D 生成模型
- 优点：可本地部署，适合研究和可控生成
- 局限：需要显卡和环境配置；数字人仍需修模、绑定、表情
- 推荐程度：★★★★☆

## 推荐工作流

### 快速搭建一个 3D 数字人原型

1. 用 MPFB、MakeHuman、Ready Player Me 或 Sketchfab 找人物基础模型。
2. 在 Blender 中整理比例、材质、头发、服装和法线。
3. 用 Mixamo 或 Rigify 做身体骨骼绑定。
4. 在 Blender 中制作基础 Shape Keys：眨眼、张嘴、微笑、A/O/E/I/U/M 口型。
5. 导出 `GLB` 用于 Web/桌面展示，或导出 `FBX` 给 Unity/Unreal。

### 搭建自己的 Blender 素材库

1. 建一个本地目录，例如 `~/BlenderAssets`。
2. 按 `characters/`、`materials/`、`props/`、`scenes/`、`animations/` 分类。
3. 在 Blender 中将常用对象、材质、动作标记为 Asset。
4. 在 Preferences > File Paths > Asset Libraries 中注册目录。
5. 用 Asset Browser 统一搜索、拖拽和复用。

### 公开项目的授权检查清单

- 是否允许商用？
- 是否允许修改？
- 是否需要署名？
- 是否允许再分发原始文件？
- 是否只允许编辑用途或非商业用途？
- 是否禁止用于人物肖像、政治、医疗、商标或敏感内容？
- 是否需要保留作者名、链接和许可证文本？

## 文件格式建议

| 格式 | 适合场景 | 注意事项 |
| --- | --- | --- |
| `.blend` | Blender 源文件、资产库、继续编辑 | 最适合保留节点、绑定、材质和集合结构 |
| `.glb` / `.gltf` | Web、Three.js、Babylon.js、跨平台展示 | `GLB` 单文件更适合分发 |
| `.fbx` | Unity、Unreal、Maya、动作和骨骼管线 | 材质可能需要重新整理 |
| `.obj` | 静态模型交换 | 不适合复杂骨骼和动画 |
| `.usd` / `.usdz` | Omniverse、Apple、复杂场景交换 | 生态兼容性需按目标软件验证 |

## 扩展文档

- [Blender Asset Library Setup](docs/blender-asset-library-setup.md)：如何把下载资源整理成自己的 Blender 素材库。
- [Digital Human Workflow](docs/digital-human-workflow.md)：从基础人物到可说话数字人的制作流程。
- [License Guide](docs/license-guide.md)：公开项目使用第三方素材前的授权检查。
- [Resource Card Template](docs/resource-card-template.md)：新增资源时使用的标准卡片格式。

## 资源质量标准

推荐资源时优先考虑：

- 官方入口清晰，来源稳定。
- 授权信息明确，最好有 CC0、开源许可证或清楚的商业条款。
- 对 Blender 友好，支持 `.blend`、`.glb`、`.fbx`、PBR 贴图或插件导入。
- 能用于真实项目，而不只是预览好看。
- 有明确限制说明，例如免费额度、商用限制、署名要求、导出格式限制。

## 贡献方式

欢迎提交 PR 补充资源。建议每个新资源包含：

- 名称和链接
- 类型：模型、材质、角色、动作、插件、AI 工具等
- 免费/付费情况
- 授权说明
- 适合场景
- 风险或限制

## 免责声明

本仓库只做资源导航和经验整理。第三方网站的价格、授权、下载格式和服务条款可能变化。正式商用前，请以各资源官网的最新 license 和 terms 为准。
