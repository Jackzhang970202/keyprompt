---
description: 通过交互或提供的原则输入来创建或更新项目宪章，确保所有依赖的模板保持同步
handoffs: 
  - label: Build Specification
    agent: speczs.specify
    prompt: Implement the feature specification based on the updated constitution. I want to build...
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Outline

你正在为当前项目创建或更新项目宪章。这个命令会：

1. **从工具模板加载**：读取工具目录的 `.claude/templates/constitution-template.md` 模板文件
2. **在当前项目中生成**：在**当前工作目录（项目根目录）**的 `spec/constitution/01-vision.md` 创建新文件
3. **不修改工具文件**：工具目录下的 `.claude/constitution/01-vision.md` 是示例文件，不会被修改

模板文件包含占位符标记（如 `[PROJECT_NAME]`, `[PRINCIPLE_1_NAME]`）。你的任务是：(a) 收集/推导具体值，(b) 精确填写模板，(c) 将更改传播到相关文档。

执行流程：

1. **确认当前工作目录**：
   - 当前工作目录应该是你的项目根目录（使用 Claude Code 打开的项目）
   - 确认当前目录不是工具目录（`spec-inspur-portable`）
   - 如果当前目录包含 `.claude/commands/` 说明你在工具目录，需要切换到实际项目目录

2. **加载模板**：从工具目录的 `.claude/templates/constitution-template.md` 读取模板内容。
   - 识别所有占位符标记（格式为 `[ALL_CAPS_IDENTIFIER]`）
   **重要**：用户可能需要比模板中更多或更少的原则。如果指定了数量，请遵循 - 按照通用模板更新文档结构

3. **检查现有项目宪章**：
   - 检查**当前工作目录**下是否已存在 `spec/constitution/01-vision.md`
   - 如果存在，读取现有内容以获取版本号、批准日期等信息
   - 如果不存在，将创建新文件

4. **收集/推导占位符的值**：
   - If user input (conversation) supplies a value, use it.
   - Otherwise infer from existing repo context (README, docs, prior constitution versions if embedded).
   - 治理日期：`RATIFICATION_DATE` 是原始采用日期（如果未知请询问或标记 TODO），`LAST_AMENDED_DATE` 是今天（如果进行了更改），否则保留之前的日期
   - `CONSTITUTION_VERSION` 必须根据语义版本规则递增：
     - MAJOR（主版本）：向后不兼容的治理/原则删除或重新定义
     - MINOR（次版本）：新原则/章节添加或实质性扩展指导
     - PATCH（补丁版本）：澄清、措辞、拼写错误修复、非语义优化
   - 如果版本升级类型不明确，请在最终确定之前提出理由

5. **起草更新后的宪章内容**：
   - Replace every placeholder with concrete text (no bracketed tokens left except intentionally retained template slots that the project has chosen not to define yet—explicitly justify any left).
   - Preserve heading hierarchy and comments can be removed once replaced unless they still add clarifying guidance.
   - Ensure each Principle section: succinct name line, paragraph (or bullet list) capturing non‑negotiable rules, explicit rationale if not obvious.
   - Ensure Governance section lists amendment procedure, versioning policy, and compliance review expectations.

6. **一致性传播检查清单**（将先前的检查清单转换为主动验证）：
   - 读取 `.claude/templates/design-architecture-template.md`，确保任何"宪章检查"或规则与更新后的原则一致
   - 读取 `.claude/templates/spec-functional-requirement-template.md`，确保范围/需求一致——如果宪章添加/删除了强制性章节或约束，则更新
   - 读取 `.claude/templates/tasks-template.md`，确保任务分类反映新添加或删除的原则驱动任务类型（例如，可观测性、版本控制、测试纪律）
   - 读取 `.claude/commands/*.md` 中的每个命令文件（包括本文件），以验证当需要通用指导时，不存在过时的引用（如仅限代理特定的名称）
   - 读取任何运行时指导文档（例如 `README.md`、`docs/quickstart.md` 或代理特定的指导文件（如果存在））。更新对已更改原则的引用

7. **生成同步影响报告**（作为 HTML 注释前置在更新后的宪章文件顶部）：
   - 版本变更：old → new
   - 修改的原则列表（如果重命名，则为旧标题 → 新标题）
   - 添加的章节
   - 删除的章节
   - 需要更新的模板（✅ 已更新 / ⚠ 待处理）及其文件路径
   - 如果任何占位符被有意推迟，则列出后续 TODO

8. **最终输出前的验证**：
   - No remaining unexplained bracket tokens.
   - Version line matches report.
   - Dates ISO format YYYY-MM-DD.
   - Principles are declarative, testable, and free of vague language ("should" → replace with MUST/SHOULD rationale where appropriate).

9. **创建目录并写入文件**：
   - 在**当前工作目录**创建目录：`mkdir -p spec/constitution`
   - 将完成的宪章写入**当前工作目录的** `spec/constitution/01-vision.md`（覆盖）
   - **重要**：永远不要修改工具目录下的任何文件

10. **向用户输出最终摘要**，包括：
   - New version and bump rationale.
   - Any files flagged for manual follow-up.
   - Suggested commit message (e.g., `docs: amend constitution to vX.Y.Z (principle additions + governance update)`).

Formatting & Style Requirements:

- Use Markdown headings exactly as in the template (do not demote/promote levels).
- Wrap long rationale lines to keep readability (<100 chars ideally) but do not hard enforce with awkward breaks.
- Keep a single blank line between sections.
- Avoid trailing whitespace.

If the user supplies partial updates (e.g., only one principle revision), still perform validation and version decision steps.

如果关键信息缺失（例如，批准日期确实未知），请插入 `TODO(<FIELD_NAME>): 说明` 并将其包含在同步影响报告的推迟项中。

**重要说明**：
- 始终从工具目录的 `.claude/templates/constitution-template.md` 读取模板
- 始终在**当前工作目录（项目根目录）**的 `spec/constitution/01-vision.md` 创建文件
- 永远不要修改工具目录（`spec-inspur-portable/.claude/`）下的任何文件
