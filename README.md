# 郭伟华 | Guo Weihua

**哈尔滨工程大学 · 计算机科学与技术 · 2027 届本科**

关注 **Agent 业务应用与 Go 后端开发**。围绕实际工作中的知识整理与库存处理，分别建设业务应用和后端服务，重视完整流程、数据一致性与可复现验证。

## 两个主项目

| 项目 | 方向 | 核心工作 |
| --- | --- | --- |
| [**work-assistant**](https://github.com/weihuaguo270-ops/work-assistant) | 业务应用 · Agent 工作区 | 网页知识整理、个人文档管理、授权共享与团队知识汇总 |
| [**inventory-write-control**](https://github.com/weihuaguo270-ops/inventory-write-control) | Go 后端 · 库存服务 | 幂等预占、并发库存控制、支付确认、超时释放与消息处理 |

## work-assistant｜个人与团队知识工作区

**把网上的知识变成自己的文档，让团队看见彼此的积累。**

读过的文章往往只留下链接，团队成员也很难了解同事最近积累了什么。work-assistant 让用户把网页链接和整理要求交给 Agent，得到带来源和标签的文档；个人再决定哪些资料共享给团队，按时间、标签和成员组织汇总。

**读取资料 → 整理文档与标签 → 确认保存 → 搜索与引用讨论 → 授权共享 → 团队汇总与分析。**

- **按用途整理资料。** 根据读者、结构和关注点，把网页整理成操作手册、专题笔记或升级清单；支持本地文件与文件夹批量导入。
- **在文档旁持续工作。** 搜索标题与正文、编辑标签、引用选中文字与 Agent 讨论；文档会话分别保存，历史版本可以查看和恢复。
- **组织团队知识。** 管理员创建团队、生成一次性邀请码并管理成员；作者控制文档的私密与共享范围，团队汇总读取最新已保存内容。
- **让 Agent 理解团队资料。** 在获准访问的汇总内搜索、比较和归纳，回答保留作者、来源与文档版本。生成草稿与保存文档分开，更新需要明确授权。

**技术实现：** Python、FastAPI、JavaScript；本机文档使用 SQLite，企业入口使用 PostgreSQL 并提供 OIDC 登录接入。个人与团队 Agent 复用现有运行时、模型配置、工具调用和流式事件。

**当前进展：** 已发布 [v0.11.0-rc.1](https://github.com/weihuaguo270-ops/work-assistant/releases/tag/v0.11.0-rc.1) 预发布版，个人与团队工作区已合并到 `main`。已有隔离安装、数据库备份恢复与实现方浏览器验证；团队独立复验、真实企业登录及真实模型分析质量仍待完成。

[项目介绍与启动](https://github.com/weihuaguo270-ops/work-assistant#快速开始) · [团队知识汇总](https://github.com/weihuaguo270-ops/work-assistant#团队知识汇总) · [发布与安装包](https://github.com/weihuaguo270-ops/work-assistant/releases/tag/v0.11.0-rc.1) · [实现与验证范围](https://github.com/weihuaguo270-ops/work-assistant/blob/main/docs/specs/team-knowledge/evidence/implementation-20261128.md)

## inventory-write-control｜Go 库存预占后端

**围绕同一份库存，处理并发下单、重复请求、支付确认与超时释放。**

库存服务需要同时回答几个问题：多笔订单争抢同一 SKU 时如何限制成功数量，重复请求如何避免重复扣减，支付和超时消息重投时如何让状态只变化一次。

**下单预占 → PostgreSQL 落账 → 支付确认或超时释放 → 重放与并发验收。**

- **幂等预占。** 按幂等键查找已有预占记录，重复请求返回既有结果；Redis Lua 原子检查并扣减热库存。
- **事务与并发控制。** PostgreSQL 使用行锁检查可售数量并写入预占记录；数据库处理失败时执行对应的 Redis 补偿。
- **库存状态流转。** 支付成功确认占用，超时未支付释放预占；通过事件 ID 处理重复投递。
- **消息与接口共用处理路径。** RocketMQ 消费支付与超时事件，演示接口使用同一事件分发逻辑，便于对照验证。

**技术实现：** Go、PostgreSQL、Redis、RocketMQ、Docker Compose；目前采用单服务实现预占主路径。

**当前进展：** S1 闭环已有本机验收记录，覆盖预占、确认、释放、幂等与真实 RocketMQ 消费。其中一次并发验收记录为：可售库存 8，并发请求 28，成功 8、冲突 20。改价和改可售库存属于后续尚未实现的切片。

[项目介绍与运行](https://github.com/weihuaguo270-ops/inventory-write-control) · [S1 流程与验收记录](https://github.com/weihuaguo270-ops/inventory-write-control/blob/main/docs/S1-SLICE.md) · [项目范围](https://github.com/weihuaguo270-ops/inventory-write-control/blob/main/docs/SCOPE.md)

## 技术与关注方向

- **业务应用：** Python、FastAPI、JavaScript、Agent 工具调用、流式交互、文档与会话管理。
- **后端开发：** Go、REST API、PostgreSQL 事务与行锁、Redis Lua、RocketMQ、幂等与异常补偿。
- **工程实践：** Git、GitHub Actions、pytest、Docker Compose、隔离测试与可复现验收。

## 联系

- **Email：** weihuaguo270@gmail.com
- **GitHub：** [weihuaguo270-ops](https://github.com/weihuaguo270-ops)
- 寻找 **Agent 应用研发 / Go 后端开发** 相关实习或工程机会。

项目进展核对日期：2026-11-29（北京时间）。
