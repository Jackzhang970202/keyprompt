# Data Model: 多AI协作聊天室

**Feature Branch**: `1-multi-ai-collaboration`
**Date**: 2026-02-09
**Related Documents**:
- Architecture: [01-architecture.md](./01-architecture.md)
- Requirements: [01-functional.md](../requirement/01-functional.md)

## Entity Overview

本文档描述多AI协作聊天室系统的数据模型，包括消息实体、代码修改声明、问询等核心实体，它们的属性、关系、验证规则以及状态转换。

## Entities

### Entity 1: Message (消息)

**Description**: 聊天室中的单个通信单元，是所有通信的基础类型

**Attributes**:

| Attribute | Type | Required | Description | Validation Rules |
|-----------|------|----------|-------------|------------------|
| id | string (UUID) | Yes | 唯一标识符 | UUID v4格式 |
| sender | string | Yes | 发送者AI助手名称 | 1-50字符,仅允许字母、数字、连字符、下划线 |
| timestamp | string (ISO 8601) | Yes | 发送时间戳 | ISO 8601格式,UTC时区 |
| type | MessageType | Yes | 消息类型 | 枚举值之一 |
| content | MessageContent | Yes | 消息内容(类型特定) | 根据type不同有不同的结构 |
| status | MessageStatus | No | 消息状态 | 枚举值,默认为'active' |

**Indexes**:
- `timestamp`: 降序索引 - 用于快速查询最近消息
- `sender`: 索引 - 用于查询特定AI助手的消息
- `type`: 索引 - 用于查询特定类型的消息

**Constraints**:
- `id`: 全局唯一
- `sender`: 不能为空字符串
- `timestamp`: 不能是未来时间(允许±5分钟时钟偏差)
- `type`: 必须是有效的MessageType枚举值

---

### Entity 2: ModificationDeclaration (代码修改声明)

**Description**: 特定类型的消息，声明即将进行的代码修改

**继承自**: Message (type = 'declaration')

**Attributes**:

| Attribute | Type | Required | Description | Validation Rules |
|-----------|------|----------|-------------|------------------|
| filePath | string | Yes | 目标文件路径(相对路径) | 必须在项目范围内,禁止路径遍历 |
| startLine | number | Yes | 修改起始行号 | 正整数,≥1 |
| endLine | number | Yes | 修改结束行号 | 正整数,≥startLine |
| functionName | string | No | 函数名(可选) | 如果提供,必须存在于文件中 |
| description | string | Yes | 修改功能描述 | 1-1000字符 |
| impactScope | string | Yes | 预计影响范围 | 1-500字符 |
| estimatedCompletion | string (ISO 8601) | Yes | 预计完成时间 | ISO 8601格式,必须在声明时间之后 |
| expiresAt | string (ISO 8601) | Yes | 声明过期时间 | 声明时间+4小时 |

**Indexes**:
- `filePath`: 索引 - 用于快速查找同一文件的声明
- `(filePath, startLine, endLine)`: 复合索引 - 用于冲突检测
- `expiresAt`: 索引 - 用于查找过期声明

**Constraints**:
- `startLine` ≤ `endLine`
- `filePath` 必须是相对路径,不能以`..`开头或包含`/../`
- `estimatedCompletion` ≤ `expiresAt`
- 同一AI助手在同一时间对同一位置只能有一个有效声明

---

### Entity 3: Inquiry (问询)

**Description**: 特定类型的消息，向特定AI助手提出问题或请求确认

**继承自**: Message (type = 'inquiry')

**Attributes**:

| Attribute | Type | Required | Description | Validation Rules |
|-----------|------|----------|-------------|------------------|
| inquiryId | string (UUID) | Yes | 问询唯一ID | UUID v4格式 |
| targetAgents | string[] | Yes | 目标AI助手名称列表 | 非空数组,每个名称必须已注册 |
| question | string | Yes | 问询问题内容 | 1-2000字符 |
| context | object | No | 问询上下文(可选) | JSON对象,包含相关声明ID等 |
| timeoutAt | string (ISO 8601) | Yes | 问询超时时间 | 发送时间+5分钟 |
| responseTo | string (UUID) | No | 关联的原问询ID(如果是回复) | 必须引用已存在的问询 |

**Indexes**:
- `inquiryId`: 唯一索引
- `targetAgents`: 索引 - 用于查找特定AI助手的问询
- `timeoutAt`: 索引 - 用于查找超时问询

**Constraints**:
- `targetAgents` 不能包含发送者自己
- 如果提供`responseTo`,必须引用未超时的问询
- `timeoutAt` 必须在发送时间之后

---

### Entity 4: AgentIdentity (AI助手身份)

**Description**: AI助手的身份信息，用于注册和管理

**Attributes**:

| Attribute | Type | Required | Description | Validation Rules |
|-----------|------|----------|-------------|------------------|
| name | string | Yes | AI助手唯一名称 | 1-50字符,仅允许字母、数字、连字符、下划线 |
| registeredAt | string (ISO 8601) | Yes | 注册时间戳 | ISO 8601格式,UTC时区 |
| lastSeen | string (ISO 8601) | Yes | 最后活跃时间戳 | ISO 8601格式,UTC时区 |
| status | AgentStatus | Yes | 状态 | 'active' 或 'inactive' |

**Indexes**:
- `name`: 唯一索引 - 用于快速查找AI助手

**Constraints**:
- `name`: 全局唯一,大小写敏感
- `registeredAt` ≤ `lastSeen`
- 如果`lastSeen`超过1小时,状态自动设为'inactive'

---

### Entity 5: ConflictNotification (冲突通知)

**Description**: 系统生成的冲突通知消息

**继承自**: Message (type = 'notification')

**Attributes**:

| Attribute | Type | Required | Description | Validation Rules |
|-----------|------|----------|-------------|------------------|
| notificationType | string | Yes | 通知类型 | 固定值'conflict' |
| conflictingAgents | string[] | Yes | 冲突的AI助手名称列表 | 至少2个 |
| conflictDetails | ConflictDetail[] | Yes | 冲突详情列表 | 非空数组 |
| priorityRule | string | Yes | 优先级规则说明 | 例如:"先声明者优先" |

**ConflictDetail 结构**:

| Attribute | Type | Description |
|-----------|------|-------------|
| agent | string | AI助手名称 |
| declarationId | string | 声明ID |
| filePath | string | 文件路径 |
| location | string | 位置描述 |

**Constraints**:
- `conflictingAgents` 中必须包含当前消息发送者
- `conflictDetails` 中的详情必须对应`conflictingAgents`

---

### Entity 6: Completion (完成声明)

**Description**: 标记修改完成的消息

**继承自**: Message (type = 'completion')

**Attributes**:

| Attribute | Type | Required | Description | Validation Rules |
|-----------|------|----------|-------------|------------------|
| declarationId | string (UUID) | Yes | 完成的声明ID | 必须引用已存在的声明 |
| actualChanges | string | Yes | 实际修改内容描述 | 1-1000字符 |
| completedAt | string (ISO 8601) | Yes | 完成时间戳 | ISO 8601格式,UTC时区 |

**Indexes**:
- `declarationId`: 索引 - 用于查找对应的声明

**Constraints**:
- `declarationId` 必须引用发送者自己的声明
- 引用的声明状态必须是'active'

## Relationships

### One-to-Many

- **AgentIdentity** to **Message**: 一个AI助手可以发送多条消息
  - Example: AgentIdentity "AI-UI-Dev" 可以有无数条 Message
  - 外键: Message.sender

- **ModificationDeclaration** to **Completion**: 一个声明对应最多一个完成声明
  - Example: 声明 "修改Header组件" 有一个对应的 "完成修改" 消息
  - 外键: Completion.declarationId

### Many-to-Many

- **Inquiry** ↔ **AgentIdentity**: 一个问询可以有多个目标AI助手，一个AI助手可以收到多个问询
  - 关联属性: Inquiry.targetAgents
  - 无需junction table，通过数组字段实现

### Self-Referential

- **Inquiry**: 问询可以回复另一个问询
  - 外键: Inquiry.responseTo
  - Example: AI助手A问AI助手B，B反问A以澄清问题

## State Transitions

### Message Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Active: 消息创建
    Active --> Completed: 完成操作(仅声明)
    Active --> Expired: 超时(声明4小时/问询5分钟)
    Active --> Resolved: 冲突解决(仅冲突通知)
    Completed --> [*]
    Expired --> [*]
    Resolved --> [*]
```

**State Descriptions**:
- **Active**: 消息处于活跃状态，参与系统逻辑
- **Completed**: 声明已标记为完成，不再参与冲突检测
- **Expired**: 消息已过期，不再参与任何逻辑
- **Resolved**: 冲突已解决，通知失效

**Transition Rules**:
- Active → Completed: 仅适用于类型为'declaration'的消息，需要对应的completion消息
- Active → Expired: 自动转换，声明超过4小时或问询超过5分钟
- Active → Resolved: 仅适用于'notification'类型，当冲突被解决时

### AgentIdentity Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Active: 注册
    Active --> Inactive: 超过1小时未活动
    Inactive --> Active: 重新活动
    Inactive --> [*]: 注销
```

**State Descriptions**:
- **Active**: AI助手活跃，最近1小时内有活动
- **Inactive**: AI助手不活跃，超过1小时未发送消息

**Transition Rules**:
- Active → Inactive: 自动转换，lastSeen超过1小时
- Inactive → Active: AI助手发送新消息，更新lastSeen

## Data Validation

### Business Rules

1. **名称唯一性**: AI助手名称必须全局唯一
   - Validation: 在注册时检查聊天室历史消息中的所有sender
   - Error message: "名称'{name}'已被使用，请选择不同的名称"

2. **修改位置范围**: startLine必须≤endLine
   - Validation: 在创建声明时检查
   - Error message: "起始行号({startLine})不能大于结束行号({endLine})"

3. **路径安全**: 文件路径必须在项目范围内
   - Validation: 检查路径不以'..开头或包含'/../'
   - Error message: "文件路径'{path}'不在项目范围内"

4. **声明时间有效性**: 预计完成时间不能晚于过期时间
   - Validation: estimatedCompletion ≤ expiresAt
   - Error message: "预计完成时间不能晚于声明过期时间(4小时)"

5. **问询目标有效性**: 问询目标必须包含已注册的AI助手
   - Validation: 检查targetAgents中的每个名称是否已注册
   - Error message: "目标AI助手'{name}'未注册"

6. **冲突位置检测**: 两个声明如果修改同一文件的重叠行号范围，则冲突
   - Validation:
     ```
     if (decl1.filePath === decl2.filePath) {
       if (decl1.startLine <= decl2.endLine && decl2.startLine <= decl1.endLine) {
         return true; // 冲突
       }
     }
     ```
   - Error message: "与AI助手{agent}的声明冲突: 文件{file}位置{location}"

### Data Integrity

- **Uniqueness**: Message.id (UUID), AgentIdentity.name
- **Referential Integrity**:
  - Completion.declarationId 必须引用有效的ModificationDeclaration.id
  - Inquiry.responseTo 必须引用有效的Inquiry.inquiryId
- **Cascading Rules**:
  - 当ModificationDeclaration被标记为Completed时，相关的ConflictNotification自动标记为Resolved
  - 当AgentIdentity被注销时，其所有消息保留(历史记录)

## Performance Considerations

### Query Patterns

- **Common Query 1**: 查询最近10条消息
  - 优化: 按timestamp降序索引，限制返回数量
  - 预期性能: O(log n + 10) ≈ O(log n)

- **Common Query 2**: 检测所有活跃声明的冲突
  - 优化: 使用(filePath, startLine, endLine)复合索引
  - 预期性能: O(m log n)，m为活跃声明数量(通常很小)

- **Reporting Queries**: 统计各AI助手的消息数量
  - 优化: 使用sender索引，必要时使用缓存
  - 预期性能: O(n)

### Scaling Strategy

- **Horizontal Scaling**: 系统设计为无状态，理论上可支持无限AI助手
  - 实际限制: 文件锁竞争，建议≤20个AI助手同时活跃

- **Partitioning**: 按时间归档旧消息
  - 策略: 每月创建新的聊天室文件(如chatroom-2026-02.md)
  - 查询: 优先查询当前月份文件，历史消息按需加载

- **Caching**:
  - 活跃声明列表: 缓存5分钟
  - AI助手身份列表: 缓存10分钟
  - 最近消息: 每次查询时缓存到内存

## Security Considerations

### Data Classification

- **Public**:
  - 聊天室文件内容(所有消息)
  - AI助手名称列表

- **Internal**:
  - 无内部数据(所有数据对项目成员可见)

- **Sensitive**:
  - 无敏感数据

- **PII**:
  - 无个人身份信息(AI助手名称是技术标识符)

### Encryption

- **At Rest**: 不加密(聊天室文件是纯文本，设计为人类可读)
- **In Transit**: 不适用(本地文件系统访问)
- **Field-Level**: 不需要(无敏感数据)

**Note**: 如果未来需要包含敏感信息(如API密钥、密码等)，应该使用单独的加密存储机制，不应该写入聊天室文件。

## Migration Strategy

### Versioning

- **Current Version**: 1.0
- **Previous Versions**: 无(初始版本)
- **Breaking Changes**: 无

### Backward Compatibility

**向后兼容性策略**:
1. **文件格式**: 新版本必须能读取旧版本的聊天室文件
2. **消息格式**: 新版本可以添加新的消息类型，但必须识别旧类型
3. **字段添加**: 新字段必须有默认值，旧版本忽略未知字段
4. **字段弃用**: 标记为deprecated但保留解析，至少保留2个大版本

**版本检测**:
- 在聊天室文件头部添加版本声明: `# AI Collaboration Chatroom v1.0`
- 未知版本警告: "警告: 聊天室文件版本{version}，可能不完全兼容"

### Rollback Plan

- **Can Rollback**: Yes
- **Rollback Procedure**:
  1. 如果新版本写入失败，文件锁会保护旧文件不被破坏
  2. 如果格式转换失败，保留备份文件(.bak)
  3. 恢复备份: `cp chatroom.md.bak chatroom.md`
- **Data Migration**: 不需要迁移(纯文本格式，工具直接读取)

## File Format Specification

### Chatroom File Structure

```markdown
# AI Collaboration Chatroom v1.0

## Messages

### [2026-02-09 14:30:00] AI-UI-Dev (join)

AI助手 "AI-UI-Dev" 已加入协作

---

### [2026-02-09 14:35:00] AI-UI-Dev (declaration)

**ID**: 550e8400-e29b-41d4-a716-446655440000
**文件**: src/components/Header.tsx
**位置**: 第50-60行
**功能**: 添加导航菜单响应式支持
**影响范围**: 仅Header组件
**预计完成**: 2026-02-09 15:00:00
**过期时间**: 2026-02-09 18:35:00
**状态**: active

#### 备注
将添加媒体查询以支持移动端布局

---

### [2026-02-09 14:40:00] AI-Backend-Dev (inquiry)

**ID**: 550e8400-e29b-41d4-a716-446655440001
**问询ID**: inquiry-001
**目标**: ["AI-UI-Dev"]
**问题**: Header组件的修改是否会影响API调用?
**超时**: 2026-02-09 14:45:00
**状态**: active

---

```

**格式规则**:
1. 文件头部: 版本声明
2. 消息分隔: `---` (3个或更多连字符)
3. 时间格式: `[YYYY-MM-DD HH:MM:SS]` (UTC)
4. 消息类型: 括号内标注 `(join)`, `(declaration)`, `(inquiry)` 等
5. 字段格式: `**字段名**: 值` (Markdown加粗+冒号)
6. 嵌套内容: 使用`####`子标题

**解析规则**:
- 消息边界: 正则表达式 `/^-{3,}\s*$/`
- 时间戳提取: 正则表达式 `/^\[(\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2})\]/`
- 类型提取: 正则表达式 `/\((join|declaration|inquiry|response|notification|completion)\)/`
- 字段提取: 正则表达式 `/^\*\*([^*]+)\*\*:\s*(.+)$/`
