# CLI 开发

## 终端的本质

在实现 CLI 之前，先理解我们的运行环境：**终端**（Terminal）。

### TTY 的历史

TTY 是 Teletypewriter 的缩写——电传打字机。

1960 年代，人们通过电传打字机与计算机交互。打字机有键盘（输入）和打印头（输出）。你敲键盘，计算机收到；计算机回复，打字机打印出来。

虽然物理设备早已消失，但这个**输入-处理-输出**的模型保留了下来。现代终端模拟器（Terminal Emulator）就是在模拟这个模型。

### stdin、stdout、stderr

每个进程有三个标准流：

- **stdin**（标准输入）：进程从这里读取输入
- **stdout**（标准输出）：进程往这里写正常输出
- **stderr**（标准错误）：进程往这里写错误信息

```typescript
// 读取输入
process.stdin.on('data', (data) => {
  console.log('你输入了:', data.toString())
})

// 正常输出
process.stdout.write('Hello\n')

// 错误输出
process.stderr.write('Error!\n')
```

为什么要分 stdout 和 stderr？

因为它们可以**分别重定向**：

```bash
picto pull > output.log 2> error.log
```

正常输出写到 output.log，错误写到 error.log。如果混在一起，就没法分开处理了。

### TTY vs 非 TTY

当你在终端里直接运行命令，stdin/stdout 连接到终端，这叫 **TTY 模式**。

当输出被重定向到文件或管道，就不是 TTY 了：

```bash
picto pull              # TTY 模式
picto pull > log.txt    # 非 TTY 模式
picto pull | grep icon  # 非 TTY 模式
```

为什么要区分？

因为某些功能**只在 TTY 下有意义**：
- 彩色输出
- 进度条覆盖
- 光标移动

非 TTY 下这些都不行。`\r` 覆盖当前行？文件里就是多了一行。彩色代码？变成乱码。

所以代码里要检测：

```typescript
if (process.stdout.isTTY) {
  // 可以用彩色、进度条
  } else {
  // 只用纯文本
}
```

## ANSI 转义码

终端里的彩色、粗体、光标移动是怎么实现的？

### 控制序列

终端通过**转义序列**（Escape Sequence）解释特殊指令。

格式：`ESC[` + 参数 + 命令

ESC 是转义字符，ASCII 码 27，写作 `\x1b` 或 `\033`。

### 颜色代码

```typescript
// 红色文字
console.log('\x1b[31m红色\x1b[0m')

// 绿色文字
console.log('\x1b[32m绿色\x1b[0m')

// 黄色背景
console.log('\x1b[43m黄色背景\x1b[0m')
```

分解：
- `\x1b[31m`：设置前景色为红色（31）
- `\x1b[0m`：重置所有样式

常用颜色码：
| 代码 | 颜色 |
|------|------|
| 30 | 黑 |
| 31 | 红 |
| 32 | 绿 |
| 33 | 黄 |
| 34 | 蓝 |
| 35 | 紫 |
| 36 | 青 |
| 37 | 白 |

### 光标控制

```typescript
// 移动光标到行首
process.stdout.write('\r')

// 清除当前行
process.stdout.write('\x1b[2K')

// 上移一行
process.stdout.write('\x1b[1A')
```

进度条就是用 `\r` 实现的——回到行首，覆盖之前的内容：

```typescript
for (let i = 0; i <= 100; i++) {
  process.stdout.write(`\r进度: ${i}%`)
  await sleep(50)
}
```

每次 `\r` 回到行首，然后写新的百分比，视觉上就是数字在变化。

### 兼容性处理

不是所有终端都支持所有转义码。Windows 的 cmd.exe 支持有限（PowerShell 好一些）。

稳妥的做法是：
1. 检测 TTY
2. 检测终端类型（环境变量 `TERM`）
3. 降级到纯文本

或者用库（如 `chalk`）帮你处理兼容性。

## 进程信号

### 什么是信号

信号是操作系统向进程发送的**异步通知**。

当你按 Ctrl+C，操作系统向进程发送 **SIGINT**（Interrupt）信号。
当你关闭终端窗口，进程收到 **SIGHUP**（Hangup）信号。
当你用 `kill` 命令，进程收到 **SIGTERM**（Terminate）信号。

### 默认行为

进程收到信号后的默认行为：
- SIGINT：终止进程
- SIGTERM：终止进程
- SIGHUP：终止进程
- SIGKILL：强制终止（不可捕获）

### 自定义处理

可以捕获信号，执行自定义逻辑：

```typescript
  process.on('SIGINT', () => {
  console.log('\n收到中断信号，正在清理...')
  cleanup()
    process.exit(0)
  })
```

为什么要自定义处理？

**优雅退出**。假设程序正在写文件，直接终止可能写到一半，文件损坏。捕获信号后可以：
1. 完成当前操作
2. 清理临时文件
3. 关闭网络连接
4. 然后退出

用户体验也更好——不是突然没了，而是有个"正在停止..."的反馈。

### 不可捕获的信号

SIGKILL 和 SIGSTOP 不能被捕获或忽略。

`kill -9` 发送的就是 SIGKILL。这是"最后手段"——当进程不响应其他信号时使用。

所以正常情况下，应该先发 SIGTERM，给进程机会清理。进程不响应再用 SIGKILL。

## 命令设计原则

### 从用户场景出发

不要先想"我要实现什么功能"，而是想"用户要完成什么任务"。

用户场景：
1. 第一次用，需要配置 → `init` 命令
2. 同步图标 → `pull` 命令
3. 开发时自动同步 → `dev` 命令

每个命令对应一个用户任务，不多不少。

### 默认值的智慧

好的 CLI 应该**开箱即用**。

```bash
# 不好：必须指定所有参数
picto pull --config ./picto.config.ts --output ./src/icons --format react

# 好：合理的默认值
picto pull
```

默认值的选择原则：
- **最常见的用法**：80% 的用户会怎么用？
- **最安全的选项**：不会造成破坏
- **可发现的**：帮助信息里说明默认值是什么

### 选项命名

**长选项**用完整单词，**短选项**用首字母：

```
-c, --config    配置文件
-f, --force     强制执行
-o, --output    输出目录
```

为什么要两种？
- 长选项：自解释，脚本里用，可读性好
- 短选项：交互时少打字

### 互斥选项

有些选项不能同时使用：

```
--verbose    详细输出
--quiet      静默模式
```

这两个互斥。如果用户同时指定，怎么办？

**报错**。不要猜测用户意图。

```
错误: --verbose 和 --quiet 不能同时使用
```

## 错误信息的设计

### 错误信息的四个要素

一个好的错误信息应该包含：

1. **发生了什么**：简洁描述问题
2. **在哪发生**：文件、行号、位置
3. **为什么发生**：可能的原因
4. **怎么解决**：具体的操作步骤

```
✗ 配置文件解析失败

  位置: picto.config.ts:15:3
  原因: 'sources' 应该是数组，但得到了对象

  修复方法:
    sources: { type: 'figma' }    ← 错误
    sources: [{ type: 'figma' }]  ← 正确

  文档: https://picto.dev/docs/config
```

### 避免技术黑话

```
// 不好
Error: ENOENT: no such file or directory, open '/path/to/file'

// 好
✗ 找不到配置文件

  检查的位置: /path/to/file
  
  解决方法: 运行 picto init 创建配置文件
```

ENOENT 是系统错误码，对普通用户毫无意义。转换成人话。

### 错误码的价值

虽然不显示给用户，但错误码对**自动化**有价值：

```typescript
class PictoError extends Error {
  code: string  // 'CONFIG_NOT_FOUND', 'AUTH_FAILED', etc.
}
```

CI/CD 脚本可以根据错误码决定下一步：
- `AUTH_FAILED`：重新获取 token
- `NETWORK_ERROR`：等待重试
- `CONFIG_INVALID`：停止流水线，需要人工介入

## 输出设计

### 信息层级

不是所有输出都同等重要：

```
✓ 完成               ← 重要：用户必须看到
  新增: 5            ← 次要：用户可能关心
  详细日志...        ← 调试：正常情况不需要
```

用**缩进**、**颜色**、**图标**区分层级。

### 详细程度控制

提供 `--verbose` 和 `--quiet` 选项：

```
picto pull             # 正常输出
picto pull --verbose   # 详细输出（含调试信息）
picto pull --quiet     # 静默（只输出错误）
```

日志库（如 `debug`）支持通过环境变量控制：

```bash
DEBUG=picto:* picto pull   # 开启所有 picto 相关调试日志
DEBUG=picto:figma picto pull  # 只开启 Figma 相关
```

### 机器可读输出

有时输出是给程序读的，不是给人读的：

```bash
picto pull --json
```

输出结构化 JSON：

```json
{
  "success": true,
  "added": 5,
  "updated": 3,
  "unchanged": 192,
  "duration": 3.2
}
```

脚本可以解析这个 JSON，做后续处理。

## CLI 框架的选择

### 为什么用框架

解析命令行参数看起来简单，实际有很多边界情况：
- 选项可以合并：`-abc` 等于 `-a -b -c`
- 选项可以有值：`-o file` 或 `-o=file` 或 `--output file`
- 位置参数和选项混合：`picto pull ./config -f`
- 帮助信息生成
- 版本信息显示
- 子命令支持

自己写会花很多时间处理这些细节。

### 框架对比

| 框架 | 大小 | 特点 | 适用场景 |
|------|------|------|----------|
| CAC | 3.6KB | 极简，TypeScript | 轻量工具 |
| Commander | 12KB | 功能全面 | 通用场景 |
| Yargs | 70KB | 最强大 | 复杂 CLI |

Picto 用 CAC——足够用，且保持轻量。

### 基本用法

```typescript
import cac from 'cac'

const cli = cac('picto')

cli.command('pull', '拉取图标')
   .option('-f, --force', '强制拉取')
   .action((options) => {
     if (options.force) {
       // 强制模式
     }
   })

cli.help()       // 自动生成帮助
cli.version('1.0.0')
cli.parse()      // 解析 process.argv
```

定义命令、添加选项、绑定处理函数。框架处理所有解析逻辑。

## CLI 与 Core 的边界

### CLI 只做三件事

1. **解析输入**：命令行参数 → 结构化配置
2. **调用 Core**：把配置传给 Core 的 API
3. **格式化输出**：把 Core 的结果显示给用户

业务逻辑（获取图标、转换代码、缓存管理）都在 Core 里。

### 为什么这样划分

**可测试性**。Core 的逻辑可以用单元测试验证，不需要模拟终端。

**可复用性**。别人可以在代码里直接 `import { createEngine } from '@picto/core'`，不依赖 CLI。

**职责清晰**。改交互方式改 CLI，改业务逻辑改 Core，互不影响。

## 总结

| 概念 | 要点 |
|------|------|
| TTY | 终端模式 vs 非终端模式，影响输出方式 |
| ANSI 码 | 终端颜色和光标控制的底层机制 |
| 进程信号 | 操作系统与进程的通信方式 |
| 命令设计 | 从用户场景出发，合理默认值 |
| 错误信息 | 告诉用户怎么解决，不是技术细节 |
| CLI 边界 | 只做输入输出，业务逻辑在 Core |

理解这些底层机制，才能写出真正好用的 CLI。

下一篇，我们进入核心：引擎实现。

---

下一篇：[05 - 核心引擎](./05-core-engine.md)
