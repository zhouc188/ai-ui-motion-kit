# Curated Sources Archive

本项目最初的知识体系、技能规则、开源清单与实战提示词整理自以下 16 条社区分享（X / Twitter）；后续独立核查的公开项目及官方文档另列于下方：

| # | 作者 | 原始链接 | 核心主题 | 沉淀位置 |
| :-: | :--- | :--- | :--- | :--- |
| 1 | `@python_xxt` (引用 `@Jackmudr`) | https://x.com/python_xxt/status/2136673769246830930 | 6 套大厂官方设计规范（Apple HIG、MD3、Fluent 2、IBM Carbon、Atlassian、Ant Design）+ 生成 `DESIGN.md` 与设计 Skill 的完整 Prompt | `docs/01-design-systems.md`, `skills/ui-design-system/SKILL.md`, `prompts/bootstrap-design-system.md` |
| 2 | `@seanaiux` | https://x.com/seanaiux/status/2136600375356502254 | 视觉风格演进反思（“还记得什么时候这被视为未来感设计吗？”——提醒设计师与 AI 区分历久弥新的物理质感与过时的炫技装饰） | `docs/05-anti-slop-and-qa-checklist.md` |
| 3 | `@heyyashd` | https://x.com/heyyashd/status/2130575302044827696 | 长文完整教程：《How to Make AI Animate UI Like a Real Motion Designer (Full Course)》——6 大维度、5 条黄金法则、4 大 AI 动效露馅特征与 `d3motion-pro` 确定性 `renderAt(t)` 渲染 | `docs/02-motion-design-principles.md`, `skills/ui-motion-designer/SKILL.md`, `prompts/animate-like-motion-designer.md` |
| 4 | `@heyyashd` | https://x.com/heyyashd/status/2136543037195194471 | 一句 Prompt + 一张参考图 5-6 分钟复刻物理交互组件；免费下载 Grid Bento 动效与 D3 Motion 技能包（`https://heyyashd-skills.pages.dev`） | `docs/04-component-and-library-stack.md`, `prompts/refactor-with-reference.md` |
| 5 | `@awe0_io` | https://x.com/awe0_io/status/2136684964125241642 | “AI 写页面总漏的 10 个生产兜底库”：thumbhash、react-hot-toast、TanStack Query、Uppy、react-error-boundary、Fuse、Zod、Zundo、react-idle-timer、boring-avatars | `docs/04-component-and-library-stack.md`, `skills/ui-component-selector/SKILL.md`, `docs/05-anti-slop-and-qa-checklist.md` |
| 6 | `@CodeYuSheng` | https://x.com/CodeYuSheng/status/2136592619593748944 | 解决“知道想要什么动效却叫不出名字”的表达痛点（如液态融合 Gooey Effect），用精准专业动效名词直接驱动 AI | `docs/03-motion-vocabulary.md`, `skills/ui-motion-designer/SKILL.md` |
| 7 | `@wuyi_ai` | https://x.com/wuyi_ai/status/2136383194429640867 | 别浪费 Token 手搓组件：10 个高复用开源 UI 轮子（Sonner、cmdk、Input OTP、NumberFlow、Embla Carousel、dnd kit、DayPicker、React Dropzone、TanStack Table、Floating UI） | `docs/04-component-and-library-stack.md`, `skills/ui-component-selector/SKILL.md` |
| 8 | `@double_burger_2` | https://x.com/double_burger_2/status/2127367679514394754 | 17 个免费开源仓库配齐整套 AI UI/UX 工作室（4 个审美与动效 Skill + 原型/基础组件 + 微交互与图表 + Storybook/Playwright 验收） | `docs/04-component-and-library-stack.md`, `prompts/setup-ui-studio-stack.md` |
| 9 | `@lwssfxhj` | https://x.com/lwssfxhj/status/2135463881267110356 | 17 个免费开源 UI/UX 工作室栈补充版（新增 Fontsource 开源字体与 axe-core 无障碍自动检查）+ 一键懒人配置 Prompt | `docs/04-component-and-library-stack.md`, `prompts/setup-ui-studio-stack.md`, `docs/05-anti-slop-and-qa-checklist.md` |
| 10 | `@DZhao63405` | https://x.com/DZhao63405/status/2133215680132780331 | 高颜值 UI 工作台 `https://screenbench.dev/studio/`：一键复制喜欢的 UI，交给 Agent 轻松复刻，告别塑料感 | `docs/04-component-and-library-stack.md`, `registry/catalog.json` |
| 11 | `@Leviwoyun` | https://x.com/Leviwoyun/status/2136088233465561484 | 免费组件库 `https://mose.lol/`：96 个精选组件，支持直接点击【复制 AI 提示词】带走 | `docs/04-component-and-library-stack.md`, `registry/catalog.json` |
| 12 | `@stringers_cn` | https://x.com/stringers_cn/status/2130279151684952288 | 300 家知名品牌设计语言画廊（`https://stringers.io/brands/`，开源仓库 `komako-workshop/stringers`）：色板比例 + 字体规则 + 实装图 + 可直接复制给 AI 的风格指令 | `docs/01-design-systems.md`, `docs/04-component-and-library-stack.md` |
| 13 | `@halfxai` | https://x.com/halfxai/status/2136747251951350206 | 去廉价 AI 味的 6 个高颜值前端动效组件库（Magic UI、React Bits、Aceternity UI、Motion Primitives、Animate UI、Cult UI）+ 参考组件重构 Prompt | `docs/04-component-and-library-stack.md`, `prompts/refactor-with-reference.md` |
| 14 | `@stopslopai` | https://x.com/stopslopai/status/2136758397701636555 | 视频清单《Your agent can be a motion studio. It just needs these 20 repos》：覆盖 Codex Plugins、`$imagegen`/`$hatch-pet`、Remotion、HyperFrames、Sora、Game Studio (R3F+Rapier)、Shap-E、Three.js、Figma Motion、`LottieFiles/motion-design-skill`、GSAP、Motion、`$speech`/openai.fm/Whisper、Apps SDK 与 FFmpeg | `docs/06-agent-motion-studio-and-assets.md`, `skills/ui-motion-designer/SKILL.md`, `registry/catalog.json` |
| 15 | `@Huahuazo` | https://x.com/Huahuazo/status/2136664044920774854 | 设计师值得收藏的设计与动效网站清单：RecordMee / 3D RecordMee、Lounchpad、affectUI、Hugeicons、Jitter、Lummi、Backgrounds Supply、Component Gallery、Refs.video（含 MCP） | `docs/06-agent-motion-studio-and-assets.md`, `skills/ui-component-selector/SKILL.md`, `registry/catalog.json` |
| 16 | `@double_asa` (Douasa) | https://x.com/double_asa/status/2136793813272162596 | 长文深度剖析《如何用 AI 做出一套没有 AI 味的液态玻璃 UI？》+ 开源规范 `Duoasa/Liquid-Glass-Design-Spec`：揭示“局部精致、整体 AI 味”的空间根因，提出扁平内容层、玻璃即交互暗示、超椭圆连续曲率、茶色晕染衬底、三段式液态形变协议与收敛 Token 体系 | `docs/07-spatial-hierarchy-and-liquid-glass.md`, `prompts/de-slop-with-spatial-rules.md`, `skills/ui-design-system/SKILL.md`, `skills/ui-motion-designer/SKILL.md`, `docs/05-anti-slop-and-qa-checklist.md` |

## 补充公开资料：设计参考与 Token 验证

- [VoltAgent/awesome-design-md，固定版本](https://github.com/VoltAgent/awesome-design-md/tree/990a5dcc995de6690a4af28ad65c2cad0b2eb475)（MIT）：品牌参考文档的组织方式，不复制品牌资产。
- [Google DESIGN.md 0.4.0 README](https://github.com/google-labs-code/design.md/blob/0.4.0/README.md)（Apache-2.0）：结构化 Token、lint、diff、export 的职责与返回值；对应原创自查：[设计参考与 Token 验证](docs/01-design-systems.md)。
