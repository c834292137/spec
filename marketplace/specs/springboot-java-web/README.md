# Spring Boot Java Web Spec

这是一份面向 Trellis 的中文 Spring Boot Java Web 初始化型 spec 模板。

它适用于常见 Java Web 后端项目，尤其是以下技术组合中的一种或多种：

- Spring Boot 2.x / 3.x
- Java 8 / 11 / 17 / 21
- MyBatis / MyBatis-Plus
- Spring Data JPA / Hibernate
- SQL Server / MySQL
- Lombok
- Hutool
- Maven / Gradle

## 模板定位

本模板用于项目首次初始化 `.trellis/spec/` 时提供通用基线，不假设每个项目都使用全部技术栈。

初始化完成后，应让模型结合当前项目实际代码继续补充和优化 spec，例如：

- 实际包结构
- 统一响应格式
- 异常类和异常码
- 权限模型
- 数据权限和租户隔离
- ORM 实际使用方式
- 数据库字段命名
- 公共工具类清单
- 测试命令和运行命令
- 部署和配置约定

## 使用原则

1. 明确需求优先。
2. 当前项目已有代码和规范优先。
3. 项目内已有 spec / README / CLAUDE.md 等文档优先。
4. 本模板作为通用兜底规范。
5. 不要因为本模板存在，就强行引入项目没有使用的技术。

## 推荐阅读顺序

1. `index.md`
2. `backend/index.md`
3. 根据任务类型阅读 `backend/` 下的相关规范
4. 编码前阅读 `guides/implementation-checklist.md`
5. 交付前阅读 `guides/review-checklist.md`

## 重要约束

- 不要重复造基础工具轮子，优先复用项目已有工具类、常量、枚举、转换器和公共组件。
- 新增或修改重要方法时，应补充清晰的方法注释。
- 请求对象、响应对象、DTO、VO、Entity 等数据结构字段应补充字段注释。
- 复杂业务判断、状态流转、金额/时间/权限逻辑应补充必要行注释。
- 注释要解释业务含义、约束和原因，不要只复述代码。
