# Prompt: 读取 6 套大厂规范并生成 `DESIGN.md` 与前端设计 Skill

> 来源：`@python_xxt` / `@Jackmudr`
> 适用场景：新项目启动或重构旧项目视觉基础规范时，直接复制以下内容发给 AI 编程助手。

```text
请完整阅读以下 6 套官方设计规范，并结合当前项目的定位、目标用户和技术栈，选择最合适的设计体系（不要混搭冲突体系）：

1. Apple Human Interface Guidelines
   https://developer.apple.com/design/human-interface-guidelines/
2. Google Material Design 3
   https://m3.material.io/
3. Microsoft Fluent 2
   https://fluent2.microsoft.design/
4. IBM Carbon Design System
   https://carbondesignsystem.com/
5. Atlassian Design System
   https://atlassian.design/
6. Ant Design
   https://ant.design/

任务要求：
1. 提取所选设计体系中的关键规则，包括：
   - 栅格布局系统
   - 间距刻度（spacing scale）
   - 组件对齐规则
   - 视觉层级（typography、color、elevation）
   - 留白原则
   - 响应式断点规则
2. 在项目根目录生成一份清晰的 DESIGN.md 文件，记录选定的设计规范与关键 Design Tokens。
3. 将设计规范与视觉检查流程封装成一个可复用的前端设计 Skill（或规则文件），方便后续持续使用。
4. 统一项目中的 Design Tokens，严格禁止随意设置间距、圆角、字号、阴影和组件尺寸，避免不同设计体系之间出现视觉冲突。
5. 以后每次新建或修改前端页面时，必须先读取 DESIGN.md 和设计 Skill；完成后实际渲染页面并截图检查对齐、留白、视觉层级和移动端适配，发现问题后自动修正。

执行要求：
不要只给建议或方案，请直接完成文件创建、Skill 配置和验证。优先保证视觉一致性和专业度。
```
