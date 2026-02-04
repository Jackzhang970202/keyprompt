---
description: 使用计划模板执行实现规划工作流程以生成设计文档
handoffs:
  - label: Create Tasks
    agent: speczs.tasks
    prompt: Break the plan into tasks
    send: true
  - label: Create Checklist
    agent: speczs.checklist
    prompt: Create a checklist for the following domain...
scripts:
  sh: scripts/bash/setup-plan.sh --json
  ps: scripts/powershell/setup-plan.ps1 -Json
agent_scripts:
  sh: scripts/bash/update-agent-context.sh __AGENT__
  ps: scripts/powershell/update-agent-context.ps1 -AgentType __AGENT__
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Outline

**重要说明**：
- 当前工作目录应该是你的项目根目录（包含 `.claude` 文件夹的项目）
- 所有生成的文件都将创建在**当前工作目录的 `spec/` 目录**下
- 从工具目录的 `.claude/templates/` 读取模板文件
- 永远不要修改 `.claude/` 目录下的任何文件

**文件生成位置**：
- 架构设计：`当前工作目录/spec/[###-feature]/design/01-architecture.md`
- 数据模型：`当前工作目录/spec/[###-feature]/design/02-data-model.md`
- UI/UX设计：`当前工作目录/spec/[###-feature]/design/03-ui-ux.md`
- 示例数据：`当前工作目录/spec/[###-feature]/design/04-demo-data.md`

1. **设置**：从仓库根目录运行 `{SCRIPT}` 并解析 JSON 以获取 FEATURE_SPEC、IMPL_PLAN、SPECS_DIR、BRANCH。对于像 "I'm Groot" 这样参数中的单引号，使用转义语法：例如 `'I'\''m Groot'`（或者尽可能使用双引号："I'm Groot"）。

2. **加载上下文**：
   - 读取功能规范：`FEATURE_DIR/requirement/01-functional.md`（即 `当前工作目录/spec/[###-feature]/requirement/01-functional.md`）
   - 读取项目宪章：`当前工作目录/spec/constitution/01-vision.md`（如果存在）
   - 加载设计模板：工具目录的 `.claude/templates/design-architecture-template.md`

3. **执行设计工作流程**：
   - 填充技术上下文（将未知项标记为"需要澄清"）
   - 从项目宪章填充宪章检查部分（如果 `当前工作目录/spec/constitution/01-vision.md` 存在）
   - 评估门禁（如果违规未经正当理由，则报错）
   - **阶段 0**：生成 `当前工作目录/spec/[###-feature]/design/01-architecture.md`（解决所有需要澄清的问题）
   - **阶段 1**：生成 `当前工作目录/spec/[###-feature]/design/` 下的其他文件：
     - `02-data-model.md`
     - `03-ui-ux.md`
     - `04-demo-data.md`
     - `contracts/` 文件夹（如果需要）
   - 通过运行代理脚本更新代理上下文
   - 重新评估设计后的宪章检查

4. **停止并报告**：命令在阶段2规划后结束。报告分支、实现计划路径和生成的工件。

## Phases

### Phase 0: Outline & Research

1. **Extract unknowns from Technical Context** above:
   - For each NEEDS CLARIFICATION → research task
   - For each dependency → best practices task
   - For each integration → patterns task

2. **Generate and dispatch research agents**:

   ```text
   For each unknown in Technical Context:
     Task: "Research {unknown} for {feature context}"
   For each technology choice:
     Task: "Find best practices for {tech} in {domain}"
   ```

3. **Consolidate findings** in `design/01-architecture.md` using format:
   - Decision: [what was chosen]
   - Rationale: [why chosen]
   - Alternatives considered: [what else evaluated]

**Output**: design/01-architecture.md with all NEEDS CLARIFICATION resolved

### Phase 1: Design & Contracts

**Prerequisites:** `design/01-architecture.md` complete

1. **Extract entities from feature spec** → `design/02-data-model.md`:
   - Entity name, fields, relationships
   - Validation rules from requirements
   - State transitions if applicable

2. **Design UI/UX** → `design/03-ui-ux.md`:
   - User flow diagrams
   - Wireframe descriptions
   - Component hierarchy
   - Interaction patterns

3. **Prepare demo data** → `design/04-demo-data.md`:
   - Sample data for testing
   - Edge case examples
   - Performance test data

4. **Generate API contracts** from functional requirements:
   - For each user action → endpoint
   - Use standard REST/GraphQL patterns
   - Output OpenAPI/GraphQL schema to `design/contracts/`

5. **Agent context update**:
   - Run `{AGENT_SCRIPT}`
   - These scripts detect which AI agent is in use
   - Update the appropriate agent-specific context file
   - Add only new technology from current plan
   - Preserve manual additions between markers

**Output**: design/02-data-model.md, design/03-ui-ux.md, design/04-demo-data.md, design/contracts/*, agent-specific file

## Key rules

- Use absolute paths
- ERROR on gate failures or unresolved clarifications
