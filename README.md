# First Step - Claude Code 项目初始化技能

自动为新项目生成 CLAUDE.md、Rules/ 目录和 .claudeignore 配置文件。

## 功能

- 分析项目结构、package.json、现有代码
- 生成符合实际情况的 CLAUDE.md
- 创建模块化的 Rules/ 规则目录
- 生成 .claudeignore 排除不需要的文件

## 安装

```bash
claude install-skill first-step.skill
```

## 使用方法

在任何没有 CLAUDE.md 的项目中：

```
first step
```

或者：

```
帮我设置 Claude Code
```

```
生成 CLAUDE.md 和相关配置
```

## 支持的技术栈

- **前端**: Next.js, React, Vue, Svelte, Angular
- **后端**: Express, Fastify, Nest, Go, Rust
- **数据库**: Prisma, Drizzle, Mongoose
- **移动端**: React Native, Expo
- **DevOps**: Docker, CI/CD

## 输出示例

```
my-project/
├── CLAUDE.md              # 项目指南
├── .claudeignore          # 排除文件配置
└── Rules/                 # 模块化规则目录
    ├── frontend.md        # 前端规范
    ├── backend.md         # 后端规范
    ├── database.md        # 数据库规范
    └── testing.md         # 测试规范
```

## License

MIT
