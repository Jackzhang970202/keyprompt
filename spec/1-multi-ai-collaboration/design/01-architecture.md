# Architecture Design: 多AI协作聊天室

**Feature Branch**: `1-multi-ai-collaboration`
**Date**: 2026-02-09
**Spec**: [01-functional.md](../requirement/01-functional.md)
**Input**: Feature specification and technical stack choices

## Summary

本功能旨在解决多个AI助手窗口同时修改同一项目代码时的冲突问题。通过创建一个基于文件系统的协作聊天室,让AI助手能够声明修改意图、检测冲突、协调工作,最终实现0%的代码丢失率。

**技术方案**:
- **存储**: 纯文本文件(人类可读的Markdown格式)
- **并发控制**: 文件锁(flock/lockf)
- **通信**: 异步消息传递
- **定位**: 项目本地文件系统(与代码仓库一起版本控制)

## Technical Context

**Language/Version**: TypeScript 5.x + Node.js 18.x
**Primary Dependencies**:
  - `proper-lockfile` - 跨平台文件锁
  - `date-fns` - 时间处理
  - `glob` - 文件路径匹配(用于冲突检测)

**Storage**: 纯文本Markdown文件(`.ai-collaboration/chatroom.md`)
**Testing**: Jest + ts-node
**Target Platform**: 跨平台(Windows/Linux/macOS)
**Project Type**: 单一项目(CLI工具库)
**Performance Goals**:
  - 查询最近10条消息: <3秒
  - 冲突检测准确率: 100%
  - 支持1000+消息历史

**Constraints**:
  - 纯文本格式(人类可读)
  - 无外部数据库依赖
  - 异步通信(非实时)
  - 向后兼容

**Scale/Scope**:
  - 支持5+AI助手并发
  - 支持1000+消息历史
  - 单项目级别协作

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

⚠️ **无项目宪章文件** - 项目根目录下未找到 `spec/constitution/01-vision.md`
- 跳过宪章检查
- 建议后续创建项目宪章以指导长期技术决策

## Architecture Overview

### System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     AI助手窗口 (多个实例)                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │   AI-Agent-1 │  │   AI-Agent-2 │  │   AI-Agent-3 │  ...  │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘       │
│         │                 │                 │                │
└─────────┼─────────────────┼─────────────────┼────────────────┘
          │                 │                 │
          └─────────────────┼─────────────────┘
                            │
                   ┌────────▼─────────┐
                   │  Collaboration   │
                   │  Chatroom File   │
                   │  (Markdown)      │
                   │                  │
                   │  • Messages      │
                   │  • Declarations  │
                   │  • Inquiries     │
                   │  • Conflicts     │
                   └──────────────────┘
```

**核心组件**:
1. **CollaborationChatroom(协作聊天室)**: 消息持久化和查询的核心接口
2. **ConflictDetector(冲突检测器)**: 分析修改声明,检测位置重叠
3. **AgentIdentityManager(AI身份管理器)**: 处理AI助手注册和名称冲突
4. **MessageBroker(消息代理)**: 负责消息的读写和文件锁管理

**通信模式**:
- **异步消息传递**: AI助手通过写入文件进行通信
- **文件锁并发控制**: 使用flock保证写入原子性
- **发布-订阅模式**: AI助手查询最近消息以获取更新

**数据流**:
1. AI助手A准备修改代码 → 读取聊天室最近消息
2. 检查是否有冲突声明 → 如无冲突,写入修改声明
3. ConflictDetector检测冲突 → 如有冲突,生成冲突通知
4. AI助手A和B协调解决 → 通过聊天室协商
5. 达成一致后,其中一个AI助手执行修改 → 完成后写入完成声明

### Technology Stack

**核心语言**:
- **TypeScript 5.x**: 类型安全,跨平台编译
- **Node.js 18.x**: 运行时环境

**依赖库**:
- **proper-lockfile**: 跨平台文件锁(支持Windows/Linux/macOS)
- **date-fns**: 时间格式化和解析
- **glob**: 文件路径模式匹配

**文件格式**:
- **Markdown**: 人类可读的聊天记录格式
- **JSON**: 消息元数据(嵌入在Markdown中)

**开发工具**:
- **Jest**: 单元测试和集成测试
- **ts-node**: TypeScript执行
- **ESLint**: 代码质量

## Component Design

### Component 1: CollaborationChatroom

**Responsibility**:
- 管理聊天室文件的读写操作
- 维护消息历史
- 提供消息查询接口

**Key Interfaces**:

```typescript
interface ChatroomMessage {
  id: string;              // 唯一ID
  sender: string;          // AI助手名称
  timestamp: string;       // ISO 8601时间戳
  type: MessageType;       // 消息类型
  content: MessageContent; // 消息内容
  status?: MessageStatus;  // 消息状态
}

type MessageType =
  | 'join'        // 加入
  | 'declaration' // 修改声明
  | 'inquiry'     // 问询
  | 'response'    // 响应
  | 'notification' // 通知
  | 'completion'; // 完成

interface CollaborationChatroom {
  // 写入消息
  writeMessage(message: ChatroomMessage): Promise<void>;

  // 查询最近N条消息
  getRecentMessages(count?: number): Promise<ChatroomMessage[]>;

  // 查询特定类型的消息
  getMessagesByType(type: MessageType): Promise<ChatroomMessage[]>;

  // 查询特定AI助手的消息
  getMessagesBySender(sender: string): Promise<ChatroomMessage[]>;

  // 清理过期消息
  cleanupExpiredMessages(): Promise<void>;
}
```

**Dependencies**:
- MessageBroker (文件锁和IO操作)
- DateUtil (时间处理)

---

### Component 2: ConflictDetector

**Responsibility**:
- 检测代码修改声明的冲突
- 计算修改位置的重叠
- 生成冲突通知

**Key Interfaces**:

```typescript
interface ModificationDeclaration {
  filePath: string;        // 文件路径
  startLine: number;       // 起始行号
  endLine: number;         // 结束行号
  functionName?: string;    // 函数名(可选)
  description: string;     // 修改描述
  impact: string;          // 影响范围
  estimatedCompletion: string; // 预计完成时间
}

interface ConflictResult {
  hasConflict: boolean;
  conflictingWith?: string[]; // 冲突的AI助手名称
  reason?: string;
}

interface ConflictDetector {
  // 检测新声明是否与现有声明冲突
  detectConflict(
    newDeclaration: ModificationDeclaration,
    existingDeclarations: ModificationDeclaration[]
  ): ConflictResult;

  // 检查两个声明是否重叠
  isOverlapping(
    decl1: ModificationDeclaration,
    decl2: ModificationDeclaration
  ): boolean;

  // 获取活跃的修改声明(未过期)
  getActiveDeclarations(): Promise<ModificationDeclaration[]>;
}
```

**Dependencies**:
- CollaborationChatroom (读取现有声明)
- DateUtil (检查过期时间)

---

### Component 3: AgentIdentityManager

**Responsibility**:
- 管理AI助手的注册和身份
- 检测名称冲突
- 维护活跃AI助手列表

**Key Interfaces**:

```typescript
interface AgentIdentity {
  name: string;          // AI助手名称
  registeredAt: string;  // 注册时间
  lastSeen: string;      // 最后活跃时间
  status: 'active' | 'inactive';
}

interface AgentIdentityManager {
  // 注册新AI助手
  registerAgent(name: string): Promise<AgentIdentity>;

  // 检查名称是否可用
  isNameAvailable(name: string): Promise<boolean>;

  // 获取所有活跃AI助手
  getActiveAgents(): Promise<AgentIdentity[]>;

  // 更新最后活跃时间
  updateLastSeen(name: string): Promise<void>;

  // 检查名称是否已存在
  nameExists(name: string): Promise<boolean>;
}
```

**Dependencies**:
- CollaborationChatroom (写入加入消息)

---

### Component 4: MessageBroker

**Responsibility**:
- 处理文件的并发写入
- 管理文件锁
- 解析和序列化消息

**Key Interfaces**:

```typescript
interface MessageBroker {
  // 加锁写入
  writeWithLock(content: string): Promise<void>;

  // 读取文件内容
  read(): Promise<string>;

  // 解析Markdown为消息列表
  parseMessages(content: string): ChatroomMessage[];

  // 序列化消息为Markdown
  serializeMessages(messages: ChatroomMessage[]): string;

  // 获取文件锁
  acquireLock(): Promise<ReleaseLock>;

  // 释放文件锁
  releaseLock(lock: ReleaseLock): Promise<void>;
}
```

**Dependencies**:
- proper-lockfile (文件锁)
- fs/promises (文件IO)

---

### Component 5: CollaborationProtocol

**Responsibility**:
- 提供高层协作协议接口
- 协调注册、声明、冲突检测等流程
- 实现超时和过期逻辑

**Key Interfaces**:

```typescript
interface CollaborationProtocol {
  // 初始化:注册AI助手
  initialize(agentName: string): Promise<void>;

  // 声明修改意图
  declareModification(declaration: ModificationDeclaration): Promise<ConflictResult>;

  // 查询最近消息
  getRecentMessages(count?: number): Promise<ChatroomMessage[]>;

  // 发送问询
  sendInquiry(targetAgent: string, question: string): Promise<void>;

  // 响应问询
  respondToInquiry(inquiryId: string, response: string): Promise<void>;

  // 标记修改完成
  markCompletion(declarationId: string): Promise<void>;

  // 等待问询响应(带超时)
  waitForResponse(inquiryId: string, timeout?: number): Promise<string>;
}
```

**Dependencies**:
- AgentIdentityManager
- ConflictDetector
- CollaborationChatroom

## Data Flow

### 1. AI助手注册流程

```
用户开启新窗口
    ↓
执行初始化指令 /ai-collab init <name>
    ↓
AgentIdentityManager.registerAgent(name)
    ↓
检查名称冲突 → 如冲突,报错并要求重试
    ↓
名称可用 → 写入"join"类型消息到聊天室
    ↓
设置当前窗口的AI助手名称
    ↓
注册成功
```

### 2. 代码修改声明流程

```
AI助手准备修改代码
    ↓
CollaborationProtocol.getRecentMessages(10)
    ↓
ConflictDetector.getActiveDeclarations()
    ↓
CollaborationProtocol.declareModification(declaration)
    ↓
ConflictDetector.detectConflict()
    ↓
有冲突?
    ├─ 是 → 生成冲突通知消息
    │         ↓
    │       其他AI助手看到通知
    │         ↓
    │       协商解决或按优先级处理
    └─ 否 → 写入"declaration"类型消息
            ↓
          其他AI助手看到声明
            ↓
          可以继续其他工作
```

### 3. 问询与响应流程

```
AI助手A需要询问AI助手B
    ↓
CollaborationProtocol.sendInquiry("AI-Agent-B", "问题内容")
    ↓
写入"inquiry"类型消息,指定目标为B
    ↓
AI助手B查看消息,识别问询
    ↓
CollaborationProtocol.respondToInquiry(inquiryId, "回答内容")
    ↓
写入"response"类型消息,关联原问询ID
    ↓
AI助手A收到响应
```

### 4. 完成与清理流程

```
AI助手完成代码修改
    ↓
CollaborationProtocol.markCompletion(declarationId)
    ↓
写入"completion"类型消息
    ↓
释放相关的资源锁定
    ↓
其他AI助手看到完成消息,可以继续工作
```

## Security Architecture

### 安全措施

**输入验证**:
- AI助手名称: 只允许字母、数字、连字符,长度1-50字符
- 文件路径: 验证路径在项目范围内,防止路径遍历攻击
- 消息内容: 限制长度,防止恶意大文件

**并发安全**:
- 使用文件锁(flock)保证写入原子性
- 写入前验证文件未被破坏
- 定期备份聊天室文件

**数据完整性**:
- 每条消息包含唯一ID和时间戳
- 消息ID使用UUID防止碰撞
- 写入后验证消息完整性

**访问控制**:
- 聊天室文件存储在项目目录下
- 与代码仓库一起版本控制
- 依赖文件系统权限

## Deployment Architecture

### 部署方式

**本地部署**:
- 聊天室文件位于项目根目录: `.ai-collaboration/chatroom.md`
- 无需服务器或数据库
- 随项目一起版本控制

**服务组成**:
- 单一Node.js包: `@ai-collaboration/core`
- 可作为项目依赖安装
- 提供CLI和编程接口

**扩展策略**:
- 水平扩展: 支持无限AI助手(理论上)
- 文件大小: 支持1000+消息
- 性能: 线性读取最近N条消息

## Project Structure

### Documentation (this feature)

```text
spec/1-multi-ai-collaboration/
├── requirement/
│   └── 01-functional.md       # 功能需求规范
├── design/
│   ├── 01-architecture.md     # 本文档
│   ├── 02-data-model.md       # 数据模型设计
│   ├── 03-ui-ux.md           # UI/UX设计(CLI交互设计)
│   ├── 04-demo-data.md       # 示例数据
│   └── contracts/            # API契约
│       └── chatroom-protocol.md # 聊天室协议接口
└── checklist/
    └── 01-acceptance-checklist.md # 质量检查清单
```

### Source Code (repository root)

```text
src/
├── core/                      # 核心协作协议
│   ├── CollaborationProtocol.ts
│   ├── AgentIdentityManager.ts
│   ├── ConflictDetector.ts
│   └── types.ts              # 类型定义
├── chatroom/                  # 聊天室管理
│   ├── CollaborationChatroom.ts
│   ├── MessageBroker.ts
│   ├── MessageParser.ts      # Markdown解析
│   └── MessageSerializer.ts  # Markdown序列化
├── utils/                     # 工具函数
│   ├── dateUtil.ts
│   ├── fileLock.ts
│   └── validators.ts
├── cli/                       # CLI命令
│   ├── init.ts               # /ai-collab init
│   ├── declare.ts            # /ai-collab declare
│   ├── inquire.ts            # /ai-collab inquire
│   └── status.ts             # /ai-collab status
└── lib/                       # 库接口
    └── index.ts              # 主导出

tests/
├── unit/                      # 单元测试
│   ├── ConflictDetector.test.ts
│   ├── AgentIdentityManager.test.ts
│   └── MessageParser.test.ts
├── integration/               # 集成测试
│   ├── CollaborationProtocol.test.ts
│   └── ConcurrentAccess.test.ts
└── contract/                  # 契约测试
    └── ChatroomFormat.test.ts

examples/                      # 示例
├── basic-usage.ts
└── conflict-resolution.ts
```

**Structure Decision**: 选择单一项目结构,因为:
- 这是一个CLI工具库,不需要前后端分离
- 所有代码在一个仓库中便于维护
- TypeScript + Node.js天然支持这种结构

## Integration Points

### External Dependencies

- **proper-lockfile**: 文件锁库
  - 版本约束: ^4.0.0
  - 集成方式: MessageBroker组件中使用
  - 替代方案: 可替换为其他文件锁实现

- **date-fns**: 时间处理库
  - 版本约束: ^3.0.0
  - 集成方式: 全局使用,统一时间格式

- **glob**: 文件匹配库
  - 版本约束: ^10.0.0
  - 集成方式: ConflictDetector中用于文件路径匹配

### Internal Integrations

**与Claude Code集成**:
- 作为Claude Code的自定义命令使用
- 命令名: `/ai-collab`
- 子命令: init, declare, inquire, status, list

**与版本控制系统集成**:
- 聊天室文件纳入Git管理
- 可选: 忽略`.ai-collaboration/`目录

**与项目结构集成**:
- 自动检测项目根目录
- 聊天室文件位置固定: `.ai-collaboration/chatroom.md`

## Risk Analysis

| Risk | Impact | Probability | Mitigation Strategy |
|------|--------|-------------|---------------------|
| 文件损坏导致历史丢失 | High | Low | 定期备份,实现恢复机制 |
| 并发写入导致消息丢失 | High | Medium | 使用文件锁,写入后验证 |
| Windows上文件锁不稳定 | Medium | Medium | 使用proper-lockfile跨平台库,充分测试 |
| AI助手不遵守协议导致混乱 | Medium | High | 文档规范,提供强制检查机制 |
| 聊天室文件过大影响性能 | Medium | Low | 实现消息归档,限制历史长度 |
| 时间不同步导致顺序错误 | Medium | Low | 使用ISO 8601时间戳,支持时区 |
| 名称冲突检测竞态条件 | Low | Medium | 使用原子检查+写入操作 |

## Complexity Tracking

> **无需填写** - 本功能设计简洁,无违反简化原则的情况

## Research Summary

### Phase 0: 技术调研完成

**决策记录**:

1. **文件锁方案选择**:
   - Decision: 使用`proper-lockfile`库
   - Rationale: 跨平台支持(Windows/Linux/macOS),成熟稳定,广泛使用
   - Alternatives considered:
     - 原生fs.lock: Windows支持不佳
     - 数据库锁: 引入外部依赖,违反"纯文本"原则

2. **文件格式选择**:
   - Decision: Markdown格式存储消息
   - Rationale: 人类可读,版本控制友好,易于编辑和调试
   - Alternatives considered:
     - JSON: 可读性差,难以手动编辑
     - SQLite: 违反"无外部数据库"约束

3. **消息ID生成**:
   - Decision: UUID v4
   - Rationale: 唯一性保证,无需中心化协调
   - Alternatives considered:
     - 时间戳+计数器: 需要全局状态管理
     - 随机数: 碰撞风险

4. **并发控制策略**:
   - Decision: 悲观锁(文件锁)+ 乐观验证
   - Rationale: 保证写入原子性,同时允许并发读取
   - Alternatives considered:
     - 仅乐观锁: 可能丢失写入
     - 仅悲观锁: 性能较差

所有技术选型已完成,可以直接进入实现阶段。
