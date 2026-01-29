# 基础概念

## 什么是 Picto

Picto 是一个命令行工具，用于从设计工具（Figma、Iconfont）拉取图标资源，转换并生成各种框架的组件代码（React、Vue 等）。

核心功能：自动化"设计稿 → 可用代码"的转换过程。

## 解决的核心问题

### 问题场景

设计师在 Figma 维护图标库，包含数百个图标。开发者需要在代码中使用这些图标。

传统流程：
1. 设计师在 Figma 完成设计
2. 开发者手动导出 SVG 文件
3. 清理和优化 SVG 代码
4. 转换为 React/Vue 组件
5. 编写类型定义

每个步骤都是手动操作，当图标更新时需要重复整个流程。对于大型项目（500+ 图标），这个过程极其低效。

### Picto 的解决方案

自动化整个流程：

```bash
picto pull
```

一条命令完成所有转换。设计师在 Figma 更新图标后，开发者执行这条命令即可获得最新的组件代码。

## 核心设计思想

### 1. 声明式配置

使用配置文件描述"需要什么"，而不是"如何获取"：

```typescript
// picto.config.ts
export default {
  sources: [
    {
      type: 'figma',
      url: 'https://www.figma.com/file/xxx/IconLibrary',
      token: process.env.FIGMA_TOKEN
    }
  ],
  outputs: [
    {
      type: 'react',
      dir: './src/icons'
    }
  ]
}
```

工具根据配置自动完成所有操作。

### 2. 插件化架构

系统分为三类插件：

**数据源插件**（Source Plugin）
- 负责从不同来源获取图标数据
- 例如：Figma Plugin、Iconfont Plugin、Local Plugin

**处理器插件**（Processor Plugin）
- 对原始数据进行处理和优化
- 例如：SVG 优化、去重、颜色分析

**生成器插件**（Generator Plugin）
- 将处理后的数据转换为目标代码
- 例如：React Generator、Vue Generator

插件之间通过标准化的数据结构通信，可以任意组合。

### 3. 数据流管道

数据在插件之间流动：

```
Source Plugin → [Icon Data] → Processor Plugins → [Processed Data] → Generator Plugins → [Code Files]
```

每个插件只负责一个职责，通过组合实现复杂功能。

## 架构概览

### 核心模块

```
@picto/cli          CLI 命令行接口
@picto/core         核心引擎和插件管理
@picto/types        TypeScript 类型定义
```

### 关键组件

**Engine** - 核心引擎
- 加载配置
- 协调插件执行
- 管理数据流

**Plugin Manager** - 插件管理器
- 注册和加载插件
- 维护插件生命周期

**Cache Manager** - 缓存管理器
- 管理本地缓存
- 实现增量更新

**Config Loader** - 配置加载器
- 加载和验证配置文件
- 提供配置默认值

### 数据模型

核心数据结构是 `IconData`：

```typescript
interface IconData {
  id: string              // 唯一标识
  name: string            // 图标名称
  category?: string       // 分类
  content: string         // SVG 内容
  metadata: {
    width: number
    height: number
    source: string
    lastModified: Date
  }
}
```

所有插件都基于这个统一的数据结构工作。

## 工作流程

### 完整流程

1. **初始化**
   - 加载配置文件
   - 初始化插件系统
   - 检查缓存

2. **数据获取**
   - Source Plugin 从设计工具拉取数据
   - 解析并转换为 IconData 格式

3. **数据处理**
   - Processor Plugins 依次处理数据
   - 优化、去重、增强

4. **代码生成**
   - Generator Plugins 生成目标代码
   - 写入文件系统

5. **缓存更新**
   - 更新本地缓存
   - 记录版本信息

### 增量更新

通过缓存实现增量更新：

```
首次运行：获取所有图标 → 生成所有文件 → 缓存
后续运行：检查缓存 → 只处理变化的图标 → 更新变化的文件
```

大幅提升性能，尤其对大型图标库。

## 与其他方案的对比

### 图标字体

优势：浏览器兼容性好
劣势：
- 单色限制
- 不支持 CSS 样式（如渐变）
- 加载全量字体文件
- 可访问性问题

### SVG Sprite

优势：支持多色、样式灵活
劣势：
- 手动维护 sprite
- 不支持按需加载
- 更新成本高

### Picto

优势：
- 自动化流程
- 支持多框架
- 类型安全
- 按需加载
- 增量更新

劣势：
- 需要构建步骤
- 依赖 Node.js 环境

## 适用场景

Picto 特别适合：

1. **大型项目**：图标数量多（100+），频繁更新
2. **团队协作**：设计师和开发者分离，需要自动同步
3. **多项目复用**：多个项目共享同一图标库
4. **类型安全**：TypeScript 项目，需要完整类型支持

不适合：

1. **简单项目**：只有几个图标，手动管理更快
2. **静态站点**：无构建流程，SVG sprite 更合适
3. **古老浏览器**：需要支持 IE8，图标字体更好

## 核心概念总结

**工具定位**：图标自动化管理工具

**核心价值**：自动化"设计 → 代码"流程

**设计思想**：
- 声明式配置
- 插件化架构
- 数据流管道

**关键能力**：
- 多数据源支持
- 多框架输出
- 增量更新
- 类型安全

理解这些概念后，可以继续学习具体的工作原理和实现细节。
