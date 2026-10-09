---
id: research.harmony-multi-select-drag-release
type: topic-study
status: active
when: research
stack:
  capability: ui-kit
  languages: [C++]
  frameworks: [ArkUI]
also_relevant: [frontend, client-runtime]
utilization: [reuse-pattern, adapt, anti-pattern]
source:
  platform: gitcode
  url: https://gitee.com/openharmony/arkui_ace_engine
  repos:
    - openharmony/arkui_ace_engine
  cloned_to:
    - "%TEMP%/YoAgentResearch/openharmony--arkui_ace_engine-drag"
studied_at: 2026-10-08
related:
  - research.harmony-motion-system
  - research.clauderic-dnd-kit
---

# HarmonyOS 桌面多选拖动的松开

## 背景

命令管理多选迁组的松开画面曾按「每张延后一个 fast 依次飞回」来做。那一步不是 ArkUI 常量。桌面多选松开要以 ace_engine 的 Gather 拆除为准。dnd-kit 的 DropOverlay 只说明「浮层动画结束再卸载」，旧克隆里源文件已空，本篇不重引它的行号。

## 关键结论

松开走 `OverlayManager::RemoveGatherNodeWithAnimation`（`overlay_manager.cpp`，`PIXELMAP_ANIMATION_DURATION = 250`，曲线 `Curves::SHARP`）。同一次 `AnimationUtils::Animate` 里，每个 Gather 子节点一起做完这些事，没有逐张 delay：

- 位置回到记录下来的 `child.offset`（各自原来的屏幕坐标）
- `scale` → 1，`rotate` → 0，`opacity` → 1，圆角清掉

`OnFinishEvent` 投回 UI 线程，从树上摘掉 Gather 节点。摘除不依赖子节点的 `transitionend`。拖动进行中若 `IsInMoving()`，这个函数直接返回，不在半路拆。

抬起前另有一段，不是松开：`PlayGatherAnimationBeforeLifting` 用 650ms `Curves::SHARP`，每张只朝中心挪一小段（列表上限是行高的 0.2，距离按指数衰减）。真正叠到预览中心是 `PlayGatherAnimation`（300ms，弹簧 response 0.304、damping 0.97）。

跟指针的扇面在 `DragDropManager::UpdateGatherNodeAttr`：默认角度 0、不透明度 0；只有最后一张子预览是 +8° / 0.6，倒数第二张是 −8° / 0.3。主预览是另一张像素图，抬起倍率 `PIXELMAP_DRAG_SCALE_MULTIPLE = 1.05`。角标弹出是弹簧，delay 100ms、duration 200ms，和放回无关。

源行变灰是 `DEFAULT_GRAYED = 0.4`，用 `DRAG_START_ANIMATION_CURVE`。松开后 `PlayNodeResetAnimation` 只把源节点 scale 回到 1（300ms 弹簧），不负责把预览逐张送回去。

## 修订（2026-10-08）

`RemoveGatherNodeWithAnimation` 确实没有逐张 delay，但每个子节点都带着自己的 `child.offset`。把最多三张影子叠在一个盒子上再整沓淡出，对不上「放回对应位置」。

产品松开按源列表从上到下：一张牌的布局盒就是它那一行。起步间隔是 `effectsFast`，飞行（`spatialLocal`）彼此重叠，不等上一张结束；落到后淡出（`effectsExit`），这一行的选中色才收回。顺序在 WAAPI 的 delay 上，不是 CSS 槽位 delay，也不是串行 await。

## 与当前工作的关系

能直接用：一张浮层、每张快照记住自己的原点、松开时一起回家、动画结束回调卸浮层。时长对到已有 `spatialLocal`（200ms），不新增 250ms token。扇面仍是主预览 + 最多两张 0.6/+8°、0.3/−8°，抬起 1.05。

必须改写：右栏再摆一沓静置牌、模块用 `left/top` 当画面、用子节点 `transitionend` 决定卸载、用槽位乘 `--yohu-dur-fast` 假装「依次放回」。

不要用：把 ace_engine 或 dnd-kit 引进 YoUI。成功落到其他组仍是整沓飞到目标行再改草稿，那是投放，不是回家。

## 来源与阅读范围

浅克隆 `E:\System\Temp\YoAgentResearch\openharmony--arkui_ace_engine-drag`，HEAD `30c7d1e`。读过：

- `frameworks/core/components_ng/manager/drag_drop/utils/drag_animation_helper.cpp`（抬起前聚拢、Gather 弹簧、角标、源节点复位）
- `frameworks/core/components_ng/manager/drag_drop/drag_drop_manager.cpp`（`UpdateGatherNodeAttr` / `UpdateGatherNodePosition`，扇面常量）
- `frameworks/core/components_ng/pattern/overlay/overlay_manager.cpp`（`RemoveGatherNodeWithAnimation`、`RemovePixelMapAnimation`）
- `frameworks/core/components_ng/event/drag_event.cpp`（抬起前 Gather、触摸抬起时拆 Gather）

未读系统拖拽窗口 `StopDrag` 的进程内实现（不在这次稀疏检出里）。旧的 `clauderic--dnd-kit` 克隆只有空目录，不把它写成这次的源码依据。
