# 后端规范索引

根据任务类型阅读相关文件：

- `architecture.md`：架构分层、包结构、模型边界
- `api.md`：Controller、HTTP API、请求响应规范
- `service.md`：业务逻辑、状态流转、外部调用
- `persistence.md`：MyBatis、MyBatis-Plus、JPA、混用边界
- `database.md`：SQL Server、MySQL、SQL、索引、迁移
- `transaction.md`：事务边界、回滚、锁、混合 ORM 一致性
- `validation.md`：参数校验、业务校验、文件校验
- `exception.md`：异常类型、错误码、全局异常处理
- `security.md`：输入安全、SQL 注入、权限、敏感数据
- `testing.md`：单元测试、集成测试、回归测试
- `comments.md`：方法注释、字段注释、行注释规范
- `coding-style.md`：Java 风格、Lombok、Hutool、日志、常量

## 每次任务开始前必须确认

1. 影响哪个层级：Controller / Service / Persistence / Database / Config / Test。
2. 当前项目是否已有类似实现。
3. 是否影响 API 入参、出参或错误格式。
4. 是否影响数据库结构或 SQL 行为。
5. 是否影响事务边界或并发一致性。
6. 是否涉及权限、用户输入、文件、外部请求或敏感数据。
7. 是否需要补充测试和注释。

## 每次落地代码前必须优先检索

- 统一响应包装
- 统一异常类
- 错误码枚举
- 基础工具类
- 常量类
- 枚举类
- 转换器
- 分页封装
- 审计字段处理
- 权限注解
- 租户/数据权限机制

没有确认现有实现前，不要新增重复能力。
