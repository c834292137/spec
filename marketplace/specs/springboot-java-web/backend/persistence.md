# 持久化规范

本模板支持 MyBatis、MyBatis-Plus、JPA / Hibernate 以及混合使用。

只应用当前项目实际使用的技术。

## 通用原则

持久化层应：

- 封装数据库访问。
- 保持查询逻辑可读、可审查。
- 避免 SQL 注入。
- 避免 N+1 查询。
- 避免一次性加载过多数据到内存。
- 将数据库方言差异控制在持久化层。

持久化层不应：

- 编排复杂业务流程。
- 直接依赖 Controller Request / Response。
- 静默处理数据库异常。

## MyBatis / MyBatis-Plus 使用边界

适合使用 MyBatis 的场景：

- SQL 需要明确控制。
- 查询复杂或性能敏感。
- 报表、列表、聚合查询。
- 批量操作。
- 数据库方言 SQL。

规范：

- Mapper 接口职责要聚焦。
- XML SQL 应保持可读。
- 多参数方法使用 `@Param`。
- 复杂查询优先使用查询参数对象。
- 动态 SQL 不要写成难以维护的大块逻辑。
- 涉及软删除、租户、数据权限时必须带上既有条件。

禁止直接拼接用户输入：

```xml
${userInput}
```

值参数应使用：

```xml
#{value}
```

`${}` 只能用于严格白名单后的字段名、排序方向等场景。

## MyBatis-Plus

如果项目使用 MyBatis-Plus：

- 复用已有 `BaseMapper`、`ServiceImpl`、Wrapper 风格。
- 简单 CRUD 可用 MyBatis-Plus。
- 复杂 SQL 不要强行塞进 Wrapper，XML 更清晰时应使用 XML。
- 使用 `updateWrapper`、`remove` 时必须确认条件不会误更新或误删。
- 尊重逻辑删除、租户、自动填充、乐观锁等插件。

## JPA / Hibernate 使用边界

适合使用 JPA 的场景：

- 标准实体 CRUD。
- 聚合根生命周期清晰。
- 对象关系映射简单。
- 当前项目已有 Repository 规范。

规范：

- Entity 映射要明确。
- 谨慎处理懒加载。
- 避免在事务外访问懒加载字段。
- 避免将复杂报表查询隐藏在很长的派生方法名中。
- 需要解决 N+1 时，可使用 fetch join、EntityGraph 或项目已有方案。
- 不要随意修改 cascade、orphanRemoval、fetch type。

不建议：

- 直接把复杂 JPA Entity 暴露给前端。
- 在双向关系 Entity 上直接使用 Lombok `@Data`。
- 在没有序列化控制的情况下返回带关联关系的 Entity。

## MyBatis 与 JPA 混用

允许混用，但必须明确边界。

推荐边界：

- JPA：标准实体 CRUD、实体生命周期、简单领域持久化。
- MyBatis：复杂查询、批量操作、报表、性能敏感 SQL、数据库方言 SQL。

原则：

- 不要在同一个业务流程里，让 MyBatis 和 JPA 同时写同一张表，除非有明确理由。
- 如果 MyBatis 更新了 JPA 已加载的 Entity，必须考虑 JPA 一级缓存导致的旧数据问题。
- 必要时 flush / clear / reload，但要符合项目既有风格。
- 混用时必须确认数据源和事务管理器一致。

## 批量操作

批量插入、更新、删除前必须确认：

- 数据量大小
- 数据库参数限制
- 是否需要分批
- 是否已有批处理工具
- 是否需要事务
- 是否可能锁表或造成长事务

避免大数据量循环单条操作。

## 查询性能

新增或修改查询时，应考虑：

- where 条件
- join 数量和基数
- 排序字段
- 分页方式
- 查询字段是否过多
- 是否包含大字段
- 是否命中索引
- 是否存在 N+1
- 是否兼容 SQL Server / MySQL
