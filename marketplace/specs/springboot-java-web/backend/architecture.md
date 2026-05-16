# 架构与分层规范

## 标准分层

默认采用以下逻辑分层：

```text
controller
  -> service
    -> mapper / repository / dao
      -> database
```

常见辅助包：

```text
config
constant
common
exception
model/entity
model/dto
model/request
model/response
model/vo
converter
util
```

如果当前项目已有不同包结构，以当前项目为准。

## Controller 层

Controller 应负责：

- 接收 HTTP 请求。
- 做入参边界校验。
- 调用 Service 完成业务处理。
- 返回项目统一响应结构。

Controller 不应负责：

- 核心业务规则。
- 复杂状态流转。
- 直接拼 SQL。
- 管理事务。
- 直接访问 Mapper / Repository，除非当前项目已有明确约定。

## Service 层

Service 应负责：

- 业务规则。
- 状态流转。
- 事务边界。
- 多个持久化操作的编排。
- 外部系统调用的业务编排。
- 幂等、重复提交、业务校验。

Service 不应：

- 直接依赖 HTTP 请求对象，除非项目已有约定。
- 随意暴露持久化 Entity 给接口层。
- 静默吞掉业务异常。

## 持久化层

Mapper / Repository / DAO 应负责：

- SQL / ORM 查询。
- 数据库读写。
- 查询条件封装。
- 数据库方言差异隔离。

持久化层不应：

- 编排复杂业务流程。
- 调用 Service。
- 依赖 Controller / Request / Response 类。

## 模型边界

优先使用当前项目已有命名。没有明确约定时，可按以下含义区分：

- `Request` / `Req`：接口入参。
- `Response` / `Resp`：接口出参。
- `DTO`：层间数据传输对象。
- `VO`：前端展示对象。
- `Entity` / `DO` / `PO`：数据库持久化模型。
- `BO`：业务对象，用于复杂业务规则聚合。

新增接口时，不建议直接使用 Entity 作为 Request。

是否可以直接返回 Entity，取决于当前项目既有约定；如果没有明确约定，应优先返回 Response / VO。

## 依赖方向

推荐依赖方向：

```text
controller -> service -> persistence -> database
```

禁止无必要反向依赖。

尤其避免：

- Mapper 调用 Service。
- Repository 依赖 Controller。
- 通用工具类依赖业务 Service。

## 横切能力

修改前先确认项目是否已有：

- 认证
- 授权
- 数据权限
- 租户隔离
- 统一响应
- 全局异常处理
- 审计字段自动填充
- 软删除
- 乐观锁
- 操作日志
- 接口日志

不要在未确认现有机制前新增另一套实现。
