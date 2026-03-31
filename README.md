# Claude Code — Source Code Analysis

> **声明 / Disclaimer**  
> 本仓库据称为 Anthropic **Claude Code** 的泄露源码，由社区整理归档，仅供技术研究与学习用途。代码版权归 Anthropic 所有。请勿用于商业用途。  
> This repository is reportedly the leaked source code of Anthropic's **Claude Code**. It is archived for technical research and educational purposes only. Copyright belongs to Anthropic. Do not use for commercial purposes.

---

## 项目简介 / Overview

**Claude Code** 是 Anthropic 开发的一款面向开发者的 **AI 编程助手 CLI 工具**，深度集成了 Claude 大语言模型的 Agentic（代理）能力。它运行于终端中，能够自主理解项目结构、读写文件、执行 Shell 命令、浏览网页、管理 Git，并通过多种工具链完成复杂的软件工程任务。

**Claude Code** is an **AI-powered coding assistant CLI** built by Anthropic. It integrates Claude LLM's agentic capabilities directly into the terminal, enabling autonomous understanding of project structure, file read/write, shell command execution, web browsing, Git management, and completion of complex software engineering tasks via a rich toolchain.

---

## 技术栈 / Tech Stack

| 层次 | 技术 |
|------|------|
| **运行时** | [Bun](https://bun.sh)（主要）/ Node.js（兼容） |
| **语言** | TypeScript |
| **终端 UI** | [React](https://react.dev/) + [Ink](https://github.com/vadimdemedes/ink)（终端渲染） |
| **构建** | Bun Bundler，使用 `feature()` 标志进行 Dead Code Elimination |
| **API** | [@anthropic-ai/sdk](https://github.com/anthropic-ai/sdk-python) |
| **工具协议** | [Model Context Protocol](https://modelcontextprotocol.io) (MCP) |
| **Schema 验证** | [Zod v4](https://zod.dev/) |
| **Feature Flags** | [GrowthBook](https://www.growthbook.io/) |
| **可观测性** | [OpenTelemetry](https://opentelemetry.io/) / Statsig |
| **认证** | OAuth 2.0（Anthropic API + Claude.ai） |
| **文件搜索** | [ripgrep](https://github.com/BurntSushi/ripgrep) |
| **其他工具库** | lodash-es, chalk, commander, React |

---

## 项目结构 / Project Structure

```
src/
├── main.tsx                  # 主应用入口（803KB，核心调度逻辑）
├── QueryEngine.ts            # Agentic 主循环引擎
├── query.ts                  # Claude API 查询逻辑
├── context.ts                # 上下文收集（Git、目录、项目信息）
├── Tool.ts                   # 工具基类定义
├── tools.ts                  # 工具注册表
├── commands.ts               # 斜杠命令注册表
├── cost-tracker.ts           # Token 用量与费用追踪
├── bootstrap/
│   └── state.ts              # 全局状态管理（单例）
├── entrypoints/
│   ├── cli.tsx               # CLI 启动入口
│   ├── init.ts               # 初始化逻辑（配置、遥测、认证）
│   ├── mcp.ts                # MCP 服务端入口
│   └── sdk/                  # Agent SDK 类型导出
├── tools/                    # 所有内置工具实现（40+）
├── commands/                 # 所有斜杠命令实现（70+）
├── components/               # React/Ink UI 组件（100+）
├── services/                 # 后端服务层
│   ├── analytics/            # GrowthBook、OpenTelemetry
│   ├── api/                  # Anthropic API 封装
│   ├── mcp/                  # MCP 客户端/配置
│   ├── lsp/                  # Language Server Protocol
│   ├── compact/              # 上下文压缩/摘要
│   ├── oauth/                # OAuth 认证流程
│   ├── policyLimits/         # 使用策略限制
│   ├── remoteManagedSettings/# 企业 MDM 托管设置
│   ├── voice.ts              # 语音输入输出
│   └── SessionMemory/        # 跨会话持久记忆
├── utils/                    # 工具函数（500+ 文件）
│   ├── auth.ts               # 认证（API Key、OAuth、AWS、GCP）
│   ├── config.ts             # 配置管理（全局/项目级）
│   ├── git.ts                # Git 操作封装
│   ├── model/                # 模型选择与能力检测
│   ├── permissions/          # 权限模式管理
│   ├── plugins/              # 插件系统
│   ├── swarm/                # 多 Agent 协同
│   ├── teleport/             # 远程会话执行
│   ├── worktree.ts           # Git Worktree 支持
│   ├── hooks.ts              # 生命周期钩子系统
│   ├── sessionStorage.ts     # 会话存储与转录
│   └── settings/             # 层级化设置系统
├── constants/
│   ├── prompts.ts            # 系统提示词构建
│   └── product.ts            # 产品 URL 配置
└── migrations/               # 配置迁移脚本
```

---

## 核心模块详解 / Core Modules

### 1. Agentic 主循环（QueryEngine + query.ts）

`QueryEngine.ts` 是整个系统的核心控制器，实现了经典的 **ReAct（Reason + Act）** Agentic 循环：

1. 收集系统上下文（项目信息、Git 状态、`CLAUDE.md` 指令）
2. 构建含工具定义的 API 请求，发送至 Claude 模型
3. 解析模型返回的 `tool_use` 调用，分发给对应工具执行
4. 将工具结果作为 `tool_result` 追加到对话，继续下一轮
5. 遇到 `end_turn` 或用户中断时退出循环

`query.ts` 负责与 Anthropic API 通信，包含：
- 自动上下文压缩（Auto Compact）
- 流式响应处理
- 错误重试与速率限制处理
- Token 计数与缓存策略

### 2. 工具系统 / Tool System（40+ 工具）

| 工具 | 功能 |
|------|------|
| `BashTool` | 执行 Bash 命令（macOS/Linux） |
| `PowerShellTool` | 执行 PowerShell 命令（Windows） |
| `FileReadTool` | 读取文件内容（支持行范围） |
| `FileWriteTool` | 写入/创建文件 |
| `FileEditTool` | 精确字符串替换编辑文件 |
| `GlobTool` | 文件名 glob 模式匹配 |
| `GrepTool` | 基于 ripgrep 的代码搜索 |
| `WebFetchTool` | 抓取网页内容 |
| `WebSearchTool` | 网络搜索 |
| `AgentTool` | 启动子 Agent（并行或串行） |
| `NotebookEditTool` | 编辑 Jupyter Notebook |
| `LSPTool` | 语言服务器协议集成（类型检查、跳转定义） |
| `MCPTool` | 调用 MCP 服务器工具 |
| `TodoWriteTool` | 任务清单管理 |
| `AskUserQuestionTool` | 交互式向用户提问 |
| `TaskCreateTool` | 创建后台任务 |
| `SkillTool` | 执行可复用技能脚本 |
| `EnterPlanModeTool` | 进入计划模式 |
| `EnterWorktreeTool` | 进入 Git Worktree 隔离环境 |
| `TeamCreateTool` | 创建多 Agent 团队 |
| `SendMessageTool` | Agent 间消息传递 |
| `ScheduleCronTool` | 定时任务调度 |
| `SleepTool` | 主动模式休眠（KAIROS 特性） |
| `REPLTool` | 交互式 REPL 执行（内部） |

### 3. 斜杠命令 / Slash Commands（70+ 命令）

用户可在对话中输入 `/命令` 触发特殊功能：

| 类别 | 命令示例 |
|------|---------|
| **项目** | `/init`, `/config`, `/context`, `/memory` |
| **代码** | `/review`, `/diff`, `/commit`, `/commit-push-pr`, `/pr_comments` |
| **会话** | `/resume`, `/session`, `/compact`, `/export`, `/rename` |
| **模型** | `/model`, `/effort`, `/fast`, `/thinking` |
| **工具** | `/mcp`, `/skills`, `/plugins`, `/hooks` |
| **系统** | `/login`, `/logout`, `/doctor`, `/stats`, `/cost`, `/usage` |
| **UI** | `/theme`, `/vim`, `/keybindings`, `/output-style` |
| **高级** | `/teleport`, `/plan`, `/tasks`, `/agents`, `/voice` |
| **调试** | `/debug`, `/share`, `/issue`, `/feedback` |

### 4. 权限系统 / Permission System

Claude Code 支持三种运行权限模式：

- **Default（默认）**：工具执行前询问用户确认
- **Auto（自动）**：在白名单范围内自动执行，高风险操作仍需确认
- **Bypass（绕过）**：跳过所有权限提示（仅限受信任环境）

权限模式通过 `--permission-mode` CLI 标志或配置文件设置，支持细粒度的工具白名单/黑名单配置。

### 5. MCP 协议支持 / Model Context Protocol

完整实现了 [MCP](https://modelcontextprotocol.io) 客户端，支持：

- `stdio`（本地子进程）
- `SSE`（HTTP Server-Sent Events）
- `HTTP`（Streamable HTTP）
- `WebSocket`
- `SDK`（内联 SDK 注入）

支持配置作用域：`local`、`user`、`project`、`enterprise`、`claudeai`。

### 6. 多 Agent 协同 / Multi-Agent (Swarms)

- **AgentTool**：启动并行子 Agent，各自独立执行任务
- **TeamCreateTool / SendMessageTool**：构建 Agent 团队，支持 Agent 间通信
- **COORDINATOR_MODE**：协调者模式，统一调度多个 Agent
- **Worktree 模式**：每个 Agent 在独立 Git Worktree 中工作，避免冲突

### 7. 会话与记忆 / Sessions & Memory

- 会话持久化存储（含完整对话转录）
- 支持恢复历史会话（`/resume`）
- **SessionMemory**：自动提取并跨会话保留重要上下文
- **CLAUDE.md**：项目级持久化指令文件（`.claude/CLAUDE.md`）
- **Memdir**：基于文件系统的持久记忆目录

### 8. 上下文压缩 / Context Compaction

当对话接近模型上下文窗口限制时，自动触发压缩：
- **Auto Compact**：自动摘要历史消息
- **Reactive Compact**：响应式压缩
- **MicroCompact**：细粒度压缩
- 支持缓存感知，最大化 prompt caching 效益

### 9. 配置系统 / Configuration

层级化配置，优先级从高到低：

1. CLI 参数
2. 环境变量
3. 项目配置（`.claude/settings.json`）
4. 用户配置（`~/.claude/settings.json`）
5. 企业 MDM 托管配置（macOS plist / Windows 注册表）

---

## 支持的 Claude 模型 / Supported Models

代码中明确引用的最新模型版本：

| 模型 | ID |
|------|-----|
| Claude Opus 4.6 | `claude-opus-4-6` |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` |
| Claude Haiku 4.5 | `claude-haiku-4-5-20251001` |

---

## 特色功能 / Notable Features

### Teleport（远程执行）
将本地会话"传送"至远端 Claude Code Remote（CCR）容器执行，保持 `claude.ai` 界面同步，适用于长时间运行的复杂任务。

### Plan Mode（计划模式）
进入计划模式后，Claude 先输出执行计划供用户审阅，确认后再执行，适合高风险或复杂任务。

### Worktree Mode（工作树模式）
结合 `git worktree` 为每个任务创建独立分支和工作目录，支持通过 tmux 并行运行多个任务。

### KAIROS（Assistant Mode）
一种实验性的"主动助手"模式（内部代号 KAIROS），支持定时任务、推送通知、主动提醒等。

### Claude in Chrome
通过 Chrome 原生消息主机 + MCP 服务器，将 Claude Code 集成进 Chrome 浏览器。

### Voice Mode（语音模式）
支持语音输入（STT）和语音响应，集成流式语音转文字服务。

### IDE 集成
自动检测并集成 VS Code、JetBrains 等 IDE，支持在 IDE 中打开文件、跳转到指定行。

### Sandbox Mode（沙盒模式）
受限执行环境，限制文件系统访问范围，提升安全性。

### Thinking Mode（思考模式）
启用 Claude 的 Extended Thinking 功能，输出推理链，适合复杂问题求解。

### Fast Mode（快速模式）
使用更轻量的模型或配置，提升响应速度，降低成本。

---

## 认证方式 / Authentication

- **Anthropic API Key**：直接使用 API Key 访问
- **Claude.ai OAuth**：通过 claude.ai 账户 OAuth 授权（支持 Pro/Max 订阅）
- **AWS Bedrock**：通过 AWS 凭证访问 Claude
- **Google Cloud Vertex AI**：通过 GCP 凭证访问 Claude
- **企业 SSO**：支持通过 MCP XAA（Cross-App Access）集成企业 IdP

---

## 内部标识 / Internal Identifiers

代码中多处出现以下内部标识：

- **"ant" / USER_TYPE="ant"**：Anthropic 内部员工专属功能（额外的调试命令、更激进的系统提示等）
- **"tengu"**：Claude Code 的内部项目代号（出现在 Statsig 事件名 `tengu_*`）
- **"KAIROS"**：主动助手模式代号
- **"COORDINATOR_MODE"**：多 Agent 协调者模式
- **"BRIDGE_MODE"**：远程控制 REPL 桥接模式
- **"Teleport"**：远程会话传送功能
- **"Fennec" / "Capybara"**：模型版本内部代号（注释中提及）

---

## 架构亮点 / Architecture Highlights

1. **启动性能优化**：使用 `startupProfiler` 精确分析启动各阶段耗时；MDM 读取、Keychain 预取与模块加载并行执行，减少首屏延迟。

2. **Dead Code Elimination**：通过 `feature('FLAG_NAME')` 在构建时静态移除仅内部使用的代码，使外部发布版本更小更安全。

3. **全局状态隔离**：`bootstrap/state.ts` 承担所有可变全局状态，明确标注"DO NOT ADD MORE STATE HERE"，强制隔离边界。

4. **Prompt Caching**：系统提示按动静边界（`SYSTEM_PROMPT_DYNAMIC_BOUNDARY`）分段，静态部分使用 `scope: 'global'` 跨组织缓存，大幅降低 API 成本。

5. **React + Ink 终端渲染**：使用 React 组件树渲染终端界面，支持状态驱动更新、虚拟列表、键盘导航，与 Web 组件共享设计体系。

6. **多层权限防护**：工具权限从 CLI 标志 → 用户设置 → 策略限制 → MDM 托管多层叠加，企业可通过 MDM 强制锁定配置。

---

## 文件规模统计 / Codebase Scale

| 指标 | 数值 |
|------|------|
| 总文件数（src/） | ~1,900 个 |
| 最大单文件 | `src/main.tsx`（~804 KB） |
| 内置工具数 | 40+ |
| 斜杠命令数 | 70+ |
| React 组件数 | 100+ |
| 工具函数文件数 | 500+ |
| 服务模块数 | 30+ |

---

## 相关链接 / Related Links

- 官方产品页：https://claude.com/claude-code
- 官方文档：https://code.claude.com/docs/en/claude_code_docs_map.md
- Anthropic 官网：https://anthropic.com
- MCP 协议：https://modelcontextprotocol.io

---

*本 README 由代码分析自动生成，仅用于学术研究目的。*
