# Prompt: 一键为 Agent 装配开源 UI/UX 设计工作室栈

> 来源：`@lwssfxhj` / `@double_burger_2` / `@wuyi_ai`
> 适用场景：初始化前端项目或为 AI Agent 配置长期生效的组件复用与验收能力。

```text
请阅读本仓库的 docs/04-component-and-library-stack.md 与 skills/ui-component-selector/SKILL.md，检查当前项目技术栈与环境兼容性，按需配置适合本项目的开源工具栈。

核心原则：
1. 优先复用成熟的开源组件（如 shadcn/ui、Radix UI、Lucide、Motion、Sonner、cmdk、NumberFlow、Embla Carousel、dnd kit、TanStack Table、Floating UI 等），绝不浪费 Token 从零手搓基础交互原语。
2. 补齐 AI 写页面常漏的生产兜底能力（如 ThumbHash 图片占位、TanStack Query 断网重试、react-error-boundary 崩溃兜底、Zod 表单校验、Zundo 撤销重做等）。
3. 将设计规范、审美原则、组件选型、交互动效与验收流程整理为可复用的前端设计 Skill。
4. 以后每次新建或修改页面后，主动使用 Playwright（及 axe-core 无障碍审计）检查电脑端和移动端的视觉效果、交互体验与功能完整性，发现问题自行修复，并提供实际页面截图供我验收。
```
