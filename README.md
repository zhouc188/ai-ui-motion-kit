# AI UI & Motion Craft Kit (`ai-ui-motion-kit`)

> 一套专为 AI 编程助手（Antigravity、Claude Code、Codex、Cursor、Muse 等）打造的 **UI 设计规范 + 物理级 UI 动效工程 + 开源组件选型** 知识库与技能包（Skills）。
> 彻底告别“紫色渐变 + 大圆角卡片 + Emoji 堆砌 + `ease-in-out` 廉价淡入”的 AI 塑料感界面。

---

## 为什么做这个项目？

现在的 AI 写前端代码已经非常快，但成品质量的天花板取决于 **设计规范（Design System）**、**动效物理规律（Motion Physics）** 和 **成熟组件复用（Don't Reinvent the Wheel）**。

本项目将社区精选的 **17 篇高价值 UI/动效实战资料** 系统化沉淀为 AI 可秒级检索、直接加载执行的 GitHub 知识仓库，包含：

- **🤖 3 个即插即用的 AI Skills**（`skills/`）：可直接挂载到 Antigravity / Claude Code / Codex。
- **📚 7 篇结构化核心文档**（`docs/`）：覆盖大厂设计系统、动效物理法则、动效术语词典、35+ 开源轮子矩阵、Anti-Slop 验收清单、Agent 动效工作室 20 仓库全链路，以及空间层级与液态玻璃（Liquid Glass）深度工程分析。
- **🧩 开箱即用的模板与提示词**（`templates/` & `prompts/`）：`DESIGN.md` 标准模板 + 5 套高频可直接复制的 Prompt。
- **🗂️ 机器可读检索表**（`registry/catalog.json` & `llms.txt`）：方便 AI Agent 或脚本按标签快速过滤工具、技能和动效术语。

---

## 目录结构

```text
ai-ui-motion-kit/
├── README.md                              # 项目总览与快速上手
├── AGENTS.md                              # 通用 AI Agent 行为准则（开箱即用）
├── llms.txt                               # LLM / Agent 轻量级全文索引
├── SOURCES.md                             # 17 篇原始 X (Twitter) 资料来源归档
├── skills/                                # 可直接安装给 AI 的标准 Skill 包
│   ├── ui-design-system/SKILL.md          # 设计体系选型、DESIGN.md 与 Token 约束
│   ├── ui-motion-designer/SKILL.md        # 物理弹簧动效、几何约束与确定性渲染
│   └── ui-component-selector/SKILL.md     # 开源组件与生产兜底库决策矩阵
├── docs/                                  # 系统化知识文档
│   ├── 01-design-systems.md               # 6 大官方设计规范 + 300 品牌设计语言画廊
│   ├── 02-motion-design-principles.md     # 工作室级 UI 动效设计 5 大黄金法则
│   ├── 03-motion-vocabulary.md            # AI 能精准听懂的 UI 动效专业术语词典
│   ├── 04-component-and-library-stack.md  # 35+ 开源组件、动效库、兜底库与工作台全集
│   ├── 05-anti-slop-and-qa-checklist.md   # 去 AI 味自检与 Playwright/axe-core 验收清单
│   ├── 06-agent-motion-studio-and-assets.md # 20 仓库 Agent 动效工作室全链路 + 10 个设计师宝藏网站
│   └── 07-spatial-hierarchy-and-liquid-glass.md # 空间层级、液态玻璃光学原理与深层去 AI 味分析
├── templates/
│   └── DESIGN.template.md                 # 项目根目录 DESIGN.md 标准模板
├── prompts/                               # 可直接复制给 AI 的实战提示词
│   ├── bootstrap-design-system.md         # 读取 6 大规范自动生成 DESIGN.md + Skill
│   ├── setup-ui-studio-stack.md           # 一键为 Agent 装配开源 UI/UX 工作室栈
│   ├── refactor-with-reference.md         # 参考组件/截图重构页面（保留业务逻辑）
│   ├── animate-like-motion-designer.md    # 用物理弹簧和确定性时间编排微交互动效
│   └── de-slop-with-spatial-rules.md      # 用具体物理空间规则替代模糊的“去掉 AI 味”
└── registry/
    └── catalog.json                       # 全量资源的结构化 JSON 数据库
```

---

## AI 快速接入指南

### 1. 零配置：让任意 AI Agent 直接读取
在你的对话或任务指令中直接引用本仓库路径或 URL：
> “先阅读 `llms.txt` 和 `AGENTS.md`，根据当前项目类型加载 `skills/` 下对应的 Skill，严格按照其中的设计系统、动效物理规则和开源组件选型来构建页面。”

### 2. 作为 Skills 安装到 Antigravity / Claude Code / Codex
将 `skills/` 目录下的三个子目录复制到你的全局或项目 Skills 目录：

```bash
# 示例：安装到项目级 skills 目录
cp -r skills/ui-design-system skills/ui-motion-designer skills/ui-component-selector <your-project>/.agents/skills/

# 或安装到 Antigravity / Codex 全局 skills 目录
cp -r skills/* ~/.agents/skills/
```

### 3. 在新项目中初始化 `DESIGN.md`
复制 `templates/DESIGN.template.md` 到你的项目根目录并重命名为 `DESIGN.md`，或使用 `prompts/bootstrap-design-system.md` 让 AI 根据项目定位自动填充。

---

## 核心知识速览

| 模块 | 解决什么痛点 | 核心入口 |
| :--- | :--- | :--- |
| **大厂与品牌设计系统** | 告别凭感觉调间距、对齐和配色 | [01-design-systems.md](docs/01-design-systems.md) |
| **工作室级动效工程** | 告别千篇一律的 `ease-in-out` 与淡入抖动 | [02-motion-design-principles.md](docs/02-motion-design-principles.md) |
| **动效专业术语词典** | 解决“脑里有画面，嘴上说不清”的表达障碍 | [03-motion-vocabulary.md](docs/03-motion-vocabulary.md) |
| **开源组件与生产兜底栈** | 拒绝让 AI 浪费 Token 重复造轮子、漏掉边界态 | [04-component-and-library-stack.md](docs/04-component-and-library-stack.md) |
| **去 AI 味与浏览器验收** | 杜绝廉价 AI 模板感，落地真机截图与无障碍验收 | [05-anti-slop-and-qa-checklist.md](docs/05-anti-slop-and-qa-checklist.md) |
| **Agent 动效工作室与素材库** | 打通 Figma→代码、GSAP/3D、HTML 转视频、配音字幕与视觉素材 | [06-agent-motion-studio-and-assets.md](docs/06-agent-motion-studio-and-assets.md) |
| **空间层级与液态玻璃深度分析** | 根治“局部精致、整体 AI 味”：扁平内容层、玻璃即交互、超椭圆与三段式形变 | [07-spatial-hierarchy-and-liquid-glass.md](docs/07-spatial-hierarchy-and-liquid-glass.md) |

---

## 资料来源与致谢

本项目系统整理并二次提炼自 17 篇社区创作者在 X (Twitter) 分享的实战经验与开源清单，完整出处见 [SOURCES.md](SOURCES.md)。

## License

MIT
