---
description: 完整的测试工作流程 - 分两阶段进行测试用例设计与自动化测试实施
---

## 用户输入

```text
$ARGUMENTS
```

在处理之前，你**必须**考虑用户输入（如果非空）。

## 工作流程概述

这是一个系统的测试工作流，分为两个独立阶段：

**阶段 1**：测试用例设计 - 根据需求/代码设计全面的测试用例
**阶段 2**：测试实施 - 编写自动化测试代码并执行

用户可以选择只执行阶段 1（设计测试用例），或执行完整的两个阶段。

## 执行步骤

### 0. 阶段选择

**目标**：明确用户要执行的阶段

1. **解析用户输入**：
   - 如果用户明确指定 `--phase-1` 或 `--design-only`：只执行阶段 1
   - 如果用户明确指定 `--phase-2` 或 `--implement-only`：从现有测试设计开始实施
   - 如果用户指定 `--full` 或未指定：执行完整的两阶段流程

2. **测试目标识别**：
   - 测试对象：特定功能 / 模块 / 全系统
   - 测试类型：单元测试 / 集成测试 / E2E 测试 / 全部
   - 测试依据：需求文档 / 现有代码 / 用户描述

3. **技术栈识别**：
   - 检测编程语言和框架
   - 确定推荐的测试框架：
     - **JavaScript/TypeScript**: Jest, Vitest, Mocha, Playwright
     - **Python**: pytest, unittest
     - **Java**: JUnit, TestNG
     - **C#**: xUnit, NUnit
     - **Go**: testing 包, testify
     - **Rust**: 内置测试框架

---

## 📋 阶段 1：测试用例设计

### 1. 需求/代码分析

**目标**：全面理解需要测试的功能

1. **读取需求文档**（如果存在）：
   - 功能规格说明
   - API 文档
   - 用户故事
   - 验收标准

2. **分析代码**（如果没有需求文档）：
   - 使用 Glob/Grep 找到相关文件
   - 使用 Read 工具阅读代码
   - 识别功能路径和逻辑

3. **创建 Todo 列表**（阶段 1）：
   ```
   - 分析需求/代码
   - 识别测试场景
   - 设计功能测试用例（正常路径）
   - 设计边界测试用例
   - 设计异常测试用例
   - 设计性能/安全测试用例（如需要）
   - 生成测试文档
   ```

### 2. 识别测试场景

**目标**：全面识别所有需要测试的场景

1. **功能路径分析**：
   - 主要业务流程（Happy Path）
   - 备选业务流程
   - 异常处理流程

2. **输入分析**：
   - 有效输入的类别
   - 无效输入的类别
   - 边界值

3. **状态分析**：
   - 系统的不同状态
   - 状态转换条件
   - 状态依赖关系

4. **依赖分析**：
   - 外部依赖（数据库、API、文件系统）
   - 需要模拟（Mock）的部分
   - 集成点

5. **测试场景清单**：
   ```
   场景 1：用户成功登录
   - 前置条件：用户已注册，账号未锁定
   - 输入：有效的用户名和密码
   - 预期：登录成功，返回 token
   - 优先级：高

   场景 2：用户登录失败 - 密码错误
   - 前置条件：用户已注册
   - 输入：有效用户名，错误密码
   - 预期：返回 401 错误
   - 优先级：高

   场景 3：用户登录失败 - 账号不存在
   ...
   ```

### 3. 设计测试用例

**目标**：为每个场景设计详细的测试用例

#### 3.1 正常路径测试（功能测试）

**目的**：验证功能在正常情况下是否工作

```markdown
## 用例 TC-001：用户成功登录

**优先级**：P0（高）
**类型**：功能测试

**前置条件**：
- 用户已注册
- 账号状态正常

**测试步骤**：
1. 调用 POST /api/login
2. 传入参数：username="test@example.com", password="correct_password"
3. 检查响应

**预期结果**：
- HTTP 状态码：200
- 响应包含：access_token, refresh_token
- Token 有效期：24小时

**数据准备**：
- 测试用户：test@example.com / correct_password
```

#### 3.2 边界值测试

**目的**：测试边界条件下的行为

```markdown
## 用例 TC-010：密码长度边界测试

**优先级**：P1（中）
**类型**：边界测试

**测试数据**：
- 最小长度：6 字符
- 最大长度：128 字符
- 边界-1：5 字符（应失败）
- 边界：6 字符（应成功）
- 边界+1：7 字符（应成功）
- 边界：128 字符（应成功）
- 边界+1：129 字符（应失败）

**预期结果**：
- < 6 字符：返回 400，"密码长度不能少于 6 位"
- > 128 字符：返回 400，"密码长度不能超过 128 位"
```

**常见边界值场景**：
- 数值：0, -1, 最大值, 最小值
- 字符串：空字符串, 最小长度, 最大长度, 超长
- 集合：空集合, 单元素, 最大容量
- 日期：过期, 未到期, 边界时间
- 分页：第一页, 最后一页, 空页

#### 3.3 异常路径测试

**目的**：验证错误处理是否正确

```markdown
## 用例 TC-020：SQL 注入攻击防护

**优先级**：P0（高）
**类型**：安全测试

**测试步骤**：
1. 调用 POST /api/login
2. 传入参数：username="admin' OR '1'='1", password="anything"

**预期结果**：
- 登录失败
- HTTP 状态码：401
- 不返回任何 token
- 日志记录异常尝试

## 用例 TC-021：空参数处理

**优先级**：P1（中）
**类型**：异常测试

**测试数据**：
- username 为空字符串
- password 为空字符串
- username 为 null
- password 为 null
- 缺少 username 参数
- 缺少 password 参数

**预期结果**：
- 返回 400 错误
- 错误消息："用户名和密码不能为空"
```

**常见异常场景**：
- 必填参数缺失
- 参数类型错误
- 参数格式错误（邮箱、URL、日期）
- 权限不足
- 资源不存在
- 并发冲突
- 网络超时
- 数据库连接失败

#### 3.4 集成测试用例

**目的**：验证模块间的协作

```markdown
## 用例 TC-100：完整的订单流程

**优先级**：P0（高）
**类型**：集成测试

**测试步骤**：
1. 用户登录
2. 创建订单（添加商品）
3. 选择支付方式
4. 完成支付
5. 查询订单状态

**验证点**：
- 每个步骤的响应正确
- 订单状态流转正确
- 库存正确扣减
- 支付记录正确
- 用户收到通知

**依赖**：
- 数据库：订单表、支付表
- 外部服务：支付网关
- 消息队列：通知服务
```

#### 3.5 性能测试用例

**目的**：验证系统性能指标

```markdown
## 用例 TC-200：API 响应时间

**优先级**：P1（中）
**类型**：性能测试

**测试场景**：
- 并发用户：10, 100, 1000
- 请求次数：每个并发级别发送 1000 次请求

**性能指标**：
- 平均响应时间：< 200ms
- P95 响应时间：< 500ms
- P99 响应时间：< 1000ms
- 错误率：< 0.1%

**测试工具**：
- Apache JMeter / k6 / Artillery
```

#### 3.6 安全测试用例

**目的**：发现安全漏洞

```markdown
## 用例 TC-300：认证绕过测试

**优先级**：P0（高）
**类型**：安全测试

**测试场景**：
- 无 token 访问受保护资源
- 过期的 token 访问
- 伪造的 token 访问
- 篡改的 token 访问

**预期结果**：
- 所有场景返回 401 或 403
- 不泄露敏感信息

## 用例 TC-301：权限提升测试

**优先级**：P0（高）
**类型**：安全测试

**测试场景**：
- 普通用户尝试访问管理员接口
- 用户 A 尝试访问用户 B 的资源
- 修改请求中的 user_id

**预期结果**：
- 返回 403 Forbidden
- 日志记录未授权访问
```

### 4. 测试数据准备

**目标**：准备测试所需的数据

1. **正常数据**：
   - 典型使用场景的数据
   - 覆盖各种数据类型

2. **边界数据**：
   - 最小值、最大值
   - 空值、null

3. **异常数据**：
   - 格式错误的数据
   - 超长数据
   - 特殊字符（SQL 注入、XSS）

4. **测试数据示例**：
   ```json
   // 有效数据
   {
     "username": "test@example.com",
     "password": "SecurePass123"
   }

   // 边界数据 - 最小长度
   {
     "username": "a@b.c",
     "password": "123456"
   }

   // 异常数据 - 无效邮箱
   {
     "username": "not-an-email",
     "password": "ValidPass123"
   }
   ```

### 5. 生成测试文档

**目标**：生成结构化的测试文档

```markdown
# 测试用例文档

**项目**：[项目名称]
**功能**：[功能名称]
**版本**：1.0.0
**日期**：[日期]
**设计者**：AI Assistant

## 测试范围

**测试对象**：
- 文件：src/auth/login.js
- API：POST /api/login
- 依赖：数据库、Redis

**测试类型**：
- ✅ 单元测试
- ✅ 集成测试
- ✅ 功能测试
- ✅ 边界测试
- ✅ 异常测试
- ✅ 安全测试

## 测试用例统计

| 类型 | 数量 | 优先级分布 |
|------|------|------------|
| 功能测试 | 15 | P0: 8, P1: 5, P2: 2 |
| 边界测试 | 8 | P0: 3, P1: 3, P2: 2 |
| 异常测试 | 12 | P0: 6, P1: 4, P2: 2 |
| 集成测试 | 5 | P0: 5, P1: 0, P2: 0 |
| 性能测试 | 3 | P0: 0, P1: 3, P2: 0 |
| 安全测试 | 6 | P0: 6, P1: 0, P2: 0 |

**总计**：49 个测试用例

## 测试用例清单

[此处列出所有测试用例的详细信息，参考上面的格式]

## Mock 策略

**需要 Mock 的依赖**：
- 数据库：使用内存数据库或 Mock
- 外部 API：使用 Mock 服务器
- 文件系统：使用临时目录

## 测试环境

**要求**：
- Node.js >= 18
- 测试数据库（SQLite/PostgreSQL）
- 环境变量配置

## 风险评估

**高风险测试**：
- 涉及支付流程的测试（使用测试账号）
- 删除数据的测试（使用测试数据库）

**缓解措施**：
- 使用独立的测试数据库
- 测试数据与生产数据隔离
- 敏感操作使用 Mock

## 下一步

- [ ] 审批测试用例
- [ ] 进入阶段 2：测试实施
- [ ] 配置测试环境
- [ ] 编写测试代码
```

### 6. 完成阶段 1

**目标**：标记完成并提供报告

```markdown
✅ 阶段 1 完成：测试用例设计

**测试范围**：登录模块

**测试用例统计**：
- 总数：49 个
- P0（高）：28 个
- P1（中）：15 个
- P2（低）：6 个

**测试类型**：
- 功能测试：15 个
- 边界测试：8 个
- 异常测试：12 个
- 集成测试：5 个
- 性能测试：3 个
- 安全测试：6 个

**测试文档**：已保存到 TEST_CASES.md

**下一步**：
- 选项 A：进入阶段 2 - 实施测试
- 选项 B：审查并调整测试用例
- 选项 C：稍后手动执行测试

请选择下一步操作（输入 A/B/C 或使用 /test --phase-2）
```

---

## 🚀 阶段 2：测试实施

### 7. 测试环境准备

**目标**：搭建测试环境和配置

1. **安装测试框架**：
   ```bash
   # JavaScript/TypeScript
   npm install --save-dev jest @types/jest

   # Python
   pip install pytest pytest-cov

   # Java
   # 添加 JUnit 依赖到 pom.xml
   ```

2. **创建测试目录结构**：
   ```
   project/
   ├── src/
   │   └── auth/
   │       └── login.js
   └── tests/
       ├── unit/
       │   └── auth/
       │       └── login.test.js
       ├── integration/
       │   └── auth/
       │       └── login-flow.test.js
       └── fixtures/
           └── auth-data.json
   ```

3. **配置测试工具**：

   **Jest 配置**（jest.config.js）：
   ```javascript
   module.exports = {
     testEnvironment: 'node',
     coverageDirectory: 'coverage',
     collectCoverageFrom: [
       'src/**/*.js',
       '!src/**/*.test.js'
     ],
     coverageThreshold: {
       global: {
         branches: 80,
         functions: 80,
         lines: 80,
         statements: 80
       }
     }
   };
   ```

   **Pytest 配置**（pytest.ini）：
   ```ini
   [pytest]
   testpaths = tests
   python_files = test_*.py
   python_classes = Test*
   python_functions = test_*
   addopts =
       --cov=src
       --cov-report=term-missing
       --cov-report=html
       --cov-fail-under=80
   ```

4. **创建测试辅助工具**：
   - Mock 数据生成器
   - 测试数据库设置
   - 测试 HTTP 服务器

### 8. 编写测试代码

**目标**：将测试用例转换为可执行的测试代码

#### 8.1 单元测试示例（Jest）

```javascript
// tests/unit/auth/login.test.js
const { login } = require('../../../src/auth/login');
const { User } = require('../../../src/models/user');

describe('Login - Unit Tests', () => {
  beforeEach(() => {
    // 每个测试前重置
    jest.clearAllMocks();
  });

  describe('TC-001: 用户成功登录', () => {
    it('should return token with valid credentials', async () => {
      // Arrange
      const mockUser = {
        id: 1,
        username: 'test@example.com',
        password: '$2b$10$hashed_password', // bcrypt hash
        isActive: true
      };

      User.findByUsername = jest.fn().mockResolvedValue(mockUser);
      bcrypt.compare = jest.fn().mockResolvedValue(true);
      jwt.sign = jest.fn().mockReturnValue('mock_token');

      // Act
      const result = await login('test@example.com', 'correct_password');

      // Assert
      expect(result).toHaveProperty('accessToken');
      expect(result.accessToken).toBe('mock_token');
      expect(User.findByUsername).toHaveBeenCalledWith('test@example.com');
      expect(bcrypt.compare).toHaveBeenCalled();
    });
  });

  describe('TC-021: 空参数处理', () => {
    it('should throw error with empty username', async () => {
      await expect(
        login('', 'password')
      ).rejects.toThrow('用户名和密码不能为空');
    });

    it('should throw error with null password', async () => {
      await expect(
        login('user@example.com', null)
      ).rejects.toThrow('用户名和密码不能为空');
    });
  });

  describe('TC-020: SQL 注入防护', () => {
    it('should prevent SQL injection', async () => {
      User.findByUsername = jest.fn().mockResolvedValue(null);

      await expect(
        login("admin' OR '1'='1", 'anything')
      ).rejects.toThrow('用户名或密码错误');

      // 验证没有执行意外的 SQL
      expect(User.findByUsername).toHaveBeenCalledWith("admin' OR '1'='1");
    });
  });
});
```

#### 8.2 集成测试示例

```javascript
// tests/integration/auth/login-flow.test.js
const request = require('supertest');
const app = require('../../../src/app');
const { db } = require('../../../src/database');

describe('Login - Integration Tests', () => {
  beforeAll(async () => {
    // 设置测试数据库
    await db.migrate.latest();
    await db.seed.run();
  });

  afterAll(async () => {
    // 清理测试数据库
    await db.destroy();
  });

  describe('TC-100: 完整的登录流程', () => {
    it('should complete full login flow', async () => {
      // 1. 登录
      const loginResponse = await request(app)
        .post('/api/login')
        .send({
          username: 'test@example.com',
          password: 'password123'
        });

      expect(loginResponse.status).toBe(200);
      expect(loginResponse.body).toHaveProperty('accessToken');

      const token = loginResponse.body.accessToken;

      // 2. 使用 token 访问受保护资源
      const profileResponse = await request(app)
        .get('/api/profile')
        .set('Authorization', `Bearer ${token}`);

      expect(profileResponse.status).toBe(200);
      expect(profileResponse.body.username).toBe('test@example.com');
    });
  });
});
```

#### 8.3 边界测试示例

```javascript
describe('TC-010: 密码长度边界测试', () => {
  const passwordTests = [
    { length: 5, valid: false, desc: '5 字符（应失败）' },
    { length: 6, valid: true, desc: '6 字符（边界，应成功）' },
    { length: 7, valid: true, desc: '7 字符（应成功）' },
    { length: 128, valid: true, desc: '128 字符（边界，应成功）' },
    { length: 129, valid: false, desc: '129 字符（应失败）' }
  ];

  passwordTests.forEach(({ length, valid, desc }) => {
    it(`should handle password of ${desc}`, async () => {
      const password = 'a'.repeat(length);

      if (valid) {
        const result = await register('test@example.com', password);
        expect(result).toHaveProperty('userId');
      } else {
        await expect(
          register('test@example.com', password)
        ).rejects.toThrow(/密码长度/);
      }
    });
  });
});
```

#### 8.4 性能测试示例

```javascript
describe('TC-200: API 响应时间', () => {
  it('should respond within 200ms on average', async () => {
    const iterations = 100;
    const times = [];

    for (let i = 0; i < iterations; i++) {
      const start = Date.now();
      await login('user@example.com', 'password');
      times.push(Date.now() - start);
    }

    const avgTime = times.reduce((a, b) => a + b, 0) / times.length;
    const maxTime = Math.max(...times);

    expect(avgTime).toBeLessThan(200);
    expect(maxTime).toBeLessThan(1000);
  });
});
```

### 9. Mock 策略实施

**目标**：正确使用 Mock 隔离测试

1. **Mock 数据库**：
   ```javascript
   // Mock User 模型
   jest.mock('../../../src/models/user', () => ({
     User: {
       findByUsername: jest.fn(),
       create: jest.fn(),
       update: jest.fn()
     }
   }));
   ```

2. **Mock 外部 API**：
   ```javascript
   // Mock axios
   jest.mock('axios');
   const axios = require('axios');
   axios.post.mockResolvedValue({ data: { success: true } });
   ```

3. **Mock 文件系统**：
   ```javascript
   const fs = require('fs');
   jest.mock('fs');
   fs.readFileSync.mockReturnValue('mock content');
   ```

4. **使用 Spy**：
   ```javascript
   // 监控函数调用但不改变行为
   const spy = jest.spyOn(console, 'log');
   // ... 执行代码
   expect(spy).toHaveBeenCalledWith('expected message');
   spy.mockRestore();
   ```

### 10. 运行测试

**目标**：执行测试并收集结果

1. **运行所有测试**：
   ```bash
   # JavaScript/TypeScript
   npm test

   # Python
   pytest

   # Java
   mvn test
   ```

2. **运行特定测试**：
   ```bash
   # 运行单个文件
   npm test -- login.test.js

   # 运行匹配模式的测试
   npm test -- --testNamePattern="TC-001"
   ```

3. **生成覆盖率报告**：
   ```bash
   npm test -- --coverage
   ```

4. **并行测试**（加速）：
   ```bash
   # Jest
   npm test -- --maxWorkers=4

   # Pytest
   pytest -n auto
   ```

### 11. 测试结果分析

**目标**：分析测试结果并处理失败

1. **查看测试报告**：
   ```
   Test Suites: 15 passed, 15 total
   Tests:       142 passed, 3 failed, 145 total
   Time:        8.234 s
   Coverage:    78.5% (statements)
   ```

2. **失败测试分析**：
   - **断言失败**：实际结果与预期不符
     - 检查测试用例设计
     - 检查代码实现
     - 更新测试或修复代码

   - **超时**：测试执行时间过长
     - 优化代码或增加超时时间
     - 检查是否有死循环

   - **错误异常**：代码抛出未捕获的异常
     - 添加错误处理
     - 更新测试用例

3. **覆盖率分析**：
   ```
   File                     | Stmts | Branch | Funcs | Lines |
   -------------------------|-------|--------|-------|-------|
   auth/login.js            |  85.7 |    75  |   100 |  85.7 |
   auth/register.js         |  72.2 |    50  |   100 |  72.2 |
   models/user.js           |  60.0 |    40  |   100 |  60.0 |
   -------------------------|-------|--------|-------|-------|
   All files                |  78.5 |    68.2 |   100 |  78.5 |

   **未覆盖的代码**：
   - auth/login.js:45-50 (错误处理分支)
   - models/user.js:123 (管理员权限分支)
   ```

4. **未覆盖代码处理**：
   - 为未覆盖的分支添加测试
   - 如果是死代码，删除它
   - 如果是不可达代码，更新测试

### 12. 标记 Todo 完成

- 将所有 Todo 项标记为 completed
- 向用户报告测试实施完成

## 完成报告示例

```markdown
✅ 测试实施完成

**测试范围**：登录模块

**测试统计**：
- 测试套件：15 个
- 测试用例：142 个
- 通过：139 个 ✅
- 失败：3 个 ❌
- 跳过：0 个

**覆盖率**：
- 语句覆盖率：78.5%
- 分支覆盖率：68.2%
- 函数覆盖率：100%
- 行覆盖率：78.5%

**测试类型分布**：
- 单元测试：120 个（全部通过）
- 集成测试：15 个（14 通过，1 失败）
- 边界测试：5 个（全部通过）
- 安全测试：2 个（全部通过）

**失败的测试**：
1. ❌ TC-100-3: 并发登录测试
   - 错误：Race condition in session handling
   - 位置：tests/integration/auth/login.test.js:45
   - 建议：添加锁机制或使用事务

2. ❌ TC-005-2: 密码过期测试
   - 错误：Expected 403 but got 200
   - 位置：tests/unit/auth/login.test.js:78
   - 建议：检查密码过期逻辑实现

3. ❌ TC-200-1: 性能测试
   - 错误：Average time 256ms exceeds threshold 200ms
   - 位置：tests/performance/login.test.js:12
   - 建议：优化数据库查询或增加缓存

**后续建议**：
1. 修复 3 个失败的测试
2. 提高分支覆盖率到 80%+
3. 为未覆盖的错误处理添加测试
4. 设置 CI/CD 自动运行测试

**测试文件**：
- tests/unit/auth/login.test.js
- tests/integration/auth/login.test.js
- tests/fixtures/auth-data.json

**报告保存**：
- 覆盖率报告：coverage/index.html
- 测试报告：test-results.json
```

## 测试最佳实践

### 编写测试的原则
1. **FIRST 原则**：
   - **F**ast：测试应该快速运行
   - **I**ndependent：测试之间相互独立
   - **R**epeatable：测试结果可重复
   - **S**elf-Validating：测试自动判断通过/失败
   - **T**imely：及时编写测试

2. **AAA 模式**：
   - **Arrange**：准备测试数据和环境
   - **Act**：执行被测试的代码
   - **Assert**：验证结果

3. **单一职责**：
   - 每个测试只验证一个行为
   - 测试名称应该描述测试的内容

### 测试命名规范
```javascript
// 好的测试名称
it('should return 401 when password is incorrect');
it('should create user when all fields are valid');
it('should throw error when username already exists');

// 不好的测试名称
it('test login');
it('works');
it('test1');
```

### 测试数据管理
1. **使用 Fixtures**：
   - 将测试数据保存在单独的文件
   - 便于复用和维护

2. **使用 Factory**：
   - 动态生成测试数据
   - 每次测试使用不同的数据

3. **清理测试数据**：
   - 每个测试后清理
   - 使用事务自动回滚

### 持续集成配置

在 CI/CD 中自动运行测试：

**GitHub Actions 示例**：
```yaml
name: Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
        with:
          node-version: '18'
      - run: npm install
      - run: npm test
      - uses: codecov/codecov-action@v2
```

## 工具和框架推荐

### JavaScript/TypeScript
- **测试框架**：Jest, Vitest, Mocha
- **断言库**：chai, assert
- **Mock 工具**：sinon, jest.mock
- **E2E 测试**：Playwright, Cypress, Puppeteer
- **性能测试**：k6, Artillery

### Python
- **测试框架**：pytest, unittest
- **Mock 工具**：unittest.mock, pytest-mock
- **覆盖率**：pytest-cov, coverage.py
- **E2E 测试**：Pytest-playwright, Selenium

### Java
- **测试框架**：JUnit, TestNG
- **Mock 工具**：Mockito, PowerMock
- **覆盖率**：JaCoCo

### C#
- **测试框架**：xUnit, NUnit
- **Mock 工具**：Moq, NSubstitute
- **覆盖率**：dotCover, Coverlet

### Go
- **测试框架**：testing 包, testify
- **Mock 工具**：gomock, mockgen
- **覆盖率**：go test -cover

### Rust
- **测试框架**：内置测试框架
- **Mock 工具**：mockall
- **覆盖率**：tarpaulin
