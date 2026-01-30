# Picto

> Modern icon management CLI tool for design-to-code automation

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Node Version](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen.svg)](package.json)
[![pnpm](https://img.shields.io/badge/maintained%20with-pnpm-cc00ff.svg)](https://pnpm.io/)

**Picto** automates the tedious process of converting design tool icons into framework-specific components. Pull icons from Figma, Iconfont, or local SVG files, and generate type-safe React, Vue, or Web Components with a single command.

## Features

- **Multi-Source Support** - Pull icons from Figma, Iconfont, or local SVG files
- **Multi-Framework Output** - Generate React, Vue, Svelte, or Web Components
- **Type-Safe** - Full TypeScript support with auto-generated type definitions
- **Intelligent Caching** - Three-layer caching strategy for fast incremental updates
- **Plugin Architecture** - Extensible system for custom sources and generators
- **Watch Mode** - Auto-sync icons during development
- **Zero-Config** - Sensible defaults, works out of the box

## Installation

```bash
npm install -g @picto/cli
# or
pnpm add -g @picto/cli
```

## Quick Start

### 1. Initialize Configuration

```bash
picto init
```

Follow the interactive prompts to set up your configuration.

### 2. Pull Icons

```bash
picto pull
```

Icons are fetched from your configured sources and generated as components.

### 3. Use Components

```tsx
import { IconArrowUp } from './src/icons'

function App() {
  return <IconArrowUp width={24} height={24} />
}
```

## Configuration

Create `picto.config.ts` in your project root:

```typescript
import { defineConfig } from '@picto/core'

export default defineConfig({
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
      dir: './src/icons',
      naming: {
        case: 'pascal',
        prefix: 'Icon'
      }
    }
  ],
  cache: {
    enabled: true,
    ttl: 3600000
  }
})
```

## Commands

| Command | Description |
|---------|-------------|
| `picto init` | Initialize configuration interactively |
| `picto pull` | Pull icons from configured sources |
| `picto pull --force` | Force re-pull, ignoring cache |
| `picto dev` | Watch mode for auto-sync |
| `picto --help` | Show help information |

## Packages

This monorepo contains the following packages:

| Package | Description |
|---------|-------------|
| `@picto/cli` | Command-line interface |
| `@picto/core` | Core engine with plugin system |
| `@picto/types` | Shared TypeScript type definitions |

## Documentation

- [Getting Started](./docs/getting-started.md) - Installation and first use
- [Core Concepts](./docs/concepts.md) - Architecture and design principles
- [How It Works](./docs/how-it-works.md) - Technical implementation details
- [Tutorials](./docs/tutorials/README.md) - In-depth learning guide

## Development

### Prerequisites

- Node.js >= 18.0.0
- pnpm >= 8.0.0

### Setup

```bash
# Clone the repository
git clone https://github.com/user/picto.git
cd picto

# Install dependencies
pnpm install

# Build all packages
pnpm build

# Run tests
pnpm test
```

### Scripts

```bash
pnpm build          # Build all packages
pnpm dev            # Watch mode for development
pnpm test           # Run tests
pnpm lint           # Lint code
pnpm format         # Format code
pnpm clean          # Clean build artifacts
```

### Working with Packages

```bash
# Build specific package
pnpm --filter @picto/core build

# Test specific package
pnpm --filter @picto/cli test

# Dev mode for specific package
pnpm --filter @picto/core dev
```

## Contributing

Contributions are welcome! Please read our [Contributing Guide](./CONTRIBUTING.md) before submitting a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

MIT © Picto Team

## Acknowledgments

- Inspired by [gdicon-cli](https://github.com/guowenjian90/gdicon-cli)
- Built with [tsup](https://github.com/egoist/tsup), [Turborepo](https://turbo.build/), and [Vitest](https://vitest.dev/)
