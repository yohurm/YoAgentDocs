---
id: playbook.product-ui-redesign
type: playbook
status: active
when: modify
when_to_use: 执行全量产品体验审查、设计语言建立、页面与组件重构及 UI 工程债务清零时
related: [task.product-ui-redesign, role.product-designer, rule.common.product-ux, rule.common.visual-design, checklist.product-ui-redesign]
---

# 手册：产品体验与 UI 架构重构

按以下六个阶段顺序推进，每阶段必须有明确产出作为下一阶段输入。**禁止跳过审查与规范直接改代码或堆页面。**

## 阶段一：全面审查与设计参考深研

1. **现状全面摸底**（基于真实代码与页面，禁止凭空假设）：
   - 审查现有全部页面、导航层级与核心用户路径。
   - 审查现有配色、排版、布局、交互细节与全状态覆盖缺口。
   - 审查 UI 工程结构与技术债务（硬编码、重复组件/样式、多层样式覆盖、逻辑与视图耦合、废弃代码、不一致的导航与动效）。
   - 标记所有直接暴露给最终用户的内部技术概念与开发者视角入口。
2. **实证设计参考研究**：
   - 结合业务类型与目标平台，研究成熟商业产品、优秀开源项目与专业设计体系（如 GitHub Primer、Linear、Raycast、Notion 及对应垂直领域成熟产品）；需要联网与源码查阅时先走 [online-deep-research.md](online-deep-research.md)。
   - 记录参考来源、色彩与中性色协调逻辑、具体页面信息组织、交互细节，以及结合自身定位的取舍决策。
3. **本阶段产出**：完整问题清单（产品/视觉/交互/UI 工程债务）、参考案例研究记录、重构建议。

## 阶段二：产品定义与信息架构（IA）重建

1. **产品定位与功能分级**：明确产品定位、目标用户、核心场景与差异化价值；梳理现有功能为「核心 / 高频 / 辅助 / 设置 / 高级 / 开发者」。
2. **术语产品化**：将内部技术概念转化为面向用户的产品术语，把纯工程概念隔离出普通用户界面（见 [product-ux.md](../instructions/rules/common/product-ux.md)）。
3. **重建信息架构**：
   - 重新确定一级导航（服从高频任务，不按代码模块划分）、二级/三级页面、弹窗/抽屉/菜单职责与页面跳转图。
   - 明确页面合并、拆分、重组与删除清单；若涉及功能入口调整，写清原因与替代路径。
4. **单页产品规格**：为每个页面补全 12 维定义（页面定位、用户目标、核心任务、信息结构、优先级、不展示内容、组件结构、操作设计、交互反馈、跳转关系、全状态、响应式策略）。
5. **本阶段产出**：产品定义文档、完整功能树、信息架构与导航/跳转图、单页产品规格集。

## 阶段三：建立设计语言与 Design System

1. **视觉与配色体系**：提炼品牌视觉方向，定义 Light / Dark 双主题与完整 Design Token（Brand、Primary、Secondary、精细多层级 Neutral、Semantic、Interactive States、Typography、Spacing、Radius、Border、Elevation、Icon），彻底剔除模板化 AI 视觉痕迹（见 [visual-design.md](../instructions/rules/common/visual-design.md)）。
2. **布局与组件规范**：
   - 定义不同业务场景的布局模式与页面模板边界。
   - 规划通用基础组件与业务组合组件，明确每个组件的职责、适用场景、信息密度、展示与不展示范围、状态与尺寸变体。
3. **动效体系（Motion Design System）**：定义统一参数表（Duration、Easing、Spring、Transition Type、Distance、Scale、Opacity、Gesture Response、Interruption）及核心场景专属动效，并约定 Reduce Motion 降级策略。
4. **多平台适配规范**：统一品牌、Token 与 IA，分别明确手机、平板、桌面（键鼠/宽屏）及大屏/TV 等形态的布局与原生交互差异。
5. **本阶段产出**：正式设计规范（Token / 视觉 / 布局 / 组件 / 动效 / 多平台适配）。

## 阶段四：逐业务域与逐页面深度重构

1. 按业务域逐一推进（覆盖主流程页面、二级/三级详情页、沉浸式体验页如播放/阅读/编辑、设置与管理页）。
2. 每个页面依次完成：**产品定义确认 → 针对性布局 → 组件组合与场景变体 → 视觉与双主题应用 → 交互与动效 → 全状态覆盖**（初次/加载/正常/空/失败/断网/无权限/未登录/操作反馈）→ **多设备尺寸适配**。
3. 用户仅要求方案与原型时，至此收口交付完整原型与规范，不改业务代码。

## 阶段五：UI 工程重构与技术债务清零

1. **工程映射设计**：单独输出内部工程设计说明（UI 与业务模块边界、组件复用关系、导航组织、状态管理、平台适配、原型到代码的映射），工程术语仅留在本层。涉及底层架构分层问题时联动 [architecture-review.md](architecture-review.md) / [architecture-design.md](architecture-design.md)。
2. **重建与清理**（落地编码联动 [implement.md](implement.md)）：
   - 统一落盘 Design Tokens、Theme、Typography、Spacing、Icon、Component Library、Adaptive Layout 与 Motion 实现。
   - 清理重复组件、硬编码样式、多层覆盖规则、跨页面重复逻辑与废弃资源；严禁保留旧实现并在其上打补丁或新建重复 `V2` 组件。
   - 按迁移方案逐步替换，确保已有核心业务能力完整无损。

## 阶段六：全量质量验收

逐项核对 [../instructions/checklists/product-ui-redesign.md](../instructions/checklists/product-ui-redesign.md) 并补齐对应平台类型包的质量门禁（构建、测试、视觉与交互验证、明暗主题、多尺寸适配、动效性能、技术债务清零与核心业务回归）。全部通过后方允许收口。
