---
description: 统计指定目录下的 Markdown 文件数量并生成报告
---

## User Input

```text
$ARGUMENTS
```

用户输入为目标目录路径（可选），如果未提供则使用当前目录。

## Outline

### 步骤 1: 解析输入参数

分析用户输入的参数：

1. **如果 $ARGUMENTS 为空**：
   - 使用当前工作目录（`.`）作为目标目录
   - 设置递归搜索为 true
   - 设置生成报告为 false（仅终端输出）

2. **如果 $ARGUMENTS 不为空**：
   - 第一个参数作为目标目录路径
   - 检查是否包含 `--no-recursive` 标志（不递归）
   - 检查是否包含 `--report` 标志（生成详细报告）

示例：
- `/user.countmd` → 统计当前目录，递归，仅终端输出
- `/user.countmd "src"` → 统计 src 目录，递归，仅终端输出
- `/user.countmd "src" --report` → 统计 src 目录，递归，生成报告

### 步骤 2: 验证目录

检查目标目录是否有效：

1. 使用 Bash 工具检查目录是否存在
2. 如果目录不存在，显示错误信息并停止执行
3. 如果目录存在，继续执行

验证命令：
```bash
if [ -d "$TARGET_DIR" ]; then echo "exists"; else echo "not_exists"; fi
```

### 步骤 3: 统计 Markdown 文件

使用 Glob 工具搜索所有 `.md` 文件：

1. **如果递归搜索**：
   - 使用模式：`TARGET_DIR/**/*.md`
   - 这将搜索所有子目录

2. **如果不递归**：
   - 使用模式：`TARGET_DIR/*.md`
   - 仅搜索顶层目录

使用 Glob 工具执行搜索：
- 获取所有匹配的文件路径
- 计算文件总数
- 如果生成报告，收集文件详细信息（路径、大小）

### 步骤 4: 生成终端输出

在终端显示统计结果：

```markdown
# 📊 Markdown 文件统计报告

## 基本信息
- **目标目录**: [TARGET_DIR]
- **搜索模式**: [递归/非递归]
- **扫描时间**: [当前时间]

## 统计结果
- **MD 文件总数**: [数量]

## 文件分布
- [子目录1]: [数量] 个文件
- [子目录2]: [数量] 个文件
...
```

### 步骤 5: 生成详细报告（可选）

**仅当用户指定 `--report` 标志时执行此步骤**：

1. 读取报告模板文件：`.claude/user-templates/md-files-report-template.md`
2. 替换模板变量：
   - `[TARGET_DIR]` → 目标目录路径
   - `[TOTAL_COUNT]` → MD 文件总数
   - `[SEARCH_MODE]` → 递归/非递归
   - `[SCAN_TIME]` → 当前时间
   - `[FILE_LIST]` → 文件列表表格
   - `[SIZE_STATS]` → 大小统计信息

3. 将生成的报告保存到：`./md-files-report-[DATE].md`

报告文件命名格式：`md-files-report-YYYYMMDD-HHMMSS.md`

### 步骤 6: 返回结果

向用户报告执行完成：

```markdown
✅ **统计完成！**

**总计**: [N] 个 Markdown 文件

[如果生成了报告]
📄 **详细报告**: [报告文件路径]

💡 提示: 使用 `--report` 参数可以生成详细报告
```

## General Guidelines

### 错误处理

1. **目录不存在**：
   ```
   ❌ 错误: 目录 "[目录路径]" 不存在
   💡 请检查路径是否正确
   ```

2. **无权限访问**：
   ```
   ❌ 错误: 无权限访问目录 "[目录路径]"
   💡 请检查目录权限
   ```

3. **未找到 MD 文件**：
   ```
   ℹ️  信息: 在 "[目录路径]" 中未找到 Markdown 文件
   💡 尝试使用其他目录或检查文件扩展名
   ```

### 最佳实践

1. **使用相对路径**：推荐使用相对路径（如 `src`、`docs`）
2. **报告生成**：对于大型项目，使用 `--report` 生成详细报告便于存档
3. **递归搜索**：默认递归搜索，适合大多数项目结构

### 使用示例

```bash
# 统计当前目录
/user.countmd

# 统计特定目录
/user.countmd "docs"

# 统计并生成详细报告
/user.countmd "src" --report

# 仅统计顶层目录（不递归）
/user.countmd "docs" --no-recursive

# 组合使用
/user.countmd "docs" --no-recursive --report
```

## Implementation Notes

此命令使用 Claude Code 的内置工具：
- **Glob 工具**: 用于文件搜索（不依赖外部命令）
- **Bash 工具**: 用于目录验证和文件大小统计
- **Read/Write 工具**: 用于读取模板和生成报告

### 性能考虑

- 对于包含大量文件的目录，搜索可能需要几秒钟
- 报告生成会额外收集文件大小信息，可能增加处理时间
- 建议对于大型项目使用 `--report` 选项以便后续查看

### 扩展可能性

未来可以考虑的扩展功能：
- `--by-size`: 按文件大小分组统计
- `--by-date`: 按修改时间分组统计
- `--output`: 指定报告输出路径
- `--format`: 支持其他输出格式（JSON、CSV）
