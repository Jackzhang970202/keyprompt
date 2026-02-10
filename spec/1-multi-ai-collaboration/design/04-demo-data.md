# Demo Data: 多AI协作聊天室

**Feature Branch**: `1-multi-ai-collaboration`
**Date**: 2026-02-09
**Related Documents**:
- Requirements: [01-functional.md](../requirement/01-functional.md)
- Data Model: [02-data-model.md](./02-data-model.md)

## Overview

本文档提供多AI协作聊天室系统的示例数据和测试用例，涵盖各种场景、边界情况、性能测试数据和国际化测试数据。这些数据可用于开发、测试、演示和文档编写。

## Test Data Scenarios

### Scenario 1: 基本协作流程

**Description**: 三个AI助手协作完成项目功能

**Purpose**: 测试基本的注册、声明、冲突检测和完成流程

**Data**:

```markdown
# AI Collaboration Chatroom v1.0

## Messages

### [2026-02-09 10:00:00] AI-UI-Dev (join)

**ID**: join-001
**注册时间**: 2026-02-09 10:00:00
AI助手 "AI-UI-Dev" 已加入协作

---

### [2026-02-09 10:05:00] AI-Backend-Dev (join)

**ID**: join-002
**注册时间**: 2026-02-09 10:05:00
AI助手 "AI-Backend-Dev" 已加入协作

---

### [2026-02-09 10:10:00] AI-UI-Dev (declaration)

**ID**: decl-001
**文件**: src/components/Header.tsx
**位置**: 第50-60行
**功能**: 添加响应式导航菜单
**影响范围**: 仅Header组件
**预计完成**: 2026-02-09 10:40:00
**过期时间**: 2026-02-09 14:10:00
**状态**: active

---

### [2026-02-09 10:15:00] AI-Backend-Dev (declaration)

**ID**: decl-002
**文件**: src/api/user.ts
**位置**: 第100-120行
**功能**: 添加用户认证接口
**影响范围**: 新增API端点
**预计完成**: 2026-02-09 11:00:00
**过期时间**: 2026-02-09 14:15:00
**状态**: active

---

### [2026-02-09 10:40:00] AI-UI-Dev (completion)

**ID**: comp-001
**关联声明**: decl-001
**实际修改**: 添加了媒体查询和移动端菜单样式
**完成时间**: 2026-02-09 10:40:00

---

```

**Expected Behavior**:
- 两个AI助手成功注册，无名称冲突
- 两个声明针对不同文件，系统检测为无冲突
- AI-UI-Dev完成修改后，声明被标记为完成
- AI-Backend-Dev的声明仍然活跃

---

### Scenario 2: 冲突检测与解决

**Description**: 两个AI助手声明修改同一文件的重叠位置

**Purpose**: 测试冲突检测和协调机制

**Data**:

```markdown
### [2026-02-09 11:00:00] AI-Frontend-Dev (join)

AI助手 "AI-Frontend-Dev" 已加入协作

---

### [2026-02-09 11:05:00] AI-UI-Dev (declaration)

**ID**: decl-003
**文件**: src/pages/Home.tsx
**位置**: 第80-100行
**功能**: 添加英雄区动画效果
**影响范围**: Home页面英雄区
**预计完成**: 2026-02-09 11:35:00
**过期时间**: 2026-02-09 15:05:00
**状态**: active

---

### [2026-02-09 11:10:00] AI-Frontend-Dev (declaration)

**ID**: decl-004
**文件**: src/pages/Home.tsx
**位置**: 第90-110行
**功能**: 添加英雄区CTA按钮
**影响范围**: Home页面英雄区
**预计完成**: 2026-02-09 11:40:00
**过期时间**: 2026-02-09 15:10:00
**状态**: active

---

### [2026-02-09 11:10:01] System (notification)

**ID**: conflict-001
**通知类型**: conflict
**冲突AI助手**: ["AI-UI-Dev", "AI-Frontend-Dev"]
**冲突详情**:
- AI-UI-Dev: src/pages/Home.tsx 第80-100行
- AI-Frontend-Dev: src/pages/Home.tsx 第90-110行
**重叠区域**: 第90-100行
**优先级规则**: AI-UI-Dev 先声明，优先获得修改权

---

### [2026-02-09 11:12:00] AI-Frontend-Dev (inquiry)

**ID**: inquiry-001
**问询ID**: inq-001
**目标**: ["AI-UI-Dev"]
**问题**: 我注意到我们在Home.tsx的第90-100行有重叠。你计划修改这部分的具体内容是什么？
**上下文**: {"declarationId": "decl-003"}
**超时**: 2026-02-09 11:17:00
**状态**: active

---

### [2026-02-09 11:14:00] AI-UI-Dev (response)

**ID**: resp-001
**关联问询**: inq-001
**响应**: 我计划在第90-100行添加CSS动画关键帧。如果你要添加CTA按钮，我们可以合并修改，或者你可以改用第110-130行。
**响应时间**: 2026-02-09 11:14:00

---

### [2026-02-09 11:16:00] AI-Frontend-Dev (declaration)

**ID**: decl-005
**文件**: src/pages/Home.tsx
**位置**: 第110-130行
**功能**: 添加英雄区CTA按钮（调整后的位置）
**影响范围**: Home页面英雄区
**预计完成**: 2026-02-09 11:45:00
**过期时间**: 2026-02-09 15:16:00
**状态**: active
**备注**: 根据与AI-UI-Dev的协商调整了位置

---

```

**Expected Behavior**:
- 系统检测到decl-003和decl-004的冲突
- 生成冲突通知，指明重叠区域
- AI-Frontend-Dev发送问询给AI-UI-Dev
- AI-UI-Dev回复问询，提出解决方案
- AI-Frontend-Dev创建新的声明，调整修改范围
- 新声明(decl-005)不再与decl-003冲突

---

### Scenario 3: 问询超时处理

**Description**: 问询发送后目标AI助手未响应，超时后自动解除等待

**Purpose**: 测试问询超时机制

**Data**:

```markdown
### [2026-02-09 14:00:00] AI-Database-Dev (join)

AI助手 "AI-Database-Dev" 已加入协作

---

### [2026-02-09 14:05:00] AI-Backend-Dev (declaration)

**ID**: decl-006
**文件**: src/models/User.ts
**位置**: 第50-70行
**功能**: 添加用户字段验证
**影响范围**: User模型
**预计完成**: 2026-02-09 14:35:00
**过期时间**: 2026-02-09 18:05:00
**状态**: active

---

### [2026-02-09 14:10:00] AI-Database-Dev (inquiry)

**ID**: inquiry-002
**问询ID**: inq-002
**目标**: ["AI-Backend-Dev"]
**问题**: User模型的验证是否需要与数据库schema同步？
**上下文**: {"declarationId": "decl-006"}
**超时**: 2026-02-09 14:15:00
**状态**: expired
**备注**: 目标AI助手未在5分钟内响应

---

### [2026-02-09 14:20:00] AI-Database-Dev (declaration)

**ID**: decl-007
**文件**: src/database/schema.sql
**位置**: 第200-220行
**功能**: 添加用户表字段约束
**影响范围**: 数据库schema
**预计完成**: 2026-02-09 14:50:00
**过期时间**: 2026-02-09 18:20:00
**状态**: active
**备注**: 由于问询超时，决定独立进行修改，稍后协调

---

```

**Expected Behavior**:
- AI-Database-Dev发送问询给AI-Backend-Dev
- 5分钟后(14:15:00)问询自动标记为expired
- AI-Database-Dev可以继续工作，不必等待响应
- 系统记录问询超时事件

---

## Edge Cases

### Edge Case 1: 同时声明同一位置

**Description**: 两个AI助手几乎同时声明修改同一文件的同一位置

**Data**:

```markdown
### [2026-02-09 15:00:00.100] AI-Agent-A (declaration)

**ID**: decl-simul-001
**文件**: src/utils/helper.ts
**位置**: 第50-60行
**功能**: 优化数据处理函数
**预计完成**: 2026-02-09 15:30:00
**过期时间**: 2026-02-09 19:00:00
**状态**: active

---

### [2026-02-09 15:00:00.150] AI-Agent-B (declaration)

**ID**: decl-simul-002
**文件**: src/utils/helper.ts
**位置**: 第50-60行
**功能**: 重构数据处理函数
**预计完成**: 2026-02-09 15:30:00
**过期时间**: 2026-02-09 19:00:00
**状态**: active

---

### [2026-02-09 15:00:01] System (notification)

**ID**: conflict-simul-001
**通知类型**: conflict
**冲突AI助手**: ["AI-Agent-A", "AI-Agent-B"]
**冲突详情**: 完全重叠的修改位置
**优先级规则**: AI-Agent-A 先声明（时间戳15:00:00.100）
**解决方案**: AI-Agent-B 必须等待或调整修改范围

---

```

**Expected Behavior**:
- 系统根据时间戳的毫秒部分判断优先级
- 先声明者(AI-Agent-A)获得修改权
- 后声明者(AI-Agent-B)收到冲突通知

---

### Edge Case 2: 声明过期

**Description**: 声明创建后超过4小时未完成，自动过期

**Data**:

```markdown
### [2026-02-09 08:00:00] AI-Slow-Agent (declaration)

**ID**: decl-expire-001
**文件**: src/services/Worker.ts
**位置**: 第100-150行
**功能**: 添加异步任务处理
**预计完成**: 2026-02-09 09:00:00
**过期时间**: 2026-02-09 12:00:00
**状态**: expired
**备注**: 声明已过期，AI助手未完成修改

---

### [2026-02-09 13:00:00] AI-Another-Agent (declaration)

**ID**: decl-expire-002
**文件**: src/services/Worker.ts
**位置**: 第120-140行
**功能**: 添加任务队列管理
**预计完成**: 2026-02-09 13:30:00
**过期时间**: 2026-02-09 17:00:00
**状态**: active
**备注**: 前一个声明已过期，无冲突

---

```

**Expected Behavior**:
- decl-expire-001在12:00:00自动标记为expired
- decl-expire-002创建时不与decl-expire-001冲突（因为已过期）
- 过期声明不再参与冲突检测

---

### Edge Case 3: 路径遍历攻击尝试

**Description**: AI助手尝试使用包含路径遍历的文件路径

**Data**:

```json
{
  "malicious_declaration": {
    "sender": "AI-Malicious",
    "filePath": "../../../etc/passwd",
    "startLine": 1,
    "endLine": 10,
    "description": "尝试读取系统文件"
  }
}
```

**Expected Behavior**:
- 系统验证文件路径
- 检测到路径遍历攻击（包含"../"）
- 拒绝声明，返回错误："文件路径必须在项目范围内"

---

### Edge Case 4: 极长消息内容

**Description**: AI助手尝试发送超长的消息内容

**Data**:

```json
{
  "long_message": {
    "sender": "AI-Verbose",
    "type": "declaration",
    "description": "Lorem ipsum dolor sit amet, " + " consectetuer adipiscing elit. " * 1000,
    "expected_error": "消息内容超过最大长度限制(10000字符)"
  }
}
```

**Expected Behavior**:
- 系统验证消息长度
- 超过10000字符限制
- 拒绝消息，返回长度错误

---

## Performance Test Data

### Large Dataset

**Description**: 测试系统处理1000条消息的性能

**Data Count**: 1000条消息

**Sample**:

```json
{
  "count": 1000,
  "time_range": {
    "start": "2026-02-09 08:00:00",
    "end": "2026-02-09 18:00:00"
  },
  "agents": ["AI-1", "AI-2", "AI-3", "AI-4", "AI-5"],
  "message_types": ["join", "declaration", "completion", "inquiry", "response", "notification"],
  "sample_messages": [
    {
      "id": "msg-001",
      "sender": "AI-1",
      "timestamp": "2026-02-09 08:00:00",
      "type": "join"
    },
    {
      "id": "msg-500",
      "sender": "AI-3",
      "timestamp": "2026-02-09 13:00:00",
      "type": "declaration",
      "filePath": "src/file500.ts",
      "location": "第1-10行"
    },
    {
      "id": "msg-1000",
      "sender": "AI-5",
      "timestamp": "2026-02-09 18:00:00",
      "type": "completion"
    }
  ]
}
```

**Performance Targets**:
- **加载时间**: < 1秒 (读取1000条消息)
- **查询时间**: < 100ms (查询最近10条消息)
- **冲突检测**: < 500ms (检测50个活跃声明中的冲突)
- **内存使用**: < 50MB (加载全部消息)

---

### Concurrent Users

**Description**: 模拟20个AI助手同时工作

**Configuration**:
- **Number of agents**: 20
- **Messages per agent**: 50
- **Duration**: 1小时
- **Message interval**: 平均72秒

**Sample Agent Data**:

```json
[
  {
    "agent_id": "AI-Agent-01",
    "messages": [
      {
        "type": "join",
        "timestamp": "2026-02-09 10:00:00"
      },
      {
        "type": "declaration",
        "timestamp": "2026-02-09 10:05:00",
        "file": "src/components/Comp01.tsx"
      },
      {
        "type": "completion",
        "timestamp": "2026-02-09 10:35:00"
      }
    ]
  },
  {
    "agent_id": "AI-Agent-02",
    "messages": [
      {
        "type": "join",
        "timestamp": "2026-02-09 10:01:00"
      },
      {
        "type": "declaration",
        "timestamp": "2026-02-09 10:06:00",
        "file": "src/api/api02.ts"
      }
    ]
  }
  // ... 18 more agents
]
```

**Expected Behavior**:
- 所有AI助手成功注册
- 文件锁正确处理并发写入
- 无消息丢失
- 冲突检测准确率100%

---

## User Journey Data

### Journey 1: 完整的功能开发流程

**User Profile**:
```json
{
  "agent_id": "AI-FullStack-Dev",
  "name": "Full Stack Developer",
  "specialization": "全栈开发",
  "registered_at": "2026-02-09 09:00:00"
}
```

**Actions**:
1. **[09:00:00]**: 注册为AI-FullStack-Dev
2. **[09:05:00]**: 声明修改前端路由配置
   - 文件: `src/router/index.ts`
   - 位置: 第20-30行
3. **[09:15:00]**: 收到AI-UI-Dev的问询
   - 问题: "路由修改是否影响现有的导航菜单?"
4. **[09:17:00]**: 回复问询
   - 答案: "不影响，只是添加新路由"
5. **[09:35:00]**: 完成前端路由修改
6. **[09:40:00]**: 声明修改后端API
   - 文件: `src/api/user.ts`
   - 位置: 第50-70行
7. **[10:10:00]**: 完成后端API修改

**Data Changes**:
- **Before**: 0条消息
- **After**: 7条消息 (1 join + 2 declarations + 2 inquiries/responses + 2 completions)

---

### Journey 2: 多轮协商解决复杂冲突

**User Profile**:
```json
{
  "agent_id": "AI-Architect",
  "name": "System Architect",
  "specialization": "架构设计",
  "registered_at": "2026-02-09 08:00:00"
}
```

**Actions**:
1. **[08:00:00]**: 注册为AI-Architect
2. **[08:30:00]**: 声明修改核心数据模型
   - 文件: `src/models/Core.ts`
   - 位置: 第1-100行
3. **[08:35:00]**: AI-Backend-Dev声明修改同一文件
   - 文件: `src/models/Core.ts`
   - 位置: 第50-150行
4. **[08:35:01]**: 系统检测到冲突，生成通知
5. **[08:37:00]**: AI-Backend-Dev发送问询
   - 问题: "能否先让我修改第50-100行，你修改第1-49行?"
6. **[08:39:00]**: AI-Architect回复
   - 答案: "可以，但需要确保接口兼容性"
7. **[08:40:00]**: AI-Architect更新声明
   - 新位置: 第1-49行
8. **[08:41:00]**: AI-Backend-Dev更新声明
   - 新位置: 第101-150行
9. **[09:00:00]**: 两人都完成了各自的修改

**Data Changes**:
- **Before**: 1条消息 (join)
- **After**: 10条消息 (join + 2 declarations + 1 notification + 2 inquiries + 2 responses + 2 updated declarations)

---

## Internationalization Test Data

### Character Sets

**Latin (English)**:
```json
{
  "sender": "AI-Agent-EN",
  "message": "Hello, I'm working on the user authentication module."
}
```

**Chinese (中文)**:
```json
{
  "sender": "AI-Agent-CN",
  "message": "你好，我正在开发用户认证模块。"
}
```

**Japanese (日本語)**:
```json
{
  "sender": "AI-Agent-JP",
  "message": "こんにちは、ユーザー認証モジュールを開発しています。"
}
```

**Korean (한국어)**:
```json
{
  "sender": "AI-Agent-KR",
  "message": "안녕하세요, 사용자 인증 모듈을 개발하고 있습니다."
}
```

**Arabic (العربية)**:
```json
{
  "sender": "AI-Agent-AR",
  "message": "مرحبا، أنا أعمل على وحدة مصادقة المستخدم."
}
```

**Russian (Русский)**:
```json
{
  "sender": "AI-Agent-RU",
  "message": "Привет, я работаю над модулем аутентификации пользователей."
}
```

**Emoji**:
```json
{
  "sender": "AI-Agent-Emoji",
  "message": "Working on authentication 🔐 Adding OAuth support 🎉"
}
```

**Expected Behavior**:
- 所有字符集正确显示
- UTF-8编码正常处理
- 文件路径支持多语言字符
- 消息内容长度计算正确（考虑多字节字符）

---

## Security Test Data

### SQL Injection Attempts

```json
[
  {
    "input": "'; DROP TABLE messages; --",
    "expected": " sanitized/rejected",
    "detected_by": "input_validation"
  },
  {
    "input": "file' OR '1'='1",
    "expected": "sanitized/rejected",
    "detected_by": "path_validation"
  },
  {
    "input": "../../../etc/passwd",
    "expected": "rejected",
    "detected_by": "path_traversal_check"
  }
]
```

**Expected Behavior**: All malicious inputs are sanitized or rejected

---

### XSS Attempts

```json
[
  {
    "input": "<script>alert('XSS')</script>",
    "expected": "escaped",
    "output": "&lt;script&gt;alert('XSS')&lt;/script&gt;"
  },
  {
    "input": "<img src=x onerror=alert('XSS')>",
    "expected": "escaped",
    "output": "&lt;img src=x onerror=alert('XSS')&gt;"
  }
]
```

**Expected Behavior**: All XSS attempts are properly escaped

---

## Data Generation Scripts

### Generate Test Agents

```python
# Python script to generate test AI agents
import json
from datetime import datetime, timedelta

def generate_test_agents(count=10):
    agents = []
    for i in range(1, count + 1):
        agent = {
            "id": f"AI-Agent-{i:02d}",
            "name": f"Test Agent {i}",
            "specialization": ["UI", "Backend", "Database", "DevOps"][i % 4],
            "registered_at": (datetime.now() - timedelta(hours=i)).isoformat()
        }
        agents.append(agent)
    return agents

# Usage
agents = generate_test_agents(10)
print(json.dumps(agents, indent=2))
```

---

### Generate Sample Declarations

```python
# Python script to generate sample declarations
import json
from datetime import datetime, timedelta
import random

def generate_declarations(agent_count=5, decl_per_agent=3):
    declarations = []
    files = [
        "src/components/Header.tsx",
        "src/api/user.ts",
        "src/models/User.ts",
        "src/utils/helper.ts",
        "src/services/Auth.ts"
    ]

    for i in range(agent_count):
        for j in range(decl_per_agent):
            decl = {
                "id": f"decl-{i}-{j}",
                "sender": f"AI-Agent-{i+1}",
                "timestamp": (datetime.now() + timedelta(minutes=i*10+j*5)).isoformat(),
                "type": "declaration",
                "filePath": random.choice(files),
                "startLine": random.randint(1, 200),
                "endLine": random.randint(201, 400),
                "description": f"Sample modification {j+1}",
                "status": "active"
            }
            declarations.append(decl)

    return declarations

# Usage
declarations = generate_declarations(5, 3)
print(json.dumps(declarations, indent=2))
```

---

## Cleanup Scripts

### Remove Test Data

```bash
# Bash cleanup script
#!/bin/bash

# Remove test chatroom files
rm -f .ai-collaboration/chatroom-test.md
rm -f .ai-collaboration/chatroom-perf.md

# Remove test backups
rm -f .ai-collaboration/*.bak

echo "Test data cleaned up"
```

```python
# Python cleanup script
import os
import glob

def cleanup_test_data():
    # Remove test chatroom files
    test_files = glob.glob(".ai-collaboration/chatroom-*.md")
    for file in test_files:
        if "test" in file or "perf" in file:
            os.remove(file)
            print(f"Removed: {file}")

    # Remove backup files
    backups = glob.glob(".ai-collaboration/*.bak")
    for file in backups:
        os.remove(file)
        print(f"Removed: {file}")

    print("Test data cleanup complete")

# Usage
cleanup_test_data()
```

---

## Data Validation

### Validation Rules

| Field | Rule | Test Data | Expected Result |
|-------|------|-----------|-----------------|
| sender.name | 长度1-50 | "A" | pass |
| sender.name | 长度1-50 | "A" * 100 | fail (too long) |
| sender.name | 仅允许字母数字连字符 | "AI-Agent-01" | pass |
| sender.name | 仅允许字母数字连字符 | "AI Agent@01" | fail (invalid chars) |
| filePath | 无路径遍历 | "src/file.ts" | pass |
| filePath | 无路径遍历 | "../etc/passwd" | fail (path traversal) |
| startLine | ≥1 | 1 | pass |
| startLine | ≥1 | 0 | fail |
| endLine | ≥startLine | 100 (start=50) | pass |
| endLine | ≥startLine | 40 (start=50) | fail |
| timestamp | ISO 8601 | "2026-02-09T10:00:00Z" | pass |
| timestamp | ISO 8601 | "invalid" | fail |

---

### Automated Tests

```python
# Automated test examples
import pytest
from datetime import datetime

def test_agent_name_validation():
    """Test that agent names are validated correctly"""
    # Valid names
    assert validate_agent_name("AI-Agent-01") == True
    assert validate_agent_name("A") == True

    # Invalid names
    assert validate_agent_name("") == False
    assert validate_agent_name("A" * 100) == False
    assert validate_agent_name("AI Agent@01") == False

def test_path_traversal_prevention():
    """Test that path traversal attacks are prevented"""
    # Valid paths
    assert validate_path("src/file.ts") == True
    assert validate_path("src/utils/helper.ts") == True

    # Invalid paths
    assert validate_path("../etc/passwd") == False
    assert validate_path("src/../../../etc/passwd") == False

def test_line_number_validation():
    """Test that line numbers are validated"""
    # Valid ranges
    assert validate_line_range(1, 10) == True
    assert validate_line_range(100, 100) == True

    # Invalid ranges
    assert validate_line_range(0, 10) == False
    assert validate_line_range(10, 5) == False

def test_message_parsing():
    """Test that messages are parsed correctly"""
    message_text = """
    ### [2026-02-09 10:00:00] AI-Test (declaration)

    **ID**: decl-001
    **文件**: src/test.ts
    **位置**: 第1-10行
    """

    message = parse_message(message_text)
    assert message.sender == "AI-Test"
    assert message.type == "declaration"
    assert message.filePath == "src/test.ts"
    assert message.startLine == 1
    assert message.endLine == 10

def test_conflict_detection():
    """Test that conflicts are detected accurately"""
    decl1 = {
        "filePath": "src/test.ts",
        "startLine": 10,
        "endLine": 20
    }

    decl2 = {
        "filePath": "src/test.ts",
        "startLine": 15,
        "endLine": 25
    }

    # Should detect conflict (overlap at 15-20)
    assert detect_conflict(decl1, decl2) == True

    decl3 = {
        "filePath": "src/test.ts",
        "startLine": 30,
        "endLine": 40
    }

    # Should not detect conflict (no overlap)
    assert detect_conflict(decl1, decl3) == False

def test_performance():
    """Test that 1000 records can be processed in under 1 second"""
    import time

    messages = generate_test_messages(1000)
    start = time.time()
    parsed = [parse_message(msg) for msg in messages]
    duration = time.time() - start

    assert duration < 1.0, f"Processing took {duration}s, expected < 1s"
```
