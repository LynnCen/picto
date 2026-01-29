# 项目搭建

## 包管理的本质问题

在开始搭建之前，先理解一个根本问题：**为什么需要包管理器？**

### 依赖地狱

假设你的项目依赖库 A 和库 B。A 依赖库 C 的 1.0 版本，B 依赖库 C 的 2.0 版本。

```
你的项目
├── A → C@1.0
└── B → C@2.0
```

问题来了：安装哪个版本的 C？

- 只装 C@1.0：B 可能出错
- 只装 C@2.0：A 可能出错
- 两个都装：怎么装？放在哪？

这就是**依赖地狱**（Dependency Hell）。

### npm 的解决方案

npm 采用**嵌套结构**：

```
node_modules/
├── A/
│   └── node_modules/
│       └── C@1.0/
└── B/
    └── node_modules/
        └── C@2.0/
```

A 用自己目录下的 C@1.0，B 用自己目录下的 C@2.0。互不干扰。

代价是**磁盘空间浪费**。如果 A、B、C、D、E 都依赖 lodash，就有 5 份 lodash。

npm v3 之后做了**扁平化**优化，尽量把依赖提升到顶层，减少重复。但这引入了新问题：**幽灵依赖**（Phantom Dependency）——你没有显式声明的依赖，却因为被其他包提升而能用。

### pnpm 的解决方案

pnpm 用**符号链接**（Symbolic Link）解决这个问题。

所有包存在全局 store 里，每个版本只存一份。项目的 node_modules 里是符号链接，指向 store。

```
~/.pnpm-store/           # 全局存储
├── lodash@4.17.21/      # 每个版本只存一份
└── react@18.2.0/

项目/node_modules/
├── .pnpm/               # 真实的包结构
│   └── lodash@4.17.21/
└── lodash → .pnpm/lodash@4.17.21/  # 符号链接
```

好处：
- **节省磁盘**：同一版本全局只存一份
- **安装快**：已有的包只需创建链接
- **严格依赖**：没声明的依赖用不了（没有幽灵依赖）

### 为什么选 pnpm

| 特性 | npm | yarn | pnpm |
|------|-----|------|------|
| 磁盘占用 | 高 | 高 | 低 |
| 安装速度 | 慢 | 中 | 快 |
| 严格依赖 | 否 | 否 | 是 |
| Monorepo 支持 | 一般 | 好 | 最好 |

对于 Monorepo 项目，pnpm 的 workspace 功能是原生支持的，不需要额外工具。

## Monorepo 的本质

### 什么是 Monorepo

Monorepo 是"多个包放在一个仓库里"。

这不是什么新概念。Google、Facebook、Microsoft 的大型项目都用 Monorepo。

### 解决什么问题

**问题 1：跨包改动**

假设 `@picto/core` 和 `@picto/cli` 在两个仓库里。

你要改一个功能，需要同时改两个包。流程是：
1. 改 core，提 PR，等 review，合并，发布
2. cli 更新 core 的版本，提 PR，等 review，合并，发布

两次 PR，两次 review，两次发布。如果有依赖关系，还要确保顺序正确。

在 Monorepo 里：
1. 一个 PR 同时改 core 和 cli
2. 一次 review
3. 一起发布

原子操作。

**问题 2：依赖版本**

多个仓库里，core 可能是 v1.2.3，cli 依赖 core@^1.0.0。

某天 core 发了个有 bug 的 v1.3.0。cli 还没更新，用户安装时可能装到 v1.3.0，然后出问题。

在 Monorepo 里，cli 依赖的是 `workspace:*`——就是当前仓库里的那个 core。版本始终一致。

**问题 3：工具链复用**

每个仓库都要配置：
- TypeScript
- ESLint
- Prettier
- Jest/Vitest
- CI/CD

10 个仓库就是 10 份配置。改一个规则要改 10 个地方。

Monorepo 里，一份配置，所有包共享。

### Monorepo 的结构

```
picto/
├── packages/           # 发布的包
│   ├── cli/
│   ├── core/
│   └── types/
├── apps/               # 示例/测试应用
│   └── demo/
├── package.json        # 根配置
└── pnpm-workspace.yaml # 工作区定义
```

`pnpm-workspace.yaml` 内容：

```yaml
packages:
  - 'packages/*'
  - 'apps/*'
```

告诉 pnpm：这两个目录下的每个文件夹都是独立的包。

## TypeScript 配置的本质

### 模块解析

当你写 `import { foo } from 'bar'`，TypeScript 怎么知道 `bar` 在哪？

这涉及**模块解析算法**（Module Resolution）。

**Node 风格**（`moduleResolution: "node"`）：

```
import { foo } from 'bar'

1. 当前目录有 bar.ts/bar.js？→ 用它
2. 当前目录有 bar/index.ts？→ 用它
3. 去 node_modules/bar 找 package.json 的 main 字段
4. 逐级向上找 node_modules
```

**Bundler 风格**（`moduleResolution: "bundler"`）：

现代打包器（Vite、esbuild）的解析方式。支持 `exports` 字段、条件导出等新特性。

推荐用 `bundler`，因为这是未来的标准。

### target vs module

两个容易混淆的配置：

**target**：编译后的 JavaScript 版本
- `ES2022`：使用 ES2022 语法
- `ES5`：编译成 ES5 语法（兼容老浏览器）

**module**：模块系统格式
- `ESNext`：ES 模块（`import/export`）
- `CommonJS`：Node.js 传统格式（`require/module.exports`）

它们是独立的。你可以用 ES2022 语法 + CommonJS 模块，也可以用 ES5 语法 + ES 模块。

对于 Node.js 18+ 的工具，推荐：
- `target: "ES2022"`：Node 18 完全支持
- `module: "ESNext"`：ES 模块是未来

### strict 模式

`strict: true` 开启所有严格类型检查：

- `strictNullChecks`：null 和 undefined 必须显式处理
- `strictFunctionTypes`：函数参数类型严格检查
- `strictBindCallApply`：bind/call/apply 类型检查
- ...

有人觉得太严格，会关掉一些。

**不要关。**

每一条规则都在预防真实的 bug。现在 TypeScript 报错让你修，总比运行时崩溃好。

strict 模式不是"可选的严格"，而是"正常的类型检查"。非 strict 模式是为了兼容老代码的妥协。

### 配置继承

根目录放基础配置：

```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "declaration": true,
    "sourceMap": true
  }
}
```

子包继承并扩展：

```json
// packages/core/tsconfig.json
{
  "extends": "../../tsconfig.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*"]
}
```

配置只写一次，全局生效。

## 构建的本质

### TypeScript 编译做什么

TypeScript 编译器（tsc）做两件事：
1. **类型检查**：检查类型错误
2. **代码转换**：把 .ts 转成 .js

但 tsc 不做**打包**。它会把每个 .ts 文件分别转成 .js 文件。

如果你的 src 目录有 10 个文件，dist 目录就有 10 个 .js 文件。

### 为什么需要打包

对于发布的 npm 包：
- 多个文件意味着多次磁盘读取
- 用户可能 import 内部文件（意外暴露实现细节）

打包后只有一个（或少数几个）入口文件，干净清晰。

### tsup 做什么

tsup 是一个打包工具，基于 esbuild。它做：
1. 调用 tsc 做类型检查
2. 用 esbuild 打包代码
3. 生成类型声明文件（.d.ts）

配置极简：

```typescript
// tsup.config.ts
export default {
  entry: ['src/index.ts'],  // 入口
  format: ['esm'],          // 输出格式
  dts: true,                // 生成类型声明
  clean: true               // 清理旧产物
}
```

为什么不直接用 esbuild？esbuild 不生成类型声明。tsup 帮你处理了这个。

## Turborepo 解决什么问题

### 构建顺序

三个包有依赖关系：

```
@picto/cli → @picto/core → @picto/types
```

构建顺序必须是：types → core → cli。

如果顺序错了（比如先构建 core），core 依赖的 types 还没有 dist 目录，构建会失败。

手动管理顺序很麻烦。有 10 个包怎么办？

Turborepo 自动分析依赖关系，按正确顺序执行：

```json
{
  "pipeline": {
    "build": {
      "dependsOn": ["^build"]
    }
  }
}
```

`^build` 的意思是：构建一个包之前，先构建它依赖的所有包。

### 构建缓存

构建是耗时操作。如果代码没变，为什么要重新构建？

Turborepo 会：
1. 计算输入（源代码）的 hash
2. 检查是否有匹配的缓存
3. 有缓存 → 直接用缓存的产物
4. 没缓存 → 执行构建，缓存结果

第二次 `turbo build`，如果代码没变，几乎瞬间完成。

### 并行执行

没有依赖关系的任务可以并行：

```
types ──────────────────▶ [完成]
core（等 types）─────────▶ [完成]
cli（等 core）───────────▶ [完成]

types ┐
      ├─ 并行 ─▶ [完成] → core → cli
app   ┘
```

types 和 app 没有依赖关系，可以同时构建。Turborepo 自动识别并行机会。

## 包的入口配置

### main、types、exports

```json
{
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js"
    }
  }
}
```

为什么要写三个？

**main**：老版本 Node.js 和工具用。
**types**：TypeScript 找类型声明用。
**exports**：现代 Node.js 和打包器用，优先级最高。

写全是为了兼容不同的环境。

### exports 的顺序

```json
"exports": {
  ".": {
    "types": "./dist/index.d.ts",
    "import": "./dist/index.js"
  }
}
```

为什么 `types` 要放在 `import` 前面？

因为**条件按顺序匹配**。TypeScript 解析时看到 `types` 条件匹配，就用它，不继续往下看。

如果 `import` 放前面，TypeScript 可能用 .js 文件去做类型检查（然后失败）。

## 总结

| 概念 | 本质 |
|------|------|
| 包管理器 | 解决依赖版本冲突 |
| pnpm | 用符号链接实现高效存储 |
| Monorepo | 多包单仓库，原子提交 |
| TypeScript 配置 | 控制类型检查和编译行为 |
| tsup | 打包 + 类型声明生成 |
| Turborepo | 依赖感知的构建编排 |

理解这些本质，配置就不再是"抄模板"，而是"按需设计"。

下一篇，我们实现 CLI。

---

下一篇：[04 - CLI 开发](./04-cli-development.md)
