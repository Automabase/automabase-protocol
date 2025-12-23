# AutoMabase Protocol

AutoMabase OpenAPI 协议定义项目。

## 项目结构

```
automabase-protocol/
├── openapi.yaml          # OpenAPI 规范主文件
├── README.md            # 项目说明文档
├── package.json         # 项目依赖和脚本
└── .gitignore          # Git 忽略文件
```

## 快速开始

### 安装依赖

```bash
bun install
```

### 查看 API 文档

可以使用以下工具查看和验证 OpenAPI 规范：

1. **Swagger Editor**: https://editor.swagger.io/
   - 在线打开 `openapi.yaml` 文件即可查看和编辑

2. **Redoc**: https://github.com/Redocly/redoc
   ```bash
   bunx @redocly/cli preview-docs openapi.yaml
   ```

3. **Swagger UI**: 
   ```bash
   bunx swagger-ui-watcher openapi.yaml
   ```

### 验证规范

```bash
bun run validate
```

### 生成文档

```bash
bun run docs
```

## 开发规范

- 使用 OpenAPI 3.1.0 规范
- 所有 API 路径使用 RESTful 风格
- 使用 YAML 格式编写规范文件
- 遵循语义化版本控制

## 贡献指南

1. Fork 本项目
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

## 许可证

MIT License

