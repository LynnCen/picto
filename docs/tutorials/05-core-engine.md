# 核心引擎

这是整个系列的核心。我们要深入理解：从 Figma URL 到 React 组件，数据是如何流动和转换的。

## Figma 的文档模型

### 为什么是树形结构

Figma 文档是一棵**树**。为什么？

因为设计本身就是**层级嵌套**的。一个页面包含多个画板，画板包含多个组件，组件包含多个图层。这种嵌套关系天然形成树形结构。

```
Document（根）
├── Page "Icons"
│   ├── Frame "Navigation"
│   │   ├── Component "arrow-up"
│   │   └── Component "arrow-down"
│   └── Frame "Actions"
│       └── Component "delete"
└── Page "Components"
    └── ...
```

这和 DOM、文件系统、组织架构是同构的——都是树。

### 节点类型

Figma 定义了多种节点类型：

| 类型 | 含义 | 特点 |
|------|------|------|
| DOCUMENT | 文档根节点 | 每个文件只有一个 |
| CANVAS | 页面 | 对应 Figma 左侧的 Page |
| FRAME | 框架 | 容器，可以有布局约束 |
| GROUP | 组 | 纯粹的视觉分组 |
| COMPONENT | 组件 | 可复用，有 master 定义 |
| INSTANCE | 实例 | 组件的使用，继承 master |
| VECTOR | 矢量 | 基本图形元素 |
| TEXT | 文本 | 文字图层 |

**关键洞察**：图标通常是 **COMPONENT** 类型。

为什么？因为图标是可复用的元素。设计师会把图标定义为 Component，然后在各处使用它的 Instance。

所以我们的策略是：**遍历整棵树，收集所有 COMPONENT 节点**。

### 但不是所有 Component 都是图标

设计师可能把按钮、卡片、对话框也定义为 Component。怎么区分？

**策略 1：按位置过滤**

让用户指定图标所在的 Page 或 Frame。只处理特定路径下的 Component。

```typescript
// 配置
{
  source: {
    type: 'figma',
    url: '...',
    filters: {
      pageNames: ['Icons'],      // 只处理这个 Page
      frameNames: ['Navigation'] // 只处理这个 Frame
    }
  }
}
```

**策略 2：按命名约定**

图标名通常有规律：`icon-arrow-up`、`IconDelete`。可以用正则过滤。

**策略 3：按尺寸过滤**

图标通常是固定尺寸：16x16、24x24、32x32。排除明显不是图标的大尺寸元素。

Picto 支持这些策略的组合使用。

## REST API 的设计理解

### 资源与表示

REST 的核心概念是**资源**（Resource）。

Figma API 的资源是什么？是**文件**。

```
/v1/files/:fileKey
```

这个 URL 标识一个资源——ID 为 fileKey 的文件。

GET 这个 URL 返回资源的**表示**（Representation）——文件的 JSON 描述。

### 为什么结构和图像分离

Figma 有两个主要端点：

```
GET /v1/files/:key     → 文档结构（JSON）
GET /v1/images/:key    → 导出图像（URL 列表）
```

为什么不合并成一个？

**资源的不同表示**。文档结构是文档的"元数据表示"，图像是文档的"渲染表示"。它们是同一资源的不同视角。

**性能考量**。结构数据是静态的，直接从数据库读取，毫秒级。图像需要实时渲染，计算密集，秒级。把它们分开，用户可以：
- 频繁请求结构（检查是否有更新）
- 按需请求图像（只在需要时渲染）

**缓存策略**。结构数据可以激进缓存（内容变化时版本号会变）。图像 URL 是临时的，不能长期缓存。分开处理更灵活。

### 临时 URL 机制

`/images` 接口返回的不是图像内容，是**临时 URL**：

```json
{
  "images": {
    "615:325": "https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/xxx",
    "615:326": "https://figma-alpha-api.s3.us-west-2.amazonaws.com/images/yyy"
  }
}
```

这些 URL 指向 S3 上的渲染结果，有效期约 30 分钟。

为什么这样设计？

**解耦渲染和存储**。Figma API 服务器不负责存储图像，只负责协调。实际的图像存在 S3，由 CDN 分发。这样 API 服务器压力小，图像加载快。

**按需渲染**。图像不是预先生成的，而是请求时才渲染。避免存储海量预渲染图像。

**安全控制**。临时 URL 过期后失效，避免被长期盗链。

## 树遍历算法

### 深度优先遍历

遍历树的标准算法是**深度优先**（DFS）：

```
访问节点 A
  访问节点 B（A 的子节点）
    访问节点 D（B 的子节点）
    访问节点 E（B 的子节点）
  访问节点 C（A 的子节点）
    访问节点 F（C 的子节点）
```

递归实现：

```typescript
function traverse(node: Node, callback: (node: Node) => void) {
  callback(node)  // 先处理当前节点
  
  if (node.children) {
    for (const child of node.children) {
      traverse(child, callback)  // 递归处理子节点
    }
  }
}
```

为什么用 DFS 而不是 BFS（广度优先）？

因为我们需要知道节点的**祖先路径**。DFS 的递归调用栈天然保存了路径信息。

### 保留祖先信息

遍历时，我们需要知道每个节点的祖先链（用于提取分类等信息）：

```typescript
function traverse(
  node: Node, 
  callback: (node: Node, ancestors: Node[]) => void,
  ancestors: Node[] = []
) {
  callback(node, ancestors)
  
  if (node.children) {
    for (const child of node.children) {
      traverse(child, callback, [...ancestors, node])
    }
  }
}
```

现在 callback 能拿到完整的祖先链，可以做：
- 提取分类（找最近的 FRAME 祖先）
- 构建路径（Page > Frame > Component）
- 继承属性（某些属性从祖先继承）

### 复杂度分析

时间复杂度：O(n)，每个节点访问一次。
空间复杂度：O(h)，h 是树的高度（递归栈深度）。

对于 Figma 文档，典型的树高度是 10-20 层（Document → Page → Frame → ... → Component）。不会栈溢出。

## SVG 与 XML 命名空间

### SVG 是 XML

SVG 不是独立的格式，是 **XML 的一种应用**。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<svg xmlns="http://www.w3.org/2000/svg" 
     xmlns:xlink="http://www.w3.org/1999/xlink">
  <use xlink:href="#icon"/>
</svg>
```

`xmlns` 声明命名空间。`xmlns:xlink` 声明 xlink 前缀对应的命名空间。

### 命名空间的作用

为什么需要命名空间？

SVG 里有 `<a>` 元素（链接），HTML 里也有 `<a>` 元素。如果混合使用，怎么区分？

命名空间解决这个问题：
- `http://www.w3.org/2000/svg` 下的 `<a>` 是 SVG 链接
- `http://www.w3.org/1999/xhtml` 下的 `<a>` 是 HTML 链接

### XLink 的历史包袱

`xlink:href` 是早期 SVG 引用其他元素的方式。现在已经废弃，直接用 `href` 就行。

但老的 SVG 文件（包括 Figma 导出的）可能还在用。转换时要处理：

```typescript
// 移除 xlink 命名空间声明
svg = svg.replace(/\s*xmlns:xlink="[^"]*"/g, '')

// xlink:href → href
svg = svg.replace(/xlink:href/g, 'href')
```

## JSX 的本质

### JSX 不是模板

很多人误以为 JSX 是一种"模板语言"，像 EJS、Handlebars 那样。

**不是。**

JSX 是 **JavaScript 的语法扩展**。它会被编译成函数调用。

```jsx
<div className="box">Hello</div>
```

编译后：

```javascript
React.createElement('div', { className: 'box' }, 'Hello')
```

JSX 只是 `createElement` 调用的语法糖。

### 为什么属性名要变

既然是 JavaScript，就要遵守 JavaScript 的规则。

`class` 是 JavaScript 保留字，不能用作属性名。所以用 `className`。

`for` 是保留字，用 `htmlFor`。

这不是 React 的发明，是 JavaScript 语法的限制。

### SVG 属性的转换规则

SVG 用 **kebab-case**（`stroke-width`）。
JSX 用 **camelCase**（`strokeWidth`）。

为什么？

JavaScript 对象属性名如果包含连字符，需要用引号括起来：

```javascript
// 不合法
const obj = { stroke-width: 2 }

// 合法但丑
const obj = { 'stroke-width': 2 }

// JSX 的选择
const obj = { strokeWidth: 2 }
```

JSX 选择 camelCase，让属性访问更自然：`props.strokeWidth` 而不是 `props['stroke-width']`。

### 转换映射

核心属性映射：

| SVG | JSX | 原因 |
|-----|-----|------|
| `class` | `className` | 保留字 |
| `for` | `htmlFor` | 保留字 |
| `stroke-width` | `strokeWidth` | kebab → camel |
| `fill-opacity` | `fillOpacity` | kebab → camel |
| `xlink:href` | `xlinkHref` | 移除冒号 |

## 并发控制的原理

### 为什么需要并发

下载 500 个 SVG，每个 100ms。

顺序下载：500 × 100ms = 50 秒
并发下载：如果带宽够，理论上 100ms 全部完成

但不能无限并发。

### 资源限制

**系统限制**：每个进程能打开的文件描述符（包括网络连接）有上限。默认通常是 1024。

**内存限制**：每个并发请求都占用内存缓冲区。500 个大文件同时下载可能耗尽内存。

**服务端限制**：Figma 可能有请求频率限制。太多并发会被限流或封禁。

### 并发池模式

控制并发的经典模式是**并发池**：

```
┌─────────────────────────────────────┐
│ 待处理队列 [Task5, Task6, Task7...] │
└─────────────────────────────────────┘
           ↓ 取任务
┌─────────────────────────────────────┐
│ 并发池（容量=3）                    │
│   Slot1: Task1 (执行中)             │
│   Slot2: Task2 (执行中)             │
│   Slot3: Task3 (执行中)             │
└─────────────────────────────────────┘
           ↓ Task2 完成
┌─────────────────────────────────────┐
│ 并发池                              │
│   Slot1: Task1 (执行中)             │
│   Slot2: Task5 (新任务)  ← 填充     │
│   Slot3: Task3 (执行中)             │
└─────────────────────────────────────┘
```

核心逻辑：
1. 最多同时执行 N 个任务（N 是并发数）
2. 一个任务完成，立即从队列取下一个
3. 直到队列为空

### 实现方式

```typescript
async function parallelLimit<T>(
  tasks: (() => Promise<T>)[],
  limit: number
): Promise<T[]> {
  const results: T[] = []
  let index = 0
  
  async function worker() {
    while (index < tasks.length) {
      const currentIndex = index++
      results[currentIndex] = await tasks[currentIndex]()
    }
  }
  
  // 启动 limit 个 worker
  await Promise.all(
    Array(limit).fill(null).map(() => worker())
  )
  
  return results
}
```

`limit` 个 worker 同时从任务队列取任务执行。每个 worker 是一个 while 循环，不断取任务直到队列空。

### 选择合适的并发数

经验值：
- HTTP 请求：10-20
- 文件 I/O：50-100
- CPU 密集任务：CPU 核心数

对于下载 SVG，10 是个安全的选择。太高可能触发 Figma 的限流，太低速度不够。

## 缓存一致性深入

### CAP 定理的影子

分布式系统有 CAP 定理：一致性（Consistency）、可用性（Availability）、分区容忍（Partition Tolerance）三者最多满足两个。

缓存系统面临类似的权衡：
- **强一致**：每次都检查源数据是否更新。一致但慢。
- **最终一致**：允许短暂的不一致，定期同步。快但可能用到旧数据。

我们的三层缓存是**最终一致**策略的优化。

### TTL 的本质

TTL（Time To Live）是一种**乐观假设**：在这段时间内，数据大概率没变。

为什么能做这个假设？因为设计师不可能每分钟都改图标。TTL 1 小时意味着我们接受最多 1 小时的数据延迟。

如果业务需要更强的一致性，可以：
- 缩短 TTL
- 使用 `--force` 跳过缓存
- 实现 Webhook 主动通知

### 版本号的价值

Figma 文件有版本号，每次修改都更新。

版本号让我们能以**极低成本**判断是否需要更新：

```
请求：GET /v1/files/xxx?depth=1
响应：{ "version": "123456789", ... }
```

`depth=1` 只返回最顶层信息，响应很小，约 100ms。

对比版本号：
- 相同 → 用缓存
- 不同 → 需要更新

这比"下载所有图标再对比"高效得多。

### 增量更新的实现

版本号告诉我们"有变化"，但不告诉我们"什么变了"。

我们用 `lastModified` 时间戳识别变化的图标：

```typescript
const updatedIcons = newIcons.filter(icon => {
  const cached = cacheMap.get(icon.id)
  return !cached || icon.lastModified > cached.lastModified
})
```

只重新处理这些 icon，其他的直接用缓存。

## 引擎的协调逻辑

### 引擎不做业务

回顾前面的讨论，所有具体工作都由插件完成：
- FigmaSourcePlugin：获取图标
- OptimizerPlugin：优化 SVG
- ReactGeneratorPlugin：生成代码

引擎只做**协调**：

```typescript
class Engine {
  async pull() {
    // 1. 尝试缓存
    const cached = await this.cacheManager.tryGet()
    if (cached) return cached
    
    // 2. 获取数据（调用 Source Plugin）
    let icons = await this.sourcePlugin.fetch(config)
    
    // 3. 处理数据（调用 Processor Plugins）
    for (const processor of this.processors) {
      icons = await processor.process(icons)
    }
    
    // 4. 生成代码（调用 Generator Plugins）
    for (const generator of this.generators) {
      await generator.generate(icons, config)
    }
    
    // 5. 更新缓存
    await this.cacheManager.set(icons)
    
    return icons
  }
}
```

这个流程是**固定的**。变化的是插件。

### 依赖注入

引擎通过**依赖注入**获取插件，而不是自己创建：

```typescript
class Engine {
  constructor(
    private sourcePlugin: SourcePlugin,
    private processors: ProcessorPlugin[],
    private generators: GeneratorPlugin[]
  ) {}
}
```

好处：
- 引擎不知道具体的 FigmaPlugin、ReactPlugin
- 测试时可以注入 Mock 插件
- 运行时可以根据配置注入不同插件

这就是依赖倒置原则的实践。

## 完整数据流

```
用户输入                    内部处理                        输出
───────────────────────────────────────────────────────────────────

Figma URL ──┐
            │
Token ──────┤
            │
            ▼
      ┌─────────────┐
      │ URL 解析    │──▶ fileKey
      └─────────────┘
            │
            ▼
      ┌─────────────┐
      │ 缓存检查    │──▶ 命中？→ 返回缓存
      └─────────────┘
            │ 未命中
            ▼
      ┌─────────────┐
      │ 获取文档树  │──▶ Figma API
      └─────────────┘
            │
            ▼
      ┌─────────────┐
      │ 遍历树      │──▶ 找 COMPONENT 节点
      └─────────────┘
            │
            ▼
      ┌─────────────┐
      │ 批量导出    │──▶ 获取 SVG URL
      └─────────────┘
            │
            ▼
      ┌─────────────┐
      │ 并发下载    │──▶ 下载 SVG 内容
      └─────────────┘
            │
            ▼
      ┌─────────────┐
      │ SVG → JSX   │──▶ 属性转换、清理
      └─────────────┘
            │
            ▼
      ┌─────────────┐
      │ 生成组件    │──▶ .tsx 文件
      └─────────────┘
            │
            ▼
      ┌─────────────┐
      │ 更新缓存    │
      └─────────────┘
```

## 总结

| 主题 | 核心理解 |
|------|----------|
| 文档模型 | 树形结构反映设计的层级关系 |
| REST API | 资源与表示分离，结构和图像分开 |
| 树遍历 | DFS + 祖先链，O(n) 时间复杂度 |
| XML 命名空间 | 解决同名元素冲突，历史包袱需处理 |
| JSX 本质 | 不是模板，是 createElement 的语法糖 |
| 并发控制 | 并发池模式，平衡速度和资源 |
| 缓存一致性 | TTL + 版本检查 + 增量更新，三层策略 |
| 引擎角色 | 协调者，不做业务，依赖注入 |

理解这些本质，代码只是表达方式的选择。

---

教程系列完结。如需深入特定领域，可查阅 [工作原理](../how-it-works.md) 或直接阅读源代码。
