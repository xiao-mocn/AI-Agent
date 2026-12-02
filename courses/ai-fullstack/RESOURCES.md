# AI 全栈工程师 Resources

## Knowledge

### 当前 Java 全栈主线（按需阅读）

- [Spring：构建 REST 服务](https://spring.io/guides/gs/rest-service/)
  用于恢复期的最小 HTTP API；只读当前练习涉及的路由、请求和响应部分。
- [Spring Boot：测试应用](https://docs.spring.io/spring-boot/reference/testing/spring-boot-applications.html)
  用于建立 Controller 和关键业务路径的可复核测试。
- [PostgreSQL：官方入门教程](https://www.postgresql.org/docs/current/tutorial.html)
  用于表、查询、外键与事务练习；先理解 SQL，再接数据访问框架。
- [MyBatis Spring Boot Starter](https://mybatis.org/spring-boot-starter/mybatis-spring-boot-autoconfigure/index.html)与 [MyBatis Mapper XML](https://mybatis.org/mybatis-3/sqlmap-xml.html)
  用于任务工作台的数据访问，并与公司项目的 Mapper/XML 写法建立联系；实际依赖版本按项目 Spring Boot 版本核定。
- [The Odin Project：全栈 JavaScript 路径](https://www.theodinproject.com/paths/full-stack-javascript)与 [Full Stack Open](https://fullstackopen.com/en/part0/general_info/)
  用于参考项目练习与前后端贯通的课程结构；不是 Java 主线教材，也不要求重做已有前端基础。

### 后续 AI 工作流与 Agent（一旦全栈项目通过验收再读）

- [Spring AI：DeepSeek Chat](https://docs.spring.io/spring-ai/reference/api/chat/deepseek-chat.html)
  用于在 Java 项目中接入用户可用的模型；密钥、模型和依赖版本以动手时的官方文档为准。
- [Spring AI：工具调用](https://docs.spring.io/spring-ai/reference/api/tools.html)与 [评估测试](https://docs.spring.io/spring-ai/reference/api/testing.html)
  用于学习工具接口、运行边界和可复核的 AI 结果验证。
- [Anthropic：构建有效的 AI Agent](https://www.anthropic.com/research/building-effective-agents)
  用于区分固定工作流与自主 Agent，判断何时需要增加模型决策能力；不依赖 Claude API 才能学习这些设计原则。

### 公司项目一手资料（本地只读，工作相关时查阅）

- `E:\project\eao-api\README.md` 与 `E:\project\eao-api\pom.xml`
  eao-api 的模块职责、构建边界和 Maven 聚合关系。用于：第 53 课绘制项目地图，不作为 Java 语法教材。

- `E:\project\eao-front\src\api\iot\brand\index.ts`
  品牌管理前端 API 地址与 HTTP 方法的一手来源。用于：从熟悉的 TypeScript 调用反查后端入口。

- `E:\project\eao-api\domains\eao-model\src\main\java\com\dgc\ems\hmi\model\controller\admin\brand\BrandController.java`
  品牌管理 HTTP 入口。用于：识别 Controller、参数绑定、校验和统一响应包装。

- `E:\project\eao-api\domains\eao-model\src\main\java\com\dgc\ems\hmi\model\service\model\brand\BrandService.java` 与 `BrandServiceImpl.java`
  品牌管理业务接口和实现。用于：识别依赖注入、业务校验、事务和 Mapper 调用。

- `E:\project\eao-api\domains\eao-model\src\main\java\com\dgc\ems\hmi\model\dal\dataobject\model\brand\BrandInfoDO.java` 与 `dal\mapper\model\brand\BrandInfoMapper.java`
  品牌数据对象和 MyBatis-Plus 查询入口。用于：理解 DO、表映射和分页查询条件。

- `E:\project\eao-api\domains\eao-model\src\main\java\com\dgc\ems\hmi\model\convert\device\BrandConvert.java`
  MapStruct 对象转换边界。用于：理解请求/响应 VO 与数据库 DO 为什么不直接混用。

### 既有后端与 Node.js 课程资料（按需对照）

- [Apache Maven：多模块项目指南](https://maven.apache.org/guides/mini/guide-multiple-modules.html)
  Maven 官方说明 Reactor 如何收集、排序和构建多个模块。用于：理解 `eao-api` 根 POM 与四个子模块的构建关系。

- [Apache Maven：POM 与项目聚合](https://maven.apache.org/guides/introduction/introduction-to-the-pom.html#project-aggregation)
  Maven 官方说明 `packaging=pom`、`modules`、继承和聚合的区别。用于：阅读父 POM 和模块 POM。

- [Spring Boot：组织代码结构](https://docs.spring.io/spring-boot/reference/using/structuring-your-code.html)
  Spring Boot 官方说明主应用类、根包和组件扫描之间的关系。用于：理解 `app` 为什么能够发现领域模块中的组件。

- [Spring Framework：请求映射](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-requestmapping.html)
  Spring MVC 官方说明类级共享路径、方法级映射及 `@GetMapping`、`@PostMapping` 等快捷注解。用于：根据 HTTP 方法和 URL 定位 Controller 方法。

- [Spring Framework：注解式 Controller](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann.html)
  Spring MVC 官方说明 `@RestController` 的组件身份和响应体语义。用于：识别 Java 类是否为 HTTP 请求入口。

- [Node.js 官方入门指南](https://nodejs.org/en/learn/getting-started/introduction-to-nodejs)
  官方文档，覆盖事件循环、模块系统、HTTP 基础。用于：第一次写 Node.js 时的参考基准。

- [Hono 官方文档](https://hono.dev/docs/)
  轻量级、TypeScript-first 的 Web 框架，语法接近前端开发者的直觉。用于：构建后端 API 路由。

- [Prisma 官方入门](https://www.prisma.io/docs/getting-started)
  TypeScript ORM，有完整类型提示，类似前端 SDK 的使用体验。用于：数据库建模和查询。

### 既有 Node.js 课程的 AI 资料（选修）

- [Anthropic Claude API 官方文档](https://docs.anthropic.com/en/docs/quickstart)
  一手资料，覆盖 Messages API、流式响应、Tool Use。用于：一切 Claude 相关集成。

- [Vercel AI SDK 文档](https://sdk.vercel.ai/docs/introduction)
  统一封装多个 LLM 提供商，提供流式 UI 组件。用于：快速实现前后端流式对话。

### 既有 Node.js 课程的部署资料（选修）

- [Render 文档](https://render.com/docs)
  旧 Node.js 课程所用的托管平台资料；Java 项目的部署平台留到交付阶段依据当时条件选定。

- [Vercel 部署文档](https://vercel.com/docs)
  旧课程的前端及 Serverless 部署资料，当前不预设它为 Java 后端的部署平台。

## Wisdom（社区）

- [Discord: Anthropic Developer Community](https://discord.gg/anthropic)
  官方社区，有 Claude API 使用问题的一手解答。

- [r/LocalLLaMA](https://reddit.com/r/localllama) / [r/OpenAI](https://reddit.com/r/openai)
  AI 开发者社区，可以找到实践经验和陷阱分享。

## Gaps

- 第一周脱稿诊断尚未开展，具体薄弱点未知；后续补充资料应依据诊断证据选择，而不是预先积累整套教程。
