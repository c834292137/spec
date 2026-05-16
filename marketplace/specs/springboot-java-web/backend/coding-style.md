# Java 编码风格规范

## 基本原则

- 优先跟随当前项目风格。
- 代码应简单、直接、可读。
- 不为一次性场景过度抽象。
- 不重复造基础工具轮子。
- 命名要表达业务含义。
- 方法职责要单一。
- 删除无用代码、无用导入和调试日志。

## 工具复用

新增基础能力前，必须先查找项目已有实现。

常见不能重复造轮子的能力：

- 空值判断
- 字符串处理
- 集合处理
- 日期时间格式化
- 金额格式化
- JSON 序列化/反序列化
- Bean 拷贝
- 枚举转换
- 脱敏
- 加解密
- 文件处理
- 分页封装
- 统一响应
- 异常码

## Lombok

项目已使用 Lombok 时，可以按项目风格使用：

- `@Getter`
- `@Setter`
- `@Data`
- `@Builder`
- `@NoArgsConstructor`
- `@AllArgsConstructor`
- `@RequiredArgsConstructor`
- `@Slf4j`

推荐构造器注入：

```java
@RequiredArgsConstructor
@Service
public class UserService {
    private final UserMapper userMapper;
}
```

谨慎使用：

- JPA Entity 上的 `@Data`
- 双向关联对象上的 `@ToString`
- Entity 上不受控的 `@EqualsAndHashCode`
- 可能破坏框架构造要求的 `@Builder`

## Hutool

项目已使用 Hutool 时，可以复用常见工具：

- `StrUtil`
- `ObjectUtil`
- `CollUtil`
- `DateUtil`
- `LocalDateTimeUtil`
- `BeanUtil`
- `JSONUtil`
- `FileUtil`
- `IdUtil`
- `DesensitizedUtil`

使用原则：

- Hutool 能让代码更清晰时使用。
- JDK / Spring / 项目已有工具更清晰时，不强行使用 Hutool。
- 不要滥用 `BeanUtil.copyProperties` 掩盖字段转换差异。
- 涉及安全、加密、签名时，优先使用项目已有安全工具和规范。

## Stream

Stream 适合简单转换、过滤、分组。

不要写难读的多层嵌套 Stream。

性能敏感或逻辑复杂时，普通循环更清晰。

## 常量与枚举

不要散落魔法值。

优先使用：

- 项目已有常量类。
- 项目已有枚举。
- 数据字典机制。

状态、类型、渠道、来源等字段应优先使用枚举或常量表达。

## 日志

优先使用项目已有日志方式。

常见方式：

```java
@Slf4j
```

禁止保留：

- `System.out.println`
- 临时 debug 日志
- 输出敏感数据的日志

日志应说明业务关键上下文，但不能泄漏敏感信息。

## 注释

遵守 `comments.md`。

新增或修改重要方法、字段、复杂逻辑时，应同步补充注释。
