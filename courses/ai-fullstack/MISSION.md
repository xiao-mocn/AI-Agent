---
name: ai-fullstack-mission
description: 先独立交付 Java 全栈应用，再逐步开发 AI 工作流与 Agent
metadata:
  type: project
---

# Mission: 从前端走向全栈与 AI Agent 开发

## Why

用户已有 Vue、React 和 TypeScript 生产经验，希望摆脱「跟着课件能做、独立开发只懂皮毛」的状态。先以贴近工作的 Java / Spring Boot 为后端主线，独立交付完整全栈应用；再在同一产品中逐步加入 AI 功能、工作流和受约束的 Agent。

## Success looks like

- 不照抄课件，能从需求拆出数据模型、API、前端页面和验证步骤，并解释一次请求从页面到数据库再返回的路径。
- 能独立完成并运行 Vue 3 + TypeScript、Spring Boot、PostgreSQL 组成的任务工作台，覆盖 CRUD、筛选分页、校验、错误处理、登录与用户数据隔离。
- 能写出和解释基本 SQL，用 MyBatis 实现数据访问；遇到一个未练过的小变更，能分析影响、检查 Git diff，并用自动化测试和 HTTP 请求验证。
- 能提供他人可复现的启动与部署说明，检查配置、运行状态和关键业务路径。
- 在稳定的全栈应用上加入受控的模型调用，处理失败、费用和结果验证；先实现固定步骤的 AI 工作流，再实现有工具权限、人工确认、执行上限与运行记录的 Agent。

## Constraints

- 每天约 1～2 小时；阶段时间仅为估计，以脱稿练习和变式验收决定是否前进。
- 前端基础可复用；既有 Node.js 和 Java 课程说明接触过相关概念，不能据此推断已经能独立构建。
- Java / Spring Boot 是唯一后端主线，Vue 3 + TypeScript 承担前端；先学 SQL，再学 MyBatis。既有 JPA 和 Node.js 内容作为参考或选修。
- 旧课程和学习记录保留；`eao-api`、`eao-front` 可用于只读代码导航，不把公司代码复制进课程项目。

## Out of scope

- 因停学而从 HTML、CSS、JavaScript 或全部旧课重新逐课学习。
- 同时推进 Node.js 与 Java 两套后端主线，或在全栈基础尚未通过验收前开始复杂 Agent 框架。
- 近期深入分布式中间件、微服务、多 Agent 编排、模型训练，或独立处理高风险生产变更。
