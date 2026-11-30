# CodexRider

**Gemini 掌舵，Codex 提供动力。**

[English](README.md) · v0.1

<p align="center">
  <img src="./assets/codexrider-comic.png" alt="CodexRider Workflow Comic" width="100%" />
</p>

CodexRider 是一个 Agent Skill，让 Gemini/Antigravity 通过规范的任务委派与验收流程，驾驭本地安装的 Codex CLI。

**与 Gemini 讨论，用 Codex 执行，以证据验收。**

## 为什么需要 CodexRider？

不同 Agent 在复杂任务中具有不同优势。Gemini 可以作为开放式讨论、意图澄清和成果讲解的交互入口；Codex 尤其适合深度技术推理、复杂实现、疑难调试和验证。这是互补性，而非对模型能力的绝对排名。

手动切换两个 Agent，往往需要不断复制提示词、重复交代上下文并依赖不完整的交接。盲目委派还可能浪费额度、扭曲意图或接受未经验证的结果。

CodexRider 将人机沟通与决策同高强度执行解耦，但仍由主 Agent 承担独立验收责任。

```mermaid
flowchart TD
    U[用户] <-->|意图与决策| G[Gemini / Antigravity]
    G <-->|任务契约与证据| C[Codex CLI]
    C <-->|读取或授权写入| W[(共享工作空间)]
    W -->|独立核查| G
```

- **选择性委派**：小任务主 Agent 直接完成，将边界清晰的硬任务交给 Codex。
- **有状态会话**：按专题续接有价值的上下文，适时从经核验的交接产物新开会话。
- **资源意识**：根据任务难度选择模型与推理档位，限制冗长输出，记录可获得的 Token 与缓存统计。
- **安全执行**：最小权限沙箱、单写者工作空间和明确任务边界。
- **证据验收**：检查真实文件变更、命令结果和测试，而不是盲信完成报告。

## 快速上手

### 1. 安装两个 Agent

安装 [Google Antigravity](https://antigravity.google/)（App、IDE 或 CLI）并登录。

使用 Node.js/npm 安装 [Codex CLI](https://learn.chatgpt.com/docs/cli)，或采用官方安装方式：

```sh
npm install -g @openai/codex
codex login
codex --version
codex login status
```

若已经安装并登录 Codex，可以跳过安装步骤。本地 CLI 调用可复用既有 Codex 认证，不需要另行集成模型 API。实际使用仍受订阅、认证配置、用量限制及可能的额外付费约束。

### 2. 安装 Skill

克隆仓库：

```sh
git clone https://github.com/Housz/CodexRider.git
```

将仓库中整个 `codex-rider/` 文件夹复制到以下任一位置：

| 使用范围 | 目标位置 |
|---|---|
| 全局（Antigravity App、IDE 和 CLI） | `~/.gemini/config/skills/codex-rider/` |
| 单个 Antigravity 项目 | `<workspace>/.agents/skills/codex-rider/` |
| 支持 Skill 的旧版 Gemini CLI | `~/.gemini/skills/codex-rider/` |

确保安装后的目录直接包含 `SKILL.md` 与 `report.schema.json`，不要重复嵌套一层 `codex-rider/`。Windows 中的 `~` 指用户主目录。默认使用英文 Skill；如需使用中文版本，以 `SKILL.zh-CN.md` 的内容替换安装目录中的 `SKILL.md`。

例如，在克隆目录的父目录执行以下命令进行全局安装：

**macOS/Linux**

```sh
mkdir -p "$HOME/.gemini/config/skills/codex-rider"
cp -R CodexRider/codex-rider/. "$HOME/.gemini/config/skills/codex-rider/"
```

**Windows PowerShell**

```powershell
$dest = Join-Path $HOME ".gemini/config/skills/codex-rider"
New-Item -ItemType Directory -Force $dest | Out-Null
Copy-Item -Path "./CodexRider/codex-rider/*" -Destination $dest -Recurse -Force
```

重新加载 Skill 或开启新对话。Antigravity CLI 若支持，可使用 `/skills reload`。不同版本的发现路径请参阅 [Antigravity Agent Skills 文档](https://antigravity.google/docs/skills)。

### 3. 开始使用

在 Antigravity 中打开项目，输入：

> /codex-rider 分析当前项目架构，找出最重要的技术风险。将高难度分析委派给 Codex，使用只读模式。独立核查其发现，再向我解释结果。不要修改项目文件。

开发任务示例：

> 先与我讨论方案。待需求明确后，把实现交给 Codex，独立检查变更和测试结果，再向我汇报。

之后正常与 Gemini 沟通即可。CodexRider 指导主 Agent 何时委派、如何保持会话上下文，以及何时停止并请用户决策。

## 仓库结构

```text
CodexRider/
├── README.md
├── README.zh-CN.md
└── codex-rider/
    ├── SKILL.md
    ├── SKILL.zh-CN.md
    └── report.schema.json
```

## 适用范围与局限

v0.1 是一套 Skill 和报告 Schema，而不是独立的 Agent 编排应用。默认采用原生 `codex exec`；可选接入已独立安装的 MCP 桥梁，但仓库本身不提供 MCP 服务。主 Agent 必须能够调用本地终端并拥有适当的工作区权限。长任务运行方式、沙箱行为、模型可用性和事件字段取决于宿主环境及 CLI 版本。Skill 提供验收和资源管理规范，本身不会强制实现进程隔离，也不保证缓存命中或更低成本。建议先观察首次委派过程，再依赖无人值守执行。

参考：[Antigravity Skills](https://antigravity.google/docs/skills) · [Codex CLI 参考](https://learn.chatgpt.com/docs/cli/reference) · [Codex 非交互模式](https://learn.chatgpt.com/docs/non-interactive-mode)。

CodexRider 是独立的社区项目，并非 Google 或 OpenAI 官方产品。
