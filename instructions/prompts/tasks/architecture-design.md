---
id: task.architecture-design
type: task
status: active
when: new-work
description: 为新模块或重画边界产出分层方案。用户说自底向上设计、先出架构、怎么分层、要不要新开模块、Plan、先别写代码时使用。
when_to_use: 新模块分层、自底向上设计、先方案后代码、是否新开模块、旧架构重画
triggers: [架构设计, 自底而上, 怎么分层, 新模块, 先出方案, Plan, 先别写代码, 重设计, 旧架构]
inputs: [要设计的能力或模块, 可选：对标系统]
outputs: [分层方案, 数据链路, 对现有模块的影响]
related: [role.architect, playbook.architecture-design]
---

# 任务：架构设计

**MANDATORY READ**

- [../roles/architect.md](../roles/architect.md)
- [../../../playbooks/architecture-design.md](../../../playbooks/architecture-design.md)
- [../../rules/common/architecture.md](../../rules/common/architecture.md)
- [../../rules/common/stack-layering.md](../../rules/common/stack-layering.md)
- [../../rules/common/design-sources.md](../../rules/common/design-sources.md)

再按工作区叠加能力/平台类型包。设计 Yo 组件时再读 [../../rules/by-type/ui-kit/README.md](../../rules/by-type/ui-kit/README.md)。

## 目标

给出可执行的分层：边界、依赖方向、状态放哪、数据从哪进到哪出。默认先方案；用户明确要求落地再写代码。

## 输入

- 能力或模块名。对标系统设计时带上规范来源。
- 缺范围先问。

## 步骤

按手册执行。实现路径完全不明、或现有分层只能靠打补丁撑住时，先切 [online-deep-research.md](online-deep-research.md) 调研优秀设计，再回到本任务重画完整数据链路。严禁猜测。

## 完成标准

下列条目全部满足才允许结束本轮（方案本身也必须 100% 收尾）：

- 有目标分层与「设计前/设计后」数据链路。
- 写明不做什么、不引入什么。若方案分阶段，每一阶段写清替换哪一块、删除哪条旧路径；不得设计长期双轨或「先半成品再清理」。
- 未要求实现则不改业务代码。

## 不做

- 不在旧架构上继续修补、打补丁或做防御性加固。
- 不在方案阶段加补丁式兼容层「先跑通」；目标分层不得依赖双轨、永久适配或「先欠债再还」；分阶段方案的每一阶段也不得以半成品或残留技术债务为验收。
- 不把调研源码拷进业务仓库或本知识库。
