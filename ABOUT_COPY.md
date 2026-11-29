# GitHub 主页与项目简介

核对日期：**2026-11-29（北京时间）**。与本仓 README 一起维护；项目实现进度与 GitHub Release 分开记录。

## Profile Bio

```text
哈工程计算机 · 2027 届 | Agent 应用 / 后端工程 / LLM 评测与推理 | 个人与团队知识库 · 受控变更交付 · 库存预占
```

## 仓库简介

| 仓库 | 简介 |
| --- | --- |
| weihuaguo270-ops | Agent 应用与后端工程项目：个人与团队知识库、受控变更交付、库存预占，以及质量评测和推理实验。 |
| work-assistant | 个人与团队知识工作区：网页整理成文档、标签检索、版本恢复、授权共享与团队 Agent；v0.11.0-rc.1 预发布。 |
| inventory-write-control | Go 库存预占原型：PostgreSQL 落账、Redis 扣减与 RocketMQ 事件，支持幂等预占、支付确认和超时释放。 |
| change-delivery | 受控变更交付原型：Issue → shadow → 指纹审批 → mock Draft PR；P1 已验收，P2 Go 服务侧范围已确定。 |
| trace-debugger | Agent 轨迹失败分析与 CI 回归：规则打标、baseline 对比、findings 导出和 verification_ref 追溯。 |
| llm-eval-engine | LLM/Agent 发版前自检：过程与结果评测、Judge 校准和证据汇总，输出 pass / review / hold。 |
| llm-inference-pipeline | LLM 推理实验与性能基线：Prefill/Decode、KV Cache、GQA/MLA、解码策略及 TTFT/TPOT 基准。 |

## 实际发布与开发进展

| 项目 | 当前公开交付 |
| --- | --- |
| work-assistant | `v0.11.0-rc.1` 是 prerelease；稳定 Latest 仍为 `v0.10.0`。个人与团队工作区均已有主干实现，团队独立验收与真实企业环境验证待完成。 |
| inventory-write-control | 默认分支已有 S1 库存预占闭环与本机验收记录，尚无 GitHub Release。 |
| change-delivery | 默认分支已有 P1 mock 原型验收与 P2 范围文档，尚无 GitHub Release。 |
| trace-debugger | 最新 GitHub Release 为 `v0.5.0`；当前默认分支还包含失败回归与验证依据等后续更新。 |
| llm-eval-engine | 最新 GitHub Release 为 `v0.5.0`；当前默认分支还包含结果评测、判定依据身份与 Rubric 指纹等后续更新。 |
| llm-inference-pipeline | 最新 GitHub Release 为 `v0.3.0`；本地新增目录整理与 GPU 实验材料尚未计作公开交付。 |

主页统一使用现有仓库名 `work-assistant`，不再使用旧的 `react-agent` 仓库链接。`agent-delivery-sandbox` 作为交付实验材料保留，不单列成另一个主产品；私有仓库不列入公开主页。
