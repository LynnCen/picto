# Core Engine Development

This tutorial covers the heart of Picto: the core engine that orchestrates plugins, manages data flow, and handles caching.

## Engine Architecture

The engine is the central coordinator:

```
                    ┌─────────────────┐
                    │     Engine      │
                    │                 │
                    │  ┌───────────┐  │
     Config ───────▶│  │  Plugin   │  │
                    │  │  Manager  │  │
                    │  └───────────┘  │
                    │        │        │
                    │        ▼        │
                    │  ┌───────────┐  │
                    │  │   Cache   │  │
                    │  │  Manager  │  │
                    │  └───────────┘  │
                    │        │        │
                    └────────┼────────┘
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
         ┌────────┐    ┌──────────┐   ┌───────────┐
         │ Source │    │Processor │   │ Generator │
         │ Plugin │    │  Plugin  │   │  Plugin   │
         └────────┘    └──────────┘   └───────────┘
```

## Engine Implementation

`packages/core/src/engine/index.ts`:

```typescript
import { PictoConfig, IconData } from '@picto/types'
import { PluginManager } from '../plugins/manager'
import { CacheManager } from '../cache/manager'
import { loadConfig } from '../config/loader'

export interface PullOptions {
  force?: boolean
}

export interface PullResult {
  added: number
  updated: number
  unchanged: number
  icons: IconData[]
}

export class Engine {
  private pluginManager: PluginManager
  private cacheManager: CacheManager
  private config: PictoConfig
  
  constructor(config: PictoConfig) {
    this.config = config
    this.pluginManager = new PluginManager()
    this.cacheManager = new CacheManager(config.cache)
    
    this.registerBuiltinPlugins()
  }
  
  private registerBuiltinPlugins(): void {
    // Register source plugins
    this.pluginManager.register(new FigmaSourcePlugin())
    this.pluginManager.register(new IconfontSourcePlugin())
    this.pluginManager.register(new LocalSourcePlugin())
    
    // Register processor plugins
    this.pluginManager.register(new OptimizerPlugin())
    this.pluginManager.register(new DeduplicatorPlugin())
    
    // Register generator plugins
    this.pluginManager.register(new ReactGeneratorPlugin())
    this.pluginManager.register(new VueGeneratorPlugin())
  }
  
  async pull(options: PullOptions = {}): Promise<PullResult> {
    const { force = false } = options
    
    // Step 1: Check cache
    if (!force && this.config.cache?.enabled) {
      const cached = await this.tryLoadFromCache()
      if (cached) {
        return {
          added: 0,
          updated: 0,
          unchanged: cached.length,
          icons: cached
        }
      }
    }
    
    // Step 2: Fetch from sources
    let icons: IconData[] = []
    for (const sourceConfig of this.config.sources) {
      const plugin = this.pluginManager.getSource(sourceConfig.type)
      const sourceIcons = await plugin.fetch(sourceConfig)
      icons = icons.concat(sourceIcons)
    }
    
    // Step 3: Process icons
    const processors = this.pluginManager.getProcessors()
    for (const processor of processors) {
      icons = await processor.process(icons)
    }
    
    // Step 4: Generate output
    for (const outputConfig of this.config.outputs) {
      const generator = this.pluginManager.getGenerator(outputConfig.type)
      await generator.generate(icons, outputConfig)
    }
    
    // Step 5: Update cache
    await this.cacheManager.set(icons)
    
    // Step 6: Calculate diff
    const diff = await this.calculateDiff(icons)
    
    return {
      ...diff,
      icons
    }
  }
  
  private async tryLoadFromCache(): Promise<IconData[] | null> {
    const cacheAge = await this.cacheManager.getCacheAge()
    
    // Layer 1: TTL check
    if (cacheAge !== null && cacheAge < (this.config.cache?.ttl ?? 3600000)) {
      return await this.cacheManager.get()
    }
    
    // Layer 2: Version check
    const cachedVersion = await this.cacheManager.getVersion()
    const currentVersion = await this.getSourceVersion()
    
    if (cachedVersion === currentVersion) {
      // Update timestamp, return cached data
      await this.cacheManager.touch()
      return await this.cacheManager.get()
    }
    
    return null
  }
  
  async getSourceVersion(): Promise<string> {
    // Get version from primary source
    const primarySource = this.config.sources[0]
    const plugin = this.pluginManager.getSource(primarySource.type)
    return await plugin.getVersion(primarySource)
  }
  
  private async calculateDiff(icons: IconData[]): Promise<{
    added: number
    updated: number
    unchanged: number
  }> {
    const cached = await this.cacheManager.get()
    if (!cached) {
      return { added: icons.length, updated: 0, unchanged: 0 }
    }
    
    const cachedMap = new Map(cached.map(i => [i.id, i]))
    let added = 0, updated = 0, unchanged = 0
    
    for (const icon of icons) {
      const cachedIcon = cachedMap.get(icon.id)
      if (!cachedIcon) {
        added++
      } else if (cachedIcon.content !== icon.content) {
        updated++
      } else {
        unchanged++
      }
    }
    
    return { added, updated, unchanged }
  }
}

export function createEngine(config: PictoConfig): Engine {
  return new Engine(config)
}
```

## Plugin Manager

`packages/core/src/plugins/manager.ts`:

```typescript
import { SourcePlugin, ProcessorPlugin, GeneratorPlugin } from './types'

export class PluginManager {
  private sources = new Map<string, SourcePlugin>()
  private processors: ProcessorPlugin[] = []
  private generators = new Map<string, GeneratorPlugin>()
  
  register(plugin: SourcePlugin | ProcessorPlugin | GeneratorPlugin): void {
    switch (plugin.type) {
      case 'source':
        this.sources.set(plugin.name, plugin)
        break
      case 'processor':
        this.processors.push(plugin)
        break
      case 'generator':
        this.generators.set(plugin.name, plugin)
        break
    }
  }
  
  getSource(name: string): SourcePlugin {
    const plugin = this.sources.get(name)
    if (!plugin) {
      throw new Error(`Source plugin not found: ${name}`)
    }
    return plugin
  }
  
  getProcessors(): ProcessorPlugin[] {
    return this.processors
  }
  
  getGenerator(name: string): GeneratorPlugin {
    const plugin = this.generators.get(name)
    if (!plugin) {
      throw new Error(`Generator plugin not found: ${name}`)
    }
    return plugin
  }
}
```

## Figma Source Plugin

`packages/core/src/sources/figma/plugin.ts`:

```typescript
import { SourcePlugin, IconData, SourceConfig } from '@picto/types'
import { FigmaClient } from './client'
import { parseNodes } from './parser'

interface FigmaSourceConfig extends SourceConfig {
  type: 'figma'
  url: string
  token: string
  filters?: {
    categories?: string[]
  }
}

export class FigmaSourcePlugin implements SourcePlugin {
  name = 'figma'
  type = 'source' as const
  
  private client: FigmaClient | null = null
  
  async fetch(config: FigmaSourceConfig): Promise<IconData[]> {
    this.client = new FigmaClient(config.token)
    const fileKey = this.extractFileKey(config.url)
    
    // Get document tree
    const file = await this.client.getFile(fileKey)
    
    // Parse nodes to find icons
    const nodes = parseNodes(file.document, config.filters)
    
    // Export SVGs
    const nodeIds = nodes.map(n => n.id)
    const svgUrls = await this.client.exportSVG(fileKey, nodeIds)
    
    // Download SVG content
    const icons: IconData[] = await Promise.all(
      nodes.map(async (node) => {
        const url = svgUrls[node.id]
        const content = await this.client!.downloadSVG(url)
        
        return {
          id: node.id,
          name: node.name,
          category: node.category,
          content,
          metadata: {
            width: node.width,
            height: node.height,
            source: 'figma',
            lastModified: new Date(file.lastModified)
          }
        }
      })
    )
    
    return icons
  }
  
  async getVersion(config: FigmaSourceConfig): Promise<string> {
    this.client = this.client ?? new FigmaClient(config.token)
    const fileKey = this.extractFileKey(config.url)
    const metadata = await this.client.getFileMetadata(fileKey)
    return metadata.version
  }
  
  private extractFileKey(url: string): string {
    const match = url.match(/figma\.com\/file\/([^\/]+)/)
    if (!match) {
      throw new Error('Invalid Figma URL')
    }
    return match[1]
  }
}
```

## Figma Client

`packages/core/src/sources/figma/client.ts`:

```typescript
const FIGMA_API = 'https://api.figma.com/v1'

export class FigmaClient {
  constructor(private token: string) {}
  
  async getFile(fileKey: string): Promise<FigmaFile> {
    const response = await fetch(`${FIGMA_API}/files/${fileKey}`, {
      headers: { 'X-Figma-Token': this.token }
    })
    
    if (!response.ok) {
      if (response.status === 403) {
        throw new AuthError('Invalid Figma token')
      }
      throw new NetworkError(`Figma API error: ${response.status}`)
    }
    
    return response.json()
  }
  
  async getFileMetadata(fileKey: string): Promise<{ version: string }> {
    const response = await fetch(`${FIGMA_API}/files/${fileKey}?depth=1`, {
      headers: { 'X-Figma-Token': this.token }
    })
    
    const data = await response.json()
    return { version: data.version }
  }
  
  async exportSVG(fileKey: string, nodeIds: string[]): Promise<Record<string, string>> {
    // Batch requests to avoid URL length limits
    const batches = this.batchArray(nodeIds, 100)
    const results: Record<string, string> = {}
    
    for (const batch of batches) {
      const ids = batch.join(',')
      const response = await fetch(
        `${FIGMA_API}/images/${fileKey}?ids=${ids}&format=svg`,
        { headers: { 'X-Figma-Token': this.token } }
      )
      
      const data = await response.json()
      Object.assign(results, data.images)
    }
    
    return results
  }
  
  async downloadSVG(url: string): Promise<string> {
    const response = await fetch(url)
    return response.text()
  }
  
  private batchArray<T>(array: T[], size: number): T[][] {
    const batches: T[][] = []
    for (let i = 0; i < array.length; i += size) {
      batches.push(array.slice(i, i + size))
    }
    return batches
  }
}
```

## Figma Parser

`packages/core/src/sources/figma/parser.ts`:

```typescript
interface FigmaNode {
  id: string
  name: string
  type: string
  children?: FigmaNode[]
}

interface ParsedNode {
  id: string
  name: string
  category?: string
  width: number
  height: number
}

interface Filters {
  categories?: string[]
}

export function parseNodes(
  document: FigmaNode,
  filters?: Filters
): ParsedNode[] {
  const icons: ParsedNode[] = []
  
  traverseNode(document, (node, parents) => {
    // Only process COMPONENT nodes (icons)
    if (node.type !== 'COMPONENT') return
    
    // Extract category from parent FRAME
    const category = extractCategory(parents)
    
    // Apply category filter
    if (filters?.categories?.length) {
      if (!category || !filters.categories.includes(category)) {
        return
      }
    }
    
    icons.push({
      id: node.id,
      name: node.name,
      category,
      width: (node as any).absoluteBoundingBox?.width ?? 24,
      height: (node as any).absoluteBoundingBox?.height ?? 24
    })
  })
  
  return icons
}

function traverseNode(
  node: FigmaNode,
  callback: (node: FigmaNode, parents: FigmaNode[]) => void,
  parents: FigmaNode[] = []
): void {
  callback(node, parents)
  
  if (node.children) {
    for (const child of node.children) {
      traverseNode(child, callback, [...parents, node])
    }
  }
}

function extractCategory(parents: FigmaNode[]): string | undefined {
  // Find FRAME that is direct child of CANVAS
  for (let i = parents.length - 1; i >= 0; i--) {
    const node = parents[i]
    const parent = parents[i - 1]
    
    if (node.type === 'FRAME' && parent?.type === 'CANVAS') {
      return node.name
    }
  }
  
  return undefined
}
```

## React Generator

`packages/core/src/generators/react/plugin.ts`:

```typescript
import { GeneratorPlugin, IconData, OutputConfig } from '@picto/types'
import { writeFileSync, mkdirSync } from 'fs'
import { join } from 'path'
import { transformSvgToJsx } from './transformer'
import { toComponentName } from '../utils/naming'

export class ReactGeneratorPlugin implements GeneratorPlugin {
  name = 'react'
  type = 'generator' as const
  
  async generate(icons: IconData[], config: OutputConfig): Promise<void> {
    // Ensure output directory exists
    mkdirSync(config.dir, { recursive: true })
    
    const exports: string[] = []
    
    for (const icon of icons) {
      const componentName = toComponentName(icon.name, config.naming)
      const jsx = await transformSvgToJsx(icon.content)
      
      const code = this.generateComponent(componentName, jsx)
      const filename = `${componentName}.tsx`
      
      writeFileSync(join(config.dir, filename), code)
      exports.push(`export { ${componentName} } from './${componentName}'`)
    }
    
    // Generate index file
    const indexContent = exports.join('\n') + '\n'
    writeFileSync(join(config.dir, 'index.ts'), indexContent)
    
    // Generate types file
    const typesContent = this.generateTypes()
    writeFileSync(join(config.dir, 'types.ts'), typesContent)
  }
  
  private generateComponent(name: string, jsx: string): string {
    return `import React from 'react'

export interface ${name}Props extends React.SVGProps<SVGSVGElement> {}

export const ${name}: React.FC<${name}Props> = (props) => {
  return (
    ${jsx}
  )
}

${name}.displayName = '${name}'

export default ${name}
`
  }
  
  private generateTypes(): string {
    return `import React from 'react'

export type IconProps = React.SVGProps<SVGSVGElement>
`
  }
}
```

## SVG to JSX Transformer

`packages/core/src/generators/react/transformer.ts`:

```typescript
// Attribute mapping: SVG -> JSX
const attributeMap: Record<string, string> = {
  'stroke-width': 'strokeWidth',
  'stroke-linecap': 'strokeLinecap',
  'stroke-linejoin': 'strokeLinejoin',
  'fill-opacity': 'fillOpacity',
  'stroke-opacity': 'strokeOpacity',
  'clip-path': 'clipPath',
  'fill-rule': 'fillRule',
  'clip-rule': 'clipRule',
  'xlink:href': 'xlinkHref',
  'xmlns:xlink': 'xmlnsXlink',
  'class': 'className'
}

export async function transformSvgToJsx(svg: string): Promise<string> {
  let jsx = svg
  
  // Remove XML declaration
  jsx = jsx.replace(/<\?xml[^>]*\?>/g, '')
  
  // Remove comments
  jsx = jsx.replace(/<!--[\s\S]*?-->/g, '')
  
  // Remove Figma-specific attributes
  jsx = jsx.replace(/\s*data-figma-[^=]*="[^"]*"/g, '')
  
  // Convert attributes
  for (const [svgAttr, jsxAttr] of Object.entries(attributeMap)) {
    const regex = new RegExp(`\\b${svgAttr}=`, 'g')
    jsx = jsx.replace(regex, `${jsxAttr}=`)
  }
  
  // Add props spread to root svg element
  jsx = jsx.replace(/<svg([^>]*)>/, '<svg$1 {...props}>')
  
  return jsx.trim()
}
```

## Cache Manager

`packages/core/src/cache/manager.ts`:

```typescript
import { IconData, CacheConfig } from '@picto/types'
import { existsSync, readFileSync, writeFileSync, mkdirSync, statSync } from 'fs'
import { join } from 'path'
import crypto from 'crypto'

interface CacheEntry {
  version: string
  timestamp: number
  icons: IconData[]
}

export class CacheManager {
  private cacheDir: string
  private cacheKey: string
  
  constructor(config?: CacheConfig) {
    this.cacheDir = config?.dir ?? '.picto/cache'
    this.cacheKey = 'icons'
    
    mkdirSync(this.cacheDir, { recursive: true })
  }
  
  private get cachePath(): string {
    return join(this.cacheDir, `${this.cacheKey}.json`)
  }
  
  async get(): Promise<IconData[] | null> {
    if (!existsSync(this.cachePath)) {
      return null
    }
    
    try {
      const content = readFileSync(this.cachePath, 'utf-8')
      const entry: CacheEntry = JSON.parse(content)
      return entry.icons
    } catch {
      return null
    }
  }
  
  async set(icons: IconData[], version?: string): Promise<void> {
    const entry: CacheEntry = {
      version: version ?? '',
      timestamp: Date.now(),
      icons
    }
    
    writeFileSync(this.cachePath, JSON.stringify(entry, null, 2))
  }
  
  async getCacheAge(): Promise<number | null> {
    if (!existsSync(this.cachePath)) {
      return null
    }
    
    try {
      const content = readFileSync(this.cachePath, 'utf-8')
      const entry: CacheEntry = JSON.parse(content)
      return Date.now() - entry.timestamp
    } catch {
      return null
    }
  }
  
  async getVersion(): Promise<string | null> {
    if (!existsSync(this.cachePath)) {
      return null
    }
    
    try {
      const content = readFileSync(this.cachePath, 'utf-8')
      const entry: CacheEntry = JSON.parse(content)
      return entry.version
    } catch {
      return null
    }
  }
  
  async touch(): Promise<void> {
    const icons = await this.get()
    const version = await this.getVersion()
    if (icons) {
      await this.set(icons, version ?? undefined)
    }
  }
  
  async clear(): Promise<void> {
    if (existsSync(this.cachePath)) {
      const fs = await import('fs/promises')
      await fs.unlink(this.cachePath)
    }
  }
}
```

## Summary

The core engine consists of:

1. **Engine**: Orchestrates the entire process
2. **Plugin Manager**: Registers and retrieves plugins
3. **Source Plugins**: Fetch icons from various sources
4. **Processor Plugins**: Transform and enhance icon data
5. **Generator Plugins**: Output code in various formats
6. **Cache Manager**: Handle caching for performance

Key design principles:
- Single responsibility for each component
- Standardized data flow through IconData
- Three-layer caching for performance
- Extensibility through plugin system

---

Next: [06-advanced-topics.md](./06-advanced-topics.md) - Performance optimization and advanced patterns
