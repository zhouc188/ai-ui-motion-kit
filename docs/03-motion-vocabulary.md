# 03. UI 动效专业术语词典（让 AI 一听就懂）

> 灵感源自 `@CodeYuSheng` 的真实痛点：“点一下加号，两边各冒出一个按钮，分开的时候中间还得拉个丝”——折腾半天发现这叫 **液态融合（Gooey Effect）**。
> 给 AI 提动效需求时，**说出一个精准的英文专业术语，胜过 200 字的大白话描述。**

---

## 高频 UI 动效术语速查表

| # | 英文专业术语 | 中文俗称 | 视觉画面与体感 | 核心技术实现 | 直接丢给 AI 的 Prompt 短语 |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | **Gooey Effect / Metaball** | 液态融合 / 拉丝融合 | 两个按钮或圆点靠近、分离时像水滴一样互相吸引拉丝粘连 | SVG 滤镜 `feGaussianBlur` + `feColorMatrix` 拉高 Alpha 对比度 | `"Use a Gooey Effect (SVG feGaussianBlur + feColorMatrix alpha threshold) so the sub-buttons stretch and merge smoothly when expanding from the FAB."` |
| 2 | **Shared Layout Transition / Morphing** | 共享元素形变 | 点击缩略卡片或 Tab 指示条时，元素平滑变形并移动到新位置，无缝衔接 | Motion `layoutId` 或原生 View Transitions API | `"Implement a Shared Layout Transition (layoutId morphing) so the active pill / card seamlessly morphs into the detail view."` |
| 3 | **Magnetic Button / Cursor Pull** | 磁吸按钮 | 鼠标靠近按钮时，按钮像被磁铁吸引一样微微向光标偏移，移开后弹簧回弹 | 计算指针相对中心偏移 + 高刚度弹簧 `transform` | `"Add a subtle Magnetic Button effect that pulls slightly toward the pointer within a 12px radius and springs back on leave."` |
| 4 | **Odometer / Rolling Counter** | 滚动里程表数字 | 价格、数据指标变动时，每一位数字像机械里程表一样垂直滚轮切换 | `NumberFlow` 或逐位列容器 + `tabular-nums` | `"Animate metric changes with a rolling Odometer counter using tabular-nums (or NumberFlow) with zero horizontal layout shift."` |
| 5 | **Staggered Cascade** | 交错级联入场 | 列表、卡片网格按 40–60ms 的微小时间差依次优雅浮现，形成节奏感 | Motion `staggerChildren: 0.05` 或 CSS `--i` delay | `"Use a crisp Staggered Cascade (45ms stagger) with subtle opacity + 8px vertical settle, avoiding heavy bounce."` |
| 6 | **Spotlight / Border Beam** | 聚光灯跟随边框 | 鼠标在 Bento 卡片网格上移动时，卡片细边框与背景泛起柔和的聚光灯高光 | CSS 变量 `--mouse-x/--mouse-y` + `radial-gradient` 遮罩 | `"Add a subtle pointer-tracking Spotlight Border on card hover using a soft radial-gradient mask."` |
| 7 | **3D Perspective Tilt** | 3D 视差倾角卡片 | 鼠标悬浮在卡片不同角落时，卡片按真实物理杠杆发生轻微 3D 倾斜与反光 | `perspective(1000px)` + `rotateX/rotateY` 弹簧插值 | `"Apply a restrained 3D Perspective Tilt (max ±6deg) with a subtle specular glare tracking the pointer."` |
| 8 | **Kinetic / Split-Text Reveal** | 动力学逐字揭示 | 首屏大标题按词或按行从底部遮罩（overflow hidden）中俐落滑出 | 行/词容器 `overflow: hidden` + `translateY(100% -> 0)` | `"Use a masked Split-Text Reveal (line-by-line clip reveal) for the hero headline with asymmetric deceleration."` |
| 9 | **Scroll-Linked Parallax / Scrub** | 滚动驱动视差 | 动效进度与页面滚动条 1:1 实时绑定（而非滚到位置才触发一次播放） | Motion `useScroll` + `useTransform` 或 CSS `animation-timeline: scroll()` | `"Bind the hero mockup scale and elevation directly to scroll progress (Scroll-Linked Scrub) instead of a one-shot trigger."` |
| 10 | **Crossfade State Swap** | 分层状态交叉淡入 | 按钮从“提交”变“已提交”、切换月付/年付时，新旧文案叠层柔和过渡不硬切 | 绝对定位双层槽位 + `AnimatePresence mode="popLayout"` | `"Use a layered Crossfade State Swap with slight blur dissolve—never snap text at 50% progress."` |
| 11 | **Skeleton Shimmer** | 骨架屏流光加载 | 数据加载中展示与真实布局同尺寸的灰色占位块，表面扫过柔和流光 | `linear-gradient` 位移 + `ThumbHash` 图片模糊占位 | `"Show layout-matched Skeleton Shimmer placeholders (and ThumbHash for images) to prevent CLS layout jumps."` |
| 12 | **Spring Tactile Press / Squish** | 触感弹簧按压 | 按下按钮或开关时有轻微压缩反馈，松手后瞬间清脆回弹 | `whileTap={{ scale: 0.97 }}` + 高刚度弹簧 | `"Add tactile press feedback (scale 0.97 on press, crisp spring release) so controls feel physically responsive."` |

---

## 使用技巧

- **组合公式**：`[目标组件] + [专业动效术语] + [物理克制约束]`
- **示例**：“给我的定价卡片切换开关加上 **Shared Layout Transition**，价格数字用 **Odometer Rolling Counter**（启用 `tabular-nums`），按钮状态变更用 **Crossfade State Swap**，全部使用克制的弹簧物理，不要 `ease-in-out`。”
