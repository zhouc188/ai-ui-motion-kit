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

---

## 四、品牌参考不等于项目规范：先检查 Token，再导出

- [Awesome DESIGN.md](https://github.com/VoltAgent/awesome-design-md/tree/990a5dcc995de6690a4af28ad65c2cad0b2eb475)（MIT）适合比较不同品牌的设计文档写法。把它当参考资料，不要直接覆盖已确定的项目 `DESIGN.md`；品牌标识、专有字体及图像的使用权限仍需单独核对。先提取可迁移的原则，再按本项目的语义、间距、颜色和交互状态落地。
- [Google DESIGN.md 0.4.0](https://github.com/google-labs-code/design.md/tree/0.4.0)（Apache-2.0）通过 YAML Token 与 Markdown 说明表达设计系统，并提供 lint、diff、export。当前仓库的纯 Markdown 模板并不自动符合其结构化格式；只在项目明确采用该格式时使用该校验流程，不为工具自动迁移现有规范。
- 改动结构化 Token 时，先检查引用和差异，再导出；即使 export 成功，仍不能推定 lint 通过。已安装且批准的固定版本工具可分别运行 `designmd lint DESIGN.md`、`designmd diff DESIGN-before.md DESIGN.md`，阅读实际 findings 后才决定是否导出。不要借此自动拉取或执行新依赖。

### 独立自查：颜色没变，引用仍可能失效

在虚构测试文档中定义 `colors.action` 为 `#174563`，组件 `button-primary` 的 `backgroundColor` 引用 `{colors.action}`。只把颜色键改名为 `colors.brand`、保留原值且不修改引用。

预期：diff 应报告颜色键删除与新增；lint 应标记旧引用无法解析。不应因为画面颜色看起来一致或 export 返回成功就通过。修复引用后重新 lint/diff，再用真正的页面核验按钮各状态、键盘焦点及对比度。此例只验证引用关系，不是完整的设计规范或无障碍验收。

验证范围：已核对上游 0.4.0 README 中的 lint / diff / export 行为，并手工检查上述两版虚构键和引用；未安装或运行 CLI，也未在实际项目中迁移或测试。不同版本的格式及检查规则以对应版本文档为准。
