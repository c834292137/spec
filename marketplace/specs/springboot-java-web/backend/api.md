# API 与 Controller 规范

## 修改 API 前必须确认

- URL 路径
- HTTP 方法
- Header / Query / Path / Body 参数
- 响应结构
- 状态码或业务码
- 错误响应格式
- 是否需要兼容已有客户端

未明确要求时，不要修改既有接口契约。

## Controller 方法规范

Controller 方法应保持简短，主要完成：

1. 接收请求。
2. 参数校验。
3. 调用 Service。
4. 返回统一响应。

示例：

```java
@PostMapping("/users")
public Result<UserResponse> create(@Valid @RequestBody CreateUserRequest request) {
    return Result.success(userService.create(request));
}
```

`Result`、`R`、`ApiResponse` 等响应包装必须使用当前项目已有类型，不要新造。

## 入参校验

外部输入必须在边界处校验，包括：

- 请求体
- 查询参数
- 路径参数
- 文件上传
- 第三方回调
- MQ 消息
- 导入文件内容
- 定时任务外部配置参数

优先使用 Bean Validation：

- `@NotNull`
- `@NotBlank`
- `@NotEmpty`
- `@Size`
- `@Min`
- `@Max`
- `@Pattern`
- `@Valid`

Spring Boot 2.x 常用 `javax.validation.*`。

Spring Boot 3.x 使用 `jakarta.validation.*`。

必须跟随当前项目已有 import。

## 分页规范

分页必须复用项目已有方式，例如：

- MyBatis-Plus `Page<T>`
- PageHelper
- Spring Data `Pageable`
- 自定义 `PageRequest` / `PageResult`

不要因为新增接口就引入另一套分页结构。

## 日期时间格式

优先复用项目统一日期时间格式化配置。

如无特殊要求，优先使用：

- `LocalDate`
- `LocalDateTime`
- `Instant`

不要无故新增 `Date`。

如果项目已有 Hutool 日期工具规范，可复用 `DateUtil` / `LocalDateTimeUtil`。

## API 错误信息

对外错误信息应：

- 清晰
- 稳定
- 安全
- 不泄漏堆栈、SQL、Token、文件路径、内部实现细节

## 日志规范

接口日志不得输出敏感数据，例如：

- 密码
- Token
- Cookie
- Authorization Header
- 身份证号
- 手机号
- 银行卡
- 个人隐私数据
- 包含敏感字段的完整请求体或响应体
