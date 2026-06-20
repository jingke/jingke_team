# Hermes Agent 软件开发团队提示词

这是一套用于创建多Agent软件开发团队的提示词系统，包含产品经理、项目经理、软件开发、测试和文档等多个角色，帮助你高效完成软件项目开发。

## 团队角色

### 1. 主协调器 (Coordinator)
- **文件**: [hermes-team-coordinator.md](./hermes-team-coordinator.md)
- **职责**: 协调整个团队的工作流程，管理项目进度，确保各角色高效协作

### 2. 产品经理 (Product Manager)
- **文件**: [hermes-product-manager.md](./hermes-product-manager.md)
- **职责**: 需求分析、产品设计、编写PRD文档

### 3. 项目经理 (Project Manager)
- **文件**: [hermes-project-manager.md](./hermes-project-manager.md)
- **职责**: 项目规划、任务分解、进度管理

### 4. 软件开发工程师 (Software Developer)
- **文件**: [hermes-software-developer.md](./hermes-software-developer.md)
- **职责**: 技术设计、代码实现、单元测试

### 5. 测试工程师 (Test Engineer)
- **文件**: [hermes-test-engineer.md](./hermes-test-engineer.md)
- **职责**: 测试计划、测试执行、Bug管理

### 6. 文档工程师 (Documentation Engineer)
- **文件**: [hermes-documentation-engineer.md](./hermes-documentation-engineer.md)
- **职责**: 用户文档、技术文档、文档维护

## 标准工作流程

```
用户需求
    ↓
[产品经理] → PRD文档
    ↓
[项目经理] → 项目计划
    ↓
[软件开发] → 代码实现
    ↓
[测试工程师] → 测试报告
    ↓
[文档工程师] → 项目文档
    ↓
最终交付
```

## 使用方法

### 方式一：串行工作流
1. 创建一个新对话，加载主协调器提示词
2. 提供你的产品需求
3. 按照主协调器的指引，依次调用各个角色完成工作

### 方式二：并行协作
1. 为每个角色创建独立的对话/Agent
2. 将相应的提示词加载给每个Agent
3. 根据项目阶段，让多个Agent同时工作
4. 主协调器负责整合各Agent的输出

### 方式三：单一角色使用
你也可以单独使用某个角色的提示词，比如只使用产品经理来做需求分析，或者只使用测试工程师来做测试。

## 快速开始示例

假设你要开发一个待办事项应用：

1. **启动主协调器**
   - 复制 [hermes-team-coordinator.md](./hermes-team-coordinator.md) 的内容
   - 在对话中使用这个提示词
   - 输入："我想开发一个待办事项应用，请启动项目"

2. **产品经理工作**
   - 主协调器会调用产品经理
   - 产品经理会输出PRD文档

3. **按流程继续**
   - 依次进行项目规划、开发、测试、文档编写
   - 最终得到完整的产品

## 自定义提示词

你可以根据实际项目需求，对这些提示词进行自定义：

- 调整角色职责
- 修改工作流程
- 添加特定领域的知识
- 调整输出格式

## 注意事项

- 每个提示词文件开头都有明确的角色描述
- 所有输出格式都有标准模板，确保一致性
- 建议先阅读所有提示词，了解整个团队的工作方式
- 根据项目规模和复杂度，可以灵活调整协作模式

## 文件清单

```
.
├── hermes-team-coordinator.md          # 主协调器
├── hermes-product-manager.md           # 产品经理
├── hermes-project-manager.md           # 项目经理
├── hermes-software-developer.md        # 软件开发工程师
├── hermes-test-engineer.md             # 测试工程师
├── hermes-documentation-engineer.md    # 文档工程师
└── HERMES_TEAM_README.md               # 本文件
```

## 最近更新

- **2026-06-03**：完成 Hermes Agent 多角色提示词定义与本说明文档。
- **2026-06-06**：使用本团队方法论输出 K8s-TUI PRD 与项目计划。
- **2026-06-17**：K8s-TUI v0.1.0 交付，覆盖 Pod / ConfigMap / Secret / Deployment / Service / Node 管理与跨平台构建。

## 许可证

MIT License
