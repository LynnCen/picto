# Tutorials

This directory contains step-by-step tutorials for learning Picto from scratch.

## Learning Path

### Part 1: Understanding the Problem

**[01-pain-points.md](./01-pain-points.md)** - Why Picto Exists

Before diving into implementation, understand the real problems Picto solves:
- The design-to-code gap in modern development
- Manual icon workflow inefficiencies
- Why existing solutions fall short

### Part 2: Solution Design

**[02-solution-design.md](./02-solution-design.md)** - Core Design Decisions

How we approached solving these problems:
- Plugin architecture rationale
- Data flow design
- Configuration system design
- Caching strategy

### Part 3: Building from Scratch

**[03-project-setup.md](./03-project-setup.md)** - Project Infrastructure

Setting up a professional TypeScript monorepo:
- Monorepo structure with pnpm workspaces
- TypeScript configuration
- Build system (tsup + Turborepo)
- Testing framework (Vitest)
- Code quality tools

**[04-cli-development.md](./04-cli-development.md)** - CLI Implementation

Building the command-line interface:
- CLI framework selection (CAC)
- Command structure design
- Configuration loading
- User interaction patterns

**[05-core-engine.md](./05-core-engine.md)** - Core Engine Development

Implementing the heart of Picto:
- Engine architecture
- Plugin system implementation
- Figma API integration
- SVG transformation
- Code generation

### Part 4: Advanced Topics

**[06-advanced-topics.md](./06-advanced-topics.md)** - Going Further

Deep dives into specific areas:
- Performance optimization
- Caching implementation
- Error handling patterns
- Testing strategies

## Prerequisites

- Basic TypeScript knowledge
- Familiarity with Node.js
- Understanding of npm/pnpm package management
- Basic understanding of REST APIs

## Time Estimate

- Part 1-2: 2 hours (understanding)
- Part 3: 8-10 hours (implementation)
- Part 4: 4-6 hours (advanced)

Total: ~15-18 hours for complete understanding
