---
id: rule.common.visual-design
type: rule
status: active
severity: must
scope: common
when: always
when_to_use: 视觉重构、配色与 Design Token 设计、动效设计、多平台 UI 适配或清理 UI 技术债务时
related: [rule.common.product-ux, rule.common.design-sources, rule.common.architecture, task.product-ui-redesign]
---

# 视觉设计、Design Token、动效与 UI 工程规范

视觉设计服务于品牌识别、信息层级与操作效率，目标是达到成熟商业产品完成度，而不是生成模板化的视觉 Demo。

## 必须

### 1. 严禁模板化 AI 视觉风格

- 严禁无语义地滥用紫蓝配色、紫蓝渐变、霓虹发光、装饰性渐变背景与浮动粒子。
- 严禁过度依赖大面积毛玻璃、半透明叠层、统一大圆角与无目的装饰图形来制造「高级感」。
- 视觉质感必须来自**克制的色彩逻辑、清晰的信息层级、排版节奏、留白比例与细节一致**；任何装饰效果都必须有明确功能目的。

### 2. 实证设计参考研究

- **严禁凭空编造配色或仅凭对某品牌的印象声称已完成调研。**
- 设计前必须实际研究优秀商业产品、成熟开源项目与专业设计体系（如 GitHub Primer、Linear、Raycast、Notion 及对应垂直领域的成熟产品；具备网络能力时实际查看参考项目、界面与设计案例）。
- 记录参考来源、具体借鉴点（色彩协调逻辑、中性色层级、留白与排版、具体页面信息组织、交互细节）以及结合自身定位的取舍决策。
- 针对具体页面寻找对应领域的最佳参考，最终提炼自身品牌语言，**禁止机械复刻**。

### 3. 完整 Design Token 体系

不得只定义零散的「背景色 / 卡片色 / 文字色」。必须建立可持续维护、覆盖明暗双主题的正式 Token 体系：

- **色彩 Token**：Brand、Primary、Secondary、Semantic（成功/警告/错误/信息）、Interactive States（悬停/按压/选中/聚焦/禁用）、Light Theme 与 Dark Theme。
- **精细中性色层级**：必须按视觉深度明确区分主页面背景、次级内容背景、浮层背景、卡片表面、输入框背景、分隔线与边框、主标题、正文、辅助说明、禁用文本之间的明暗对比关系。
- **基础度量 Token**：Typography（字体族、字号层级、字重、行高）、Spacing、Radius、Border、Elevation / Shadow、Icon 风格与尺寸、图片比例与内容密度。
- 同一品牌体系下，允许不同内容域拥有适度差异化的视觉表达，避免跨页面单调或割裂。

### 4. Motion Design System（动效规范）

- 动效必须服务于**空间连续性、操作结果反馈、状态切换、面板展开收起、手势响应与导航层级转换**；禁止仅为「看起来有动画」而给所有组件加动效。
- 必须建立统一动效参数表，按操作类型区分参数（而非全局共用同一时长与曲线）：Duration、Easing、Spring Parameters、Transition Type、Motion Distance、Scale Range、Opacity、Gesture Response、Interruption Behavior。
- 必须保证动画性能、可中断性，并尊重系统的**减少动态效果（Reduce Motion）**设置。
- 严禁滥用大范围实时模糊、持续发光、浮动装饰与无意义粒子效果。

### 5. 多平台品牌统一与原生差异化

- 跨平台（如 Android、HarmonyOS、iOS、Windows、Web、TV 等）**统一的是品牌语言、Design Token、信息架构与核心业务体验**，**不追求跨平台像素级一致**。
- 必须尊重设备形态与系统原生习惯：
  - **手机**：触控、单手操作、竖屏优先。
  - **平板**：双栏/多栏布局与内容密度调整。
  - **桌面（Windows 等）**：鼠标/键盘交互、多窗口与宽屏布局。
  - **大屏 / TV**（若支持）：焦点导航与遥控器交互。
  - **系统原生**：尊重各平台原生导航、手势与控件习惯（如 ArkUI、iOS、Material 等）。

### 6. UI 工程治理与债务清零

- **清理替换，严禁叠加覆盖**：禁止在既有 CSS、Modifier 或样式规则上无限叠加覆盖；禁止为做新视觉而不断新建同类重复组件。
- 必须系统审查并清理：重复组件、重复样式、失效组件、未使用 Token、硬编码颜色/尺寸/间距/圆角/字体、组件职责混乱、页面逻辑与组件耦合、跨页面重复逻辑、不一致的导航与动效实现、无用依赖与过期资源。
- 重建可扩展的 UI 架构（Design Tokens、Theme、Typography、Spacing、Icon、Component Library、Page Templates、Adaptive Layout、Motion），确保新增页面/业务/平台可在既有体系内扩展。
- 迁移须有明确方案，保障核心业务回归正常；确实暂无法删除的旧实现必须记录原因与后续清理条件（仅限本轮声明范围外；范围内债务按 [architecture.md](architecture.md) 必须清零）。

## 反例

- 直接让模型「生成一套高级暗黑紫蓝毛玻璃配色」并硬编码进组件。
- 所有页面都用同一套默认阴影卡片与统一的 `300ms ease` 淡入淡出。
- 把手机端单列页面直接拉伸到 Windows 宽屏，仅把卡片拉宽。
- 保留旧组件和旧样式文件不管，新写一套 `NewVideoCardV2` 叠在上面。
