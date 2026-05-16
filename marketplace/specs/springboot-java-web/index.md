# Spring Boot Java Web Code-Spec 总则

## Code-Spec First Rule

本模板中的 spec 优先表示 **code-spec**，不是原则型开发手册。

Code-spec 必须尽量描述可执行契约：

- 代码签名和层级边界
- 请求、响应、DTO、Entity、SQL、配置字段
- 校验规则和错误行为
- Good / Base / Bad Cases
- Wrong vs Correct
- 必需测试和断言点

如果一次变更涉及接口、数据库、跨层数据流、配置、缓存、MQ、定时任务或外部系统，必须补充 code-spec 深度内容。

## 规范优先级

执行任务时按以下优先级判断：

1. 用户当前明确要求
2. 当前项目已有代码、测试和运行结果
3. 当前项目已有文档、spec、README、CLAUDE.md
4. 本模板规范
5. 通用 Spring Boot / Java Web 最佳实践

如果本模板与当前项目事实冲突，以当前项目为准，并更新项目 spec 记录真实约定。

## 历史项目协作契约

历史项目中不得先套模板再改代码。

必须按以下顺序工作：

1. 只读检索类似实现。
2. 识别项目现有包结构、响应包装、异常体系、ORM、工具类、测试方式。
3. 判断本模板规则是否适用。
4. 冲突时以项目为准。
5. 如果发现可复用项目约定，应补充到 `.trellis/spec/`。

## Spring Boot 版本契约

修改框架相关代码前必须确认项目版本：

| 项目版本 | 常见包名 | 约束 |
| --- | --- | --- |
| Spring Boot 2.x | `javax.*` | 不要擅自迁移到 `jakarta.*` |
| Spring Boot 3.x | `jakarta.*` | 不要回退到 `javax.*` |

禁止在未明确要求时升级：

- Java 版本
- Spring Boot 版本
- MyBatis / MyBatis-Plus
- Hibernate / JPA
- Lombok
- Hutool
- 数据库驱动
- Maven / Gradle 插件

## 依赖与配置契约

新增依赖前必须证明项目已有能力不能满足需求。

新增依赖时必须说明：

- 依赖名称和版本
- 解决的问题
- 为什么不用 JDK / Spring / Hutool / 项目已有工具
- 传递依赖影响
- 许可证和安全扫描风险

新增配置项时必须说明：

- key
- 默认值
- 是否必填
- 示例值
- 生效环境
- 对启动、部署、测试的影响

禁止提交真实密钥、密码、Token、生产地址和敏感配置。

## Mandatory Output for Cross-Layer Changes

如果任务包含以下任一内容：

- 新增或修改 API 签名
- 修改跨层 Request / Response / DTO / Entity 契约
- 修改数据库 schema / SQL 行为
- 修改配置、缓存、MQ、定时任务、文件、外部系统集成

相关 spec 更新必须包含：

1. Scope / Trigger
2. Signatures
3. Contracts
4. Validation & Error Matrix
5. Good / Base / Bad Cases
6. Tests Required
7. Wrong vs Correct

## Project Refinement Notes

初始化到历史项目后，应让模型基于项目代码补充：

- 实际包结构
- 统一响应格式
- 异常类和错误码
- ORM 使用方式
- 数据库方言和命名规范
- 权限、数据权限、多租户、审计字段
- 公共工具类清单
- 日志和链路追踪方式
- 接口文档工具
- 测试命令和断言标准
