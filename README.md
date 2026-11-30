# CodexRider

**Gemini at the helm. Codex as the engine.**

[简体中文](README.zh-CN.md) · v0.1

<p align="center">
  <img src="./assets/codexrider-comic.png" alt="CodexRider Workflow Comic" width="100%" />
</p>

CodexRider is an Agent Skill that lets Gemini/Antigravity steer a locally installed Codex CLI through a disciplined delegation and verification workflow.

**Discuss with Gemini. Execute with Codex. Verify with evidence.**

## Why CodexRider?

Different agents excel at different parts of a difficult task. Gemini can be a comfortable interface for open-ended discussion, intent clarification and explanation; Codex is particularly useful for deep technical reasoning, complex implementation, debugging and verification. These are complementary strengths, not universal model rankings.

Switching between agents manually means repeatedly copying prompts, losing context and trusting incomplete handoffs. Blind delegation can also waste usage, distort intent and accept unverified results.

CodexRider separates communication and decision-making from execution while keeping the primary agent responsible for independent acceptance.

```mermaid
flowchart TD
    U[User] <-->|Intent and decisions| G[Gemini / Antigravity]
    G <-->|Task contract and evidence| C[Codex CLI]
    C <-->|Read or authorized write| W[(Shared workspace)]
    W -->|Independent inspection| G
```

- **Selective delegation:** small tasks stay with the primary agent; bounded hard tasks go to Codex.
- **Stateful sessions:** explicitly resume useful threads or start fresh from verified artifacts when appropriate.
- **Resource awareness:** choose models and reasoning effort by task difficulty, control verbose output and record available token/cache statistics.
- **Safe execution:** least-privilege sandboxing, single-writer workspaces and explicit task boundaries.
- **Evidence-based acceptance:** inspect actual changes, command results and tests instead of trusting a completion message.

## Quick start

### 1. Install the agents

Install [Google Antigravity](https://antigravity.google/) (App, IDE or CLI) and sign in.

Install [Codex CLI](https://learn.chatgpt.com/docs/cli) using Node.js/npm, or use its official installer:

```sh
npm install -g @openai/codex
codex login
codex --version
codex login status
```

If Codex is already installed and signed in, skip installation. Local CLI calls can reuse your existing Codex authentication; no separate API integration is required. Your plan, configured authentication, usage limits and any paid overages still apply.

### 2. Install the skill

Clone this repository:

```sh
git clone https://github.com/Housz/CodexRider.git
```

Copy the repository's entire `codex-rider/` folder to either:

| Scope | Destination |
|---|---|
| Global (Antigravity App, IDE and CLI) | `~/.gemini/config/skills/codex-rider/` |
| Single Antigravity project | `<workspace>/.agents/skills/codex-rider/` |
| Legacy Gemini CLI, where supported | `~/.gemini/skills/codex-rider/` |

Make sure the installed folder directly contains `SKILL.md` and `report.schema.json`, not another nested `codex-rider/` directory. On Windows, `~` refers to your user home directory. The English skill is the default; to run the Chinese version, replace the installed `SKILL.md` with the contents of `SKILL.zh-CN.md`.

For example, global installation from the parent directory of the cloned repository:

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

Reload skills or start a new conversation. In Antigravity CLI, use `/skills reload` if available. See the [Antigravity Agent Skills guide](https://antigravity.google/docs/skills) for your version's discovery paths.

### 3. Try it

Open an existing project in Antigravity and say:

> /codex-rider Review the architecture and identify the most important technical risks. Delegate the demanding analysis to Codex in read-only mode, independently verify its findings, and explain the results. Do not modify project files.

For implementation:

> Discuss the approach with me first. Once the requirements are clear, delegate the implementation to Codex and independently verify the changes and tests before reporting back.

Continue communicating with Gemini normally. CodexRider tells the primary agent when to delegate, how to preserve session context, and when to stop and seek a decision.

## Repository layout

```text
CodexRider/
├── README.md
├── README.zh-CN.md
└── codex-rider/
    ├── SKILL.md
    ├── SKILL.zh-CN.md
    └── report.schema.json
```

## Scope and limitations

v0.1 is a skill and report schema, not a standalone orchestration application. Its default transport is native `codex exec`; an independently installed MCP bridge is optional and not bundled. The primary agent must have access to the local terminal and appropriate workspace permissions. Long-running jobs, sandbox behavior, model availability, and event fields depend on the host and installed CLI version. The skill guides verification and resource management but does not itself enforce process isolation, guarantee cache hits, or guarantee lower cost. Review the first delegated run before relying on unattended execution.

Useful references: [Antigravity Skills](https://antigravity.google/docs/skills) · [Codex CLI reference](https://learn.chatgpt.com/docs/cli/reference) · [Codex non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode).

CodexRider is an independent community project, not an official Google or OpenAI product.
