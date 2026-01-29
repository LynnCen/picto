# Picto

> Modern icon management CLI tool

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Node Version](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen.svg)](package.json)
[![pnpm](https://img.shields.io/badge/maintained%20with-pnpm-cc00ff.svg)](https://pnpm.io/)

**Picto** - Picture Perfect Icons

A modern, type-safe CLI tool for managing icons from design tools (Figma, Iconfont) and generating components for various frameworks (React, Vue, Svelte).

## ✨ Features

- 🎨 **Multi-Source Support**: Pull icons from Figma, Iconfont, or local SVG files
- ⚡ **Multi-Framework**: Generate React, Vue, Svelte, Web Components
- 🔒 **Type-Safe**: End-to-end TypeScript support
- 🚀 **Fast**: Built with modern tools (tsup, Turborepo)
- 🔌 **Extensible**: Plugin system for custom sources and generators
- 📦 **Zero-Config**: Works out of the box with sensible defaults
- 🎯 **Developer Friendly**: Watch mode, caching, incremental updates

## 🚧 Development Status

**Current Version**: v0.5.0-beta  
**Status**: 🚀 Active Development & Production Ready

### 已完成功能 ✅

- ✅ **Phase 0**: 完整基础设施（Monorepo, TypeScript, 构建工具, 测试框架）
- ✅ **Phase 1**: MVP 核心功能
  - CLI 框架（完整命令支持）
  - 配置系统（Zod 验证）
  - 核心引擎和插件系统
  - Figma 集成（完整支持）
  - React/Vue 组件生成
  - 智能缓存机制
  - Watch 模式

### 进行中 🚧

- 🚧 **Documentation**: 完善文档系统
- 🚧 **Plugin System**: 插件生态建设
- 🚧 **Testing**: 测试覆盖率提升

### 下一步计划 ⏳

- ⏳ Iconfont 集成优化
- ⏳ 本地 SVG 扫描增强
- ⏳ VS Code 扩展
- ⏳ Web 管理界面

## 📦 Packages

This monorepo contains the following packages:

- `@picto/core` - Core library with engine and plugin system
- `@picto/cli` - Command-line interface
- `@picto/types` - Shared TypeScript types

## 🛠️ Development

### Prerequisites

- Node.js >= 18.0.0
- pnpm >= 8.0.0

### Setup

```bash
# Install dependencies
pnpm install

# Build all packages
pnpm build

# Run tests
pnpm test

# Lint code
pnpm lint

# Format code
pnpm format
```

### Monorepo Commands

```bash
# Build all packages
pnpm build

# Watch mode for development
pnpm dev

# Run tests with coverage
pnpm test:coverage

# Lint all packages
pnpm lint

# Clean all build artifacts
pnpm clean
```

### Working with Individual Packages

```bash
# Build specific package
pnpm --filter @picto/core build

# Test specific package
pnpm --filter @picto/cli test

# Dev mode for specific package
pnpm --filter @picto/core dev
```

## 📖 Documentation

### 🚀 快速开始

- **[5 分钟快速开始](./docs/01-快速上手/快速开始.md)** - 立即体验 Picto
- **[安装指南](./docs/01-快速上手/安装指南.md)** - 安装 Picto CLI
- **[完整文档中心](./docs/README.md)** - 浏览所有文档 📚

### 🎓 系统学习

想从零开始学习构建 Picto？

→ **[教学指南](./docs/08-教学指南/README.md)** - 从业务痛点到完整实现的系统化教学（45 周课程）

### 👨‍💻 开发者

- [架构设计](./docs/04-架构设计/系统架构.md) - 系统架构和技术设计
- [贡献指南](./CONTRIBUTING.md) - 如何为 Picto 贡献代码
- [API 参考](./docs/05-API参考/README.md) - 完整 API 文档
- [插件开发](./docs/07-插件开发/README.md) - 扩展 Picto 功能

## 🗺️ Roadmap

### Phase 0: Infrastructure Setup (Week 1) ✅

- [x] Monorepo configuration
- [x] TypeScript setup
- [x] Build tools (tsup, Turborepo)
- [x] Code quality tools (ESLint, Prettier)
- [x] Testing framework (Vitest)
- [x] Development environment

### Phase 1: MVP Development (Weeks 2-9) 🚧

- [ ] CLI framework (CAC)
- [ ] Configuration system (Zod)
- [ ] Core engine and plugin system
- [ ] Figma integration
- [ ] React/Vue generators
- [ ] Basic documentation

### Phase 2: Feature Enhancement (Weeks 10-21) ⏳

- [ ] Iconfont integration
- [ ] Local SVG scanning
- [ ] SVG optimization (SVGO)
- [ ] Caching system
- [ ] Watch mode
- [ ] Web Components generator

### Phase 3: Ecosystem Building (Weeks 22-45) ⏳

- [ ] Plugin system
- [ ] Community tools
- [ ] VS Code extension
- [ ] Advanced features

## 🤝 Contributing

We welcome contributions! Please read our [Contributing Guide](./CONTRIBUTING.md) to get started.

### Development Workflow

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

MIT © Picto Team

## 🙏 Acknowledgments

- Inspired by [gdicon-cli](https://github.com/guowenjian90/gdicon-cli)
- Built with [tsup](https://github.com/egoist/tsup), [Turborepo](https://turbo.build/), and [Vitest](https://vitest.dev/)

---

**Status**: 🚧 Active Development | **Version**: 0.0.1-alpha
