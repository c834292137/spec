# API 与接口文档 Code-Spec

## Purpose

约束 HTTP API 的签名、请求响应契约、参数校验、错误行为、接口文档同步和兼容性。

## Applies When

以下任务必须阅读本文件：

- 新增或修改 Controller 接口
- 修改 Request / Response 字段
- 修改统一响应或错误码
- 增加文件上传、导入、回调接口
- 修改接口时间格式或分页行为

## Signatures

API spec 中应明确记录：

| Item | Required Content |
| --- | --- |
| Method | `GET` / `POST` / `PUT` / `DELETE` 等 |
| Path | 完整路径 |
| Request | Header / Query / Path / Body 字段 |
| Response | 响应字段、类型、含义 |
| Errors | 错误码、错误信息、触发条件 |
| Compatibility | 是否兼容旧客户端 |

## Contracts

### Controller Contract

Controller 只处理 HTTP 边界：

1. 接收请求。
2. Bean Validation 或边界校验。
3. 调用 Service。
4. 返回项目统一响应。

不得在 Controller 中实现核心业务规则、事务或 SQL。

### Request / Response Contract

Request / Response 字段必须有业务含义说明。

如果项目使用 Swagger、Knife4j 或 OpenAPI，应按项目既有风格同步注解。

本模板不强制引入接口文档依赖。

### Compatibility Contract

未明确要求时，不得随意：

- 删除字段
- 重命名字段
- 修改字段类型
- 修改字段语义
- 修改成功响应结构
- 修改失败响应结构
- 修改错误码含义

新增字段应尽量兼容旧客户端。

### Date / Time Contract

接口时间格式必须与项目已有格式一致。

日期范围查询必须明确：

- 开始边界是否包含
- 结束边界是否包含
- 结束日期是否扩展到当天结束时间
- 使用数据库时间还是应用服务器时间

## Validation & Error Matrix

| Condition | Required Behavior |
| --- | --- |
| 必填参数缺失 | 返回项目统一参数错误 |
| 字段格式错误 | 返回项目统一参数错误，并指出字段 |
| 业务规则不满足 | 抛项目已有业务异常 |
| 资源不存在 | 使用项目约定的 not found 行为 |
| 无权限 | 返回项目统一权限错误 |
| 文件类型或大小非法 | 拒绝请求，不处理文件内容 |
| 服务端异常 | 记录安全日志，返回安全错误信息 |

对外错误信息不得包含堆栈、SQL、Token、密码、文件绝对路径、内网地址或敏感配置。

## Good / Base / Bad Cases

- Good：新增接口时同步 Request 字段注释、Response 字段注释、错误码说明和参数校验。
- Base：项目没有 OpenAPI 工具时，至少保证字段注释和 code-spec 中的 API 契约完整。
- Bad：直接修改 Response 字段名，未说明兼容性影响。

## Wrong vs Correct

### Wrong

```java
@PostMapping("/users")
public Result create(@RequestBody Map<String, Object> body) {
    return Result.success(userService.create(body));
}
```

### Correct

```java
@PostMapping("/users")
public Result<UserResponse> create(@Valid @RequestBody CreateUserRequest request) {
    return Result.success(userService.create(request));
}
```

Request 和 Response 字段应补充字段注释；如果项目使用接口文档注解，应同步维护。

## Tests Required

新增或修改 API 时，应验证：

- 必填参数缺失
- 字段格式错误
- 正常请求成功
- 业务错误返回项目统一格式
- 权限或数据权限错误
- Response 字段兼容性

## Project Refinement Notes

初始化到历史项目后，应补充：

- 统一响应类名称和字段
- 业务异常类和错误码枚举
- 参数校验异常处理方式
- 接口文档工具和注解风格
- 分页请求和分页响应格式
- 时间格式和时区约定
