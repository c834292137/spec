# Trellis Spec Templates

这是一个 Trellis spec template marketplace 仓库。

## 当前模板

- `springboot-java-web`：中文 Spring Boot Java Web 初始化规范，适用于 Spring Boot + MyBatis/JPA + SQL Server/MySQL + Lombok/Hutool 项目。

## 使用方式

从本仓库 marketplace 初始化：

```bash
trellis init --registry gh:c834292137/spec/marketplace --template springboot-java-web
```

也可以使用 GitHub URL：

```bash
trellis init --registry https://github.com/c834292137/spec/tree/main/marketplace --template springboot-java-web
```

推荐优先使用 `gh:` 格式。

## 目录结构

```text
marketplace/
├── index.json
└── specs/
    └── springboot-java-web/
        ├── README.md
        ├── index.md
        ├── backend/
        ├── guides/
        └── examples/
```

Trellis 初始化后，模板内容会复制到目标项目的 `.trellis/spec/` 下，不会额外生成 `springboot-java-web` 目录层级。
