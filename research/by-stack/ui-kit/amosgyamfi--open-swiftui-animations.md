---
id: research.amosgyamfi-open-swiftui-animations
type: project-study
status: active
when: research
stack:
  capability: ui-kit
  languages: [Swift]
  frameworks: [swiftui]
also_relevant: []
utilization: [adapt, anti-pattern, lesson-only]
source:
  platform: github
  repo: amosgyamfi/open-swiftui-animations
  url: https://github.com/amosgyamfi/open-swiftui-animations
  cloned_to: "%TEMP%/YoAgentResearch/_pull/amosgyamfi--open-swiftui-animations"
studied_at: 2026-09-22
related:
  - research.apple-motion-system
  - research.harmony-hdstabs-item-switch
---

# amosgyamfi/open-swiftui-animations

## 入选理由

Amos Gyamfi 独立 SwiftUI 动效样本（约 5.6k）。README 指向 Apple `PhaseAnimator` / Symbol Effects / `KeyframeAnimator` / Spring。整仓 GIF 多，未全量 clone，读 README 与 gist 切片。

## 项目是什么

教学向动画灵感，不是组件库。作者明确：小效果自己用系统 API 做，不要先上动画库。

## 架构

多数样本是 `@State` + `withAnimation` / PhaseAnimator。与侧栏相关的是 **Symbol Effects** 与 **contentTransition**（图标替换），不是行背景旅行。

## 利用价值

| 点 | 方式 | 说明 |
|----|------|------|
| Symbol bounce / contentTransition | adapt | 对齐鸿蒙 BounceSymbolEffect：动图标，不动整行 |
| Liquid Glass morph / 烟花 / 3D 翻转 | anti-pattern | 效率型工作台过场义务之外 |
| 引进样本代码 | anti-pattern | 只借通道，不抄 gist |

## 与当前工作

导航 leading 一次性 DOWN；单 SVG 没有 Regular/Filled 对，不走交叉淡入换图。

## 阅读范围

`README.md` 目录与 Symbol / Spring / contentTransition 条目。未打开 Xcode 工程。
