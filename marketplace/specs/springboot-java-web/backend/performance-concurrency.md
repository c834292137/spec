# 性能与并发 Code-Spec

## Purpose

约束分页、批量、循环查库、N+1、幂等、锁、缓存一致性、导入导出和慢 SQL。

## Applies When

以下任务必须阅读本文件：

- 新增列表、分页、导入、导出接口
- 修改批量处理逻辑
- 新增缓存、锁、幂等机制
- 修改 MQ、定时任务、回调处理
- 修改复杂查询或高频接口

## Signatures

性能与并发 spec 应明确：

| Item | Required Content |
| --- | --- |
| Data size | 预期数据量和上限 |
| Page contract | 页码、页大小、最大页大小、排序 |
| Batch contract | 每批大小、失败策略、事务边界 |
| Idempotency key | 幂等字段或唯一约束 |
| Lock contract | 锁对象、粒度、超时、失败行为 |
| Cache contract | key、TTL、更新/删除策略 |

## Contracts

### Pagination Contract

列表查询默认分页。

不得一次性查询全表后内存分页。

必须考虑：

- 最大页大小
- 排序字段白名单
- 总数查询成本
- 深分页风险
- 是否需要游标分页或基于 ID 翻页

### Batch Contract

大批量写入、更新、删除、导入必须分批。

必须明确：

- 每批大小
- 事务范围
- 失败重试
- 部分成功策略
- 日志和进度记录

### N+1 Contract

禁止明显循环查库。

循环内查询或写库必须改为：

- 批量查询
- Map 分组匹配
- 批量写入
- SQL join
- 预加载必要数据

### Idempotency Contract

以下场景必须有幂等策略：

- 第三方回调
- MQ 消费
- 定时任务
- 支付、退款、订单类操作
- 文件导入
- 外部系统同步
- 用户可能重复点击的写操作

### Lock Contract

加锁必须说明：

- 解决什么并发问题
- 锁对象
- 锁粒度
- 超时时间
- 失败行为
- 死锁风险
- 吞吐量影响

### Cache Contract

新增或修改缓存必须说明：

- cache key
- 缓存值结构
- TTL
- 何时更新
- 何时删除
- 不一致影响
- 穿透、击穿、雪崩风险

## Validation & Error Matrix

| Condition | Required Behavior |
| --- | --- |
| 列表接口无分页 | 加分页或说明数据量上限 |
| 循环内查库 | 改为批量查询或 join |
| MQ 消费无幂等 | 补幂等键、唯一约束或状态判断 |
| 加锁无超时 | 补超时和失败行为 |
| 缓存写入后无失效策略 | 补更新或删除策略 |
| 导出全表 | 改为分页或流式导出，并限制数据量 |

## Good / Base / Bad Cases

- Good：导出接口按权限过滤后分页查询，流式写出，敏感字段脱敏。
- Base：小字典表可全量加载，但需说明数据量上限和缓存策略。
- Bad：列表接口查询全表，再用 Java Stream 分页。

## Wrong vs Correct

### Wrong

```java
List<User> users = userMapper.selectAll();
return users.stream()
    .skip(offset)
    .limit(size)
    .toList();
```

### Correct

```java
PageRequest request = new PageRequest(pageNo, pageSize);
return userMapper.selectPage(request);
```

分页方式应使用项目已有分页框架或封装。

## Tests Required

涉及性能和并发变更时，应验证：

- 分页参数边界
- 最大页大小限制
- 重复请求幂等
- 并发更新不会覆盖数据
- 缓存更新后不会返回明显旧数据
- 批处理失败路径可追踪
- 导入导出不会越权或全量加载失控

## Project Refinement Notes

初始化到历史项目后，应补充：

- 项目分页封装
- 批处理工具
- 分布式锁实现
- 缓存技术和 key 规范
- MQ 幂等方式
- 定时任务框架
- 导入导出工具和数据量限制
