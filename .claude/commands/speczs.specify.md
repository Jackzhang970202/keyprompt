---
description: 从自然语言描述创建完整的功能规范 - 一站式生成需求、设计、任务和检查清单
handoffs:
  - label: Clarify Spec Requirements
    agent: speczs.clarify
    prompt: Clarify specification requirements
    send: true
  - label: Implement Project
    agent: speczs.implement
    prompt: Start the implementation in phases
    send: true
scripts:
  sh: scripts/bash/create-new-feature.sh --json "{ARGS}"
  ps: scripts/powershell/create-new-feature.ps1 -Json "{ARGS}"
agent_scripts:
  sh: scripts/bash/update-agent-context.sh __AGENT__
  ps: scripts/powershell/update-agent-context.ps1 -AgentType __AGENT__
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## 概述

这是一个**一站式**功能规范创建命令。给定用户的自然语言功能描述，本命令将自动创建完整的 spec 目录结构，包含需求文档、详细设计文档、开发任务列表和验收检查清单。

**固定的文件夹结构**（constitution 是全局的，不在此创建）：

```
spec/[###-feature]/
├── requirement/                  # 需求文档（按需求类型拆分文件）
├── design/                       # 设计文档（按模块/页面/领域拆分文件）
├── task/                         # 任务列表
└── checklist/                    # 检查清单
```

**关键原则：文件夹结构固定，文件数量和内容动态决定**

每个文件夹内的具体文件数量根据项目的实际复杂度动态生成，不固定为某几个文件。文件使用 `XX-名称.md` 格式编号，按逻辑顺序排列。

**文件拆分策略**：

| 文件夹 | 拆分维度 | 示例 |
|--------|----------|------|
| requirement/ | 按需求类型 | `01-functional.md`, `02-non-functional.md`, `03-business-rules.md` |
| design/ | 按领域/模块/页面 | `01-architecture.md`, `02-data-model.md`, `03-api-design.md`, `04-page-user-list.md`, `05-page-user-detail.md`, `06-page-dashboard.md`, `07-component-library.md`, `08-demo-data.md` |
| task/ | 按阶段或模块 | `01-development-tasks.md`（也可拆分为多文件） |
| checklist/ | 按领域 | `01-acceptance.md`, `02-ux.md`, `03-api.md`, `04-security.md` |

**design/ 文件夹是重点** - 对于复杂项目，设计文件可能有 10+ 个：
- 每个复杂页面单独一个设计文件（含 ASCII 布局、按钮、交互、状态）
- API 设计可能单独成文件（当端点超过 15 个时）
- 组件库设计单独成文件（当公共组件超过 10 个时）
- 权限/角色设计单独成文件（当权限模型复杂时）
- 工作流/状态机设计单独成文件（当存在复杂业务流程时）

**核心原则**：
- 设计文档必须达到**软件详细设计（详设）**级别
- 开发人员读完设计文档后应能**直接编码**，无需额外沟通
- 所有 API、按钮、页面跳转、组件交互都必须**精确描述**
- 前端和后端的技术栈、框架、目录结构都必须**明确指定**
- 任务列表的每个任务必须**可追溯到需求和设计**

## 阶段 1：解析与准备

### 1.1 生成简洁的短名称

分析用户的功能描述，提取最有意义的关键词，生成 2-4 个单词的短名称：
- 使用动作-名词格式（如 "add-user-auth", "analytics-dashboard"）
- 保留技术术语和缩写（OAuth2, API, JWT 等）
- 示例：
  - "我想做一个用户管理系统" → "user-management"
  - "创建数据分析仪表盘" → "analytics-dashboard"
  - "实现 OAuth2 API 集成" → "oauth2-api-integration"

### 1.2 检查分支编号并创建目录

a. 获取远程分支信息：
   ```bash
   git fetch --all --prune
   ```

b. 在以下三个来源中查找最大编号：
   - 远程分支：`git ls-remote --heads origin | grep -E 'refs/heads/[0-9]+-<short-name>$'`
   - 本地分支：`git branch | grep -E '^[* ]*[0-9]+-<short-name>$'`
   - Spec 目录：检查 `spec/[0-9]+-<short-name>` 目录

c. 使用最大编号 N+1（如果没找到则从1开始）

d. 运行脚本创建目录和分支：
   ```bash
   {SCRIPT} --json --number N+1 --short-name "your-short-name" "Feature description"
   ```

**重要**：
- 必须检查所有三个来源以找到最大编号
- 只匹配精确的 short-name 模式
- 脚本只运行一次
- 解析 JSON 输出获取 BRANCH_NAME 和 SPEC_FILE 路径
- 对于含单引号的参数使用转义：`'I'\''m Groot'`

### 1.3 加载全局约束

读取 `spec/constitution/01-vision.md`（如果存在），作为所有设计决策的约束条件。

### 1.4 规划文件清单并创建 Todo 列表

根据用户描述的功能复杂度，规划需要创建的文件清单。以下为判断标准：

**requirement/ 文件规划**：
- `01-functional.md`（必须）
- `02-non-functional.md`（必须）
- 如果涉及复杂业务规则 → 增加 `03-business-rules.md`
- 如果涉及多角色权限 → 增加 `04-permission-matrix.md`

**design/ 文件规划**（核心，按需拆分）：
- `01-architecture.md`（必须 - 系统架构、技术栈、项目结构）
- `02-data-model.md`（必须 - 实体定义、关系、SQL DDL）
- API 设计：
  - 端点 ≤ 15 个 → 合并到 architecture.md 中
  - 端点 > 15 个 → 独立为 `03-api-design.md`（按模块分节）
- UI/UX 设计（**重点拆分**）：
  - 页面 ≤ 5 个 → 一个 `XX-ui-ux.md` 覆盖所有页面
  - 页面 > 5 个 → 按页面/模块拆分：
    - `XX-page-[页面名].md` - 每个复杂页面单独一个文件
    - 或按模块拆分：`XX-module-[模块名].md`
  - 每个页面设计文件必须包含：ASCII 布局图、所有按钮功能、跳转关系、表单校验、状态定义
- 如果有复杂工作流 → `XX-workflow-[流程名].md`
- 如果有复杂组件库 → `XX-component-library.md`
- 如果有复杂权限模型 → `XX-permission-design.md`
- `XX-demo-data.md`（必须 - 放在最后）

**task/ 文件规划**：
- `01-development-tasks.md`（必须）
- 如果任务超过 100 个 → 按模块拆分为多个文件

**checklist/ 文件规划**：
- `01-acceptance.md`（必须）

**文件命名规则**：
- 使用 `XX-名称.md` 格式，XX 为两位数字编号
- 编号按逻辑顺序排列（架构 → 数据模型 → API → 页面 → 组件 → 演示数据）
- 名称使用 kebab-case（如 `page-user-list.md`）

确定文件清单后，使用 TodoWrite 工具创建任务追踪（每个文件一个任务）。

---

## 阶段 2：需求分析

### 2.1 创建功能需求文档

**文件**：`FEATURE_DIR/requirement/01-functional.md`

加载 `../templates/spec-functional-requirement-template.md` 了解结构，然后按以下要求生成：

**执行流程**：
1. 从用户描述中提取关键概念：角色、动作、数据、约束
2. 对不明确的方面：
   - 基于上下文和行业标准做出合理推断
   - 仅在以下情况使用 `[NEEDS CLARIFICATION: 具体问题]`：
     - 选择显著影响功能范围或用户体验
     - 存在多种合理解释且影响不同
     - 不存在合理默认值
   - **上限：最多 3 个 [NEEDS CLARIFICATION] 标记**
   - 优先级：范围 > 安全/隐私 > 用户体验 > 技术细节
3. 生成用户场景和测试部分（必须包含优先级 P1/P2/P3 的用户故事）
4. 生成功能需求（每个需求必须可测试）
5. 定义成功标准（可衡量、技术无关）
6. 识别关键实体
7. 记录合理假设

**内容规范**：
- 聚焦用户需要**什么**和**为什么**
- 避免**如何**实现（不涉及技术栈、API、代码结构）
- 面向业务干系人编写，非开发人员
- 每个用户故事必须**独立可测试**
- 每个功能需求必须有 FR-XXX 编号
- 边界条件和异常场景必须覆盖

**合理默认值（无需询问）**：
- 数据保留：行业标准做法
- 性能目标：标准 web/mobile 应用期望
- 错误处理：用户友好的消息和回退
- 认证方式：标准的 session 或 OAuth2
- 集成模式：RESTful API（除非另行指定）

### 2.2 创建非功能需求文档

**文件**：`FEATURE_DIR/requirement/02-non-functional.md`

加载 `../templates/spec-non-functional-requirement-template.md` 了解结构，然后生成涵盖以下维度的非功能需求：

| 维度 | 内容要求 |
|------|----------|
| 性能 | 响应时间、吞吐量、资源使用（具体数值） |
| 安全 | 加密、认证、授权、输入验证、CSRF/XSS 防护 |
| 可靠性 | 可用性指标、故障转移、数据备份 |
| 可扩展性 | 水平/垂直扩展、数据库读写分离 |
| 可维护性 | 代码覆盖率、API 文档、日志规范 |
| 可用性 | WCAG 标准、用户反馈、错误消息 |
| 兼容性 | 浏览器支持、平台支持、屏幕尺寸 |
| 合规 | GDPR/数据保护、数据导出、删除权 |

每个需求必须有 NFR-XXX 编号，且必须是**具体可衡量的**。

### 2.3 需求验证

对两个需求文档执行验证：
- 无实现细节泄漏
- 需求可测试且无歧义
- 成功标准可衡量
- 用户故事覆盖主要流程
- NEEDS CLARIFICATION 标记不超过 3 个（超出则保留最关键的 3 个，其余做合理推断）

如有 NEEDS CLARIFICATION 标记，向用户展示选择题（每个最多 3 个选项 + 自定义），等待回答后更新文档。

---

## 阶段 3：架构详细设计

**文件**：`FEATURE_DIR/design/01-architecture.md`（必须创建）

加载 `../templates/design-architecture-template.md` 了解结构。

**关键要求：本文档必须达到软件详细设计（详设）级别**

**当 API 端点超过 15 个时**：将 API 设计拆分为独立文件 `design/XX-api-design.md`，在 architecture.md 中仅保留 API 概览和链接引用。

### 3.1 必须包含的内容

#### 技术上下文（必填）
```markdown
## 技术上下文

**开发语言/版本**：[精确版本，如 Python 3.11, Java 17, Node.js 20]
**前端框架**：[框架名 + 版本，如 Vue 3.4 + Element Plus 2.x]
**后端框架**：[框架名 + 版本，如 Spring Boot 3.2, FastAPI 0.109]
**数据库**：[类型 + 版本，如 PostgreSQL 16, MySQL 8.0]
**缓存**：[如 Redis 7.x 或 N/A]
**消息队列**：[如 RabbitMQ 或 N/A]
**测试框架**：[前端 + 后端测试框架]
**部署平台**：[如 Docker + K8s, Linux 服务器]
**构建工具**：[如 Maven/Gradle, Vite/Webpack]
```

#### 系统架构概览（必填）
- 整体架构风格（单体/微服务/前后端分离等）
- 主要组件及其职责
- 组件间通信方式（HTTP/gRPC/消息队列等）

#### Constitution 检查（如果存在 constitution）
- 对照 constitution 中的每条原则进行检查
- 标注是否合规
- 如有违反，说明理由

#### 完整 API 设计（必填，这是详设的核心）

**每个 API 端点必须包含**：

```markdown
### API-001: [接口名称]

**URL**: `[METHOD] /api/v1/[path]`
**描述**: [接口功能描述]
**认证**: [是否需要认证，什么类型]
**权限**: [需要什么权限]

**请求参数**:

| 参数名 | 位置 | 类型 | 必填 | 说明 | 示例 |
|--------|------|------|------|------|------|
| id | path | integer | 是 | 资源ID | 123 |
| name | body | string | 是 | 名称 | "张三" |
| page | query | integer | 否 | 页码，默认1 | 1 |

**请求体示例**:
```json
{
  "name": "张三",
  "email": "zhangsan@example.com"
}
```

**响应格式**:

| 状态码 | 说明 | 响应体 |
|--------|------|--------|
| 200 | 成功 | `{ "code": 0, "data": {...}, "msg": "success" }` |
| 400 | 参数错误 | `{ "code": 400, "msg": "参数错误: name不能为空" }` |
| 401 | 未认证 | `{ "code": 401, "msg": "请先登录" }` |
| 403 | 无权限 | `{ "code": 403, "msg": "无操作权限" }` |
| 404 | 不存在 | `{ "code": 404, "msg": "资源不存在" }` |

**成功响应示例**:
```json
{
  "code": 0,
  "data": {
    "id": 123,
    "name": "张三",
    "createdAt": "2026-03-16T10:00:00Z"
  },
  "msg": "success"
}
```
```

**API 设计必须覆盖**：
- 所有 CRUD 操作
- 列表查询（分页、筛选、排序）
- 批量操作
- 文件上传/下载（如果需要）
- 状态变更操作
- 统计/聚合接口

#### 认证授权方案（必填）
- 认证方式（JWT/Session/OAuth2）
- Token 刷新策略
- 权限模型（RBAC/ABAC）
- 角色定义和权限矩阵

#### 数据流描述（必填）
- 每个核心功能的完整数据流
- 从用户操作到数据库写入的完整链路
- 异步处理流程（如果有）

#### 项目目录结构（必填，前后端分开）

```markdown
### 后端项目结构
```text
backend/
├── src/main/java/com/example/
│   ├── config/           # 配置类
│   │   ├── SecurityConfig.java
│   │   └── WebConfig.java
│   ├── controller/       # API 控制器
│   │   └── UserController.java
│   ├── service/          # 业务逻辑层
│   │   ├── UserService.java
│   │   └── impl/
│   │       └── UserServiceImpl.java
│   ├── mapper/           # 数据访问层
│   │   └── UserMapper.java
│   ├── entity/           # 实体类
│   │   └── User.java
│   ├── dto/              # 数据传输对象
│   │   ├── UserCreateDTO.java
│   │   └── UserVO.java
│   └── common/           # 公共组件
│       ├── Result.java
│       └── PageResult.java
├── src/main/resources/
│   ├── mapper/           # MyBatis XML
│   │   └── UserMapper.xml
│   └── application.yml
└── pom.xml
```

### 前端项目结构
```text
frontend/
├── src/
│   ├── api/              # API 调用
│   │   └── user.js
│   ├── views/            # 页面组件
│   │   └── user/
│   │       ├── index.vue
│   │       └── detail.vue
│   ├── components/       # 公共组件
│   │   └── SearchBar.vue
│   ├── router/           # 路由配置
│   │   └── index.js
│   ├── store/            # 状态管理
│   │   └── modules/
│   │       └── user.js
│   └── utils/            # 工具函数
│       └── request.js
├── package.json
└── vite.config.js
```
```

**注意**：以上目录结构只是示例模板。实际生成时必须根据选用的技术栈（Java/Python/Node.js、Vue/React/Angular 等）和项目类型调整目录结构。

#### 安全架构（必填）
- 输入验证策略
- SQL 注入防护
- XSS 防护
- CSRF 防护
- 敏感数据加密
- 日志脱敏

#### 部署架构（必填）
- 物理/虚拟基础设施
- 服务编排
- 扩展策略
- 监控告警

#### 集成点（必填）
- 外部依赖及集成方式
- 内部系统集成点

#### 风险分析
- 风险识别、影响、缓解策略

---

## 阶段 4：数据模型详细设计

**文件**：`FEATURE_DIR/design/02-data-model.md`

加载 `../templates/design-data-model-template.md` 了解结构。

### 4.1 必须包含的内容

#### 实体定义（每个实体必须包含完整字段表）

```markdown
### 实体: [实体名] ([表名])

**描述**: [该实体代表什么]

**字段定义**:

| 字段名 | 数据类型 | 长度 | 必填 | 默认值 | 说明 | 验证规则 |
|--------|----------|------|------|--------|------|----------|
| id | BIGINT | - | 是 | 自增 | 主键 | - |
| name | VARCHAR | 100 | 是 | - | 名称 | 不为空，长度2-100 |
| email | VARCHAR | 255 | 是 | - | 邮箱 | 邮箱格式 |
| status | TINYINT | - | 是 | 0 | 状态 | 0=禁用,1=启用 |
| created_at | DATETIME | - | 是 | CURRENT_TIMESTAMP | 创建时间 | - |
| updated_at | DATETIME | - | 是 | CURRENT_TIMESTAMP | 更新时间 | ON UPDATE |
| deleted_at | DATETIME | - | 否 | NULL | 删除时间 | 软删除标记 |

**索引**:
| 索引名 | 类型 | 字段 | 说明 |
|--------|------|------|------|
| idx_email | UNIQUE | email | 邮箱唯一索引 |
| idx_status | NORMAL | status | 状态查询索引 |

**约束**:
- UNIQUE(email) - 邮箱不可重复
- CHECK(status IN (0, 1)) - 状态只能是0或1
```

#### 实体关系
- 一对多、多对多、自引用关系
- 外键定义
- 级联规则（删除/更新）

#### 状态机（如果适用）
- 状态转换图
- 转换条件和触发事件
- 状态描述

#### 数据校验规则
- 业务规则
- 唯一性约束
- 引用完整性

#### SQL 建表语句
为每个实体提供完整的 SQL DDL：
```sql
CREATE TABLE table_name (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  -- ... 所有字段
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='表注释';
```

#### 性能考虑
- 常见查询模式及优化
- 分区策略
- 缓存策略

#### 安全考虑
- 数据分类（公开/内部/敏感/PII）
- 加密策略

---

## 阶段 5：UI/UX 详细设计

**这是最关键的设计部分，必须极其详细。每个页面、每个按钮、每个交互都要写清楚。**

### 5.0 文件拆分策略

根据项目页面数量决定文件组织方式：

**简单项目（≤5 个页面）**：
```
design/
├── ...
├── XX-ui-ux.md            # 所有页面合并在一个文件中
└── ...
```

**中等项目（6-15 个页面）**：
```
design/
├── ...
├── XX-ui-overview.md      # UI 总览（导航地图、设计原则、组件层级、样式规范）
├── XX-page-dashboard.md   # 仪表盘页面详细设计
├── XX-page-user-list.md   # 用户列表页面详细设计
├── XX-page-user-detail.md # 用户详情页面详细设计
├── XX-page-settings.md    # 设置页面详细设计
└── ...
```

**复杂项目（>15 个页面）**：
```
design/
├── ...
├── XX-ui-overview.md           # UI 总览
├── XX-module-user-mgmt.md      # 用户管理模块（含多个相关页面）
├── XX-module-order-mgmt.md     # 订单管理模块
├── XX-module-report.md         # 报表模块
├── XX-component-library.md     # 公共组件库
└── ...
```

**拆分原则**：
- 单个文件不超过 500 行（超过则拆分）
- 逻辑相关的页面放在同一个文件（如"用户列表"和"用户详情"可合并）
- 每个文件开头写明该文件覆盖的页面/模块范围
- 文件间通过引用链接关联（如 "详见 design/XX-page-xxx.md"）

### 5.1 UI 总览文件（当拆分为多文件时必须创建）

当 UI 设计拆分为多个文件时，必须创建一个总览文件，包含：

```markdown
## 页面导航地图

| 页面名称 | 路由路径 | 父页面 | 说明 |
|----------|----------|--------|------|
| 用户列表 | /user/list | 主布局 | 用户管理主页面 |
| 用户详情 | /user/detail/:id | 用户列表 | 查看/编辑用户信息 |
| 新增用户 | /user/create | 用户列表 | 创建新用户 |

## 页面跳转关系

| 来源页面 | 触发元素 | 目标页面 | 携带参数 | 跳转方式 |
|----------|----------|----------|----------|----------|
| 用户列表 | 「新增」按钮 | 新增用户 | 无 | router.push |
| 用户列表 | 行「编辑」按钮 | 用户详情 | userId | router.push |
| 用户详情 | 「返回」按钮 | 用户列表 | 无 | router.back |
```

#### 每个页面的详细设计（必须包含以下所有项）

```markdown
### 页面: [页面名称]

**路由**: `/path/to/page`
**权限**: [需要什么权限才能访问]
**面包屑**: 首页 > 模块 > 页面名称

#### 页面布局 (ASCII)

```
┌─────────────────────────────────────────────────────┐
│  面包屑: 首页 > 用户管理 > 用户列表                    │
├─────────────────────────────────────────────────────┤
│  搜索区域                                            │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐             │
│  │ 用户名    │ │ 状态 ▼   │ │ 部门 ▼   │ [搜索] [重置] │
│  └──────────┘ └──────────┘ └──────────┘             │
├─────────────────────────────────────────────────────┤
│  操作栏                                              │
│  [+ 新增] [批量删除] [导出]                            │
├─────────────────────────────────────────────────────┤
│  数据表格                                            │
│  ┌────┬────────┬──────┬──────┬─────────┬──────────┐ │
│  │ ☐  │ 用户名  │ 邮箱  │ 状态  │ 创建时间  │ 操作     │ │
│  ├────┼────────┼──────┼──────┼─────────┼──────────┤ │
│  │ ☐  │ 张三    │ z@.. │ 启用  │ 2026-01 │ 编辑 删除 │ │
│  │ ☐  │ 李四    │ l@.. │ 禁用  │ 2026-02 │ 编辑 删除 │ │
│  └────┴────────┴──────┴──────┴─────────┴──────────┘ │
├─────────────────────────────────────────────────────┤
│  分页: < 1 2 3 ... 10 >   共 100 条  每页 10 条 ▼     │
└─────────────────────────────────────────────────────┘
```

#### 页面元素详细说明

**搜索区域**:

| 元素 | 类型 | 说明 | 绑定字段 |
|------|------|------|----------|
| 用户名 | Input | 模糊搜索 | queryParams.username |
| 状态 | Select | 下拉选择 | queryParams.status |
| 部门 | TreeSelect | 树形选择 | queryParams.deptId |
| 搜索按钮 | Button(primary) | 触发查询 | - |
| 重置按钮 | Button(default) | 清空搜索条件 | - |

**操作栏按钮**:

| 按钮名称 | 类型 | 图标 | 权限 | 点击行为 | 确认提示 |
|----------|------|------|------|----------|----------|
| 新增 | primary | Plus | user:add | 跳转到 /user/create | 无 |
| 批量删除 | danger | Delete | user:delete | 删除选中项 | "确定要删除选中的 N 条记录吗？" |
| 导出 | warning | Download | user:export | 下载 Excel | 无 |

**表格列定义**:

| 列名 | 字段 | 宽度 | 对齐 | 可排序 | 格式化 | 说明 |
|------|------|------|------|--------|--------|------|
| 复选框 | - | 55px | center | 否 | - | 全选/单选 |
| 用户名 | username | auto | left | 是 | - | 可点击查看详情 |
| 邮箱 | email | 200px | left | 否 | - | - |
| 状态 | status | 100px | center | 否 | Tag 组件 | 0=红色禁用,1=绿色启用 |
| 创建时间 | createdAt | 180px | center | 是 | YYYY-MM-DD HH:mm | - |
| 操作 | - | 150px | center | 否 | - | 编辑/删除按钮 |

**操作列按钮**:

| 按钮 | 类型 | 权限 | 点击行为 | 确认提示 |
|------|------|------|----------|----------|
| 编辑 | link | user:edit | 跳转到 /user/detail/:id | 无 |
| 删除 | link(danger) | user:delete | 删除该行记录 | "确定要删除用户 XXX 吗？" |
```

#### 表单设计（对于含表单的页面）

```markdown
#### 表单: [表单名称]

| 字段 | 标签 | 组件类型 | 必填 | 校验规则 | 占位提示 | 说明 |
|------|------|----------|------|----------|----------|------|
| username | 用户名 | Input | 是 | 长度2-20，字母数字 | 请输入用户名 | - |
| email | 邮箱 | Input | 是 | 邮箱格式 | 请输入邮箱 | - |
| phone | 手机号 | Input | 否 | 手机号格式 | 请输入手机号 | - |
| dept | 部门 | TreeSelect | 是 | - | 请选择部门 | 树形下拉 |
| role | 角色 | Select(multiple) | 是 | 至少选一个 | 请选择角色 | 多选 |
| status | 状态 | RadioGroup | 是 | - | - | 启用/禁用 |

**表单按钮**:
| 按钮 | 类型 | 行为 | 说明 |
|------|------|------|------|
| 提交 | primary | 校验通过后调用 API 保存 | 显示 loading |
| 取消 | default | 返回上一页 | 如有修改提示确认 |
```

#### 页面状态（每个页面必须定义）

```markdown
#### 页面状态

| 状态 | 触发条件 | 显示内容 |
|------|----------|----------|
| 加载中 | 首次进入/请求中 | 表格骨架屏 + Spin |
| 空数据 | 查询结果为空 | Empty 组件 + "暂无数据" |
| 加载失败 | API 请求失败 | 错误提示 + 重试按钮 |
| 正常 | 数据加载成功 | 正常表格数据 |
```

#### 弹窗/对话框设计（如果有）

```markdown
#### 对话框: [对话框名称]

**触发**: [什么操作触发]
**标题**: [对话框标题]
**宽度**: [像素或百分比]
**内容**: [表单/确认信息/其他]
**按钮**: 确定 | 取消
**关闭行为**: [点击遮罩是否关闭]
```

### 5.2 组件层级树

```markdown
## 组件层级

App
├── Layout
│   ├── Sidebar (菜单导航)
│   ├── Header (顶部栏: 面包屑 + 用户信息)
│   └── MainContent
│       └── RouterView
│           ├── UserList (用户列表页)
│           │   ├── SearchBar (搜索条件)
│           │   ├── ToolBar (操作按钮栏)
│           │   ├── DataTable (数据表格)
│           │   └── Pagination (分页)
│           ├── UserDetail (用户详情页)
│           │   ├── UserForm (用户表单)
│           │   └── FormActions (表单按钮)
│           └── ...
└── GlobalComponents
    ├── ConfirmDialog (确认对话框)
    └── Toast (消息提示)
```

### 5.3 其他必须包含的内容（在总览文件或各页面文件中分配）

- **设计原则**：简洁性、一致性、可访问性等（放总览文件）
- **颜色/字体/间距规范**（放总览文件，如果是新项目）
- **响应式设计断点和适配策略**（放总览文件）
- **动画/过渡效果**（放总览文件或各页面文件）
- **错误状态和消息设计**（放各页面文件）
- **加载状态设计**（放各页面文件）
- **无障碍可访问性要求**（放总览文件）
- 如果公共组件超过 10 个 → 创建独立的 `design/XX-component-library.md`

### 5.4 创建演示数据

**文件**：`FEATURE_DIR/design/XX-demo-data.md`（编号排在 design/ 文件夹最后）

加载 `../templates/design-demo-data-template.md` 了解结构，然后生成：

- 每个实体的 3-5 条示例数据
- 边界值测试数据（空值、最大长度、特殊字符等）
- 用于演示的完整数据集
- 数据间的关系引用

---

## 阶段 6：开发任务列表

**文件**：`FEATURE_DIR/task/01-development-tasks.md`

加载 `../templates/tasks-template.md` 了解结构。

### 6.1 任务生成规则

**任务格式（严格遵守）**：
```
- [ ] [TaskID] [P?] [Story?] 描述，包含精确的文件路径 → [追溯: FR-XXX / NFR-XXX / API-XXX]
```

**格式说明**：
- `- [ ]`：Markdown 复选框（必须）
- `[TaskID]`：顺序编号 T001, T002, T003...
- `[P]`：可并行执行标记（不同文件、无依赖时标注）
- `[Story]`：所属用户故事 [US1], [US2], [US3]（用户故事阶段必须有）
- `→ [追溯]`：追溯到需求/设计编号

### 6.2 任务组织结构

```markdown
## Phase 1: 环境搭建

- [ ] T001 初始化项目结构 → [追溯: 架构设计 §项目目录结构]
- [ ] T002 [P] 配置开发环境和依赖 → [追溯: 架构设计 §技术上下文]

## Phase 2: 基础设施（阻塞性前置任务）

- [ ] T003 创建数据库表结构 → [追溯: 数据模型设计]
- [ ] T004 [P] 实现认证授权框架 → [追溯: 架构设计 §认证授权]
- [ ] T005 [P] 搭建 API 路由和中间件 → [追溯: 架构设计 §API设计]

## Phase 3: 用户故事 1 - [标题] (P1) MVP

### 后端任务
- [ ] T006 [P] [US1] 创建实体类 src/entity/User.java → [追溯: FR-001, 数据模型 §User]
- [ ] T007 [P] [US1] 创建 Mapper src/mapper/UserMapper.java → [追溯: FR-001]
- [ ] T008 [US1] 实现 Service src/service/UserService.java → [追溯: FR-001, FR-002]
- [ ] T009 [US1] 实现 Controller src/controller/UserController.java → [追溯: API-001~API-005]

### 前端任务
- [ ] T010 [P] [US1] 创建 API 调用 src/api/user.js → [追溯: API-001~API-005]
- [ ] T011 [P] [US1] 创建用户列表页 src/views/user/index.vue → [追溯: UI §用户列表]
- [ ] T012 [US1] 创建用户表单页 src/views/user/detail.vue → [追溯: UI §用户详情]
- [ ] T013 [US1] 配置路由 src/router/index.js → [追溯: UI §页面导航]

### 验证点
**检查点**: 用户故事1完成后应独立可测试

## Phase 4: 用户故事 2 - [标题] (P2)
...（同样的前后端分离结构）

## Phase N: 优化与收尾
...
```

### 6.3 任务要求

- 每个任务**必须包含精确的文件路径**
- 每个任务**必须追溯到需求或设计编号**
- 前端和后端任务**必须分开列出**
- 每个用户故事阶段**必须有验证检查点**
- 必须包含**依赖关系图**和**并行执行机会说明**
- 必须包含**实施策略**（MVP优先、增量交付）

---

## 阶段 7：验收检查清单

**文件**：`FEATURE_DIR/checklist/01-acceptance-checklist.md`

加载 `../templates/checklist-acceptance-template.md` 了解结构。

### 7.1 检查清单要求

**核心概念**：检查清单是**需求文档的单元测试** - 它验证需求的质量、完整性和清晰度，而不是验证实现是否正确。

**格式**：
```markdown
- [ ] CHK001 - [检查项描述] [质量维度, 追溯引用]
```

**质量维度**：
| 维度 | 检查内容 |
|------|----------|
| Completeness | 所有必要的需求都有吗？ |
| Clarity | 需求是否明确无歧义？ |
| Consistency | 需求间是否一致？ |
| Measurability | 可以客观验证吗？ |
| Coverage | 所有场景/边界都覆盖了吗？ |
| Traceability | 可以追溯到设计和任务吗？ |

**必须包含**：
- 功能需求质量检查（每个 FR-XXX 至少一项）
- 非功能需求质量检查（NFR 覆盖率）
- API 设计完整性检查
- UI/UX 设计完整性检查
- 数据模型完整性检查
- 任务列表与需求的对应关系检查
- 至少 80% 的检查项必须包含追溯引用

**禁止**：
- "验证按钮点击是否正确"（测试实现）
- "测试 API 返回 200"（测试实现）
- "FR-001 的验收标准是否可客观衡量？"（测试需求质量）
- "API-003 的错误响应格式是否已定义？"（测试需求完整性）

---

## 阶段完成：质量验证与报告

### 质量验证

完成所有文件创建后，执行最终验证：

1. **需求完整性**：
   - 所有功能需求有 FR 编号
   - 所有非功能需求有 NFR 编号
   - 用户故事有优先级排序
   - NEEDS CLARIFICATION 标记不超过 3 个

2. **设计完整性**：
   - 每个 API 端点有完整的请求/响应定义
   - 每个页面有布局图和元素详细说明
   - 每个按钮有明确的点击行为
   - 每个页面跳转有携带参数说明
   - 每个数据实体有完整的字段定义

3. **任务追溯性**：
   - 每个任务追溯到需求或设计
   - 前后端任务分开
   - 有明确的文件路径

4. **检查清单覆盖率**：
   - 覆盖所有功能和非功能需求
   - 80% 以上有追溯引用

### 更新 Agent 上下文

运行 `{AGENT_SCRIPT}` 更新 AI Agent 的上下文文件，添加本次的技术栈信息。

### 完成报告

向用户提供完整的报告：

```markdown
功能规范创建完成

**分支名称**: [###-feature-name]
**规范目录**: spec/[###-feature]/

**创建的文件**:

**requirement/** (X 个文件):
- 01-functional.md - 功能需求 (X 个用户故事, Y 个功能需求)
- 02-non-functional.md - 非功能需求 (Z 个需求)
- [其他按需创建的需求文件...]

**design/** (X 个文件):
- 01-architecture.md - 架构设计 (N 个 API 端点)
- 02-data-model.md - 数据模型 (M 个实体)
- [按项目复杂度动态生成的设计文件...]
- XX-demo-data.md - 演示数据

**task/** (X 个文件):
- 01-development-tasks.md - 开发任务 (T 个任务)

**checklist/** (X 个文件):
- 01-acceptance.md - 检查清单 (C 个检查项)

**总计**: XX 个文件

**质量验证**:
- 需求完整性: 通过
- 设计完整性: 通过
- 任务追溯性: 通过
- 检查清单覆盖率: XX%

**待澄清项** (如有):
- [NEEDS CLARIFICATION 1]: ...
- [NEEDS CLARIFICATION 2]: ...

**建议下一步**:
1. 运行 `/speczs.clarify` 深入澄清待定问题（如有）
2. 运行 `/speczs.analyze` 检查文档一致性
3. 运行 `/speczs.implement` 开始实施开发任务
```

---

## 通用指南

### 快速准则

- 需求聚焦**WHAT**（用户需要什么）和**WHY**（为什么需要）
- 设计聚焦**HOW**（如何实现），必须精确到可直接编码
- 任务聚焦**WHAT TO DO**（具体做什么），精确到文件路径
- 检查清单聚焦**需求质量**，不是实现验证

### 设计详细程度标准

**达标的详设**必须满足：
- 开发人员不需要问产品经理"这个按钮点了跳到哪里"
- 开发人员不需要问后端"这个接口的返回格式是什么"
- 开发人员不需要问 DBA "这个表有哪些字段"
- 开发人员不需要猜"用什么框架"

**不达标的设计**：
- "实现用户管理功能"（太模糊）
- "创建 API 接口"（缺少具体定义）
- "添加页面"（缺少布局和交互细节）

### 章节要求

- **必填章节**：必须为每个功能完成
- **可选章节**：仅在与功能相关时包含
- 不适用的章节直接删除（不要保留 "N/A"）

### AI 生成指南

1. **做出合理推断**：利用上下文、行业标准和常见模式填补空白
2. **记录假设**：在假设部分记录合理的默认值
3. **限制澄清**：最多 3 个 [NEEDS CLARIFICATION] 标记
4. **像开发者一样思考**：确保设计文档可直接指导编码
5. **像测试者一样思考**：确保每个需求都可测试

### 成功标准指南

成功标准必须是：
1. **可衡量的**：包含具体指标（时间、百分比、数量）
2. **技术无关的**：不提及框架、语言、数据库
3. **用户聚焦的**：从用户/业务角度描述结果
4. **可验证的**：可以在不了解实现细节的情况下测试
