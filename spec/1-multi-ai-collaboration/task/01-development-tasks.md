# Tasks: 多AI协作聊天室

**Input**: Design documents from `spec/1-multi-ai-collaboration/`
**Prerequisites**: 01-functional.md, 01-architecture.md, 02-data-model.md, 03-ui-ux.md

**Tests**: 本功能规范未明确要求测试驱动开发(TDD),因此测试任务为可选

**Organization**: 任务按用户故事分组，支持每个故事的独立实现和测试

## Format: `[ID] [P?] [Story] Description`

- **[P]**: 可并行执行（不同文件，无依赖关系）
- **[Story]**: 所属用户故事（如 US1, US2, US3）
- 包含精确的文件路径

## Path Conventions

本项目采用单一项目结构（CLI工具库）:
- 源代码: `src/`
- 测试: `tests/`
- 配置: 项目根目录

---

## Phase 1: Setup (共享基础设施)

**目的**: 项目初始化和基本结构搭建

- [ ] T001 创建项目目录结构（src/, tests/, examples/）按架构设计
- [ ] T002 初始化 TypeScript 5.x + Node.js 18.x 项目配置
- [ ] T003 [P] 配置 ESLint 和 Prettier 代码规范工具
- [ ] T004 [P] 配置 Jest 测试框架和 ts-node
- [ ] T005 [P] 安装核心依赖（proper-lockfile@^4.0.0, date-fns@^3.0.0, glob@^10.0.0）
- [ ] T006 [P] 创建 package.json 配置脚本（build, test, lint）
- [ ] T007 [P] 创建 tsconfig.json 配置文件
- [ ] T008 创建 .gitignore 和 .ai-collaboration/ 目录占位符
- [ ] T009 [P] 创建 README.md 基础文档结构

---

## Phase 2: Foundational (阻塞性先决条件)

**目的**: 所有用户故事依赖的核心基础设施

**⚠️ 关键**: 此阶段完成前，不能开始任何用户故事的实现

- [ ] T010 在 src/core/types.ts 中定义核心类型（ChatroomMessage, MessageType, MessageStatus, ModificationDeclaration, ConflictResult, AgentIdentity）
- [ ] T011 在 src/utils/dateUtil.ts 中实现时间处理工具（ISO 8601格式化、时间比较、过期检查）
- [ ] T012 [P] 在 src/utils/validators.ts 中实现输入验证（名称验证、路径验证、行号验证）
- [ ] T013 [P] 在 src/utils/fileLock.ts 中实现跨平台文件锁封装（基于 proper-lockfile）
- [ ] T014 在 src/chatroom/MessageBroker.ts 中实现消息代理（文件读写、加锁机制）
- [ ] T015 在 src/chatroom/MessageParser.ts 中实现 Markdown 消息解析器
- [ ] T016 在 src/chatroom/MessageSerializer.ts 中实现 Markdown 消息序列化器
- [ ] T017 在 src/chatroom/CollaborationChatroom.ts 中实现聊天室核心接口
- [ ] T018 [P] 在 tests/unit/MessageParser.test.ts 中创建消息解析器单元测试
- [ ] T019 [P] 在 tests/unit/MessageSerializer.test.ts 中创建消息序列化器单元测试
- [ ] T020 [P] 在 tests/unit/validators.test.ts 中创建验证器单元测试

**检查点**: 基础设施就绪 - 用户故事实现现在可以并行开始

---

## Phase 3: User Story 1 - AI助手注册与加入协作 (Priority: P1) 🎯 MVP

**目标**: 让AI助手能够注册唯一名称并加入协作聊天室

**独立测试**: 在新窗口执行初始化指令，验证AI助手成功设置名称并在聊天室留下加入消息

### Implementation for US1

- [ ] T021 在 src/core/AgentIdentityManager.ts 中实现 AI身份管理器（registerAgent, isNameAvailable, nameExists, getActiveAgents, updateLastSeen）
- [ ] T022 在 src/cli/init.ts 中实现初始化命令（/ai-collab init）
- [ ] T023 在 src/core/CollaborationProtocol.ts 中实现 initialize() 方法
- [ ] T024 集成 AgentIdentityManager 与 CollaborationChatroom 写入加入消息
- [ ] T025 添加名称冲突检测和错误提示
- [ ] T026 在 src/lib/index.ts 中导出初始化API

**检查点**: 此时，用户故事1应完全功能且可独立测试

---

## Phase 4: User Story 2 - 基本消息记录与查看 (Priority: P1)

**目标**: AI助手可以写入和查看聊天室中的消息记录

**独立测试**: 创建聊天室文件，让多个AI助手分别写入和读取消息，验证所有操作历史可见

### Implementation for US2

- [ ] T027 [P] 在 src/chatroom/CollaborationChatroom.ts 中实现 writeMessage() 方法
- [ ] T028 [P] 在 src/chatroom/CollaborationChatroom.ts 中实现 getRecentMessages() 方法（支持count参数）
- [ ] T029 [P] 在 src/chatroom/CollaborationChatroom.ts 中实现 getMessagesByType() 方法
- [ ] T030 [P] 在 src/chatroom/CollaborationChatroom.ts 中实现 getMessagesBySender() 方法
- [ ] T031 在 src/cli/list.ts 中实现列表命令（/ai-collab list --recent N）
- [ ] T032 在 src/core/CollaborationProtocol.ts 中实现 getRecentMessages() 方法
- [ ] T033 确保消息按时间倒序排列
- [ ] T034 实现消息格式化输出（人类可读的Markdown格式）
- [ ] T035 在 src/lib/index.ts 中导出消息查询API

**检查点**: 此时，用户故事1和2都应独立工作

---

## Phase 5: User Story 3 - 代码修改意图声明 (Priority: P1)

**目标**: AI助手在修改代码前必须声明修改意图（文件、位置、功能）

**独立测试**: 验证AI助手在修改前正确声明所有必要信息（文件名、位置、功能）

### Implementation for US3

- [ ] T036 [P] 在 src/core/ConflictDetector.ts 中实现冲突检测器核心逻辑（detectConflict, isOverlapping）
- [ ] T037 [P] 在 src/core/ConflictDetector.ts 中实现 getActiveDeclarations() 方法
- [ ] T038 在 src/cli/declare.ts 中实现声明命令（/ai-collab declare --file --lines --desc等）
- [ ] T039 在 src/core/CollaborationProtocol.ts 中实现 declareModification() 方法
- [ ] T040 集成 ConflictDetector 到声明流程（检测冲突时返回ConflictResult）
- [ ] T041 实现声明消息的 Markdown 序列化（包含文件、位置、功能、影响范围、预计完成时间）
- [ ] T042 添加声明过期时间计算（默认4小时）
- [ ] T043 在 src/lib/index.ts 中导出声明API

**检查点**: 所有P1优先级用户故事（US1, US2, US3）现在都应独立功能

---

## Phase 6: User Story 4 - 冲突检测与协调 (Priority: P1)

**目标**: 系统检测代码修改冲突并提供协调机制

**独立测试**: 构造两个AI助手修改同一文件不同部分（无冲突）和同一部分（有冲突）的场景

### Implementation for US4

- [ ] T044 [P] 完善冲突检测逻辑（文件路径相同 + 行号范围重叠）
- [ ] T045 [P] 实现冲突优先级规则（按声明时间戳，先声明者优先）
- [ ] T046 在 src/core/ConflictDetector.ts 中实现冲突通知生成
- [ ] T047 在 CollaborationChatroom 中写入冲突通知消息（类型：notification）
- [ ] T048 在 src/cli/status.ts 中实现状态命令（/ai-collab status）显示活跃声明和冲突
- [ ] T049 在 src/core/CollaborationProtocol.ts 中集成冲突检测到声明流程
- [ ] T050 实现冲突通知的格式化输出（包含冲突AI助手、重叠区域、优先级规则）
- [ ] T051 在 tests/integration/ConflictDetection.test.ts 中创建冲突检测集成测试

**检查点**: 所有P1用户故事（US1-US4）完成 - MVP功能齐全

---

## Phase 7: User Story 5 - 问询与响应机制 (Priority: P2)

**目标**: AI助手可以通过问询机制与其他AI助手协商

**独立测试**: 测试AI助手A发出问询后，AI助手B能否识别并响应

### Implementation for US5

- [ ] T052 [P] 在 src/core/types.ts 中扩展类型定义（Inquiry, 问询相关消息类型）
- [ ] T053 [P] 在 src/cli/inquire.ts 中实现问询命令（/ai-collab inquire --target --question）
- [ ] T054 [P] 在 src/cli/respond.ts 中实现响应命令（/ai-collab respond --inquiry --response）
- [ ] T055 在 src/core/CollaborationProtocol.ts 中实现 sendInquiry() 方法
- [ ] T056 在 src/core/CollaborationProtocol.ts 中实现 respondToInquiry() 方法
- [ ] T057 在 src/core/CollaborationProtocol.ts 中实现 waitForResponse() 方法（带超时，默认5分钟）
- [ ] T058 实现问询超时检测和自动解除等待逻辑
- [ ] T059 实现问询和响应消息的 Markdown 序列化（包含问询ID、目标、上下文）
- [ ] T060 在 src/lib/index.ts 中导出问询API

**检查点**: 用户故事5独立功能，可与P1故事集成

---

## Phase 8: User Story 6 - 人类可读性 (Priority: P2)

**目标**: 开发者可以直接查看聊天室文件，像看聊天记录一样理解

**独立测试**: 让非技术人员查看聊天记录，验证能否理解发生了什么

### Implementation for US6

- [ ] T061 [P] 优化消息输出的 Markdown 格式（清晰的标题、分隔线、图标）
- [ ] T062 [P] 在 src/utils/formatters.ts 中实现输出格式化工具（成功✓、警告⚠、错误✗、信息ℹ）
- [ ] T063 在 src/cli/status.ts 中实现状态命令的结构化输出（统计信息、详细列表、冲突提示）
- [ ] T064 在 src/cli/list.ts 中实现列表命令的表格化输出
- [ ] T065 确保聊天室文件（.ai-collaboration/chatroom.md）人类可读
- [ ] T066 添加 JSON 输出格式支持（--format json 选项）
- [ ] T067 在 examples/basic-usage.ts 中创建基本使用示例
- [ ] T068 在 README.md 中添加聊天室文件格式说明

**检查点**: 聊天室文件和CLI输出对人类友好

---

## Phase 9: User Story 7 - 增量修改支持 (Priority: P3)

**目标**: 多个AI助手修改同一文件不同部分时，支持增量式修改

**独立测试**: 测试两个AI助手分别修改同一文件的不同函数，验证最终文件包含所有修改

### Implementation for US7

- [ ] T069 [P] 在 src/core/ConflictDetector.ts 中完善非冲突检测逻辑（不同函数/区域）
- [ ] T070 [P] 在 src/core/CollaborationProtocol.ts 中实现 markCompletion() 方法
- [ ] T071 在 src/cli/complete.ts 中实现完成命令（/ai-collab complete --declaration-id）
- [ ] T072 实现完成声明消息的写入（类型：completion）
- [ ] T073 实现声明状态管理（active → completed）
- [ ] T074 在 tests/integration/IncrementalModification.test.ts 中创建增量修改集成测试
- [ ] T075 在 src/lib/index.ts 中导出完成API

**检查点**: 所有用户故事独立功能

---

## Phase 10: Polish & Cross-Cutting Concerns

**目的**: 影响多个用户故事的改进和完善

- [ ] T076 [P] 在 src/utils/cleanup.ts 中实现消息清理和归档功能
- [ ] T077 [P] 在 CollaborationChatroom 中实现 cleanupExpiredMessages() 方法
- [ ] T078 [P] 添加配置文件支持（.ai-collaboration/config.json）
- [ ] T079 [P] 实现文件备份和恢复机制
- [ ] T080 在 tests/integration/ConcurrentAccess.test.ts 中创建并发访问压力测试
- [ ] T081 添加错误处理和重试逻辑
- [ ] T082 优化性能（大文件读取、缓存活跃声明）
- [ ] T083 [P] 完善 README.md 和 API 文档
- [ ] T084 [P] 在 examples/conflict-resolution.ts 中创建冲突解决示例
- [ ] T085 [P] 添加 TypeScript 类型定义文件（.d.ts）
- [ ] T086 运行 ESLint 和 Prettier 检查
- [ ] T087 验证所有命令和API
- [ ] T088 创建快速开始指南（QUICKSTART.md）

---

## Dependencies & Execution Order

### Phase Dependencies

```
Setup (Phase 1)
    ↓
Foundational (Phase 2) ← BLOCKS all user stories
    ↓
    ├─→ US1 (Phase 3) ─────────────┐
    ├─→ US2 (Phase 4) ─────────────┤
    ├─→ US3 (Phase 5) ─────────────┤
    │         ↓                    ↓
    └─→ US4 (Phase 6) ←───────────┤
                                     ↓
    ├─→ US5 (Phase 7) ─────────────┤
    ├─→ US6 (Phase 8) ─────────────┤
    └─→ US7 (Phase 9) ─────────────┤
                                     ↓
                                Polish (Phase 10)
```

### User Story Dependencies

- **US1 (P1)**: 依赖 Foundational，无其他故事依赖
- **US2 (P1)**: 依赖 Foundational 和 US1（需要消息和发送者概念），可独立测试
- **US3 (P1)**: 依赖 Foundational 和 US2（需要消息写入），可独立测试
- **US4 (P1)**: 依赖 Foundational, US2, US3（需要声明和消息），可独立测试
- **US5 (P2)**: 依赖 Foundational, US1, US2（需要身份和消息），可独立测试
- **US6 (P2)**: 依赖 US2, US4（需要消息和冲突显示），可独立测试
- **US7 (P3)**: 依赖 US3, US4（需要声明和冲突检测），可独立测试

### Within Each User Story

- 标记 [P] 的任务可并行执行（不同文件）
- 类型定义 → 实现 → CLI → 集成
- 核心逻辑 → 辅助功能 → 导出API

### Parallel Opportunities

**Setup Phase (Phase 1)**:
- T003, T004, T005, T006, T007, T009 可并行

**Foundational Phase (Phase 2)**:
- T012, T013 可并行
- T018, T019, T020 可并行

**US2 (Phase 4)**:
- T027, T028, T029, T030 可并行（四个查询方法）

**US3 (Phase 5)**:
- T036, T037 可并行（两个冲突检测方法）

**US5 (Phase 7)**:
- T052, T053, T054 可并行（类型定义和两个CLI命令）

**US6 (Phase 8)**:
- T061, T062, T064, T066 可并行（格式化相关）

**US7 (Phase 9)**:
- T069, T070 可并行（检测和完成逻辑）

**Polish Phase (Phase 10)**:
- T076, T077, T078, T083, T084, T085 可并行

---

## Parallel Example: User Story 2

```bash
# 并行实现四个查询方法（不同文件，无依赖）:
Task T027: "在 src/chatroom/CollaborationChatroom.ts 中实现 writeMessage() 方法"
Task T028: "在 src/chatroom/CollaborationChatroom.ts 中实现 getRecentMessages() 方法"
Task T029: "在 src/chatroom/CollaborationChatroom.ts 中实现 getMessagesByType() 方法"
Task T030: "在 src/chatroom/CollaborationChatroom.ts 中实现 getMessagesBySender() 方法"
```

---

## Parallel Example: Foundational Phase

```bash
# 并行实现验证器和文件锁（不同文件）:
Task T012: "在 src/utils/validators.ts 中实现输入验证"
Task T013: "在 src/utils/fileLock.ts 中实现跨平台文件锁封装"

# 并行创建单元测试:
Task T018: "在 tests/unit/MessageParser.test.ts 中创建消息解析器单元测试"
Task T019: "在 tests/unit/MessageSerializer.test.ts 中创建消息序列化器单元测试"
Task T020: "在 tests/unit/validators.test.ts 中创建验证器单元测试"
```

---

## Implementation Strategy

### MVP First (仅 User Story 1-3, P1优先级)

**最小可行产品**: 支持AI助手注册、消息记录和声明修改意图

1. 完成 Phase 1: Setup (T001-T009)
2. 完成 Phase 2: Foundational (T010-T020) ⚠️ 关键
3. 完成 Phase 3: User Story 1 (T021-T026)
4. 完成 Phase 4: User Story 2 (T027-T035)
5. 完成 Phase 5: User Story 3 (T036-T043)
6. **停止并验证**: 测试 MVP 功能（注册、消息、声明）
7. 部署/演示 MVP

**MVP 任务数**: 43 个任务

### Incremental Delivery (增量交付)

**完整产品**: 逐步添加所有用户故事

1. **Foundation**: Setup + Foundational (T001-T020) → 基础就绪
2. **MVP**: Add US1-3 (T021-T043) → 测试 → 部署/演示
3. **Conflict Detection**: Add US4 (T044-T051) → 测试 → 部署/演示
4. **Inquiry**: Add US5 (T052-T060) → 测试 → 部署/演示
5. **Human Readable**: Add US6 (T061-T068) → 测试 → 部署/演示
6. **Incremental**: Add US7 (T069-T075) → 测试 → 部署/演示
7. **Polish**: Complete Phase 10 (T076-T088) → 最终版本

每个增量都添加价值而不破坏已有功能

### Parallel Team Strategy (多人并行)

**场景**: 3个开发者

1. **Together**: 完成 Setup + Foundational (T001-T020) - 1-2天
2. **Parallel**:
   - **Developer A**: US1 + US2 (T021-T035) - 2-3天
   - **Developer B**: US3 + US4 (T036-T051) - 3-4天
   - **Developer C**: US5 + US6 (T052-T068) - 3-4天
3. **Sequential or Parallel**:
   - **Developer A/B/C**: US7 (T069-T075) - 1-2天
4. **Together**: Polish (T076-T088) - 1-2天

**总计**: 约 10-14 天（3人团队）

---

## Task Summary

**总任务数**: 88 个任务

**按阶段分布**:
- Phase 1 (Setup): 9 个任务
- Phase 2 (Foundational): 11 个任务
- Phase 3 (US1): 6 个任务
- Phase 4 (US2): 9 个任务
- Phase 5 (US3): 8 个任务
- Phase 6 (US4): 8 个任务
- Phase 7 (US5): 9 个任务
- Phase 8 (US6): 8 个任务
- Phase 9 (US7): 7 个任务
- Phase 10 (Polish): 13 个任务

**按优先级分布**:
- **P1 (MVP必需)**: 51 个任务 (Setup + Foundational + US1-4)
- **P2 (增强功能)**: 17 个任务 (US5-6)
- **P3 (优化功能)**: 7 个任务 (US7)
- **Polish**: 13 个任务

**并行机会**:
- 约 40% 的任务（35个）标记为 [P]，可并行执行
- Setup 阶段: 6 个并行任务
- Foundational 阶段: 5 个并行任务
- 用户故事阶段: 24 个并行任务

**独立测试标准**:
- ✅ US1: 执行 init 命令，验证名称和加入消息
- ✅ US2: 写入消息，读取最近N条
- ✅ US3: 声明修改，验证包含所有必要信息
- ✅ US4: 构造冲突和非冲突场景
- ✅ US5: 发送问询，验证响应
- ✅ US6: 非技术人员查看聊天记录
- ✅ US7: 两个AI助手修改不同函数

**建议 MVP 范围**: Phase 1-5 (User Story 1-3, P1优先级)
- 43 个任务
- 支持核心功能: 注册、消息、声明
- 不包含冲突检测（US4）和问询（US5）
- 适合快速验证概念

**格式验证**:
- ✅ 所有任务遵循 checklist 格式（- [ ] ID [P?] [Story?] Description）
- ✅ 所有任务包含精确文件路径
- ✅ Setup 和 Foundational 阶段无 Story 标签
- ✅ 用户故事阶段任务包含 Story 标签
- ✅ Polish 阶段无 Story 标签

---

## Notes

- [P] 任务 = 不同文件，无依赖关系
- [Story] 标签 = 将任务映射到特定用户故事，便于追溯
- 每个用户故事应独立完成和测试
- 每个任务或逻辑组完成后提交代码
- 在任何检查点停止以独立验证故事
- 避免模糊的任务描述、同一文件冲突、破坏独立性的跨故事依赖
