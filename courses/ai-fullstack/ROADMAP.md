# Java 全栈 → AI 工作流与 Agent：重启路线

更新于 2026-12-02。[MISSION.md](MISSION.md) 定义目标，[NOTES.md](NOTES.md) 定义教学和验收方式。旧课程和完成记录继续保留；用户已确认完成第 57 课，见[学习记录](learning-records/0060-completed-lesson-57.md)。第 58 课起按新主线推进，不按旧课编号推断掌握程度。

## 项目与阶段

贯穿项目是「个人任务工作台」。先做可靠的普通任务功能，再加入 AI 对任务的归纳和拟稿；Agent 的工具也只操作这个已验证的业务边界。默认每周约 6～10 小时，时间是估计，不是自动升级期限。

| 阶段 | 估计 | 作品与学习重点 | 晋级证据 |
| --- | --- | --- | --- |
| 0. 恢复与诊断 | 1～2 周 | 脱稿写最小任务 API，复述请求路径，写基础 SQL 与失败场景测试 | 记录独立完成、需要提示和无法解释的部分；针对薄弱点补练 |
| 1. Java 后端 | 4～6 周 | Spring Boot、任务 CRUD、参数校验、统一错误、PostgreSQL、SQL、MyBatis、筛选分页 | 不看完整范例，独立加一个字段或筛选项，并通过测试和 HTTP 验证 |
| 2. 完整全栈 | 4～6 周 | Vue 3 + TypeScript 页面、前后端联调、登录、用户数据隔离 | 从页面追踪到 SQL，独立定位并修复一个跨层问题 |
| 3. 可交付 | 2～3 周 | 关键路径测试、配置、构建、部署、运行检查和启动文档 | 他人能按文档运行；能展示测试与实际请求结果 |
| 4. AI 应用 | 3～4 周 | DeepSeek 接入、任务归纳与查询、模型错误和费用边界、固定样例验证 | AI 故障不破坏普通任务功能；固定样例可复核结果 |
| 5. 工作流与 Agent | 4～6 周 | 固定步骤的「查询 → 草稿 → 人工确认」，再加入有权限的工具调用、上限和日志 | 能说明程序和模型各决定什么；写操作受控，异常与终止路径可验证 |

先用 SQL 理解数据与查询，再接 MyBatis；JPA 作为已学过的对照，不并行维护第二条数据访问主线。公司项目用于代码导航，不成为课程练习的可写目标。时间可按诊断结果缩短或延长。

## 第一周：诊断，而非重播旧课

每次先独立尝试，再逐级提示。保留代码、测试输出和简短复盘，避免用「看懂了」代替可观察证据。

1. **会话 1：[第 58 课：画链路](lessons/0058-rebuild-task-request-path.html)。** 用户于 2026-12-03 选择跳过，尚无脱稿验收证据；可在后续复现时补做。
2. **会话 2：[第 59 课：最小任务 API](lessons/0059-first-task-api-in-memory.html)。** 在独立的课程练习分支，复用现有 `java-backend`，实现 `GET /api/tasks` 和 `POST /api/tasks` 的最小 Spring Boot 版本。先用内存数据，记录每次提示；不动旧课项目的用户数据。
3. **会话 3：验证失败路径。** 对空标题写至少一条自动化测试，并用实际 HTTP 请求核对成功路径；若进度允许，再增加单条任务接口的 404 场景。
4. **会话 4：SQL。** 用独立练习库写建表、插入、查询和按状态筛选四类 SQL，解释每条语句的输入与结果；本周不急着接 ORM。
5. **会话 5：延迟复现与变式。** 隔 24～72 小时，不看前面实现，增加「按状态筛选」。复盘哪些步骤独立完成、哪些需要提示，并据此决定下一课从 Java、HTTP、测试还是 SQL 补起。

本周只产出诊断证据，不据此声称已掌握全栈。若练习耗时超过预计，拆小继续，不跳过验证进入 AI 阶段。

## 学习资料的角色

- [The Odin Project 全栈路径](https://www.theodinproject.com/paths/full-stack-javascript)与 [Full Stack Open](https://fullstackopen.com/en/part0/general_info/)用于参考项目驱动和前后端贯通的课程结构，不作为 Java 主线逐课照搬。
- [Spring REST 入门](https://spring.io/guides/gs/rest-service/)、[Spring Boot 测试](https://docs.spring.io/spring-boot/reference/testing/spring-boot-applications.html)、[PostgreSQL 入门](https://www.postgresql.org/docs/current/tutorial.html)和 [MyBatis Spring Boot Starter](https://mybatis.org/spring-boot-starter/mybatis-spring-boot-autoconfigure/index.html)是对应阶段的一手资料。
- AI 阶段再读 [Spring AI 的 DeepSeek 接入](https://docs.spring.io/spring-ai/reference/api/chat/deepseek-chat.html)和[工具调用](https://docs.spring.io/spring-ai/reference/api/tools.html)；[Anthropic 的工作流与 Agent 设计文章](https://www.anthropic.com/research/building-effective-agents)用于理解何时增加自主性。
