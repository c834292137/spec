# Spring Boot Java Web 项目总规范

## 规范优先级

执行任何任务时，按以下优先级判断：

1. 用户当前明确要求
2. 当前项目已有代码风格和实现方式
3. 当前项目已有文档和 spec
4. 本模板规范
5. 通用 Spring Boot / Java Web 最佳实践

如果本模板与当前项目事实冲突，以当前项目为准，并在必要时补充或修正项目 spec。

## 默认假设

除非当前项目明确不是这样，否则默认：

- 项目是 Spring Boot Java Web 后端项目。
- Controller 负责 HTTP 入参、出参和边界校验。
- Service 负责业务规则、状态流转、事务边界和编排。
- Mapper / Repository / DAO 负责数据库访问。
- Entity / DO / PO 是持久化模型。
- DTO / BO / VO / Request / Response 按项目既有命名区分用途。
- 数据库变更、接口变更、核心业务语义变更都需要明确说明影响。

## Spring Boot 版本兼容

本模板兼容 Spring Boot 2.x 和 3.x。

修改框架相关代码前，必须先确认项目版本：

- Spring Boot 2.x 通常使用 `javax.*`
- Spring Boot 3.x 使用 `jakarta.*`

不要在未明确要求迁移的情况下，把 `javax.*` 改成 `jakarta.*`。

不要擅自升级：

- Java 版本
- Spring Boot 版本
- MyBatis / MyBatis-Plus
- Hibernate / JPA
- Lombok
- Hutool
- 数据库驱动
- Maven / Gradle 插件

## 通用强制规则

- 修改前先定位现有实现，优先复用现有代码。
- 不重复造基础工具轮子。
- 不引入与任务无关的新框架、新模块、新抽象。
- 不擅自修改公共接口、数据库结构、核心业务语义。
- 不硬编码密钥、密码、Token、环境地址和敏感配置。
- 不吞异常、不静默失败。
- 不在日志中输出敏感数据。
- 不保留调试日志、临时代码、未使用导入和废弃代码。
- 修改函数签名时，必须同步更新所有调用点。
- 新增/修改重要方法、模型字段、复杂分支时，必须补充必要注释。

## 工具复用原则

在新增工具方法前，必须先查找项目是否已有：

- 字符串工具
- 空值判断工具
- 集合工具
- 日期时间工具
- JSON 工具
- Bean 转换工具
- 加解密工具
- 脱敏工具
- 文件工具
- 分页工具
- 响应封装
- 异常码和异常类
- 枚举和常量

如果项目已经使用 Hutool，可以优先复用 Hutool 中稳定、清晰的能力，例如：

- `StrUtil`
- `ObjectUtil`
- `CollUtil`
- `DateUtil`
- `LocalDateTimeUtil`
- `BeanUtil`
- `JSONUtil`
- `FileUtil`

但不要为了使用 Hutool 而使用 Hutool。JDK、Spring 或项目已有工具更清晰时，应优先使用更清晰的方案。

## 可选技术模块

本模板覆盖 MyBatis、JPA、SQL Server、MySQL、Lombok、Hutool 等常见能力。

只应用当前项目实际使用的部分。

项目未使用的技术，不要因为模板中出现就主动引入。
