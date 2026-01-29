# 工作原理

本文详细讲解 Picto 的技术实现原理，包括 Figma API 交互、数据解析、转换流程等核心机制。

## Figma API 交互原理

### API 架构设计

Figma 提供 RESTful API，核心设计是**元数据和图像分离**。

两个关键端点：

```
GET /v1/files/:fileKey              获取文件元数据（文档树结构）
GET /v1/images/:fileKey             批量导出图像 URL
```

为什么分离？

**性能考虑**：
- 文档树结构体积小（几百 KB），包含节点层级、属性等元数据
- 图像文件体积大（每个 SVG 几 KB 到几百 KB），导出需要计算资源

**缓存策略**：
- 文档树可以频繁请求（毫秒级响应），用于检测变更
- 图像按需导出，减少服务器压力

### 获取文档树

请求示例：

```typescript
const response = await fetch(
  `https://api.figma.com/v1/files/${fileKey}`,
  {
    headers: {
      'X-Figma-Token': token
    }
  }
)

const data = await response.json()
```

返回数据结构：

```typescript
interface FigmaFile {
  document: FigmaNode        // 根节点
  components: Record<string, ComponentMetadata>
  schemaVersion: number
  name: string
  lastModified: string
  version: string
}

interface FigmaNode {
  id: string
  name: string
  type: NodeType
  children?: FigmaNode[]
  // 其他属性...
}

type NodeType = 
  | 'DOCUMENT'     // 文档根节点
  | 'CANVAS'       // 画布（页面）
  | 'FRAME'        // 框架
  | 'GROUP'        // 组
  | 'COMPONENT'    // 组件
  | 'INSTANCE'     // 组件实例
  | 'VECTOR'       // 矢量图形
  | 'TEXT'         // 文本
  // ...
```

关键点：
- 树形结构，需要递归遍历
- 节点类型多样，需要筛选
- 包含大量无关节点，需要过滤

### 文档树遍历

递归遍历实现：

```typescript
function traverseNode(
  node: FigmaNode,
  processor: (node: FigmaNode, parents: FigmaNode[]) => void,
  parents: FigmaNode[] = []
) {
  // 处理当前节点
  processor(node, parents)
  
  // 递归处理子节点
  if (node.children) {
    for (const child of node.children) {
      traverseNode(child, processor, [...parents, node])
    }
  }
}
```

如何识别图标？

Picto 寻找 `COMPONENT` 类型的节点。这是 Figma 组件的基础类型，通常用于可复用元素（如图标）。

过滤逻辑：

```typescript
function findIcons(document: FigmaNode): FigmaNode[] {
  const icons: FigmaNode[] = []
  
  traverseNode(document, (node, parents) => {
    if (node.type === 'COMPONENT') {
      icons.push(node)
    }
  })
  
  return icons
}
```

### 分类提取

图标通常按分类组织，例如：

```
Canvas (页面)
└── Frame "arrows"     ← 分类
    ├── Component "arrow-up"
    ├── Component "arrow-down"
    └── Component "arrow-left"
```

分类提取逻辑：

```typescript
function extractCategory(node: FigmaNode, parents: FigmaNode[]): string | undefined {
  // 查找父节点链中的 FRAME，作为分类
  for (let i = parents.length - 1; i >= 0; i--) {
    const parent = parents[i]
    if (parent.type === 'FRAME' && parents[i - 1]?.type === 'CANVAS') {
      // CANVAS 的直接子 FRAME 视为分类
      return parent.name
    }
  }
  return undefined
}
```

设计考虑：
- 为什么选择 CANVAS 的直接子 FRAME？这是 Figma 的常见组织方式
- 避免过深的嵌套，保持分类结构简单

### 批量导出 SVG

获取到图标节点后，需要导出 SVG 内容。

请求格式：

```typescript
const nodeIds = icons.map(icon => icon.id).join(',')

const response = await fetch(
  `https://api.figma.com/v1/images/${fileKey}?ids=${nodeIds}&format=svg`,
  {
    headers: {
      'X-Figma-Token': token
    }
  }
)

const data = await response.json()
```

返回结构：

```typescript
interface ImagesResponse {
  images: Record<string, string>  // nodeId → SVG URL
}
```

为什么不直接返回 SVG？

**临时 URL 设计**：
- Figma 返回 S3 临时 URL（有效期约 30 分钟）
- 客户端从 S3 下载实际 SVG 内容
- 分离导出和下载，降低 API 服务器压力

批量限制：
- URL 长度限制（约 2048 字符）
- 单次最多约 100 个节点
- 需要分批请求

分批实现：

```typescript
function batchArray<T>(array: T[], size: number): T[][] {
  const batches: T[][] = []
  for (let i = 0; i < array.length; i += size) {
    batches.push(array.slice(i, i + size))
  }
  return batches
}

async function exportAllIcons(fileKey: string, nodeIds: string[]): Promise<Record<string, string>> {
  const batches = batchArray(nodeIds, 100)
  const results: Record<string, string> = {}
  
  for (const batch of batches) {
    const batchResult = await exportBatch(fileKey, batch)
    Object.assign(results, batchResult)
  }
  
  return results
}
```

### 下载 SVG 内容

从临时 URL 下载 SVG：

```typescript
async function downloadSVG(url: string): Promise<string> {
  const response = await fetch(url)
  return await response.text()
}
```

并发控制：

大量图标需要并发下载，但要控制并发数避免系统资源耗尽。

```typescript
async function downloadAllSVGs(
  urls: Record<string, string>,
  concurrency: number = 10
): Promise<Record<string, string>> {
  const entries = Object.entries(urls)
  const results: Record<string, string> = {}
  
  for (let i = 0; i < entries.length; i += concurrency) {
    const batch = entries.slice(i, i + concurrency)
    const batchResults = await Promise.all(
      batch.map(async ([id, url]) => ({
        id,
        content: await downloadSVG(url)
      }))
    )
    
    for (const { id, content } of batchResults) {
      results[id] = content
    }
  }
  
  return results
}
```

## SVG 到 JSX 转换

### 核心挑战

SVG 使用 XML 语法，JSX 是 JavaScript 的扩展语法，存在不兼容：

**属性命名差异**：
```xml
<!-- SVG -->
<path stroke-width="2" fill-opacity="0.5"/>
```

```jsx
{/* JSX */}
<path strokeWidth={2} fillOpacity={0.5}/>
```

规则：kebab-case → camelCase

**命名空间属性**：
```xml
<!-- SVG -->
<use xlink:href="#icon"/>
```

```jsx
{/* JSX */}
<use xlinkHref="#icon"/>
```

规则：移除冒号，首字母大写

**样式属性**：
```xml
<!-- SVG -->
<rect style="fill: red; opacity: 0.5"/>
```

```jsx
{/* JSX */}
<rect style={{fill: 'red', opacity: 0.5}}/>
```

规则：字符串 → 对象

### 转换实现

使用 AST（抽象语法树）方式转换：

1. 解析 SVG 为 AST
2. 遍历并转换节点
3. 生成 JSX 代码

工具选择：使用 `@svgr/core` 库，专门处理 SVG 到 React 的转换。

基本用法：

```typescript
import { transform } from '@svgr/core'

async function svgToJsx(svgContent: string): Promise<string> {
  const jsxCode = await transform(
    svgContent,
    {
      plugins: ['@svgr/plugin-svgo', '@svgr/plugin-jsx'],
      svgoConfig: {
        plugins: [
          {
            name: 'removeViewBox',
            active: false  // 保留 viewBox
          }
        ]
      }
    },
    { componentName: 'Icon' }
  )
  
  return jsxCode
}
```

### 组件模板

生成的组件需要符合特定模板：

```typescript
const template = `
import React from 'react'

export interface {componentName}Props extends React.SVGProps<SVGSVGElement> {}

export const {componentName}: React.FC<{componentName}Props> = (props) => {
  return (
    {jsxElement}
  )
}

{componentName}.displayName = '{componentName}'

export default {componentName}
`
```

命名转换：

```typescript
function toComponentName(iconName: string, prefix: string = 'Icon'): string {
  // "arrow-up" → "IconArrowUp"
  return prefix + iconName
    .split(/[-_]/)
    .map(word => word.charAt(0).toUpperCase() + word.slice(1))
    .join('')
}
```

## 缓存策略

### 为什么需要缓存

图标拉取涉及大量网络请求：
1. 获取文档树（1 个请求）
2. 批量导出 URL（N 个请求，N = 图标数 / 100）
3. 下载 SVG（M 个请求，M = 图标数）

对于 500 个图标，总共约 507 个请求，耗时 20-30 秒。

如果每次运行都重新拉取，体验很差。

### 三层缓存设计

**Layer 1: TTL 缓存**

检查本地缓存时间戳，如果在 TTL（如 1 小时）内，直接使用缓存。

```typescript
interface CacheEntry {
  data: IconData[]
  timestamp: number
  version: string
}

function isCacheValid(cache: CacheEntry, ttl: number): boolean {
  const age = Date.now() - cache.timestamp
  return age < ttl
}
```

**Layer 2: 版本检查**

如果超过 TTL，请求 Figma 文件元数据，对比版本号。

```typescript
const metadata = await fetchFileMetadata(fileKey)
if (metadata.version === cache.version) {
  // 版本未变化，更新时间戳
  cache.timestamp = Date.now()
  return cache.data
}
```

版本号是 Figma 内部维护的字符串，每次文件变更都会更新。

**Layer 3: 完整拉取**

版本变化时，重新拉取所有数据。

### 增量更新

即使版本变化，也可以智能识别哪些图标变化了：

```typescript
async function incrementalUpdate(
  oldIcons: IconData[],
  newNodes: FigmaNode[]
): Promise<IconData[]> {
  const oldIconMap = new Map(oldIcons.map(icon => [icon.id, icon]))
  const result: IconData[] = []
  const toDownload: string[] = []
  
  for (const node of newNodes) {
    const old = oldIconMap.get(node.id)
    if (old && old.metadata.lastModified === node.lastModified) {
      // 未变化，复用缓存
      result.push(old)
    } else {
      // 变化或新增，需要重新下载
      toDownload.push(node.id)
    }
  }
  
  // 只下载变化的图标
  const newIcons = await downloadIcons(toDownload)
  result.push(...newIcons)
  
  return result
}
```

通过对比 `lastModified` 时间戳，精确识别变化。

### 缓存存储

使用文件系统存储缓存：

```
.picto/
└── cache/
    ├── icons-figma-{hash}.json      图标数据
    └── metadata-figma-{hash}.json   元数据
```

hash 基于配置计算，确保不同配置使用不同缓存：

```typescript
import crypto from 'crypto'

function computeCacheKey(config: SourceConfig): string {
  const input = JSON.stringify({
    type: config.type,
    url: config.url,
    // 不包含 token，避免泄露
  })
  return crypto.createHash('md5').update(input).digest('hex').slice(0, 6)
}
```

## 数据流完整过程

整合上述所有步骤：

```
1. 加载配置
   picto.config.ts → Config Object

2. 初始化插件
   Config → Plugin Manager → Source/Processor/Generator Plugins

3. 检查缓存
   Cache Manager.get() → CacheEntry | null

4. 获取图标数据 (如果缓存无效)
   4.1 请求文档树
       GET /v1/files/:key → FigmaFile
   
   4.2 遍历并提取图标节点
       traverseNode() → FigmaNode[]
   
   4.3 批量导出 SVG URL
       GET /v1/images/:key → {id: url}
   
   4.4 并发下载 SVG
       fetch(url) → SVG content

5. 处理图标数据
   5.1 SVG 优化 (Processor)
       SVGO → optimized SVG
   
   5.2 去重 (Processor)
       compare → unique icons
   
   5.3 数据增强
       add metadata

6. 生成代码 (Generator)
   6.1 SVG → JSX
       @svgr/core → JSX code
   
   6.2 生成组件文件
       template + JSX → .tsx file
   
   6.3 生成索引文件
       collect exports → index.ts

7. 更新缓存
   Cache Manager.set(data)

8. 完成
```

## 性能优化

### 并发控制

网络请求是最耗时的部分。使用并发提升速度：

```typescript
// 顺序下载：500 个图标 × 100ms = 50 秒
for (const url of urls) {
  await download(url)
}

// 并发下载：500 个图标 ÷ 10 并发 × 100ms = 5 秒
const batches = chunk(urls, 10)
for (const batch of batches) {
  await Promise.all(batch.map(download))
}
```

10 倍性能提升。

### 缓存命中率

通过合理的 TTL 和版本检查，大部分运行可以跳过网络请求：

```
首次运行：完整拉取（20 秒）
1 小时内再次运行：缓存命中（0.5 秒）
文件未变化：版本检查（2 秒）
文件变化：增量更新（5-10 秒，取决于变化量）
```

### 文件写入优化

避免不必要的文件写入：

```typescript
async function writeIfChanged(path: string, content: string) {
  if (fs.existsSync(path)) {
    const existing = fs.readFileSync(path, 'utf-8')
    if (existing === content) {
      return  // 内容未变化，跳过写入
    }
  }
  fs.writeFileSync(path, content)
}
```

减少文件变更，提升构建工具的增量编译效率。

## 核心思路总结

Picto 的实现围绕几个核心思路：

1. **分离关注点**：通过插件系统分离数据获取、处理、生成逻辑
2. **标准化数据**：统一的 IconData 格式作为插件间的接口
3. **智能缓存**：多层缓存减少不必要的网络请求
4. **增量更新**：只处理变化的部分，提升性能
5. **并发优化**：合理使用并发，平衡速度和资源

理解这些原理后，可以深入学习具体的代码实现。
