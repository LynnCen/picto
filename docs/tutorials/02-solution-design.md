# 方案设计

## 架构设计的本质

在写代码之前，先思考一个根本问题：**什么是好的架构？**

很多人把架构理解为"画框图"或"选技术栈"。但架构的本质是**决策**——决定系统如何应对变化。

软件会变。需求会变、技术会变、规模会变。架构的目标是：**让变化的成本尽可能低**。

一个好的架构，应该能回答：
- 新增一种数据源，要改多少代码？
- 新增一种输出格式，要改多少代码？
- 两者同时变化，代码改动是相加还是相乘？

## 从具体场景推导架构

### 最简单的实现

先写一个最直接的版本：

```typescript
async function pullIcons() {
  const data = await fetchFromFigma(url, token)
  const icons = parseIcons(data)
  const code = generateReact(icons)
  writeFiles(code)
}
```

四行代码，逻辑清晰。这是一个**单体架构**。

### 第一次变化：支持 Iconfont

产品说：我们有些图标在 Iconfont 上。

你加了一个 if：

```typescript
async function pullIcons(sourceType: 'figma' | 'iconfont') {
  let data
  if (sourceType === 'figma') {
    data = await fetchFromFigma(url, token)
  } else {
    data = await fetchFromIconfont(projectId)
  }
  const icons = parseIcons(data)
  const code = generateReact(icons)
  writeFiles(code)
}
```

改动：新增一个 if 分支。成本：中等。

### 第二次变化：支持 Vue

后端组说：我们用 Vue。

又加一个 if：

```typescript
async function pullIcons(sourceType, outputType: 'react' | 'vue') {
  // ... 获取数据
  const icons = parseIcons(data)
  let code
  if (outputType === 'react') {
    code = generateReact(icons)
  } else {
    code = generateVue(icons)
  }
  writeFiles(code)
}
```

改动：又一个 if 分支。成本：中等。

### 第三次变化：同时支持多源多输出

需求：从 Figma + Iconfont 拉取，同时生成 React + Vue。

问题来了。

2 种数据源 × 2 种输出 = 4 种组合。
3 种数据源 × 3 种输出 = 9 种组合。
n 种数据源 × m 种输出 = n×m 种组合。

这就是**组合爆炸**问题。

如果继续用 if-else，代码会变成：

```typescript
for (const source of sources) {
  if (source.type === 'figma') { ... }
  else if (source.type === 'iconfont') { ... }
  else if (source.type === 'local') { ... }
  // 每加一种源，这里加一个分支
}

for (const output of outputs) {
  if (output.type === 'react') { ... }
  else if (output.type === 'vue') { ... }
  else if (output.type === 'svelte') { ... }
  // 每加一种输出，这里加一个分支
}
```

更糟的是，如果某个数据源需要特殊处理（比如 Figma 需要两步请求），或者某个输出需要特殊优化（比如 Vue 需要不同的 props 处理），代码会开始互相污染。

**变化的成本从"相加"变成了"相乘"。**

## 问题的根源：耦合

为什么会组合爆炸？因为**三个独立的关注点被放在了一个函数里**：

1. 数据获取（从哪拿数据）
2. 数据处理（怎么加工数据）
3. 代码生成（输出什么格式）

它们逻辑上是独立的：
- 从 Figma 拿数据和从 Iconfont 拿数据，是两个独立的问题
- 生成 React 和生成 Vue，是两个独立的问题
- 数据来自哪里，与输出什么格式，没有直接关系

但在单体架构里，它们被强行绑在一起。改一个就可能影响另外两个。

这就是**耦合**——本应独立的东西被绑定在一起。

## 解耦的方法：依赖倒置

如何解耦？关键是**依赖倒置原则**（Dependency Inversion Principle）。

传统写法：高层模块依赖低层模块。
```
Engine → FigmaClient
Engine → ReactGenerator
```

Engine 直接调用 FigmaClient 和 ReactGenerator。想换成 Iconfont 或 Vue？改 Engine。

倒置后：高层模块依赖抽象，低层模块实现抽象。
```
Engine → SourcePlugin（抽象）
              ↑
         FigmaPlugin（实现）
         IconfontPlugin（实现）

Engine → GeneratorPlugin（抽象）
              ↑
         ReactPlugin（实现）
         VuePlugin（实现）
```

Engine 不知道具体的 FigmaPlugin 或 ReactPlugin，只知道抽象的 SourcePlugin 和 GeneratorPlugin。

这意味着：
- 新增 IconfontPlugin：实现 SourcePlugin 接口，注册到 Engine，**Engine 代码不用改**
- 新增 VuePlugin：实现 GeneratorPlugin 接口，注册到 Engine，**Engine 代码不用改**

**变化被隔离了。**

## 插件化架构的本质

插件化不是一种"设计模式"，而是依赖倒置原则的一种实现方式。

核心思想是：
1. 定义抽象接口（Plugin Interface）
2. 核心系统只依赖接口
3. 具体功能由插件实现
4. 插件在运行时注册

这样，核心系统是**稳定的**，插件是**可变的**。

### 三类插件

根据数据流的阶段，我们定义三类插件：

**Source Plugin**：数据源插件
- 职责：从某个地方获取图标数据
- 输入：配置信息（URL、token 等）
- 输出：标准化的图标数据

**Processor Plugin**：处理器插件
- 职责：对数据进行加工
- 输入：图标数据
- 输出：处理后的图标数据

**Generator Plugin**：生成器插件
- 职责：把数据转换为代码
- 输入：图标数据 + 配置
- 输出：写入文件系统

数据流向：
```
Source → [数据] → Processor → [数据] → Generator → [文件]
```

### 插件接口设计

接口要满足两个要求：
1. **足够抽象**：不暴露具体实现细节
2. **足够具体**：能完成必要的工作

```typescript
interface SourcePlugin {
  name: string
  fetch(config: SourceConfig): Promise<IconData[]>
}

interface ProcessorPlugin {
  name: string
  process(icons: IconData[]): Promise<IconData[]>
}

interface GeneratorPlugin {
  name: string
  generate(icons: IconData[], config: OutputConfig): Promise<void>
}
```

注意 `IconData[]`——这是插件之间的通信协议。所有插件都基于这个数据结构工作。

## 数据结构设计

### 为什么数据结构如此重要

在插件化架构中，数据结构是**契约**。

所有 Source Plugin 必须输出这个格式。
所有 Processor Plugin 必须接受和返回这个格式。
所有 Generator Plugin 必须能处理这个格式。

数据结构设计错了，所有插件都要跟着改。

### IconData 的设计推导

不是拍脑袋定义字段，而是从需求推导：

**Q：生成组件需要什么信息？**
- 图标名称（→ 文件名、组件名）
- SVG 内容（→ 转成 JSX）
- 尺寸（→ 默认宽高）

**Q：缓存和增量更新需要什么？**
- 唯一标识（→ 判断是否已缓存）
- 修改时间（→ 判断是否需要更新）

**Q：调试和日志需要什么？**
- 来源信息（→ 知道这个图标从哪来）

**Q：可选的组织信息？**
- 分类（→ 有些团队按分类组织图标）

综合这些需求：

```typescript
interface IconData {
  id: string           // 唯一标识
  name: string         // 名称
  category?: string    // 分类（可选）
  content: string      // SVG 内容
  metadata: {
    width: number
    height: number
    source: string
    lastModified: Date
  }
}
```

### 设计权衡

**为什么 `content` 是 string 而不是 AST？**

可以把 SVG 解析成抽象语法树（AST），这样处理更精确。但：
- 增加了复杂度
- 大多数操作用字符串处理就够了
- AST 解析有性能开销

权衡后选择 string。如果未来需要 AST，可以在特定的 Processor 里解析。

**为什么 `metadata` 是嵌套对象？**

把元数据分组，与核心数据（id、name、content）区分开。语义更清晰。

**为什么 `category` 是可选的？**

不是所有数据源都有分类概念。强制要求会给 Source Plugin 增加不必要的负担。

## 缓存策略设计

### 性能瓶颈分析

先量化问题。拉取 500 个图标的耗时分布：

| 步骤 | 耗时 | 请求数 |
|------|------|--------|
| 获取文档结构 | ~500ms | 1 |
| 导出 SVG URL | ~2s | 5（分批） |
| 下载 SVG | ~10s | 500 |
| 处理和生成 | ~1s | 0 |
| **总计** | **~13.5s** | **506** |

瓶颈在**网络请求**，尤其是下载 500 个 SVG 文件。

### 缓存的本质问题

缓存看似简单，实则涉及一个经典问题：**缓存一致性**（Cache Coherence）。

核心矛盾：
- 想要快 → 用缓存，跳过网络请求
- 想要新 → 不用缓存，每次都请求

什么时候用缓存？什么时候不用？

如果总是用缓存，设计师改了图标，你拿到的还是旧的。
如果从不用缓存，每次都等 13 秒，体验很差。

### 三层缓存的推导

**观察 1**：开发时，短时间内会多次运行 `picto pull`

几分钟内连续运行 5 次，Figma 文件几乎不可能变化。这种情况下，直接用缓存是安全的。

→ **第一层：TTL 缓存**。缓存有效期内（如 1 小时），直接使用。

**观察 2**：超过 TTL，文件也未必变化

设计师可能一周才更新一次图标。TTL 过期不代表数据真的变了。

但怎么知道变没变？Figma 文件有**版本号**，每次修改都会更新。我们可以用很低的成本（一个轻量请求）获取版本号。

→ **第二层：版本检查**。TTL 过期后，检查版本号。版本没变，继续用缓存。

**观察 3**：版本变了，也未必所有图标都变了

设计师改了 5 个图标，另外 495 个没变。为什么要重新下载 500 个？

每个图标有 `lastModified` 时间戳。对比时间戳，只下载真正变化的。

→ **第三层：增量更新**。只下载修改时间更新的图标。

### 缓存效果

| 场景 | 耗时 | 节省 |
|------|------|------|
| 首次运行 | 13.5s | - |
| 1小时内再次运行 | <100ms | 99% |
| 超过1小时但文件未变 | ~600ms | 95% |
| 文件变化，改了5个图标 | ~1.5s | 89% |

从 13.5 秒到不足 1 秒，这就是缓存的价值。

## 错误处理哲学

### 错误分类

不是所有错误都一样。按**可恢复性**分类：

**可恢复错误**：可以通过重试或用户操作解决
- 网络超时 → 重试
- Token 过期 → 重新生成
- 配置缺失 → 提示用户添加

**不可恢复错误**：程序本身的问题
- 代码 bug
- 依赖缺失
- 环境不兼容

对于可恢复错误，要给用户**可操作的建议**。
对于不可恢复错误，要给开发者**足够的调试信息**。

### 部分失败策略

500 个图标，3 个下载失败，怎么办？

**策略 A**：整体失败。一个都不生成。

问题：用户得不到任何产出，必须解决所有问题才能继续。

**策略 B**：部分成功。生成成功的 497 个，报告失败的 3 个。

优点：
- 用户能得到大部分产出
- 失败的部分被明确标识
- 用户可以单独处理失败的图标

我们选择策略 B。**部分结果比没有结果好。**

## 架构总结

| 设计决策 | 解决的问题 | 背后的原则 |
|----------|------------|------------|
| 插件化架构 | 组合爆炸 | 依赖倒置 |
| 统一数据结构 | 插件通信 | 契约设计 |
| 三层缓存 | 性能问题 | 按场景分层 |
| 部分失败策略 | 错误处理 | 优雅降级 |

这些不是"最佳实践"的堆砌，而是从具体问题推导出的解决方案。

下一篇，我们开始搭建项目基础设施。

---

下一篇：[03 - 项目搭建](./03-project-setup.md)
