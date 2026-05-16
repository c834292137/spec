# 校验规范

## 边界校验

所有外部输入必须校验。

包括：

- HTTP 请求
- 文件上传
- 第三方回调
- MQ 消息
- Excel / CSV 导入
- 定时任务配置
- 外部系统返回值

## Bean Validation

优先使用 Bean Validation 表达格式和必填规则。

Spring Boot 2.x：

```java
import javax.validation.Valid;
import javax.validation.constraints.NotBlank;
```

Spring Boot 3.x：

```java
import jakarta.validation.Valid;
import jakarta.validation.constraints.NotBlank;
```

必须跟随当前项目已有包。

## 业务校验

业务校验应放在 Service 层。

例如：

- 资源不存在
- 状态不允许变更
- 重复提交
- 余额不足
- 时间窗口过期
- 业务权限不足
- 数据归属不匹配

## 校验错误响应

校验失败应使用项目统一异常和响应格式。

不要让框架原始异常直接暴露给客户端，除非项目已有此约定。

## 文件校验

处理文件上传或导入时，应校验：

- 文件大小
- 扩展名
- Content-Type
- 文件实际内容
- 文件名安全性
- 存储路径
- 重名策略

不要信任用户上传的原始文件名。

## 工具复用

空值、字符串、集合、日期格式校验优先复用项目已有工具。

如项目使用 Hutool，可考虑：

- `StrUtil`
- `ObjectUtil`
- `CollUtil`
- `Validator`
- `DateUtil`

但复杂业务校验不要隐藏在不清晰的工具调用里。
