# 郭伟华 | Guo Weihua

**哈尔滨工程大学 · 计算机科学与技术 · 2027 届本科**

关注 **Agent 应用、后端工程、LLM 评测与推理优化**。希望把模型能力放进具体的工作流程：整理知识、理解团队积累，在需要写入或交付时让用户确认，并用可复现的实验检查结果。

目前重点建设 [work-assistant](https://github.com/weihuaguo270-ops/work-assistant)：把网页中的知识整理成个人文档，再通过授权共享和主题汇总，让团队了解彼此的积累。同时维护受控变更交付、库存预占，以及配套的失败分析、评测和推理实验项目。

## 项目一览

以下进展核对于 **2026-11-29（北京时间）**，以各仓公开默认分支、发布记录与现有验证材料为依据。

| 项目 | 解决什么问题 | 当前进展 |
| --- | --- | --- |
| [**work-assistant**](https://github.com/weihuaguo270-ops/work-assistant) | 把网上资料变成可检索的个人知识，并汇总团队已授权文档 | 已发布 [v0.11.0-rc.1](https://github.com/weihuaguo270-ops/work-assistant/releases/tag/v0.11.0-rc.1) 预发布版；个人工作区、团队知识汇总和专用 Agent 已合并 |
| [**inventory-write-control**](https://github.com/weihuaguo270-ops/inventory-write-control) | 同一库存的并发预占、支付确认与超时释放 | S1 预占闭环已有本机验收记录，覆盖幂等、并发不超卖及 RocketMQ 消费；改价改库存尚未实现 |
| [**change-delivery**](https://github.com/weihuaguo270-ops/change-delivery) | 把 Issue 经影子执行和人工审批转成待审查的变更 | P1 mock 原型已验收；Draft PR 当前是本地模拟产物，P2 Go 服务侧仅完成范围确认 |
| [**trace-debugger**](https://github.com/weihuaguo270-ops/trace-debugger) | 从 Agent 轨迹找出失败信号，检查版本回归 | 已有规则打标、baseline 对比、findings 导出和回归依据追溯；当前默认分支 CI 通过 |
| [**llm-eval-engine**](https://github.com/weihuaguo270-ops/llm-eval-engine) | 把过程、业务结果与失败证据变成发版前判断 | 已有 Judge 校准、结果评测、判定依据身份检查及 pass / review / hold；当前默认分支 CI 与 Benchmark Regression 通过 |
| [**llm-inference-pipeline**](https://github.com/weihuaguo270-ops/llm-inference-pipeline) | 比较推理延迟、缓存占用和解码策略 | 已公开 Prefill/Decode、KV Cache、GQA/MLA 与解码基准；最新 GitHub Release 为 [v0.3.0](https://github.com/weihuaguo270-ops/llm-inference-pipeline/releases/tag/v0.3.0) |

版本发布与默认分支进度分别记录：两个质量工具已有后续主干更新，最新 GitHub Release 均仍为 `v0.5.0`。推理项目的目录整理与新增 GPU 实验材料尚在本地，未计作已公开交付。

## 重点项目：个人与团队知识工作区

[**work-assistant**](https://github.com/weihuaguo270-ops/work-assistant) 围绕一条持续工作的路径展开：

**网页或文件 → 按用途整理 → 生成文档与标签 → 确认保存 → 搜索、引用与修订 → 授权团队汇总 → Agent 分析。**

- **网页变成自己的文档。** 给出链接、读者和整理要求，Agent 生成操作手册、专题笔记或升级清单，保留来源并建议标签；确认保存后进入个人库。
- **在文档旁继续工作。** 支持文件与文件夹批量导入、关键词和标签检索、选文引用、文档专属会话、版本历史与恢复。
- **从个人积累形成团队视野。** 管理员创建团队并生成一次性邀请码；作者决定文档保持私密，还是授权给指定团队。团队按日期、标签和成员组织汇总，读取源文档最新保存的内容。
- **让 Agent 帮助理解汇总。** 在获准访问的文档中搜索、比较和归纳，回答带作者、来源与版本，每个成员的分析会话分别保存。

本机工作区使用 SQLite 与本机会话文件；企业入口提供 OIDC 登录接入，使用 PostgreSQL 保存团队相关数据。RC 已完成隔离安装、数据备份恢复及实现方数据库与浏览器验证，团队独立复验、真实企业 IdP 和真实模型分析质量仍待完成。网站视频整理处于后续规划阶段。

[使用与部署](https://github.com/weihuaguo270-ops/work-assistant#快速开始) · [团队知识汇总](https://github.com/weihuaguo270-ops/work-assistant#团队知识汇总) · [RC 发布与附件](https://github.com/weihuaguo270-ops/work-assistant/releases/tag/v0.11.0-rc.1) · [团队实现与验证范围](https://github.com/weihuaguo270-ops/work-assistant/blob/main/docs/specs/team-knowledge/evidence/implementation-20261128.md)

## 受控执行与后端工程

### 库存预占

[inventory-write-control](https://github.com/weihuaguo270-ops/inventory-write-control) 使用 **Go、PostgreSQL、Redis 与 RocketMQ** 实现订单预占路径。Redis 执行原子库存扣减，PostgreSQL 用行锁落账；支付成功确认占用，超时事件释放预占，重复请求和事件走幂等处理。

[S1 验收记录](https://github.com/weihuaguo270-ops/inventory-write-control/blob/main/docs/S1-SLICE.md) 已记录并发预占、支付确认、超时释放和真实 RocketMQ 消费。后续改价改库存与模型草案属于另一个尚未实现的切片。

### 受控变更交付

[change-delivery](https://github.com/weihuaguo270-ops/change-delivery) 验证 **Issue → shadow → 人工审批 → mock Draft PR** 的流程。审批绑定 `plan_sha256`，计划变化后需要重新审批。

[P1 验收记录](https://github.com/weihuaguo270-ops/change-delivery/blob/main/docs/P1_ACCEPTANCE.md) 覆盖正常流程、未授权和指纹不一致等情况。下一阶段的 Go 服务侧已确定 Webhook、任务队列、状态持久化和 GitHub API 的范围，实际服务实现尚未开始。

## 失败分析与发版前评测

这两个工具分别承担不同工作，也可通过 Format B / Episode 轨迹参与应用的离线验证：

- [**trace-debugger**](https://github.com/weihuaguo270-ops/trace-debugger)：检测工具报错、空检索、重复调用、验收失败等规则信号，比较基线，导出 findings，并通过 `verification_ref` 关联可检查的回归依据。
- [**llm-eval-engine**](https://github.com/weihuaguo270-ops/llm-eval-engine)：消费轨迹、业务结果与 failure-gate，进行过程与结果评测、Judge 校准和证据汇总，给出 `pass`、`review` 或 `hold`。主干已补充判定依据身份与 Rubric 指纹检查。

当前结果来自离线评测、CI 与沙箱实验。各仓保留校准方法、数据划分和复现入口，便于核对具体结论。

[Trace Debugger 当前状态](https://github.com/weihuaguo270-ops/trace-debugger/blob/master/docs/STATUS.md) · [LLM Eval Engine 当前状态](https://github.com/weihuaguo270-ops/llm-eval-engine/blob/master/docs/STATUS.md)

## 推理实验

[llm-inference-pipeline](https://github.com/weihuaguo270-ops/llm-inference-pipeline) 使用 NumPy 建立参考实现，用 PyTorch 对比 **Prefill/Decode、Static/Paged/Prefix KV Cache、GQA/MLA 和解码策略**，分别测量 TTFT、TPOT、吞吐与缓存开销。

公开基准按具体硬件和负载解释结果。本地新增的 GPU 实验清单与目录整理待提交、验证后再同步公开材料。

## 技术与关注方向

- **应用与服务：** Python、Go、FastAPI、JavaScript、PostgreSQL、SQLite、Redis、RocketMQ。
- **Agent 与质量：** ReAct、工具调用、流式输出、上下文管理、文档引用与版本、轨迹分析、Judge 校准与发布前评测。
- **推理与实验：** PyTorch、NumPy、Prefill/Decode、KV Cache、GQA/MLA、解码策略与性能基准。
- **工程交付：** GitHub Actions、pytest、容器化、隔离测试与可复现验证。

## 联系

- **Email：** weihuaguo270@gmail.com
- **GitHub：** [weihuaguo270-ops](https://github.com/weihuaguo270-ops)
- 寻找 Agent 研发、LLM 评测、大模型推理与后端工程相关的实习或工程机会。
