# 项目级 Spec 补充指南

初始化本模板后，应让模型基于当前项目补充更精确的项目级规范。

## 推荐补充内容

### 1. 项目基础信息

- 项目名称
- 业务领域
- Spring Boot 版本
- Java 版本
- 构建工具
- 数据库
- ORM 技术
- 主要中间件

### 2. 包结构

记录真实包结构，例如：

```text
controller
service
service.impl
mapper
repository
entity
dto
vo
config
common
utils
```

说明每个包的职责。

### 3. 统一响应

补充当前项目实际响应包装：

- 类名
- 成功响应写法
- 失败响应写法
- 分页响应写法
- 错误码字段
- 消息字段
- 数据字段

### 4. 异常体系

补充：

- 业务异常类
- 系统异常类
- 错误码枚举
- 全局异常处理器
- 参数校验异常处理

### 5. ORM 规范

如果使用 MyBatis：

- Mapper 命名
- XML 位置
- ResultMap 规范
- 分页插件
- 逻辑删除
- 租户插件

如果使用 JPA：

- Entity 命名
- Repository 命名
- Specification / QueryDSL / JPQL 使用方式
- 懒加载和事务约定

如果混用：

- 哪些场景用 MyBatis
- 哪些场景用 JPA
- 哪些表由谁负责写入

### 6. 公共工具类清单

列出项目已有工具类，避免重复造轮子：

- 字符串工具
- 日期工具
- JSON 工具
- Bean 转换
- 文件工具
- 加解密工具
- 脱敏工具
- 分页工具
- Excel 工具

### 7. 注释规范

结合项目实际文档工具补充：

- 是否使用 Swagger / OpenAPI / Knife4j
- 字段注释格式
- 方法注释要求
- 是否要求 `@Schema` / `@ApiModelProperty`

### 8. 测试与命令

补充：

- 启动命令
- 单元测试命令
- 集成测试命令
- 指定模块测试命令
- 是否需要数据库环境
- 是否使用 Testcontainers

## 建议提示词

初始化后可以让模型执行：

```text
请基于当前项目代码，阅读本项目的包结构、统一响应、异常体系、ORM 使用方式、数据库配置、公共工具类、测试方式，并补充 .trellis/spec 中的项目级规范。不要修改业务代码，只更新 spec 文档。
```
