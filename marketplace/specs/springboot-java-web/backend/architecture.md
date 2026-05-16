# 架构分层 Code-Spec

## Purpose

约束 Spring Boot Java Web 项目的层级职责、模型边界、状态枚举、数据权限和审计行为。

## Applies When

以下任务必须阅读本文件：

- 新增 Controller / Service / Mapper / Repository
- 修改跨层调用关系
- 新增 Request / Response / DTO / Entity
- 修改状态流转、数据权限、多租户或审计字段
- 将历史项目初始化后补充项目级 spec

## Implementation Contract

### Layer Signatures

默认层级方向：

```text
Controller -> Service -> Mapper / Repository / DAO -> Database
```

允许的职责：

| Layer | Owns | Must Not Own |
| --- | --- | --- |
| Controller | HTTP 入参、边界校验、统一响应 | 核心业务、事务、SQL |
| Service | 业务规则、状态流转、事务、编排 | HTTP 细节、SQL 拼接 |
| Persistence | SQL / ORM、查询条件、数据库访问 | 业务编排、Controller 模型 |
| Entity / DO / PO | 持久化字段映射 | 接口入参职责 |
| Request / Response / VO | 接口契约 | 数据库持久化职责 |

### Model Contracts

如果项目没有明确约定，按以下含义使用：

| Type | Meaning |
| --- | --- |
| `Request` / `Req` | 接口入参 |
| `Response` / `Resp` | 接口出参 |
| `DTO` | 层间传输 |
| `VO` | 前端展示 |
| `Entity` / `DO` / `PO` | 数据库持久化模型 |
| `BO` | 复杂业务对象 |

新增接口时，不要直接使用 Entity 作为 Request。

是否直接返回 Entity，必须跟随项目现有风格；没有明确风格时，优先返回 Response / VO。

### State Contract

状态、类型、来源、渠道、启停标识必须复用项目已有枚举、常量或数据字典。

状态流转必须明确：

- 当前状态
- 目标状态
- 允许条件
- 拒绝时错误码或异常
- 是否写审计日志
- 是否存在并发覆盖风险

### Data Permission Contract

读写业务数据前必须确认：

- 登录用户上下文
- 角色权限
- 数据权限
- 部门权限
- 用户归属
- 多租户隔离
- 软删除
- 审计字段自动填充

不得绕过项目已有数据权限、租户插件、逻辑删除、审计字段填充机制。

## Validation & Error Matrix

| Condition | Required Behavior |
| --- | --- |
| Controller 直接写业务状态流转 | 移到 Service，并补充业务校验 |
| 新增魔法状态值 | 改为项目已有枚举、常量或字典 |
| 查询遗漏租户/软删除/数据权限 | 补齐项目既有过滤条件 |
| Request 直接复用 Entity 且项目无此风格 | 拆分 Request / Response / Entity |
| 修改层级依赖方向 | 说明原因并确认无反向依赖 |

## Good / Base / Bad Cases

- Good：Controller 接收 `CreateUserRequest`，Service 校验用户名唯一，Mapper 保存 Entity，返回 `UserResponse`。
- Base：CRUD 项目沿用已有 Entity 返回风格，但新增字段仍补充字段注释和权限过滤。
- Bad：Controller 直接调用 Mapper 更新状态，且未校验当前状态和数据权限。

## Wrong vs Correct

### Wrong

```java
@PostMapping("/audit")
public Result<Void> audit(@RequestBody AuditRequest request) {
    orderMapper.updateStatus(request.getId(), request.getStatus());
    return Result.success();
}
```

### Correct

```java
@PostMapping("/audit")
public Result<Void> audit(@Valid @RequestBody AuditRequest request) {
    orderService.audit(request);
    return Result.success();
}
```

Service 中必须校验当前状态、操作人权限和目标状态是否合法。

## Tests Required

涉及架构和状态流转变更时，至少验证：

- 非法状态不能流转
- 无权限数据不能访问或修改
- 软删除 / 租户过滤生效
- Controller 不包含核心业务规则

## Project Refinement Notes

初始化到历史项目后，应补充：

- 实际包结构
- 统一响应类型
- 实际模型命名
- 业务状态枚举位置
- 权限和数据权限实现方式
- 审计字段自动填充机制
