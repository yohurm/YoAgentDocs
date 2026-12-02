---
id: rules.common.hub
type: hub
status: active
scope: common
when: always
when_to_use: 装载全部项目公共开发规则时
---

# 公共开发规则

适用于所有项目，与具体框架无关。始终装载本目录下各篇。

- [development.md](development.md) 编码与结构
- [architecture.md](architecture.md) 分层、旧架构不打补丁、内聚、模型分家、硬编码、严禁兼容层、禁止防御性修补、数据链路证据（证据等级 / 节点闭合 / 反证优先 / 严禁简化实现）
- [stack-layering.md](stack-layering.md) 各技术栈 UI / 实现层名（禁止一律叫 MVVM）
- [design-sources.md](design-sources.md) 官方文档先于实现
- [product-ux.md](product-ux.md) 产品层/交互层/技术层分离、信息架构、单页 12 维定义、全状态覆盖、业务差异化布局与组件场景细分
- [visual-design.md](visual-design.md) 反 AI 风格红线、实证设计调研、Design Token 与双主题、Motion 动效规范、多平台原生适配与 UI 债务清零
- [quality.md](quality.md) 完成标准（验证方式见类型包）
- [acceptance.md](acceptance.md) 怎么写验收、全部通过才允许结束对话
- [git.md](git.md) 版本与提交
- [security.md](security.md) 密钥与权限
