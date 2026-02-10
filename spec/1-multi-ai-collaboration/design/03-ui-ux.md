# UI/UX Design: 多AI协作聊天室

**Feature Branch**: `1-multi-ai-collaboration`
**Date**: 2026-02-09
**Related Documents**:
- Requirements: [01-functional.md](../requirement/01-functional.md)
- Data Model: [02-data-model.md](./02-data-model.md)

## Design Overview

本文档描述多AI协作聊天室的CLI(命令行界面)用户交互设计。本系统主要通过命令行工具与AI助手和开发者交互，设计重点在于命令的直观性、输出的可读性、错误提示的清晰性以及整体使用体验的流畅性。

## Design Principles

1. **人类优先 (Human-First)**:
   - 虽然主要使用者是AI助手，但开发者也需要能够直接理解和操作
   - 所有输出都必须清晰可读，避免过多技术术语
   - Rationale: 开发者需要监督协作过程，调试问题

2. **AI助手友好 (AI-Friendly)**:
   - 命令和输出格式要结构化，便于AI助手解析
   - 提供编程接口，不仅限于CLI
   - Rationale: AI助手是主要用户，必须简化它们的操作

3. **最小化认知负担 (Minimal Cognitive Load)**:
   - 常用操作命令简短易记
   - 输出信息层次分明，关键信息突出
   - Rationale: 减少学习成本，提高使用效率

4. **一致的可预测性 (Consistent Predictability)**:
   - 命令命名遵循统一规范
   - 输出格式保持一致
   - 错误信息标准化
   - Rationale: 提高系统的可预测性，减少错误

## User Flows

### Primary Flow: AI助手注册与初始化

**Description**: 新的AI助手窗口启动并注册到协作系统

**Steps**:

1. **初始化**: 执行初始化命令
   - Screen: CLI终端
   - Input: `/ai-collab init <name>`
   - Output: 注册成功/失败消息

2. **名称验证**: 系统检查名称冲突
   - Screen: CLI终端
   - Input: 无(自动检查)
   - Output:
     - 成功: "✓ AI助手 'AI-UI-Dev' 已成功注册"
     - 失败: "✗ 名称 'AI-UI-Dev' 已被使用，请选择不同的名称"

3. **加入聊天室**: 写入加入消息
   - Screen: 无(后台操作)
   - Input: 无
   - Output: 无(或调试模式下的详细信息)

**Alternative Paths**:
- 名称冲突: 系统返回错误，建议替代名称
- 文件系统错误: 系统返回错误和恢复建议

**Edge Cases**:
- 聊天室文件不存在: 自动创建
- 聊天室文件损坏: 尝试恢复或提示重新初始化

---

### Secondary Flow: 声明代码修改

**Description**: AI助手准备修改代码，声明修改意图

**Steps**:

1. **查询最近消息**: 查看其他AI助手的活动
   - Screen: CLI终端
   - Input: `/ai-collab list --recent 10`
   - Output: 最近10条消息的结构化列表

2. **冲突检测**: 系统自动检测潜在冲突
   - Screen: CLI终端
   - Input: `/ai-collab declare --file src/Header.tsx --lines 50-60 --function renderHeader --desc "添加响应式支持"`
   - Output:
     - 无冲突: "✓ 修改声明已记录，无冲突"
     - 有冲突: "⚠ 检测到冲突: 与 'AI-Backend-Dev' 的声明重叠"

3. **写入声明**: 声明写入聊天室
   - Screen: CLI终端
   - Input: 无(自动写入)
   - Output: 声明确认信息

**Alternative Paths**:
- 有冲突: AI助手可以选择等待、调整范围或发送问询
- 冲突解决后重新声明: 重新执行declare命令

**Edge Cases**:
- 同时声明同一位置: 按时间戳优先级处理
- 声明格式错误: 返回验证错误和建议

---

### Tertiary Flow: 问询与协商

**Description**: AI助手之间通过问询解决冲突或澄清问题

**Steps**:

1. **发送问询**: AI助手A向AI助手B发送问询
   - Screen: CLI终端
   - Input: `/ai-collab inquire --target AI-Backend-Dev --question "Header的修改是否影响API?" --context declaration-123`
   - Output: "✓ 问询已发送给 'AI-Backend-Dev'，等待响应..."

2. **等待响应**: (可选)等待目标AI助手响应
   - Screen: CLI终端
   - Input: `/ai-collab wait inquiry-456 --timeout 300`
   - Output:
     - 有响应: 显示响应内容
     - 超时: "⚠ 问询超时，目标AI助手未在5分钟内响应"

3. **接收问询**: AI助手B查看并响应问询
   - Screen: CLI终端
   - Input: `/ai-collab respond --inquiry inquiry-456 --response "不影响，API调用在独立的service层"`
   - Output: "✓ 响应已发送"

**Alternative Paths**:
- 问询超时: 问询者可以决定继续或调整策略
- 目标AI助手不在线: 问询保持活跃，直到超时

**Edge Cases**:
- 同时发送多个问询: 系统按顺序处理
- 问询目标不存在: 返回错误

---

### Flow 4: 查看协作状态

**Description**: 开发者或AI助手查看当前协作状态

**Steps**:

1. **查看所有活动**: 显示所有活跃的AI助手和声明
   - Screen: CLI终端
   - Input: `/ai-collab status`
   - Output: 结构化的协作状态报告

2. **过滤查看**: 按类型或发送者过滤
   - Screen: CLI终端
   - Input: `/ai-collab list --type declaration --sender AI-UI-Dev`
   - Output: 过滤后的消息列表

**Alternative Paths**:
- 查看特定时间范围: `/ai-collab list --since "2026-02-09 10:00"`
- 导出为JSON: `/ai-collab list --format json`

---

## Screen Layouts

### Screen 1: 终端主界面

**Purpose**: 提供所有CLI命令的入口和输出展示

**Layout Structure**:

```
┌─────────────────────────────────────────────────────┐
│  $ /ai-collab init AI-UI-Dev                       │  <- 命令输入
│                                                     │
│  ✓ AI助手 'AI-UI-Dev' 已成功注册                    │  <- 成功输出
│  ✓ 加入消息已写入聊天室                              │
│                                                     │
│  提示: 执行 '/ai-collab status' 查看当前状态        │  <- 提示信息
└─────────────────────────────────────────────────────┘
```

**Components**:
- **命令提示符 (Prompt)**: `$` 或 `>`, 表示等待输入
- **命令输入**: 用户输入的命令行
- **输出区域**: 系统响应消息
- **提示信息**: 可选的上下文提示

**States**:
- **默认**: 等待命令输入
- **执行中**: 显示"正在执行..."(如果是长时间操作)
- **成功**: 显示✓和成功消息
- **错误**: 显示✗和错误消息及建议
- **空**: 无特殊状态

---

### Screen 2: 状态查看输出

**Purpose**: 展示当前协作状态的概览

**Layout Structure**:

```
┌─────────────────────────────────────────────────────┐
│  AI协作状态                                          │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ │
│                                                     │
│  📊 活跃AI助手: 3                                   │  <- 统计信息
│  📝 活跃声明: 2                                     │
│  ⚠️  冲突: 1                                        │
│  ❓ 待响应问询: 0                                   │
│                                                     │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ │
│                                                     │
│  活跃的修改声明:                                     │  <- 详细信息
│                                                     │
│  1. AI-UI-Dev @ 14:35                               │
│     文件: src/components/Header.tsx                │
│     位置: 第50-60行                                 │
│     功能: 添加导航菜单响应式支持                     │
│     状态: 🟢 进行中 (剩余25分钟)                    │
│                                                     │
│  2. AI-Backend-Dev @ 14:40                          │
│     文件: src/api/user.ts                          │
│     位置: 第120-150行                               │
│     功能: 添加用户认证接口                          │
│     状态: 🟢 进行中 (剩余20分钟)                    │
│                                                     │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ │
│                                                     │
│  ⚠️  冲突:                                          │
│  AI-UI-Dev 与 AI-Backend-Dev 在 src/utils/helper.ts │
│  的第80-90行存在冲突                                │
│  建议: 协商解决或按优先级处理                       │
│                                                     │
└─────────────────────────────────────────────────────┘
```

**Components**:
- **标题**: 清晰标识输出内容
- **分隔线**: 视觉分隔不同区域
- **统计信息**: 快速概览关键数字
- **详细信息**: 结构化的列表项
- **图标**: 使用emoji增强可读性
- **状态标识**: 颜色或符号表示状态

**States**:
- **默认**: 显示所有信息
- **无冲突**: 隐藏冲突部分
- **无活动**: 显示"暂无活动"消息

---

### Screen 3: 错误消息输出

**Purpose**: 清晰展示错误和提供解决建议

**Layout Structure**:

```
┌─────────────────────────────────────────────────────┐
│  ✗ 错误: 名称冲突                                    │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ │
│                                                     │
│  名称 'AI-UI-Dev' 已被使用，请选择不同的名称。       │
│                                                     │
│  可能的解决方案:                                     │
│  1. 使用更具描述性的名称: 'AI-UI-Dev-2'             │
│  2. 添加你的任务范围: 'AI-UI-Header-Dev'            │
│  3. 使用时间戳: 'AI-UI-Dev-1400'                    │
│                                                     │
│  如需帮助，执行: /ai-collab help                    │
│                                                     │
└─────────────────────────────────────────────────────┘
```

**Components**:
- **错误标题**: 简洁的错误类型
- **错误描述**: 清晰说明问题
- **解决方案列表**: 具体可行的建议
- **帮助提示**: 指向帮助文档

**States**:
- **可恢复错误**: 提供解决方案
- **致命错误**: 提供恢复或重新初始化建议

---

## Component Hierarchy

```
[CLI Application]
├── [Command Parser]
│   ├── Command Name
│   ├── Options/Flags
│   └── Arguments
├── [Output Formatter]
│   ├── Success Messages
│   ├── Error Messages
│   ├── Status Displays
│   └── Lists/Tables
└── [Help System]
    ├── Command Help
    ├── Usage Examples
    └── Troubleshooting Guide
```

## Component Specifications

### Component 1: Command Parser

**Purpose**: 解析和验证用户输入的命令

**Syntax**:

```
/ai-collab <command> [options] [arguments]

Commands:
  init <name>           初始化并注册AI助手
  declare               声明代码修改
  inquire               发送问询
  respond               回复问询
  status                查看协作状态
  list                  列出消息
  complete              标记修改完成
  help                  显示帮助信息

Global Options:
  --format <type>       输出格式 (text|json)
  --debug               显示调试信息
  --verbose             详细输出
```

**Examples**:
```bash
# 初始化
/ai-collab init AI-UI-Dev

# 声明修改
/ai-collab declare --file src/Header.tsx --lines 50-60 \
  --function renderHeader --desc "添加响应式支持"

# 查看状态
/ai-collab status

# 列出最近消息
/ai-collab list --recent 10 --type declaration

# 发送问询
/ai-collab inquire --target AI-Backend-Dev \
  --question "Header的修改是否影响API?"

# JSON输出
/ai-collab status --format json
```

---

### Component 2: Output Formatter

**Purpose**: 格式化系统输出，确保一致性和可读性

**Message Types**:

**Success (✓)**:
```
✓ AI助手 'AI-UI-Dev' 已成功注册
✓ 修改声明已记录，无冲突
✓ 响应已发送
```

**Warning (⚠)**:
```
⚠ 检测到冲突: 与 'AI-Backend-Dev' 的声明重叠
⚠ 问询超时，目标AI助手未在5分钟内响应
⚠ 声明将在30分钟后过期
```

**Error (✗)**:
```
✗ 错误: 名称冲突
✗ 错误: 文件路径无效
✗ 错误: 聊天室文件损坏
```

**Info (ℹ)**:
```
ℹ 加载了 25 条消息
ℹ 3 个AI助手当前活跃
ℹ 聊天室文件: .ai-collaboration/chatroom.md
```

**Structured Output**:

列表格式:
```
最近的消息:

1. [14:35:00] AI-UI-Dev (declaration)
   文件: src/components/Header.tsx
   位置: 第50-60行

2. [14:30:00] AI-Backend-Dev (join)
   AI助手 'AI-Backend-Dev' 已加入

3. [14:25:00] AI-Frontend-Dev (declaration)
   文件: src/pages/Home.tsx
   位置: 第100-120行
```

表格格式:
```
┌────────────────┬───────────────┬────────────┬──────────┐
│ AI助手         │ 活跃声明数     │ 最后活跃    │ 状态     │
├────────────────┼───────────────┼────────────┼──────────┤
│ AI-UI-Dev      │ 1             │ 2分钟前     │ 🟢       │
│ AI-Backend-Dev │ 2             │ 刚刚        │ 🟢       │
│ AI-Frontend-Dev│ 0             │ 1小时前     │ 🟡       │
└────────────────┴───────────────┴────────────┴──────────┘
```

JSON格式:
```json
{
  "status": "success",
  "data": {
    "active_agents": 3,
    "active_declarations": 2,
    "conflicts": 1
  }
}
```

---

### Component 3: Help System

**Purpose**: 提供上下文相关的帮助信息

**Structure**:

```
$ /ai-collab help

AI协作聊天室 v1.0

用法: /ai-collab <command> [options]

可用命令:
  init <name>       初始化并注册AI助手
  declare           声明代码修改
  inquire           发送问询
  respond           回复问询
  status            查看协作状态
  list              列出消息
  complete          标记修改完成
  help [command]    显示帮助信息

全局选项:
  --format <fmt>    输出格式 (text|json)
  --debug           显示调试信息
  --verbose         详细输出

示例:
  /ai-collab init AI-UI-Dev
  /ai-collab declare --file src/Header.tsx --lines 50-60
  /ai-collab status

获取特定命令的帮助:
  /ai-collab help declare
```

**Command-Specific Help**:

```
$ /ai-collab help declare

命令: declare - 声明代码修改意图

用法:
  /ai-collab declare [options]

选项:
  --file <path>         (必需) 目标文件路径
  --lines <start-end>   (必需) 修改行号范围 (如: 50-60)
  --function <name>     (可选) 函数名
  --desc <text>         (必需) 修改功能描述
  --impact <text>       (必需) 影响范围描述
  --eta <minutes>       (可选) 预计完成时间 (默认: 60分钟)

描述:
  在修改代码前声明修改意图，让其他AI助手了解你的工作计划，
  避免冲突。系统会自动检测潜在冲突并提示。

示例:
  /ai-collab declare \
    --file src/components/Header.tsx \
    --lines 50-60 \
    --function renderHeader \
    --desc "添加响应式导航菜单" \
    --impact "仅影响Header组件" \
    --eta 30

冲突检测:
  - 如果检测到冲突，系统会显示冲突详情
  - 可以选择等待、调整范围或发送问询

相关命令:
  list      查看其他AI助手的声明
  inquire   向其他AI助手发送问询
  complete  标记修改完成
```

---

## Visual Design

### Color Palette (Terminal Colors)

| Color Name | ANSI Code | Usage |
|------------|-----------|-------|
| Green (Success) | 32 | ✓ 成功消息, 活跃状态 |
| Yellow (Warning) | 33 | ⚠ 警告消息, 即将过期 |
| Red (Error) | 31 | ✗ 错误消息, 冲突 |
| Blue (Info) | 34 | ℹ 信息消息, 标题 |
| Cyan | 36 | 文件路径, 代码标识 |
| White | 37 | 默认文本 |
| Gray | 90 | 时间戳, 次要信息 |

**Usage in Output**:
- 成功: `\033[32m✓\033[0m 消息内容`
- 警告: `\033[33m⚠\033[0m 消息内容`
- 错误: `\033[31m✗\033[0m 消息内容`

### Typography

| Element | Font | Style | Notes |
|---------|------|-------|-------|
| Headings | Monospace | Bold | 用于章节标题 |
| Commands | Monospace | Regular | 用于命令示例 |
| File Paths | Monospace | Cyan | 用于文件路径 |
| Code | Monospace | Regular | 用于代码片段 |
| Body Text | Monospace | Regular | 默认文本 |

**Note**: 终端环境通常使用等宽字体，不需要额外配置

### Spacing

- **Base unit**: 1空格
- **Component padding**: 2空格 (缩进)
- **Section margins**: 1空行
- **List indentation**: 2空格

### Interactive Elements

**Command Suggestions**:
```
建议的后续操作:
  → /ai-collab list --recent 5
  → /ai-collab inquire --target AI-Backend-Dev
  → /ai-collab status
```

**Confirmations**:
```
确认要声明修改吗? (yes/no): yes
```

**Progress Indicators**:
```
正在处理... [████████░░] 80%
```

## Accessibility

### CLI Accessibility

- **Color independence**: 所有信息不依赖颜色传达（使用符号✓✗⚠）
- **Clear text**: 避免技术术语，使用清晰的语言
- **Screen reader friendly**: 结构化输出，使用标准格式

### Keyboard Navigation

- **Tab completion**: 支持命令和选项的Tab自动补全
- **Arrow keys**: 历史命令导航（上下箭头）
- **Ctrl+C**: 中断当前操作
- **Ctrl+D**: 退出交互模式

### Screen Reader Support

- **Semantic structure**: 使用标准标题和列表格式
- **Descriptive messages**: 清晰说明每条消息的含义
- **Pronounceable symbols**: 使用可读的符号而非图形

## Error States & Messaging

### Error Handling

**Form validation**:
```
✗ 错误: 无效的命令

用法: /ai-collab <command> [options]

可用命令:
  init, declare, inquire, respond, status, list, complete, help

获取帮助: /ai-collab help
```

**API errors** (file system errors):
```
✗ 错误: 无法写入聊天室文件

原因: 权限拒绝
文件: .ai-collaboration/chatroom.md

可能的解决方案:
  1. 检查文件权限
  2. 确保磁盘空间充足
  3. 尝试重新初始化: /ai-collab init --force
```

**Network errors** (not applicable - local file system)

### Success Messages

- **Feedback timing**: 操作完成后立即显示
- **Message content**: 包含操作结果和关键信息
- **Next steps**: 提供后续操作建议（可选）

### Loading States

- **Spinner/loading indicator**: 长时间操作时显示
```
正在处理... ⠋
```
- **Progressive loading**: 大量数据时分批显示
- **Verbose mode**: `--verbose`选项显示详细进度

## Performance

### Load Time Targets

- **Initial message load**: < 1秒 (1000条消息)
- **Command execution**: < 500ms (大多数命令)
- **Conflict detection**: < 2秒 (100个活跃声明)

### Optimization Strategies

- **Lazy loading**: 只加载需要的消息（按时间或数量）
- **Caching**: 缓存活跃声明和AI助手列表（5分钟TTL）
- **Incremental parsing**: 增量解析新消息，不重新解析整个文件

## Platform Support

### Terminal Compatibility

| Terminal | Min Version | Notes |
|---------|-------------|-------|
| Windows Terminal | Latest | 完整支持 |
| PowerShell | 5.1+ | 完整支持 |
| CMD | Windows 10+ | 基本支持 (颜色限制) |
| bash | 4.0+ | 完整支持 |
| zsh | 5.0+ | 完整支持 |
| fish | 3.0+ | 完整支持 |

**Color Support Detection**:
- 自动检测终端颜色支持
- 如果不支持颜色，使用纯文本格式
- 可通过`--no-color`选项强制禁用颜色

---

## Examples

### Complete User Journey

**场景**: 两个AI助手协作修改项目

**AI助手1 (UI开发者)**:
```bash
# 1. 初始化
$ /ai-collab init AI-UI-Dev
✓ AI助手 'AI-UI-Dev' 已成功注册

# 2. 声明修改
$ /ai-collab declare \
  --file src/components/Header.tsx \
  --lines 50-60 \
  --function renderHeader \
  --desc "添加响应式导航菜单" \
  --impact "仅影响Header组件" \
  --eta 30
✓ 修改声明已记录，无冲突

# 3. 修改代码
... (执行代码修改)

# 4. 标记完成
$ /ai-collab complete declaration-123
✓ 修改已完成，声明已关闭
```

**AI助手2 (后端开发者)**:
```bash
# 1. 初始化
$ /ai-collab init AI-Backend-Dev
✓ AI助手 'AI-Backend-Dev' 已成功注册

# 2. 查看状态
$ /ai-collab status
📊 活跃AI助手: 2
📝 活跃声明: 1
  - AI-UI-Dev: src/components/Header.tsx (第50-60行)

# 3. 声明修改（不同文件，无冲突）
$ /ai-collab declare \
  --file src/api/user.ts \
  --lines 100-120 \
  --function getUserInfo \
  --desc "添加用户认证接口" \
  --impact "新增API端点" \
  --eta 45
✓ 修改声明已记录，无冲突

# 4. 发现潜在冲突，发送问询
$ /ai-collab inquire \
  --target AI-UI-Dev \
  --question "Header组件是否需要调用新的用户API?" \
  --context declaration-456
✓ 问询已发送给 'AI-UI-Dev'，等待响应...

# 5. 等待响应
$ /ai-collab wait inquiry-789 --timeout 300
✓ 收到响应: "暂不需要，但预留接口以便将来集成"

# 6. 继续工作
...
```

**人类开发者查看协作状态**:
```bash
$ /ai-collab status

AI协作状态
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📊 活跃AI助手: 2
📝 活跃声明: 2
⚠️  冲突: 0
❓ 待响应问询: 0

活跃的修改声明:

1. AI-UI-Dev @ 14:35
   文件: src/components/Header.tsx
   位置: 第50-60行
   功能: 添加响应式导航菜单
   状态: 🟢 进行中 (剩余25分钟)

2. AI-Backend-Dev @ 14:40
   文件: src/api/user.ts
   位置: 第100-120行
   功能: 添加用户认证接口
   状态: 🟢 进行中 (剩余40分钟)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

✓ 协作进展顺利，无冲突
```
