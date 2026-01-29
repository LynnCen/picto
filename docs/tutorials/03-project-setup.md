# Project Setup

This tutorial walks through setting up a professional TypeScript monorepo from scratch. We'll build the same infrastructure that Picto uses.

## Why Monorepo?

Picto consists of multiple packages:
- `@picto/cli` - Command-line interface
- `@picto/core` - Core engine and plugins
- `@picto/types` - Shared TypeScript types

A monorepo structure provides:
- **Shared dependencies**: One `node_modules`, consistent versions
- **Atomic changes**: Update multiple packages in one commit
- **Simplified testing**: Test integration between packages easily
- **Single CI/CD**: One pipeline for all packages

## Directory Structure

```
picto/
├── packages/
│   ├── cli/
│   │   ├── src/
│   │   ├── package.json
│   │   └── tsconfig.json
│   ├── core/
│   │   ├── src/
│   │   ├── package.json
│   │   └── tsconfig.json
│   └── types/
│       ├── src/
│       ├── package.json
│       └── tsconfig.json
├── apps/
│   └── demo-figma-react/
├── package.json
├── pnpm-workspace.yaml
├── tsconfig.json
└── turbo.json
```

## Step 1: Initialize Workspace

Create the root directory and initialize:

```bash
mkdir picto && cd picto
pnpm init
```

Create `pnpm-workspace.yaml`:

```yaml
packages:
  - 'packages/*'
  - 'apps/*'
```

This tells pnpm which directories contain packages.

## Step 2: Root Package Configuration

Edit `package.json`:

```json
{
  "name": "picto",
  "private": true,
  "scripts": {
    "build": "turbo run build",
    "dev": "turbo run dev",
    "test": "turbo run test",
    "lint": "eslint . --ext .ts,.tsx",
    "format": "prettier --write ."
  },
  "devDependencies": {
    "@types/node": "^20.0.0",
    "typescript": "^5.0.0",
    "turbo": "^1.10.0",
    "eslint": "^8.0.0",
    "prettier": "^3.0.0",
    "vitest": "^1.0.0"
  },
  "engines": {
    "node": ">=18.0.0",
    "pnpm": ">=8.0.0"
  }
}
```

Key points:
- `private: true` prevents accidental publishing of root
- Scripts delegate to Turborepo
- Engine requirements ensure consistent environment

## Step 3: TypeScript Configuration

Create root `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "lib": ["ES2022"],
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "outDir": "dist",
    "rootDir": "src"
  }
}
```

Each package extends this with its own `tsconfig.json`:

```json
{
  "extends": "../../tsconfig.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*"]
}
```

## Step 4: Create Packages

### @picto/types

The types package defines shared interfaces:

```bash
mkdir -p packages/types/src
```

`packages/types/package.json`:

```json
{
  "name": "@picto/types",
  "version": "0.1.0",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js"
    }
  },
  "scripts": {
    "build": "tsup",
    "dev": "tsup --watch"
  },
  "devDependencies": {
    "tsup": "^8.0.0"
  }
}
```

`packages/types/src/index.ts`:

```typescript
export interface IconData {
  id: string
  name: string
  category?: string
  content: string
  metadata: {
    width: number
    height: number
    source: string
    lastModified: Date
  }
}

export interface SourceConfig {
  type: string
  name?: string
  [key: string]: unknown
}

export interface OutputConfig {
  type: string
  dir: string
  naming?: NamingConfig
}

export interface NamingConfig {
  case: 'pascal' | 'camel' | 'kebab'
  prefix?: string
  suffix?: string
}

export interface PictoConfig {
  sources: SourceConfig[]
  outputs: OutputConfig[]
  cache?: CacheConfig
}

export interface CacheConfig {
  enabled: boolean
  ttl: number
  dir?: string
}
```

### @picto/core

The core package contains the engine:

```bash
mkdir -p packages/core/src
```

`packages/core/package.json`:

```json
{
  "name": "@picto/core",
  "version": "0.1.0",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js"
    }
  },
  "scripts": {
    "build": "tsup",
    "dev": "tsup --watch",
    "test": "vitest"
  },
  "dependencies": {
    "@picto/types": "workspace:*",
    "zod": "^3.22.0"
  },
  "devDependencies": {
    "tsup": "^8.0.0",
    "vitest": "^1.0.0"
  }
}
```

Note `workspace:*` - this links to the local types package.

### @picto/cli

The CLI package provides the command-line interface:

```bash
mkdir -p packages/cli/src packages/cli/bin
```

`packages/cli/package.json`:

```json
{
  "name": "@picto/cli",
  "version": "0.1.0",
  "bin": {
    "picto": "./bin/picto.js"
  },
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "scripts": {
    "build": "tsup",
    "dev": "tsup --watch"
  },
  "dependencies": {
    "@picto/core": "workspace:*",
    "cac": "^6.7.0"
  },
  "devDependencies": {
    "tsup": "^8.0.0"
  }
}
```

`packages/cli/bin/picto.js`:

```javascript
#!/usr/bin/env node
import('../dist/index.js')
```

## Step 5: Build Configuration

Each package uses tsup for building.

`packages/core/tsup.config.ts`:

```typescript
import { defineConfig } from 'tsup'

export default defineConfig({
  entry: ['src/index.ts'],
  format: ['esm'],
  dts: true,
  clean: true,
  sourcemap: true
})
```

Why tsup?
- **Fast**: Uses esbuild under the hood
- **Simple**: Minimal configuration
- **Complete**: Handles TypeScript, bundling, and declaration files

## Step 6: Turborepo Configuration

`turbo.json`:

```json
{
  "$schema": "https://turbo.build/schema.json",
  "pipeline": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**"]
    },
    "dev": {
      "cache": false,
      "persistent": true
    },
    "test": {
      "dependsOn": ["build"],
      "outputs": []
    },
    "lint": {
      "outputs": []
    }
  }
}
```

Key configuration:
- `dependsOn: ["^build"]` - Build dependencies first
- `outputs: ["dist/**"]` - Cache build outputs
- `persistent: true` - Keep dev servers running

## Step 7: Code Quality Tools

### ESLint

`.eslintrc.js`:

```javascript
module.exports = {
  root: true,
  parser: '@typescript-eslint/parser',
  plugins: ['@typescript-eslint'],
  extends: [
    'eslint:recommended',
    'plugin:@typescript-eslint/recommended'
  ],
  env: {
    node: true,
    es2022: true
  },
  rules: {
    '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
    '@typescript-eslint/explicit-function-return-type': 'off'
  }
}
```

### Prettier

`.prettierrc`:

```json
{
  "semi": false,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5"
}
```

### Git Hooks

Install husky and lint-staged:

```bash
pnpm add -D husky lint-staged
pnpm husky install
```

`.husky/pre-commit`:

```bash
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"
pnpm lint-staged
```

`.lintstagedrc.json`:

```json
{
  "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
  "*.{json,md}": ["prettier --write"]
}
```

## Step 8: Testing Setup

`packages/core/vitest.config.ts`:

```typescript
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    globals: true,
    environment: 'node',
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html']
    }
  }
})
```

Example test file `packages/core/src/__tests__/engine.test.ts`:

```typescript
import { describe, it, expect } from 'vitest'
import { Engine } from '../engine'

describe('Engine', () => {
  it('should initialize with config', () => {
    const engine = new Engine({
      sources: [],
      outputs: []
    })
    expect(engine).toBeDefined()
  })
})
```

## Step 9: Install and Build

```bash
# Install all dependencies
pnpm install

# Build all packages (respects dependency order)
pnpm build

# Run tests
pnpm test

# Start development mode
pnpm dev
```

## Project Structure Summary

After setup, you have:

```
picto/
├── packages/
│   ├── types/          # Shared TypeScript interfaces
│   ├── core/           # Engine, plugins, utilities
│   └── cli/            # Command-line interface
├── apps/               # Demo applications
├── node_modules/       # Shared dependencies
├── package.json        # Root configuration
├── pnpm-workspace.yaml # Workspace definition
├── tsconfig.json       # Base TypeScript config
├── turbo.json          # Build orchestration
├── .eslintrc.js        # Linting rules
├── .prettierrc         # Formatting rules
└── .husky/             # Git hooks
```

This infrastructure provides:
- Type-safe development across packages
- Fast, cached builds
- Consistent code style
- Automated testing
- Pre-commit quality checks

---

Next: [04-cli-development.md](./04-cli-development.md) - Building the CLI
