---
id: research.MengTo-spring
type: project-study
status: active
when: research
stack:
  capability: ui-kit
  languages: [Swift]
  frameworks: [uikit]
also_relevant: []
utilization: [anti-pattern, lesson-only]
source:
  platform: github
  repo: MengTo/Spring
  url: https://github.com/MengTo/Spring
  cloned_to: "%TEMP%/YoAgentResearch/_pull/MengTo--Spring"
studied_at: 2026-09-22
related:
  - research.harmony-hdstabs-item-switch
  - research.desktop-nav-item-selected
---

# MengTo/Spring

## 入选理由

独立开发者（Design+Code）高星弹簧封装。用来对照「什么叫过度装饰」。

## 项目是什么

给 UIView 一套命名动画：pop / squeeze / morph / zoomIn / slideDown。属性含 `scale`、`x`、`y`、`rotate`。

## 架构

Storyboard 或 `layer.animation = "squeezeDown"; layer.animate()`。曲线可选 spring / linear / ease*。

## 利用价值

| 点 | 方式 | 说明 |
|----|------|------|
| 位移用 x/y（transform） | lesson-only | 与鸿蒙 bounce 同属位移通道 |
| pop / squeeze / zoom 整项 scale | anti-pattern | 鸿蒙页签明确禁止整项缩放 |
| 引进 Spring 包 | anti-pattern | 命名特效不是效率型侧栏 |

## 与当前工作

导航图标只允许 DOWN 位移回弹。禁止把 pop/squeeze 接到 `YoListItem` 宿主。

## 阅读范围

`README.md` 动画名单与 Properties。
