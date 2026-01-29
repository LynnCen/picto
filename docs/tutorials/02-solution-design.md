# Solution Design

This document explains the core design decisions behind Picto. Understanding *why* the system is designed this way is as important as understanding *how* it works.

## Design Goals

Before writing code, we established clear goals:

1. **Automation**: Eliminate manual steps entirely
2. **Extensibility**: Support new sources and targets without core changes
3. **Performance**: Handle large icon libraries (500+) efficiently
4. **Reliability**: Produce consistent, correct output
5. **Developer Experience**: Simple configuration, clear errors

These goals drove every architectural decision.

## Core Architecture: Plugin System

### The Problem with Monolithic Design

A naive approach would hardcode everything:

```typescript
// Bad: Monolithic design
async function pullIcons() {
  const figmaData = await fetchFigma(url, token)
  const icons = parseFigmaNodes(figmaData)
  const optimized = optimizeSVG(icons)
  const reactCode = generateReact(optimized)
  writeFiles(reactCode)
}
```

Problems:
- Adding Iconfont support requires modifying core logic
- Adding Vue support requires more modifications
- Testing becomes difficult
- Code becomes tangled

### The Plugin Solution

Instead, we separate concerns into three plugin types:

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Source    │ ──▶ │  Processor  │ ──▶ │  Generator  │
│   Plugin    │     │   Plugin    │     │   Plugin    │
└─────────────┘     └─────────────┘     └─────────────┘
     │                    │                    │
   Figma              Optimizer              React
   Iconfont           Deduplicator           Vue
   Local              ColorAnalyzer          Svelte
```

Each plugin has a single responsibility:
- **Source**: Fetch icon data from somewhere
- **Processor**: Transform/enhance icon data
- **Generator**: Output code in some format

### Plugin Interface

All plugins share a common interface:

```typescript
interface Plugin {
  name: string
  type: 'source' | 'processor' | 'generator'
}

interface SourcePlugin extends Plugin {
  type: 'source'
  fetch(config: SourceConfig): Promise<IconData[]>
}

interface ProcessorPlugin extends Plugin {
  type: 'processor'
  process(icons: IconData[]): Promise<IconData[]>
}

interface GeneratorPlugin extends Plugin {
  type: 'generator'
  generate(icons: IconData[], config: OutputConfig): Promise<void>
}
```

This design enables:
- **Composition**: Mix any source with any processor with any generator
- **Testing**: Test each plugin in isolation
- **Extension**: Add new plugins without touching existing code

## Data Model: IconData

Plugins communicate through a standardized data structure:

```typescript
interface IconData {
  id: string
  name: string
  category?: string
  content: string  // SVG content
  metadata: {
    width: number
    height: number
    source: string
    lastModified: Date
  }
}
```

Why this structure?

### Minimal but Complete

The structure contains only essential information:
- `id`: Unique identifier for caching and deduplication
- `name`: Human-readable name for file naming
- `category`: Optional grouping for organization
- `content`: The actual SVG data
- `metadata`: Information needed for processing decisions

### Source-Agnostic

Whether icons come from Figma, Iconfont, or local files, they all become `IconData`. Processors and generators don't need to know the source.

### Immutable Flow

Data flows in one direction. Each processor receives icons and returns new icons (or the same icons modified). This makes debugging straightforward—you can inspect data at any point in the pipeline.

## Configuration System

### Declarative Over Imperative

Users describe *what* they want, not *how* to get it:

```typescript
// picto.config.ts
export default {
  sources: [
    {
      type: 'figma',
      url: 'https://figma.com/file/xxx',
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

The engine figures out the "how":
1. Load Figma source plugin
2. Fetch icons using provided URL and token
3. Load React generator plugin
4. Generate components to specified directory

### Schema Validation

Configuration is validated using Zod:

```typescript
const sourceSchema = z.object({
  type: z.enum(['figma', 'iconfont', 'local']),
  name: z.string().optional(),
  // ... type-specific fields
})

const configSchema = z.object({
  sources: z.array(sourceSchema),
  outputs: z.array(outputSchema),
  cache: cacheSchema.optional(),
  // ...
})
```

Benefits:
- Invalid configurations fail fast with clear errors
- TypeScript types are inferred automatically
- Documentation is embedded in the schema

## Caching Strategy

### The Performance Problem

Fetching 500 icons from Figma:
1. Document tree request: ~500ms
2. Export URL request: ~2s (batched)
3. SVG downloads: ~10s (parallel)
4. Total: ~12-15 seconds

Acceptable for first run, but painful for repeated runs during development.

### Three-Layer Cache

We implemented a three-layer caching strategy:

**Layer 1: TTL Cache**

```typescript
const CACHE_TTL = 3600000 // 1 hour

function isCacheValid(cache: CacheEntry): boolean {
  return Date.now() - cache.timestamp < CACHE_TTL
}
```

If cache exists and is recent, skip all network requests. This handles the common case of running `picto pull` multiple times during development.

**Layer 2: Version Check**

```typescript
const metadata = await figma.getFileMetadata(fileKey)
if (metadata.version === cache.version) {
  return cache.data
}
```

If TTL expired, check Figma's file version. This is a lightweight request (~100ms) that tells us if anything changed. If version matches, use cache.

**Layer 3: Incremental Update**

```typescript
const changedIds = icons
  .filter(icon => icon.lastModified > cache.lastModified)
  .map(icon => icon.id)

const newData = await fetchIcons(changedIds)
return mergeWithCache(cache.data, newData)
```

If version changed, identify which specific icons changed and only fetch those. For a 500-icon library where 5 icons changed, this reduces download time from 10s to ~100ms.

### Cache Key Design

Cache files are keyed by configuration:

```typescript
function getCacheKey(config: SourceConfig): string {
  const hash = crypto
    .createHash('md5')
    .update(JSON.stringify({
      type: config.type,
      url: config.url
      // Note: token excluded for security
    }))
    .digest('hex')
    .slice(0, 6)
  
  return `icons-${config.type}-${hash}`
}
```

Different configurations use different caches, preventing conflicts.

## Error Handling Philosophy

### Fail Fast, Fail Clear

Errors should occur as early as possible with actionable messages:

```typescript
// Bad: Generic error
throw new Error('Failed to fetch icons')

// Good: Specific, actionable error
throw new PictoError({
  code: 'FIGMA_AUTH_FAILED',
  message: 'Figma authentication failed',
  hint: 'Check that your FIGMA_TOKEN environment variable is set correctly',
  docs: 'https://picto.dev/docs/figma-setup'
})
```

### Graceful Degradation

When possible, continue with partial results:

```typescript
const results = await Promise.allSettled(
  icons.map(icon => processIcon(icon))
)

const successful = results
  .filter(r => r.status === 'fulfilled')
  .map(r => r.value)

const failed = results
  .filter(r => r.status === 'rejected')

if (failed.length > 0) {
  logger.warn(`${failed.length} icons failed to process`)
  // Continue with successful icons
}

return successful
```

## Testing Strategy

### Unit Tests for Plugins

Each plugin is tested in isolation:

```typescript
describe('FigmaSourcePlugin', () => {
  it('parses document tree correctly', () => {
    const mockTree = createMockFigmaTree()
    const icons = plugin.parseNodes(mockTree)
    expect(icons).toHaveLength(5)
  })
})
```

### Integration Tests for Pipeline

Test the full pipeline with mock data:

```typescript
describe('Engine', () => {
  it('processes icons end-to-end', async () => {
    const engine = createEngine({
      sources: [mockSource],
      processors: [mockProcessor],
      generators: [mockGenerator]
    })
    
    await engine.run()
    
    expect(mockGenerator.generate).toHaveBeenCalledWith(
      expect.arrayContaining([
        expect.objectContaining({ name: 'arrow-up' })
      ])
    )
  })
})
```

### Snapshot Tests for Output

Verify generated code doesn't change unexpectedly:

```typescript
it('generates correct React component', async () => {
  const output = await generator.generate(mockIcons)
  expect(output).toMatchSnapshot()
})
```

## Summary

Key design decisions:

| Decision | Rationale |
|----------|-----------|
| Plugin architecture | Extensibility, testability, separation of concerns |
| Standardized IconData | Source-agnostic processing, clear data flow |
| Declarative config | User simplicity, validation, documentation |
| Three-layer cache | Performance for common cases |
| Fail-fast errors | Developer experience, debuggability |

These decisions form the foundation for implementation, covered in the next tutorials.

---

Next: [03-project-setup.md](./03-project-setup.md) - Setting up the project infrastructure
