# Hermes Agent — 多 Agent 软件开发团队

Hermes Agent 是一套用于构建多 Agent 协作软件开发团队的提示词系统。通过定义产品经理、项目经理、软件开发工程师、测试工程师、文档工程师和团队协调器等多个角色，帮助团队以标准化、可复用的方式完成软件项目从需求到交付的全流程。

## 团队角色

| 角色 | 文件 | 职责 |
|------|------|------|
| **团队协调器** | [hermes-team-coordinator.md](./hermes-team-coordinator.md) | 协调整个团队的工作流程，管理项目进度，确保各角色高效协作 |
| **产品经理** | [hermes-product-manager.md](./hermes-product-manager.md) | 需求分析、产品设计、编写 PRD 文档 |
| **项目经理** | [hermes-project-manager.md](./hermes-project-manager.md) | 项目规划、任务分解、进度管理 |
| **软件开发工程师** | [hermes-software-developer.md](./hermes-software-developer.md) | 技术设计、代码实现、单元测试 |
| **测试工程师** | [hermes-test-engineer.md](./hermes-test-engineer.md) | 测试计划、测试执行、Bug 管理 |
| **文档工程师** | [hermes-documentation-engineer.md](./hermes-documentation-engineer.md) | 用户文档、技术文档、文档维护 |

## 标准工作流程

```
用户需求
    ↓
[产品经理] → PRD 文档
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
1. 创建一个新对话，加载主协调器提示词（hermes-team-coordinator.md）。
2. 提供你的产品需求。
3. 按照主协调器的指引，依次调用各个角色完成工作。

### 方式二：并行协作
1. 为每个角色创建独立的对话 / Agent。
2. 将相应的提示词加载给每个 Agent。
3. 根据项目阶段，让多个 Agent 同时工作。
4. 主协调器负责整合各 Agent 的输出。

### 方式三：单一角色使用
你也可以单独使用某个角色的提示词，例如只使用产品经理来做需求分析，或者只使用测试工程师来做测试。

## 快速开始示例

假设你要开发一个待办事项应用：

1. **启动主协调器**：复制 [hermes-team-coordinator.md](./hermes-team-coordinator.md) 的内容作为提示词，输入“我想开发一个待办事项应用，请启动项目”。
2. **产品经理工作**：主协调器会调用产品经理，输出 PRD 文档。
3. **按流程继续**：依次进行项目规划、开发、测试、文档编写，最终得到完整的产品。

## 文件清单

```
hermes-agent/
├── hermes-team-coordinator.md          # 团队协调器
├── hermes-product-manager.md           # 产品经理
├── hermes-project-manager.md           # 项目经理
├── hermes-software-developer.md        # 软件开发工程师
├── hermes-test-engineer.md             # 测试工程师
├── hermes-documentation-engineer.md    # 文档工程师
├── HERMES_TEAM_README.md               # 团队提示词使用说明
└── README.md                           # 本文件
```

## 最近更新

- **2026-06-03**：新增 Hermes Agent 多角色提示词定义与团队 README。
- **2026-06-06**：基于 Hermes Agent 团队方法论，完成 K8s-TUI 产品需求文档（PRD）与项目计划。
- **2026-06-06**：初始化 Rust 开发环境（hello_world），验证工具链可用性。
- **2026-06-17**：K8s-TUI v0.1.0 完成交付，支持 Pod / ConfigMap / Secret / Deployment / Service / Node 管理与跨平台构建。

## 许可证

MIT License
