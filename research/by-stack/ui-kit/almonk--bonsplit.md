---
id: research.almonk-bonsplit
type: project-study
status: active
when: research
stack:
  capability: ui-kit
  languages: [Swift]
  frameworks: [swiftui, appkit]
also_relevant: []
utilization: [anti-pattern, lesson-only]
source:
  platform: github
  repo: almonk/bonsplit
  url: https://github.com/almonk/bonsplit
  cloned_to: "%TEMP%/YoAgentResearch/_pull/almonk--bonsplit"
studied_at: 2026-09-22
related:
  - research.desktop-nav-item-selected
---

# almonk/bonsplit

## 入选理由

Alasdair Monk 的原生 macOS Tab + 分栏库，宣传 120fps。用来分清 **Tab 铬** 和 **列表选中**。

## 项目是什么

SwiftUI 包装的 macOS 标签栏：系统色、拖拽换位、分栏、键盘。选中的是 tab，不是侧栏 List 行。

## 架构

`BonsplitController` 管 tab/pane；视图按 tab 画内容。动画对象是栏与分栏几何，不是行内 `::before`。

## 利用价值

| 点 | 方式 | 说明 |
|----|------|------|
| 120fps 合成器几何 | lesson-only | 与 YoIndicator（Tabs 下划线 / 分段 thumb）同物种 |
| 把 Tab 滑块用到侧栏行 | anti-pattern | 鸿蒙列表不是持续铬；Yohu 已禁止 fill 换行 |

## 与当前工作

YoTabs / SegmentedButton 继续走 `YoIndicator`。`YoListItem` 不要抄 bonsplit 的滑块。

## 阅读范围

`README.md` Features / Quick Start / API 前半。
