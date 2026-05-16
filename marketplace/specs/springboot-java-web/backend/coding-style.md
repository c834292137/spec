# 编码风格与工具复用 Code-Spec

## Purpose

约束 Java 编码风格、工具复用、依赖克制、Lombok、Hutool、日志、金额精度、常量枚举和安全底线。

## Applies When

以下任务必须阅读本文件：

- 新增工具方法或公共组件
- 新增依赖
- 新增日志
- 修改金额、时间、枚举、常量处理
- 使用 Lombok 或 Hutool
- 写入配置、密钥、文件、外部请求相关代码

## Contracts

### Reuse Contract

新增基础能力前，必须先查找项目已有实现。

不能重复造轮子的能力包括：

- 空值判断
- 字符串处理
- 集合处理
- 日期时间格式化
- 金额格式化
- JSON 序列化/反序列化
- Bean 拷贝
- 枚举转换
- 脱敏
- 加解密
- 文件处理
- 分页封装
- 统一响应
- 异常码

### Hutool Contract

项目已使用 Hutool 时，可以复用：

- `StrUtil`
- `ObjectUtil`
- `CollUtil`
- `DateUtil`
- `LocalDateTimeUtil`
- `BeanUtil`
- `JSONUtil`
- `FileUtil`
- `IdUtil`
- `DesensitizedUtil`

但不要为了使用 Hutool 而使用 Hutool。

JDK、Spring 或项目已有工具更清晰时，优先使用更清晰的方案。

### Lombok Contract

项目已使用 Lombok 时，按项目风格使用。

常见可用注解：

- `@Getter`
- `@Setter`
- `@Data`
- `@Builder`
- `@NoArgsConstructor`
- `@AllArgsConstructor`
- `@RequiredArgsConstructor`
- `@Slf4j`

谨慎使用：

- JPA Entity 上的 `@Data`
- 双向关联对象上的 `@ToString`
- Entity 上不受控的 `@EqualsAndHashCode`
- 可能破坏框架构造要求的 `@Builder`

### Money / Time Contract

金额必须使用 `BigDecimal`，禁止用 `double` / `float` 表达金额。

`BigDecimal` 数值比较使用 `compareTo`，不要用 `equals` 判断数值相等。

时间类型、格式和时区必须跟随项目已有约定。

### Logging Contract

日志必须有可排查上下文，例如业务 ID、用户 ID、订单号、请求流水号。

日志级别：

| Level | Usage |
| --- | --- |
| debug | 开发和临时排查，不应输出大量生产日志 |
| info | 关键业务流程节点 |
| warn | 可恢复异常或异常状态 |
| error | 需要关注的失败 |

不得记录敏感数据。

如果项目已有 traceId / MDC / 链路追踪，必须沿用。

禁止保留 `System.out.println` 和临时 debug 日志。

### Security Baseline Contract

禁止硬编码：

- 密码
- Token
- API Key
- 数据库账号密码
- 私钥
- 签名密钥
- 云服务凭证
- 生产环境地址

用户输入不得直接用于 SQL、Shell 命令、文件路径、服务端请求 URL 或日志敏感字段。

## Validation & Error Matrix

| Condition | Required Behavior |
| --- | --- |
| 新增工具方法但项目已有等价工具 | 删除新增工具，复用已有实现 |
| 小功能新增大依赖 | 改用已有能力或说明必要性 |
| 金额使用 double / float | 改为 BigDecimal |
| 日志包含 Token / 密码 / 身份证等 | 脱敏或删除日志 |
| Entity 使用 Lombok 导致循环 toString | 调整 Lombok 注解 |
| BeanUtil 复制掩盖字段语义差异 | 改为显式转换或项目 converter |

## Good / Base / Bad Cases

- Good：先检索项目已有 `DateUtils`，发现已有格式化方法后直接复用。
- Base：项目没有日期工具且已使用 Hutool，可使用 `DateUtil`，但不新增重复工具类。
- Bad：为一个空字符串判断新增 `StringHelper`，项目已有 `StrUtil` 和 `StringUtils`。

## Wrong vs Correct

### Wrong

```java
if (amount.doubleValue() == 0.1D) {
    ...
}
```

### Correct

```java
if (amount.compareTo(new BigDecimal("0.10")) == 0) {
    ...
}
```

## Tests Required

涉及工具、金额、时间、日志或安全处理时，应验证：

- 金额精度和舍入规则
- 时间格式和边界
- 工具方法空值、空集合、异常输入
- 日志不泄漏敏感字段
- 新增依赖不会破坏构建

## Project Refinement Notes

初始化到历史项目后，应补充：

- 公共工具类清单
- Lombok 使用习惯
- Hutool 使用边界
- 日志格式、traceId、MDC 约定
- 金额和时间处理规范
- 常量、枚举、数据字典位置
- 敏感信息脱敏工具
