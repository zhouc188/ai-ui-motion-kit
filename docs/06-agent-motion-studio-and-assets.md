# 06. AI Agent 动效工作室（20 仓库全链路）与设计师高频素材网站

> 整合自 `@stopslopai`《Your agent can be a motion studio. It just needs these 20 repos》与 `@Huahuazo` 设计师精选工具网站清单。
> 当你的需求从**网页微交互**升级到 **3D 场景、产品发布视频、HTML 转视频、配音字幕与全链路交付**，直接按以下管线为 AI Agent 装配工具。

---

## 一、AI Agent 动效工作室 20 仓库全链路（Motion Studio Stack）

按制作管线的 7 个阶段划分：

### 1. 编排底座与插件市场（Orchestration）
| # | 名称 | 仓库 / 路径 | 作用 |
| :-: | :--- | :--- | :--- |
| 01 | **Codex CLI** | https://github.com/openai/codex | 终端级 AI 编程与动效工程代理底座 |
| 02 | **Codex Plugins** | https://github.com/openai/plugins | 默认插件市场（65+ 插件），以下多款动效/视频/3D 插件均由此安装 |

### 2. 图像帧与精灵图生成（Assets & Sprites Skills）
| # | 名称 | 仓库 / 路径 | 作用 |
| :-: | :--- | :--- | :--- |
| 03 | **$imagegen** | https://github.com/openai/skills (`/.system/imagegen`) | 系统技能：生成关键帧、贴图材质、精灵与透明背景抠图 |
| 04 | **$hatch-pet** | https://github.com/openai/skills (`/.curated/hatch-pet`) | 将角色原画自动转化为 8×9 动画精灵表（Spritesheet） |

### 3. 核心 UI 动效与时间轴编排（Motion）
| # | 名称 | 仓库 / 路径 | 作用 |
| :-: | :--- | :--- | :--- |
| 11 | **Figma Motion** | https://github.com/openai/plugins (`/plugins/figma`) | `figma-implement-motion`：把 Figma 动效设计稿直接转成生产级代码 |
| 12 | **motion-design-skill** | https://github.com/LottieFiles/motion-design-skill | LottieFiles 官方出品：把时间节奏（Timing）、缓动（Easing）与编排教给 Agent |
| 13 | **GSAP** | https://github.com/greensock/GSAP | 行业标准级复杂时间轴动画引擎（现已全面免费） |
| 14 | **Motion** | https://github.com/motiondivision/motion | React / JS 物理弹簧与手势交互主力库 |

### 4. 3D 场景与物理交互（3D）
| # | 名称 | 仓库 / 路径 | 作用 |
| :-: | :--- | :--- | :--- |
| 08 | **Game Studio** | https://github.com/openai/plugins (`/plugins/game-studio`) | Three.js + React Three Fiber (R3F) + Rapier 物理引擎场景搭建与试玩测试 |
| 09 | **Shap-E** | https://github.com/openai/shap-e | 通过文本提示词或单张图片生成 3D 物体模型 |
| 10 | **three.js** | https://github.com/mrdoob/three.js | 浏览器端 3D 场景、光照与镜头运镜核心库 |

### 5. HTML 转视频与 AI 视频片段（Video）
| # | 名称 | 仓库 / 路径 | 作用 |
| :-: | :--- | :--- | :--- |
| 05 | **Remotion for Codex** | https://github.com/openai/plugins (`/plugins/remotion`) | 12 个 Remotion 专项 Skill：创建工程、字幕、Studio 预览与渲染 |
| 06 | **HyperFrames** | https://github.com/openai/plugins (`/plugins/hyperframes`) | 写 HTML 直接渲染视频，内置 GSAP、字幕与音频响应动效（Audio-reactive） |
| 07 | **Sora Sample App** | https://github.com/openai/openai-sora-sample-app | 基于 Sora Video API 生成和混剪视频片段的示例工程 |

### 6. 配音与逐词字幕对齐（Sound）
| # | 名称 | 仓库 / 路径 | 作用 |
| :-: | :--- | :--- | :--- |
| 15 | **$speech** | https://github.com/openai/skills (`/.curated/speech`) | 内置高质量旁白配音技能（如 `cedar`、`marin` 音色） |
| 16 | **openai.fm** | https://github.com/openai/openai-fm | Speech API 交互式试听与导演级语气/节奏控制参考实现 |
| 17 | **Whisper** | https://github.com/openai/whisper | 音频转写并提取精确到**逐词时间戳（Word Timings）**，用于动效字幕卡点 |

### 7. 成片渲染、封装与交付（Ship）
| # | 名称 | 仓库 / 路径 | 作用 |
| :-: | :--- | :--- | :--- |
| 18 | **Apps SDK Examples** | https://github.com/openai/openai-apps-sdk-examples | 将动效工作台直接封装发布为 ChatGPT App |
| 19 | **Remotion** | https://github.com/remotion-dev/remotion | 用 React 代码编写并渲染最终高帧率成片视频 |
| 20 | **FFmpeg** | https://github.com/FFmpeg/FFmpeg | 音视频合流、转码压缩与多平台成片交付 |

---

## 二、设计师与 AI 前端高频宝藏网站（10 个精选）

| 分类 | 网站 | 链接 | 核心用途 |
| :--- | :--- | :--- | :--- |
| **AI / Agent 专用组件** | **affectUI** | https://affectui.com | 专为 AI 产品、SaaS 与 Agent 工作流（tool calls、traces、approvals）打造的单文件 React 组件库 |
| **设计系统组件对比** | **Component Gallery** | https://component.gallery | 权威的跨大厂设计系统 UI 组件对比参考画廊，做组件规范前必查 |
| **图标库** | **Hugeicons** | https://hugeicons.com | 海量现代风格矢量图标库（可作为 Lucide 之外的高颜值补充） |
| **视觉配图与背景** | **Lummi** | https://lummi.ai | 高审美免费 AI 摄影与视觉配图库，告别廉价素材感 |
| **视觉配图与背景** | **Backgrounds Supply** | https://backgrounds.supply/freebies | 高质感免费网页背景、渐变纹理与视觉底图 |
| **动效与产品演示** | **Jitter** | https://jitter.video | 轻量级在线 UI 动效设计与一键视频导出工具 |
| **动效与产品演示** | **RecordMee** | https://recordmee.com | 产品录屏、自动缩放与演示视频制作工具 |
| **动效与产品演示** | **3D RecordMee** | https://3d.recordmee.com | 3D 视角产品录屏与炫酷演示视频生成 |
| **视频分镜参考 & MCP** | **Refs.video** | https://refs.video | 逐镜头拆解的真实产品发布视频/Demo 参考库，提供 **`refs.video/mcp`** 供 AI 直接检索分镜 |
| **产品发布页灵感** | **Lounchpad** | https://lounchpad.com | 产品发布页设计与展示灵感参考 |
