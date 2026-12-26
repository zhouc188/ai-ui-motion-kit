# Prompt: 用动效设计师的物理标准制作交互组件

> 来源：`@heyyashd`（`d3motion-pro` 方法论）+ `@CodeYuSheng`（动效专业术语）
> 适用场景：制作高质感交互卡片、产品 Demo Widget、仪表盘微交互或可 60/120fps 导出的 HTML 动效。

```text
请严格按照 skills/ui-motion-designer/SKILL.md 的规则，帮我实现以下交互组件与动效：
- 组件内容：[用 2–3 句话描述卡片展示什么、用户点击/悬停/拖拽什么、最终落到什么状态]
- 期望动效术语（可选）：[如 Gooey Effect / Shared Layout Transition / Odometer Counter / Magnetic Button / Spotlight Border]

必须遵守的 5 条硬性约束：
1. 严禁在物理 UI 上使用默认 ease-in-out；必须使用带 stiffness/damping/mass 的物理弹簧参数（指针跟随紧致无延迟、卡片落位带一丝克制回弹、大面板沉稳柔和）。
2. 状态文案切换（如 Monthly -> Lifetime）必须使用叠层 Crossfade，严禁在 50% 进度硬切文本。
3. 先修几何再做动效：内外圆角严格满足同心公式 R_inner = max(0, R_outer - padding)，所有动态数字启用 tabular-nums（或滚动里程表）保证零布局抖动。
4. 杜绝 4 大 AI 动效露馅特征（通用 translateY(20px) 淡入、紫色脉冲发光、漂移 CSS @keyframes、跳动计数器），坚持物理克制——每一拍只有一个核心焦点动作。
5. （如用于视频/Demo 导出）用纯时间函数驱动状态并暴露 window.d3Motion.renderAt(t)，确保乱序跳帧（如 t=3.2s -> t=0.4s）渲染结果像素级一致。
```
