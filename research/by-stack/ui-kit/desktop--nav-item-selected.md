---
id: research.desktop-nav-item-selected
type: topic-study
status: active
when: research
stack:
  capability: ui-kit
  languages: [ArkTS, Swift, CSS, TypeScript]
  frameworks: [harmonyos, arkui, hds, swiftui, appkit]
also_relevant: [client-runtime]
utilization: [reuse-pattern, adapt, anti-pattern]
source:
  platform: other
  repos:
    - nathangitter/fluid-interfaces
    - b3ll/Motion
    - MengTo/Spring
    - almonk/bonsplit
    - amosgyamfi/open-swiftui-animations
  cloned_to:
    - "%TEMP%/YoAgentResearch/nathangitter--fluid-interfaces"
    - "%TEMP%/YoAgentResearch/lwouis--alt-tab-macos"
    - "%TEMP%/YoAgentResearch/_pull/b3ll--Motion"
    - "%TEMP%/YoAgentResearch/_pull/MengTo--Spring"
    - "%TEMP%/YoAgentResearch/_pull/almonk--bonsplit"
    - "%TEMP%/YoAgentResearch/_pull/amosgyamfi--open-swiftui-animations"
studied_at: 2026-09-22
related:
  - research.harmony-hdstabs-item-switch
  - research.harmony-motion-system
  - research.apple-motion-system
  - research.nathangitter-fluid-interfaces
  - research.b3ll-motion
  - research.MengTo-spring
  - research.almonk-bonsplit
  - research.amosgyamfi-open-swiftui-animations
---

# 桌面侧栏项选中（鸿蒙 × Mac × 独立动效）

回答「导航/设备列表选中时每一层该动什么」。**不采用 Microsoft / WinUI / Fluent / VS Code 几何。** 规范先于实现。

## 规范（先读本地/官方）

| 源 | 选中告知 |
|----|----------|
| 鸿蒙《列表》 | 明确反馈：颜色变化、勾选；没有起边指示条 |
| 鸿蒙 `interactive_select` | 选中事件色 `#330A59F7` / `#33317AF7`（约 20% 品牌蓝），是软底不是描边 |
| 鸿蒙 HdsListItem | `selectedBackgroundColor` 默认 Transparent；多态样式自己给底 |
| 鸿蒙 HdsSideMenu / 电脑侧边导航 | `selectedIndex` 换项；电脑优先侧边导航，底部页签竖置仍是同一套 Tabs |
| 鸿蒙《底部页签》 | Symbol `BounceSymbolEffect(DOWN)`；色/图瞬时；切页默认 0 |
| 鸿蒙《动效属性》 | **简单颜色** 100ms；小范围位移 150ms；Tab 用标准曲线 |
| Apple HIG Motion / 侧栏 | 动效支撑任务、可关、可取消；Reduce Motion 改交叉淡入。macOS 源列表选中是系统圆角填充，不是旅行指示条 |
| nathangitter / b3ll | 弹簧动 **transform / opacity / center**，不改布局循环；可打断 |

## 入选实现（排除微软）

| 仓库 | star | 切片 |
|------|------|------|
| HarmonyOS 设计 + HdsTabs / ListItem | 官方 | 色瞬时、图标 DOWN 弹、软底、禁止整项 scale、禁止滑页 |
| nathangitter/fluid-interfaces | 2.6k | `UIViewPropertyAnimator` + response/damping；动 center/transform |
| b3ll/Motion | 1.5k | 进程内弹簧；`onValueChanged(disableActions:)` 关隐式 CA；可打断 |
| MengTo/Spring | 14k | 独立开发者弹簧封装。**squeeze/pop/zoom 整项 scale 是反例**；只借「位移走 transform」 |
| amosgyamfi/open-swiftui-animations | 5.6k | Symbol Effects / springs / contentTransition。图标替换走 symbol，不走整项缩放 |
| almonk/bonsplit | 0.4k | macOS 原生 120fps **Tab 铬**。物种是 indicator，**禁止抄到列表行** |

落选：WinUI NavigationView 3×16 french fry 与跨项 Composition；Fluent Nav `::after` 条；VS Code 通高左边框。这些是 Windows 导航习惯，与鸿蒙列表/Mac 侧栏冲突。

## 通道分权（产品必须拆开）

| 通道 | 鸿蒙 | Apple / Mac | 独立开发者 | Yohu |
|------|------|-------------|------------|------|
| 起边条 | 无官方条；项内自持 | 源列表无旅行条 | Tab 铬不属于列表 | **项内胶囊** `scaleY` 弹簧，禁止换行 |
| 软底 | `interactive_select`；新出现减速 | 圆角 fill；动 opacity/transform | b3ll 弹簧 | 选中 `spatialSmall` 绽开；悬停 `effectsFast` |
| 字色 | 简单颜色用标准曲线 | 可插值，勿弹簧脏色 | — | `spatialTick` `fg-2` → `selected-fg` |
| 字重 | 信息层次 | — | — | 导航 Medium，`spatialTick` |
| 图标 | Bounce DOWN | Symbol bounce | amosgyamfi Symbol | 换项才弹，`spatialLocal`；首次 bind 不弹 |
| 换行 | 禁止滑页 | 行高亮不旅行 | bonsplit 只给 Tab | **禁止** `top` / `translate3d` |

## 与当前工作

推倒瞬时字色与 100ms 直切底。软底/条走弹簧 transform+opacity；字走 `spatialTick`。强调条是项内胶囊，不是旅行滑块。
