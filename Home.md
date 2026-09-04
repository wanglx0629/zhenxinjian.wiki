# 臻心减（zhenxinjian）项目文档

> 微信小程序 · 生活化减脂工具：「你的私人减脂搭子」
> 三端工程：用户小程序（UniApp）+ PC 运营管理后台（Vue 3 + Element Plus）+ 后端（Spring Boot 3）
> 脚手架来源：[create-luote](https://create.luote996.cn/guide/getting-started.html)

本 Wiki 是本项目的**约束资产与文档中心**（SDD / Harness Engineering），与主代码仓库 [zhenxinjian](https://github.com/wanglx0629/zhenxinjian) 分离维护。所有 AI Coding Agent 与开发者从这里开始。

## 快速导航

| 分区 | 内容 | 入口 |
|------|------|------|
| 最高原则 | 项目宪法：技术栈、架构分层、硬性边界、SDD 双循环门禁 | [Constitutions](Constitutions) |
| Harness 约束 | 安全 / 架构 / 资源 / 业务四类上下文约束 | [security](harness-security) · [architecture](harness-architecture) · [resource](harness-resource) · [business](harness-business) |
| 工具模式 | AI Agent 可调用工具与权限层级 | [tool-schema](harness-tool-schema) |
| 评测集 | 约束验收场景（含计算口径断言） | [eval-set](harness-eval-set) |
| 知识库 | ADR、前后端架构、设计系统、测试策略、代码规范、业务不变量 | [ADR 索引](arch-adr) · [后端架构](arch-backend) · [前端架构](arch-frontend) · [设计系统](design-system) · [测试策略](test-strategy) · [Java 规范](code-standard-java) · [TS 规范](code-standard-typescript) · [业务不变量](business-invariants) |
| 需求 | PRD 索引与口径裁决、MVP v1 | [PRD 索引](prd-index) · [MVP v1](prd-mvp-v1) |
| 项目自述 | 项目介绍 / 技术栈说明 / 开发规范 | [项目介绍](01-项目介绍) · [技术栈说明](02-技术栈说明) · [开发规范](03-开发规范) |

## 开发流程（SDD 双循环）

一切变更走 [宪法 §6 门禁](Constitutions#6-sdd-双循环开发流程与门禁)：

`openspec propose` → brainstorm → plan → execute →（可选）khufu 测试金字塔 →（可选）BDR → `openspec verify` → `openspec archive`

## 需求真源

原始 PRD（docx / PDF / 高保真原型）存放在主代码仓库 `MRD-PRD/` 目录，不进入本 Wiki：

1. `臻心减-V1.1-最终版PRD-开发交付版.docx`（9/3 图片公式定稿，口径最高优先级）
2. `臻心减_PRD_V1.1_含食物库.docx`（数据模型、埋点、异常处理）
3. `臻心减小程序V1.1高保真原型/`（16 页 / F01–F27）

## 文档维护

- 修订约束资产：在主仓库运行 `/khufu-harness`（带内容定向写入，或不带内容做差异驱动修订），再同步推送本 Wiki。
- 冲突裁决：本 Wiki 与主仓库 `docs/` 内容冲突时，以主仓库为准并及时同步。
