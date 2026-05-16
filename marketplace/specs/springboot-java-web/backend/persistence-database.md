# 持久化与数据库 Code-Spec

## Purpose

约束 MyBatis、MyBatis-Plus、JPA / Hibernate、SQL Server、MySQL、SQL 安全、数据库变更和查询性能。

## Applies When

以下任务必须阅读本文件：

- 新增或修改 Mapper / Repository / DAO
- 修改 SQL、JPQL、Native Query 或 Wrapper
- 修改 Entity / 表结构 / 索引
- 混用 MyBatis 和 JPA
- 修改软删除、租户、审计字段相关逻辑

## Signatures

持久化 spec 应明确：

| Item | Required Content |
| --- | --- |
| Mapper / Repository method | 方法名、参数、返回值 |
| SQL / Query | 查询字段、where、join、order、limit |
| Entity / Table | 表名、字段、类型、约束 |
| Database dialect | SQL Server / MySQL / 其他 |
| Data filters | 软删除、租户、数据权限 |

## Contracts

### MyBatis Contract

- 值参数使用 `#{}`。
- `${}` 只能用于严格白名单后的字段名、排序方向等场景。
- 多参数方法使用 `@Param`。
- 复杂查询优先使用查询参数对象。
- 涉及软删除、租户、数据权限时必须带上既有条件。

### MyBatis-Plus Contract

- 复用已有 `BaseMapper`、`ServiceImpl`、Wrapper 风格。
- 复杂 SQL 不强行塞进 Wrapper，XML 更清晰时使用 XML。
- `updateWrapper`、`remove` 必须确认条件不会误更新或误删。
- 尊重逻辑删除、租户、自动填充、乐观锁等插件。

### JPA Contract

- Entity 映射必须明确。
- 不随意修改 cascade、orphanRemoval、fetch type。
- 避免在事务外访问懒加载字段。
- 复杂列表和报表查询不要隐藏在过长派生方法名中。
- N+1 风险用 fetch join、EntityGraph、DTO 投影或批量查询解决。

### Mixed ORM Contract

MyBatis 和 JPA 可以共存，但必须明确边界：

- JPA：标准实体 CRUD、实体生命周期、简单领域持久化。
- MyBatis：复杂查询、批量操作、报表、性能敏感 SQL、数据库方言 SQL。

不要在同一业务流程里让 MyBatis 和 JPA 同时写同一张表，除非有明确理由。

如果 MyBatis 更新了 JPA 已加载的 Entity，必须考虑 JPA 一级缓存旧数据问题。

### Database Change Contract

数据库变更必须说明：

- 表名和字段
- 字段类型和默认值
- 是否允许为空
- 历史数据处理
- 索引影响
- 锁表风险
- 回滚策略
- 迁移执行方式

禁止直接编写危险 SQL：`drop`、`truncate`、无条件 `delete`、无条件 `update`。

## Validation & Error Matrix

| Condition | Required Behavior |
| --- | --- |
| SQL 使用原始用户输入拼接 | 改为参数绑定或白名单 |
| 查询遗漏软删除/租户/数据权限 | 补齐项目既有过滤条件 |
| JPA 懒加载在事务外访问 | 调整查询或事务边界 |
| 大表新增非空字段无默认值 | 设计分阶段迁移或默认值策略 |
| 批量更新无条件 | 阻止，必须补 where 和影响范围说明 |
| SQL Server/MySQL 方言混用 | 按目标数据库改写并验证 |

## Good / Base / Bad Cases

- Good：复杂列表查询使用 MyBatis XML，字段明确、参数绑定、包含租户和软删除条件。
- Base：简单 CRUD 使用 JPA Repository，但接口返回 DTO / VO，不直接暴露复杂 Entity。
- Bad：使用 `${orderBy}` 直接拼接前端排序字段。

## Wrong vs Correct

### Wrong

```xml
order by ${orderBy}
```

### Correct

```java
String orderBy = SortWhitelist.toColumn(request.getSortField());
```

```xml
order by ${orderBy}
```

`${}` 只能接收后端白名单转换后的安全字段。

## Tests Required

修改持久化或数据库行为时，应验证：

- SQL 参数绑定安全
- 软删除、租户、数据权限过滤
- 分页和排序结果
- MyBatis / JPA 混用一致性
- 数据库方言 SQL 在目标数据库可执行
- 数据库迁移脚本可审查、可回滚

## Project Refinement Notes

初始化到历史项目后，应补充：

- 实际 ORM 技术和使用边界
- Mapper XML 位置和命名
- JPA Repository 风格
- 数据库类型和方言
- 软删除、租户、审计字段规则
- 迁移工具和脚本目录
- 常用索引和命名规范
