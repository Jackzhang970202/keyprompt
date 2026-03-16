---
description: 从已有代码生成完整的规范文档 - 在项目同级目录生成独立的 spec 文件夹，包含需求、设计、任务和检查清单
---

## 用户输入

```text
$ARGUMENTS
```

在处理之前，你**必须**考虑用户输入（如果非空）。

## 工作流程概述

这是一个代码逆向分析命令，用于深度分析已有项目的代码，并在项目目录的**同级目录**下生成一个独立的 spec 文件夹，包含完整的规范文档（需求、设计、任务、检查清单）。

**固定的文件夹结构**：
```
parent-directory/
├── your-project/            # 你的项目（在Claude中打开）
└── your-project-spec/       # 新生成的规范文档（本命令创建）
    ├── constitution/             # 项目原则
    ├── requirement/              # 需求文档（按需求类型拆分）
    ├── design/                   # 设计文档（按模块/页面/领域拆分）
    ├── task/                     # 任务列表
    └── checklist/                # 检查清单
```

**关键原则：文件夹结构固定，文件数量和内容根据项目复杂度动态决定**

每个文件夹内的具体文件数量根据分析出的项目实际复杂度动态生成。文件使用 `XX-名称.md` 格式编号。

**文件拆分策略**（与 `/speczs.specify` 一致）：

| 文件夹 | 拆分维度 | 说明 |
|--------|----------|------|
| constitution/ | 固定 | `01-vision.md` |
| requirement/ | 按需求类型 | `01-functional.md`, `02-non-functional.md`, 按需增加 |
| design/ | 按领域/模块/页面 | 架构、数据模型、API（端点多时独立）、每个复杂页面/模块独立文件、组件库、演示数据 |
| task/ | 按阶段 | `01-development-tasks.md`，标记为已完成状态 |
| checklist/ | 按领域 | `01-acceptance.md`，按需增加 |

**design/ 是重点** - 根据代码分析出的页面/模块数量动态拆分：
- 页面 ≤ 5 个 → 合并到一个 ui-ux.md
- 页面 > 5 个 → 每个模块/复杂页面独立一个文件
- API 端点 > 15 个 → 独立为 api-design.md
- 公共组件多 → 独立为 component-library.md

**使用场景**：
- 接手一个没有设计文档的已有项目
- 需要为现有项目生成完整的规范文档
- 理解项目的架构和设计
- 为后续迭代和维护提供基线文档

**关键特性**：
- 深度分析项目代码结构
- 根据项目复杂度动态生成规范文档（文件数量不固定）
- 支持多种编程语言和框架
- 在项目同级目录创建独立的 spec 文件夹
- 智能推断项目需求、架构和数据模型
- 生成已完成状态的任务清单，方便后续增量开发

## 执行步骤

### 0. 环境准备

**目标**：确定输出路径和准备分析环境

#### 0.1 确定项目目录

```bash
# 获取当前工作目录（项目目录）
PROJECT_DIR=$(pwd)

# 获取项目名称
PROJECT_NAME=$(basename "$PROJECT_DIR")

# 确定 spec 文件夹路径（在项目同级目录）
PARENT_DIR=$(dirname "$PROJECT_DIR")
SPEC_DIR="$PARENT_DIR/${PROJECT_NAME}-spec"
```

#### 0.2 创建目录结构

```bash
# 创建完整的 spec 目录结构
mkdir -p "$SPEC_DIR/constitution"
mkdir -p "$SPEC_DIR/requirement"
mkdir -p "$SPEC_DIR/design"
mkdir -p "$SPEC_DIR/task"
mkdir -p "$SPEC_DIR/checklist"

# 输出路径信息
echo "项目目录：$PROJECT_DIR"
echo "Spec 目录：$SPEC_DIR"
```

#### 0.3 创建 Todo 列表

```
- 扫描项目代码结构
- 分析项目技术栈和依赖
- 生成 constitution/01-vision.md
- 生成 requirement/01-functional.md
- 生成 requirement/02-non-functional.md
- 生成 design/01-architecture.md
- 生成 design/02-data-model.md
- 生成 design/03-ui-ux.md
- 生成 design/04-demo-data.md
- 生成 task/01-development-tasks.md
- 生成 checklist/01-acceptance-checklist.md
- 验证生成的文档
```

### 1. 扫描项目代码结构

**目标**：全面了解项目的代码组织

#### 1.1 识别项目类型

```bash
# 检测项目类型
if [ -f "package.json" ]; then
  PROJECT_TYPE="nodejs"
elif [ -f "requirements.txt" ] || [ -f "pyproject.toml" ] || [ -f "setup.py" ]; then
  PROJECT_TYPE="python"
elif [ -f "pom.xml" ] || [ -f "build.gradle" ]; then
  PROJECT_TYPE="java"
elif [ -f "go.mod" ]; then
  PROJECT_TYPE="go"
elif [ -f "Cargo.toml" ]; then
  PROJECT_TYPE="rust"
else
  PROJECT_TYPE="unknown"
fi
```

#### 1.2 扫描代码文件

使用 Glob 工具扫描所有代码文件，排除 node_modules、venv、dist、build、.git 等目录。

#### 1.3 读取配置文件

读取关键配置文件：
- 依赖文件（package.json / requirements.txt / pom.xml 等）
- 项目配置（tsconfig.json / pyproject.toml 等）
- 环境配置（.env.example / config/ 目录）
- 文档（README.md / docs/ 目录）

### 2. 深度分析代码

**目标**：理解项目的架构、数据模型、UI/UX、功能需求

#### 2.1 架构分析

分析以下内容：

**1. 目录结构**：
- 识别主要代码目录和分层架构
- 分析前后端分离情况

**2. 技术栈识别**：
- 前端框架（React, Vue, Angular 等）+ 版本
- 后端框架（Express, Django, Spring 等）+ 版本
- 数据库（MySQL, PostgreSQL, MongoDB 等）
- 缓存、消息队列等中间件

**3. API 设计**：
- 识别所有 API 端点（URL、Method、参数、响应）
- 分析路由结构
- 识别中间件和认证方式

**4. 安全设计**：
- 认证机制
- 授权模型
- 数据加密

#### 2.2 数据模型分析

**1. 实体识别**：
- 查找所有数据模型定义
- 识别字段、类型、约束
- 识别验证规则

**2. 关系分析**：
- 一对多、多对多、自引用关系
- 外键和级联规则
- 索引策略

#### 2.3 UI/UX 分析（如果存在前端代码）

**1. 页面/组件结构**：
- 识别所有页面和路由
- 分析组件层次和复用关系

**2. 用户流程**：
- 分析页面间跳转关系
- 识别核心用户操作流程

**3. 交互设计**：
- 表单、按钮、列表等交互元素
- 状态管理方案

#### 2.4 功能需求逆向推断

从代码中推断功能需求：
- 每个 API 端点对应什么功能
- 每个页面实现什么用户故事
- 每个数据模型支撑什么业务场景

### 3. 生成 constitution/01-vision.md

**文件**：`$SPEC_DIR/constitution/01-vision.md`

从代码中推断项目原则：

```markdown
# [PROJECT_NAME] 项目原则

**版本**：1.0.0
**生成日期**：[当前日期]
**生成方式**：由 speczs.summarize 命令基于代码分析自动生成

## 项目概述

**项目名称**：[PROJECT_NAME]
**技术栈**：[识别的技术栈]
**项目类型**：[Web应用/CLI工具/库/其他]

## 核心原则

### 原则 1：[从代码推断的原则]
**从代码中观察到的实践**：[具体实践]

### 原则 2：[从代码推断的原则]
...

## 开发规范

**代码风格**：[观察到的代码风格]
**测试策略**：[观察到的测试策略]
**提交规范**：[如果有]

---
*本文档由 speczs.summarize 命令基于代码分析自动生成*
```

### 4. 生成 requirement/01-functional.md

**文件**：`$SPEC_DIR/requirement/01-functional.md`

**这是逆向工程的核心 - 从代码推断功能需求**

从分析结果中提取用户故事和功能需求：

```markdown
# 功能需求: [PROJECT_NAME]

**生成日期**：[当前日期]
**生成方式**：由 speczs.summarize 命令基于代码分析自动生成
**状态**：基线 (Baseline)

## 用户场景与测试

### User Story 1 - [从代码推断的核心用户故事] (Priority: P1)

[从代码功能推断的用户故事描述]

**验收场景**:
1. **Given** [状态], **When** [操作], **Then** [结果]
...

### User Story 2 - [用户故事] (Priority: P2)
...

## 功能需求

- **FR-001**: 系统必须 [从API/页面推断的功能]
- **FR-002**: 系统必须 [从API/页面推断的功能]
...

## 关键实体

- **[Entity1]**: [从数据模型推断的实体描述]
- **[Entity2]**: [从数据模型推断的实体描述]

## 成功标准

- **SC-001**: [从代码质量推断的标准]
...

---
*本文档由 speczs.summarize 命令基于代码分析自动生成*
```

### 5. 生成 requirement/02-non-functional.md

**文件**：`$SPEC_DIR/requirement/02-non-functional.md`

从代码中推断非功能需求（性能配置、安全措施、兼容性等）：

```markdown
# 非功能需求: [PROJECT_NAME]

**生成日期**：[当前日期]
**生成方式**：由 speczs.summarize 命令基于代码分析自动生成

## 性能需求
- **NFR-001**: [从代码配置推断的性能需求]

## 安全需求
- **NFR-00X**: [从认证/授权代码推断的安全需求]

## 可靠性需求
...

## 兼容性需求
- **NFR-0XX**: [从 package.json/tsconfig 推断的兼容性]

---
*本文档由 speczs.summarize 命令基于代码分析自动生成*
```

### 6. 生成 design/01-architecture.md

**文件**：`$SPEC_DIR/design/01-architecture.md`

**必须达到详设级别 - 从代码中提取完整的架构信息**

必须包含：

1. **技术上下文**：精确的语言版本、框架版本、数据库版本
2. **系统架构概览**：架构风格、组件职责、通信方式
3. **完整 API 设计**：
   - 每个端点的 URL、Method、请求参数、响应格式、状态码
   - 从代码中的 Controller/Router 精确提取
   - 按模块分组
4. **认证授权方案**：从代码中识别的认证方式和权限模型
5. **项目目录结构**：实际的目录树
6. **安全架构**：从代码中识别的安全措施
7. **部署架构**：从配置文件推断的部署方式

### 7. 生成 design/02-data-model.md

**文件**：`$SPEC_DIR/design/02-data-model.md`

**必须达到详设级别**：

1. **每个实体的完整字段表**：字段名、类型、长度、必填、默认值、说明、验证规则
2. **实体关系**：一对多、多对多、自引用，含外键定义
3. **索引定义**：从代码/数据库推断
4. **状态机**：如果实体有状态字段
5. **SQL 建表语句**：从 ORM/Model 定义推断
6. **数据校验规则**：从代码中的验证逻辑提取

### 8. 生成 design/ UI/UX 设计文件

**文件**：根据项目页面数量动态决定文件数量和组织方式

**必须达到详设级别**：

1. **页面导航地图**：路由路径、页面层级、跳转关系
2. **每个页面的详细设计**：
   - ASCII 布局图
   - 所有按钮、表单、表格的定义
   - 页面间跳转关系（携带参数）
   - 组件 Props 定义
   - 页面状态（加载中、空数据、错误）
3. **组件层级树**
4. **表单校验规则**
5. **样式规范**（如果能从代码中提取）

**文件拆分策略**（与 `/speczs.specify` 一致）：
- 页面 ≤ 5 个 → 一个 `XX-ui-ux.md`
- 页面 > 5 个 → 总览文件 + 每个模块/复杂页面独立文件
- 公共组件多 → 独立为 `XX-component-library.md`

如果项目没有前端代码，说明项目类型并跳过此步骤。

### 9. 生成 design/XX-demo-data.md

**文件**：`$SPEC_DIR/design/XX-demo-data.md`（编号排在 design/ 最后）

- 每个实体的 3-5 条示例数据
- 边界值测试数据
- API 请求/响应示例
- 从 seed 文件、fixture、测试数据中提取

### 10. 生成 task/01-development-tasks.md

**文件**：`$SPEC_DIR/task/01-development-tasks.md`

**以已完成状态记录现有功能的任务清单**，方便后续增量开发时了解已有的实现：

```markdown
# 任务清单: [PROJECT_NAME] (基线)

**生成日期**：[当前日期]
**生成方式**：由 speczs.summarize 命令基于代码分析自动生成
**状态**：所有任务标记为已完成（反映当前代码现状）

## Phase 1: 环境搭建 [已完成]

- [x] T001 项目初始化和依赖配置 → [追溯: 架构设计]

## Phase 2: 基础设施 [已完成]

- [x] T002 数据库表结构 → [追溯: 数据模型设计]
- [x] T003 认证授权框架 → [追溯: 架构设计 §认证授权]
...

## Phase 3: 用户故事 1 - [标题] (P1) [已完成]

### 后端
- [x] T0XX [US1] 实体类 [文件路径] → [追溯: FR-001]
- [x] T0XX [US1] Service [文件路径] → [追溯: FR-001]
- [x] T0XX [US1] Controller [文件路径] → [追溯: API-001]

### 前端
- [x] T0XX [US1] API 调用 [文件路径] → [追溯: API-001]
- [x] T0XX [US1] 页面组件 [文件路径] → [追溯: UI §页面名]
...

## Phase N: 待开发 (预留)

*此区域用于后续通过 `/speczs.modify` 添加的新任务*

---
*本文档由 speczs.summarize 命令基于代码分析自动生成*
```

**关键**：
- 每个任务精确到实际的文件路径
- 每个任务追溯到需求/设计编号
- 前后端分开
- 所有现有功能的任务标记为 `[x]`（已完成）

### 11. 生成 checklist/01-acceptance-checklist.md

**文件**：`$SPEC_DIR/checklist/01-acceptance-checklist.md`

生成验收检查清单，验证逆向生成的需求文档的质量：

```markdown
# 验收检查清单: [PROJECT_NAME] (基线)

**生成日期**：[当前日期]
**目的**：验证逆向生成的规范文档的完整性和准确性

## 需求完整性

- [ ] CHK001 - 所有 API 端点是否都有对应的功能需求？ [Coverage]
- [ ] CHK002 - 所有页面是否都有对应的用户故事？ [Coverage]
- [ ] CHK003 - 数据模型是否覆盖所有实体？ [Completeness]
...

## 设计准确性

- [ ] CHK0XX - 架构设计是否准确反映实际代码结构？ [Accuracy]
- [ ] CHK0XX - API 设计是否包含所有参数和响应格式？ [Completeness]
- [ ] CHK0XX - 数据模型字段是否与实际数据库一致？ [Accuracy]
...

## 任务追溯性

- [ ] CHK0XX - 每个任务是否追溯到具体需求？ [Traceability]
- [ ] CHK0XX - 每个任务是否有精确的文件路径？ [Completeness]
...

## 待人工审查

- [ ] CHK0XX - 推断的用户故事是否准确？ [需人工确认]
- [ ] CHK0XX - 推断的非功能需求是否完整？ [需人工确认]
...

---
*本文档由 speczs.summarize 命令基于代码分析自动生成*
*建议：完成人工审查后运行 `/speczs.analyze` 检查文档一致性*
```

### 12. 验证生成的文档

**目标**：确保文档质量和完整性

#### 验证清单

- [ ] constitution/ 至少包含 01-vision.md
- [ ] requirement/ 至少包含 01-functional.md 和 02-non-functional.md
- [ ] design/ 至少包含 architecture、data-model、demo-data 文件
- [ ] design/ UI/UX 文件数量与项目页面复杂度匹配
- [ ] task/ 至少包含 01-development-tasks.md
- [ ] checklist/ 至少包含 01-acceptance.md
- [ ] 所有设计文件达到详设级别
- [ ] 所有文档格式正确，可读性强

### 13. 完成报告

```markdown
代码逆向分析完成

**分析的项目**：[PROJECT_NAME]
**项目路径**：$PROJECT_DIR
**Spec 文件夹路径**：$SPEC_DIR

**生成的文档**：

| 文件夹 | 文件数量 | 说明 |
|--------|----------|------|
| constitution/ | X | 项目原则 |
| requirement/ | X | 功能需求 + 非功能需求 |
| design/ | X | 架构 + 数据模型 + UI/UX + 演示数据 |
| task/ | X | 任务清单（已完成状态） |
| checklist/ | X | 验收检查清单 |
| **总计** | **XX** | |

**详细文件列表**:
[列出所有实际生成的文件路径和行数]

**分析的技术栈**：
- 前端：[识别的前端技术]
- 后端：[识别的后端技术]
- 数据库：[识别的数据库]

**需要人工审查**：
- 逆向推断的用户故事是否准确
- 非功能需求是否完整
- 推断的项目原则是否正确

**建议下一步**：
1. 打开 $SPEC_DIR 审查生成的文档
2. 运行 `/speczs.analyze` 检查文档一致性
3. 使用 `/speczs.modify` 补充或修改不准确的内容
4. 使用 `/speczs.clarify` 深入澄清不明确的需求
```

## 智能决策规则

### 如何推断缺失信息？

1. **功能需求**：从 API 端点 + 页面路由 + 数据模型交叉推断
2. **技术选择理由**：基于行业最佳实践推断
3. **用户目标**：从功能和 UI 交互推断
4. **非功能需求**：从配置、中间件、安全代码推断

### 如何处理不确定性？

- 标注为"[推测]"或"[待确认]"
- 说明推测的依据
- 在检查清单中标注需人工确认的项目

### 设计文档的详细程度

**必须达到和 `/speczs.specify` 生成的文档同等的详设级别**：
- API 必须有完整的请求/响应定义
- 页面必须有 ASCII 布局图和元素定义
- 数据模型必须有完整的字段表
- 任务必须有精确的文件路径和追溯标记

## 最佳实践

### 1. 分析深度
- 扫描所有相关代码文件
- 读取配置和依赖文件
- 分析注释和文档
- 理解代码的意图

### 2. 文档质量
- 提供具体的代码示例
- 包含实际的文件路径
- 说明推断的依据
- 标注不确定的信息

### 3. 后续使用
- 生成的文档应该可以继续编辑
- 使用 `/speczs.modify` 更新和完善
- 使用 `/speczs.sync` 保持与代码同步
- 定期运行 `/speczs.analyze` 检查一致性

## 常见问题

### Q: 如果项目是全新的，没有多少代码怎么办？
A: 命令会基于已有代码生成尽可能完整的信息。对于新项目，建议先使用 `/speczs.specify` 创建完整的规范和设计文档，然后编写代码。

### Q: 分析会遗漏信息吗？
A: 可能会。代码分析基于静态分析，某些动态行为可能无法完全理解。建议审查生成的文档并补充。

### Q: 可以只生成部分文档吗？
A: 可以。在用户输入中指定要生成的文档，例如：`/speczs.summarize architecture,data-model`

### Q: 生成的文档可以修改吗？
A: 可以且应该修改。生成的文档是起点，应该根据实际需要使用 `/speczs.modify` 进行调整和完善。

### Q: Spec 文件夹会污染项目目录吗？
A: 不会。Spec 文件夹在项目目录的**同级目录**，与项目目录完全独立。

### Q: 可以指定 Spec 文件夹的名称吗？
A: 可以。在用户输入中指定名称，例如：`/speczs.summarize --output my-spec-folder`

## 与其他命令的配合

### 推荐的工作流

**场景：接手已有项目**
```
1. /speczs.summarize
   → 生成完整的规范文档（需求 + 设计 + 任务 + 检查清单）

2. 人工审查和补充文档
   → 确保文档准确性
   → 使用 /speczs.modify 修正不准确的内容

3. /speczs.analyze
   → 检查文档一致性

4. /speczs.modify [新功能描述]
   → 在基线基础上添加新功能（自动更新所有相关文档）

5. /speczs.implement
   → 执行新增的开发任务
```

这个命令帮助你快速理解已有项目，并在项目同级目录生成完整的规范文档，是项目接手和文档化的利器。
