# 注释与文档 Code-Spec

## Purpose

约束方法注释、字段注释、复杂逻辑行注释和接口文档同步方式。

## Applies When

以下任务必须阅读本文件：

- 新增或修改 Controller 接口方法
- 新增或修改 Service 业务方法
- 新增或修改 Request / Response / DTO / VO / Entity 字段
- 新增复杂业务判断、状态流转、金额、时间、权限逻辑
- 修改接口文档相关注解

## Contracts

### Method Comment Contract

以下方法必须补充方法注释：

- Controller 接口方法
- Service 业务方法
- public 工具方法
- 对外 client / adapter 方法
- 有特殊事务、幂等、锁、权限要求的方法
- 复杂私有方法

简单 getter / setter、显而易见的简单私有方法不强制注释。

方法注释应说明：

- 方法用途
- 关键业务规则
- 重要参数含义
- 返回值含义
- 重要异常或边界

多行块注释如需换行，使用 `<p>` 方便 IDEA 展示。

### Field Comment Contract

以下模型字段应补充字段注释：

- Request
- Response
- DTO
- VO
- Entity
- BO
- 配置属性类
- 枚举字段

字段注释应说明业务含义。

如果字段是状态、类型、来源、渠道等编码值，应说明可选值或关联枚举。

### Inline Comment Contract

复杂逻辑必须补充必要行注释，尤其是：

- 状态流转
- 权限判断
- 金额计算
- 时间窗口判断
- 幂等判断
- 特殊兼容逻辑
- 数据修复逻辑
- 数据库方言差异

注释应解释为什么这样做，而不是重复代码。

### API Documentation Contract

如果项目使用 Swagger、Knife4j 或 OpenAPI，应跟随项目已有注解风格。

Spring Boot 2.x 项目可能使用 Swagger 2 / Knife4j 老注解。

Spring Boot 3.x 项目更常见 OpenAPI 3 注解。

不要混用两套文档注解，除非项目已有混用。

## Validation & Error Matrix

| Condition | Required Behavior |
| --- | --- |
| 新增 Controller 方法无用途说明 | 补方法注释或项目文档注解 |
| Request / Response 字段无含义 | 补字段注释 |
| 状态码字段无枚举说明 | 补可选值或关联枚举 |
| 复杂业务分支无说明 | 补行注释说明业务原因 |
| 注释与代码不一致 | 更新或删除注释 |
| 注释只重复代码 | 删除或改为解释业务原因 |

## Good / Base / Bad Cases

- Good：`status` 字段注释写明 `用户状态：1-启用，0-禁用`，并关联 `UserStatus`。
- Base：简单内部私有转换方法名称清晰，无需额外注释。
- Bad：给 `setUsername` 上方写 `// 设置用户名`。

## Wrong vs Correct

### Wrong

```java
// 设置用户名
user.setUsername(username);
```

### Correct

```java
// 用户名来自实名认证结果，不能使用前端提交的昵称
user.setUsername(realNameAuthResult.getName());
```

## Tests Required

注释本身不要求单独测试。

但如果注释描述了业务规则，相关代码应有测试覆盖，例如：

- 状态流转规则
- 权限判断
- 金额计算
- 时间窗口
- 幂等行为

## Project Refinement Notes

初始化到历史项目后，应补充：

- 是否要求 JavaDoc
- 是否使用 Swagger / Knife4j / OpenAPI
- 字段注解风格
- 枚举字段说明方式
- 多行注释是否要求 `<p>`
- 哪些方法可以不写注释
