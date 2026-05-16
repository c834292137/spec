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

本模板用于历史项目或新项目首次初始化 `.trellis/spec/` 时提供通用基线。

它不是要替代项目已有规范，而是帮助 Trellis 和模型先按主流 Java Web 规范协作，再根据项目真实代码逐步补充项目级 spec。

## 核心原则

1. 当前任务明确要求优先。
2. 当前项目已有代码和规范优先。
3. 本模板只作为通用兜底规范。
4. 发现模板与项目事实冲突时，不要强行套模板，应以项目为准并补充项目 spec。
5. 不要因为模板提到某项技术，就主动引入项目没有使用的技术。

## 推荐阅读顺序

1. `index.md`
2. `backend/architecture.md`
3. 根据任务类型阅读 `backend/` 下相关规范
4. 编码前和交付前阅读 `guides/checklist.md`

## 初始化后建议

初始化到历史项目后，建议让模型执行一次只读分析：

```text
请基于当前项目代码，阅读包结构、统一响应、异常体系、ORM 使用方式、数据库配置、公共工具类、注释风格、接口文档方式、测试方式，并补充 .trellis/spec 中的项目级规范。不要修改业务代码，只更新 spec 文档。
```

## 使用命令

```bash
trellis init --registry gh:c834292137/spec/marketplace --template springboot-java-web
```
