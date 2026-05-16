# 事务 Code-Spec

## Purpose

约束事务边界、回滚规则、外部调用、MyBatis/JPA 混用一致性、定时任务和 MQ 事务行为。

## Applies When

以下任务必须阅读本文件：

- 新增或修改多表写操作
- 修改状态流转
- 新增外部调用、MQ、定时任务
- 修改批处理、导入导出
- MyBatis 与 JPA 在同一流程中混用

## Signatures

事务 spec 应明确：

| Item | Required Content |
| --- | --- |
| Transaction boundary | 哪个 Service 方法开启事务 |
| Rollback rule | 默认回滚还是 `rollbackFor` |
| Write set | 涉及哪些表和操作 |
| External side effects | HTTP / MQ / 文件 / RPC |
| Idempotency key | 幂等依据 |

## Contracts

### Boundary Contract

事务通常放在 Service 层。

Controller 不负责事务。

Mapper / Repository 不负责业务事务编排。

### Rollback Contract

Spring 默认对运行时异常回滚。

是否使用以下写法，必须跟随项目既有风格：

```java
@Transactional(rollbackFor = Exception.class)
```

不要为了统一而随意改变项目事务习惯。

### Self Invocation Contract

不要依赖同一个类内部方法调用触发 `@Transactional`。

Spring 代理模式下，自调用可能导致事务不生效。

### External Side Effect Contract

尽量避免在长事务中执行：

- HTTP 请求
- RPC 调用
- 文件上传下载
- MQ 发送
- 大批量导入导出

确需放在事务中时，必须说明原因和失败补偿策略。

### Scheduled Job / MQ Contract

定时任务和 MQ 消费必须考虑：

- 重复执行
- 幂等处理
- 失败重试
- 部分成功
- 日志可追踪
- 分批提交

不要让长时间任务持有一个大事务。

## Validation & Error Matrix

| Condition | Required Behavior |
| --- | --- |
| Controller 上开启事务 | 移到 Service 层 |
| 同类自调用依赖事务 | 改为外部代理调用或重构事务边界 |
| 事务中包含长 HTTP 调用 | 移出事务或说明补偿策略 |
| MQ 消费无幂等 | 补充幂等键或状态判断 |
| 批处理一个大事务 | 分批提交并记录失败点 |
| MyBatis 更新 JPA 已加载数据 | flush / clear / reload 或调整边界 |

## Good / Base / Bad Cases

- Good：Service 方法在事务内完成多表写入，事务提交后发送 MQ，MQ 消费端用业务唯一键幂等。
- Base：简单单表更新沿用项目已有事务习惯，不额外添加事务。
- Bad：导入十万行数据时一个事务循环单条 insert，并在事务内调用外部接口。

## Wrong vs Correct

### Wrong

```java
@Transactional
public void importRows(List<Row> rows) {
    for (Row row : rows) {
        remoteClient.check(row);
        mapper.insert(row);
    }
}
```

### Correct

```java
public void importRows(List<Row> rows) {
    for (List<Row> batch : partition(rows)) {
        importBatch(batch);
    }
}

@Transactional
public void importBatch(List<Row> batch) {
    mapper.batchInsert(batch);
}
```

外部校验和批量入库边界应按项目实际一致性要求设计。

## Tests Required

涉及事务变更时，应验证：

- 成功路径数据全部提交
- 异常路径按预期回滚
- 外部副作用不会重复执行
- MQ / 定时任务重复执行不产生重复数据
- 批处理失败时能定位失败批次

## Project Refinement Notes

初始化到历史项目后，应补充：

- 项目事务注解习惯
- 是否统一使用 `rollbackFor`
- 事务管理器配置
- MQ 发送和消费约定
- 定时任务框架
- 批处理提交策略
