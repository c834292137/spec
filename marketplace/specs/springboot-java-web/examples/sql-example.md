# SQL 示例

## SQL Server 分页

```sql
select
    id,
    username,
    status
from sys_user
where deleted = 0
order by id desc
offset #{offset} rows fetch next #{size} rows only
```

## MySQL 分页

```sql
select
    id,
    username,
    status
from sys_user
where deleted = 0
order by id desc
limit #{offset}, #{size}
```

## 安全动态排序

前端传入排序字段时，必须做白名单映射。

允许字段示例：

- `id`
- `created_time`
- `updated_time`

禁止把前端原始字段直接放入：

```xml
order by ${orderBy}
```

应先转换为后端白名单字段。

## 跨数据库提醒

不要混用 SQL Server 和 MySQL 方言。

如果一个项目要支持多个数据库，应隔离方言 SQL，并在真实目标数据库验证。
