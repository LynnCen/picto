# CLI Development

This tutorial covers building the command-line interface for Picto. We'll implement the CLI layer that users interact with directly.

## CLI Framework Selection

We use [CAC](https://github.com/cacjs/cac) (Command And Conquer) for CLI parsing.

Why CAC over alternatives?

| Feature | CAC | Commander | Yargs |
|---------|-----|-----------|-------|
| Bundle size | 3.6KB | 12KB | 70KB |
| TypeScript | Native | Types pkg | Types pkg |
| API style | Chainable | Chainable | Builder |
| Learning curve | Low | Low | Medium |

CAC provides everything we need with minimal overhead.

## Basic CLI Structure

`packages/cli/src/index.ts`:

```typescript
import cac from 'cac'
import { version } from '../package.json'

const cli = cac('picto')

cli
  .command('pull', 'Pull icons from configured sources')
  .option('-c, --config <path>', 'Path to config file')
  .option('-f, --force', 'Force re-download, ignore cache')
  .action(async (options) => {
    const { pull } = await import('./commands/pull')
    await pull(options)
  })

cli
  .command('init', 'Initialize Picto configuration')
  .action(async () => {
    const { init } = await import('./commands/init')
    await init()
  })

cli
  .command('dev', 'Watch for changes and auto-pull')
  .option('-i, --interval <ms>', 'Check interval in milliseconds', { default: 30000 })
  .action(async (options) => {
    const { dev } = await import('./commands/dev')
    await dev(options)
  })

cli.help()
cli.version(version)

cli.parse()
```

Key patterns:
- **Lazy imports**: Commands loaded only when needed
- **Type-safe options**: TypeScript infers option types
- **Consistent structure**: Each command in separate file

## Command Implementation

### Pull Command

`packages/cli/src/commands/pull.ts`:

```typescript
import { loadConfig, createEngine } from '@picto/core'
import { logger } from '../utils/logger'

interface PullOptions {
  config?: string
  force?: boolean
}

export async function pull(options: PullOptions): Promise<void> {
  const startTime = Date.now()
  
  try {
    // Step 1: Load configuration
    logger.info('Loading configuration...')
    const config = await loadConfig(options.config)
    
    // Step 2: Create engine
    const engine = createEngine(config)
    
    // Step 3: Execute pull
    logger.info('Pulling icons...')
    const result = await engine.pull({
      force: options.force ?? false
    })
    
    // Step 4: Report results
    const duration = ((Date.now() - startTime) / 1000).toFixed(1)
    logger.success(`Done in ${duration}s`)
    logger.info(`  Added: ${result.added}`)
    logger.info(`  Updated: ${result.updated}`)
    logger.info(`  Unchanged: ${result.unchanged}`)
    
  } catch (error) {
    handleError(error)
    process.exit(1)
  }
}

function handleError(error: unknown): void {
  if (error instanceof ConfigError) {
    logger.error('Configuration error:')
    logger.error(`  ${error.message}`)
    if (error.hint) {
      logger.info(`Hint: ${error.hint}`)
    }
  } else if (error instanceof NetworkError) {
    logger.error('Network error:')
    logger.error(`  ${error.message}`)
    logger.info('Check your internet connection and try again.')
  } else {
    logger.error('Unexpected error:')
    logger.error(`  ${error instanceof Error ? error.message : String(error)}`)
  }
}
```

### Init Command

`packages/cli/src/commands/init.ts`:

```typescript
import { existsSync, writeFileSync } from 'fs'
import { prompt } from '../utils/prompt'
import { logger } from '../utils/logger'

export async function init(): Promise<void> {
  // Check for existing config
  if (existsSync('picto.config.ts')) {
    const overwrite = await prompt.confirm('picto.config.ts already exists. Overwrite?')
    if (!overwrite) {
      logger.info('Aborted.')
      return
    }
  }
  
  // Gather information
  const sourceType = await prompt.select('Select icon source:', [
    { value: 'figma', label: 'Figma' },
    { value: 'iconfont', label: 'Iconfont' },
    { value: 'local', label: 'Local SVG files' }
  ])
  
  let sourceConfig: string
  
  if (sourceType === 'figma') {
    const url = await prompt.text('Figma file URL:')
    sourceConfig = `{
      type: 'figma',
      url: '${url}',
      token: process.env.FIGMA_TOKEN
    }`
  } else if (sourceType === 'iconfont') {
    const projectId = await prompt.text('Iconfont project ID:')
    sourceConfig = `{
      type: 'iconfont',
      projectId: '${projectId}',
      cookie: process.env.ICONFONT_COOKIE
    }`
  } else {
    const dir = await prompt.text('SVG directory:', { default: './icons' })
    sourceConfig = `{
      type: 'local',
      dir: '${dir}'
    }`
  }
  
  const outputType = await prompt.select('Select output framework:', [
    { value: 'react', label: 'React' },
    { value: 'vue', label: 'Vue' },
    { value: 'svelte', label: 'Svelte' }
  ])
  
  const outputDir = await prompt.text('Output directory:', { default: './src/icons' })
  
  const prefix = await prompt.text('Component prefix:', { default: 'Icon' })
  
  // Generate config
  const config = `import { defineConfig } from '@picto/core'

export default defineConfig({
  sources: [
    ${sourceConfig}
  ],
  outputs: [
    {
      type: '${outputType}',
      dir: '${outputDir}',
      naming: {
        case: 'pascal',
        prefix: '${prefix}'
      }
    }
  ],
  cache: {
    enabled: true,
    ttl: 3600000
  }
})
`
  
  writeFileSync('picto.config.ts', config)
  logger.success('Created picto.config.ts')
  
  // Remind about environment variables
  if (sourceType === 'figma') {
    logger.info('')
    logger.info('Remember to set FIGMA_TOKEN environment variable:')
    logger.info('  export FIGMA_TOKEN=your_token_here')
  }
}
```

### Dev Command

`packages/cli/src/commands/dev.ts`:

```typescript
import { loadConfig, createEngine } from '@picto/core'
import { logger } from '../utils/logger'

interface DevOptions {
  interval: number
}

export async function dev(options: DevOptions): Promise<void> {
  const config = await loadConfig()
  const engine = createEngine(config)
  
  logger.info(`Watching for changes (interval: ${options.interval}ms)`)
  logger.info('Press Ctrl+C to stop')
  logger.info('')
  
  let lastVersion: string | null = null
  
  const check = async () => {
    const timestamp = new Date().toLocaleTimeString()
    
    try {
      const currentVersion = await engine.getSourceVersion()
      
      if (lastVersion === null) {
        lastVersion = currentVersion
        logger.info(`[${timestamp}] Initial version: ${currentVersion.slice(0, 8)}`)
      } else if (currentVersion !== lastVersion) {
        logger.info(`[${timestamp}] Change detected!`)
        
        const result = await engine.pull({ force: false })
        
        logger.success(`  Updated ${result.added + result.updated} icons`)
        lastVersion = currentVersion
      } else {
        logger.dim(`[${timestamp}] No changes`)
      }
    } catch (error) {
      logger.error(`[${timestamp}] Error: ${error instanceof Error ? error.message : 'Unknown'}`)
    }
  }
  
  // Initial check
  await check()
  
  // Set up interval
  const intervalId = setInterval(check, options.interval)
  
  // Handle graceful shutdown
  process.on('SIGINT', () => {
    clearInterval(intervalId)
    logger.info('')
    logger.info('Stopped watching.')
    process.exit(0)
  })
}
```

## Logger Utility

`packages/cli/src/utils/logger.ts`:

```typescript
import { stdout } from 'process'

const colors = {
  reset: '\x1b[0m',
  red: '\x1b[31m',
  green: '\x1b[32m',
  yellow: '\x1b[33m',
  blue: '\x1b[34m',
  dim: '\x1b[2m'
}

function colorize(color: keyof typeof colors, text: string): string {
  if (!stdout.isTTY) return text
  return `${colors[color]}${text}${colors.reset}`
}

export const logger = {
  info(message: string): void {
    console.log(message)
  },
  
  success(message: string): void {
    console.log(colorize('green', `✓ ${message}`))
  },
  
  warn(message: string): void {
    console.log(colorize('yellow', `⚠ ${message}`))
  },
  
  error(message: string): void {
    console.error(colorize('red', `✗ ${message}`))
  },
  
  dim(message: string): void {
    console.log(colorize('dim', message))
  },
  
  // Progress indicator for long operations
  progress(current: number, total: number, label: string): void {
    const percent = Math.round((current / total) * 100)
    const bar = '█'.repeat(Math.floor(percent / 5)) + '░'.repeat(20 - Math.floor(percent / 5))
    
    if (stdout.isTTY) {
      stdout.write(`\r${bar} ${percent}% ${label}`)
      if (current === total) {
        stdout.write('\n')
      }
    } else {
      if (current === total) {
        console.log(`${label}: 100%`)
      }
    }
  }
}
```

## Prompt Utility

`packages/cli/src/utils/prompt.ts`:

```typescript
import * as readline from 'readline'

const rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout
})

export const prompt = {
  async text(question: string, options?: { default?: string }): Promise<string> {
    const defaultHint = options?.default ? ` (${options.default})` : ''
    
    return new Promise((resolve) => {
      rl.question(`${question}${defaultHint}: `, (answer) => {
        resolve(answer || options?.default || '')
      })
    })
  },
  
  async confirm(question: string): Promise<boolean> {
    return new Promise((resolve) => {
      rl.question(`${question} (y/n): `, (answer) => {
        resolve(answer.toLowerCase() === 'y')
      })
    })
  },
  
  async select<T extends string>(
    question: string,
    choices: Array<{ value: T; label: string }>
  ): Promise<T> {
    console.log(question)
    choices.forEach((choice, index) => {
      console.log(`  ${index + 1}. ${choice.label}`)
    })
    
    return new Promise((resolve) => {
      const ask = () => {
        rl.question('Enter number: ', (answer) => {
          const index = parseInt(answer, 10) - 1
          if (index >= 0 && index < choices.length) {
            resolve(choices[index].value)
          } else {
            console.log('Invalid selection, try again.')
            ask()
          }
        })
      }
      ask()
    })
  }
}
```

## Error Handling

Define custom error types for better error messages:

`packages/cli/src/errors.ts`:

```typescript
export class PictoError extends Error {
  constructor(
    message: string,
    public code: string,
    public hint?: string
  ) {
    super(message)
    this.name = 'PictoError'
  }
}

export class ConfigError extends PictoError {
  constructor(message: string, hint?: string) {
    super(message, 'CONFIG_ERROR', hint)
    this.name = 'ConfigError'
  }
}

export class NetworkError extends PictoError {
  constructor(message: string, hint?: string) {
    super(message, 'NETWORK_ERROR', hint)
    this.name = 'NetworkError'
  }
}

export class AuthError extends PictoError {
  constructor(message: string, hint?: string) {
    super(message, 'AUTH_ERROR', hint)
    this.name = 'AuthError'
  }
}
```

## Testing the CLI

Create a test file `packages/cli/src/__tests__/cli.test.ts`:

```typescript
import { describe, it, expect, vi } from 'vitest'
import { execSync } from 'child_process'

describe('CLI', () => {
  it('shows help', () => {
    const output = execSync('node ./bin/picto.js --help', {
      encoding: 'utf-8'
    })
    
    expect(output).toContain('picto')
    expect(output).toContain('pull')
    expect(output).toContain('init')
    expect(output).toContain('dev')
  })
  
  it('shows version', () => {
    const output = execSync('node ./bin/picto.js --version', {
      encoding: 'utf-8'
    })
    
    expect(output).toMatch(/\d+\.\d+\.\d+/)
  })
})
```

## Summary

The CLI layer provides:

1. **Command parsing**: CAC handles arguments and options
2. **User interaction**: Prompts for init command
3. **Progress feedback**: Logger with colors and progress bars
4. **Error handling**: Clear, actionable error messages
5. **Graceful shutdown**: Proper cleanup on Ctrl+C

The CLI is a thin layer that delegates to `@picto/core` for actual functionality. This separation keeps the CLI focused on user interaction while the core handles business logic.

---

Next: [05-core-engine.md](./05-core-engine.md) - Implementing the core engine
