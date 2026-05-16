# Trellis Spec Templates

这是一个 Trellis spec template marketplace 仓库。

## 当前模板

- `springboot-java-web`：中文 Spring Boot Java Web code-spec 初始化模板，适用于 Spring Boot + MyBatis/JPA + SQL Server/MySQL + Lombok/Hutool 项目。

## 使用方式

推荐使用：

```bash
trellis init --registry gh:c834292137/spec/marketplace --template springboot-java-web
```

也可以尝试 GitHub URL：

```bash
trellis init --registry https://github.com/c834292137/spec/tree/main/marketplace --template springboot-java-web
```

## 模板定位

本模板用于项目首次初始化 `.trellis/spec/`。

它不是原则型开发手册，而是 code-spec 初始化模板，强调：

- 可执行契约
- 方法/API/SQL/配置签名
- Request / Response / DTO / Entity 字段约束
- 校验和错误行为
- Good / Base / Bad Cases
- Wrong vs Correct
- 测试断言点

初始化到历史项目后，应让模型根据项目真实代码继续补充项目级 spec；如果模板与项目事实冲突，以项目为准。

## 目录结构

```text
marketplace/
├── index.json
└── specs/
    └── springboot-java-web/
        ├── README.md
        ├── index.md
        ├── backend/
        │   ├── architecture.md
        │   ├── api.md
        │   ├── persistence-database.md
        │   ├── transaction.md
        │   ├── performance-concurrency.md
        │   ├── coding-style.md
        │   └── comments.md
        └── guides/
            └── checklist.md
```

Trellis 初始化后，模板内容会复制到目标项目的 `.trellis/spec/` 下，不会额外生成 `springboot-java-web` 目录层级。
