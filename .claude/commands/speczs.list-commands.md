---
description: 列出所有可用的命令（系统命令 + 用户自定义命令）
---

## User Input

```text
$ARGUMENTS
```

你 **MUST** 考虑用户输入（如果不为空）。

**如果 $ARGUMENTS 不为空**：
- 将其视为过滤关键词
- 只显示包含该关键词的命令

**如果 $ARGUMENTS 为空**：
- 显示所有可用的命令

## Outline

本命令用于列出所有可用的 Claude Code 命令，包括系统内置命令和用户自定义命令。

### 步骤 1: 扫描系统命令目录

使用 Glob 工具扫描 `.claude/commands/` 目录：

- 查找所有 `.md` 文件
- 提取命令名称（文件名去掉 `.md` 后缀）
- 排除模板文件（如 `*-template.md`）

### 步骤 2: 扫描用户命令目录

使用 Glob 工具扫描 `.claude/user-commands/` 目录：

- 查找所有 `.md` 文件
- 提取命令名称（文件名去掉 `.md` 后缀）
- 验证是否以 `user.` 开头

### 步骤 3: 读取命令描述

对于每个找到的命令文件：

- 读取文件的前 20 行
- 提取 frontmatter 中的 `description` 字段
- 如果没有 description，使用文件名作为默认描述

### 步骤 4: 生成命令列表报告

以清晰的格式展示所有命令：

```markdown
# 📋 可用命令列表

## 🔧 系统内置命令

这些命令位于 `.claude/commands/` 目录，是预装的功能命令。

| 命令名称 | 描述 |
|---------|------|
| `/speczs.analyze` | 执行非破坏性的跨文档一致性和质量分析 |
| `/speczs.bugfix` | 结构化的 Bug 修复工作流程 |
| `/speczs.checklist` | 根据用户需求生成自定义检查清单 |
| `/speczs.clarify` | 通过澄清问题来识别功能规范中未明确的领域 |
| `/speczs.codequality` | 全面的代码质量评估工作流程 |
| `/speczs.constitution` | 创建或更新项目宪章 |
| `/speczs.create-command` | 创建新的自定义命令 - 分析需求、设计方案并生成命令文件 |
| `/speczs.design` | 使用计划模板执行实现规划工作流程 |
| `/speczs.implement` | 通过执行开发任务来实现功能 |
| `/speczs.refactor` | 结构化的代码重构工作流程 |
| `/speczs.specify` | 从自然语言描述创建或更新功能规范 |
| `/speczs.summarize` | 从已有代码生成设计文档 |
| `/speczs.sync` | 智能同步工作流程 - 检测文档变化并更新代码 |
| `/speczs.taskstoissues` | 将现有任务转换为 GitHub Issues |
| `/speczs.tasks` | 基于设计文档生成任务列表 |
| `/speczs.test` | 完整的测试工作流程 |
| `/speczs.list-commands` | 列出所有可用的命令 |

**总计**: [N] 个系统命令

---

## 👤 用户自定义命令

这些命令位于 `.claude/user-commands/` 目录，是你创建的个性化命令。

| 命令名称 | 描述 |
|---------|------|
| `/user.countmd` | 统计指定目录下的 Markdown 文件数量并生成报告 |
| [继续列出所有用户命令...] |

**总计**: [N] 个用户命令

---

## 📝 使用说明

### 查看此列表
\`\`\`bash
/speczs.list-commands
\`\`\`

### 过滤命令
\`\`\`bash
/speczs.list-commands "关键词"
# 只显示包含关键词的命令
\`\`\`

### 创建新命令
\`\`\`bash
/speczs.create-command "你的命令功能描述"
\`\`\`

### 使用命令
- 系统命令: `/speczs.[command-name]` 或 `/[command-name]`
- 用户命令: `/user.[command-name]`

### 管理用户命令
- **源文件位置**: `.claude/user-commands/`
- **模板文件位置**: `.claude/user-templates/`
- **删除命令**: 直接删除对应的 `.md` 文件和系统副本
- **修改命令**: 编辑源文件后，重新复制到 `.claude/commands/`

---

**提示**:
- 创建自定义命令后，命令会自动复制到系统命令目录，**立即可用，无需重启**
- 修改用户命令后，记得重新复制到系统命令目录：
  \`\`\`bash
  cp .claude/user-commands/user.[name].md .claude/commands/user.[name].md
  \`\`\`
```

### 步骤 5: 处理过滤

如果用户提供了过滤参数（`$ARGUMENTS` 不为空）：

1. 只显示命令名称或描述中包含该关键词的命令
2. 在报告中显示过滤条件
3. 如果没有匹配结果，提示用户尝试其他关键词

### 步骤 6: 处理空列表

如果某个分类中没有找到命令，显示提示信息：

**系统命令为空**（不应该发生）:
```markdown
⚠️  警告：没有找到系统命令。这可能是配置问题。
```

**用户命令为空**:
```markdown
ℹ️  目前还没有用户自定义命令。

你可以使用以下命令创建：
\`\`\`bash
/speczs.create-command "创建一个[功能描述]的命令"
\`\`\`
```

## Examples

### 示例 1: 列出所有命令

**输入**: `/speczs.list-commands`

**输出**: 显示所有系统命令和用户命令的完整列表

### 示例 2: 过滤命令

**输入**: `/speczs.list-commands "test"`

**输出**:
```markdown
# 📋 命令列表 (过滤: "test")

## 🔧 匹配的系统命令

| 命令名称 | 描述 |
|---------|------|
| `/speczs.test` | 完整的测试工作流程 |
| `/speczs.taskstoissues` | 将现有任务转换为 GitHub Issues (包含"task") |

## 👤 匹配的用户命令

(无)
```

## Important Notes

1. **分类清晰**: 明确区分系统命令和用户命令
2. **格式一致**: 使用统一的表格格式展示命令
3. **描述准确**: 从命令文件的 frontmatter 中提取描述
4. **过滤友好**: 支持关键词过滤，帮助用户快速找到需要的命令
5. **使用指导**: 提供清晰的使用说明和管理提示

## Quality Assurance

在展示列表之前，自我检查：

- [ ] 我是否扫描了所有相关目录？
- [ ] 我是否正确提取了命令描述？
- [ ] 列表格式是否清晰易读？
- [ ] 我是否提供了使用说明？
- [ ] 过滤功能是否正常工作？
- [ ] 空列表是否有合适的提示？
