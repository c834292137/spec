# 数据库规范

本模板支持 SQL Server 和 MySQL。

必须以当前项目实际数据库为准。

## 通用规则

- 不要在未明确要求时修改表结构。
- 不要随意删除表、字段、索引、约束。
- 数据库变更必须可审查。
- 优先使用项目已有迁移方式。
- SQL 必须兼容当前数据库方言。
- 涉及线上数据时，必须考虑历史数据、默认值、回滚和锁表风险。

常见迁移方式：

- Flyway
- Liquibase
- 手写 SQL 脚本
- DBA 手工执行脚本
- 项目自定义迁移机制

使用项目已有方式，不要新增另一套迁移机制。

## SQL Server 注意事项

编写 SQL Server SQL 时注意：

- 分页语法通常使用 `OFFSET ... ROWS FETCH NEXT ... ROWS ONLY`。
- 自增字段通常使用 `IDENTITY`。
- 当前时间常用 `GETDATE()` 或 `SYSDATETIME()`。
- 字符串拼接可能使用 `+`。
- 注意保留字、方括号、排序和分页要求。
- 不要使用 MySQL 专属语法。

## MySQL 注意事项

编写 MySQL SQL 时注意：

- 分页常用 `LIMIT offset, size` 或 `LIMIT size OFFSET offset`。
- 自增字段使用 `AUTO_INCREMENT`。
- 当前时间常用 `NOW()` 或 `CURRENT_TIMESTAMP`。
- 字符串拼接使用 `CONCAT`。
- 注意字符集、排序规则和时区行为。
- 不要使用 SQL Server 专属语法。

## 跨数据库兼容

如果项目同时需要兼容 SQL Server 和 MySQL：

- 尽量避免数据库方言函数。
- 方言 SQL 应隔离在单独方法、XML 或脚本中。
- 不要假设 `ISNULL`、`IFNULL`、`DATEDIFF`、日期格式化函数可通用。
- 必须在真实目标数据库或等价环境验证 SQL。

## 索引

新增或修改查询时，应检查索引是否匹配。

不要盲目加索引。加索引前考虑：

- 查询条件
- 排序字段
- 组合索引字段顺序
- 字段区分度
- 写入成本
- 数据量
- 是否已有类似索引

## 软删除

如果项目使用软删除：

- 查询必须包含软删除条件。
- 删除操作应使用项目统一软删除机制。
- 不要绕开 MyBatis-Plus 逻辑删除、JPA Filter 或项目自定义软删除规则。

## 审计字段

尊重项目已有审计字段，例如：

- `createdBy`
- `createdTime`
- `updatedBy`
- `updatedTime`
- `deleted`
- `version`
- `tenantId`

如果项目有自动填充机制，不要手动重复赋值，除非业务明确要求。

## SQL 安全

- 值参数必须参数化。
- 排序字段、列名、表名等无法参数化的内容必须白名单。
- 不要把前端传入内容直接拼到 SQL 中。
- 不要把完整 SQL 异常直接返回给客户端。
