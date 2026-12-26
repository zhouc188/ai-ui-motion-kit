# 01. 官方设计系统与品牌设计语言体系

> 核心理念：不要让 AI 每次“凭感觉”画页面。苹果、谷歌、微软、IBM、Atlassian 与蚂蚁集团早已将十余年积累的间距、栅格、排版与响应式规则写成免费公开的设计说明书。让 AI 先读规范、再写代码，能一次性消除 80% 的对齐与排版返工。

---

## 一、6 套大厂官方设计规范对比

| 设计系统 | 维护方 | 官方入口 | 核心强项 | 最适用场景 |
| :--- | :--- | :--- | :--- | :--- |
| **Apple Human Interface Guidelines (HIG)** | Apple | https://developer.apple.com/design/human-interface-guidelines/ | 克制的留白哲学、清晰的视觉层级、细腻的触控与跨设备适配规范 | 个人网站、消费级 App、移动端优先产品 |
| **Material Design 3 (MD3)** | Google | https://m3.material.io/ | 规范的响应式断点与 Canonical Layout 模板、动态色彩与 Elevation 层级 | 手机 / 平板 / 桌面多端响应式 Web 与 App |
| **Microsoft Fluent 2** | Microsoft | https://fluent2.microsoft.design/ | 严谨的 4px 间距体系、通透的表面层级（Acrylic/Mica）与组件关系控制 | 效率工具、桌面客户端、协作软件 |
| **IBM Carbon Design System** | IBM | https://carbondesignsystem.com/ | 2px–64px 精密间距刻度、高信息密度排版与清晰的数据表格规范 | 企业级应用、数据看板、开发者控制台 |
| **Atlassian Design System** | Atlassian | https://atlassian.design/ | 面向超大型复杂产品的全局间距与状态管理，保证几十个页面风格一致 | 团队协作软件、项目管理、复杂工作台 |
| **Ant Design** | Ant Group | https://ant.design/ | 经典的 24 栏栅格系统与成熟的中后台表单/表格交互范式 | 管理后台、数据看板、B 端 SaaS 产品 |

### 项目选型黄金组合（不要全部塞给 AI）

- **个人网站 / 消费级应用 / 移动端产品**：`Apple HIG` + `Material Design 3`
- **SaaS 产品 / 管理后台 / 数据看板**：`IBM Carbon` + `Ant Design`
- **效率工具 / 团队协作软件**：`Microsoft Fluent 2` + `Atlassian Design`

---

## 二、300 家知名品牌设计语言画廊（解决“廉价 AI 味”）

如果项目追求更强的品牌辨识度（而非通用大厂中后台风格），可直接参考 **Stringers 300+ 品牌设计语言画廊**：

- **在线画廊（免费免登录）**：https://stringers.io/brands/
- **开源仓库**：https://github.com/komako-workshop/stringers
- **核心价值**：将 Apple、Linear、Claude、Opal、National Geographic、Vogue、Nothing 等 300 家知名品牌的设计语言，拆解为结构化的 **色板比例 + 字体规则 + 真实跨界 App 实装图 + 可直接复制给 AI 的 `DESIGN.md` 风格指令**。

---

## 三、标准落地工作流：`DESIGN.md` 驱动开发

1. **选型**：根据项目定位，从上述 6 套大厂规范或 300 家品牌画廊中锁定 **唯一主规范**（避免不同体系的圆角、间距和阴影互相打架）。
2. **沉淀**：在项目根目录生成 `DESIGN.md`（可使用 `templates/DESIGN.template.md`），明确固化 6 项核心规则：
   - 栅格布局系统（12 栏 / 24 栏、最大宽度、Gutter）
   - 间距刻度（Spacing Scale）
   - 组件对齐规则
   - 视觉层级（Typography、Color、Elevation）
   - 留白原则
   - 响应式断点规则
3. **强制约束**：后续每次新建或修改页面前，先读取 `DESIGN.md`，严禁随意写死魔数（如 `13px`、`19px` 圆角或未定义的颜色）。
4. **真机截图闭环**：页面改动后在真实浏览器中渲染并截图检查桌面端与移动端的对齐、留白与层级，发现问题自动修正。
