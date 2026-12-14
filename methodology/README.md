# Methodology

FDE 工作方法与交付流程。该模块关注如何把模糊的业务问题转化为可验证、可实施、可交付的工程任务。

## 内容索引

| 文档 | 说明 | 状态 |
|---|---|---|
| [business-discovery.md](./business-discovery.md) | 业务发现方法：从 Stakeholder、Workflow、Pain Point 到 MVP 和 Success Metrics | 初版 |

## 学习顺序

1. 阅读 `business-discovery.md`，理解业务发现的步骤、方法和交付物。
2. 使用 `projects/contract-document-intelligence/interview-guide.md` 准备并开展业务访谈。
3. 将访谈和流程观察结果记录到 `projects/contract-document-intelligence/discovery-brief.md`。
4. 与业务相关人员核对事实、问题优先级和 MVP 范围，形成经确认的 Discovery Brief。
5. 通过评审后再进入 Solution Design，不提前锁定 OCR、LLM、Ontology 或 Agent 等技术方案。

## 方法论原则

- **Evidence before Assumption**：事实、假设和未知项必须分开记录。
- **Problem before Solution**：先确认问题，再讨论技术实现。
- **Workflow before Feature**：先理解完整业务流程，再定义功能。
- **Outcome before Output**：优先定义业务结果，而不是功能数量。
- **Smallest Useful Scope**：先选择能够验证核心价值的最小范围。
- **Validate with Users**：关键结论必须由实际使用者或流程负责人确认。

## 当前实践任务

**Task 01 — Business Discovery**：以 OA 合同归档扫描件为候选场景，完成利益相关者识别、现状流程梳理、痛点验证、业务影响评估和 MVP 范围定义。

> 当前场景仅用于训练 FDE 业务发现能力。除“OA 合同归档材料包含扫描件”这一已知背景外，业务流程、用户痛点、处理量、耗时、错误率和优先级均需调研确认，不应直接当作既定事实。
