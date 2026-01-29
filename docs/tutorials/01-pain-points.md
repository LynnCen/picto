# Why Picto Exists

This document explains the real-world problems that motivated Picto's creation. Understanding these problems is essential before diving into implementation details.

## The Design-to-Code Gap

Modern product development separates design and engineering. Designers work in tools like Figma, while developers write code in IDEs. This separation creates a fundamental challenge: **how do design assets flow into code?**

For icons specifically, this gap manifests as a tedious manual process.

## The Manual Icon Workflow

Consider a typical scenario: a designer maintains an icon library in Figma with 200 icons. A developer needs to use these icons in a React application.

### Step 1: Export from Figma

The developer must:
1. Open the Figma file
2. Navigate to each icon
3. Select the icon
4. Right-click → Export → SVG
5. Choose export location
6. Rename if needed (Figma's default names may not match code conventions)

For 200 icons, this takes approximately 30-40 minutes of repetitive clicking.

### Step 2: Clean the SVG

Figma exports contain unnecessary metadata:

```xml
<svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
  <g id="icon/arrow-up" data-figma-node-id="615:325">
    <path d="M12 4L12 20M12 4L6 10M12 4L18 10" stroke="#333333" stroke-width="2"/>
  </g>
</svg>
```

Issues to fix:
- Remove `data-figma-*` attributes
- Remove unnecessary `<g>` wrappers
- Optimize path data
- Standardize color values

Manual cleanup for 200 files takes another 20-30 minutes.

### Step 3: Convert to React Components

SVG syntax differs from JSX:

```xml
<!-- SVG -->
<path stroke-width="2" fill-opacity="0.5"/>
```

```jsx
// JSX
<path strokeWidth={2} fillOpacity={0.5}/>
```

Each icon needs:
1. Create a new `.tsx` file
2. Convert SVG attributes to JSX (kebab-case → camelCase)
3. Wrap in a React component
4. Add TypeScript types
5. Export from index file

For 200 icons, this takes 1-2 hours.

### Step 4: Maintain Over Time

Icons change. Designers add new icons, modify existing ones, remove deprecated ones. Each change requires repeating the entire process.

If icons update twice per month, the annual time cost is:

```
(40 min export + 30 min clean + 90 min convert) × 24 updates = 64 hours/year
```

That's **8 full working days** spent on mechanical, error-prone work.

## Why Existing Solutions Fall Short

### Icon Fonts

Icon fonts (like Font Awesome) convert icons to font glyphs.

Advantages:
- Good browser compatibility
- Simple to use (`<i class="fa-arrow-up">`)

Problems:
- **Single color only**: Cannot have multi-colored icons
- **No CSS styling**: Cannot apply gradients, complex fills
- **Full bundle**: Must load entire font even if using few icons
- **Accessibility**: Screen readers struggle with icon fonts
- **Blurry rendering**: Sub-pixel rendering issues on some displays

### SVG Sprites

SVG sprites combine icons into a single file:

```xml
<svg style="display:none">
  <symbol id="arrow-up" viewBox="0 0 24 24">...</symbol>
  <symbol id="arrow-down" viewBox="0 0 24 24">...</symbol>
</svg>
```

Usage:
```html
<svg><use href="#arrow-up"/></svg>
```

Advantages:
- Multi-color support
- Single HTTP request

Problems:
- **Manual maintenance**: Must manually update sprite file
- **No tree-shaking**: Entire sprite loads even if using one icon
- **Build complexity**: Requires build step to generate sprite
- **No type safety**: No TypeScript support

### Existing CLI Tools

Some tools automate parts of this workflow, but typically:
- Support only one design tool (Figma OR Iconfont, not both)
- Generate only one framework (React OR Vue, not both)
- Lack intelligent caching (re-download everything each time)
- No incremental updates
- Limited customization

## What Picto Does Differently

Picto addresses each pain point:

### 1. Direct Design Tool Integration

```bash
picto pull
```

One command fetches icons directly from Figma via API. No manual export.

### 2. Automatic Transformation

SVG → JSX conversion happens automatically:
- Attribute name conversion
- Component wrapping
- TypeScript types generation
- Index file maintenance

### 3. Multi-Source, Multi-Target

Single configuration supports:
- Multiple sources: Figma, Iconfont, local SVG
- Multiple outputs: React, Vue, Svelte, Web Components

### 4. Intelligent Caching

Three-layer caching strategy:
1. **TTL cache**: Skip network if recently fetched
2. **Version check**: Compare Figma file version
3. **Incremental update**: Only process changed icons

Result: Subsequent runs complete in seconds, not minutes.

### 5. Type Safety

Generated components include full TypeScript definitions:

```typescript
export interface IconArrowUpProps extends React.SVGProps<SVGSVGElement> {}

export const IconArrowUp: React.FC<IconArrowUpProps> = (props) => {
  return <svg {...props}>...</svg>
}
```

IDE autocompletion and type checking work out of the box.

## The Core Insight

The fundamental insight behind Picto:

> **Icon management is a data transformation problem, not a manual task.**

Input: Design tool data (Figma API response)
Output: Framework-specific code (React components)

This transformation is:
- **Deterministic**: Same input always produces same output
- **Automatable**: No human judgment required
- **Repeatable**: Must run frequently as designs change

Any deterministic, automatable, repeatable task should be handled by software, not humans.

## Summary

| Problem | Traditional | Picto |
|---------|-------------|-------|
| Export icons | Manual clicking | API automation |
| Clean SVG | Manual editing | Automatic optimization |
| Convert to components | Manual coding | Code generation |
| Update icons | Repeat everything | Incremental update |
| Multiple frameworks | Maintain separately | Single source of truth |
| Type safety | Manual types | Auto-generated |

Understanding these problems provides context for the design decisions covered in the next tutorial.

---

Next: [02-solution-design.md](./02-solution-design.md) - How Picto solves these problems
