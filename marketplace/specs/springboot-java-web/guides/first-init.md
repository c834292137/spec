# 首次初始化指南

本模板用于首次初始化 Spring Boot Java Web 项目的 `.trellis/spec/`。

初始化后，模型应先阅读当前项目代码，再补充项目专属规范。

## 初始化后的第一步

让模型检查项目实际情况：

- Spring Boot 版本
- Java 版本
- Maven / Gradle
- 包结构
- Controller 风格
- Service 风格
- ORM 技术：MyBatis / MyBatis-Plus / JPA
- 数据库：SQL Server / MySQL / 其他
- 统一响应包装
- 异常类和错误码
- 权限和认证方式
- 公共工具类
- 测试框架
- 启动命令和测试命令

## 初始化后的补充目标

建议补充：

- 项目实际分层和包结构。
- 统一响应对象示例。
- 统一异常处理示例。
- Request / Response / DTO / Entity 命名规范。
- MyBatis XML 风格或 JPA Repository 风格。
- 数据库命名规范。
- 公共工具类索引。
- 代码注释实际要求。
- 常用命令。
- 不允许修改的边界。

## 不要做的事

首次初始化后不要立刻：

- 大规模重构项目。
- 升级 Spring Boot 或 Java。
- 替换 ORM 技术。
- 新增另一套响应包装。
- 新增另一套异常体系。
- 新增另一套工具类库。
- 修改数据库结构。

除非用户明确要求。
