---
description: 智能同步工作流程 - 检测设计文档变化并智能更新代码，保留手动修改
---

## 用户输入

```text
$ARGUMENTS
```

在处理之前，你**必须**考虑用户输入（如果非空）。

## 工作流程概述

这是一个智能同步命令，用于检测设计文档的修改，对比当前代码实现，然后智能地更新代码，同时保留合理的手动修改。

**使用场景**：
- 修改了设计文档后，需要更新代码
- 需要了解设计文档与代码实现的一致性
- 想要安全地同步设计到代码，避免丢失手动修改

**关键特性**：
- 🔍 检测设计文档的变化
- 📊 对比设计文档与代码实现
- 🎯 智能识别需要更新的部分
- ✋ 保留合理的手动修改
- 📝 生成详细的变更报告

## 执行步骤

### 0. 前置检查

**目标**：验证环境和前置条件

1. **运行前置脚本**：
   ```bash
   {SCRIPT} --json --require-tasks --include-tasks
   ```
   获取 FEATURE_DIR 和可用文档列表

2. **检查必要文件**：
   - `design/01-architecture.md` - 必须存在
   - `task/01-development-tasks.md` - 必须存在
   - 实现代码目录（src/, app/, lib/ 等）

3. **创建 Todo 列表**：
   ```
   - 读取设计文档并解析变更
   - 读取现有代码并分析实现
   - 对比设计与实现，识别差异
   - 分类差异（需要更新 / 可保留 / 需确认）
   - 生成智能更新计划
   - 执行代码更新
   - 验证更新结果
   - 生成同步报告
   ```

### 1. 读取并分析设计文档

**目标**：理解设计的当前状态

1. **读取关键设计文档**：
   - `design/01-architecture.md` - 架构设计
   - `design/02-data-model.md` - 数据模型（如果存在）
   - `design/03-ui-ux.md` - UI/UX 设计（如果存在）
   - `design/contracts/` - API 契约（如果存在）

2. **提取设计信息**：
   - **文件结构**：应该有哪些文件和目录
   - **API 端点**：路由、方法、参数、返回值
   - **数据模型**：实体、字段、关系
   - **配置项**：环境变量、配置文件
   - **依赖包**：需要的库和框架

3. **记录设计的"指纹"**：
   ```markdown
   ## 设计指纹

   **架构设计**：
   - 技术栈：[栈列表]
   - 项目结构：[目录树]
   - 配置文件：[配置列表]

   **API 设计**：
   - GET /api/users - 获取用户列表
   - POST /api/users - 创建用户
   - GET /api/users/:id - 获取单个用户
   - PUT /api/users/:id - 更新用户
   - DELETE /api/users/:id - 删除用户

   **数据模型**：
   - User: id, name, email, password, createdAt
   - Post: id, title, content, authorId, createdAt

   **依赖包**：
   - express@4.18.0
   - prisma@5.0.0
   - jest@29.5.0
   ```

### 2. 读取并分析现有代码

**目标**：理解当前的实现状态

1. **扫描代码库**：
   ```bash
   # 识别项目结构
   find src -type f -name "*.js" -o -name "*.ts" -o -name "*.py" | head -50
   ```

2. **分析代码结构**：
   - 实际存在的文件和目录
   - 代码中定义的 API 端点
   - 代码中实现的数据模型
   - 实际使用的依赖包

3. **提取代码"指纹"**：
   ```markdown
   ## 代码指纹

   **实际文件**：
   - src/app.js
   - src/routes/userRoutes.js
   - src/models/User.js
   - src/controllers/userController.js

   **实际 API**：
   - GET /api/users ✓
   - POST /api/users ✓
   - GET /api/users/:id ✓
   - PUT /api/users/:id ✗ (未实现)
   - DELETE /api/users/:id ✗ (未实现)

   **实际模型**：
   - User: id, name, email ✓
   - User: missing password field
   - Post: not implemented

   **实际依赖**：
   - express@4.18.0 ✓
   - prisma@5.0.0 ✓
   - jest@29.5.0 ✗ (未安装)
   ```

### 3. 对比设计与实现

**目标**：识别差异并分类

#### 3.1 差异识别矩阵

创建详细的对比表：

```markdown
## 设计 vs 实现对比

### 文件结构对比

| 设计中的文件 | 实际状态 | 差异类型 | 优先级 |
|-------------|---------|---------|--------|
| src/app.js | ✓ 存在 | 无 | - |
| src/routes/userRoutes.js | ✓ 存在 | 无 | - |
| src/routes/postRoutes.js | ✗ 不存在 | 缺失文件 | P0 |
| src/middleware/auth.js | ✓ 存在 | 手动修改了逻辑 | P1 |
| src/config/database.js | ✓ 存在 | 配置不同 | P1 |

### API 端点对比

| 设计的 API | 实际状态 | 差异类型 | 优先级 |
|-----------|---------|---------|--------|
| GET /api/users | ✓ 已实现 | 无 | - |
| POST /api/users | ✓ 已实现 | 无 | - |
| GET /api/users/:id | ✓ 已实现 | 无 | - |
| PUT /api/users/:id | ✗ 未实现 | 缺失功能 | P0 |
| DELETE /api/users/:id | ✗ 未实现 | 缺失功能 | P0 |
| GET /api/posts | ✗ 未实现 | 缺失功能 | P1 |

### 数据模型对比

| 设计的模型 | 实际状态 | 差异类型 | 优先级 |
|-----------|---------|---------|--------|
| User.id | ✓ 存在 | 无 | - |
| User.name | ✓ 存在 | 无 | - |
| User.email | ✓ 存在 | 无 | - |
| User.password | ✗ 缺失 | 缺失字段 | P0 |
| User.createdAt | ✓ 存在 | 类型不同（Date vs String） | P1 |
| Post | ✗ 未实现 | 缺失模型 | P1 |

### 配置对比

| 设计配置 | 实际状态 | 差异类型 | 优先级 |
|---------|---------|---------|--------|
| PORT=3000 | ✓ 匹配 | 无 | - |
| DATABASE_URL | ✓ 存在 | 值不同 | P2 |
| JWT_SECRET | ✗ 缺失 | 缺失配置 | P0 |
```

#### 3.2 差异分类

将差异分为三类：

**类型 A：需要更新**（设计明确要求，代码不符合）
- 缺失的文件、API、模型
- 实现与设计不符（字段类型、API 签名等）
- 缺失的配置

**类型 B：手动修改**（代码与设计不同，但可能是合理的）
- 添加了设计未提到的功能
- 修改了某些实现逻辑
- 使用了不同的技术方案

**类型 C：设计过时**（设计文档落后于代码）
- 代码实现了新功能，设计未更新
- 设计文档中的错误或过时信息

### 4. 生成智能更新计划

**目标**：创建一个安全的更新策略

#### 4.1 更新策略制定

为每个差异制定处理策略：

```markdown
## 更新计划

### P0 - 关键更新（必须执行）

**1. 添加缺失的 User.password 字段**
- 文件：src/models/User.js
- 操作：添加 password 字段（hash, salt）
- 理由：设计要求，安全性必需
- 影响：需要修改注册、登录逻辑
- 风险：中等

**2. 实现缺失的 API**
- 文件：src/routes/userRoutes.js
- 操作：添加 PUT /api/users/:id, DELETE /api/users/:id
- 理由：设计要求，CRUD 完整性
- 影响：需要添加 controller 方法
- 风险：低

**3. 添加缺失的 JWT_SECRET 配置**
- 文件：.env.example
- 操作：添加 JWT_SECRET=your-secret-key
- 理由：认证功能必需
- 影响：需要更新认证中间件
- 风险：中等

### P1 - 重要更新（建议执行）

**1. 修复 User.createdAt 类型**
- 文件：src/models/User.js
- 操作：将类型从 String 改为 Date
- 理由：设计要求，更好的日期处理
- 影响：可能需要数据迁移
- 风险：中等

**2. 实现文章管理功能**
- 文件：src/routes/postRoutes.js（新建）
- 操作：实现文章 CRUD
- 理由：设计要求
- 影响：新增功能模块
- 风险：低

### P2 - 可选更新（可以延后）

**1. 统一数据库配置**
- 文件：src/config/database.js
- 操作：更新 DATABASE_URL
- 理由：配置一致性
- 影响：配置变更
- 风险：低

### 手动修改保留（不覆盖）

**1. 认证中间件的额外逻辑**
- 文件：src/middleware/auth.js
- 现状：添加了速率限制
- 决定：保留手动修改
- 理由：改进了安全性，不违反设计

**2. 用户控制器的额外验证**
- 文件：src/controllers/userController.js
- 现状：添加了邮箱格式验证
- 决定：保留手动修改
- 理由：增强了数据验证，与设计一致
```

#### 4.2 冲突检测与处理

检测可能的冲突：

```markdown
## 潜在冲突

**冲突 1：User.createdAt 类型变更**
- 设计要求：Date 类型
- 当前实现：String 类型
- 影响：所有使用该字段的代码
- 解决方案：
  1. 修改模型定义
  2. 更新相关代码
  3. 考虑数据迁移脚本
- 需要用户确认：是

**冲突 2：认证逻辑变更**
- 设计要求：JWT 认证
- 当前实现：Session + JWT 混合
- 影响：登录、注销流程
- 解决方案：
  1. 保留 Session 作为备选
  2. 标注为"扩展功能"
- 需要用户确认：否
```

### 5. 用户确认

**目标**：让用户批准更新计划

1. **展示更新摘要**：
   ```markdown
   ## 同步摘要

   **检测到的差异**：15 个

   **分布**：
   - 需要更新（P0）：3 个
   - 建议更新（P1）：5 个
   - 可选更新（P2）：4 个
   - 手动修改保留：3 个

   **预估工作量**：2-3 小时

   **风险等级**：中等
   ```

2. **询问用户**：
   ```
   是否继续执行更新？

   选项：
   A. 全部执行（P0 + P1 + P2）
   B. 只执行关键更新（P0）
   C. 自定义选择
   D. 查看详细计划后再决定
   E. 取消
   ```

3. **处理用户选择**：
   - **A**：执行所有更新
   - **B**：只执行 P0 级别的更新
   - **C**：让用户选择具体要更新的项
   - **D**：展示完整的更新计划
   - **E**：取消更新，保存计划供后续参考

### 6. 执行代码更新

**目标**：安全地应用更新

#### 6.1 更新前准备

1. **建议创建备份**：
   ```bash
   # 提醒用户提交当前更改
   git add .
   git commit -m "Before sync: backup current state"
   ```

2. **创建更新分支**（如果使用 git）：
   ```bash
   git checkout -b sync/update-$(date +%Y%m%d)
   ```

#### 6.2 执行更新（按优先级）

**P0 - 关键更新**：

1. **添加缺失的字段**：
   ```javascript
   // 读取：src/models/User.js
   // 修改：添加 password 字段
   const User = sequelize.define('User', {
     id: { type: DataTypes.INTEGER, primaryKey: true },
     name: { type: DataTypes.STRING },
     email: { type: DataTypes.STRING, unique: true },
     password: {  // 新增
       type: DataTypes.STRING,
       allowNull: false
     },
     createdAt: { type: DataTypes.DATE }
   });
   ```

2. **实现缺失的 API**：
   ```javascript
   // 读取：src/routes/userRoutes.js
   // 修改：添加 PUT 和 DELETE 路由
   router.put('/:id', userController.updateUser);
   router.delete('/:id', userController.deleteUser);

   // 读取：src/controllers/userController.js
   // 修改：添加 updateUser 和 deleteUser 方法
   exports.updateUser = async (req, res) => {
     // 实现...
   };
   exports.deleteUser = async (req, res) => {
     // 实现...
   };
   ```

3. **添加缺失的配置**：
   ```bash
   # 读取：.env.example
   # 修改：添加 JWT_SECRET
   JWT_SECRET=your-secret-key-here
   ```

**P1 - 重要更新**：

1. **修复类型**：
   ```javascript
   // 修改 User.createdAt 类型
   createdAt: {
     type: DataTypes.DATE,  // 从 DataTypes.STRING 改为 DataTypes.DATE
     defaultValue: DataTypes.NOW
   }
   ```

2. **实现新模块**：
   ```javascript
   // 创建：src/routes/postRoutes.js
   const express = require('express');
   const router = express.Router();
   const postController = require('../controllers/postController');

   router.get('/', postController.getAllPosts);
   router.post('/', postController.createPost);
   // ...
   ```

**保留手动修改**：

- 在更新时检查文件是否包含合理的额外代码
- 如果发现额外逻辑，询问是否保留
- 标注手动修改的部分，便于后续识别

#### 6.3 更新原则

1. **最小化修改**：只修改必要的部分
2. **保留改进**：如果手动修改是合理的改进，保留它
3. **添加注释**：为自动添加的代码添加注释
   ```javascript
   // AUTO-GENERATED: Added by sync command to match design spec
   // Design: design/01-architecture.md#api-routes
   router.put('/:id', userController.updateUser);
   ```

### 7. 验证更新结果

**目标**：确保更新正确且完整

1. **语法检查**：
   ```bash
   # 检查代码语法
   npm run lint
   # 或
   python -m py_compile src/**/*.py
   ```

2. **类型检查**（如果使用 TypeScript）：
   ```bash
   npx tsc --noEmit
   ```

3. **运行测试**：
   ```bash
   npm test
   ```

4. **功能验证**：
   - 手动测试新增的 API
   - 验证修改的功能正常工作
   - 检查没有破坏现有功能

### 8. 生成同步报告

**目标**：记录所有变更，便于审查

```markdown
# 同步报告

**同步时间**：2025-02-04 10:30
**同步范围**：001-user-authentication
**设计版本**：design/01-architecture.md (v1.2)

## 执行摘要

**总差异数**：15
**已更新**：8
**保留手动修改**：3
**延后处理**：4

## 详细变更

### 新增文件

- ✅ src/controllers/postController.js
- ✅ src/routes/postRoutes.js
- ✅ src/models/Post.js

### 修改的文件

- ✅ src/models/User.js
  - 添加 password 字段
  - 修改 createdAt 类型：String → Date

- ✅ src/routes/userRoutes.js
  - 添加 PUT /api/users/:id
  - 添加 DELETE /api/users/:id

- ✅ src/controllers/userController.js
  - 添加 updateUser 方法
  - 添加 deleteUser 方法

- ✅ .env.example
  - 添加 JWT_SECRET 配置

### 保留的手动修改

- ✅ src/middleware/auth.js
  - 保留了速率限制逻辑

- ✅ src/controllers/userController.js
  - 保留了邮箱格式验证

### 延后处理

- ⏸️ src/config/database.js
  - DATABASE_URL 更新（P2）

- ⏸️ 数据迁移脚本
  - createdAt 字段类型迁移

## 验证结果

- ✅ 语法检查通过
- ✅ 类型检查通过
- ⚠️ 测试：3 个测试需要更新
- ✅ 功能验证通过

## 下一步建议

1. 更新测试用例以匹配新的 API
2. 考虑创建数据迁移脚本
3. 更新 API 文档
4. 运行完整的测试套件

## Git 提交建议

```bash
git add .
git commit -m "sync: update code to match design v1.2

- Add password field to User model
- Implement PUT and DELETE for /api/users
- Add Post model and routes
- Fix User.createdAt type (String → Date)
- Preserve manual improvements (rate limiting, validation)

Ref: design/01-architecture.md
"
```
```

### 9. 标记 Todo 完成

- 将所有 Todo 项标记为 completed
- 向用户报告同步完成

## 完成报告示例

```markdown
✅ 同步完成

**检测到的差异**：15 个
**已更新**：8 个
**保留手动修改**：3 个
**延后处理**：4 个

**主要更新**：
- ✅ 添加 User.password 字段
- ✅ 实现 PUT/DELETE API
- ✅ 添加 Post 模块
- ✅ 修复 createdAt 类型

**保留的手动改进**：
- ✅ 认证中间件的速率限制
- ✅ 用户控制器的额外验证

**验证结果**：
- ✅ 语法检查通过
- ✅ 类型检查通过
- ⚠️ 3 个测试需要更新

**详细报告**：已保存到 SYNC_REPORT.md

**建议下一步**：
1. 更新测试用例
2. 创建数据迁移脚本
3. 运行完整测试套件
```

## 智能决策规则

### 什么时候覆盖代码？

**应该覆盖**：
- 代码明显错误，设计正确
- 缺失设计要求的功能
- API 签名与设计不符
- 数据模型字段缺失或类型错误

**不应该覆盖**：
- 代码实现了设计未提到的合理功能
- 代码改进了设计的某些方面
- 代码有更好的实现方式（需要确认）
- 业务逻辑的合理优化

### 需要用户确认的场景

1. **冲突的修改**：设计和代码都修改了同一部分
2. **类型变更**：可能影响兼容性
3. **删除功能**：代码有但设计没有的功能
4. **架构变更**：重大结构变化

### 自动保留的场景

1. **添加的字段**：代码有但设计未提到的字段
2. **额外的验证**：增强了数据验证
3. **性能优化**：改进了性能但不改变功能
4. **安全增强**：添加了安全措施

## 与其他命令的配合

### 推荐的工作流

**场景 1：修改设计后同步**
```
1. 手动编辑 design/01-architecture.md
2. /speczs.sync
   → 检测变化 → 智能更新 → 生成报告
3. /speczs.implement
   → 继续实现未完成的任务
```

**场景 2：定期同步**
```
1. 开发一段时间后
2. /speczs.sync
   → 检查设计与代码的一致性
   → 更新缺失的部分
3. /speczs.codequality
   → 评估更新后的代码质量
```

**场景 3：多人协作**
```
1. 开发者 A 修改设计
2. 开发者 B 运行 /speczs.sync
   → 了解设计变更
   → 更新自己的代码
3. /speczs.test
   → 确保更新后测试通过
```

## 最佳实践

### 1. 频繁同步
- 每次修改设计后立即同步
- 避免设计漂移过大

### 2. 版本控制
- 同步前提交代码
- 同步后创建新提交
- 便于回滚

### 3. 渐进式更新
- 先同步 P0（关键）更新
- 测试通过后再同步 P1、P2

### 4. 文档更新
- 同步后更新相关文档
- 保持设计文档的准确性

### 5. 团队协作
- 同步前与团队沟通
- 大的变更需要团队评审
- 记录设计变更的原因

## 常见问题

### Q: 会覆盖我的手动修改吗？
A: 会尽力保留合理的手动修改。对于冲突的部分，会先询问你。

### Q: 如果同步后出错了怎么办？
A: 如果你使用了 git，可以直接回滚到同步前的提交。

### Q: 可以只同步特定的部分吗？
A: 可以。在确认阶段选择"自定义选择"，然后指定要同步的项目。

### Q: 同步会更新设计文档吗？
A: 不会。同步是单向的：设计 → 代码。如果需要更新设计文档，请手动编辑。

### Q: 如何知道哪些是自动生成的代码？
A: 自动生成的代码会有注释标注，例如：
```javascript
// AUTO-GENERATED: Added by sync command
// Design: design/01-architecture.md#api-routes
```

## 技术实现细节

### 差异检测算法

1. **文件级对比**：
   - 设计中的文件 vs 实际文件
   - 使用文件路径和名称匹配

2. **内容级对比**：
   - API 端点：解析路由定义
   - 数据模型：解析模型定义
   - 配置：解析配置文件

3. **语义对比**：
   - 不仅比较文本，还比较语义
   - 例如：`id: number` vs `id: int` 视为相同

### 智能合并策略

1. **新增**：直接添加
2. **删除**：标记为"可能需要删除"，不实际删除
3. **修改**：比较差异，询问用户
4. **冲突**：高亮显示，让用户选择

### 安全措施

1. **备份提醒**：更新前提醒备份
2. **语法验证**：每次修改后验证语法
3. **测试提醒**：更新后提醒运行测试
4. **回滚指南**：提供回滚步骤

这个命令确保了设计文档和代码实现的一致性，同时保护了你的手动改进，是 spec-driven development 的关键工具。
