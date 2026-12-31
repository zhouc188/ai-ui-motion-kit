# 02. 工作室级 UI 动效设计原则（Motion Engineering）

> 提炼自 `@heyyashd` 完整教程《How to Make AI Animate UI Like a Real Motion Designer》与 Emil Kowalski 的微交互工程实践。
> 核心真相：**动效不是最后撒上去的“装饰”，而是物理规律、几何精度与时间编排的统一体。**

---

## 一、为什么普通 AI 写出的动效像“塑料模板”？

直接让 AI “做一个带动画的卡片”，AI 会把所有参数留在默认值，产生 **4 大 AI 动效露馅特征（The 4 AI Motion Tells）**：

1. **`translateY(20px)` 通用淡入**：所有卡片、标题千篇一律地 `opacity: 0 -> 1` + 向上飘 20px。
2. **紫色霓虹发光与脉冲徽章**：无意义的紫色 glow 或不断闪烁的 `"New"` 标签。
3. **会漂移掉帧的 CSS `@keyframes` 循环**：依赖浏览器定时器驱动，录屏或跨帧拖动时卡顿漂移。
4. **导致布局抖动的跳动数字**：计数器滚动时未启用等宽数字（`tabular-nums`），整行文字左右晃动。

> **自检底线**：如果你的组件同时出现以上 2 条，立刻剥离重做。

---

## 二、真正高级的 UI 动效由哪 6 个维度构成？

参考 iOS 灵动岛（Dynamic Island）、Stripe Checkout 卡片与触感钱包抽屉，顶级 UI 动效共享 6 套严格约束：

1. **表面质感（Surface）**：克制的中性工作室色调（Neutral studio tones），杜绝发脏的蓝灰渐变 slop，全屏仅保留 **1 个主强调色（Hero Accent）**。
2. **同心几何（Concentric Geometry）**：外框圆角与内嵌元素圆角必须严格同心：
   $$R_{\text{inner}} = \max(0,\; R_{\text{outer}} - \text{padding})$$
3. **稳定数字（Numbers）**：所有动态数字必须启用 `font-variant-numeric: tabular-nums`，或使用滚动里程表（Odometer / `NumberFlow`），确保数值变化时零布局抖动。
4. **物理弹簧（Physics）**：使用带有刚度（`stiffness`）、阻尼（`damping`）与质量（`mass`）的真实弹簧模型，而非对称毫秒贝塞尔曲线。
5. **交互编排（Choreography）**：有引导性的光标轨迹、有序的交错入场（Stagger）以及分层交叉淡入（Crossfade），遵循**物理克制（Physical Restraint）——每一拍只突出一个焦点动作**。
6. **确定性导出（Deterministic Export）**：所有动画状态由纯时间函数 `f(t)` 计算，支持 60fps / 120fps 逐帧无损渲染导出。

---

## 三、5 条必须刻进 AI 提示词的黄金法则

### 法则 1：在物理 UI 上彻底消灭 `ease-in-out`
真实世界的物体不会按对称的 `ease-in-out` 曲线运动。按组件“物理重量”匹配弹簧参数：

| 交互场景 | 物理体感 | Motion / Spring 建议参数 |
| :--- | :--- | :--- |
| 指针跟随 / 按钮按压反馈 | 紧致、零延迟、跟手 | `stiffness: 450, damping: 35, mass: 0.8` |
| 卡片 / 徽章 / 小组件落位 | 清脆、带一丝克制回弹 | `stiffness: 300, damping: 24, mass: 1.0` |
| 大面板 / 抽屉 / 底部弹窗 | 沉稳、柔和、无多余晃动 | `stiffness: 200, damping: 28, mass: 1.1` |
| 纯 CSS 降级方案 | 快启慢收的非对称减速 | `cubic-bezier(0.22, 1, 0.36, 1)` |

### 法则 2：永远不要在 50% 进度硬切状态文案
当按钮从 `"Monthly"` 变为 `"Lifetime"`，或 `"Claim"` 变为 `"Claimed"` 时，严禁在动画中点直接替换文本导致突兀跳变。正确做法是**将两个状态叠加在同一占位槽内，通过透明度和轻微位移/模糊进行交叉淡入（Crossfade）**。

### 法则 3：先修几何与排版，再动第一像素
如果卡片的内外圆角不同心、间距不对齐、数字变动时宽度在跳，再顶级的缓动曲线也救不了廉价感。

### 法则 4：坚持物理克制，拒绝全屏同时弹跳
告诉 AI “做动态一点”，它容易让页面上每个元素同时起飞。一次交互只保留 **1 个清晰的视觉焦点动作**，其余元素作为配角轻微响应或保持静止，质感会直接提升一个量级。

### 法则 5：用乱序跳帧测试（Out-of-Order Scrubbing）验证确定性
对于需要录屏、做产品 Demo 或通过 `d3motion.pro` 导出 60/120fps 视频的动画：
- 暴露统一的确定性渲染钩子：`window.d3Motion.renderAt(t)`。
- **验收测试**：直接跳到 `t = 3.2s`，再瞬间跳回 `t = 0.4s`。如果两帧不能每次都渲染出像素级一致的结果，说明你的动画依赖了定时器而非纯数学时间函数，导出时必然卡顿。

---

## 四、双引擎选型决策：`Motion` vs. `GSAP`

很多 AI 在写复杂页面时会混用或选错动画引擎。按**驱动模式**严格分工：

| 维度 | `Motion` (`motiondivision/motion`) | `GSAP` (`greensock/GSAP` + `greensock/gsap-skills`) |
| :--- | :--- | :--- |
| **核心驱动** | **状态与物理驱动**（React 状态变化、手势、弹簧） | **时间轴与滚动驱动**（多段精准编排、电影级叙事） |
| **最擅长场景** | 按钮按压回弹、弹窗/抽屉过渡、`layoutId` 共享元素形变、拖拽手势 | 官网长页 `ScrollTrigger` 钉住/视差转场、复杂多轨时间轴、SVG 路径编排 |
| **配套 AI Skill** | `emilkowalski/skills`（微交互曲线与手感） | `greensock/gsap-skills`（官方防踩坑规范，如 React 下强制使用 `useGSAP()` 避免泄漏） |
| **工程铁律** | 组件内交互默认选 Motion，不手写复杂关键帧 | 涉及多段滚动叙事/时间轴同步时切换 GSAP，并加载官方 `gsap-skills` |
