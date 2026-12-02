---
id: task.product-ui-redesign
type: task
status: active
when: modify
description: 对应用或业务域进行全量产品体验审查、信息架构重建、视觉与配色体系重构（去 AI 化）、页面布局与组件/动效设计及 UI 工程债务清零。用户说产品体验重构、UI 全量重构、视觉重构、配色/Design Token 重建、去 AI 味、页面布局重设计、信息架构重做、多端体验重构、产品审查时使用。
when_to_use: 全量产品体验审查、UI 架构重构、视觉与配色重构、去 AI 风格、Design Token、信息架构重建、页面布局与组件规范、动效体系设计、多平台 UI 适配、UI 技术债务清理
triggers: [产品体验, 产品审查, UI重构, 视觉重构, 配色体系, Design Token, 去AI味, AI风格, 信息架构, 页面布局, 组件体系, 动效体系, 设计语言, 设计规范, 原型重构, 多平台适配, 界面重构]
inputs: [目标项目或业务域范围, 目标平台（如 Android / HarmonyOS / iOS / Windows / Web）, 交付深度（仅审查与方案 / 含完整原型 / 含代码重构）]
outputs: [产品审查与参考研究报告, 信息架构与单页产品规格, 正式设计规范（Token/视觉/组件/布局/动效/多端）, 重构原型或代码实现, 工程实现映射与质量验收结果]
related: [role.product-designer, playbook.product-ui-redesign, rule.common.product-ux, rule.common.visual-design, checklist.product-ui-redesign]
---

# 任务：产品体验与 UI 架构重构

**MANDATORY READ**

- [../roles/product-designer.md](../roles/product-designer.md)
- [../../../playbooks/product-ui-redesign.md](../../../playbooks/product-ui-redesign.md)
- [../../rules/common/product-ux.md](../../rules/common/product-ux.md)
- [../../rules/common/visual-design.md](../../rules/common/visual-design.md)
- [../../rules/common/design-sources.md](../../rules/common/design-sources.md)
- [../../rules/common/architecture.md](../../rules/common/architecture.md)
- [../../checklists/product-ui-redesign.md](../../checklists/product-ui-redesign.md)

按工作区叠加对应平台与能力类型包（如 `android` / `harmonyos` / `windows-desktop` / `frontend` / `ui-kit`）及具名项目规则。改已有代码时再读 [../../rules/modification/common.md](../../rules/modification/common.md)。

## 目标

从产品经理、产品设计师、资深 UI 工程师三个维度，完成从产品定义、信息架构、设计语言（配色/Token/排版/布局/组件/动效/多端适配）到 UI 工程重构与技术债务清零的系统性升级，达到成熟商业软件水准，彻底消除开发者视角堆砌与 AI 模板化 Demo 感。

## 输入

- 目标项目或业务域范围、目标平台、交付深度（仅审查方案 / 含原型 / 全量代码重构）。
- 缺少范围、目标平台或交付深度时先问，不凭空假设。

## 步骤

严格按 [../../../playbooks/product-ui-redesign.md](../../../playbooks/product-ui-redesign.md) 六阶段推进，禁止跳过前置审查直接写 UI 代码：

1. **阶段一：全面审查与设计参考深研**（需要联网查看开源/商业参考时，先串联 [online-deep-research.md](online-deep-research.md)）。
2. **阶段二：产品定义与信息架构（IA）重建**。
3. **阶段三：建立设计语言与 Design System**（Token / 主题 / 排版 / 布局 / 组件 / 动效 / 多端适配）。
4. **阶段四：逐业务域、逐页面深度重构**（定义 → 布局 → 组件 → 视觉 → 交互 → 全状态）。
5. **阶段五：UI 工程重构与技术债务清零**（涉及底层模块分层与链路治理时联动 [architecture-review.md](architecture-review.md) / [architecture-design.md](architecture-design.md)，落地编码时联动 [implement.md](implement.md)）。
6. **阶段六：全量质量验收**（逐项闭合 [../../checklists/product-ui-redesign.md](../../checklists/product-ui-redesign.md)）。

用户仅要求到方案或原型阶段时，停在对应阶段，不改业务代码。

## 完成标准

下列条目与 [../../checklists/product-ui-redesign.md](../../checklists/product-ui-redesign.md) 全部通过才允许收口：

- 产出完整的**产品审查报告**、**实证设计参考记录**、**信息架构与单页 12 维规格**、**正式设计规范**（Token/主题/组件/布局/动效/多端）。
- 产品层与技术实现层严格隔离，无内部架构术语直出给最终用户。
- 视觉规范无模板化 AI 痕迹，中性色层级与明暗主题定义完整。
- 覆盖核心与次级页面及完整页面状态（加载/空/异常/无权限/未登录/操作反馈），不同业务有针对性布局。
- 若进入代码重构：旧废弃组件与叠加覆盖样式已清理，Token 与组件规则统一，单独输出工程实现映射说明，核心业务回归正常。

## 不做

- 不把本次任务降级成换色、改圆角、补几个卡片的局部美化。
- 不在未完成产品审查与规范建立前直接堆页面或改代码。
- 不凭印象编造设计参考，也不机械复制单一参考产品。
- 不把内部模块（Provider/Repository/Parser/Adapter 等）直接映射为面向用户的 UI 页面。
- 不在旧样式/旧组件上叠加覆盖层或新建重复组件掩盖债务。
- 不在重构过程中未经说明删除已有核心业务能力。
