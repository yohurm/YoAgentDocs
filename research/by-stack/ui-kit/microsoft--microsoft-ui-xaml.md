---
id: research.microsoft-microsoft-ui-xaml
type: project-study
status: active
when: research
stack:
  capability: ui-kit
  languages: [C++, XAML]
  frameworks: [WinUI3]
also_relevant: [client-runtime]
utilization: [reuse-pattern, adapt, anti-pattern]
source:
  platform: github
  repo: microsoft/microsoft-ui-xaml
  url: https://github.com/microsoft/microsoft-ui-xaml
  cloned_to: "%TEMP%/YoAgentResearch/_pull/microsoft--microsoft-ui-xaml"
studied_at: 2026-09-22
related:
  - research.microsoft-WinUI-Gallery
  - research.microsoft-fluentui
  - research.harmony-hdstabs-item-switch
---

# microsoft/microsoft-ui-xaml（NavigationView 选中指示条切片）

## 入选理由

WinUI 3 官方 NavigationView（~8.5k star）是 Windows 11 侧栏「小竖条」的实现源。Yohu 侧栏选中条不能靠猜尺寸和滑块。本切片只读指示条几何与同项显隐，不把跨项 composition 位移抄进列表。

## 项目是什么

WinUI 控件库。左侧窗格项模板把 `SelectionIndicator` 做成独立 Rectangle，由 `NavigationViewItem::ShowSelectionIndicator` 改 Opacity。

## 架构

- Token（`NavigationView_themeresources.xaml`）：宽 **3**、高 **16**、圆角半径 **2**；前景走 `AccentFillColorDefaultBrush`。
- 模板：条放在 `HorizontalAlignment=Left` + `VerticalAlignment=Center` 的 Grid 里，**Opacity 默认 0**。注释写明包一层 Grid 是为了让 offset 从 0,0 起步，好做位移动画。
- 同项：`ShowSelectionIndicator(visible)` 只设 Opacity 1 或 0。
- 跨项：`NavigationView.cpp` 用 Composition 做 offset 动画（同一条视觉在项之间走）。顶栏变体是底边 3×16 横条。

## 利用价值

| 点 | 方式 | 说明 |
|----|------|------|
| 3×16 radius 2 | reuse-pattern | 对应 `--yohu-stroke-emphasis` / `--yohu-space-lg` / `--yohu-radius-2xs` |
| 同项 Opacity 0↔1 | reuse-pattern | 项内出现，不要 scaleY 从半高长出来 |
| 跨项 composition 位移 | anti-pattern | 列表/导航换行不是持续铬；鸿蒙 HdsTabs 也不滑页 |
| 通高 2px 左边框（旧模板残留） | anti-pattern | 现行 token 已收到 16 高 |

## 架构设计经验

几何是 token，显隐是 Opacity，换位才是另一条引擎。把三条混成 `scaleY` 弹簧是发明，不是 WinUI。

## 与当前工作

- 能直接用：3×16×r2；同项淡入。
- 必须改写：CSS 没有 DComp；跨项不搬滑块。
- 不要用：2×24 旧模板、顶栏底边指示条当侧栏。

## 阅读范围

`controls/dev/NavigationView/NavigationView_themeresources.xaml`（token + 左侧项模板）、`NavigationViewItem.cpp`（`ShowSelectionIndicator`）、`NavigationViewItemPresenter.cpp`。未读完整 `NavigationView.cpp` 跨项曲线表。
