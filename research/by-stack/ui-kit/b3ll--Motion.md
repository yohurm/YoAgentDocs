---
id: research.b3ll-motion
type: project-study
status: active
when: research
stack:
  capability: ui-kit
  languages: [Swift]
  frameworks: [uikit, appkit, swiftui]
also_relevant: [client-runtime]
utilization: [adapt, lesson-only, anti-pattern]
source:
  platform: github
  repo: b3ll/Motion
  url: https://github.com/b3ll/Motion
  cloned_to: "%TEMP%/YoAgentResearch/_pull/b3ll--Motion"
studied_at: 2026-09-22
related:
  - research.nathangitter-fluid-interfaces
  - research.apple-motion-system
---

# b3ll/Motion

## 入选理由

Devin Bell 独立动画引擎（约 1.5k star）。SIMD 弹簧 / 衰减 / Basic；专为可打断手势。README 把「动谁」写清楚：赋值 `layer.bounds` / `center`，并用 `disableActions` 关掉隐式 Core Animation。Windows 上完整 clone 会因文档路径含冒号失败，读 `_pull` README。

## 项目是什么

iOS / macOS / tvOS 进程内动画，不是 CA 替代品。作者写明 CA 在独立渲染进程跑 transform/opacity；Motion 像游戏循环，滥用会掉帧。

## 架构

- `SpringAnimation`：只允许 `response+damping` **或** `stiffness+damping` 一种配法，避免混用。
- `onValueChanged(disableActions: true)`：写 layer 时关掉隐式 action，与 `alt-tab-macos` 把 `actions = NSNull()` 同族。
- 可打断：`stop()` → 手势改值 `updateValue` → 松手带 `velocity` 再 `start()`。

## 利用价值

| 点 | 方式 | 说明 |
|----|------|------|
| 动 transform/opacity/center | adapt | 选中软底走 opacity；图标 bounce 走 translateY |
| 关隐式 CA | lesson-only | Web 里对应：不要给 layout 属性加 transition 冒充运动 |
| 进程内每帧改 layout | anti-pattern | 列表行不要每帧改 height/top |
| 引进 Motion / 自写物理循环 | anti-pattern | Yohu CSS-first；弹簧已在 MotionSpec |

## 架构设计经验

流体选中 = 可打断的合成器属性，不是滑块换行。Bounce 一次性播放，不是持续铬。

## 与当前工作

软底 `effectsFast` 可打断；bounce 是 one-shot。不要把 b3ll 的 CGRect 弹簧抄到行盒。

## 阅读范围

`README.md`（Usage / Motion vs Core Animation / Interruptibility）。Sources 未完整 checkout。
