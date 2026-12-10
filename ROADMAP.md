# Wye Product Roadmap | 产品路线图

> Wye is a Salesforce Runtime Workspace. Multi-Org Runtime is the foundation, Workspace is the operating environment, and Permission Analysis is the primary domain capability.
>
> Wye 是 Salesforce Runtime Workspace。Multi-Org Runtime 是运行基础，Workspace 是统一工作环境，Permission Analysis 是核心领域能力。

This roadmap describes product direction, not guaranteed release dates or claims that planned capabilities are already shipped. Internal engineering tasks and implementation decisions remain in the private development repository.

本路线图描述产品方向，不构成发布日期承诺，也不代表规划能力已经交付。内部工程任务与实现决策由私有研发仓库管理。

## Current release focus | 当前发布重点

### Wye 2.0 — Runtime Workspace + Permission Analysis

- **Multi-Org Runtime:** reliable Org sessions and explicit execution context.
- **Workspace:** a unified environment for supported SOQL, REST, bulk data and developer workflows.
- **Permission Analysis:** User Access, User Compare, Resource Exposure and Record Exposure, with explainable results and explicit coverage / failure semantics.
- **Release quality:** automated checks, lifecycle regression, real Salesforce Org acceptance, user documentation and Chrome Web Store release.

### Wye 2.0 — 运行时工作空间与权限分析

- **Multi-Org Runtime：** 可靠的 Org Session 与明确的执行上下文。
- **Workspace：** 统一承载当前版本支持的 SOQL、REST、批量数据与开发工作流。
- **Permission Analysis：** 用户访问、用户比较、资源暴露与记录暴露，提供可解释结果并明确 Coverage 与失败语义。
- **发布质量：** 自动化检查、生命周期回归、真实 Salesforce Org 验收、用户文档与 Chrome Web Store 发布。

## Future direction | 后续方向

### Reference / Resource Relationship Analysis

Explore relationships among Salesforce metadata resources through an evidence-backed Resource / Relationship model. This is future product direction and is not included in the Wye 2.0 launch scope.

通过有证据支撑的 Resource / Relationship 模型探索 Salesforce Metadata 资源之间的关系。这是后续产品方向，不属于 Wye 2.0 发布范围。

### Advanced Org Analysis

Consider cross-resource investigation, impact analysis and carefully scoped what-if evaluation only after the runtime and Permission foundations have been validated through real usage.

只有在 Runtime 与 Permission 基础能力经过真实使用验证后，再考虑跨资源调查、影响分析与边界明确的模拟评估。

## Status | 状态说明

- Roadmap items describe intended direction, not current availability.
- Changelog records shipped functionality.
- Documentation records supported workflows, coverage and known limitations.
- Priorities are guided by reliability, verifiability and practical investigation value rather than feature count.

- Roadmap 描述规划方向，不代表当前已经可用。
- Changelog 记录实际交付的功能。
- Documentation 说明支持的工作流、覆盖范围与已知限制。
- 优先级以可靠性、可验证性和实际调查价值为依据，而不是单纯增加功能数量。
