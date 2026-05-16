# Service 层规范

## 职责

Service 方法应表达业务用例，例如：

- `createOrder`
- `approveApplication`
- `disableUser`
- `calculateSettlement`
- `syncCustomerFromExternalSystem`

避免新增只暴露数据库操作的 Service 方法，除非当前项目就是 CRUD 风格。

## 业务校验

业务校验应放在 Service 层，例如：

- 状态是否允许变更
- 是否重复提交
- 资源是否存在
- 用户是否具备业务操作资格
- 金额、数量、时间范围是否符合业务规则
- 外部系统数据是否满足业务前置条件

Controller 负责格式和边界校验，Service 负责业务语义校验。

## 状态流转

涉及状态字段时，必须明确：

- 当前状态
- 目标状态
- 是否允许流转
- 操作人是否有权限
- 是否需要记录操作日志
- 是否会触发后续副作用

不要只根据前端传入状态直接更新数据库。

## 幂等性

以下场景应考虑幂等：

- 支付、退款、订单类操作
- 第三方回调
- MQ 消费
- 定时任务
- 文件导入
- 外部系统同步
- 用户可能重复点击的写操作

优先复用项目已有幂等机制，例如：

- 请求流水号
- 业务唯一键
- 唯一索引
- 状态机判断
- 分布式锁
- 去重表

不要无依据新增复杂幂等框架。

## 外部调用

外部 HTTP / RPC / SDK 调用应尽量封装在 client / adapter 中。

Service 可以编排调用，但不应到处散落底层 HTTP 请求代码。

外部调用必须考虑：

- 超时
- 错误响应
- 重试策略
- 幂等影响
- 日志脱敏
- 降级或失败处理

## 返回值

Service 返回值应符合项目约定。

不要随意返回持久化 Entity 给 Controller，除非项目已有此模式。

## 空值处理

空值处理优先复用项目已有工具或约定。

如果项目使用 Hutool，可以使用：

- `ObjectUtil.isNull`
- `ObjectUtil.isNotNull`
- `StrUtil.isBlank`
- `StrUtil.isNotBlank`
- `CollUtil.isEmpty`
- `CollUtil.isNotEmpty`

但简单场景下，JDK 原生判断更清晰时可以直接使用。

不要为了避免空指针而吞掉业务异常。
