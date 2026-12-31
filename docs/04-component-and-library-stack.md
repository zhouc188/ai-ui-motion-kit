# 04. 开源 UI 组件、动效库与生产兜底全集

> 核心铁律：**“优先复用成熟的开源组件，别动不动就让 AI 从零重新发明轮子。”**
> 以下清单完整整合自多篇社区精选（去重并按工程阶段分层），配齐即相当于一整套免费的资深 UI/UX 设计工作室。

---

## 一、AI 审美与动效规范 Skills（直接喂给 Agent）

| 名称 | 链接 | 核心作用 |
| :--- | :--- | :--- |
| **UI UX Pro Max** | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | 按行业和产品风格自动生成整套配色、字体与界面规范 |
| **Taste Skill** | https://github.com/Leonxlnx/taste-skill | 专治千篇一律的 AI 模板感，提升排版、选字与配图审美 |
| **Impeccable** | https://github.com/pbakaus/impeccable | 内置 62 条界面质量检查规则，让 Agent 自我审美评审与精修 |
| **Emil Kowalski Skills** | https://github.com/emilkowalski/skills | 前 Vercel / Linear 设计工程师总结，专攻微交互曲线、时长与手感 |
| **GSAP Official Skills** | https://github.com/greensock/gsap-skills | GSAP 官方 AI 技能库（20.8k⭐）：教 Agent 正确编排电影级滚动转场、时间轴与 React `useGSAP()` 最佳实践 |
| **D3 Motion & Grid Bento Skills** | https://heyyashd-skills.pages.dev | `@heyyashd` 出品的物理动效 Skill 与 18 个交互式 HTML 动效组件（支持 `d3motion.pro` 60/120fps 导出） |
| **Stringers Brand Systems** | https://github.com/komako-workshop/stringers | 300+ 知名品牌设计语言 `DESIGN.md` 与色板字体画廊（https://stringers.io/brands/） |

---

## 二、原型、样式与基础组件底座

| 名称 | 链接 | 核心作用 |
| :--- | :--- | :--- |
| **shadcn/ui** | https://github.com/shadcn-ui/ui | 源码级拷贝到项目里自由定制，目前 AI 写前端命中率最高的组件体系 |
| **Tailwind CSS** | https://github.com/tailwindlabs/tailwindcss | 原子化类名统一布局、间距与响应式，AI 控制精度最高 |
| **Radix UI** | https://github.com/radix-ui/primitives | 无样式底层交互原语，兜底弹窗、下拉菜单、焦点管理与键盘无障碍 |
| **Lucide** | https://github.com/lucide-icons/lucide | 2000+ 线条干净统一的开源矢量图标，彻底告别廉价 Emoji 堆砌 |
| **Fontsource** | https://github.com/fontsource/fontsource | 海量开源字体支持本地自托管，显著提升排版质感与加载速度 |
| **Chroma.js** | https://github.com/gka/chroma.js | 零依赖色彩数学库：给一个品牌主色，通过 `Lab/LCH/OKLCH` 感知均匀插值与对比度校验自动推导整套高级配色，告别发灰发脏的 sRGB 瞎猜 |
| **Penpot** | https://github.com/penpot/penpot | 开源免费原型设计工具，支持导出前端代码与 Design Tokens |

---

## 三、高颜值动效与视觉冲击组件库（告别塑料感）

| 名称 | 链接 | 最佳适用场景 |
| :--- | :--- | :--- |
| **Motion** | https://github.com/motiondivision/motion | Web 端主力物理动画引擎：弹簧物理、布局过渡、滚动驱动动画 |
| **Paper Shaders** | https://github.com/paper-design/shaders | 零依赖 HTML Canvas/GLSL 着色器材质库（`@paper-design/shaders-react`）：纯代码生成液态金属、MeshGradient、DotOrbit 等高级材质（仅限主视觉焦点区克制使用，低速运行并兼容 `prefers-reduced-motion`） |
| **Magic UI** | https://magicui.design （https://github.com/magicuidesign/magicui） | AI 官网 / SaaS 落地页首屏：动态数字、光效边框、滚动演示 |
| **React Bits** | https://reactbits.dev | 视觉冲击力拉满：液态金属、粒子背景、3D 交互卡片 |
| **Aceternity UI** | https://ui.aceternity.com | 强科技感产品主页与展示区，专治普通页面太素 |
| **Motion Primitives** | https://motion-primitives.com | 抠死微动效细节：按钮反馈、弹窗过渡、文字切换 |
| **Animate UI** | https://animate-ui.com | 工具站与后台面板：给常规 UI 组件直接套上丝滑动画 |
| **Cult UI** | https://cult-ui.com | 脑洞创意交互组件，拒绝和满大街 SaaS 模板撞脸 |
| **NumberFlow** | https://github.com/barvian/number-flow | 极其丝滑的数字滚动动画组件（价格、指标、倒计时必备） |

---

## 四、高频复杂交互控件（严禁手搓）

| 场景 | 推荐库 | 链接 |
| :--- | :--- | :--- |
| 轻提示消息弹窗 | **Sonner** | https://github.com/emilkowalski/sonner |
| 全局命令搜索面板 (`⌘K`) | **cmdk** | https://github.com/dip/cmdk |
| 验证码输入框 | **Input OTP** | https://github.com/guilhermerodz/input-otp |
| 手势与图片轮播图 | **Embla Carousel** | https://github.com/davidjerleke/embla-carousel |
| 看板与列表拖拽排序 | **dnd kit** | https://github.com/clauderic/dnd-kit |
| 日历与日期选择器 | **DayPicker** | https://github.com/gpbl/react-day-picker |
| 文件拖拽上传区 | **React Dropzone** | https://github.com/react-dropzone/react-dropzone |
| 高级数据表格 | **TanStack Table** | https://github.com/TanStack/table |
| 气泡提示与浮层防溢出定位 | **Floating UI** | https://github.com/floating-ui/floating-ui |
| 后台交互数据图表 | **Recharts** | https://github.com/recharts/recharts |

---

## 五、AI 写页面总漏掉的 10 个生产兜底库

| 生产痛点 | 推荐库 | 链接 |
| :--- | :--- | :--- |
| 图片加载模糊占位（防布局跳动） | **ThumbHash** | https://github.com/evanw/thumbhash |
| 保存成功/失败轻提示 | **react-hot-toast** | https://github.com/timolins/react-hot-toast |
| 断网重试、请求缓存与状态同步 | **TanStack Query** | https://github.com/TanStack/query |
| 大文件分片与断点续传 | **Uppy** | https://github.com/transloadit/uppy |
| 组件崩溃白屏兜底 | **react-error-boundary** | https://github.com/bvaughn/react-error-boundary |
| 客户端即时模糊搜索 | **Fuse.js** | https://github.com/krisk/Fuse |
| 类型安全表单与数据校验 | **Zod** | https://github.com/colinhacks/zod |
| 编辑操作撤销 / 重做（Undo/Redo） | **Zundo** | https://github.com/charkour/zundo |
| 长时间无操作超时提醒/自动退出 | **react-idle-timer** | https://github.com/SupremeTechnopriest/react-idle-timer |
| 干净优雅的几何默认头像 | **Boring Avatars** | https://github.com/boringdesigners/boring-avatars |

---

## 六、灵感工作台与“一键复制 AI 提示词”画廊

- **Screenbench Studio**（https://screenbench.dev/studio/）：高颜值 UI 工作台，一键复制喜欢的界面交给 Agent 复刻。
- **Mose.lol**（https://mose.lol/）：96 个免费精选高颜值组件，看中哪个直接点击【复制 AI 提示词】即可带走。
- **Stringers Brands Gallery**（https://stringers.io/brands/）：300 家知名品牌设计语言实装图与一键复制指令。

---

## 七、预览、无障碍与浏览器自动验收

- **Storybook**（https://github.com/storybookjs/storybook）：隔离预览每个组件的默认、加载、报错、禁用状态，逐个精修。
- **axe-core**（https://github.com/dequelabs/axe-core）：自动审计文字对比度、ARIA 标签与键盘无障碍缺陷。
- **Playwright**（https://github.com/microsoft/playwright）：让 Agent 自己拉起真实浏览器、点击测试交互并截图验收桌面与移动端。
