# 注释规范

## 总原则

注释是代码可维护性的一部分。

每次落地代码时，应同时补充必要注释，尤其是：

- 重要方法的方法注释。
- Request / Response / DTO / VO / Entity 字段注释。
- 复杂业务判断的行注释。
- 状态流转、金额、时间、权限等关键逻辑说明。

注释应解释业务含义、约束和原因，而不是简单复述代码。

## 方法注释

以下方法必须补充方法注释：

- public 方法。
- Controller 接口方法。
- Service 业务方法。
- 复杂私有方法。
- 工具类方法。
- 对外暴露的 client / adapter 方法。
- 有特殊事务、幂等、锁、权限要求的方法。

方法注释应说明：

- 方法用途。
- 关键业务规则。
- 重要参数含义。
- 返回值含义。
- 重要异常或边界。

示例：

```java
/**
 * 创建用户。<p>
 * 用户名必须唯一，创建后默认启用。
 *
 * @param request 创建用户请求
 * @return 用户信息
 */
public UserResponse createUser(CreateUserRequest request) {
    ...
}
```

多行块注释如需换行，使用 `<p>` 方便 IDEA 展示。

## 字段注释

以下模型字段应补充字段注释：

- Request
- Response
- DTO
- VO
- Entity
- BO
- 配置属性类
- 枚举字段

示例：

```java
/** 用户ID */
private Long userId;

/** 用户名 */
private String username;

/** 用户状态：1-启用，0-禁用 */
private Integer status;
```

字段注释应说明业务含义，不只重复字段名。

如果字段是状态、类型、来源、渠道等编码值，应说明可选值或关联枚举。

## 行注释

复杂逻辑应补充必要行注释，尤其是：

- 状态流转。
- 权限判断。
- 金额计算。
- 时间窗口判断。
- 幂等判断。
- 特殊兼容逻辑。
- 数据修复逻辑。
- 数据库方言差异。

示例：

```java
// 已审核的数据不允许再次提交，避免覆盖审批结果
if (AuditStatus.APPROVED.equals(entity.getStatus())) {
    throw new BusinessException("已审核数据不能重复提交");
}
```

## 不要写的注释

禁止添加无意义注释，例如：

```java
// 设置用户名
user.setUsername(username);

// 调用保存方法
userMapper.insert(user);
```

这类注释只重复代码，没有维护价值。

## 注释与代码同步

修改逻辑时，必须同步更新相关注释。

如果注释已经过期，应修正或删除。

不要保留误导性注释。

## API 文档相关注释

如果项目使用 Swagger / OpenAPI / Knife4j，应跟随项目已有注解风格，例如：

- `@ApiModelProperty`
- `@Schema`
- `@Operation`
- `@ApiOperation`

Spring Boot 2.x 项目可能使用 Swagger 2 / Knife4j 老注解。

Spring Boot 3.x 项目更常见 OpenAPI 3 注解。

不要混用两套文档注解，除非项目已有混用。
