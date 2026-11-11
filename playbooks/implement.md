---
id: playbook.implement
type: playbook
status: active
when: new-work
when_to_use: 按已定分层实现功能时
related: [task.implement, rule.common.quality, rule.common.acceptance]
---

# 手册：实现功能

1. 确认规范来源与目标分层。缺一则先深研或架构设计。
2. 装载能力类型包 + 平台类型包；改旧代码则叠加修改规则。
3. 按正确层实现；数值进 token/常量池；公开命名跟仓库约定（如 `Yo`）。
   - 每条通路的节点必须闭合（入口 → 输入边界 → 状态 → 变换 → 副作用终点），节点给代码位置加运行观察；拿不准的机制先查源码、日志、断点或联网检索权威文档，不靠猜。
   - 严禁简化实现：节点、行为分支、已声明契约、模型分家都不省；只接同名 API 或只搬外观都属于简化。判定与形态见 [architecture.md](../instructions/rules/common/architecture.md)「严禁简化实现」。
4. 列出本轮验收清单（任务条目 + 类型包门禁）。自驱动补齐关键状态，直到**每一条**通过。任一未过则继续改，不要总结、不要结束对话。没有「先做主流程再欠空态」，也没有「先接上、分层以后再清」。本轮声明的通路必须整理到干净，严禁残留技术债务。
5. 环境做不到的验证写明缺口，该条记未通过，本轮不算完成。收尾用 [checklists/before-finish.md](../instructions/checklists/before-finish.md) 与 [acceptance.md](../instructions/rules/common/acceptance.md)。
