# 快速开始

本文指导你完成第一次使用 Picto 的完整流程。

## 安装

全局安装 Picto CLI：

```bash
npm install -g @picto/cli
```

或使用 pnpm：

```bash
pnpm add -g @picto/cli
```

验证安装：

```bash
picto --version
```

## 准备工作

### 获取 Figma Token

1. 登录 Figma，访问 https://www.figma.com/settings
2. 找到 "Personal Access Tokens" 部分
3. 点击 "Generate new token"
4. 输入描述（如 "Picto CLI"）
5. 复制生成的 token

Token 格式示例：
```
figd_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

妥善保管 token，它等同于账号密码。

### 准备 Figma 文件

确保你有一个包含图标的 Figma 文件。文件 URL 格式：

```
https://www.figma.com/file/{fileKey}/{fileName}
```

例如：
```
https://www.figma.com/file/abc123def456/IconLibrary
```

其中 `abc123def456` 是 fileKey，后续配置需要。

## 初始化项目

在你的项目根目录运行：

```bash
cd your-project
picto init
```

交互式配置：

```
? Select icon source: Figma
? Figma file URL: https://www.figma.com/file/abc123def456/IconLibrary
? Figma token: figd_xxxxxxxxxxxxx
? Select output framework: React
? Output directory: src/components/icons
? Component naming: PascalCase
? Component prefix: Icon
```

生成的配置文件 `picto.config.ts`：

```typescript
import { defineConfig } from '@picto/core'

export default defineConfig({
  sources: [
    {
      type: 'figma',
      name: 'icons',
      url: 'https://www.figma.com/file/abc123def456/IconLibrary',
      token: process.env.FIGMA_TOKEN
    }
  ],
  outputs: [
    {
      type: 'react',
      dir: './src/components/icons',
      naming: {
        case: 'pascal',
        prefix: 'Icon'
      }
    }
  ],
  cache: {
    enabled: true,
    ttl: 3600000  // 1 hour
  }
})
```

注意：token 通过环境变量引用，避免泄露。

## 配置环境变量

创建 `.env` 文件：

```bash
echo "FIGMA_TOKEN=figd_xxxxxxxxxxxxx" > .env
```

确保 `.env` 在 `.gitignore` 中：

```gitignore
.env
.picto/
```

## 拉取图标

运行 pull 命令：

```bash
picto pull
```

执行过程：

```
⚙️  Loading configuration...
✓ Configuration loaded

🔗 Connecting to Figma...
✓ Connected to file: IconLibrary

📊 Analyzing icons...
✓ Found 50 icons in 5 categories

📥 Downloading SVGs...
✓ Downloaded 50/50 (100%)

⚡ Generating React components...
✓ Generated 50 components

✓ Done in 23.4s

Output:
  src/components/icons/
```

查看生成的文件：

```bash
ls src/components/icons/

IconArrowUp.tsx
IconArrowDown.tsx
IconClose.tsx
...
index.ts
types.ts
```

## 使用图标

在你的 React 组件中导入：

```typescript
import { IconArrowUp } from '@/components/icons'

function MyComponent() {
  return (
    <button>
      <IconArrowUp width={20} height={20} />
      向上
    </button>
  )
}
```

图标组件接受所有标准 SVG 属性：

```typescript
<IconArrowUp
  width={24}
  height={24}
  fill="red"
  stroke="blue"
  strokeWidth={2}
  className="icon"
  onClick={() => console.log('clicked')}
/>
```

## 更新图标

当设计师在 Figma 更新图标后，再次运行：

```bash
picto pull
```

Picto 会自动检测变化，只更新有变化的图标。

## 实时监听

使用 dev 模式实时监听 Figma 变化：

```bash
picto dev
```

Picto 会定期检查 Figma 文件，发现变化自动拉取：

```
👀 Watching Figma file...
⏰ Checking every 30 seconds

[10:00:00] Checking... No changes
[10:00:30] Checking... No changes
[10:01:00] 🔔 Changes detected!
           ✓ 2 icons added
           ✓ 3 icons updated
           ✓ Auto-pulled and generated
[10:01:30] Checking... No changes
```

适合开发阶段，保持设计和代码实时同步。

## 常见问题

### Token 无效

错误信息：
```
Error: Invalid Figma token
```

检查：
1. Token 是否正确复制
2. Token 是否已过期
3. 环境变量是否正确加载

### 找不到图标

错误信息：
```
✓ Found 0 icons
```

原因：
1. Figma 文件中没有 COMPONENT 类型的节点
2. 图标可能是 INSTANCE 而不是 COMPONENT

解决：
在 Figma 中将图标转换为 Component（Ctrl/Cmd + Alt + K）

### 生成失败

错误信息：
```
Error: Failed to generate component
```

检查：
1. SVG 内容是否有效
2. 输出目录是否有写权限
3. 组件命名是否冲突

启用调试模式查看详细信息：

```bash
DEBUG=picto:* picto pull
```

### 缓存问题

如果遇到缓存相关问题，清除缓存：

```bash
rm -rf .picto/cache
picto pull
```

## 下一步

完成快速开始后，可以：

- 学习完整的配置选项：[04-配置系统.md](./04-配置系统.md)
- 理解插件系统：[05-插件系统.md](./05-插件系统.md)
- 深入核心实现：[07-核心实现.md](./07-核心实现.md)
